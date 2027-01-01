<!--
entry-meta
date: 2027-01-01
type: lesson
track: RocksDB
lesson: 09
category: Database Internals
title: WriteBatch's record format
slug: rocksdb-write-batch-record-format
-->

# WriteBatch's record format

**2027-01-01 · RocksDB Track · Lesson 09 of 35**

## Where This Fits

- **Part I is finished.** Lessons 01–08 took one SST apart from the footer inwards and ended at
  [`block_based_table_reader.cc`'s `Open()`](../../2026/12/2026-12-31-rocksdb-table-reader-open/README.md),
  which established what a reader pulls into memory and who owns it. Everything up to here was about a file
  that already exists.
- **Part II starts at the other end of the lifecycle**: the bytes a client hands the engine. This lesson
  covers the one container every write passes through — `WriteBatch` — its twelve-byte header, its record
  grammar, the single parser that decodes it, and the arithmetic that turns one batch into N internal keys.
- **It sets up items 10 and 11 directly.** The WAL (item 10) stores `WriteBatch` representations verbatim
  inside its own framing, so today's `rep_` is tomorrow's log payload; and `write_thread.cc` (item 11) groups
  batches by the count field this lesson shows is trusted without being checked.
- **One thing today settles from lesson 01**: the internal key's 56-bit sequence number has, until now, been
  a field seen only in finished SSTs. This lesson shows where the number is *allocated* — and that the batch
  carries exactly one of them on the wire, not one per record.

---

## 0. Provenance

Two artefacts again, the pattern established by lesson 01 and unchanged since.

| | artefact | used for |
|---|---|---|
| **Source** | `facebook/rocksdb` at **`3f56cbf4`** (the track pin, tag `v11.14.0`) | every code claim, every line number, every permalink |
| **Measured** | Ubuntu noble/universe **`librocksdb-dev` / `rocksdb-tools` 8.9.1-2** | every number, every hex dump, every `Status` string |

**What bridges them for this lesson.** Three things, and they are stronger than Part I's bridges:

1. The format is **defined in a comment at the top of the file** rather than derived from code
   ([`write_batch.cc` L10-L36](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L10-L36)),
   and `kHeader` is a
   [`constexpr size_t kHeader = 12`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch_internal.h#L82)
   in a header, not a version-gated option. There is no `format_version` here and no negotiation.
2. The record tags **are** the `ValueType` enum from lesson 01, whose own source comment forbids changing the
   numbers because they are embedded in on-disk structures. Five of them were re-read out of an 8.9.1 `rep_`
   this run and matched.
3. Every `Status` string this entry quotes from 8.9.1 was located as a **string literal at the pin** —
   `"WriteBatch has wrong count"`, `"bad WriteBatch Put"`, `"malformed WriteBatch (too small)"` — so the
   control flow that produces them is the same control flow.

**Where the gap is real and is stated at the point of use:** §4's DB-level outcomes (which writes are
rejected, what `DB::Open` does afterwards) were measured on 8.9.1 and the **pin was only read, not run**.
The read is specific enough to name the functions and the ordering, and it is presented as a read.

---

## 1. The twelve-byte header and the record grammar

### 1.1 The whole format, in the file's own words

`WriteBatch` has exactly one data member that matters, `rep_`, a `std::string`. Its grammar is stated as a
comment before the first `#include`
([L10-L36](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L10-L36)):

```
WriteBatch::rep_ :=
   sequence: fixed64
   count:    fixed32
   data:     record[count]
record :=
   kTypeValue                varstring varstring
   kTypeDeletion             varstring
   kTypeSingleDeletion       varstring
   kTypeRangeDeletion        varstring varstring
   kTypeMerge                varstring varstring
   kTypeColumnFamilyValue    varint32 varstring varstring
   ...
   kTypeNoop
varstring :=
   len:  varint32
   data: uint8[len]
```

Four properties follow from that grammar alone and all four matter later:

- **The header is 12 bytes, fixed, never varint.** 8 bytes of sequence little-endian, then 4 bytes of count
  little-endian. `kHeader = 12` is the one constant
  ([`write_batch_internal.h` L82](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch_internal.h#L82)),
  and the accessors are raw loads at fixed offsets, not a parse:

  ```cpp
  uint32_t WriteBatchInternal::Count(const WriteBatch* b) {
    return DecodeFixed32(b->rep_.data() + 8);          // L800-L802
  }
  SequenceNumber WriteBatchInternal::Sequence(const WriteBatch* b) {
    return SequenceNumber(DecodeFixed64(b->rep_.data()));   // L808-L810
  }
  ```

- **There is ONE sequence number for the whole batch**, not one per record. The per-record sequence is
  implicit in position. §3 measures exactly how.
- **Records are self-delimiting but not self-locating.** Every length is a varint prefix; there is no
  per-record length, no offset array, no restart points. You cannot seek into a `WriteBatch`. The only way
  to reach record *k* is to parse records 0…*k*−1 — which is why `Iterate` is the single entry point in §2,
  and why the count field cannot be checked without a full scan.
- **The column family is encoded by choosing a different tag**, not by a flag. `kTypeValue` means
  "default CF"; `kTypeColumnFamilyValue` means "a varint32 CF id follows". Default-CF writes therefore pay
  **zero** bytes for column-family addressing, and the CF id is a separate decode branch rather than a field
  that is always present.

### 1.2 Writing a record: `WriteBatchInternal::Put`

The builder for the commonest record is twenty lines and contains no surprises except the ones worth naming
([L876-L909](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L876-L909)):

```cpp
Status WriteBatchInternal::Put(WriteBatch* b, uint32_t column_family_id,
                               const Slice& key, const Slice& value) {
  if (key.size() > kMaxWriteBatchKeySize)   return Status::InvalidArgument("key is too large");
  if (value.size() > uint32 max)            return Status::InvalidArgument("value is too large");

  LocalSavePoint save(b);
  WriteBatchInternal::SetCount(b, WriteBatchInternal::Count(b) + 1);
  if (column_family_id == 0) { b->rep_.push_back(char(kTypeValue)); }
  else { b->rep_.push_back(char(kTypeColumnFamilyValue)); PutVarint32(&b->rep_, column_family_id); }
  PutLengthPrefixedSlice(&b->rep_, key);
  PutLengthPrefixedSlice(&b->rep_, value);
  b->content_flags_.store(... | ContentFlags::HAS_PUT, std::memory_order_relaxed);
  if (b->prot_info_ != nullptr) { b->prot_info_->entries_.emplace_back(...); }
  return save.commit();
}
```

- **`SetCount` runs first, before the bytes.** The count field is maintained incrementally by every builder;
  nothing recomputes it at the end. A record appended by any path that forgets `SetCount` is invisible to the
  count and therefore, per §2, fatal.
- **The key-size ceiling is not `UINT32_MAX`** but
  [`kMaxWriteBatchKeySize = UINT32_MAX - kNumInternalBytes`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L99-L101),
  with the reason in the comment: the user key grows by the 8-byte trailer of lesson 01 when it becomes an
  internal key, and `BlockBuilder` assumes the result still fits a `uint32_t`. **The SST's block format
  reaches back and constrains the write API's argument validation** — a Part I fact surfacing in Part II.
- **`LocalSavePoint` is a scope guard for `max_bytes_`, and it is the only rollback in the builder**
  ([`write_batch_internal.h` L280-L306](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch_internal.h#L280-L306)).
  It snapshots `(size, count, content_flags)` on construction; `commit()` checks
  `batch_->max_bytes_ && rep_.size() > max_bytes_` and, if so, `resize`s the string back, restores the count
  and the flags, trims `prot_info_->entries_` and returns `Status::MemoryLimit()`. Note what that means:
  **the oversized record is appended first and truncated after.** The peak allocation is the limit plus one
  record, not the limit.
- **Per-key protection lives beside `rep_`, never inside it.** `prot_info_->entries_` is an `autovector` of
  `ProtectionInfoKVOC64`; `GetBytesPerKey()` returns a hard-coded 8. §3 measures that the wire form is
  byte-identical with and without it.

### 1.3 Measured: every record type, byte for byte

8.9.1, `WriteBatch::Data()` dumped as hex with the header split out as `seq|count|records`.

| batch | size | `Count()` | `rep_` (hex) |
|---|---|---|---|
| empty | 12 | 0 | `0000000000000000` `00000000` |
| `Put("alpha","v1")` | 22 | 1 | … `01000000` **`01`**`05`​`616c706861`​`02`​`7631` |
| `Delete("alpha")` | 19 | 1 | … `01000000` **`00`**`05`​`616c706861` |
| `SingleDelete("al")` | 16 | 1 | … `01000000` **`07`**`02`​`616c` |
| `DeleteRange("a","z")` | 17 | 1 | … `01000000` **`0f`**`01`​`61`​`01`​`7a` |
| `PutLogData("hello")` | 19 | **0** | … **`00000000`** **`03`**`05`​`68656c6c6f` |
| `Put("alpha","v1")` + `PutLogData("LD")` + `Put("bravo","v2")` | 36 | **2** | … `02000000` `0105616c7068610276 31` `03024c44` `0105627261766f027632` |
| `Put(200-byte key,"v")` | 217 | 1 | … `01000000` `01` **`c801`** `6b…6b` `01` `76` |

Everything checks against the grammar by hand: `Put("alpha","v1")` is
`1 (tag) + 1 (varint 5) + 5 + 1 (varint 2) + 2 = 10`, and `12 + 10 = 22`. The 200-byte key's length is
`c8 01`, a **two-byte** varint — the first record in this track where a length prefix widens, and the reason
`GetDataSize()` is not a function of the key and value sizes alone.

Tag bytes read directly out of 8.9.1's `rep_`: `kTypeDeletion` **`0x00`**, `kTypeValue` **`0x01`**,
`kTypeLogData` **`0x03`**, `kTypeSingleDeletion` **`0x07`**, `kTypeRangeDeletion` **`0x0f`**. (Merge's
record tag was not dumped; the SST entry it produced in §3 carried `type:2`.)

**The result that is not in the grammar: `PutLogData` does not increment the count.**
[`WriteBatch::PutLogData` L1878-L1883](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L1878-L1883)
is four lines — `LocalSavePoint`, `push_back(kTypeLogData)`, `PutLengthPrefixedSlice`, `commit()` — and
there is **no `SetCount` call**. So a batch can be 19 bytes long with `Count() == 0`, and the three-record
batch above reports 2. `count` is not "records in `rep_`"; it is **"records that will become internal
keys"**. §2 shows the parser agreeing with that definition, and §3 measures the sequence-number consequence.

**Measured: `protection_bytes_per_key` changes nothing on the wire.**
`WriteBatch(0, 0, 8, 0)` and `WriteBatch(0, 0, 0, 0)`, same `Put("alpha","v1")`, produced **byte-identical**
22-byte `rep_`, with `GetProtectionBytesPerKey()` returning 8 and 0 respectively. The eight bytes per key are
an in-memory side-channel in `prot_info_`, not a wire field — which also means they are **not** carried
across the serialization boundary the public string constructor opens in §4.

---

## 2. `Iterate`: one parser, and the count contract

### 2.1 Split decode from dispatch

There is exactly one decoder for the record grammar, and it is a free function:
[`ReadRecordFromWriteBatch`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L392-L530)
(L392-L530). It reads the tag, advances by one, and switches. The shape repeats for every family:

```cpp
case kTypeColumnFamilyValue:
  if (!GetVarint32(input, column_family)) return Status::Corruption("bad WriteBatch Put");
  FALLTHROUGH_INTENDED;
case kTypeValue:
  if (!GetLengthPrefixedSlice(input, key) || !GetLengthPrefixedSlice(input, value))
    return Status::Corruption("bad WriteBatch Put");
  break;
```

**The CF-tagged case falls through into the default-CF case after eating the varint.** That is the whole
column-family mechanism in the parser: one extra varint, then identical code. The consequence for anyone
decoding by hand is that *the only difference between a CF record and a default-CF record is the tag and a
varint*, so mis-identifying the tag silently shifts every subsequent field — there is no length field to
resynchronise on.

`WriteBatchInternal::Iterate`
([L541-L790](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L541-L790))
is dispatch only. It loops while `input` is non-empty, calls the decoder, and switches on the tag a second
time to call the right `Handler` virtual. Three details are load-bearing:

| detail | line | why it matters |
|---|---|---|
| `found++` only on `s.ok()` for **key-producing** tags | L595 onward | the parser's own notion of "how many internal keys is this" |
| `case kTypeLogData: handler->LogData(blob); empty_batch = false; break;` — **no `found++`** | [L655-L659](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L655-L659) | the parser agrees with `PutLogData`: log data is in the bytes, out of the count |
| `whole_batch = (begin == kHeader) && (end == rep_.size())` | L549-L550 | the count check is skipped for sub-ranges, which is how transactions iterate one sub-batch |

And the contract itself, at the bottom
([L783-L788](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L783-L788)):

```cpp
if (handler_continue && whole_batch && found != WriteBatchInternal::Count(wb)) {
  return Status::Corruption("WriteBatch has wrong count");
}
```

**Read the order carefully: the check is at the END.** `Iterate` has already driven the handler through
every record it could parse before it compares `found` to `count`. For a `Handler` that inserts into a
memtable, that means **the side effects happen first and the verdict comes afterwards.** §4 measures what
that costs.

### 2.2 `content_flags_` and the `DEFERRED` bit

A second field shadows `rep_`: `content_flags_`, an `std::atomic<uint32_t>` of
[fourteen bits](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L81-L96)
— `HAS_PUT`, `HAS_DELETE`, `HAS_MERGE`, `HAS_BEGIN_PREPARE`, `HAS_PUT_ENTITY`, `HAS_TIMED_PUT` and so on,
plus `DEFERRED = 1 << 0`. Each builder ORs its bit in as it appends, so a batch built through the API knows
what it contains for free, and `DBImpl::WriteImpl` can ask `batch->HasMerge()` without a scan (it does
exactly that, to decide whether the write group may go parallel —
[`db_impl_write.cc` L1309](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/db_impl/db_impl_write.cc#L1309)).

`DEFERRED` is the escape hatch. The string constructors set it and nothing else:

```cpp
WriteBatch::WriteBatch(const std::string& rep)
    : content_flags_(ContentFlags::DEFERRED), max_bytes_(0), rep_(rep) {}   // L200-L206
```

A batch made from bytes has **no idea what it contains**, so `ComputeContentFlags()` runs a whole `Iterate`
with a `BatchContentClassifier` handler to find out, the first time anyone asks. Two consequences: a
deserialized batch pays an extra full scan on its first `HasMerge()`/`HasPut()` query, and every
`assert(content_flags_ & (DEFERRED | HAS_PUT))` inside `Iterate` is satisfied trivially for it — **the
debug-build cross-check between the flags and the bytes is disabled precisely for the batches that did not
build their own flags.**

---

## 3. One batch becomes N internal keys

### 3.1 The rule in the code

The translation from one batch to many internal keys happens in `MemTableInserter`, the `Handler` that
`WriteBatchInternal::InsertInto` drives
([`write_batch.cc` L2045](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L2045)).
It holds a single `SequenceNumber sequence_` and advances it through one four-line function
([L2230-L2234](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L2230-L2234)):

```cpp
void MaybeAdvanceSeq(bool batch_boundry = false) {
  if (batch_boundry == seq_per_batch_) { sequence_++; }
}
```

That equality test is the whole policy, and it is worth stating as a truth table, because it is the
difference between plain writes and the transaction modes item 31 will cover:

| `seq_per_batch_` | called with `batch_boundry` | advances? | meaning |
|---|---|---|---|
| `false` (plain `DB::Write`) | `false` — after each key | **yes** | one sequence number per key |
| `false` | `true` — at a `kTypeNoop`/`kTypeCommitXID` marker | no | markers are free |
| `true` (WritePrepared/WriteUnprepared) | `false` — after each key | no | keys inside a sub-batch share a number |
| `true` | `true` — at a boundary marker | **yes** | one sequence number per sub-batch |

So the same `Iterate` walk produces two completely different sequence layouts depending on one bool, and
the markers that cost nothing in one mode are the only things that cost anything in the other.

The caller side is where the count field gets its authority
([`db_impl_write.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/db_impl/db_impl_write.cc#L1297-L1344)):

```cpp
total_count += WriteBatchInternal::Count(writer->batch);   // L1306
...
seq_inc = seq_per_batch_ ? valid_batches : total_count;    // L1344
...
const SequenceNumber current_sequence = last_sequence + 1; // L1415
last_sequence += seq_inc;
// Seqno assigned to this write are [current_sequence, last_sequence]
```

**`Count()` is read, not verified, and it sizes the sequence-number reservation.** Keep that sentence; §4
is entirely about it.

### 3.2 Measured: the fan-out

One DB, `kNoCompression`, `disable_auto_compactions`, a `stringappend` merge operator built through
`MergeOperator::CreateFromString`. One standalone `Put`, then **seven calls on one batch**, then a second
batch, then a flush and an `sst_dump --command=scan`.

```
seq after open                 = 0
seq after 1 standalone Put     = 1
  before Write     header seq=0 count=6  size=72
  Write status = OK
  after Write      header seq=2 count=6  size=72
seq 1 -> 7   (delta = 6, batch Count() = 6)
  batch 2 after Write  header seq=8 count=2  size=26
seq after batch 2              = 9
```

```
'aaa_pre' seq:1, type:1 => x
'k1'      seq:7, type:1 => v1-again
'k2'      seq:3, type:0 =>
'k3'      seq:4, type:7 =>
'k4'      seq:5, type:2 => m1
'k5'      seq:6, type:1 => v5
'm1'      seq:8, type:1 => w1
'm2'      seq:9, type:1 => w2
```

Five results, in order of how much they change the model:

1. **`DB::Write` stamps the batch's header in place.** The header seq went from **0 to 2** on an object the
   caller still owns. `WriteBatchInternal::SetSequence` writes into the user's `std::string`
   ([L812-L814](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L812-L814)),
   so **a `WriteBatch` is not reusable across `Write` calls without thinking about it**, and `Data()` returns
   different bytes before and after a write. The second batch came back stamped **8**, which is
   `last_sequence(7) + 1`.
2. **Seven calls, `Count() == 6`, sequence delta exactly 6.** The seventh call was `PutLogData`. The
   identity that holds is `Δ GetLatestSequenceNumber() == Count()`, **not** the number of mutating calls.
3. **Record position *is* sequence offset.** Header seq 2, and the surviving records carry 3, 4, 5, 6, 7 in
   exactly their order of appending — `Delete k2`→3, `SingleDelete k3`→4, `Merge k4`→5, `Put k5`→6,
   `Put k1 (again)`→7. The first record, `Put k1 v1`, took seq 2 and **is not in the file**: R2 applies
   inside a single batch exactly as it applies across batches, and the later `k1` at seq 7 shadowed it
   through the flush's compaction iterator.
4. **`PutLogData` consumed no sequence number**, confirming §1.3 and §2.1 at the DB level. Between `Merge k4`
   at seq 5 and `Put k5` at seq 6 there is no gap.
5. **A batch is a log, not a map.** Two `Put`s of `k1` in one batch are two distinct internal keys at two
   distinct sequence numbers. Nothing deduplicates; `DuplicateDetector` exists in the includes but is a
   `seq_per_batch_` concern, not a plain-write one.

---

## 4. Composition, and what a forged count costs

### 4.1 Appending, and the one piece of arithmetic

[`WriteBatchInternal::Append`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L3493-L3541)
is how a write group's batches are merged, and it is a string concatenation that skips twelve bytes:

```cpp
SetCount(dst, Count(dst) + src_count);
dst->rep_.append(src->rep_.data() + WriteBatchInternal::kHeader, src_len);
dst->content_flags_.store(dst_flags | src_flags, std::memory_order_relaxed);
```

**The source's header is discarded entirely** — both its count (folded into `dst`'s) and its sequence number
(meaningless; the group gets one reservation). Hence the size identity
([L3543-L3549](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc#L3543-L3549)):

```cpp
size_t WriteBatchInternal::AppendedByteSize(size_t l, size_t r) {
  if (l == 0 || r == 0) return l + r;
  return l + r - WriteBatchInternal::kHeader;
}
```

which `DBImpl::WriteImpl` uses at L1307 to size the whole write group before it writes anything.

**Measured**, by doing it by hand with only public API — `b1.Data() + b2.Data().substr(12)`, count field set
to `Count(b1) + Count(b2)`:

```
[append] 26 + 23 -> 37   (a+b-12 = 37)  counts 2+2=4
[append] Iterate=OK  Count()=4 puts=3 dels=1
[append] Write=OK    seq now 4
```

A batch assembled from two other batches' bytes parses, counts and writes. **The format composes by
concatenation** — which is precisely what makes the WAL able to store a batch verbatim (item 10) and what
makes the next result possible.

### 4.2 The count field is load-bearing and unguarded

`WriteBatch` has a **public** constructor from bytes
([`write_batch.h` L476-L478](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/write_batch.h#L476-L478)):

```cpp
// Constructor with a serialized string object
explicit WriteBatch(const std::string& rep);
explicit WriteBatch(std::string&& rep);
```

That is the entire documentation. It is the constructor a replication shipper, a WAL-tailing consumer or a
test harness would reach for. The question this section answers is what happens when the bytes it is given
are internally inconsistent — specifically when the count field disagrees with the records.

The write path, **read at the pin**, orders its steps like this:

```mermaid
flowchart TD
  A["DB::Write(wo, batch)"] --> B["WriteImpl: for each writer in group<br/>total_count += WriteBatchInternal::Count(batch)<br/>L1306 — the count field is READ, never checked"]
  B --> C["seq_inc = total_count  (L1344)<br/>reserve [current_sequence, last_sequence]"]
  C --> D["WriteGroupToWAL(...)  L1396-L1399<br/>rep_ bytes are made DURABLE, unparsed"]
  D --> E["WriteBatchInternal::InsertInto(...)  L1484-L1488<br/>FIRST time anything parses the records"]
  E --> F["Iterate drives MemTableInserter<br/>record i inserted at current_sequence + i"]
  F --> G{"found == Count()?<br/>L783-L788"}
  G -->|yes| H["SetLastSequence(last_sequence)<br/>records become visible"]
  G -->|no| I["Status::Corruption<br/>'WriteBatch has wrong count'"]
  I --> J["HandleMemTableInsertFailure  L2160-L2170<br/>SetBGError(kMemTable) — NOT gated on paranoid_checks<br/>sequence is never published"]
  J --> K["every later write returns the same Corruption<br/>and the bad bytes are already in the WAL"]

  style D fill:#ffe6e6
  style G fill:#fff4cc
  style K fill:#ffd6d6
```

**Measured on 8.9.1.** A valid three-`Put` batch, count field overwritten with `1`, handed to `DB::Write`:

| probe | result |
|---|---|
| `Iterate` (standalone, no DB) | `Corruption: WriteBatch has wrong count`, **after** parsing all 3 records (`puts=3`) |
| `db->Write(...)` | `Corruption: WriteBatch has wrong count` |
| sequence afterwards | advanced by **1** — the forged count, not the record count |
| `Get("low1")` / `Get("low2")` / `Get("low3")` | `a` / `NotFound` / `NotFound` |
| `rocksdb.background-errors` | **`0`** |
| every subsequent `db->Put(...)` | `Corruption: WriteBatch has wrong count` |
| `db->Flush()` | `Corruption: WriteBatch has wrong count` |
| `db->Resume()` | `Corruption: WriteBatch has wrong count` |
| `delete db;` then `DB::Open(...)` | **`Corruption: WriteBatch has wrong count`** |

And the count-too-high case (claim 5, supply 2) behaves the same at the DB level — `Write` fails, sequence
advances by **0**, neither key is visible, and the database is equally unopenable afterwards.

Three things to take from that table.

1. **`low1` is visible and `low2`/`low3` are not, and that is exactly correct behaviour.** All three were
   inserted into the memtable, at sequence numbers `2`, `3` and `4`; only `2` fell inside the reservation,
   so `SetLastSequence` was never reached and the read snapshot stayed at 2. Records above the published
   sequence are present in memory and unreadable. The pin's own documentation says so in as many words:
   *"If memtable insertion fails (partial batch write), the sequence is not published to prevent readers
   from seeing incomplete data"*
   ([`docs/components/write_flow/05_sequence_numbers.md` L65](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/docs/components/write_flow/05_sequence_numbers.md#L65)).
   **This is a guardrail working, not a bug**, and it is the reason a partial batch does not become a torn
   write.
2. **The whole-DB stop is deliberate and the code says why.** The mechanism is
   [`DBImpl::HandleMemTableInsertFailure` L2160-L2170](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/db_impl/db_impl_write.cc#L2160-L2170):

   > *"A non-OK status on memtable insert indicates that the state implied by the WAL has diverged from the
   > in-memory state. This could be because of a corrupt write_batch (very bad), or because the client
   > specified an invalid column family…"*

   followed by an unconditional `error_handler_.SetBGError(status, BackgroundErrorReason::kMemTable)`.
   **Controlled**: running the identical experiment with `paranoid_checks = false` produced an identical
   table, row for row. That distinguishes this path from
   [`WriteStatusCheck` L2092-L2103](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/db_impl/db_impl_write.cc#L2092-L2103),
   which *is* gated on `paranoid_checks` — so the option does not reach this failure, and the entry states
   that as a measured negative rather than as a prediction.
3. **`rocksdb.background-errors` reports `0` while the DB is refusing every write.** The standard health
   property did not move. Do not use it to detect this state; use the `Status` of the write.

### 4.3 The part that is not explained by the design: recovery

The one result above that the code comments do **not** account for is the last row. The malformed bytes
reached the WAL at step D, before anything parsed them, so they are replayed at every subsequent open and
fail the same check. Measured, every `WALRecoveryMode`, each with `paranoid_checks` both true and false:

| `wal_recovery_mode` | `DB::Open` |
|---|---|
| `kAbsoluteConsistency` | `Corruption: WriteBatch has wrong count` |
| `kTolerateCorruptedTailRecords` | `Corruption: WriteBatch has wrong count` |
| `kPointInTimeRecovery` | `Corruption: WriteBatch has wrong count` |
| **`kSkipAnyCorruptedRecords`** | **`Corruption: WriteBatch has wrong count`** |

`kSkipAnyCorruptedRecords` is the mode whose contract is to ignore corruption and recover what it can, and
it does not ignore this. The layering explains it — the WAL *record's* own framing and CRC are perfectly
valid (item 10's subject), and the inconsistency is inside the payload, below the level `log_reader.cc`
adjudicates — but the pin's own write-flow doc asserts the opposite outcome, saying the WAL "may be
truncated to remove the failed write" (same line, L65). **It was not truncated in any of eight
configurations.**

**`RepairDB` does recover it, completely.** Same poisoned directory, distinct values so nothing can be
confused:

```
  [before repair] open=Corruption: WriteBatch has wrong count
RepairDB = OK
  [after repair]  open=OK seq=5  contents: base=ZERO k0=AAA k1=BBB k2=CCC keep=KEEP
```

All three records of the batch that claimed to hold one were recovered, with correct values, alongside the
writes either side of it. So `repair.cc`'s log reader tolerates the count mismatch that `DB::Open`'s does
not — a divergence between two replay paths over the same bytes, and a question item 18 inherits.

**Register candidate 6**, entered in [`tracks/rocksdb-registers.md`](../../tracks/rocksdb-registers.md) after
two searches that both returned genuine nulls (`incomplete_results: false`, trap 95):
`repo:meta/rocksdb` for an existing issue on the unopenable-database outcome → **0 results**; for
`kSkipAnyCorruptedRecords` failing to skip a corrupt `WriteBatch` payload → **0 results**. The candidate is
deliberately narrow, and it is **not** "RocksDB stops the DB on a corrupt batch" — §4.2 shows that is
intended and commented. It is the two documentation gaps: the pin's write-flow doc says the WAL may be
truncated and it is not, and the public string constructor carries one line of comment with no warning that
an inconsistent `rep_` is durably fatal and unreachable by every recovery mode.

---

## Hands-On

Thirty seconds of setup (R1), then three things to look at. `apt-get install -y rocksdb-tools librocksdb-dev`
and build each file with `g++ -O0 -g x.cc -o x -lrocksdb`.

**1. Print the grammar.** Dump `b.Data()` as hex for each record type and check the arithmetic by hand:

```cpp
#include <rocksdb/write_batch.h>
#include <cstdio>
using namespace rocksdb;
int main() {
  WriteBatch b; b.Put("alpha","v1"); b.PutLogData("LD"); b.Delete("bravo");
  Slice d = b.Data();
  printf("size=%zu count=%u : ", d.size(), b.Count());
  for (size_t i=0;i<d.size();i++) printf("%02x%s",(unsigned char)d[i], (i==7||i==11)?"|":"");
  printf("\n");
}
```

*What to look for:* the count reads **2**, not 3, and the `03` tag for the log-data record sits between the
two counted records. Then change the key to 200 bytes and watch the length prefix become `c8 01`.

**2. Watch the header get stamped.** Print the first twelve bytes before and after `db->Write`, and print
`GetLatestSequenceNumber()` either side.

*What to look for:* the header seq is `0` before and the DB's next sequence after — `Write` mutates your
object. Then add a `PutLogData` and confirm the delta equals `Count()`, not the number of calls you made.
Hold snapshots between writes if you want the shadowed versions to survive the flush (R2).

**3. Break the count and watch the blast radius — in a throwaway directory.** Build a valid batch, overwrite
`rep_[8..11]`, reconstruct with `WriteBatch(rep)`, write it, then keep going:

```cpp
WriteBatch g; g.Put("k0","A"); g.Put("k1","B"); g.Put("k2","C");
std::string r = g.Data(); r[8] = 1;                 // claims 1, supplies 3
WriteBatch b(r);
printf("write = %s\n", db->Write(WriteOptions(), &b).ToString().c_str());
printf("next  = %s\n", db->Put(WriteOptions(), "after", "Z").ToString().c_str());
```

*What to look for:* `Get("k0")` succeeds and `Get("k1")` does not, though both are in the memtable; the next
ordinary `Put` fails with the batch's error; `rocksdb.background-errors` still says `0`; and after
`delete db`, `DB::Open` on that directory fails for good. Then call `RepairDB(dir, Options())` and open it
again — everything comes back, including the records the count denied. **Do not point this at a directory
you care about.**

---

## Where This Breaks Down

- **The format has no version field and no checksum over itself.** Every structure in Part I had both a
  magic number and a CRC; `rep_` has neither. Integrity comes entirely from the layer above — the WAL
  record's CRC (item 10) — and consistency comes entirely from one `uint32` that §4 shows is trusted before
  it is checked. `protection_bytes_per_key` is the nearest thing to a defence and §1.3 measured that it is
  **not on the wire**, so it protects a batch inside one process and nothing that crosses a boundary.
- **The count check is structurally too late to be a guard.** Putting it at the end of `Iterate` is what
  makes it cheap — you get it free from a walk you were doing anyway — but it means the only code that can
  detect the inconsistency is code that has already applied the records, and by then the bytes are in the
  WAL. A cheaper pre-parse would cost a full scan, which is exactly what the format's lack of an offset
  array forbids. **The grammar's economy and the lateness of the check are the same design decision.**
- **No random access, ever.** No offsets, no per-record length, no index. A consumer that wants record 400
  of a 500-record batch parses 400 records. For the WAL's sequential replay that is free; for anything that
  wants to filter a large batch it is not, and there is no hook for it.
- **`Count()` is a `uint32` and the key size is bounded by one too**, but nothing bounds the batch's byte
  length except `max_bytes_`, which defaults to 0 (off) and which §1.2 shows overshoots by one record
  before truncating.
- **The scope of §4's DB-level results.** They were measured on 8.9.1 and the pin was read, not run. The
  ordering that makes them possible (count read → WAL → parse) is visibly unchanged at the pin, and the
  `Status` strings match, but the **recovery** rows in particular deserve a re-run once this track does its
  first source build — the same build register C5 is waiting on.
- **`Data()` returns `const std::string&`, not a `Slice`**, at 8.9.1 and at the pin
  ([`write_batch.h` L380](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/write_batch.h#L380)).
  Harmless, but it means `.ToString()` does not compile on it and a `Slice` taken from it is borrowed from a
  buffer that the next `Put` may reallocate.

---

## Further Study

- [`db/write_batch.cc` at the pin](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc) — 3,585 lines, of which the grammar is 27 and the rest is handlers.
- [`docs/components/write_flow/05_sequence_numbers.md`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/docs/components/write_flow/05_sequence_numbers.md) — the project's own account of sequence allocation, useful and, on one line, contradicted by measurement.
- [`utilities/write_batch_with_index/write_batch_with_index.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/utilities/write_batch_with_index/write_batch_with_index.cc) — the index that §1's "no random access" forces you to build separately; it carries its own copy of the same count check.

## Next Steps

1. **Item 10 inherits the payload.** Read `log_format.h`'s 32 KB blocks knowing that the thing being framed
   is exactly the `rep_` of this lesson, and settle where the WAL record's CRC sits relative to the batch
   bytes — §4's "the framing is valid, the payload is not" claim is asserted here and proved there.
2. **Settle the repair divergence.** `repair.cc` recovered a batch that `DB::Open` refused. Find which reader
   each uses and why one tolerates the count mismatch; item 18 owns it, but the answer may be one function.
3. **Re-run §4.3 at the pin** once the track does its first source build, together with register C5. Both
   are blocked on the same thing, and both are currently honest measurements of 8.9.1 with a careful read of
   the pin beside them.
4. **Item 11 should measure `Append` for real**, through a real write group rather than by hand, and check
   whether `AppendedByteSize`'s `l == 0 || r == 0` special case is ever exercised in practice.

## Sources

- [`db/write_batch.cc` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch.cc)
- [`db/write_batch_internal.h` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/write_batch_internal.h)
- [`include/rocksdb/write_batch.h` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/write_batch.h)
- [`db/db_impl/db_impl_write.cc` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/db_impl/db_impl_write.cc)
- [`docs/components/write_flow/05_sequence_numbers.md` @ 3f56cbf4](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/docs/components/write_flow/05_sequence_numbers.md)
- [meta/rocksdb issue #15204](https://github.com/meta/rocksdb/issues/15204) — the only open issue either `WriteBatch` search returned, and unrelated (a 3.8 % construction-speed regression with explicit CF handles)

## Takeaways

- **Twelve bytes, then records, and that is the whole container.** 8-byte sequence, 4-byte count, no version,
  no magic, no checksum. Everything else in the format is one tag byte and varint-prefixed strings.
- **The header carries one sequence number; position supplies the rest.** Record *i* lands at
  `header_seq + i`, and `Δ GetLatestSequenceNumber() == Count()` — measured 6 for a batch of seven calls,
  because `PutLogData` is in the bytes and out of the count.
- **`count` means "records that will become internal keys"**, which is why `PutLogData` does not touch it and
  why a 19-byte batch can legitimately report `Count() == 0`.
- **A batch is a log, not a map.** Two writes of one key in one batch are two internal keys at two sequence
  numbers; the older is dropped by the flush, not by the batch.
- **The count field sizes the sequence reservation before anything parses the records, and the records reach
  the WAL before anything parses them either.** A count that lies is therefore durable, and on 8.9.1 it
  leaves a database that no `wal_recovery_mode` will open and only `RepairDB` will rescue — while
  `rocksdb.background-errors` reports zero throughout.
- **Stopping the DB on that failure is deliberate and commented; `paranoid_checks` does not reach it.** The
  part worth reporting upstream is narrower: a documentation line that promises WAL truncation that does not
  happen, and a public constructor with one line of comment and no warning.
