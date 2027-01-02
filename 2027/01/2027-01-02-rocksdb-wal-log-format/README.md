<!--
entry-meta
date: 2027-01-02
type: lesson
track: RocksDB
lesson: 10
category: Database Internals
title: The WAL frame: 32 KB blocks, fragment types, and the blast radius of one bad bit
slug: rocksdb-wal-log-format
-->

# The WAL frame: 32 KB blocks, fragment types, and the blast radius of one bad bit

**2027-01-02 · RocksDB Track · Lesson 10 of 35**

## Where This Fits

- **Lesson 09** established that a `WriteBatch` is 12 bytes of header (fixed64 sequence, fixed32 count) followed by self-delimiting records, with **no version field, no magic and no checksum of its own**, and asserted that all integrity for a batch comes from the WAL record that frames it. ([`../../../2027/01/2027-01-01-rocksdb-write-batch-record-format/README.md`](../../../2027/01/2027-01-01-rocksdb-write-batch-record-format/README.md))
- **This lesson** is where that assertion gets proved or refuted. It covers the envelope: `log_format.h`'s 32 KB blocks and record types, `log_writer.cc`'s fragmentation loop and zero-fill trailer, and `log_reader.cc`'s eight internal outcomes and how `WALRecoveryMode` collapses them into four behaviours. The answer to lesson 09 is **yes, and the coupling is tighter than "the CRC protects the batch"** — §4.5 measures what one flipped bit costs.
- **It sets up lesson 11** (`write_thread.cc`), which decides *which* batches get framed together into one WAL record, and **lesson 18** (recovery), which owns the DB-level replay this lesson only touches at its edge.

---

## §0 — Provenance

Two artefacts, as every lesson in this track since 01 (R1).

| Role | Artefact | Used for |
|---|---|---|
| **Source of truth** | `facebook/rocksdb` at **`3f56cbf4`** (v11.14.0, released 2026-12-02) | Every code claim, every line number, every permalink |
| **Instrument** | Ubuntu noble/universe **`librocksdb-dev` / `rocksdb-tools` 8.9.1-2** (upstream tag `v8.9.1` = `49ce8a10`) | Every measured number in §4 |

**What bridges them for this lesson, checked rather than assumed.** The frame arithmetic is byte-identical across the two versions: `kBlockSize = 32768`, `kHeaderSize = 7` and `kRecyclableHeaderSize = 11` are the same constants in both copies of `db/log_format.h`, and the reader's CRC expression is the same character-for-character in both copies of `db/log_reader.cc` — `crc32c::Value(header + 6, length + header_size - 6)` at [pin L624](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_reader.cc#L621-L634) and at [v8.9.1 L522](https://github.com/facebook/rocksdb/blob/49ce8a1064dd1ad89117899839bf136365e49e79/db/log_reader.cc#L519-L527). So §4.1–§4.6 measure the pin's format.

**Where they diverge, and it is the interesting part.** The pin's `RecordType` enum carries two entries and one constant that v8.9.1's does not: `kPredecessorWALInfoType = 130`, `kRecyclePredecessorWALInfoType = 131`, and `kRecordTypeSafeIgnoreMask = 1 << 7`. §4.7 uses 8.9.1 as the old reader those additions were designed for — the R12 pattern — and finds the promise only half kept.

> **Scope note carried from lesson 09.** Nothing here required a source build, and the two register entries blocked on one (C5, C6) remain blocked. This is the tenth consecutive lesson carried on the distro package.

---

## §1 — The frame: two header shapes, fourteen types, and a length field nobody checksums

### 1.1 The constants

[`db/log_format.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_format.h) is 63 lines and is the whole specification:

```cpp
constexpr unsigned int kBlockSize = 32768;
constexpr int kHeaderSize = 4 + 2 + 1;               // crc, length, type
constexpr int kRecyclableHeaderSize = 4 + 2 + 1 + 4; // + log number
```

A WAL file is a sequence of **32 KB blocks**, not a sequence of records. Records live inside blocks and never straddle a block boundary: one that would be cut into two pieces, each with its own header. The block is the unit of *reading* too, and §4.5 shows that this is the single most consequential fact in the file.

### 1.2 The header, field by field

| Offset | Size | Field | Covered by the CRC? |
|---|---|---|---|
| 0 | 4 | CRC-32C of what follows, masked | — (it *is* the CRC) |
| 4 | 2 | `length` of the payload, little-endian | **No** |
| 6 | 1 | `type` | Yes |
| 7 | 4 | `log_number` (recyclable headers only) | Yes |
| 7 or 11 | `length` | payload | Yes |

The reader computes `crc32c::Value(header + 6, length + header_size - 6)` ([L624](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_reader.cc#L621-L634)). Starting at `header + 6` means **the 2-byte length field is outside the checksum**, and the pin's own documentation says so plainly: *"CRC | `crc32c(type byte + payload)`, masked"* ([`docs/components/write_flow/03_wal.md` L21](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/docs/components/write_flow/03_wal.md)).

This is not an oversight and it is not a hole, but the reason is worth being precise about, because "the length is unchecksummed" invites the wrong conclusion. A corrupted length is caught **indirectly and reliably**: the CRC is then computed over the wrong *number* of bytes, so it fails. §4.4 measures both directions and finds the detection is total — but that the *diagnosis* is wrong, and a forged length is reported as something it is not.

**Contrast with the SST block trailer, lesson 04.** There the stored value is `mask(crc32c(payload || compression_byte)) + modifier(base, block_offset)`, where `modifier` folds the block's own file offset in (R14). **The WAL has no such modifier**: the stored value is exactly `mask(crc32c(type || payload))`, with nothing positional. §4.2 reproduces it in Python to confirm. The consequence is that a WAL physical record is **position-independent** — byte-for-byte relocatable within a file — in a way an SST block deliberately is not, and the recyclable header's `log_number` is the replacement guard, covering file *incarnation* rather than offset.

### 1.3 Fourteen types, in four groups

| Group | Types | Role |
|---|---|---|
| Padding | `kZeroType` = 0 | Never written as a record; preallocation artefact |
| **Fragments** | `kFullType` = 1, `kFirstType` = 2, `kMiddleType` = 3, `kLastType` = 4 | The four the syllabus named |
| Recyclable fragments | 5–8 | Same four, 11-byte header, used when `recycle_log_file_num > 0` (default `0`, [options.h L1020](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/options.h#L1020)) |
| Meta-records | `kSetCompressionType` = 9, `kUserDefinedTimestampSizeType` = 10/11, `kPredecessorWALInfoType` = **130**/131 | Consumed by the reader, never returned to the caller |

Two encoding conventions are layered on the numbering and both matter:

- **From 10 up, bit 0 is the recyclable flag** — the pin's comment says *"For all the values >= 10, the 1 bit indicates whether it's recyclable"*. So 10/11 and 130/131 are even/odd pairs.
- **Bit 7 is a forward-compatibility escape hatch.** `kRecordTypeSafeIgnoreMask = 1 << 7`, commented *"Unknown type of value with the 8-th bit set will be ignored"*, and the reader honours it in its `default:` branch ([L339-L346](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_reader.cc#L339-L350)). `kPredecessorWALInfoType = 130 = 0x82` has that bit set deliberately: it was added *after* the mask, so older readers could skip it.

That is the design claim. §4.7 tests it against a reader older than the mask and finds the floor the documentation does not mention.

---

## §2 — The writer: one loop, four type decisions, and a trailer of at most six bytes

### 2.1 `AddRecord`'s loop

[`Writer::AddRecord`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_writer.cc#L87-L188) is a single `do/while` over the payload. Stripped of compression, it is four steps per iteration:

```cpp
const int64_t leftover = kBlockSize - block_offset_;
if (leftover < header_size_) {                       // L113
  if (leftover > 0) {
    dest_->Append(Slice("\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00",
                        static_cast<size_t>(leftover)), opts);   // L119-L121
  }
  block_offset_ = 0;
}
const size_t avail = kBlockSize - block_offset_ - header_size_;  // L132
const size_t fragment_length = (left < avail) ? left : avail;    // L157
```

Three things are worth pulling out of that:

1. **The trailer is at most six bytes and is written lazily.** A block is zero-filled only when the *next* record arrives and finds fewer than `header_size_` bytes left. The literal is ten zero bytes with a comment that the literal *"relies on `kHeaderSize` and `kRecyclableHeaderSize` being <= 11"*, guarded by `assert(header_size_ <= 11)`. For a 7-byte header the trailer is 1–6 bytes; for an 11-byte header, 1–10. **A clean WAL can therefore end mid-block with no trailer at all** — the trailer is not an end-of-block marker, and nothing reads it as one. §4.3 catches one in the act.
2. **`avail` subtracts the header before splitting.** The first fragment of a large record is never `kBlockSize` bytes; it is `kBlockSize - block_offset_ - 7`. §4.2 confirms 32761 to the byte.
3. **The type is decided by two booleans, not by a counter** ([L159-L169](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_writer.cc#L157-L175)):

```cpp
const bool end = (left == fragment_length && compress_remaining == 0);
if (begin && end)      type = kFullType;     // or kRecyclableFullType
else if (begin)        type = kFirstType;
else if (end)          type = kLastType;
else                   type = kMiddleType;
```

`begin` starts true and is set false after the first emission, so the grammar `Full | First Middle* Last` is structurally guaranteed by the writer rather than checked anywhere. The loop runs **at least once even for an empty slice**, which is why a zero-length `kFullType` record is legal and why lesson 09's empty `WriteBatch` wrote `OK`.

### 2.2 `EmitPhysicalRecord` and the precomputed type CRC

[`EmitPhysicalRecord`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_writer.cc#L308-L359) assembles the header into a stack buffer and computes the CRC in three pieces:

```cpp
uint32_t crc = type_crc_[t];                              // L320, precomputed
// ... if recyclable: crc = crc32c::Extend(crc, buf + 7, 4);
uint32_t payload_crc = crc32c::Value(ptr, n);             // L341
crc = crc32c::Crc32cCombine(crc, payload_crc, n);         // L342
crc = crc32c::Mask(crc);                                  // L343
```

`type_crc_[i]` for every `i <= kMaxRecordType` is filled in the constructor ([L38-L41](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_writer.cc#L38-L42)) — 132 one-byte CRCs computed once per WAL file so that the per-record cost is a `Crc32cCombine` rather than a rescan. `Crc32cCombine` is the mathematical composition of two CRCs given the length of the second, which is why `payload_crc` can also be handed straight to `dest_->Append(..., Crc32cChecksum(payload_crc))` at L355 and reused by the file layer instead of being recomputed.

**The header is appended separately from the payload** (L352 and L355, two `Append` calls). Nothing here is atomic; torn writes are the file layer's problem and §4.4's truncations are exactly what they look like on disk.

### 2.3 The one place the writer pads eagerly

`MaybeSwitchToNewBlock` ([L376-L397](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_writer.cc#L376-L397)) is used only by the two meta-record emitters, and its test is different from `AddRecord`'s:

```cpp
if (leftover < header_size_ + (int)content_to_write.size()) {   // L381
```

`AddRecord` switches blocks when the *header* will not fit and then fragments; this switches when the **whole record** will not fit and does not fragment. That is a real asymmetry with a reason: `kSetCompressionType` and `kPredecessorWALInfoType` are parsed by `DecodeFrom` calls that have no reassembly path, so they must arrive whole. It is also a silent constraint — a `PredecessorWALInfo` larger than 32757 bytes would loop or assert rather than fragment. Nothing in the file says so.

---

## §3 — The reader: eight internal outcomes, four external behaviours

### 3.1 The two layers

`ReadPhysicalRecord` returns either a **record type** (1–131) or one of five **pseudo-types** that share the same `uint8_t` return channel: `kEof`, `kBadRecord`, `kBadRecordLen`, `kBadRecordChecksum`, `kBadHeader`, `kOldRecord`. `ReadRecord`'s switch then maps all of them onto one of four behaviours. The mapping is where `WALRecoveryMode` enters — it appears **nowhere** in `ReadPhysicalRecord` and five times in `ReadRecord`.

```mermaid
flowchart TB
  subgraph PHYS["ReadPhysicalRecord (L549-L695) — no recovery mode here"]
    B0["buffer_ < 7 bytes?"] -->|"yes"| RM["ReadMore: read one 32 KB block"]
    RM -->|"file ended, bytes left over"| BH["kBadHeader"]
    RM -->|"file ended cleanly"| EOF["kEof"]
    B0 -->|"no"| P["parse crc(4) len(2) type(1)"]
    P --> L1{"header_size + length<br/>&gt; buffer_.size()?"}
    L1 -->|"yes"| BRL["kBadRecordLen<br/><b>buffer_.clear()</b>"]
    L1 -->|"no"| L2{"recyclable and<br/>log_num mismatch?"}
    L2 -->|"yes"| OLD["kOldRecord"]
    L2 -->|"no"| L3{"crc32c(header+6, len+hs-6)<br/>== unmask(stored)?"}
    L3 -->|"no"| BRC["kBadRecordChecksum<br/><b>buffer_.clear()</b>"]
    L3 -->|"yes"| OK["return type (1..131)"]
  end

  subgraph LOG["ReadRecord (L75-L354) — the mode decides here"]
    OK --> SW{"switch on type"}
    SW -->|"1, 5"| FULL["return the record"]
    SW -->|"2, 6"| FIRST["scratch = fragment"]
    SW -->|"3, 7"| MID["scratch += fragment"]
    SW -->|"4, 8"| LAST["scratch += fragment; return"]
    SW -->|"9, 10, 11, 130, 131"| META["consume internally,<br/>never returned"]
    SW -->|"unknown"| UNK{"type &amp; 0x80 ?"}
    UNK -->|"set"| SKIP["skip silently, keep reading"]
    UNK -->|"clear"| REPORT["ReportCorruption<br/>'unknown record type N'"]
  end

  BH --> D1["report only if<br/>AbsoluteConsistency or PointInTime"]
  EOF --> D2["stop, return false"]
  OLD --> D3["stop unless<br/>SkipAnyCorruptedRecords"]
  BRL --> D4["eof_ ? stop : fall through"]
  BRC --> D5["ReportCorruption<br/>'checksum mismatch'"]
  D1 --> D2
  D4 --> D5
```

### 3.2 The decision that costs the most, and the comment that explains it

Two of the five failure paths do not merely reject the record — they discard the **entire remaining buffer**, which is the rest of the 32 KB block:

```cpp
// kBadRecordChecksum, L626-L631
// Drop the rest of the buffer since "length" itself may have
// been corrupted and if we trust it, we could find some
// fragment of a real log record that just happens to look
// like a valid log record.
*drop_size = buffer_.size();
buffer_.clear();
```

The reasoning is sound and is the direct consequence of §1.2: because `length` is not individually checksummed, a failed CRC means *the framing itself is untrustworthy*, not just this payload. The reader cannot step forward by `7 + length` to find the next header, because `length` may be the thing that is wrong. It has no other way to resynchronise — there are no record delimiters, no magic bytes, no back-pointers — so it gives up on the block and restarts at the next 32 KB boundary, which is the only offset it can compute without trusting any on-disk number.

**That is the blast radius**, and §4.5 measures it: one bad bit costs every record after it in its block and nothing beyond. It is a deliberate trade of recoverable data for the guarantee that no garbage is ever replayed as a valid `WriteBatch`.

### 3.3 The mode matrix, read from the source

| Internal outcome | `kTolerateCorruptedTailRecords` (0) | `kAbsoluteConsistency` (1) | `kPointInTimeRecovery` (2) | `kSkipAnyCorruptedRecords` (3) |
|---|---|---|---|---|
| `kBadHeader` | silent stop | **report** | **report** | silent stop |
| `kEof` | stop | stop | stop | stop |
| `kOldRecord` | stop | **report** if fragmented | **report** | fall through to `kBadRecord`, keep reading |
| `kBadRecordLen` at EOF | stop | **report** | **report** | stop |
| `kBadRecordChecksum` | **report** | **report** | **report** | **report** |
| unknown type, bit 7 set | skip | skip | skip | skip |
| unknown type, bit 7 clear | **report** | **report** | **report** | **report** |

Read the rows, not the column headers. `kAbsoluteConsistency` and `kPointInTimeRecovery` report in the *same* four rows ([L239-L240](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_reader.cc#L238-L248), L252, L274, L308) — at this layer they are **identical**, and everything that distinguishes them lives above, in how the DB chooses to treat a reported corruption. `kSkipAnyCorruptedRecords` is the only mode that changes `ReadRecord`'s *control flow* rather than its reporting, and it does so in exactly one place, the `kOldRecord` fall-through at [L296](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_reader.cc#L270-L304).

One more row deserves its own line, because it is the only mode-dependent *early return* in the whole function:

```cpp
case kBadRecordChecksum:
  if (recycled_ && wal_recovery_mode ==
                       WALRecoveryMode::kTolerateCorruptedTailRecords) {
    scratch->clear();
    return false;                                    // L322-L326
  }
```

A checksum failure in a **recycled** log under mode 0 is not a corruption at all — it is the expected signature of reaching bytes left over from the file's previous incarnation. The `log_number` check is supposed to catch that first; this is the backstop for when the stale bytes happen to carry the right log number in a field the CRC is being asked about.

---

## §4 — Measured

All on 8.9.1-2, `kNoCompression`, `avoid_flush_during_shutdown = true` so the WAL survives the close, `write_buffer_size = 256 MiB` so no memtable flush ever retires it. CRC arithmetic self-tested against `crc32c("123456789") == 0xE3069283` before anything was trusted (R7).

### 4.1 The WAL record payload **is** the `WriteBatch`, byte for byte

One batch, `Put("alpha","AAAA")` and `Put("beta","BB")`: `GetDataSize()` **33**, `Count()` **2**. The resulting WAL file is **40 bytes** — 7 + 33, with nothing else in it at all.

```
offset  bytes                                        meaning
     0  7a ee 62 5b                                  CRC, masked
     4  21 00                                        length = 33
     6  01                                           kFullType
-------- WriteBatch rep_ begins, and runs to EOF --------
     7  01 00 00 00 00 00 00 00                      sequence = 1   (fixed64)
    15  02 00 00 00                                  count = 2      (fixed32)
    19  01 05 'alpha' 04 'AAAA'                      kTypeValue
    30  01 04 'beta'  02 'BB'                        kTypeValue
```

**Lesson 09's assertion is confirmed with no qualification.** There is no per-batch envelope, no length prefix, no second checksum, no padding: the WAL record's payload is the identical `rep_` string the `WriteBatch` object holds in memory, and the 4-byte CRC at offset 0 is the *only* integrity protection any batch ever gets. Lesson 09 also measured that `protection_bytes_per_key` leaves `rep_` byte-identical because it lives in `prot_info_`, in memory; this is the other half of that finding — there is nowhere in the WAL frame for it to go either.

### 4.2 The CRC reproduces exactly, and there is no positional modifier

`mask(crc32c(type_byte || payload))`, computed in Python against the file:

| Fixture | Offset | Type | Length | Stored | Computed |
|---|---|---|---|---|---|
| §4.1 single record | 0 | 1 | 33 | `0x5B62EE7A` | `0x5B62EE7A` |
| §4.3 fragment 1 | 0 | 2 | 32761 | `0xD8EE6B64` | `0xD8EE6B64` |
| §4.3 fragment 2 | 32768 | 3 | 32761 | `0x98C886C6` | `0x98C886C6` |
| §4.3 fragment 3 | 65536 | 4 | 14498 | `0x51175729` | `0x51175729` |

All four match with **no offset term**. Applying lesson 04's `modifier(base, offset)` would have broken every one of them. Two records with identical type and payload at different offsets in a WAL have **identical** CRCs — confirmed incidentally by the ten-record fixture in §4.4, whose CRCs differ only because the payloads differ. This is the clean inverse of the SST block trailer (R14), and it is why a WAL record can be read out of a buffer whose file position the reader has not tracked.

### 4.3 Fragmentation closes to the byte

One `Put("big", 'V' × 80000)` → `GetDataSize()` **80020**, one logical record, `Count()` 1.

| Block | File offset | Type | Payload | Predicted by `kBlockSize - block_offset_ - 7` |
|---|---|---|---|---|
| 0 | 0 | `kFirstType` (2) | 32761 | 32768 − 0 − 7 = **32761** ✓ |
| 1 | 32768 | `kMiddleType` (3) | 32761 | 32768 − 0 − 7 = **32761** ✓ |
| 2 | 65536 | `kLastType` (4) | 14498 | 80020 − 32761 − 32761 = **14498** ✓ |

32761 + 32761 + 14498 = **80020**, the batch exactly. File size 65536 + 7 + 14498 = **80041** = 80020 + 3 × 7. **Three headers, 21 bytes of overhead on an 80 KB write** — and note what that means for the cost model: fragmentation overhead is a function of the block count, not the record count, so the per-byte framing cost of a large write *falls* with size while the per-record cost of a small write is a flat 7 bytes. A 25-byte batch pays 28 % overhead; this one pays 0.026 %.

### 4.4 The zero-fill trailer, caught in the act

A single-`Put` batch with a 5-byte key and 4-byte value gives `rep_` = 24 bytes, so each WAL record is exactly **31** bytes. 1057 of them is 32767 — one byte short of a block.

| Records written | File size | What happened |
|---|---|---|
| 1057 | **32767** | Block 0 is 1 byte from full. **No trailer written** — the writer pads lazily |
| 1058 | **32799** | 1 zero byte at offset 32767, then the 1058th record at 32768 |

```
32760  35 36 04 73 73 73 73 | 00 | ed b5 0d ab 18 00 01 22 ...
       ^ tail of record 1056  ^    ^ new record at 32768: crc, len=24, kFullType
                              the entire trailer, 1 byte
```

32768 + 31 = **32799** ✓. The 1057-record file is the proof of the lazy-padding claim in §2.1: a WAL closed at that moment ends one byte inside a block with no marker of any kind, and the reader handles it through `ReadMore`'s short-read path rather than by recognising a terminator.

### 4.5 One flipped bit, and the blast radius is exactly one block

The headline. 2114 records × 31 bytes + 1 trailer byte = **65535 bytes**, two blocks of 1057 records each (`s0000`–`s1056` in block 0, `s1057`–`s2113` in block 1). One bit flipped (`^= 0x01`) inside one payload, then opened under `kSkipAnyCorruptedRecords` — the most permissive mode there is.

| Bit flipped in record # | Records recovered | Lost | Predicted `1057 − r` | Block 1 intact? |
|---|---|---|---|---|
| 10 | 1067 | **1047** | 1047 ✓ | yes, all 1057 |
| 500 | 1557 | **557** | 557 ✓ | yes, all 1057 |
| 1056 (last in block 0) | 2113 | **1** | 1 ✓ | yes, all 1057 |

The relationship is exactly linear and the recovered key list is exactly `s0000…s{r-1}` followed by the whole of block 1 — **no record between the flip and the block boundary survives, and no record past the boundary is lost.** Under the other three modes the database **does not open at all**: `Corruption: checksum mismatch`, in all three cases.

`ldb dump_wal` corroborates it from outside the library, and is the cheapest way to see it:

```
1,1,24,0,PUT(0) : 0x7330303030
...
10,1,24,279,PUT(0) : 0x7330303039
Corruption detected in log file Corruption: checksum mismatch
1058,1,24,32768,PUT(0) : 0x7331303537      <-- resumes at the block boundary
```

**The practical shape of this.** The cost of a bit flip is not one record, it is *the rest of its 32 KB block*, and the number of records that represents is entirely a function of how small the batches are. These 24-byte batches lose up to 1057 writes to one bit. A workload batching 4 KB at a time loses at most 7. **Batch size is a durability parameter, not only a throughput one** — and it points the opposite way from the usual advice, because the same batching that improves write throughput also shrinks the blast radius of a single-bit error.

### 4.6 Five corruptions, four modes, and two pairs that are indistinguishable

Ten records (`k000`–`k009`) at a 32-byte stride; record #5 at offset 160 is the victim. Recovered counts shown where the open succeeded.

| Corruption | mode 0 `TolerateTail` | mode 1 `Absolute` | mode 2 `PointInTime` (**default**) | mode 3 `SkipAny` |
|---|---|---|---|---|
| *(control, untouched)* | OK, 10 | OK, 10 | OK, 10 | OK, 10 |
| Payload byte flipped | **`checksum mismatch`** | **`checksum mismatch`** | OK, 5 | OK, 5 |
| `length` forged 25 → 20 | **`checksum mismatch`** | **`checksum mismatch`** | OK, 5 | OK, 5 |
| `length` forged 25 → 2000 | OK, 5 | **`truncated record body`** | OK, 5 | OK, 5 |
| File truncated mid-payload | OK, 5 | **`truncated record body`** | OK, 5 | OK, 5 |
| File truncated mid-header | OK, 5 | **`truncated header`** | OK, 5 | OK, 5 |
| Type → 130, CRC re-stamped | **`unknown record type 130`** | **`unknown record type 130`** | OK, 5 | OK, **9** |

Four things in that table are worth more than the table:

1. **`wal_recovery_mode` defaults to `kPointInTimeRecovery`, not to the levelDB mode** — `WALRecoveryMode wal_recovery_mode = WALRecoveryMode::kPointInTimeRecovery` at [options.h L1531](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/options.h#L1531) at the pin, and identically at 8.9.1. The default column is the one that opens in every row. It is easy to assume mode 0 is the default because it is the enum's first value and is labelled *"Original levelDB recovery"*; it is not, and **mode 0 is the stricter of the two for a mid-file checksum error.**
2. **A forged short length and a flipped payload byte are the same error.** Both report `checksum mismatch` with identical outcomes in all four modes, because a short length makes the CRC span the wrong number of bytes (§1.2). Detection is total; diagnosis is not. Nothing in the message distinguishes "your disk flipped a bit in a value" from "your framing is wrong".
3. **A forged long length and a genuine truncation are also the same error** — both `truncated record body`, because `header_size + length > buffer_.size()` is the one test that catches both. A WAL file reported as truncated may be fully intact with one corrupt length field.
4. **Mode 3 recovered 9 of 10 only in the unknown-type row.** That is the single case where the reader keeps its buffer: the `default:` branch clears `scratch` and continues the loop, while `kBadRecordChecksum` and `kBadRecordLen` call `buffer_.clear()` first. **"Skip any corrupted records" cannot skip a corrupt record** in the sense most people mean — for every *byte-level* corruption it loses the rest of the block exactly as §4.5 shows, and the one case where it genuinely skips and continues is the case where the framing was never in doubt.

### 4.7 The forward-compatibility hatch has a floor, and the documentation does not mention it

The pin's doc states: *"Types with bit 7 set (`kRecordTypeSafeIgnoreMask = 0x80`) **may be safely skipped by older readers** that do not understand them"* ([03_wal.md L53](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/docs/components/write_flow/03_wal.md)). 8.9.1 **is** such an older reader, so — the R12 pattern — forge a type-130 record into an 8.9.1 WAL, re-stamp the CRC, and ask it.

It does not skip it. It reports `Corruption: unknown record type 130` and **fails the open** under modes 0 and 1, with the DB's own LOG recording `dropping 25 bytes; Corruption: unknown record type 130`. The mechanism is in the source and is unambiguous: v8.9.1's `ReadRecord` `default:` branch is an unconditional `ReportCorruption` ([v8.9.1 L308-L317](https://github.com/facebook/rocksdb/blob/49ce8a1064dd1ad89117899839bf136365e49e79/db/log_reader.cc#L308-L317)), with no mask test, because `kRecordTypeSafeIgnoreMask` did not exist yet. Bisecting the tags puts its introduction **after v9.0.0** (absent at [`98a14783`](https://github.com/facebook/rocksdb/blob/98a14783cdb1f962b9f7212e620605ca8dd57339/db/log_format.h)) and **at or before v10.2.1** (present at [`4b212257`](https://github.com/facebook/rocksdb/blob/4b2122578e475cb88aef4dcf152cccd5dbf51060/db/log_format.h)).

So the promise is real but conditional, and the condition is the part that is missing: *older than the reader that added the mask* is not safely skipped, it is a failed open. **The exposure is small and should be stated as such**: `track_and_verify_wals` defaults to `false` ([options.h L725](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/options.h#L725)), so no type-130 record is written unless someone turns it on. The failure needs a deliberate downgrade across a five-major-version gap with a non-default option enabled. It is a documentation gap, not a bug — entered in the register on that basis, which makes it the second doc-scope candidate in a row after lesson 09's C6.

> **An anomaly in the instrument, published rather than smoothed over (R7).** Sweeping the forged type byte across 12–200 on the distro build gives a boundary that **does not match upstream v8.9.1's source as read**. Types 18 and above behave exactly as that source predicts (`unknown record type N`). Types **12–16 are consumed silently** — no corruption reported, nothing in the LOG — and type **17** reports `checksum mismatch` with `dropping 0 bytes`, the signature of a reader expecting an 11-byte header where my re-stamp assumed 7. Upstream v8.9.1's `default:` branch should report all of them. Re-stamping for an 11-byte header instead makes *every* type mismatch, so the header size is 7 throughout and that is not the explanation. **Cause not established.** It does not touch §4.7's claim, which rests on the ≥18 band where source and measurement agree and which the LOG corroborates — but it does mean **`8.9.1-2` is not behaviourally identical to upstream `v8.9.1` in this file**, and nine lessons of this track have leaned on that package as "the old reader". Next run that builds from source should settle it alongside C5 and C6.

---

## Hands-On

Everything below runs in about a minute on a clean Ubuntu 24.04 box. `apt-get install -y rocksdb-tools librocksdb-dev` gives you 8.9.1 and `ldb` (R1).

**1. See the frame.** Build a one-batch DB and look at the whole WAL:

```cpp
Options o; o.create_if_missing = true;
o.avoid_flush_during_shutdown = true;     // without this the WAL is gone on close
o.compression = kNoCompression;
o.write_buffer_size = 256 << 20;          // and without this a flush may retire it
DB* db; DB::Open(o, dir, &db);
WriteOptions wo; wo.sync = true;
WriteBatch b; b.Put("alpha","AAAA"); b.Put("beta","BB");
printf("rep_ = %zu bytes, count = %u\n", b.GetDataSize(), b.Count());
db->Write(wo, &b);
delete db;
```

```bash
od -A d -t x1 $dir/0000*.log
```

**What to look for:** the file is exactly `7 + GetDataSize()` bytes. Byte 6 is `01`. Byte 7 onwards is the `WriteBatch` — find the fixed64 sequence and the fixed32 count from lesson 09 and confirm they are at WAL offsets 7 and 15. If your file is bigger than `7 + GetDataSize()`, you left compression on.

**2. Reproduce the CRC, and prove there is no offset term.** Self-test the table first or you will validate nonsense against nonsense:

```python
assert crc32c(b"123456789") == 0xE3069283          # do this first, always
def mask(c): return (((c >> 15) | ((c << 17) & 0xFFFFFFFF)) + 0xa282ead8) & 0xFFFFFFFF
stored, ln, t = struct.unpack_from('<IHB', d, off)
assert mask(crc32c(d[off+6 : off+7+ln])) == stored   # type byte || payload. That is all.
```

**What to look for:** it matches at offset 0 *and* at offset 32768. Now try adding lesson 04's `modifier(base, offset)` and watch every record fail — that is the SST rule, and the WAL does not use it.

**3. Make it fragment, and predict the split before you run it.** Write a value of 80000 bytes and, before looking, write down what you expect: type 2 at offset 0 with payload `32768 − 7`, type 3 at 32768 with the same, type 4 at 65536 with the remainder. **What to look for:** the three payload lengths summing to `GetDataSize()` exactly, and a file size of `65536 + 7 + remainder`.

**4. Catch the trailer.** Write 1057 single-`Put` batches with a 5-byte key and 4-byte value (31 bytes each), then 1058, and compare sizes. **What to look for:** 32767 then 32799 — and the single `00` byte at offset 32767 that appears only in the second file. The first file is a perfectly valid WAL that ends one byte inside a block with no terminator.

**5. Measure your own blast radius.** Write 2114 of those records, flip one bit in the payload of record *r*, and open with `wal_recovery_mode = kSkipAnyCorruptedRecords`:

```python
d[r*31 + 7 + 20] ^= 0x01        # one bit, one payload, nothing else touched
```

**What to look for:** exactly `1057 − r` records lost and block 1 completely intact. Then change the value length and re-run: the number of records you lose to one bit is the number of records you pack into 32 KB. `ldb dump_wal --walfile=...` shows the same thing from outside, printing records, then the corruption line, then resuming at 32768.

**6. Watch the modes disagree.** Copy the directory **once per scenario** — a corruption poisons the handle and every later probe in the same process returns the first error (R20.4) — and open the same damaged file under all four modes. **What to look for:** that the default (`kPointInTimeRecovery`, mode 2) is the one that opens, that mode 0 is *stricter* than it, and that a forged `length` and a real truncation produce the identical message.

---

## Where This Breaks Down

- **The 32 KB block is the resynchronisation unit, and that is the whole durability story of this layer.** There is no intra-block resync: no delimiters, no magic, no back-pointers. The reader's only trustworthy offset after a CRC failure is the next multiple of 32768. Everything in §4.5 follows from that one absence, and it cannot be tuned — `kBlockSize` is a `constexpr`, not an option.
- **Detection is strong; diagnosis is weak.** Three physically distinct faults collapse into two messages (§4.6). Operationally this means a WAL corruption message tells you *that* the frame is broken and roughly where, and essentially nothing about what broke it. Do not build an incident playbook that branches on `truncated record body` versus `checksum mismatch`.
- **The length field's indirect protection has one real cost.** It is not that corruption goes undetected — it does not. It is that the reader cannot *localise* the damage, which is precisely why it discards the block. A checksummed length would let it skip one record; the format trades that for 2 bytes per record and the simplicity of a single CRC.
- **`kSkipAnyCorruptedRecords` does not mean what it says.** Measured (§4.6), it skips and continues in exactly one situation — an unknown record type whose framing is intact. For every byte-level corruption it behaves like the others and loses the block. Choosing it does not buy the recovery its name promises.
- **`kAbsoluteConsistency` and `kPointInTimeRecovery` are indistinguishable at this layer.** Every difference between them lives above `log_reader.cc`. Any statement of the form "PointInTime tolerates X but Absolute does not" is a statement about `db_impl_open.cc`, which is **lesson 18**, and this entry deliberately does not make such claims beyond the measured table.
- **The meta-record path cannot fragment** (§2.3). It is fine today because `PredecessorWALInfo` and the timestamp-size record are small, and there is no check that would tell you if that changed.
- **Measured on 8.9.1, read at the pin.** §4.1–§4.6 rest on constants and a CRC expression verified identical in both versions. §4.7's 12–17 anomaly is an open discrepancy in the instrument itself and is the one result here that must not be generalised.

---

## Further Study

- [`docs/components/write_flow/03_wal.md` at the pin](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/docs/components/write_flow/03_wal.md) — the project's own WAL chapter. Accurate on the header and the CRC; §4.7 is where it overpromises.
- [`docs/components/write_flow/09_crash_recovery.md`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/docs/components/write_flow/09_crash_recovery.md) — the layer above this one; read it before lesson 18, not before lesson 11.
- [`db/log_reader.h` at the pin](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_reader.h) — `FragmentBufferedReader`, the second reader implementation this entry did not cover, used by the secondary-instance tailing path.

## Next Steps

1. **Settle the 12–17 anomaly (§4.7) with a source build**, together with register entries C5 and C6, which are blocked on the same thing. Three questions, one build.
2. **Read `FragmentBufferedReader`** ([L729-L1071](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_reader.cc#L729-L907)). It duplicates the whole switch with different state handling, and a diff of the two switches is the cheapest way to see which behaviours are essential and which are incidental.
3. **Item 11 (`write_thread.cc`) should measure the batch-size/blast-radius curve from §4.5 against real write-group sizes.** This entry showed the cost is `records per 32 KB`; the write group is what actually determines that number in a live system, and the two halves belong together.
4. **Exercise the recyclable header.** Everything here ran with `recycle_log_file_num = 0`, so the 11-byte header and the `kOldRecord` path were never written, only read. One fixture with recycling on would cover the other half of §1.3 and the mode-0 early return in §3.3.

## Sources

Read this run. Source links are permalinks at the exact commit read.

- [`db/log_format.h` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_format.h) — the whole format, 63 lines
- [`db/log_writer.cc` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_writer.cc) — `AddRecord` L87-L188, `EmitPhysicalRecord` L308-L359, `MaybeSwitchToNewBlock` L376-L397
- [`db/log_reader.cc` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_reader.cc) — `ReadRecord` L75-L354, `ReadMore` L508-L547, `ReadPhysicalRecord` L549-L695
- [`db/log_reader.h` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/log_reader.h)
- [`include/rocksdb/options.h` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/options.h) — `track_and_verify_wals` L725, `recycle_log_file_num` L1020, `wal_recovery_mode` L1531
- [`docs/components/write_flow/03_wal.md` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/docs/components/write_flow/03_wal.md)
- [`db/log_format.h` @ v8.9.1 (49ce8a10)](https://github.com/facebook/rocksdb/blob/49ce8a1064dd1ad89117899839bf136365e49e79/db/log_format.h) and [`db/log_reader.cc` @ v8.9.1](https://github.com/facebook/rocksdb/blob/49ce8a1064dd1ad89117899839bf136365e49e79/db/log_reader.cc) — the old reader
- [`db/log_format.h` @ v9.0.0 (98a14783)](https://github.com/facebook/rocksdb/blob/98a14783cdb1f962b9f7212e620605ca8dd57339/db/log_format.h) and [@ v10.2.1 (4b212257)](https://github.com/facebook/rocksdb/blob/4b2122578e475cb88aef4dcf152cccd5dbf51060/db/log_format.h) — bracketing the mask's introduction

## Takeaways

- **The WAL record payload is the `WriteBatch` bytes and nothing else**, and its 4-byte CRC is the only integrity any batch ever gets. Lesson 09's assertion, confirmed at the byte level.
- **`mask(crc32c(type || payload))`, with no positional modifier** — the exact inverse of the SST block trailer, which makes a WAL record relocatable and shifts the staleness guard onto the recyclable header's log number.
- **The length field is outside the CRC by design, and corruption of it is still always detected** — indirectly, by making the CRC span the wrong number of bytes. What is lost is not detection but localisation, and that loss is the reason for everything below.
- **One flipped bit costs the rest of its 32 KB block, exactly, and nothing beyond it.** Measured at `1057 − r` records across three positions. Under three of four recovery modes it costs the whole open instead.
- **Batch size is therefore a durability parameter.** Records lost to one bad bit = records packed into 32 KB. This is the rare case where the throughput advice and the durability advice point the same way.
- **`kPointInTimeRecovery` is the default, not the levelDB mode**, and mode 0 is the stricter of the two mid-file. **`kSkipAnyCorruptedRecords` skips almost nothing** it is assumed to skip.
- **The bit-7 "safely ignore" hatch has an undocumented version floor**, and 8.9.1 is below it — the fifth time this track has used the distro package as the old reader the pin describes, and the second time it has found the promise imperfect.
