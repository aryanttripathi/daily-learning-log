<!--
entry-meta
date: 2026-12-30
type: lesson
track: RocksDB
lesson: 07
category: Database Internals
title: Meta blocks, table properties and identity
slug: rocksdb-meta-blocks-properties-identity
-->

# Meta blocks, table properties and identity

**2026-12-30 · RocksDB Track · Lesson 07 of 35**

## Where This Fits

- **Lesson 06** ([`2026-12-29-rocksdb-bloom-ribbon-filters`](../2026-12-29-rocksdb-bloom-ribbon-filters/README.md)) finished the last of the three *payload* block types. Data blocks (03), their trailers (04), index blocks (05) and filter blocks (06) are now all decodable from raw bytes with the parsers those runs built. What none of them answered is **how a reader finds any of them.**
- **This lesson** is the file's directory and its name tag: the **metaindex block** (the only structure the footer still points at), the **properties block** (35 key/value pairs that every other subsystem reads before it reads a single key), and the **SST unique ID** — which is not stored anywhere in the file, but computed from three of those properties by a function reproduced here bit for bit.
- Two of the three deliberately break the rules the earlier lessons established. The properties block uses a **restart interval of `INT32_MAX`** where every other block uses 1 or 16, and it is **parsed before its checksum is verified** — then verified against a *modified* copy of itself if the first attempt fails. Both are load-bearing, and the second one leaves eight bytes of every external SST outside checksum protection. Measured, below.
- **Item 08** (`block_based_table_reader.cc`'s `Open()`) is the direct sequel: it is the function that performs the walk §2 describes, in the order §2 measures, and the only thing it can assume on entry is the footer.

## 0. Provenance

Unchanged in shape since lesson 01, restated because every number below belongs to one column or the other.

| | Source claims | Measured claims |
|---|---|---|
| Artefact | upstream `facebook/rocksdb` at **`3f56cbf4`** (tag `v11.14.0`) | Ubuntu noble/universe **`rocksdb-tools` / `librocksdb-dev` 8.9.1-2** |
| Used for | every file:line citation and every permalink in `## Sources` | every byte offset, block size, ticker count and forged file |
| Not used for | anything that was run | anything cited as "the pin says" |

**What bridges them for this lesson.** Four things, each checkable rather than assumed:

1. Every fixture is written at **`format_version = 6`**, 8.9.1's ceiling, which shares one 53-byte footer layout with the pin's default fv7 (trap R5). The fv5 control in §2 is written deliberately, not by accident.
2. The property **names** are string constants compiled into both versions — `table_properties.cc` L426-L460 at the pin — and §3 decodes 35 of them out of an 8.9.1-written block by name. A name that did not match would simply not decode.
3. The unique-ID derivation in §4 is transcribed from the pin's `unique_id.cc` and `hash.cc` into Python and run against **8.9.1-written files**. It reproduced **five of five** IDs exactly. A version difference in that pipeline would have produced five mismatches, not five matches.
4. Where 8.9.1 and the pin genuinely differ, it is stated inline. The one that bit this run: 8.9.1's exported `VerifyBlockChecksum` takes five arguments (`nm -D` on `librocksdb.so` gives `(Footer const&, char const*, unsigned long, std::string const&, unsigned long)`); the pin's takes a sixth, a `BlockType` (`meta_blocks.cc` L617-L619). The *arithmetic* is identical — §5's forgeries re-stamp with trap (R14)'s equation and are accepted — but do not quote the pin's signature as if it were the one in the container.

**Fixture set, written once and reused by every section:**

```cpp
BlockBasedTableOptions t;
t.format_version = 6;                                   // R5: never the 8.9.1 default of 5
t.checksum = kCRC32c;                                   // R9: the only masked one, reproducible by hand
t.filter_policy.reset(NewBloomFilterPolicy(10, false));
t.block_size = 4096;
Options o; o.compression = kNoCompression;              // R3
o.table_factory.reset(NewBlockBasedTableFactory(t));
SstFileWriter w(EnvOptions(), o);                       // R10: no DB unless Get() is needed
```

400 keys `key-%06d` → `value-%05d-padding-padding`, giving 4 data blocks, one Bloom filter and a flat index in **17,700 bytes**. The DB-flushed twin (`DB::Open` + 400 `Put` + `Flush`, `disable_auto_compactions`) is **17,712 bytes** and differs *only* inside the properties block — identical data, index and filter blocks, byte for byte, which §3 uses as its control.

## 1. Two Meta Blocks, Two Restart Intervals, Two Access Patterns

Both meta blocks are built by `meta_blocks.cc`, both use the ordinary `BlockBuilder` from lesson 03, and both end with the same four-byte block footer. They differ in exactly one constructor argument, and that argument is the whole design.

| | `MetaIndexBuilder` | `PropertyBlockBuilder` |
|---|---|---|
| constructed at | `meta_blocks.cc` [L121-L122](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L121-L122) | `meta_blocks.cc` [L142-L145](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L142-L145) |
| restart interval | **`1`** | **`std::numeric_limits<int32_t>::max()`** |
| so, restart points | one per entry | exactly **one**, ever |
| key sharing | **none** — every key stored whole | every key after the first delta-encoded |
| staging container | `stl_wrappers::KVMap` (sorted) | `stl_wrappers::KVMap` (sorted) |
| read by | `Seek()` → `FindOptionalMetaBlock` [L677-L691](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L677-L691) | `SeekToFirst()` + `Next()` to exhaustion, `ParsePropertiesBlock` [L470-L472](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L470-L472) |
| cost model | **random access, O(log n) over restarts** | **one sequential scan, cached in a heap object** |

The comment above `PropertyBlockBuilder` says it outright: *"Property block will be read sequentially and cached in a heap located object, so there's no need for restart points. Thus we set the restart interval to infinity to save space."* ([L138-L141](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L138-L141)). The metaindex gets the opposite treatment for the opposite reason: `FindOptionalMetaBlock` does a single `Seek` for one known name, so every key is made a restart point and the binary search from lesson 03 lands on it without a scan.

**Measured, on the 17,700-byte fixture.** Decoding both blocks with lesson 03's data-block walk — the metaindex and the properties block are *not* index blocks, so lesson 05's delta-value codec does not apply and the plain `shared / non_shared / value_len` walk is correct:

```
metaindex at file offset 17536, size 106:  3 entries, num_restarts=3, restarts=[0, 44, 64]
properties at file offset 16633, size 898: 35 entries, num_restarts=1, restarts=[0]
```

`num_restarts = 3` for 3 entries and `num_restarts = 1` for 35 entries is the one-argument difference showing up in the bytes, and it is the cheapest possible check that you are looking at the block you think you are.

**The metaindex, fully accounted for.** Every entry is a restart, so `shared` is always 0 and each entry costs `varint(0) + varint(keylen) + varint(valuelen) + key + value` = 3 + key + value:

| entry | key | key bytes | handle | entry bytes | restart at |
|---|---|---|---|---|---|
| 0 | `fullfilter.rocksdb.BuiltinBloomFilter` | 37 | `977d8504` → (16023, 517) | 44 | 0 |
| 1 | `rocksdb.index` | 13 | `a1810153` → (16545, 83) | 20 | 44 |
| 2 | `rocksdb.properties` | 18 | `f981018207` → (16633, 898) | 26 | 64 |

44 + 20 + 26 = **90 bytes of key/value**, plus 3 × 4 restart offsets plus the 4-byte footer = **106**, which is the metaindex size the footer records. Nothing is left over. The four names that can appear are declared as plain strings at [`meta_blocks.cc` L32-L36](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L32-L36) — `rocksdb.properties`, `rocksdb.index`, `rocksdb.compression_dict`, `rocksdb.range_del` — and the filter's name is composed by the filter policy, which is why it reads `fullfilter.` here and **`partitionedfilter.rocksdb.BuiltinBloomFilter`** in the partitioned fixture of §5 (a 44-byte key, 51-byte entry, 113-byte metaindex). The policy name is part of a metaindex *key*, not a property value: a reader that does not recognise the prefix does not find the block at all.

**Why `KVMap` and not a vector.** Both builders stage into a sorted map and flush it in `Finish()` ([L131-L139](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L131-L139), [L295-L310](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L295-L310)), so the block comes out in bytewise key order whatever order `Add` was called in. `Seek` on the metaindex requires that to be correct at all, and the reader *re-checks* it on the properties block — `Status::Corruption("properties unsorted")` at [L484-L490](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L484-L490), on a strict `<= 0`, so a duplicate key is corruption too — while the writer asserts the same invariant in debug builds ([L296-L298](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L296-L298)). Two independent checks of one property, on opposite sides of the file.

## 2. At `format_version` ≥ 6 the Footer Stops Naming the Index — the Metaindex Does

Lesson 02 decoded the footer and established that fv5 and fv6 are different part-2 layouts. What it did not do — because it had no reason to look at the metaindex yet — is notice **what fv6 took out of the footer**, and where that thing went.

The pin's own layout comment ([`format.cc` L233-L263](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L233-L263)) lists part 2 twice:

```
//   -> format_version <= 5
//      metaindex handle (varint64 offset, varint64 size)
//      index handle     (varint64 offset, varint64 size)
//      <zero padding> for part2 size = 2 * BlockHandle::kMaxEncodedLength = 40
//   -> format_version >= 6
//      extended magic number (4 bytes) = 0x3e 0x00 0x7a 0x00
//      footer_checksum (uint32LE, 4 bytes)
//      base_context_checksum (uint32LE, 4 bytes)
//      metaindex block size (& offset from footer) (uint32LE, 4 bytes)
//      <zero padding> (16 bytes, reserved for future use)
//      incompatible feature flags (uint64LE, 8 bytes)
```

There is **no index handle in the fv6 footer**. There is not even a metaindex *offset* — only a size, because the metaindex is required to sit immediately before the footer (`assert(metaindex_size == 0 || metaindex_block_end == footer_offset)`, [L377](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L377)). So a fv6 reader derives one number by arithmetic — `metaindex_offset = footer_offset − 5 − metaindex_size` — and must go through the metaindex for *everything else in the file*, index block included.

**Measured, on two fixtures identical but for `t.format_version`.** Same 400 keys, same options otherwise:

| | fv5 | fv6 |
|---|---|---|
| file size | **17,676** | **17,700** |
| footer length | 53 | 53 |
| footer part 2, bytes used | `80 89 01 52` + `a1 81 01 53` = **8 of 40** | all 40 |
| metaindex handle in footer | **(17536, 82)** | *absent* — size `106` only |
| index handle in footer | **(16545, 83)** | **absent** |
| `base_context_checksum` | — (modifier is 0) | **138807939** |
| metaindex block size | **82** | **106** |
| metaindex entries | **2** | **3** |
| `rocksdb.index` in metaindex | **no** | **yes → (16545, 83)** |

The two files' footers, verbatim, with the leading checksum-type byte and the trailing `format_version` + magic in both:

```
fv5: 01 80890152 a1810153 00000000000000000000000000000000000000000000000000000000000000 05000000 f7cff485b741e288
fv6: 01 3e007a00 d2d40730 830a4608 6a 000000000000000000000000000000000000000000000000000000 06000000 f7cff485b741e288
```

**The 24-byte difference is the `rocksdb.index` entry and nothing else.** 17,700 − 17,676 = 24; metaindex 106 − 82 = 24; and that entry costs `varint(0) + varint(13) + varint(4) + 13 + 4` = 20 bytes of key/value plus one 4-byte restart offset = **24**. Three independent arithmetic paths to the same number, which is what makes this a measurement rather than a reading of the comment. The handle itself is byte-identical in both files (`a1 81 01 53` → offset 16545, size 83); only its *address* moved.

Three consequences that matter for item 08 and beyond:

- **The fv6 footer is a fixed-width record with no variable-length fields at all**, which is what lets it carry its own checksum (`footer_checksum`, verified at [L483-L495](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L483-L495) by zeroing that field and recomputing). Varint handles cannot be checksummed in place without first knowing where they end; a `uint32` size can.
- **The metaindex became mandatory.** At fv5 a reader could in principle open a file, read the index handle from the footer and iterate without ever touching the metaindex. At fv6 the metaindex read is unconditional and is the *first* block read of every table open — see the ticker decomposition in §5.
- **`FindOptionalMetaBlock` returning a null handle is not an error** ([L677-L691](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L677-L691)); `FindMetaBlock` wraps it and converts null into `Status::Corruption("Cannot find the meta block", name)` ([L693-L703](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L693-L703)). The distinction is the whole optional-feature mechanism: a compression dictionary or a range-deletion block is looked up with the first and tolerated when missing, while `rocksdb.index` at fv ≥ 6 is looked up with something that treats its absence as a corrupt file.

```mermaid
flowchart TB
  subgraph tail["file tail, fv >= 6"]
    F["footer (53 B, fixed width)<br/>checksum type - extended magic 3e007a00<br/>footer_checksum - base_context_checksum<br/>metaindex SIZE only - 16 reserved - feature flags<br/>format_version - magic 88e241b785f4cff7"]
    MI["metaindex block<br/>restart interval 1, every key a restart<br/>sorted KVMap, read by Seek()"]
  end
  F -->|"offset = footer_offset - 5 - size<br/>(adjacency is asserted, not stored)"| MI
  MI -->|"Seek('fullfilter.&lt;policy&gt;')"| FB["filter block<br/>lesson 06"]
  MI -->|"Seek('rocksdb.index')<br/>ONLY path at fv >= 6"| IB["index block<br/>lesson 05"]
  MI -->|"Seek('rocksdb.compression_dict')<br/>FindOptionalMetaBlock: null is OK"| CD["compression dict<br/>lesson 04"]
  MI -->|"Seek('rocksdb.range_del')<br/>optional"| RD["range tombstones<br/>item 21"]
  MI -->|"Seek('rocksdb.properties')"| PB["properties block<br/>restart interval INT32_MAX<br/>ONE restart point, scanned whole"]
  PB --> PARSE["ParsePropertiesBlock<br/>38-entry uint64 dispatch table<br/>+ 12 string cases + fallthrough"]
  PARSE --> TP["TableProperties struct"]
  PARSE -.->|"records ValueOffset() of<br/>rocksdb.external_sst_file.global_seqno"| GAP["checksum exemption<br/>see section 5"]
  TP -->|"db_id + db_session_id + orig_file_number"| UID["GetSstInternalUniqueId<br/>XXH3-128 + bijective mixer<br/>= 128-bit SST unique ID"]
  UID --> CK["block cache key prefix,<br/>backup / checkpoint dedup,<br/>SstFileMetaData"]
  TP --> CONS["consumers: compaction picker, TTL,<br/>seqno-to-time, compression dict reader,<br/>sst_dump, every external tool"]
  style GAP fill:#ffe0e0,stroke:#cc0000
  style IB fill:#e8f0ff
  style PB fill:#fff6e0
```

The shape worth carrying forward: **the footer answers exactly one question, the metaindex answers all the rest, and the properties block is the only one of its children that is read in full every time.**

## 3. The Properties Block, Byte by Byte

`AddTableProperty` ([L167-L291](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L167-L291)) is a flat list of `Add` calls with no loop and no table. About half of them are unconditional and the other half are guarded by `if (x != 0)` or `if (!s.empty())`, which means **the set of keys present in a properties block is itself information** — the absence of `rocksdb.file.creation.time` says the file was written by something with no clock context, not that the time was zero.

There are exactly two value encodings and they are not self-describing:

- `Add(name, uint64_t val)` → `PutVarint64` ([L153-L158](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L153-L158))
- `Add(name, const std::string& val)` → the bytes verbatim ([L147-L151](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L147-L151))

Which one applies is decided **by the key**, on the read side, by membership in `predefined_uint64_properties` — a 38-entry `std::unordered_map<std::string, uint64_t*>` built *on every call* to `ParsePropertiesBlock` ([L392-L466](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L392-L466)) whose values are pointers directly into the `TableProperties` being filled. A key in the map is `GetVarint64`'d; a key in one of the twelve `else if` string cases is copied; anything else falls through to `user_collected_properties` as a raw byte string ([L535-L540](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L535-L540)). That fallthrough is why `sst_dump` prints the "Raw user collected properties" section as hex: it has no idea what those bytes are.

**Two properties are written into both halves on purpose.** `rocksdb.deleted.keys` and `rocksdb.merge.operands` are in the uint64 map *and* are inserted into `user_collected_properties` as raw varints before being decoded ([L497-L502](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L497-L502)), with the comment *"Insert in user-collected properties for API backwards compatibility"*. Measured: both appear in `sst_dump`'s raw section as `0x00` **and** as `# deletions: 0` / `# merge operands: 0` in the typed section of the same output. Two names for one number, kept in sync by duplication.

**A malformed uint64 does not fail the open.** `if (!GetVarint64(&raw_val, &val))` logs an error and `continue`s ([L516-L526](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L516-L526)), leaving that field at its default. So a properties block can be *partially* wrong and still produce a `TableProperties` the rest of the engine will use. The sort check is fatal; a bad value is not.

**The whole 898-byte properties block of the external fixture, accounted for.** Decoded with the same walk as §1, then summed:

| component | bytes |
|---|---|
| varint `shared / non_shared / value_len` headers (35 × 3, one 4-byte) | **106** |
| key bytes actually stored (`non_shared` only) | **492** |
| value bytes | **292** |
| restart array (1 × 4) + block footer (4) | **8** |
| **total** | **898** |

35 keys would be **913 bytes** stored whole; 492 are stored. **421 bytes — 46.1% — are eliminated by shared-prefix encoding**, and that is the number that justifies `INT32_MAX`. Every key but the first shares at least `rocksdb.`, and consecutive keys in bytewise order share much more (`rocksdb.index.key.is.user.key` → `rocksdb.index.size` → `rocksdb.index.value.is.delta.encoded`). Putting a restart point every 16 entries would cost the 8 bytes of restart offsets *and* re-store the shared prefixes, on a block that is never seeked.

**The 35 keys of the external fixture, with the two identity sets side by side.** The DB-flushed twin's data, index and filter blocks are byte-identical to the external one's; its properties block is 910 bytes and 35 keys. The difference is entirely identity and provenance:

| key | external SST (`ext.sst`) | DB-flushed (`000009.sst`) |
|---|---|---|
| `rocksdb.creating.db.identity` | **`SST Writer`** (literal, 10 B) | `9a3d101b-a216-4283-b458-67454f0d7805` (36 B) |
| `rocksdb.creating.session.identity` | `51WLUUCG0BQ8NNS6LKWM` | `51WLUUCG0BQ8NNS6LKWN` |
| `rocksdb.original.file.number` | `01` | `09` |
| `rocksdb.column.family.id` | `ffffffff07` = **2147483647** (`kUnknownColumnFamily`) | `00` |
| `rocksdb.column.family.name` | *absent* | `default` |
| `rocksdb.creation.time` | `00` | `abf8d1d906` = 1798601771 |
| `rocksdb.file.creation.time` | *absent* (guarded `> 0`) | `abf8d1d906` |
| `rocksdb.oldest.key.time` | `00` | `abf8d1d906` |
| `rocksdb.external_sst_file.version` | **`02000000`** (`PutFixed32`, not varint) | *absent* |
| `rocksdb.external_sst_file.global_seqno` | **`0000000000000000`** (`PutFixed64`) | *absent* |

Everything else matches to the byte: `rocksdb.data.size` `977d` (16023), `rocksdb.filter.size` `8504` (517), `rocksdb.index.size` `58` (88 — the block's 83 bytes **plus** its 5-byte trailer, which is how it reconciles with lesson 04's handle arithmetic), `rocksdb.num.entries` and `rocksdb.num.filter_entries` both `9003` (400), `rocksdb.tail.start.offset` `977d` (16023, i.e. the first non-data byte).

**The two external properties are the only `PutFixed` values in the block**, written by `SstFileWriterPropertiesCollector::Finish` ([`sst_file_writer_collectors.h` L44-L57](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/sst_file_writer_collectors.h#L44-L57)) as `PutFixed32(version)` and `PutFixed64(0)`. They reach the block through the *user-collected* path, so `ParsePropertiesBlock` never decodes them as uint64 — it copies them as bytes and `GetGlobalSequenceNumber` does the fixed-width decode later. That is why the hex reads `02000000` rather than the varint `02`, and it is the reason the value in §5 can be overwritten **in place at constant width**.

**`rocksdb.format.version` is `00` on an 8.9.1 file, and this is one place the two columns of §0 genuinely disagree.** The property is unconditional and holds `props.format_version`; at the pin that field is assigned from the table options — `props.format_version = table_options.format_version;` ([`block_based_table_builder.cc` L2027](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L2027)) — so a pinned fv7 file should carry `07` there. **Measured on 8.9.1 it is `00` for both the fv5 and the fv6 fixture**, i.e. the assignment is absent or defaulted in that release. The authoritative copy of the format version is the footer's part 3 either way, and a reader that trusts the property on an older file will read zero. This is the first property this track has found whose *value* is version-dependent rather than merely present-or-absent.

## 4. Identity: the Unique ID Is a Pure Function of Three Strings

The SST unique ID is **not stored in the SST**. It is computed, on demand, from three properties — `db_id`, `db_session_id`, `orig_file_number` — by `GetSstInternalUniqueId` ([`unique_id.cc` L60-L121](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/unique_id.cc#L60-L121)) followed by `InternalUniqueIdToExternal` ([L132-L142](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/unique_id.cc#L132-L142)). The public header's promise ([`include/rocksdb/unique_id.h` L12-L36](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/unique_id.h#L12-L36)) is strong and specific: *"the value is \*guaranteed\* unique for SST files generated in the same process (even different DBs, RocksDB >= 6.26)"*, and the first 128 bits are guaranteed not all zeros so the zero value can mean "no ID".

**The pipeline, in five steps, all of them arithmetic.**

1. **Decode the session ID from base-36.** `db_session_id` is 20 uppercase base-36 chars produced by `EncodeSessionId` ([L15-L27](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/unique_id.cc#L15-L27)) as `PutBaseChars<36>(8 digits, a)` ‖ `PutBaseChars<36>(12 digits, b)` where `a = (upper << 2) | (lower >> 62)` and `b = lower & (UINT64_MAX >> 2)`. The split is at 12 digits because 36¹² is *slightly* more than 2⁶², so the bottom two bits of `lower` are smuggled into the top field. `DecodeSessionId` accepts **13 to 24 chars**, not exactly 20 ([L36-L42](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/unique_id.cc#L36-L42)).
2. **`out.ptr[0] = session_lower`, exactly preserved** ([L99](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/unique_id.cc#L99)). Not hashed. This single assignment is what makes the same-process guarantee a *guarantee* rather than a probability: `session_lower` is unique within a process, is copied verbatim into the ID, and the final transform is bijective, so two files from one process cannot land on the same ID. The comment says exactly that, and adds the cache-key motivation: *"We put this first in anticipation of matching a small-ish set of cache key prefixes."*
3. **`Hash2x64(db_id, seed = session_upper)`** → `XXH3_128bits_withSeed` ([`hash.cc` L123-L128](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/hash.cc#L123-L128)). The session *upper* (~39 bits) becomes the seed; the DB id (120+ bits) is the message.
4. **`out.ptr[1] = db_a ^ file_number`** ([L113](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/unique_id.cc#L113)) — xor, not addition, with a code comment pointing at the author's own analysis of why.
5. **`BijectiveHash2x64(ptr[1] + kHiOffsetForZero, ptr[0] + kLoOffsetForZero)`** ([`hash.cc` L148-L166](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/hash.cc#L148-L166)), *"adapted from XXH3_len_9to16_128b"*, then written little-endian as 16 bytes. The two constants exist only so that all-zeros maps to itself ([L124-L130](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/unique_id.cc#L124-L130)), preserving the null-ID convention through the mixer. `BijectiveUnhash2x64` ([L168-L185](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/hash.cc#L168-L185)) inverts every step, including the multiply by `0xba79078168d4baf`, the modular inverse of `0xC2B2AE3D27D4EB4F`.

**Reproduced in Python, five of five exact.** The whole pipeline is ~30 lines on top of `xxhash` 4.1.0 (`xxh3_128_digest`, whose canonical 16-byte output is `high64 ‖ low64` big-endian) and reproduces the ID that 8.9.1's `sst_dump --show_properties` prints:

| db_id | db_session_id | file no. | `sst_dump` unique ID | Python |
|---|---|---|---|---|
| `SST Writer` | `51WLUUCG0BQ8NNS6LKWM` | 1 | `0854B613CE2B9778-1E221CB2AE30ECBE` | **same** |
| `9a3d101b-…-67454f0d7805` | `51WLUUCG0BQ8NNS6LKWN` | 9 | `5795E6E15C5BF532-B3EAD93E84BC8159` | **same** |
| `SST Writer` | `W5NXC22M6AF8SMRRTS4J` | 1 | `5B38F1D89738383E-80374B7C564D5728` | **same** |
| `SST Writer` | `W5NXC22M6AF8SMRRTS4I` | 1 | `6B86F5093F9D63B1-50F6AABE0C50681F` | **same** |
| `SST Writer` | `W5NXC22M6AF8SMRRTS4J` | 1 | `5B38F1D89738383E-80374B7C564D5728` | **same** |

Two things that only show up once you have the function in hand:

- **Every `SstFileWriter` file in the world has `db_id = "SST Writer"`** — the literal 10-byte string, measured in the properties block as `53535420577269746572`. There is no per-writer DB identity to hash. So for external SSTs, *all* of the ID's entropy comes from `db_session_id` and `orig_file_number`, and `orig_file_number` is **1 for every external SST** (measured on four of them). The guarantee therefore rests entirely on step 2.
- **`db_session_id` is per-writer, not per-process, and it moves by one.** Measured in one process that created four `SstFileWriter`s in order: `…TS4H`, `…TS4G`, `…TS4J`, `…TS4I`. Base-36 `G`=16, `H`=17, `I`=18, `J`=19 — four distinct consecutive values, and an earlier process gave `…LKWM` to an `SstFileWriter` and `…LKWN` to a `DB::Open` in the same process. Adjacent-but-distinct is exactly what step 2 needs and exactly what the header promises; it is also why §5's collision has to be *forged* rather than found.

**Forcing a collision, to show the ID is a function and not a fact.** Two external SSTs from one process, `twinA` (values `value-00000…`) and `twinB` (values `value-01000…`), differ only in their data blocks and their session ID. Overwrite `twinB`'s 20-byte `rocksdb.creating.session.identity` value with `twinA`'s — same length, so no varint in the block changes — and re-stamp the properties block's trailer with trap (R14)'s equation (`4002576277 → 3105306167`):

| file | session ID | unique ID | `--command=verify` | first value |
|---|---|---|---|---|
| `twinA.sst` | `…TS4J` | `5B38F1D89738383E-80374B7C564D5728` | The file is ok | `value-00000-padding-padding` |
| `twinB.sst` | `…TS4I` | `6B86F5093F9D63B1-50F6AABE0C50681F` | The file is ok | `value-01000-padding-padding` |
| **`twinB_forged.sst`** | `…TS4J` | **`5B38F1D89738383E-80374B7C564D5728`** | **The file is ok** | **`value-01000-padding-padding`** |

**Two files with different contents, identical 128-bit unique IDs, and no complaint from any integrity tool.** The Python model predicted the forged ID in advance from the three properties, which is the point: the ID is derived, and whoever can write those three strings *and* fix one CRC chooses it. The consumers that matter — the block-cache key prefix ([`unique_id.cc` L95-L98](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/unique_id.cc#L95-L98) names this motivation), backup and checkpoint de-duplication, `SstFileMetaData` — all treat it as an identity.

**This is not a vulnerability report and is deliberately not entered in the register.** The properties block's checksum *does* cover the session ID; reaching the collision required re-stamping it on purpose, exactly as lesson 06's `num_probes` forgery did. The lesson is the same one in a new place: *"the CRC is the only thing protecting this"* is a very different statement from *"this is unprotected."* §5 is about a field where the second statement is literally true.

## 5. Eight Bytes Outside the Checksum, and One Verification Nobody Counts

`ReadTablePropertiesHelper` ([L549-L645](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L549-L645)) does something no other block read in this engine does. It reads the block with verification **switched off**, parses it, and only then verifies:

```cpp
ReadOptions modified_ro = ro;
modified_ro.verify_checksums = false;                 // L563-L564
BlockFetcher block_fetcher(..., BlockType::kProperties, ...);
s = block_fetcher.ReadBlockContents();                // no checksum computed
...
s = ParsePropertiesBlock(ioptions, properties_block,  // parsed first
                         new_table_properties, &global_seqno_value_offset);
if (s.ok() && ro.verify_checksums && footer.GetBlockTrailerSize() > 0) {
  s = VerifyBlockChecksum(footer, properties_block.data(), block_size, ...);
  if (s.IsCorruption() && global_seqno_value_offset != 0 && ...) {
    // Older ingestion could rewrite this value without updating the block
    // checksum. Verify against the original zero placeholder.
    std::string tmp_buf(properties_block.data(), len);
    EncodeFixed64(&tmp_buf[global_seqno_value_offset], 0);     // L622-L626
    s = VerifyBlockChecksum(footer, tmp_buf.data(), block_size, ...);
  }
}
```

The parse is inverted for one reason: it is the parse that *finds* `global_seqno_value_offset`. `ParsePropertiesBlock` records `iter->ValueOffset()` when it walks past `rocksdb.external_sst_file.global_seqno` ([L492-L495](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L492-L495)) and hands it back through an out-parameter. If the checksum then fails, the reader zeroes those eight bytes in a scratch copy and tries again — because old ingestion code patched the global sequence number into an already-written file and never touched the CRC.

**The consequence, stated precisely: on any external SST, the eight bytes of the global-seqno value are effectively outside checksum protection.** Any value the forger writes there, with the original CRC left untouched, verifies — because the *recheck* substitutes zero and therefore always reproduces the stored checksum.

**Measured.** `ext.sst`'s properties block is at file offset 16633; `ValueOffset()` for the global-seqno property is **489** (block-relative), so file offset **17122**, eight bytes, currently `0000000000000000`. Six variants, none of them re-stamped except where noted, all run through 8.9.1's `sst_dump`:

| variant | what changed | `--command=verify` | `--command=scan` |
|---|---|---|---|
| `v0_control` | nothing | The file is ok | `seq:0` |
| **`v1_gs_nostamp`** | **global_seqno ← 7777, CRC untouched** | **The file is ok** | **`seq:7777` on every key** |
| `v2_gs_stamped` | global_seqno ← 7777, CRC re-stamped | The file is ok | `seq:7777` |
| `v3_numentries_nostamp` | one bit of `rocksdb.num.entries`, CRC untouched | `Corruption: block checksum mismatch: stored(context removed) = 433228562, computed = 1368469691, type = 1 in … offset 16633 size 898` | not able to read table properties |
| `v4_gs_highbyte` | global_seqno ← `0x0100000000000000` | `Corruption: An external sst file with version 2 have global seqno property with value 72057594037927936, which is greater than kMaxSequenceNumber` | — |
| `v5_adjacent_nostamp` | one bit of the byte **immediately after** the eight | `Corruption: block checksum mismatch … offset 16633 size 898` | not able to read table properties |

Three readings of that table, in order of how much they matter:

1. **`v1` is the finding.** A forged global sequence number with no checksum work at all is accepted, and `sst_dump --command=scan` reports every one of the 400 keys at `seq:7777`. The rewritten value is applied by `GetGlobalSequenceNumber` ([L38-L119](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L38-L119)) and replaces the per-entry sequence numbers of the whole file.
2. **The window is exactly eight bytes wide, and `v5` proves the boundary.** Flipping one bit of the *next* byte — the following entry's `shared` varint — is caught by the same CRC that `v1` sailed past, with the same `stored(context removed)` value in both messages. The exemption is positional, not a weakened checksum.
3. **`v4` is caught by a range check, not by integrity.** Setting the top byte makes the value 2⁵⁶, one past `kMaxSequenceNumber`, and the error text is `meta_blocks.cc` L127-L134's `snprintf` verbatim — the same string at the pin and in 8.9.1, which is good evidence the two are running the same function. Confirming the obvious complement: `(1<<56)-1 = 72057594037927935`, `1`, and `0x00AABBCCDDEEFF01 = 48057234611961601` were all written into the field with **no** re-stamp and all three were accepted, with `seq:72057594037927935` and the rest reported on every key. So all 56 usable bits are freely forgeable; only out-of-range values are refused, and only by a bounds test.

The protections that do exist are structural rather than cryptographic, and they are worth naming because they bound how bad this is:

- The property is only consulted on a file that *also* carries `rocksdb.external_sst_file.version == 2` ([L53-L81](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L53-L81)). A DB-flushed SST has neither property, and a file with `global_seqno` but no `version` is rejected as `"A non-external sst file have global seqno property"`.
- Under a real `DB`, `largest_seqno` is known and `resolved_global_seqno != largest_seqno` is corruption ([L92-L106](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L92-L106)). The forgery is accepted here because `SstFileReader` and `sst_dump` pass `kMaxSequenceNumber` to mean "unknown", which skips that comparison. **That is the real scope of the result: the file is accepted by the tools, not silently installed into a live DB.** Say it that way.
- On the same path the pin has a second, unrelated escape hatch: a file system advertising `FSSupportedOps::kVerifyAndReconstructRead` gets one re-read with `opts.verify_and_reconstruct_read = true` ([L577-L605](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L577-L605)), ticking `FILE_READ_CORRUPTION_RETRY_COUNT`. The default POSIX env does not advertise it, so it never fired here.

**And one verification that happens but is never counted.** `RecordTick(ioptions_.stats, BLOCK_CHECKSUM_COMPUTE_COUNT)` lives in exactly one place — `BlockFetcher::CheckBlockChecksum` ([`block_fetcher.cc` L65-L72](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.cc#L65-L72)). The properties block's verification does not go through `BlockFetcher` at all; it is the bare `VerifyBlockChecksum` call above. So the ticker that lessons 04 and 05 used as a coverage oracle **undercounts every table open by exactly one.** Measured with `SstFileReader` on three fixtures:

| fixture | after `Open()` | after two keys | decomposition |
|---|---|---|---|
| no filter, flat index | **2** | 3 | metaindex + index |
| Bloom, flat index | **3** | 4 | metaindex + index + filter |
| partitioned (1 index + 1 filter partition, `metadata_block_size = 512`) | **5** | 6 | metaindex + top-level index + 1 index partition + top-level filter + 1 filter partition |

In all three the properties block is read, parsed and checksum-verified — `v3` above proves it is verified, since corrupting it fails the open — and contributes **zero** to the counter. This is the lesson-05 note's "repeat the counter below L0 and expect 2" prediction landing, with the correction that the 2 is *metaindex + index* and that a third verification is happening unobserved. Upstream issue search for this (`repo:meta/rocksdb`, per trap 92) returned **zero results**, so it goes into [`tracks/rocksdb-registers.md`](../../../tracks/rocksdb-registers.md) as candidate 4.

## Hands-On

Thirty seconds of setup (trap R1), then four things that each make one of the sections above visible in bytes.

```bash
apt-get update -qq && DEBIAN_FRONTEND=noninteractive \
  apt-get install -y -qq rocksdb-tools librocksdb-dev   # 8.9.1-2, under 30 s
pip install --break-system-packages -q xxhash           # 4.1.0, for step 3
```

**1. Write the fv5/fv6 pair and watch the index handle move.** Build the §0 fixture twice, changing only `t.format_version`, then read the last 53 bytes of each:

```bash
for f in fv5.sst fv6.sst; do sz=$(stat -c%s $f); echo "== $f ($sz)"; \
  od -A d -t x1z -v -j $((sz-53)) $f; done
```

*What to look for.* Byte 0 is the checksum type (`01` = `kCRC32c`). Bytes 45-52 are `f7 cf f4 85 b7 41 e2 88` in both; bytes 41-44 are the `format_version`. In the fv5 footer, bytes 1-8 are two varint handles and bytes 9-40 are zeros — **8 of 40 bytes used**. In the fv6 footer, bytes 1-4 are `3e 00 7a 00`, and there is no handle anywhere. Then confirm the consequence: the two files differ by **exactly 24 bytes** and the fv6 metaindex has one more entry, `rocksdb.index`, costing 20 bytes of key/value plus a 4-byte restart. The predicate is named in the source: `FormatVersionUsesIndexHandleInFooter(version) { return version < 6; }` ([`format.h` L248-L251](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L248-L251)), and the writer's one use of it is [`block_based_table_builder.cc` L3558-L3562](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L3558-L3562).

**2. Decode both meta blocks with the lesson-03 walk and check the restart counts.** `metaindex_offset = file_size − 53 − 5 − metaindex_size`; verify the trailer with trap (R14) before trusting anything; then walk `shared / non_shared / value_len` triples to `len − 4 − 4·num_restarts`.

*What to look for.* `num_restarts == number_of_entries` for the metaindex and `num_restarts == 1` for the properties block, on the same file. Then make the byte budget balance: for the 898-byte properties block, `106 + 492 + 292 + 8 = 898`, and compare the 492 stored key bytes against the 913 the 35 keys would occupy whole. If the sum does not close, the walk is wrong — do not "fix" it by skipping bytes.

**3. Recompute the unique ID and make `sst_dump` agree.** Transcribe `DecodeSessionId`, `Hash2x64`, the xor, and `BijectiveHash2x64` into Python; `xxhash.xxh3_128_digest(data, seed=...)` returns 16 canonical big-endian bytes as `high64 ‖ low64`. Feed it the three properties straight out of the block you decoded in step 2 and compare with `sst_dump --file=f.sst --command=none --show_properties | grep 'unique ID'`.

*What to look for.* An exact match on the first try, on several files. Two failure signatures to recognise: swapping `high64`/`low64` out of `xxh3_128` gives a plausible wrong ID with no error (the lesson-04 trap again), and forgetting `+ kHiOffsetForZero` / `+ kLoOffsetForZero` gives an ID that is wrong for every input *except* all-zeros. Then verify the bijection: run `BijectiveUnhash2x64` on the result and recover `session_lower` in `ptr[0]` exactly.

**4. Forge the global sequence number without touching a checksum.** Locate the `rocksdb.external_sst_file.global_seqno` value with the `ValueOffset()` your step-2 walk already computes, `struct.pack_into('<Q', buf, props_offset + value_offset, 7777)`, write the file, and **do not re-stamp**:

```bash
sst_dump --file=v1_gs_nostamp.sst --command=verify           # The file is ok
sst_dump --file=v1_gs_nostamp.sst --command=scan --read_num=3
```

*What to look for.* `seq:7777` on every key and no error anywhere. Then run the controls, which are the part that makes it mean something: flip one bit of `rocksdb.num.entries` (caught, `offset 16633 size 898`), flip the byte *immediately after* the eight (caught, same `stored(context removed)` value), and set the value to 2⁵⁶ (caught — but by the range test, with `kMaxSequenceNumber` in the message rather than a checksum mismatch). Four outcomes from four one-byte edits in the same block is the whole result.

## Where This Breaks Down

- **The eight-byte exemption is permanent and load-bearing.** It cannot be removed without refusing files that old ingestion code wrote, and it cannot be narrowed, because the recheck has to substitute the *original* placeholder and zero is the only value the writer ever emits. It is a deliberate, documented trade of integrity for compatibility on one field. The honest framing is the one §5 ends with: accepted by the *tools*; a live `DB` with a known `largest_seqno` still rejects a mismatch.
- **The properties block is parsed before it is verified, by construction.** A corrupt properties block is fully walked, its 38-entry dispatch table is run, and a `TableProperties` is populated from untrusted bytes before any checksum is computed. The parse is bounded by the block length and refuses an unsorted block, so this is not an arbitrary-read, but every value in that struct comes from unverified bytes during that window.
- **A malformed uint64 value is skipped, not fatal** (`continue`, [L516-L526](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L516-L526)). The field keeps its default and the open succeeds. For most properties that is harmless; for `num_entries` or `tail_start_offset` it silently changes what downstream code believes about the file.
- **`std::unordered_map` with 38 `std::string` keys is constructed on every `ParsePropertiesBlock` call** ([L392-L466](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc#L392-L466)) — 38 heap-allocating string copies and 38 hash insertions per table open, to read a block of ~35 entries. It is not on a hot path, but it is the kind of thing item 08 should weigh when it counts what `Open()` costs.
- **`BLOCK_CHECKSUM_COMPUTE_COUNT` is not a complete coverage oracle.** Measured: it misses exactly one verification per table open. Any argument of the form "the counter did not move, therefore nothing was verified" is now known to be wrong by one, and the missing one is the block every other subsystem depends on.
- **The metaindex is the single point of failure at fv ≥ 6.** One unrecoverable byte in a 106-byte block that is not replicated anywhere costs the index, the filter and the properties together. At fv ≤ 5 a damaged metaindex still left the index handle readable from the footer. `repair.cc` (item 18) is the only answer, and it works at the file level, not the block level.
- **Version limits of this run, stated rather than hedged.** The pin's fv8 adds a 64 KB ceiling on the metaindex *and* a 64 KB ceiling on the gap between it and the footer (`"Metaindex block size > 64KB with format_version >= 8"`, `"Gap between metaindex block and footer > 64KB"`, [`format.cc` L353-L370](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L353-L370)); at fv < 8 the limit is 4 GB and adjacency is asserted. 8.9.1 cannot write fv8, so **both ceilings are a code read here and were not measured.** Likewise the pin's custom-index metaindex keys (`kIndexFactoryMetaPrefix + name`, [L3588-L3592](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L3588-L3592)) and the properties `rocksdb.standard.index.is.stub` / `rocksdb.udi.is.primary.index` that go with them do not exist in 8.9.1 and were not seen in any fixture.

## Further Study

- [`include/rocksdb/unique_id.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/unique_id.h) — read the whole comment block, including the 192-bit variant's arithmetic: 128-bit IDs would expect a global collision "every 4 days" under the stated fleet assumptions, 192-bit ones every 10¹⁷ years. It is the clearest statement in the codebase of why a third 64-bit word exists.
- [`table/format.cc` L233-L263](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L233-L263) — the three-part footer layout comment, worth re-reading next to lesson 02's decode now that §2 has shown what fv6 removed and where it went.

## Next Steps

1. **Settle lesson 05's open question Q1 with a metaindex edit.** The `AlwaysFalseFilter` probe that lesson 06 argued but did not build needs the metaindex handle's size varint rewritten and that block re-stamped. §1's decoder plus trap (R14) now make that a 20-line script; the same machinery reaches an empty index partition, which is what Q1 asks about.
2. **Repeat the ticker decomposition below L0 and under a real `DB`.** §5's counts come from `SstFileReader`, which prefetches everything. Item 08 should run the same three fixtures through `DB::OpenForReadOnly` at L1 and confirm both the expected drop and the persistent off-by-one from the uncounted properties verification.
3. **Check whether a pinned fv7 file writes `07` into `rocksdb.format.version`.** The assignment exists at the pin (L2027) and 8.9.1 wrote `00` for both fv5 and fv6. That is one `grep` and one fixture away from being settled, and it is the first value-level version difference this track has found in a property.
4. **Decode `rocksdb.seqno.time.mapping` when item 29 reaches it.** It is in the string-case list and was empty in every fixture here because no `preclude_last_level_data_seconds` was set; it is the one property whose value has internal structure this lesson did not open.

## Sources

Source files read this run with `get_file_contents` at the pinned commit `3f56cbf410d680da46af16e6f19ab10da52be2f5`:

- [`table/meta_blocks.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.cc)
- [`table/meta_blocks.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/meta_blocks.h)
- [`table/table_properties.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/table_properties.cc)
- [`table/sst_file_writer_collectors.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/sst_file_writer_collectors.h)
- [`table/unique_id.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/unique_id.cc)
- [`include/rocksdb/unique_id.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/unique_id.h)
- [`util/hash.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/hash.h)
- [`util/hash.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/hash.cc)
- [`table/format.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc)
- [`table/format.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h)
- [`table/block_fetcher.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.cc)
- [`table/block_based/block_based_table_builder.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc)

Measured artefacts: `rocksdb-tools` and `librocksdb-dev` **8.9.1-2** from `archive.ubuntu.com noble/universe`, `xxhash` 4.1.0 from PyPI. Upstream issue search for the uncounted properties verification: `repo:meta/rocksdb is:issue BLOCK_CHECKSUM_COMPUTE_COUNT properties block checksum` → 0 results.

## Takeaways

- **The footer answers one question and the metaindex answers the rest.** At `format_version` ≥ 6 the index handle is not in the footer; it is a metaindex entry named `rocksdb.index`, and the 24-byte difference between an otherwise-identical fv5 and fv6 file is exactly that entry.
- **One constructor argument encodes the whole access pattern.** Restart interval 1 on the metaindex because it is `Seek`ed; `INT32_MAX` on the properties block because it is scanned once — worth 46.1% of its key bytes on a real file.
- **The SST unique ID is a pure function of `db_id`, `db_session_id` and `orig_file_number`, and the function is 30 lines.** It reproduced five of five IDs in Python. Its same-process guarantee rests on one unhashed assignment, `out.ptr[0] = session_lower`, carried through a bijective mixer — and every external SST shares the literal db_id `"SST Writer"` and file number 1, so that assignment is doing all of the work.
- **Eight bytes of every external SST are outside checksum protection**, by design and with a code comment saying why. Any in-range sequence number written there is accepted with the original CRC intact and applied to every key in the file; the byte immediately after those eight is caught by the same CRC.
- **A counter that does not move is not proof that nothing happened.** `BLOCK_CHECKSUM_COMPUTE_COUNT` misses exactly one verification per table open — the properties block's, the one that does not go through `BlockFetcher`.
