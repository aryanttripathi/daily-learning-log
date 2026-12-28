<!--
entry-meta
date: 2026-12-28
type: lesson
track: RocksDB
lesson: 05
category: Database Internals
title: Index blocks — the separator, the implied offset, and the two-level index
slug: rocksdb-index-blocks
-->

# Index blocks — the separator, the implied offset, and the two-level index

**2026-12-28 · RocksDB Track · Lesson 05 of 35**

## 0. Provenance

| | artefact | used for |
|---|---|---|
| **Source** | `facebook/rocksdb` @ **`3f56cbf4`** (v11.14.0 line) | every code claim, every permalink below |
| **Binary** | Ubuntu noble `rocksdb-tools` / `librocksdb-dev` **8.9.1-2** | every measured byte, every fixture, every reader verdict |

Every fixture this run is written with `format_version = 6`, `kNoCompression`, `kCRC32c`, via
`SstFileWriter` (traps R3, R5, R10). **What bridges the two versions for this lesson is stated
field by field in [§7](#7-the-blocks-own-footer-and-the-three-reserved-bits).** The short version:
the index *entry* encoding — separator, `shared`/`non_shared`, the `IndexValue` codec at
`format_version ≤ 7` — is byte-identical at 8.9.1 and at the pin, so every decode below is a real
measurement. The *block footer* is not: three of its four flag bits do not exist in 8.9.1, which is
exactly what makes 8.9.1 the right instrument for testing the pin's forward-compatibility claims.

Two results are **transcriptions, not measurements**, and are labelled where they appear:
§9's interpolation-search probe counts and coefficient-of-variation figures are the pin's
algorithms ([`block.cc` L1142-L1427](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1142-L1427),
[`block_builder.cc` L580-L615](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L580-L615))
re-implemented in Python and run over **separator arrays decoded from real 8.9.1 bytes**. 8.9.1 has
neither `kInterpolation` nor `uniform_cv_threshold`, so a pin build is the only way to turn those
into timings. The inputs are real; the probe counts are the algorithm's, counted by the transcription.

## Where This Fits

- **Lesson 04** ([the block trailer and `block_fetcher.cc`](../2026-12-27-rocksdb-block-trailer-block-fetcher/README.md))
  ended owing item 05 a debt: its trailer-parse walk recovered every block boundary in a file *with
  no index at all*, but **could not decode the index block**, because the index values are
  delta-encoded. §4 decodes them, and §4.4 checks the decode against that walk block for block.
- **Lesson 03** ([the data block](../2026-12-26-rocksdb-data-block/README.md)) established the
  entry encoding, the restart array, `BinarySeekRestartPointIndex` and the four decoder functors
  (`DecodeEntry` / `DecodeKey` / `DecodeKeyV4` / `DecodeEntryV4`). **None of it is re-derived here.**
  An index block reuses all of it; what differs is four things, and only those four are the subject.
- **This lesson** adds: which key goes in an index entry and how short it is allowed to be; why the
  block *offset* is never stored; why `index_block_restart_interval` is 1 when
  `block_restart_interval` is 16; the block's own 4-byte footer and its three reserved bits; the
  two-level index as a builder, a layout and two different reader implementations; and the
  `is_uniform` / interpolation-search mechanism that spends lesson 03's unspent `kGuardLen = 8` and
  `kMaxPoorSearches = 8`.
- **It sets up** item 06 (filters — the coupled partition cut measured in §8.3 is half of that
  story, and `decouple_partitioned_filters` is the other half), item 07 (meta blocks and the
  properties this lesson reads), and item 08 (`Open()` — §8.4 measures what a partitioned index
  costs at open and hands over the condition that governs it).

## 1. An index block is a data block with four differences

A RocksDB index block is built by the same `BlockBuilder` as a data block and parsed by the same
`Block` as a data block. Everything lesson 03 established about entry layout, prefix compression,
the restart array and binary search over restarts holds unchanged. Four things differ, and the whole
lesson is those four:

| | data block | index block |
|---|---|---|
| **key** | the internal key, verbatim | a *separator*: any key `≥` the block's last key and `<` the next block's first key, usually shortened, and usually with the 8-byte internal trailer **stripped** (§3) |
| **value** | the user value, length-prefixed | an `IndexValue`: a `BlockHandle` whose **offset is not stored** (§4) |
| **`value_length` field** | present | **absent** at `format_version ≥ 4` — the value's length is self-describing ([`block_builder.cc` L10-L36](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L10-L36), NOTE1) |
| **restart interval** | `block_restart_interval = 16` | `index_block_restart_interval = 1` ([`table.h` L418](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/table.h#L418)) — §5 is why |

Measured on a 400-key fixture (`A_flat.sst`, 23,622 bytes, 23 data blocks), the index block is
**442 bytes of payload** — 1.9% of the file. The properties block reports it as 447, which is
442 + 5: the index size property counts the block trailer. That is the free cross-check trap (R6)
already named, and it held.

```
  rocksdb.index.size                   = 447        # 442 payload + 5 trailer
  rocksdb.num.data.blocks              = 23         # == entries decoded in §4.2
  rocksdb.index.key.is.user.key        = 1          # separators carry no seqno (§3.2)
  rocksdb.index.value.is.delta.encoded = 1          # the value codec is on (§4.1)
  rocksdb.block.based.table.index.type = 0x00000000 # kBinarySearch
```

## 2. The four index types, and which object each one is

`IndexBuilder::CreateIndexBuilder`
([`index_builder.cc` L26-L78](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.cc#L26-L78))
is a four-case switch, and only two of the cases produce a distinct class:

| `IndexType` | value | builder | what it writes |
|---|---|---|---|
| `kBinarySearch` | `0x00` | `ShortenedIndexBuilder` ([L227](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h#L227)) | one block of (separator → handle) |
| `kHashSearch` | `0x01` | `HashIndexBuilder` ([L555](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h#L555)) | a `ShortenedIndexBuilder` **plus** a prefix→restart-range side block; asserts `index_block_restart_interval == 1` |
| `kTwoLevelIndexSearch` | `0x02` | `PartitionedIndexBuilder` ([L697](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h#L697)) | N leaf index blocks + one top-level index block over them (§8) |
| `kBinarySearchWithFirstKey` | `0x03` | `ShortenedIndexBuilder` with `include_first_key = true` | same, but each value also carries the block's **first** internal key |

So the hierarchy is thinner than the enum suggests: `HashIndexBuilder` *contains* a
`ShortenedIndexBuilder`, `PartitionedIndexBuilder` *creates one per partition*
([`MakeNewSubIndexBuilder`, L190-L224](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.cc#L190-L224)),
and `kBinarySearchWithFirstKey` is the same class with one boolean flipped. **There is exactly one
index-entry encoder in RocksDB**, and §4 is it.

Measured cost of `include_first_key`, decoded from two fixtures identical but for the index type,
400 keys, `kNoShortening`: the index block goes from **446 bytes to 860** — **+414, or +93%**.
`table.h`'s own estimate is "2x or more"
([L314-L324](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/table.h#L314-L324)),
and that is what it costs. Worth noting what the extra bytes are: entry 0's embedded first key
decodes to `b'key000000\x01\x00\x00\x00\x00\x00\x00\x00'` — a **full 17-byte internal key**,
seqno 0, `kTypeValue`. The separator in the same entry is a bare 9-byte user key. **One index entry
can carry both key flavours at once**, which is why `IndexValue::DecodeFrom` takes `have_first_key`
as a parameter rather than inferring it.

## 3. The separator: the loosest key that still works

### 3.1 Three shortening modes, measured

`GetSeparatorWithSeq`
([`index_builder.h` L270-L311](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h#L270-L311))
picks the separator. For every block but the last it calls `FindShortestInternalKeySeparator`
([`index_builder.cc` L81-L104](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.cc#L81-L104));
for the last block, under `kShortenSeparatorsAndSuccessor`, it calls `FindShortInternalKeySuccessor`
([L106-L123](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.cc#L106-L123)).

Three fixtures, identical in every other respect, 400 keys `key000000`…`key000399`, 23 data blocks:

| `index_shortening` | index payload | separator bytes | separators actually shortened | last separator |
|---|---|---|---|---|
| `kNoShortening` | 446 B | 207 | 0 / 23 | `key000399` |
| `kShortenSeparators` *(default)* | **442 B** | 203 | **4 / 23** | `key000399` |
| `kShortenSeparatorsAndSuccessor` | 434 B | 195 | 5 / 23 | **`l`** |

**The default saves four bytes out of 446 — 0.9%.** Only 4 of 23 separators got shorter, each by
exactly one byte: `key000089` → `key00009`, `key000179` → `key00018`, `key000269` → `key00027`,
`key000359` → `key00036`. That is not a quirk of this data, it is `FindShortestSeparator`'s
contract: it can only shorten at a position where the two keys' bytes differ by **more than one**,
which for zero-padded decimal keys happens only at a digit-carry boundary. For a key space of UUIDs
or hashes it fires on nearly every block; for monotonic IDs it almost never does. **If you are
reasoning about index size, the shortening mode is a function of your key shape, not of the option.**

### 3.2 The eight bytes that usually are not there

`rocksdb.index.key.is.user.key = 1` on all six fixtures, and the decode confirms it: a 9-byte
separator for a 9-byte user key, with no 8-byte trailer. `ShortenedIndexBuilder` keeps **two**
block builders side by side — `index_block_builder_` (internal keys) and
`index_block_builder_without_seq_` (user keys) — and feeds both on every `AddIndexEntryImpl`
([L333-L386](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h#L333-L386)),
then throws one away at `Finish`. The flag that decides which survives starts as
`format_version <= 2`
([L260](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h#L260)),
i.e. **false for anything modern**, and is only latched to true if some boundary pair genuinely
needs the sequence number to be separated. **At 17 bytes per internal key against 9 per user key,
this is a 47% cut in separator bytes, and it is paid for by building the index twice.**

### 3.3 Why the last separator is the one that bites

Under `kShortenSeparatorsAndSuccessor` the last entry became the single byte **`l`** — `'k'+1`,
truncated. Every other separator in that block starts `key0000`. The block's common user-key prefix
therefore goes from 7 bytes to **zero**, because of one entry.

The pin states exactly this hazard in a 12-line comment at
[`index_builder.h` L289-L300](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h#L289-L300)
and fixes it by falling back to `kShortenSeparators` behaviour for that one entry when the
`format_version ≥ 8` common-prefix encoding is on. Measured on 8.9.1 bytes, the outlier is real and
is exactly as described. It also explains `table.h`'s otherwise cryptic warning on
`kInterpolation` — "*avoid `kShortenSeparatorsAndSuccessor`… shortening the successor can skew the
end key*" ([L338-L343](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/table.h#L338-L343)) —
because interpolation search reads `right_key` as a number, and `l` as a number is nothing like
`key001999`. §9 measures what that costs.

## 4. The value: a block handle with no offset in it

### 4.1 The codec

`IndexValue::EncodeTo`
([`format.cc` L103-L141](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L103-L141))
and `DecodeFrom`
([L143-L184](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L143-L184))
are the entire index value format. At `format_version ≤ 7`, with `use_value_delta_encoding` on,
there are exactly two cases:

| condition | bytes written |
|---|---|
| no previous handle (**`shared == 0`**, a restart point) | `varint64(offset) ‖ varint64(size)` |
| previous handle present (**`shared > 0`**) | `varsigned64(size − previous_size)` — **and nothing else** |

The offset in the second case is never written. The decoder recomputes it:

```cpp
const uint64_t contiguous_offset = previous_handle->offset() +
                                   previous_handle->size() +
                                   BlockBasedTable::kBlockTrailerSize;   // + 5
```

So a delta-encoded index entry asserts, structurally, that **data blocks are laid out back to back
with no gaps**. The writer asserts it too (`assert(handle.offset() == contiguous_offset)`,
[L130](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L130)).
That assumption is precisely what `format_version ≥ 8` had to buy its way out of: the escape
codepoint remaps genuine size deltas to `zigzag(delta) + 1` so that varint `0` is free to mean "a
full `BlockHandle` follows", which lets a non-contiguous handle stay an ordinary delta-encoded entry
instead of being forced to a restart
([`FormatVersionUsesValueDeltaEscape`, `format.h` L258-L268](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L258-L268)).
**8.9.1 cannot write that, and `format_version = 6` does not use it, so everything decoded below is
the legacy codec at both versions — identical bytes.**

### 4.2 The decode, to the byte

`A_flat.sst`, index block at offset 22103, 442 bytes, `index_block_restart_interval = 1`:

```
block footer: packed=0x00000017  num_restarts=23  restarts_off=346
restarts[0..7] = [0, 14, 29, 44, 59, 73, 88, 103] ...

 [ 0] @  0  sh=0 ns=9  R=Y  val=full      handle=(    0, 965)  key=key000017
 [ 1] @ 14  sh=0 ns=9  R=Y  val=full      handle=(  970, 966)  key=key000035
 [ 2] @ 29  sh=0 ns=9  R=Y  val=full      handle=( 1941, 966)  key=key000053
 [ 3] @ 44  sh=0 ns=9  R=Y  val=full      handle=( 2912, 965)  key=key000071
 [ 4] @ 59  sh=0 ns=8  R=Y  val=full      handle=( 3882, 965)  key=key00009     <- shortened
 ...
 [22] @330  sh=0 ns=9  R=Y  val=full      handle=(21352, 224)  key=key000399
```

**Every entry is a restart point**, so every value is a full `(offset, size)` pair and the delta
codec never fires — even though `rocksdb.index.value.is.delta.encoded = 1`. The entry at index 0
spans `[0, 14)`: 1 byte `shared=0`, 1 byte `non_shared=9`, 9 key bytes, 1 byte `varint(0)`,
2 bytes `varint(965)`. Fourteen. The next restart offset is 14. The arithmetic closes.

The handles chain exactly: `0 + 965 + 5 = 970`, `970 + 966 + 5 = 1941`, … and the last,
`21352 + 224 + 5 = 21581`, which is the **filter block's offset** as read independently from the
metaindex. The index covers the data region with no gap and no overlap.

### 4.3 Turn the restart interval up and the codec appears

The same 400 keys with `index_block_restart_interval = 8` (`B_flat_ir8.sst`):

```
block footer: num_restarts=3   restarts = [0, 49, 98]      payload = 158 bytes

 [ 0] @  0  sh=0 ns=9  R=Y  val=full       handle=(    0, 965)  key=key000017
 [ 1] @ 14  sh=7 ns=2  R=.  val=delta+1    handle=(  970, 966)  key=key000035
 [ 2] @ 19  sh=7 ns=2  R=.  val=delta+0    handle=( 1941, 966)  key=key000053
 [ 3] @ 24  sh=7 ns=2  R=.  val=delta-1    handle=( 2912, 965)  key=key000071
 [ 4] @ 29  sh=7 ns=1  R=.  val=delta+0    handle=( 3882, 965)  key=key00009
 ...
 [22] @137  sh=8 ns=1  R=.  val=delta-742  handle=(21352, 224)  key=key000399
```

**442 bytes → 158 bytes, a 64% cut, for 23 identical entries.** A restart entry costs 14-15 bytes;
a delta entry costs **5** (1 + 1 + 1-3 key bytes + 1 value byte). The size deltas are `+1`, `0`,
`-1` because block sizes cluster, and `-742` for the short final block. The offsets — every one of
them — are arithmetic, not storage.

### 4.4 Checked against lesson 04's blind walk

Lesson 04 showed that `stored == builtin(type, payload ‖ cmp_byte) + modifier(base, off)` has one
solution for the payload length, so a run can recover every block boundary **with no index at all**.
Running that walk over `[0, 21581)` of `A_flat.sst`, with the incremental CRC of trap (R9):

```
walk:         23 blocks, 250,699 trials, terminating exactly on 21581, 0.15 s
index decode: 23 blocks
IDENTICAL:    True
```

Twenty-three of twenty-three, offset and size, from two completely independent paths — one reading
the index, one reading nothing but 5-byte trailers. **Item 05's inherited debt is paid.**

## 5. Why `index_block_restart_interval` is 1

§4.3 showed a 64% saving sitting on the table. It is left there on purpose, and the reason is in
one line of the reader.

`IndexBlockIter::DecodeCurrentValue`
([`block.cc` L831-L874](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L831-L874))
decodes the value of the current entry against **`&decoded_value_.handle`** — its own previous
result, mutated in place:

```cpp
Status decode_s = decoded_value_.DecodeFrom(
    &v, have_first_key_,
    (value_delta_encoded_ && is_shared) ? &decoded_value_.handle : nullptr,
    value_delta_escape_);
```

There is no way to obtain entry *k*'s handle without having decoded entries *restart(k)…k-1* first.
Keys are prefix-compressed the same way, but a key can at least be reconstructed from the restart
key plus one hop; a handle cannot, because the offset is **not a delta against a stored value, it is
a running sum**. So the cost of a larger index restart interval is not a short key-rebuild — it is
a mandatory sequential value walk on the hot seek path, every seek, for every block the search
lands in.

Which is why the two intervals differ by 16×:

- a **data** block is searched once per read, and the linear scan after the binary search touches
  at most 16 entries whose values are plain byte ranges;
- an **index** block is searched once per read *per level*, and each step is a varint decode plus an
  addition that cannot be skipped.

**`index_block_restart_interval = 1` buys O(1) handle decode with 284 bytes per 23 blocks.** That is
the trade, and it is the reason the index block is the one block in RocksDB where every entry is a
restart point.

> A consequence worth holding on to for items 20 and 22: because every index entry is a restart
> point at the default, `BinarySeekRestartPointIndex` over an index block lands **exactly** on the
> answer and `skip_linear_scan` is irrelevant. Lesson 03's probe-set technique therefore has a
> sharper edge here than it did on data blocks.

## 6. A map of the whole index path

```mermaid
flowchart TB
  subgraph W["WRITE &mdash; block_based_table_builder.cc"]
    CIB["IndexBuilder::CreateIndexBuilder()<br/>index_builder.cc L26-L78"]
    SIB["ShortenedIndexBuilder<br/>two BlockBuilders:<br/>with-seq / without-seq"]
    PIB["PartitionedIndexBuilder<br/>one ShortenedIndexBuilder<br/>per partition"]
    SEP["GetSeparatorWithSeq()<br/>FindShortestInternalKeySeparator<br/>FindShortInternalKeySuccessor"]
    IVE["IndexValue::EncodeTo()<br/>format.cc L103-L141"]
    BB["BlockBuilder::Finish()<br/>+ ScanForUniformity() -> is_uniform"]
    CIB -->|"kBinarySearch / WithFirstKey"| SIB
    CIB -->|kTwoLevelIndexSearch| PIB
    PIB -->|MakeNewSubIndexBuilder| SIB
    SIB --> SEP
    SIB --> IVE
    SEP --> BB
    IVE --> BB
  end

  subgraph D["ON DISK"]
    LEAF["leaf index partitions<br/>(contiguous, key order)"]
    TOP["top-level index block<br/>last separator of each partition -> partition handle"]
    FTR["4-byte DataBlockFooter<br/>b31 hash | b30 RESERVED | b29 is_uniform | b28 sep_kv | b27..b0 num_restarts"]
    BB --> LEAF
    BB --> TOP
    BB --> FTR
  end

  subgraph R["READ &mdash; two different two-level iterators"]
    PIR["PartitionIndexReader::NewIterator<br/>partitioned_index_reader.cc L46-L108"]
    CD["CacheDependencies()<br/>reads EVERY partition, L113-L185"]
    TLI["TwoLevelIndexIterator<br/>two_level_iterator.cc L23-L212<br/>used when partition_map_ is full"]
    PII["PartitionedIndexIterator<br/>partitioned_index_iterator.cc<br/>used when it is not; owns a BlockPrefetcher"]
    IBI["IndexBlockIter::SeekImpl<br/>block.cc L410-L489"]
    BS["BinarySeekRestartPointIndex<br/>block.cc L950"]
    IS["InterpolationSeekRestartPointIndex<br/>block.cc L1142"]
    DCV["DecodeCurrentValue()<br/>delta applied against its OWN previous result"]
    TOP --> PIR
    PIR -->|"prefetch_all or pin_partition"| CD
    CD -->|"all-or-nothing partition_map_"| TLI
    PIR -->|otherwise| PII
    TLI --> IBI
    PII --> IBI
    IBI -->|kBinary| BS
    IBI -->|"kInterpolation, or kAuto and is_uniform"| IS
    BS --> DCV
    IS --> DCV
    LEAF --> TLI
    LEAF --> PII
  end
```

## 7. The block's own footer, and the three reserved bits

### 7.1 What the four bytes mean at the pin

Every `Block` — data, index, metaindex, properties, top-level filter — ends in a packed `uint32`
decoded by one shared `DataBlockFooter::DecodeFrom`
([`data_block_footer.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.h)):

| bits | meaning at the pin | in 8.9.1 |
|---|---|---|
| 31 | hash index present (`kDataBlockBinaryAndHash`) | **same** |
| 30 | **RESERVED** extended-metadata escape; no feature defines it; a set bit is rejected | *not masked off*, folded into `num_restarts` |
| 29 | `is_uniform` — the `kAuto` interpolation hint (§9) | *not masked off* |
| 28 | `separated_kv` — values stored in their own section | *not masked off* |
| 27..0 | `num_restarts`, capped at `kMaxNumRestarts = 2²⁸ − 1` | 31 bits of `num_restarts` |

The `format_version ≥ 8` **common-prefix** feature deliberately uses no bit at all: the prefix
occupies `[0, restarts[0])` and a non-zero `restarts[0]` self-signals it, because `restarts[0]` is
zero in every other block ever written. That is also the `restarts[0] != 0` signal lesson 03
tabulated as difference (c) — it is this, seen from the writer's side.

### 7.2 The pin's forward-compatibility claim, tested on the reader it is about

`data_block_footer.h`'s comment makes a specific, falsifiable prediction about old readers:

> *Bits 28-29 can be read by older versions of RocksDB and interpreted as an extremely large
> num_restarts, which will be caught as a corruption. Bit 30 is special because num_restarts is
> multipled by 4, causing overflow and the corruption check to be silently ignored.*

8.9.1 is exactly such an older reader. Setting one bit in `A_flat.sst`'s **index block** footer and
re-stamping the block checksum (trap R8) makes each prediction testable. The arithmetic 8.9.1 does
is `restart_offset = payload_size − (1 + num_restarts) × 4`, in 32-bit:

| forged bit | 8.9.1 reads `num_restarts` | `(1+n)×4 mod 2³²` | implied `restart_offset` | **8.9.1's actual verdict** |
|---|---|---|---|---|
| 28 `separated_kv` | 268,435,479 | 1,073,741,920 | 3,221,225,818 | `Open` OK, then **`Corruption: bad block contents`** on verify, scan and every seek |
| 29 `is_uniform` | 536,870,935 | 2,147,483,744 | 2,147,483,994 | `Open` OK, then **`Corruption: bad block contents`** on verify, scan and every seek |
| 30 RESERVED | 1,073,741,847 | **96** | **346** ← the *correct* value | see below |
| 31 hash index | 23 (legitimate bit) | 96 | 346 | **`SIGABRT`**, `Assertion 'num_buckets_ > 0' failed` in `data_block_hash_index.cc:80` |

Bits 28 and 29 behave exactly as documented. Bit 30 does not merely get "silently ignored":

```
bit30.sst   Open:            OK
bit30.sst   VerifyChecksum:  OK
bit30.sst   full scan:       400 entries, status=OK
bit30.sst   Seek("key000000") -> Segmentation fault
```

```
$ sst_dump --file=bit30.sst --command=verify
Process bit30.sst
Sst file format: block-based
The file is ok
```

**`sst_dump --command=verify` reports "The file is ok" on a file whose first `Seek` is a
segmentation fault.** The mechanism is arithmetic, not luck: `(1 + 1073741847) × 4` wraps to 96, so
`restart_offset` comes out at the genuinely correct 346 and passes the only sanity check 8.9.1 has,
while `num_restarts_` stays at 1,073,741,847. The binary search then computes
`mid = (0 + 1073741846 + 1)/2 ≈ 536,870,923` and reads `restart_offset + mid × 4` —
about 2.1 GB past the end of a 442-byte block.

Three things follow, and the third is the one that generalises:

1. **The pin closes this**: bit 30 is now rejected outright by the shared decoder, and
   `Block::Block` validates every restart offset for strict monotonicity and in-range-ness
   ([`block.cc` L1657-L1686](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1657-L1686))
   — lesson 03's difference (a), met again from the other direction.
2. **It cannot close it for anyone else**, which is the real reason `format_version = 8` gates the
   whole file rather than individual blocks: every reader built before the bit existed is the
   reader measured above.
3. **A clean scan plus a clean `VerifyChecksum()` is not a soundness check on the index.** Lesson 03
   found this for a corrupt restart array; it holds for a corrupt block footer too, and for the
   same reason — forward iteration walks `NextEntryOffset()` and never indexes the restart array,
   and `VerifyChecksum` checks CRCs, which are valid by construction once re-stamped.

This is **not** a contribution candidate: it is documented upstream and fixed at the pin. It is
recorded as a technique.

## 8. The two-level index

### 8.1 What the builder actually emits

`PartitionedIndexBuilder::Finish`
([`index_builder.cc` L325-L391](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.cc#L325-L391))
is a **coroutine written as a return code**. It returns `Status::Incomplete()` once per leaf
partition, each call handing back one finished leaf block in `index_blocks` and expecting the caller
to come back with that leaf's `BlockHandle` as `last_partition_block_handle`. Only when
`entries_` drains does it emit the top-level block and return `OK()`. The top-level entry for a
partition is keyed by `entries_.front().key` — **the last separator that partition contains** —
which is the single invariant the whole structure rests on.

Decoded from `C_partitioned.sst` (400 keys, `metadata_block_size = 512`, `partition_filters = true`):

```
TOP-LEVEL index @22680  size=43 B  num_restarts=2  entries=2
  [0] partition=(22224, 363)  lastkey=key000341
  [1] partition=(22592,  83)  lastkey=key000399

partition 0 @22224 size=363  entries=19  first=key000017  last=key000341  data blocks [0 .. 18441)
partition 1 @22592 size= 83  entries= 4  first=key00036   last=key000399  data blocks [18441 .. 21581)

top-level 43 B + leaves 446 B = 489 B           (flat index for the same keys: 442 B)
top-level key == that partition's last separator: True, both partitions
partitions contiguous: True      data blocks contiguous across partitions: True
```

22224 + 363 + 5 = 22592; 22592 + 83 + 5 = 22680. **The leaf partitions are laid out contiguously in
key order and the top-level block sits immediately after the last of them.** That layout is not
incidental — it is what lets `CacheDependencies` prefetch the entire set in one read
("*Index partitions are assumed to be consecuitive*",
[`partitioned_index_reader.cc` L145](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_reader.cc#L145),
typo upstream).

The overhead here is 47 bytes on 442, or **10.6%**, for two partitions. At scale it improves:
200,000 keys, `metadata_block_size = 4096`, no partitioned filters — 57 partitions, 228,932 B of
leaves plus 1,188 B of top level = 230,120 B, against **250,941 B flat**. Partitioning made the
index *8.3% smaller*, because each leaf re-bases its own prefix compression and restart array.

### 8.2 Who decides where a partition ends

`MaybeFlush`
([`index_builder.cc` L247-L263](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.cc#L247-L263)):

```cpp
bool do_flush = !sub_index_builder_->index_block_builder_.empty() &&
                (partition_cut_requested_ ||
                 flush_policy_->Update(index_key,
                                       EncodedBlockHandle(index_value).AsSlice()));
```

Two independent triggers. `flush_policy_` is a `FlushBlockBySizePolicy` over
`metadata_block_size`. `partition_cut_requested_` is a boolean that **something else** sets, via
`RequestPartitionCut()`
([L226-L228](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.cc#L226-L228)).

### 8.3 The something else is the filter, and it is measurable

`PartitionedFilterBlockBuilder::DecideCutAFilterBlock`
([`partitioned_filter_block.cc` L88-L105](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_filter_block.cc#L88-L105)):

```cpp
if (decouple_from_index_partitions_) {
  return added >= keys_per_partition_;
} else {
  if (added >= keys_per_partition_) {
    // Currently only index builder is in charge of cutting a partition. We
    // keep requesting until it is granted.
    partitioned_index_builder_->RequestPartitionCut();
  }
  return partitioned_index_builder_->ShouldCutFilterBlock();
}
```

In the default coupled mode **the filter never cuts itself** — it asks the index, and cuts only when
the index grants. The index grants on its next `MaybeFlush`, unconditionally, because
`partition_cut_requested_` short-circuits the size policy. So one `metadata_block_size` governs two
structures, and **whichever fills first dictates the geometry of both.**

Four fixtures, identical except for `partition_filters`:

| fixture | keys | `metadata_block_size` | `partition_filters` | partitions | leaf sizes | top-level |
|---|---|---|---|---|---|---|
| `G_part_nopf` | 400 | 512 | off | **1** | 442 | 24 B |
| `H_part_pf` | 400 | 512 | **on** | **2** | 363, 83 | 43 B |
| `J_part_nopf_4k` | 4,000 | 512 | off | **9** | 481, 498, 499, 498, 499, 498, 499, 498, 460 | 172 B |
| `K_part_pf_4k` | 4,000 | 512 | **on** | **12** | 363, 400×10, 83 | **243 B** |

Read the first two rows first. At 400 keys the index is 442 bytes — **under** the 512-byte budget —
so with filters unpartitioned it produces a single partition and the two-level index degenerates to
the flat one, byte for byte. Turn partitioned filters on and nothing about the index changes, yet it
splits 19/4. The cut came entirely from the filter.

Rows three and four show the same force at scale. Left to itself the index cuts at **25 entries /
~499 bytes** — right at the `FlushBlockBySizePolicy` boundary, which fires when the estimate after
the next entry would exceed 512 and the current size is already past
`512 × (100 − block_size_deviation)/100 = 460`. With partitioned filters the cuts arrive at
**20 entries / ~400 bytes**, 20% under the index's own budget: 12 partitions instead of 9, and a
top-level index **41% larger** (243 B vs 172 B).

> **Turning on `partition_filters` makes the partitioned index one third more fragmented and its
> top-level block 41% bigger, at the same `metadata_block_size`, for the same keys.** That cost is
> invisible in every option name involved. `decouple_partitioned_filters` is the pin's escape
> hatch; it does not exist in 8.9.1 at all (`grep` on `/usr/include/rocksdb/table.h`: no match), so
> this measurement is of the coupled path — which is the default at both versions. **Item 06 owns
> the decoupled half.**

### 8.4 What it costs at open

With `Options::statistics` and `BLOCK_CHECKSUM_COMPUTE_COUNT` as the coverage oracle (trap R10),
on 200,000-key files through `SstFileReader`:

| | `Open()` | `NewIterator()` | each `Seek()` |
|---|---|---|---|
| flat index, 11,112 entries, 250,941 B | **2** computes | +0 | **+1** |
| partitioned index, 57 partitions | **59** computes | +0 | **+1** |

The difference is **exactly 57**, the partition count. **Every leaf partition is read and
checksummed at open.** The seek is then free of index I/O because the partitions are pinned in `partition_map_`,
which is filled all-or-nothing, which is also why `PartitionIndexReader::NewIterator` takes the
`TwoLevelIndexIterator` branch rather than the `PartitionedIndexIterator` branch
([L62-L99](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_reader.cc#L62-L99)).

This is the opposite of what partitioning is for, and the condition that causes it is one line:

```cpp
const bool prefetch_all = prefetch_index_and_filter_in_cache ||
                          (level == 0 && !avoid_shared_metadata_cache);
```
([`block_based_table_reader.cc` L759-L760](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L759-L760);
`CacheDependencies` is called under `prefetch_all || pin_partition`, [L1999-L2002](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L1999-L2002).)

`SstFileReader` goes through the `prefetch_index_and_filter_in_cache = true` path, and so does
**every L0 file in a real DB**. Below L0, with `cache_index_and_filter_blocks = true` and default
pinning, `prefetch_all` is false and the partitions are genuinely lazy. Lesson 04 already published
that `prefetch_index_and_filter_in_cache` is a `NewTableReader` argument and not reachable from
options; this is the same gate seen from the other side. **Item 08 should settle the L1+ case by
measuring the same counter on a real DB with files below L0.**

### 8.5 Two readers for one structure

`PartitionIndexReader::NewIterator` builds one of two completely different objects:

| | `TwoLevelIndexIterator` | `PartitionedIndexIterator` |
|---|---|---|
| chosen when | `partition_map_` is non-empty (all partitions cached) | it is empty |
| file | [`two_level_iterator.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/two_level_iterator.cc) | [`partitioned_index_iterator.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_iterator.cc) |
| second level | an `IteratorWrapperBase` built by `state_->NewSecondaryIterator(handle)`, a **heap allocation per partition change** | an on-stack `IndexBlockIter` reused in place |
| prefetching | none | owns a `BlockPrefetcher`; implicit readahead after 2 sequential I/Os |
| reads a block? | no — the partition is already in the map | yes, via `NewDataBlockIterator<IndexBlockIter>` |
| re-entry guard | `handle.offset() == data_block_handle_.offset()` ([L193-L212](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/two_level_iterator.cc#L193-L212)) | `partitioned_index_handle.offset() != prev_block_offset_` ([L75-L99](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_iterator.cc#L75-L99)) |

They implement the same traversal with the same shape — `Seek` the first level, init the second,
`Seek` the second, then skip forward over empty blocks — and the newer one exists because the older
one cannot avoid the allocation. The pin says so out loud:

> `// TODO(myabandeh): Update TwoLevelIterator to be able to make use of on-stack BlockIter while the state is on heap.`
> ([`partitioned_index_reader.cc` L105-L108](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_reader.cc#L105-L108))

Both also carry the same inherited caution. `PartitionedIndexIterator::FindBlockForward`
([L128-L144](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_iterator.cc#L128-L144))
is a `do { ... } while (!block_iter_.Valid())` loop with the comment *"the while loop inherits from
two-level-iterator. We don't know whether a block can be empty so it can be replaced by an 'if'"* —
and `TwoLevelIndexIterator::SkipEmptyDataBlocksForward`
([L155-L169](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/two_level_iterator.cc#L155-L169))
is that loop. Nobody has established that an empty index partition is impossible, so both spin.
`PartitionedIndexBuilder::Finish` does pop a trailing empty partition
([L327-L337](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.cc#L327-L337))
and `MaybeFlush` refuses to cut an empty one — so on the write side it does look impossible.
**That is an unresolved question, not a finding; it is on the register as a question, not a
candidate.**

## 9. `is_uniform`, interpolation search, and the 3,585× that justifies the bit

This section spends the two constants lesson 03 carried unspent: `kGuardLen = 8` and
`kMaxPoorSearches = 8`
([`block.cc` L1144-L1145](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1144-L1145)).
**Everything in §9 is a transcription run over real 8.9.1 separator bytes, not a timing.**

### 9.1 The mechanism

`InterpolationSeekRestartPointIndex`
([`block.cc` L1142-L1427](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L1142-L1427))
turns each key into a number with `ReadBe64FromKey`
([`block_util.h` L131-L157](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h#L131-L157)):
strip the 8-byte internal trailer if present, skip the prefix the two boundary keys share, read the
next **8 bytes big-endian**, right-pad with zeros. Then

```
offset = (right − usable_left) × (target_val − left_val) / (right_val − left_val)
mid    = usable_left + offset                      // ++ if mid == usable_left, to guarantee progress
```

with two guards. `right − left ≤ kGuardLen` falls back to binary for the last few slots.
`continuous_poor_searches ≥ kMaxPoorSearches` falls back permanently for this seek, where a "poor"
search is any probe that fails to halve the window — *"because binary search would do better"*.
Correctness never depends on the estimate: every probe is a real key comparison, and the loop
invariant is the binary-search invariant.

The writer side decides whether this is worth trying. `BlockBuilder::Finish`
([L210-L252](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L210-L252))
calls `ScanForUniformity`
([L580-L615](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L580-L615)),
which runs `UniformDataTracker`
([L59-L89](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc#L59-L89)) —
Welford's online variance over the **gaps between consecutive restart keys' be64 values** — and sets
the footer's bit 29 when the coefficient of variation is below `uniform_cv_threshold`. At read time
`kAuto` consults the bit:

```cpp
resolved_search_type = (is_uniform_ && raw_ucmp == BytewiseComparator())
                           ? kInterpolation : kBinary;
```
([`block.cc` L2025-L2030](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc#L2025-L2030))

Lesson 03 established that `uniform_cv_threshold` reaches only the index builders, never the data
block. §9.2 is why that restriction is not arbitrary.

### 9.2 Two key shapes, 200,000 keys each, same everything else

| index separators | entries | **CV** | binary probes (mean / max) | interp probes (mean / max) | seeks that hit the fallback |
|---|---|---|---|---|---|
| `key00000000`…`key00199999` (ASCII decimal) | 11,112 | **98.23** | 13.47 / 14 | **85.14 / 145** | **503 / 504** |
| 8-byte big-endian binary, evenly spaced | 11,765 | **0.0274** | 13.61 / 14 | **4.00 / 4** | 0 / 504 |

Both searches returned the identical restart index on all 1,008 seeks — the fallback is a cost,
never a correctness risk.

On genuinely uniform keys interpolation needs **4 probes where binary needs 13.6**: a 3.4× cut, and
it never once hits a guard. On zero-padded ASCII decimal keys — which look perfectly uniform to a
human and are one of the most common real key shapes there is — it needs **85 probes, 6.3× worse
than binary**, and `kMaxPoorSearches` fires on 503 of 504 seeks.

The reason is that `ReadBe64FromKey` reads base-256 and ASCII decimal is base-10. Each byte of
`key00199999` spans only `0x30`–`0x39`, so the interpolation's arithmetic model of the key space is
wrong by an order of magnitude at every digit position, and the estimate lands near the left edge
every time.

**And the writer's own test separates the two cases by a factor of 3,585** (98.23 against 0.0274).
Any `uniform_cv_threshold` anywhere between ~0.03 and ~98 classifies both correctly. That is the
point of the whole mechanism: `kInterpolation` set unconditionally is a 6× regression waiting for
the most ordinary key shape in the world, and `kAuto` plus one footer bit is what makes it safe to
ship. The default is `uniform_cv_threshold = -1`
([`table.h` L849](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/table.h#L849)) —
off, every block marked `is_uniform = false`, `kAuto` degenerating to binary.

A fact that follows and matters for §3.3: under `kShortenSeparatorsAndSuccessor` the last separator
was `l`. Its be64 value is `0x6C00000000000000`; the first separator's is roughly
`0x6B65793030303030`. The interpolated position for any target beginning `key…` is therefore
pinned near zero for the entire search. Measured: mean 81.94 probes, every seek falling back.
**`table.h`'s warning about combining the two options is not a style note; it is this.**

## Hands-On

Thirty seconds of setup, then the index block comes apart by hand. Nothing here needs a source build.

```bash
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq rocksdb-tools librocksdb-dev   # 8.9.1-2
```

**1 — write a fixture whose index you can predict.** `SstFileWriter`, `format_version = 6`,
`kNoCompression`, `block_size = 1024`, 400 keys `key%06d` with 40-byte values. Set
`index_shortening` explicitly; the default is `kShortenSeparators` and the three modes give three
different files.

**2 — find the index block without `sst_dump`.** The footer is the last 53 bytes; the index handle
is **not in it** at `format_version ≥ 6` — you reach it through the metaindex, whose size is at
footer offset +13 and whose end is `footer_offset − 5`:

```bash
f=A_flat.sst; sz=$(stat -c%s $f)
od -A d -t x1z -v -j $((sz-53)) $f     # bytes 41..44 = format_version, 45..52 = f7 cf f4 85 b7 41 e2 88
```

Parse the metaindex as an ordinary kv block and look for `rocksdb.index`. **What to look for:** the
handle you get must satisfy `offset + size + 5 == ` the properties block's offset, and
`size + 5` must equal the `rocksdb.index.size` property. If either fails you have the wrong offset,
not a corrupt file.

**3 — decode the entries.** Walk the payload from 0 to `restarts_off`, reading
`varint(shared), varint(non_shared), key_delta[non_shared]` and then — **no `value_length`** —
either two varints (when `shared == 0`) or one `varsigned64` size delta (when `shared > 0`), with
the offset recomputed as `prev.offset + prev.size + 5`. **What to look for:** the last entry's
`offset + size + 5` lands exactly on the filter block's offset from the metaindex, and the entry
count equals `rocksdb.num.data.blocks`. Both are independent of your decoder being right, which is
what makes them worth checking.

**4 — make the value codec appear.** Rebuild with `index_block_restart_interval = 8`. The index
payload drops from 442 to 158 bytes and 20 of 23 entries become five-byte
`(shared>0, size-delta)` pairs. **What to look for:** `num_restarts` falls from 23 to 3, and
reconstructing entry 22's handle now requires walking entries 16-21 first. That dependency is the
whole argument of §5.

**5 — watch the filter move the index's partition boundaries.** Build two partitioned-index files
that differ in `partition_filters` alone, with `metadata_block_size = 512` and 4,000 keys:

```
partition_filters = false  ->  9 partitions, 25 entries each, top-level 172 B
partition_filters = true   -> 12 partitions, 20 entries each, top-level 243 B
```

**What to look for:** the index partitions in the second file stop ~20% below their own size
budget. Nothing about the index changed. The cut came from `RequestPartitionCut()`.

**6 — break what the search should not touch.** Set bit 30 of the index block's 4-byte footer,
re-stamp the block checksum with
`Mask(CRC32C(payload ‖ compression_byte)) + (base ^ offset)` (trap R8; `base` is at footer
offset +9), and open the file with 8.9.1. **What to look for:** `sst_dump --command=verify` prints
*"The file is ok"*, a full `--command=scan` returns all 400 keys, and the first `Seek()`
segfaults. Then set bit 29 instead and watch the same reader refuse the block outright. The
difference between the two is a 32-bit multiply that wraps.

> **Do not generalise the abort.** The Ubuntu `librocksdb-dev` is built with assertions **live**
> (trap R8). The bit-31 case aborts cleanly on an assertion here and would be an out-of-bounds read
> in a release build; the bit-30 case segfaults here and would also segfault there. Say which you
> measured.

## Where This Breaks Down

- **The index's first entry is a full offset, and everything after it is arithmetic.** One corrupt
  varint in the first entry of a restart interval shifts every handle to the end of that interval.
  The CRC catches a bit flip; it does not catch a *writer* that violates contiguity, and at
  `format_version ≤ 7` the format cannot express a gap at all. Super-block alignment and
  interleaved blob records are precisely the features that forced `format_version = 8` to invent an
  escape codepoint rather than extend the existing encoding.
- **Separator shortening is a function of the key shape, not of the option.** Measured: 4 of 23
  separators shortened, 0.9% of the index, on zero-padded decimal keys. Nobody should budget index
  size from the option name.
- **`kShortenSeparatorsAndSuccessor` creates exactly one pathological key per index block**, and
  that one key is enough to destroy a `format_version ≥ 8` block's common prefix and to make
  interpolation search useless. The pin special-cases it; older files already contain it.
- **A clean `VerifyChecksum()` and a clean full scan say nothing about whether the index is
  seekable.** Demonstrated twice now — lesson 03 for the restart array, §7.2 for the block footer.
  The reason is structural: scans never index the restart array and CRCs are valid by construction
  once re-stamped.
- **The partitioned index is not lazy where you probably need it to be.** 57 of 57 partitions read
  at open through `SstFileReader` and on every L0 file. Partitioning's memory argument only starts
  working below L0.
- **One `metadata_block_size` governs two structures.** In coupled mode the filter cannot cut
  itself and the index cannot refuse, so the tighter constraint silently reshapes the looser one —
  +33% partitions and +41% top-level index, measured.
- **Interpolation search is a 3.4× win or a 6.3× loss depending on whether your keys are numbers or
  text that looks like numbers.** The CV hint is the only thing that tells them apart, it is off by
  default, and the measurement is a transcription — a pin build is still owed a real timing.
- **The empty-partition loop is unresolved.** Two readers spin on a `while (!Valid())` whose comment
  admits nobody knows whether the condition can occur. The write path appears to make it
  impossible. "Appears" is doing work in that sentence.

## Further Study

- [`data_block_footer.h` at the pin](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.h)
  — 60 lines of comment for a 4-byte field, and the clearest piece of forward-compatibility
  reasoning in the codebase. Read it before item 07.
- [`index_builder.h` L289-L300](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h#L289-L300)
  — the last-separator comment, which is a complete design note in twelve lines.
- [Spooky False Sharing at a Distance](https://orlp.net/blog/spooky-false-sharing/) (orlp.net,
  2026-12-27; also this run's Daily Diff deep dive) — contention at 4.5 KiB and 32 KiB offsets on
  an M5 Pro, with the author declining to explain it. Relevant ahead of item 12
  (`inlineskiplist.h`) and item 29 (`snapshot_impl.h`'s 16-shard per-CPU list), both of which
  reason about cache-line padding.
- [k-way merge comparison study](https://maksimkita.com/blog/k-way-merge.html) — still the standing
  prerequisite for items 20 and 28; carried, not re-derived.
- [Task schedulers without concurrency](https://nfrechette.github.io/2026/12/26/task_scheduling_no_concurrency/)
  — ready queues and ordering with the threading removed; useful framing before item 11
  (`write_thread.cc`'s leader/follower state machine).

## Next Steps

1. **Item 06 owns the decoupled half of §8.3.** `decouple_partitioned_filters` does not exist in
   8.9.1, so measuring it needs a source build or an honest "code read". Either way the comparison
   to make is the four-fixture table in §8.3 with the option on.
2. **Item 07 inherits a working metaindex and properties decoder.** `rocksdb.index.size`,
   `rocksdb.num.data.blocks`, `rocksdb.index.key.is.user.key` and
   `rocksdb.index.value.is.delta.encoded` were all read and all cross-checked against decoded
   bytes this run; do not re-derive the parser. One loose end to pick up: this fixture reports
   `rocksdb.format.version = 0` in the properties block while the footer says 6. That is recorded
   as an observation, not explained.
3. **Item 08 should measure §8.4 below L0.** Same `BLOCK_CHECKSUM_COMPUTE_COUNT` oracle, a real
   `DB::Open` with files at L1+, `cache_index_and_filter_blocks = true`, default pinning —
   `prefetch_all` should be false and the 57 computes should become 2.
4. **A pin build is now owed three things**, and they should be bought together: §9's probe counts
   as real timings, `decouple_partitioned_filters`, and the `format_version = 8` common-prefix and
   value-delta-escape paths. Until then every fv8 claim in this track stays labelled a code read.
5. **Settle the empty-partition question** by construction, not by reading: try to build an SST
   whose partitioned index contains an empty leaf. If it cannot be done, the `while` in both
   iterators is an `if`, and that is a small, verifiable contribution.

## Sources

Read this run with `mcp__github__get_file_contents` at `3f56cbf4`:

- [`table/block_based/index_builder.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.h) (826 lines)
- [`table/block_based/index_builder.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_builder.cc) (440 lines)
- [`table/block_based/partitioned_index_reader.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_reader.cc) (270 lines)
- [`table/block_based/partitioned_index_iterator.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_iterator.cc) (165 lines)
- [`table/two_level_iterator.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/two_level_iterator.cc) (224 lines)
- [`table/block_based/data_block_footer.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/data_block_footer.h) (108 lines)
- [`table/block_based/block_util.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_util.h#L131-L157) — `ReadBe64FromKey`
- [`table/block_based/block_builder.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_builder.cc) (618 lines)
- [`table/block_based/block.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.cc) (2,059 lines)
- [`table/block_based/block.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block.h) (1,203 lines)
- [`table/block_based/partitioned_filter_block.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_filter_block.cc#L88-L105) — `DecideCutAFilterBlock`
- [`table/block_based/block_based_table_reader.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc) (3,953 lines)
- [`table/format.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h) / [`table/format.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc)
- [`include/rocksdb/table.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/table.h) (1,329 lines)

Other:

- [Spooky False Sharing at a Distance](https://orlp.net/blog/spooky-false-sharing/) — orlp.net, 2026-12-27
- [The Daily Diff, 2026-12-27 edition](https://tdd.cat/2026-12-27) and [archive](https://tdd.cat/archive)

Binaries: Ubuntu noble `rocksdb-tools` / `librocksdb-dev` **8.9.1-2** (`/usr/include/rocksdb/version.h`:
`ROCKSDB_MAJOR 8`, `ROCKSDB_MINOR 9`, `ROCKSDB_PATCH 1`).

## Takeaways

- **An index entry's block offset is not stored.** It is `prev.offset + prev.size + 5`, which turns
  the index into a running sum and makes "data blocks are contiguous" a format-level invariant
  rather than a convention. `format_version = 8`'s escape codepoint exists because that invariant
  stopped being true.
- **`index_block_restart_interval = 1` is a deliberate 64% size loss bought for O(1) handle
  decode**, because `DecodeCurrentValue` applies each delta against its own previous result and
  cannot be entered in the middle.
- **Separator shortening does almost nothing on monotonic keys** — 4 of 23 separators, 0.9% — and
  its aggressive mode creates one deliberately-degenerate key per block that breaks two unrelated
  later features.
- **A partitioned index does not decide its own partition boundaries.** In the default coupled mode
  the filter requests and the index grants, so turning on `partition_filters` costs +33%
  partitions and +41% top-level index at the same `metadata_block_size` — measured, and named
  nowhere in the options.
- **Four bytes at the end of every block carry three feature bits**, and the pin's forward-compat
  reasoning about them is testable against an older reader. Bits 28 and 29 fail loudly on 8.9.1 as
  documented; bit 30 wraps a 32-bit multiply into a *correct-looking* restart offset, and the
  result is a file that verifies clean, scans clean, and segfaults on its first seek.
- **Interpolation search is 3.4× better on binary keys and 6.3× worse on decimal text**, and the
  writer's own CV test separates those two cases by a factor of 3,585. The hint bit is not an
  optimisation detail; it is the thing that makes the optimisation shippable.
