<!--
entry-meta
date: 2026-12-25
type: lesson
track: RocksDB
lesson: 02
category: Database Internals
title: The SST footer: 53 bytes, three parts, and what `format_version` 6 bought
slug: rocksdb-sst-footer
-->

# The SST footer: 53 bytes, three parts, and what `format_version` 6 bought

**2026-12-25 · RocksDB Track · Lesson 02 of 35**

## 0. Provenance

| Side | Artefact | Used for |
|---|---|---|
| Source | `facebook/rocksdb` at [`3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc) (`v11.14.0`, released 2026-12-02) | every claim about code, constants, field order, decode order |
| Measurement | Ubuntu 24.04 `rocksdb-tools` + `librocksdb-dev` **8.9.1-2** from `noble/universe`, installed in this container in under 30 s | every byte offset, hex dump, checksum value and error string below |
| Independent | A from-scratch CRC-32C + mask + context-modifier implementation in Python (`verify.py`, §5.2), self-tested against the standard check value `crc32c("123456789") == 0xE3069283` | recomputing the footer checksum without RocksDB's help |

**What bridges the two.** The footer *layout* this lesson decodes is the layout the pin writes. At the
pin, `format_version` 6, 7 and 8 all serialise the same 53 bytes in the same order; 7 adds only a
compression-manager name elsewhere in the file, and 8 re-interprets the **meaning** of one 4-byte field
without moving it (§4.3). RocksDB 8.9.1 can write `format_version` 6, so **an 8.9.1 `format_version = 6`
footer is byte-for-byte the shape of a pinned `format_version = 7` footer**, and that is what §5 measures.
Where 8.9.1 and the pin genuinely differ — the default version (5 against 7), the maximum version
(6 against 8), the fv8 metaindex gap — this entry says so at the point of difference and never claims
the pin's behaviour from an 8.9.1 run.

**Explicitly not verified in a running build:** the fv8 gap field, the fv8 64 KB metaindex cap,
`kFooterFeatureRequireUserDefinedIndex`, and `verify_and_reconstruct_read`. These are read at the pin
and labelled as code reads, not measurements. One observation in §5.6 is reported as **unexplained**.

## Where This Fits

- **Lesson 01** established the *key*: [`ParsedInternalKey`, the 8-byte little-endian trailer packing a 56-bit sequence number with an 8-bit `ValueType`, and `InternalKeyComparator`](../2026-12-24-rocksdb-internal-key/README.md). It also decoded a real 46-byte data block by hand and captured two numbers this lesson now explains: `table_magic_number: 9863518390377041911` and `format version: 5`.
- **This lesson** establishes the *file*: how a reader that knows nothing but the file's length finds the first byte it is allowed to interpret. That is the footer — a fixed-size trailer whose job is to be findable from the end, and whose evolution from `format_version` 5 to 6 is the clearest example in this engine of a format change bought with a checksum.
- **It sets up** item 03 (the data block) and item 05 (index blocks), both of which begin from a `BlockHandle` this lesson decodes; item 04 (the block trailer), whose checksum scheme is the same `base_context_checksum` arithmetic verified here in §5.2; item 07 (meta blocks), whose metaindex this lesson has already located, sized and partly decoded in §5.3; and item 08 (`Open()`), which is the bootstrap order of §6 turned into a sequence of I/Os.

## 1. The problem the footer exists to solve

An SST file is immutable and self-describing, and nothing outside it records its internal layout — the
MANIFEST stores a file number and a size, not block offsets (item 15 will show exactly which fields a
`VersionEdit` carries). So a reader opening file number 9 knows two things: the path, and the length.
Everything else has to be recovered from the bytes, and the recovery has to start somewhere.

It cannot start at byte 0. The first block in the file is a data block, and nothing at byte 0 says how
long it is, because the thing that says how long it is — the index — is written *after* it. An SST is
written front-to-back in one pass (`BlockBasedTableBuilder` appends data blocks as keys arrive, then
the filter, then the index, then the metaindex), so every structure that describes another structure is
necessarily *behind* it in the file. A reader therefore has to start at the end and walk backwards, and
to do that it needs **one structure whose size it can know without reading anything**.

That is the footer: a trailer of **fixed length**, located by subtracting that length from the file
size, carrying (a) proof that the file is an SST at all, (b) which dialect of the format it is in, and
(c) a pointer to the one block that points to everything else.

Two design consequences follow, and both are visible in the code:

- **The footer must never grow.** `Footer::kMaxEncodedLength` is a compile-time constant and
  `ReadFooterFromFileInternal` reads exactly that many bytes from the tail into a stack array
  ([`format.cc` L626-L627](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L626-L627)).
  Any new footer field must fit in bytes already reserved. §4 is the story of RocksDB spending that
  reserve.
- **The footer must hold as little as possible.** The class comment says it directly: *"In general, it
  should only include things that cannot go elsewhere under the metaindex block"*
  ([`format.h` L302-L308](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L302-L308)).
  `checksum_type` qualifies because you need it to verify the metaindex's own checksum. The index
  handle does **not** qualify — and §4.2 shows RocksDB evicting it.

## 2. `BlockHandle`: a pointer is two varints

Every pointer inside an SST is a `BlockHandle`, and it is exactly two numbers
([`format.h` L53-L95](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L53-L95)):

```cpp
class BlockHandle {
  uint64_t offset_;   // offset of the block in the file
  uint64_t size_;     // size of the STORED block, NOT including the block trailer
```

| Property | Value at the pin | Where |
|---|---|---|
| Encoding | `PutVarint64Varint64(dst, offset_, size_)` — offset then size, varint64 each | [`format.cc` L51-L56](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L51-L56) |
| `kMaxEncodedLength` | `2 * kMaxVarint64Length` = **20** bytes | [`format.h` L83](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L83) |
| "null" handle | `BlockHandle(0, 0)`; `IsNull()` is `offset_ == 0 && size_ == 0` | [`format.cc` L101](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L101) |
| "uninitialized" handle | the default constructor, **distinct from null** | [`format.h` L56-L58](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L56-L58) |
| Decode failure | `DecodeFrom` resets both fields to 0 before returning `Corruption("bad block handle")` | [`format.cc` L67-L76](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L67-L76) |

Four things in that table are load-bearing and are worth stating as rules, because every later lesson
in Part I depends on them.

1. **`size()` excludes the trailer.** A block occupying the file from `offset` to
   `offset + size + kBlockTrailerSize - 1` reports `size` only. For block-based tables
   `kBlockTrailerSize` is 5 — one compression byte plus a 4-byte checksum, which lesson 01 already
   decoded out of a real block. So "the next block starts at `offset + size + 5`" is the arithmetic that
   chains an entire SST together, and §5.3 uses it three times in a row to walk from the data block to
   the footer without reading any index.
2. **The trailer size is inferred, never stored.** `Footer::GetBlockTrailerSize()` returns a field that
   `DecodeFrom` sets from the *magic number*, via
   `BlockTrailerSizeForMagicNumber` — 5 for block-based, 0 for everything else
   ([`format.cc` L220-L226](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L220-L226)).
   The magic number is therefore not only an identity check; it is an input to the address arithmetic.
3. **`(0, 0)` is a legal encoding and means "not here".** Two zero varints are two bytes, so a null
   handle costs 2 bytes, not 20. §4.2 relies on this, and §5.6 shows what happens when a reader is
   tricked into treating real bytes as a size-0 handle.
4. **Nothing in a `BlockHandle` is checksummed by the handle itself.** The protection comes from
   whatever contains it. For index entries that is the index block's own trailer; for the footer's
   handles, at `format_version` ≤ 5, it is **nothing at all** (§5.5).

A `BlockHandle` never appears alone in an index block, though. It is wrapped in `IndexValue`
([`format.h` L116-L146](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L116-L146)),
which adds an optional unshortened first key and a delta encoding against the previous handle, built on
the contiguity assumption from rule 1:

```cpp
// handle.offset() == previous_handle->offset() + previous_handle->size() + kBlockTrailerSize
```

At `format_version` ≥ 8 that delta gains an escape codepoint — genuine deltas are remapped to
`zigzag(delta) + 1` so that varint `0` is free to mean *"a full `BlockHandle` follows"*, which lets a
**non-contiguous** index entry stay on-cadence instead of being forced to a restart point. That is
item 05's material and is flagged here only because `FormatVersionUsesValueDeltaEscape`
([`format.h` L265-L268](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L265-L268))
lives in the same predicate block as the footer's own version gates, and because lesson 01 already
decoded a value-delta-encoded index entry (`00 01 6b 00 2e`) without yet knowing why the encoding
existed.

## 3. The footer, byte by byte

`format.cc` carries the authoritative layout as a 37-line comment
([L233-L269](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L233-L269)),
written as **three parts**. The partition is not cosmetic: part 3 is parsed first, part 1 second,
part 2 last, because part 3 is the only part whose position is known before anything has been decoded.

### 3.1 Sizes

| Constant | Expression | Value | Source |
|---|---|---|---|
| `kMagicNumberLengthByte` | — | 8 | [`format.h` L42](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L42) |
| `kFooterPart2Size` | `2 * BlockHandle::kMaxEncodedLength` | 40 | [`format.cc` L271](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L271) |
| `Footer::kVersion0EncodedLength` | `2 * kMaxEncodedLength + 8` | 48 | [`format.h` L383-L385](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L383-L385) |
| `Footer::kNewVersionsEncodedLength` | `1 + 2 * kMaxEncodedLength + 4 + 8` | **53** | [`format.h` L391-L393](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L391-L393) |
| `kMinEncodedLength` / `kMaxEncodedLength` | 48 / 53 | | same |

Every SST this lesson wrote is 53 bytes of footer, measured by subtraction from the file size and
confirmed by the magic number landing exactly on the last 8 bytes. **48 is still live**: it is the
plain-table / `format_version == 0` footer, and the only reason `kMinEncodedLength` is not 53.

### 3.2 `format_version` ≤ 5 — part 2 is two handles and 34 ignored bytes

```
offset  len  field
   +0     1  checksum type                         (part 1)
   +1    ..  metaindex handle: varint64 offset, varint64 size   (part 2)
   ..    ..  index handle:     varint64 offset, varint64 size
   ..    ..  zero padding to 40 bytes  -- UNCHECKED AND IGNORED
  +41     4  format_version (uint32 LE)            (part 3)
  +45     8  magic number   (uint64 LE)
```

The padding exists because the handles are varints and the part is fixed-width: two maximal handles
would be 40 bytes, two small ones are 6, and the difference is slack. `FooterBuilder::Build` zero-fills
it (`std::fill(cur, part3, char{0})`,
[`format.cc` L405-L406](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L405-L406)),
and `DecodeFrom` says of it, in a one-line comment, *"Padding in part2 is ignored"*
([`format.cc` L566](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L566)).
§5.5 flips one of those bytes and the file reads perfectly.

### 3.3 `format_version` ≥ 6 — part 2 is a checksummed record

```
offset  len  field
   +0     1  checksum type                         (part 1)
   +1     4  extended magic = 3e 00 7a 00          (part 2)
   +5     4  footer checksum        (uint32 LE)  -- over all 53 bytes with THIS field zeroed
   +9     4  base_context_checksum  (uint32 LE)  -- nonzero, random per file
  +13     4  metaindex block size   (uint32 LE)  -- fv>=8: low 16 size, high 16 gap
  +17    16  reserved, must be zero              -- not interpreted, but IS checksummed
  +33     8  incompatible feature flags (uint64 LE)
  +41     4  format_version (uint32 LE)            (part 3)
  +45     8  magic number   (uint64 LE)
```

Part 2 is still exactly 40 bytes — 4 + 4 + 4 + 4 + 16 + 8 — which is the whole point: the record was
built to fit the slack that the two-handle encoding was already wasting. The source comment is explicit
that the 8-byte flags field exists partly to *"bring part2 size also to 40 bytes"*.

Two fields repay a close look.

**The extended magic, `0x3e 0x00 0x7a 0x00`, is a compatibility trap, deliberately.** It occupies the
bytes an older reader would parse as the metaindex handle's two varints. `0x3e` is a single-byte varint
for 62 and `0x00` is a single-byte varint for 0, so an old reader decoding a new footer gets
`metaindex_handle = (offset 62, size 0)` and `index_handle = (offset 122, size 0)`. The comment calls
these *"surely invalid (size 0) handles if interpreted as older version"* and adds the real reason:
*"Helps ensure a corrupted format_version doesn't get us far with no footer checksum."* §5.6 executes
that path and gets exactly offset 62, size 0.

**`base_context_checksum` is the feature.** `ChecksumModifierForContext`
([`format.h` L154-L180](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L154-L180))
turns the pair (file, offset) into a 32-bit value that is added to every block checksum in the file:

```cpp
uint32_t all_or_nothing = uint32_t{0} - (base_context_checksum != 0);
uint32_t modifier = base_context_checksum ^ (Lower32of64(offset) + Upper32of64(offset));
return modifier & all_or_nothing;
```

The branchless disable is commented as a measured choice — *"benchmarking shows measurable performance
penalty"* for the obvious early return. The documented properties are worth reading as a specification
rather than as folklore: the modifier preserves the base's entropy exactly, collides for nearby offsets
only when the offsets are equal or at least 4 billion apart, distinguishes `o + j·2³²` from `o + k·2³²`
so that *aligned* misplacement still fails, and avoids linearly correlated matches between two files.
The base is drawn once per file in `Rep`'s constructor, from a thread-local PRNG, in a `do/while` that
rejects zero
([`block_based_table_builder.cc` L2043-L2052](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L2043-L2052)).
Zero is reserved as the sentinel for "feature off", which is why `DecodeFrom` rejects a footer whose
`ChecksumModifierForContext(base, 0)` comes out zero.

### 3.4 Part 3 and the magic numbers

| Magic | Value | Note |
|---|---|---|
| `kBlockBasedTableMagicNumber` | `0x88e241b785f4cff7` = 9863518390377041911 | leading 64 bits of `echo rocksdb.table.block_based \| sha1sum` ([`block_based_table_builder.cc` L281-L289](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L281-L289)) |
| legacy block-based | `0xdb4775248b80fb57` | **read support removed**; its only remaining use is a targeted error message telling you to load with RocksDB ≥ 4.6.0 and < 11.0.0 and run a full compaction ([`format.cc` L427-L432](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L427-L432)) |
| `kLegacyPlainTableMagicNumber` | — | the **only** magic for which `IsLegacyFooterFormat()` is true, and therefore the only route to a 48-byte footer ([`format.cc` L201-L203](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L201-L203)) |

Lesson 01 read `table_magic_number: 9863518390377041911` out of `sst_dump` and had no reason to convert
it. It is `0x88e241b785f4cff7`, and it appears in the measured dumps of §5 as the little-endian byte
string `f7 cf f4 85 b7 41 e2 88` — which is the single most useful 8-byte string to recognise when
staring at an unknown file.

## 4. What `format_version` buys, and what it costs

### 4.1 The ladder at the pin

| fv | Added | Readable by | Footer shape |
|---|---|---|---|
| 0, 1 | — | **no longer supported** for block-based | 48 / 53 |
| 2 | LZ4/BZip2/Zlib compressed-block encoding | ≥ 3.10 | handles |
| 3 | index-block key encoding | ≥ 5.15 | handles |
| 4 | index-block value encoding | ≥ 5.16 | handles |
| 5 | faster/more accurate Bloom schema | ≥ 6.6.0 | handles |
| **6** | **footer checksum + context checksums** | ≥ 8.6.0 | **record** |
| 7 | custom `CompressionManager` names | ≥ 10.4.0 | record |
| 8 | `optimize_key_common_prefix`, `super_block_alignment_size`, future opt-in guards | ≥ 11.10.0 | record |

Source: [`include/rocksdb/table.h` L778-L824](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/table.h#L778-L824).
At the pin, `format_version = 7` is the **default** and 8 is `kLatestSupportedFormatVersion`; the header
states the policy that produces that one-version lag — a new version becomes the default only after
"thorough production validation" and ≥ 6 months, so that a downgrade path exists for anyone who upgrades
twice a year. In 8.9.1 the default is **5** and 6 is the ceiling, which is why lesson 01's `sst_dump`
reported `format version: 5` without anybody asking for it.

Read and write minimums are **separate constants**, `kMinSupportedBbtFormatVersionForRead` and
`...ForWrite`, both 2 at the pin, with a `static_assert` that write ≥ read and a comment prescribing the
order of a deprecation: raise write first, then raise read **no sooner than six months later**
([`format.h` L187-L204](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L187-L204)).
That is one of the few places in this codebase where a compatibility policy is expressed as code rather
than as a release note.

### 4.2 Version 6 evicted the index handle

The footer's class comment argues that the index handle *"can easily go in metaindex block"*, and at
`format_version` ≥ 6 it does. `FooterBuilder::Build` ignores the `index_handle` argument entirely in the
fv ≥ 6 branch, and `DecodeFrom` sets `index_handle_ = BlockHandle::NullBlockHandle()` with the comment
`// Mark unpopulated`
([`format.cc` L537-L538](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L537-L538)).
The predicate `FormatVersionUsesIndexHandleInFooter(version)` — the only `version < 6` test in a block of
`version >= N` tests — is how the rest of the codebase asks which regime it is in
([`format.h` L248-L251](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L248-L251)).

This is a real trade, not a tidy-up. The index handle used to be reachable in one read of the last 53
bytes; now it costs a second read, of the metaindex block, before the index can be located at all.
What was bought is 40 bytes of fixed-width slack repurposed into a checksummed record. §5.3 measures the
cost precisely: **23 bytes of file, and one extra block read.**

### 4.3 Version 8 did not move a field; it changed what one means

`FormatVersionUsesMetaindexGap`
([`format.h` L273-L282](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L273-L282))
splits the 4-byte metaindex-size field into **low 16 bits = size, high 16 bits = gap**, where the gap is
the number of bytes between the end of the metaindex block (trailer included) and the start of the
footer, reserved for future file-checksum data. Below 8, the whole 32 bits are the size and the
metaindex is asserted adjacent to the footer. `Build` enforces the new ceilings explicitly, returning
`NotSupported("Metaindex block size > 64KB with format_version >= 8")` and
`NotSupported("Gap between metaindex block and footer > 64KB")`
([`format.cc` L353-L370](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L353-L370)).

**No production writer emits a gap yet.** `BlockBasedTableBuilder::WriteFooter` only inserts one behind a
`TEST_SYNC_POINT_CALLBACK` named `WriteFooter:MetaindexGap`, with the comment *"no production writer
emits one yet"* and *"compiled out in release builds"*
([`block_based_table_builder.cc` L3781-L3808](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L3781-L3808)).
So fv8's gap is a reservation whose *reader* is shipped and whose *writer* is a test hook — the
read-side-first discipline the read/write minimum constants formalise, applied to a single field.

### 4.4 Incompatible feature flags

Eight bytes, one bit defined: `kFooterFeatureRequireUserDefinedIndex`
([`format.h` L298-L301](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L298-L301)),
set by `WriteFooter` when `GetEffectiveIndexMode() == IndexMode::kCustomOnly`. Readers reject any bit
they do not know, with `NotSupported("File uses unsupported incompatible footer features: N")`. Setting
any flag at all requires fv ≥ 6, enforced in `Build` with `InvalidArgument`. This is the clean
counterpart to the extended-magic trick: fv ≥ 6 readers get a *named* refusal, fv < 6 readers get
garbage handles — and the extended magic exists precisely because there was no way to give the second
group anything better.

## 5. Measurements

Four SSTs, all written by **8.9.1** with `compression = kNoCompression`, `checksum = kCRC32c`,
`disable_auto_compactions = true`, a 10-bit Bloom filter, `block_restart_interval = 16`, and the same
200 keys (`key000000`…`key000199` → `value000000`…). Per playbook trap (R4), the program printed
`GetLatestSequenceNumber()` before each flush: **200**, for 200 accepted `Put`s, every time.

| DB | `format_version` | SST size |
|---|---|---|
| `db_fv5` | 5 | 6,158 |
| `db_fv5b` | 5 | 6,158 |
| `db_fv6` | 6 | 6,181 |
| `db_fv6b` | 6 | 6,181 |

### 5.1 The `format_version` 5 footer, decoded

`od -A d -t x1z -v -j 6105 db_fv5/000009.sst` (file size 6,158; footer offset 6,105):

```
0006105 01 83 2f 51 c2 27 29 00 00 00 00 00 00 00 00 00  >../Q.').........<
0006121 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  >................<
0006137 00 00 00 00 00 00 00 00 00 05 00 00 00 f7 cf f4  >................<
0006153 85 b7 41 e2 88                                   >..A..<
```

| Bytes | Hex | Decode |
|---|---|---|
| 6105 | `01` | checksum type 1 = `kCRC32c` |
| 6106-6107 | `83 2f` | varint64 → `0x03 \| (0x2f << 7)` = **6019** — metaindex offset |
| 6108 | `51` | varint64 → **81** — metaindex size |
| 6109-6110 | `c2 27` | varint64 → `0x42 \| (39 << 7)` = **5058** — index offset |
| 6111 | `29` | varint64 → **41** — index size |
| 6112-6145 | 34 × `00` | padding, unchecked, ignored |
| 6146-6149 | `05 00 00 00` | `format_version` = 5 |
| 6150-6157 | `f7 cf f4 85 b7 41 e2 88` | magic `0x88e241b785f4cff7` |

**Six bytes of payload in a forty-byte field.** Both handles check out against the chaining rule of §2:
metaindex ends at `6019 + 81 + 5 = 6105`, which is the footer offset — the adjacency that fv < 8
*asserts* rather than encodes. The index handle's `41 + 5 = 46` is exactly `sst_dump`'s reported
`index block size (user-key? 1, delta-value? 1): 46`.

### 5.2 The `format_version` 6 footer, decoded and its checksum independently recomputed

`db_fv6` (size 6,181; footer offset 6,128) and `db_fv6b` (identical input, same size):

```
fv6   0006128 01 3e 00 7a 00 c1 71 51 2c db f0 da 13 68 00 00
      0006144 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
      0006160 00 00 00 00 00 00 00 00 00 06 00 00 00 f7 cf f4
      0006176 85 b7 41 e2 88

fv6b  0006128 01 3e 00 7a 00 3e 45 6b 6d 0c c4 fa 0a 68 00 00
      0006144 ... identical ...
```

| Bytes | fv6 | Decode |
|---|---|---|
| 6128 | `01` | `kCRC32c` |
| 6129-6132 | `3e 00 7a 00` | extended magic ✓ |
| 6133-6136 | `c1 71 51 2c` | footer checksum = `0x2c5171c1` |
| 6137-6140 | `db f0 da 13` | `base_context_checksum` = `0x13daf0db` |
| 6141-6144 | `68 00 00 00` | metaindex size field = **104** |
| 6145-6160 | 16 × `00` | reserved |
| 6161-6168 | 8 × `00` | `incompatible_features` = 0 |
| 6169-6172 | `06 00 00 00` | `format_version` = 6 |
| 6173-6180 | `f7 cf f4 85 b7 41 e2 88` | magic |

The metaindex handle is **not stored**; it is *derived*, by
`metaindex_end = footer_offset - GetBlockTrailerSize() - gap` then
`BlockHandle(metaindex_end - size, size)`
([`format.cc` L525-L535](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L525-L535)):
`6128 - 5 - 0 = 6123`, so the handle is `(6019, 104)`. **Same offset as the fv5 file, 23 bytes larger.**

Then the part that makes this a measurement rather than a reading. `verify.py` implements CRC-32C
(Castagnoli, reflected, poly `0x82F63B78`), RocksDB's `crc32c::Mask` as
`((crc >> 15) | (crc << 17)) + 0xa282ead8`, and `ChecksumModifierForContext`, in Python, from the
source — then recomputes the stored footer checksum from the 53 bytes with bytes `+5..+8` zeroed:

```
--- db_fv6/000009.sst   size=6181  footer_offset=6128  format_version=6  magic=0x88e241b785f4cff7
    ext_magic             = 3e 00 7a 00  (expect 3e 00 7a 00)
    stored footer cksum   = 0x2c5171c1
    base_context_checksum = 0x13daf0db
    modifier(base,6128)   = 0x13dae72b
    recomputed            = 0x2c5171c1   MATCH=True
    metaindex size field  = 104  -> handle(offset=6019, size=104), end=6123
    incompatible_features = 0
    reserved 16B all zero = True
--- db_fv6b/000009.sst  size=6181  footer_offset=6128  format_version=6  magic=0x88e241b785f4cff7
    stored footer cksum   = 0x6d6b453e
    base_context_checksum = 0x0afac40c
    modifier(base,6128)   = 0x0afad3fc
    recomputed            = 0x6d6b453e   MATCH=True
```

So the stored value really is
`Mask(CRC32C(footer with checksum field zeroed)) + (base ^ footer_offset)`, with the addition wrapping
mod 2³². Note `modifier(0x13daf0db, 6128) = 0x13dae72b`: `6128 = 0x17f0`, and
`0xf0db ^ 0x17f0 = 0xe72b`, so at offsets below 4 GiB the modifier is just `base ^ offset` — the
`Lower32 + Upper32` fold only starts to matter past 4 GiB, which is also the regime the documented
collision bound (`|o1-o2| >= 4 billion`) is about.

The same arithmetic was then applied one level down, to the **metaindex block's own** 5-byte trailer in
`db_fv6b` (offset 6019, size 104, trailer at 6123):

```
fv6b metaindex stored crc                 = 2869493485
true Mask(CRC32C(payload + compression byte)) = 2685283166
stored - modifier(base_fv6b, 6019)        = 2685283166   <- exact match
```

That is item 04's mechanism, confirmed a day early: **a block checksum is the ordinary masked CRC of
`payload || compression_byte`, plus the file's context modifier for that block's offset.**

### 5.3 Where the 23 bytes went

`od` of the metaindex block in each file, `6019` to the footer:

```
fv5  0006019 00 25 04 66 75 6c 6c 66 69 6c 74 65 72 2e 72 6f  >.%.fullfilter.ro<
     0006035 63 6b 73 64 62 2e 42 75 69 6c 74 69 6e 42 6c 6f  >cksdb.BuiltinBlo<
     0006051 6f 6d 46 69 6c 74 65 72 b8 25 85 02 00 12 04 72  >omFilter.%.....r<
     0006067 6f 63 6b 73 64 62 2e 70 72 6f 70 65 72 74 69 65  >ocksdb.propertie<
     0006083 73 f0 27 8e 07 00 00 00 00 2c 00 00 00 02 00 00  >s.'......,......<
     0006099 00 00 0a 20 d5 ad                                >... ..<

fv6  ... same 44 bytes ...
     0006051 6f 6d 46 69 6c 74 65 72 b8 25 85 02 00 0d 03 72  >omFilter.%.....r<
     0006067 6f 63 6b 73 64 62 2e 69 6e 64 65 78 c2 27 29 00  >ocksdb.index.').<
     0006083 12 04 72 6f 63 6b 73 64 62 2e 70 72 6f 70 65 72  >..rocksdb.proper<
     0006099 74 69 65 73 f0 27 8e 07 00 00 00 00 2c 00 00 00  >ties.'......,...<
     0006115 3f 00 00 00 03 00 00 00 00 b6 12 e9 b3           >?............<
```

Decoded with lesson 01's §5.3 block grammar — `(shared, non_shared, value_length)` varint triple, key
bytes, value bytes, then the restart array and `num_restarts`, then the 5-byte trailer:

| # | triple | key | value | bytes |
|---|---|---|---|---|
| 1 | `00 25 04` | `fullfilter.rocksdb.BuiltinBloomFilter` (37) | `b8 25 85 02` → **(4792, 261)** | 44 |
| 2 (fv6 only) | `00 0d 03` | `rocksdb.index` (13) | `c2 27 29` → **(5058, 41)** | 19 |
| 3 | `00 12 04` | `rocksdb.properties` (18) | `f0 27 8e 07` → **(5104, 910)** | 25 |

- fv5: payload `44 + 25 = 69`, restarts `[0, 44]` + `num_restarts = 2` → `69 + 8 + 4 = 81` ✓
- fv6: payload `44 + 19 + 25 = 88`, restarts `[0, 44, 63]` + `num_restarts = 3` → `88 + 12 + 4 = 104` ✓
- **104 − 81 = 23 = 19 (the entry) + 4 (one more restart slot)** = the whole file-size difference.

And the fv6 `rocksdb.index` entry decodes to **(5058, 41)** — *the identical handle the fv5 file stores
in its footer*. The migration is now fully accounted for, byte for byte, in both directions.

Two bonuses fall out of the same dump. The chain `data 0..4791 → filter (4792, 261) → index (5058, 41)
→ properties (5104, 910) → metaindex (6019, 81|104) → footer` closes exactly, every hop using
`next = offset + size + 5` — the only exception being filter→index, where `4792 + 261 + 5 = 5058` ✓ too.
And the metaindex restart interval is plainly **1** (a restart at every entry), not the
`block_restart_interval = 16` configured for data blocks — meta blocks are tiny and indexed densely.

### 5.4 The footer is deterministic at fv5 and unique at fv6

Two SSTs built from identical input, in separate DBs:

| Comparison | Result |
|---|---|
| `db_fv5` vs `db_fv5b`, whole file | **differ at byte 5464** — inside the properties block (DB session identity, unique ID) |
| `db_fv5` vs `db_fv5b`, last 53 bytes | **byte-identical** |
| `db_fv6` vs `db_fv6b`, last 53 bytes | differ at footer bytes **5, 6, 7, 8, 9, 10, 11, 12** — and nowhere else |

Footer bytes 5-8 are the footer checksum, 9-12 the `base_context_checksum`. That eight-byte window is
the entire difference. **At fv5 two files with the same contents have the same footer, so a footer (and
every block checksum under it) is interchangeable between them. At fv6 they are not, by construction.**
Which is the next experiment.

### 5.5 Flipping one padding byte: the same position, two verdicts

One byte XORed with `0xFF`, at footer offset `+20` in each file — padding in the fv5 layout, reserved
in the fv6 layout:

| File | Byte flipped | `sst_dump --command=scan` |
|---|---|---|
| fv5 copy | file offset 6125 (`0x00` → `0xFF`) | **reads perfectly**: `'key000000' seq:1, type:1 => value000000` … |
| fv6 copy | file offset 6148 (`0x00` → `0xFF`) | `Corruption: Footer at 6128 checksum mismatch` |

This is the clearest single statement of what version 6 bought. It also corrects a reading of the source
comment: part 2's 16 reserved bytes are described as *"16 bytes of unchecked reserved padding"*
([`format.cc` L541](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L541)),
and **"unchecked" there means "not interpreted", not "not protected"** — `DecodeFrom` computes the
checksum over all 53 bytes before it parses any of them, zeroing only the checksum field itself
([`format.cc` L479-L490](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L479-L490)).
At fv5, "ignored" means ignored.

### 5.6 Four ways to break a footer, and exactly which guard fires

| Mutation | Observed |
|---|---|
| fv6 footer, `format_version` byte `06` → `05` | `Corruption: block checksum mismatch: stored = 2324982206, computed = 1383945041, type = 1 ... offset 62 size 0` |
| fv5 footer, `format_version` byte `05` → `06` | `Corruption: Bad extended magic number: 0x832F51C2` |
| fv6 footer, `format_version` byte → `09` | `Corruption: Corrupt or unsupported format_version: 9` |
| fv6 file truncated by **1 byte** | `Corruption: Corrupt or unsupported format_version: 1536` |
| fv6 file, footer replaced by `db_fv6b`'s footer | `Corruption: block checksum mismatch ... offset 6019 size 104` |

Five results, five distinct lessons.

1. **The extended magic does its job, numerically.** Downgrading the version makes the fv5 branch parse
   `3e 00 7a 00` as two handles, and the reader lands on **`offset 62 size 0`** — the exact invalid
   handle the source comment predicts. Note also the message says `stored =`, not
   `stored(context removed) =`: with the file now read as fv5, `base_context_checksum` is treated as 0,
   the `all_or_nothing` mask zeroes the modifier, and **the error string itself tells you which checksum
   regime the reader thinks it is in.**
2. **The trap is symmetric.** Upgrading an fv5 footer's version puts the metaindex handle's varints
   (`83 2f 51 c2`) where the extended magic belongs, and the reader names them: `0x832F51C2`.
3. **Version validation precedes checksum verification.** `DecodeFrom` parses `format_version` and calls
   `IsSupportedFormatVersionForRead` *before* it computes the footer checksum
   ([`format.cc` L458-L465](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L458-L465)).
   Version 9 would also have failed the checksum; the version error is what surfaces.
4. **The magic number is enforced *indirectly*.** Truncating one byte shifts the window: the 4 bytes
   before the last 8 become `00 06 00 00` = `0x600` = **1536**, which is what the error reports. The
   magic is now wrong too — but `DecodeFrom` only compares it when the caller passes
   `enforce_table_magic_number != 0`, and `sst_dump` does not. The actual gate is
   `IsSupportedFormatVersionForRead(magic, version)`, whose `switch` over magic numbers ends in
   `else { return false; }` ([`format.h` L206-L219](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L206-L219)).
   **An unknown magic is rejected as an unsupported `format_version`.** That is a confusing message for
   a real corruption, and it is the one thing in this lesson that looks like a reportable rough edge.
5. **A transplanted footer passes, and then every block fails.** The footer swap is self-consistent —
   same offset, same length, its own checksum valid — so footer decode succeeds, and the failure moves
   one level down to the metaindex block, whose bytes are *byte-identical between the two files*
   (verified) and whose checksum nonetheless no longer verifies. This is the misplacement scenario
   `format_version` 6 was written for, reproduced in three lines of Python.

**One unexplained observation, stated rather than smoothed over.** For mutation 5, `sst_dump` printed
`stored(context removed) = 2522806869, computed = 2688777925`. My own arithmetic for that file and that
block gives `2536380309` and `2685283166`, and the same arithmetic reproduces the *uncorrupted* file's
stored checksum exactly (§5.2). A brute-force search over every contiguous byte range from offset
6010-6030 and length 95-120 produced nothing hashing to 2688777925. So the **verdict** (mismatch at the
metaindex) is established, and the two printed numbers are not: they appear to come from a read other
than the straightforward one, plausibly the `verify_and_reconstruct_read` retry path in
`ReadFooterFromFile` ([`format.cc` L680-L705](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L680-L705))
or `sst_dump`'s legacy fallback — the run's trailing output does show `Sst file format:
block-based(old version)` — but **that is a hypothesis and was not verified.**

## 6. The bootstrap order a reader must follow

```mermaid
flowchart TB
  subgraph FILE["SST file, written front to back"]
    direction LR
    D["data blocks<br/>0 .. 4791"] --> FL["filter<br/>(4792, 261)"]
    FL --> IX["index<br/>(5058, 41)"]
    IX --> PR["properties<br/>(5104, 910)"]
    PR --> MI["metaindex<br/>(6019, 104)"]
    MI --> FT["footer<br/>53 bytes @ 6128"]
  end

  START(["open: path + file size only"]) --> SZ{"size >= kMinEncodedLength (48)?"}
  SZ -- no --> E1["Corruption: file is too short"]
  SZ -- yes --> RD["read last min(size, 53) bytes<br/>into a 54-byte stack array"]
  RD --> M["magic := DecodeFixed64(last 8 bytes)"]
  M --> LEG{"IsLegacyFooterFormat(magic)?<br/>(plain table only)"}
  LEG -- yes --> P0["format_version := 0<br/>checksum := kCRC32c<br/>48-byte layout"]
  LEG -- no --> FV["format_version := DecodeFixed32(last 12 .. last 9)"]
  FV --> SUP{"IsSupportedFormatVersionForRead(magic, fv)?<br/>unknown magic falls through to false"}
  SUP -- no --> E2["Corruption: Corrupt or unsupported format_version"]
  SUP -- yes --> CT["part 1: checksum_type := input[0]<br/>reject unsupported type"]
  CT --> V6{"format_version >= 6?"}
  V6 -- no --> H["part 2: decode metaindex handle,<br/>then index handle; ignore padding"]
  V6 -- yes --> EM{"part 2 starts with 3e 00 7a 00?"}
  EM -- no --> E3["Corruption: Bad extended magic number"]
  EM -- yes --> CK["recompute checksum over all 53 bytes<br/>with bytes +5..+8 zeroed,<br/>then add modifier(base, footer_offset)"]
  CK --> CKQ{"equals stored?"}
  CKQ -- no --> E4["Corruption: Footer at N checksum mismatch"]
  CKQ -- yes --> DER["derive metaindex handle from<br/>footer_offset, trailer size, gap, size field<br/>index_handle := NULL"]
  DER --> FEAT{"unknown incompatible_features bits?"}
  FEAT -- yes --> E5["NotSupported: unsupported incompatible footer features"]
  FEAT -- no --> OK
  H --> OK(["footer decoded; read the metaindex next"])
  P0 --> OK
  OK --> MI
```

Three properties of that order are worth naming, because each one is a deliberate choice:

- **Magic before version before checksum.** The checksum cannot be computed until `checksum_type` is
  known, `checksum_type` is at a position that depends on the layout, and the layout depends on the
  version — so the version has to be trusted *before* it can be verified. The extended magic is the
  patch over that unavoidable ordering: it is four bytes of redundancy placed exactly where a
  misread version would land.
- **The footer's own offset is an input to its checksum.** `footer_offset` is derived as
  `input_offset + adjustment` where `adjustment = input.size() - 53`
  ([`format.cc` L465-L472](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L465-L472)),
  and is then folded in via the context modifier. A footer that is byte-perfect but at the wrong offset
  fails.
- **The size is cross-checked against the filesystem before anything is read.**
  `ReadFooterFromFileInternal` compares the caller's expected size against
  `GetFileSizeFromOpenFileOrPath` and returns `Corruption("Sst file size mismatch between expected ... and
  file system ...")` on disagreement
  ([`format.cc` L600-L617](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L600-L617)).
  During `DB::Open` that expected size comes from the MANIFEST, so a truncated or extended SST is caught
  by metadata, not by the footer. Outside that path — `sst_dump`, for instance — the expectation is the
  filesystem's own answer and the check is a tautology, which is why §5.6's truncation reached the
  version guard at all.

## Hands-On

Thirty seconds of setup, then every number above is reproducible.

```bash
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq rocksdb-tools librocksdb-dev
dpkg-query -W rocksdb-tools librocksdb-dev     # expect 8.9.1-2 on Ubuntu 24.04
```

**1 — Write one SST per footer dialect.** Compile with a bare `-lrocksdb`; the only options that matter
are `format_version`, `kNoCompression` (playbook trap R3 — Snappy makes `od` useless) and
`disable_auto_compactions` (trap R2 — a background compaction will rewrite the file under you).

```cpp
BlockBasedTableOptions t;
t.format_version = 5;              // then 6; 8.9.1 maxes out at 6
t.checksum = kCRC32c;
t.filter_policy.reset(NewBloomFilterPolicy(10, false));
o.compression = kNoCompression;
o.disable_auto_compactions = true;
o.table_factory.reset(NewBlockBasedTableFactory(t));
// 200 Puts, then FlushOptions{.wait = true}; print GetLatestSequenceNumber() first (trap R4)
```

**2 — Find and dump the footer.** `xxd` is not installed; `od` is.

```bash
f=db_fv6/000009.sst; sz=$(stat -c%s $f); od -A d -t x1z -v -j $((sz-53)) $f
```

*What to look for:* the last eight bytes are `f7 cf f4 85 b7 41 e2 88` in **every** block-based SST ever
written, and the four before them are the version. If those twelve bytes are not where you expect,
stop — you have the wrong offset, not a corrupt file.

**3 — Walk the file backwards with no index.** From the footer, derive the metaindex handle (fv6:
`offset = footer_offset - 5 - gap - size`), `od` that range, decode the
`(shared, non_shared, value_length)` triples, and follow each value's varint pair. Check every hop with
`next_block_start == offset + size + 5`.

*What to look for:* the chain must close on the footer offset exactly. An off-by-five means you used
`size` where you needed `size + kBlockTrailerSize`, which is the single most common error in this
material.

**4 — Recompute the footer checksum yourself.** Implement CRC-32C, `Mask(crc) = ((crc >> 15) | (crc <<
17)) + 0xa282ead8`, and `modifier = base ^ (lower32(off) + upper32(off))`. Self-test the CRC against
`crc32c("123456789") == 0xE3069283` *before* trusting it. Then take the 53 bytes, zero bytes `+5..+8`,
and check `Mask(CRC32C(...)) + modifier(base, footer_offset) == stored`.

*What to look for:* an exact 32-bit match. A near-miss means you forgot the mask; a wrong-by-`base`
means you forgot the modifier; a value that is right for offset 0 and wrong otherwise means you passed
the wrong `footer_offset`.

**5 — The experiment that makes the version difference visible.** XOR `0xFF` into the byte at footer
offset `+20` in an fv5 copy and in an fv6 copy, then `sst_dump --file=... --command=scan --read_num=2`
on each.

*What to look for:* the fv5 file scans normally and the fv6 file reports `Footer at N checksum
mismatch`. Same byte position, same mutation, opposite verdicts — that is the whole of
`format_version` 6 in one diff.

**6 — Transplant a footer.** Build two fv6 DBs from identical input, confirm their footers differ in
exactly bytes 5-12, then overwrite one file's last 53 bytes with the other's.

*What to look for:* the footer still decodes; the failure appears at the **metaindex block**, whose
bytes you can verify are identical between the two files. Repeat the whole experiment at fv5 and the
two footers are byte-identical, so there is nothing to detect.

## Where This Breaks Down

- **Version 6 protects the footer and the block checksums; it does not protect the metaindex's
  *contents*.** The footer checksum covers 53 bytes. Everything the metaindex says — including, at
  fv ≥ 6, the index handle — is protected only by that block's own 4-byte CRC, with the context
  modifier. A 4-byte CRC over a 104-byte block is good; it is not a cryptographic guarantee, and
  RocksDB does not claim otherwise.
- **`base_context_checksum` is semi-random, not derived.** It comes from a thread-local PRNG, and the
  source carries an explicit TODO wishing it were *"guaranteed different for related files (e.g. use
  file number and db_session, for benefit of SstFileWriter)"*. Two files written in quick succession by
  the same process can in principle collide, and nothing detects it. The misplacement guarantee is
  probabilistic.
- **The fv8 gap field has a 64 KB ceiling in both halves, and the metaindex cap is a real regression in
  range.** Below fv8 the metaindex could be up to 4 GiB; at fv8 it is 65,535 bytes, enforced with
  `NotSupported`. A table with enough meta blocks — many property collectors, a large compression
  dictionary entry, a user-defined index — can be writable at fv7 and refused at fv8. Unverified in a
  running build (8.9.1 cannot write fv8).
- **Only one incompatible-feature bit is defined, and the mechanism cannot help old readers.** Any
  fv < 6 reader has no flags field to consult, so for the entire installed base below RocksDB 8.6.0 the
  "incompatible feature" signal degrades to the extended-magic garbage-handle path — a `Corruption`
  about block handles, not a message about features.
- **The magic number is checked only on request.** `enforce_table_magic_number` defaults to 0 throughout
  `ReadFooterFromFile`, so a file with a plausible version field and a wrong magic is rejected by
  `IsSupportedFormatVersionForRead`'s fall-through with a misleading message (§5.6, mutation 4). Callers
  that want "is this an SST at all?" answered properly have to pass the magic explicitly.
- **The footer cannot grow, and fv8 has already spent most of the slack.** Of part 2's 40 bytes, 16 are
  reserved padding and 8 are feature flags; the 4-byte metaindex field has already been split once. The
  next field that does not fit in those 16 bytes needs a 54-byte footer, and `kMaxEncodedLength` is
  baked into a stack array, a read size, and every reader shipped since 2011.

## Further Study

- [`table/format.cc` L233-L269](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L233-L269) — the 37-line layout comment, which is the actual specification and is shorter than any prose summary of it.
- [`table/format.h` L187-L304](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L187-L304) — the whole `FormatVersionUses*` predicate block read top to bottom: a compact history of what each version changed.
- [`include/rocksdb/table.h` L778-L824](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/table.h#L778-L824) — the version ladder with its "readable by" column, and the stated default-lag policy.
- [`table/block_based/block_based_table_builder.cc` L3781-L3833](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc#L3781-L3833) — `WriteFooter`, including the test-only metaindex gap and the `kCustomOnly` feature-flag decision.

## Next Steps

1. **Item 03 (the data block) should open at the restart array, not the triple** — lesson 01 already
   decoded the triple, and §5.3 above has now decoded three more entries plus two restart arrays
   (`[0, 44]` and `[0, 44, 63]`) and established that meta blocks use restart interval 1 regardless of
   `block_restart_interval`. The open question for item 03 is the *binary search* in `block.cc`, not the
   encoding.
2. **Item 04 can start from §5.2's verified block-checksum arithmetic** rather than re-deriving it:
   `Mask(CRC32C(payload || compression_byte)) + modifier(base, block_offset)`, confirmed against a real
   104-byte metaindex block. What is left for item 04 is the other three checksum types, the
   `ModifyChecksumForLastByte` trick that lets XXH3 avoid a streaming state
   ([`format.cc` L744-L805](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L744-L805)),
   and the decompression path.
3. **Item 05 inherits a decoded index handle and an unanswered question**: the fv8 value-delta escape
   (§2) exists to keep non-contiguous index entries off restart points. Measuring that needs an fv8
   writer, which 8.9.1 is not — so item 05 must either build from source or state the limit.
4. **Item 07 should verify the metaindex key set rather than assume it.** This run saw exactly three
   keys (`fullfilter.…`, `rocksdb.index` at fv6, `rocksdb.properties`) with a Bloom filter configured and
   no compression dictionary, no range deletions and no user collectors. The full key space is item 07's
   subject.
5. **Investigate the rough edge in §5.6 mutation 4 before item 08.** If an unknown magic really does
   surface as `Corrupt or unsupported format_version`, a two-line change in `DecodeFrom` — check the
   magic against the known set before parsing the version — would produce a far better diagnostic. That
   is candidate 2 for a RocksDB register file; per `TRACK.md`, start
   `tracks/rocksdb-registers.md` at three, not two.

## Sources

- [`table/format.h` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h) — read this run (633 lines)
- [`table/format.cc` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc) — read this run (913 lines)
- [`table/block_based/block_based_table_builder.cc` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_builder.cc) — read this run (4,235 lines)
- [`include/rocksdb/table.h` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/table.h) — read this run (1,329 lines)
- [Lesson 01 — The internal key](../2026-12-24-rocksdb-internal-key/README.md) — the block grammar and the two numbers this lesson explains
- [`tracks/rocksdb-run-playbook.md`](../../../tracks/rocksdb-run-playbook.md) — traps R1-R4, every one of which applied to this run

## Takeaways

- **An SST is read backwards because it is written forwards.** Every structure that describes another is behind it in the file, so the only possible entry point is a trailer whose length is a compile-time constant.
- **A pointer in this format is two varints and an inference.** `offset` and `size` are stored; the 5-byte block trailer is not, and `next = offset + size + 5` is what chains the file. The trailer size itself is inferred from the magic number, which makes the magic part of the address arithmetic rather than just an identity check.
- **`format_version` 6 is the clearest trade in the format.** It evicted the index handle from the footer (measured cost: 23 bytes and one extra block read) and spent the reclaimed fixed-width slack on a footer checksum and a per-file `base_context_checksum`. Same mutation, same byte: ignored at fv5, fatal at fv6.
- **"Unchecked" in that comment means "uninterpreted", not "unprotected".** The fv6 footer checksum covers all 53 bytes including the 16 reserved ones; only the checksum field itself is zeroed first.
- **A format version has to be trusted before it can be verified**, because it determines where the checksum lives. The extended magic `3e 00 7a 00` is four bytes of redundancy placed exactly where a misread version lands — and it decodes, by design, to a size-0 block handle.
- **Misplacement is caught by folding the file identity and the byte offset into every checksum.** A transplanted footer decodes cleanly and then every block under it fails, including blocks that are byte-identical between the two files.
