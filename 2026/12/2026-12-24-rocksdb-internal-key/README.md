<!--
entry-meta
date: 2026-12-24
type: lesson
track: RocksDB
lesson: 01
category: Database Internals
title: The internal key: a 56-bit sequence number, an 8-bit type, and one uint64 that decides sort order
slug: rocksdb-internal-key
-->

# The internal key: a 56-bit sequence number, an 8-bit type, and one `uint64` that decides sort order

**2026-12-24 · RocksDB Track · Lesson 01 of 35**

## Where This Fits

- **Previous entry:** the [PostgreSQL capstone](../../../2026/12/2026-12-23-postgres-capstone/README.md) closed a 35-lesson track whose central object was a *mutable page addressed by block number*, with version visibility stored as a pair of transaction ids (`xmin`, `xmax`) inside each tuple header and resolved against a snapshot of in-flight xids.
- **The subject changes, and this is the sentence it changes to.** RocksDB's unit of storage is an *immutable file addressed by key range*, and version visibility is a **56-bit sequence number packed with an 8-bit value type into a single 8-byte little-endian trailer appended to every user key**. There is no header, no tuple, no page to update in place. A version is a key.
- **This lesson** reads `db/dbformat.h` and `db/dbformat.cc` at the pinned commit and establishes the trailer's exact bit layout, why the ordering is *ascending user key, descending sequence number*, how that descent is achieved without a single conditional on the sequence field, and the two sentinel keys that bracket a user key. It then makes a real internal key visible as bytes out of a real SST file.
- **What it sets up:** every later lesson. Item 02 (the SST footer) and item 03 (the data block) read the bytes *around* the trailer; item 19 (`Get`) and item 20 (the merge) depend on the descending order being free; item 26 (`compaction_iterator.cc`) is entirely a question of which sequence numbers survive. The one thing this lesson deliberately defers: the *source* of sequence numbers (`VersionSet::last_sequence_`) and how a write group allocates them, which is item 11.

## 0. Provenance, stated before anything else

A new subject reopens the provenance question. This lesson answers it explicitly rather than assuming.

| What | Which artefact | How it was established |
|---|---|---|
| Source claims (layout, constants, comparators) | `facebook/rocksdb` at **`3f56cbf410d680da46af16e6f19ab10da52be2f5`** — the commit of annotated tag `v11.14.0`, released 2026-12-02 | Every file read this run through the GitHub contents API with `sha` pinned to that commit. Every source permalink below is at that commit. |
| Measured claims (§5, the byte dump) | **RocksDB 8.9.1** — Ubuntu 24.04 `rocksdb-tools` / `librocksdb-dev` `8.9.1-2` from `noble/universe`, installed into this run's container | `ldb --version` → `ldb from RocksDB 8.9.1`; `dpkg-query -W rocksdb-tools` → `rocksdb-tools 8.9.1-2` |

**The gap is real and is not papered over.** The measurements in §5 come from a binary two major versions behind the pinned source. That is acceptable for *this* lesson and for a specific reason: the enum the measurement depends on carries, at the pin, the comment

> `// DO NOT CHANGE THESE ENUM VALUES: they are embedded in the on-disk data structures.`

— [`db/dbformat.h#L36-L40`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L36-L40) — and the dump in §5 independently reproduces **three** of its values (`0x01` for `Put`, `0x00` for `Delete`, `0x07` for `SingleDelete`) out of an SST file written by 8.9.1. Two versions apart, the same three bytes. That is a cross-version confirmation of the on-disk contract, not an assumption about it.

**Where the gap bites, it is named.** §6.1 documents one constant that provably *did* change between these two versions, found by reading the same file at both refs. Nothing in §5 depends on it.

## 1. The trailer: eight bytes, 56 bits for the sequence, 8 bits for the type

An internal key is a plain byte string with a fixed-width suffix:

```
<user_key bytes ...><8-byte little-endian fixed64 trailer>
                     └── trailer = (sequence << 8) | type
```

The whole packing and unpacking is four lines — [`db/dbformat.h#L217-L236`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L217-L236):

```cpp
// Pack a sequence number and a ValueType into a uint64_t
inline uint64_t PackSequenceAndType(uint64_t seq, ValueType t) {
  assert(seq <= kMaxSequenceNumber);
  // kTypeMaxValid is used in TruncatedRangeDelIterator, see its constructor.
  assert(IsExtendedValueType(t) || t == kTypeMaxValid);
  return (seq << 8) | t;
}

inline void UnPackSequenceAndType(uint64_t packed, uint64_t* seq, ValueType* t) {
  *seq = packed >> 8;
  *t = static_cast<ValueType>(packed & 0xff);
  // Commented the following two assertions in order to test key-value checksum
  // on corrupted keys without crashing ("DbKvChecksumTest").
  // assert(*seq <= kMaxSequenceNumber);
  // assert(IsExtendedValueType(*t));
}
```

The governing constants:

| Constant | Value | Where |
|---|---|---|
| `kNumInternalBytes` | `8` | [`dbformat.h#L171`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L171) |
| `kMaxSequenceNumber` | `((0x1ull << 56) - 1)` = **72,057,594,037,927,935** | [`dbformat.h#L127-L129`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L127-L129) |
| `ValueType` width | `unsigned char`, high bit reserved for SST encoding | [`dbformat.h#L36-L41`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L36-L41) |
| `kMaxValue` | `0x7F` — "Not used for storing records" | [`dbformat.h#L77`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L77) |

Three consequences follow from `(seq << 8) | type` and nothing else, and they are the whole lesson:

1. **The sequence number occupies the *high* 56 bits of the trailer word.** So comparing two trailers as `uint64` compares sequence numbers first and uses the type only as a tiebreak. No branch on `seq` is needed.
2. **The type occupies the low 8 bits, and `PutFixed64` writes little-endian.** So *on disk and in memory, the type byte sits immediately after the last user-key byte* — before the sequence bytes, not after them. This is not a detail; §5 shows a data block's shared-prefix encoder absorbing the type byte into the shared prefix because of it.
3. **`kMaxSequenceNumber` is `2^56 - 1`, not `2^64 - 1`.** Eight bits of every version stamp are permanently spent on a type enum that currently uses 26 of its 128 legal values.

The trailer is produced in exactly one place for the normal path — [`db/dbformat.cc#L57-L60`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc#L57-L60):

```cpp
void AppendInternalKey(std::string* result, const ParsedInternalKey& key) {
  result->append(key.user_key.data(), key.user_key.size());
  PutFixed64(result, PackSequenceAndType(key.sequence, key.type));
}
```

and, when a buffer already holds a bare user key, by appending the footer in place — [`dbformat.cc#L78-L81`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc#L78-L81) — which is what `InternalKey::ConvertFromUserKey` uses to avoid a `memcpy` ([`dbformat.h#L541-L545`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L541-L545)).

### 1.1 `ParsedInternalKey` — the unpacked form

[`dbformat.h#L176-L210`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L176-L210). Three fields, no encoding:

```cpp
struct ParsedInternalKey {
  Slice user_key;
  SequenceNumber sequence;
  ValueType type;
  ...
};
```

Two things worth noticing. The default constructor sets `sequence = kMaxSequenceNumber` and `type = kTypeDeletion` with the comment *"Make code analyzer happy … Intentionally left uninitialized (for speed)"* — `user_key` genuinely is left alone. And `SetTimestamp()` writes **through** `user_key`'s buffer via `const_cast`, because when user-defined timestamps are on, the timestamp lives *inside* the user key, as its suffix, not in the trailer:

```
<user_provided_key | ts><seqno + type>
```

That layout is stated in the header's own ASCII annotations on the extractor functions, e.g. [`ExtractTimestampFromKey`, `dbformat.h#L391-L398`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L391-L398). **RocksDB therefore has two orthogonal version axes** — a sequence number it assigns, and a timestamp the user supplies — and only one of them is in the trailer. The timestamp axis is out of scope for this lesson beyond that fact.

`InternalKeyEncodingLength` is the entire size model: `user_key.size() + 8` ([`dbformat.h#L213-L215`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L213-L215)).

## 2. `ValueType`: 26 named values, and the line that splits them

[`dbformat.h#L41-L78`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L41-L78). The enum is one flat namespace shared by three different destinations, and the comments are the only thing distinguishing them:

| Value | Name | Destination |
|---|---|---|
| `0x0` | `kTypeDeletion` | memtable + data block |
| `0x1` | `kTypeValue` | memtable + data block |
| `0x2` | `kTypeMerge` | memtable + data block |
| `0x3` | `kTypeLogData` | **WAL only** |
| `0x4`–`0x6` | `kTypeColumnFamily{Deletion,Value,Merge}` | **WAL only** |
| `0x7` | `kTypeSingleDeletion` | memtable + data block |
| `0x8` | `kTypeColumnFamilySingleDeletion` | **WAL only** |
| `0x9`–`0xD` | `kTypeBeginPrepareXID` … `kTypeNoop` | **WAL only** |
| `0xE` | `kTypeColumnFamilyRangeDeletion` | **WAL only** |
| `0xF` | `kTypeRangeDeletion` | **meta block** |
| `0x10` | `kTypeColumnFamilyBlobIndex` | Blob DB only |
| `0x11` | `kTypeBlobIndex` | memtable + data block |
| `0x12`, `0x13` | `kTypeBeginPersistedPrepareXID`, `kTypeBeginUnprepareXID` | **WAL only** |
| `0x14` | `kTypeDeletionWithTimestamp` | memtable + data block |
| `0x15` | `kTypeCommitXIDAndTimestamp` | **WAL only** |
| `0x16` | `kTypeWideColumnEntity` | memtable + data block |
| `0x17` | `kTypeColumnFamilyWideColumnEntity` | **WAL only** |
| `0x18` | `kTypeValuePreferredSeqno` | memtable + data block |
| `0x19` | `kTypeColumnFamilyValuePreferredSeqno` | **WAL only** |
| `0x1A` | `kTypeMaxValid` | validation sentinel only |
| `0x7F` | `kMaxValue` | never stored |

The split is enforced by one predicate, not by the type system — [`dbformat.h#L111-L125`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L111-L125):

```cpp
// Checks whether a type is an inline value type
// (i.e. a type used in memtable skiplist and sst file datablock).
inline bool IsValueType(ValueType t) {
  return t <= kTypeMerge || kTypeSingleDeletion == t || kTypeBlobIndex == t ||
         kTypeDeletionWithTimestamp == t || kTypeWideColumnEntity == t ||
         kTypeValuePreferredSeqno == t;
}

inline bool IsExtendedValueType(ValueType t) {
  return IsValueType(t) || t == kTypeRangeDeletion || t == kTypeMaxValid;
}
```

Read it as a hand-maintained membership list. `t <= kTypeMerge` covers `0x0`–`0x2`; the remaining five inline types are named one at a time. **Every addition of a new inline value type requires editing this disjunction**, and nothing forces it: a type added to the enum but omitted here simply fails `PackSequenceAndType`'s assertion in a debug build and is silently accepted in a release build, where the assertion is compiled out.

`GetEntryType` ([`dbformat.cc#L32-L55`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc#L32-L55)) is the second hand-maintained list, mapping the internal enum to the public `EntryType` the iterator API exposes, with a `default: return kEntryOther` catch-all — so a missing case there degrades to "other" rather than failing.

### 2.1 The range-tombstone sentinel

[`dbformat.h#L238-L239`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L238-L239):

```cpp
const uint64_t kRangeTombstoneSentinel =
    PackSequenceAndType(kMaxSequenceNumber, kTypeRangeDeletion);
```

A trailer of `(2^56 - 1) << 8 | 0x0F`. Because the sequence field is maximal, this sorts **before every real version of the same user key** — a fact item 21 and item 28 both depend on. Note that `kTypeRangeDeletion` is explicitly *not* an inline value type: range tombstones live in a meta block, and the only reason this value appears in a trailer at all is to make the sentinel sort correctly.

## 3. The ordering: ascending user key, descending sequence, descending type

`InternalKeyComparator` ([`dbformat.h#L416-L464`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L416-L464)) wraps a `UserComparatorWrapper` and nothing else. It is `final` under `NDEBUG` — the `#ifdef NDEBUG final #endif` is there so release builds can devirtualize `Compare` while debug builds can still subclass it for tests.

The hot path is inlined in the header, [`dbformat.h#L1210-L1228`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L1210-L1228):

```cpp
inline int InternalKeyComparator::Compare(const Slice& akey,
                                          const Slice& bkey) const {
  // Order by:
  //    increasing user key (according to user-supplied comparator)
  //    decreasing sequence number
  //    decreasing type (though sequence# should be enough to disambiguate)
  int r = user_comparator_.Compare(ExtractUserKey(akey), ExtractUserKey(bkey));
  if (r == 0) {
    const uint64_t anum = DecodeFixed64(akey.data() + akey.size() - kNumInternalBytes);
    const uint64_t bnum = DecodeFixed64(bkey.data() + bkey.size() - kNumInternalBytes);
    if (anum > bnum) {
      r = -1;
    } else if (anum < bnum) {
      r = +1;
    }
  }
  return r;
}
```

**Stage one** is the user's comparator over `ExtractUserKey` — a zero-copy `Slice` over the first `size() - 8` bytes ([`dbformat.h#L359-L366`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L359-L366)). **Stage two**, on a tie, is a single `uint64` comparison of the two trailers with the sign flipped. Three points worth making precise:

- **The descent costs nothing.** It is not `-(a.seq - b.seq)`; it is the *same* comparison with `-1` and `+1` swapped. The sequence number sits in the high bits, so one integer compare orders seq-then-type in a single step, and the "decreasing type" clause in the comment is a free side effect of the packing, not separate code. The comment itself concedes the type tiebreak should be unreachable: *"sequence# should be enough to disambiguate"*.
- **There are five more overloads**, declared at [`dbformat.h#L454-L463`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L454-L463). The `ParsedInternalKey`-vs-`ParsedInternalKey` one ([`dbformat.cc#L199-L218`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc#L199-L218)) *does* branch separately on `sequence` and then on `type`, because its inputs are unpacked. The mixed `Slice`-vs-`ParsedInternalKey` overload ([`dbformat.cc#L220-L238`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc#L220-L238)) re-derives the pack **inline** rather than calling the helper:

  ```cpp
  const uint64_t bnum = (b.sequence << 8) | b.type;
  ```

  That is `PackSequenceAndType`'s body copied by hand, minus the two assertions. It is correct today and it is a second site that must change if the packing ever does.
- **`CompareKeySeq` deliberately drops the type.** [`dbformat.h#L1231-L1249`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L1231-L1249) shifts both trailers right by 8 before comparing, so two entries for the same user key at the same sequence number but different types compare equal. The comment on the shift is exactly *"Shift the number to exclude the last byte which contains the value type."*

There is also a four-argument overload ([`dbformat.h#L1272-L1295`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L1272-L1295)) that *substitutes* a caller-supplied sequence number for the one in the key, unless it is `kDisableGlobalSequenceNumber` (`UINT64_MAX`, [`dbformat.h#L131-L132`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L131-L132)). That is the mechanism behind ingested files whose every key carries seqno 0 on disk and a single global seqno in the file's properties — item 33's subject. Note the asymmetry: it rebuilds the footer with `PackSequenceAndType(global_seqno, ExtractValueType(a))`, so the *type* still comes from the key while the sequence comes from outside it.

```mermaid
flowchart TD
  subgraph W["Write side"]
    PIK["ParsedInternalKey<br/>{user_key, sequence, type}"]
    PST["PackSequenceAndType()<br/>(seq &lt;&lt; 8) | type"]
    AIK["AppendInternalKey()<br/>user_key ++ PutFixed64(trailer)"]
    PIK --> PST --> AIK
  end

  subgraph BYTES["Encoded internal key (little-endian trailer)"]
    direction LR
    UK["user_key<br/>n bytes"]
    TB["type<br/>byte 0"]
    SB["sequence<br/>bytes 1..7 (56 bits)"]
    UK --- TB --- SB
  end

  AIK --> BYTES

  subgraph R["Read side"]
    EUK["ExtractUserKey()<br/>Slice(data, size-8)"]
    EIKF["ExtractInternalKeyFooter()<br/>DecodeFixed64(end-8)"]
    EVT["ExtractValueType()<br/>footer &amp; 0xff"]
    GIKS["GetInternalKeySeqno()<br/>footer &gt;&gt; 8"]
    PARSE["ParseInternalKey()<br/>Status, validates type &lt;= kMaxValue"]
  end

  BYTES --> EUK
  BYTES --> EIKF
  EIKF --> EVT
  EIKF --> GIKS
  BYTES --> PARSE

  subgraph CMP["InternalKeyComparator::Compare(Slice, Slice)"]
    S1["stage 1: user_comparator_.Compare(ExtractUserKey a, b)"]
    TIE{"r == 0 ?"}
    S2["stage 2: compare footers as uint64,<br/>sign flipped -> larger seq sorts FIRST"]
    OUT["result"]
    S1 --> TIE
    TIE -- "no" --> OUT
    TIE -- "yes" --> S2 --> OUT
  end

  EUK --> S1
  EIKF --> S2

  subgraph SENT["Sentinels built from the same pack"]
    MINP["SetMinPossibleForUserKey:<br/>seq = kMaxSequenceNumber, type = kValueTypeForSeek"]
    MAXP["SetMaxPossibleForUserKey:<br/>seq = 0, type = 0 (kTypeDeletion)"]
    RTS["kRangeTombstoneSentinel:<br/>seq = kMaxSequenceNumber, type = kTypeRangeDeletion"]
  end

  PST --> SENT
```

## 4. The two sentinels, and the constant that makes seeking work

Because order within a user key is *descending* by sequence, "smallest internal key for this user key" and "largest" are inverted relative to intuition. `InternalKey` spells both out — [`dbformat.h#L481-L493`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L481-L493):

```cpp
  // sets the internal key to be bigger or equal to all internal keys with this
  // user key
  void SetMaxPossibleForUserKey(const Slice& _user_key) {
    AppendInternalKey(&rep_, ParsedInternalKey(_user_key, 0, static_cast<ValueType>(0)));
  }

  // sets the internal key to be smaller or equal to all internal keys with this
  // user key
  void SetMinPossibleForUserKey(const Slice& _user_key) {
    AppendInternalKey(&rep_, ParsedInternalKey(_user_key, kMaxSequenceNumber, kValueTypeForSeek));
  }
```

- **Max** = sequence `0`, type `0`. A trailer of `0x0000000000000000`, the numerically smallest possible, which under the flipped comparison is the *largest* internal key for that user key.
- **Min** = sequence `kMaxSequenceNumber`, type `kValueTypeForSeek`. The largest trailer, hence the smallest key.

`kValueTypeForSeek` is where the packing leaks into a constant that must be maintained by hand. Its definition and the comment that explains it — [`dbformat.cc#L22-L29`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc#L22-L29):

```cpp
// kValueTypeForSeek defines the ValueType that should be passed when
// constructing a ParsedInternalKey object for seeking to a particular
// sequence number (since we sort sequence numbers in decreasing order
// and the value type is embedded as the low 8 bits in the sequence
// number in internal keys, we need to use the highest-numbered
// ValueType, not the lowest).
const ValueType kValueTypeForSeek = kTypeValuePreferredSeqno;
const ValueType kValueTypeForSeekForPrev = kTypeDeletion;
```

At the pin, `kValueTypeForSeek` is `kTypeValuePreferredSeqno` = **`0x18`**, and `kValueTypeForSeekForPrev` is `kTypeDeletion` = **`0x00`**. The requirement is "the highest-numbered `ValueType`" — meaning the highest-numbered *inline* one, since only inline types appear in memtable and data-block keys. That makes the constant a function of the enum, maintained manually. §6.1 shows it changing.

### 4.1 `LookupKey` — the one place the memtable key format is built

[`db/lookup_key.h#L19-L65`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/lookup_key.h#L19-L65) documents the layout in a comment, and the constructor at [`dbformat.cc#L245-L269`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc#L245-L269) builds it:

```
   klength  varint32               <-- start_
   userkey  char[klength]          <-- kstart_
   tag      uint64
                                   <-- end_
```

Three pointers into one buffer, and the point of the class is that **the same bytes are two different keys depending on where you start reading**:

| Accessor | Range | Used by |
|---|---|---|
| `memtable_key()` | `[start_, end_)` — includes the varint32 length prefix | the memtable's skiplist, whose nodes are length-prefixed |
| `internal_key()` | `[kstart_, end_)` — user key + 8-byte tag | any internal iterator |
| `user_key()` | `[kstart_, end_ - 8)` — note the literal `8`, not `kNumInternalBytes` | callers that want the bare key |

The buffer is `char space_[200]` inline, with `needed = usize + ts_sz + 13` ("A conservative estimate": up to 5 bytes of varint32 + 8 bytes of tag) and a heap fallback freed by an inline destructor. Copy, move, assignment: all four deleted. And the tag is built with the seek constant:

```cpp
  EncodeFixed64(dst, PackSequenceAndType(s, kValueTypeForSeek));
```

So a point lookup for `user_key` at snapshot sequence `s` becomes **the smallest internal key with sequence ≤ s**, and a single `Seek` on a sorted structure lands on the newest visible version. That is the entire read-visibility mechanism: no visibility map, no snapshot array scan at the key level, one comparison. Items 19 and 29 build on it.

## 5. Making a real internal key visible as bytes

Everything above is a code read. This section is a measurement, taken in this run's container against **RocksDB 8.9.1** (see §0).

### 5.1 Setup

```bash
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq rocksdb-tools librocksdb-dev
ldb --version                      # ldb from RocksDB 8.9.1
dpkg-query -W rocksdb-tools        # rocksdb-tools 8.9.1-2
which sst_dump ldb                 # /usr/bin/sst_dump /usr/bin/ldb
```

Both installed from `http://archive.ubuntu.com/ubuntu noble/universe`. Total elapsed: under 30 s for both packages.

### 5.2 Experiment A — what a flush keeps, and what the types look like

```cpp
// ik.cc — g++ -O0 ik.cc -o ik -lrocksdb
#include <rocksdb/db.h>
#include <rocksdb/options.h>
#include <cstdio>
using namespace rocksdb;
int main() {
  Options o; o.create_if_missing = true; o.disable_auto_compactions = true;
  DB* db; DB::Open(o, "/tmp/rl/db", &db);
  db->Put(WriteOptions(), "alpha", "v1");       // seq 1
  db->Put(WriteOptions(), "alpha", "v2");       // seq 2
  db->Put(WriteOptions(), "bravo", "w1");       // seq 3
  db->Delete(WriteOptions(), "bravo");          // seq 4
  db->SingleDelete(WriteOptions(), "charlie");  // seq 5
  db->Merge(WriteOptions(), "delta", "m1");     // rejected: no merge operator
  db->Put(WriteOptions(), "alpha", "v3");       // seq 6
  FlushOptions fo; fo.wait = true;
  printf("flush: %s\n", db->Flush(fo).ToString().c_str());
  printf("latest_seq: %llu\n", (unsigned long long)db->GetLatestSequenceNumber());
  delete db; return 0;
}
```

Output and dump:

```
flush: OK
latest_seq: 6

$ sst_dump --file=/tmp/rl/db/000009.sst --command=scan --show_properties
'alpha' seq:6, type:1 => v3
'bravo' seq:4, type:0 =>
'charlie' seq:5, type:7 =>
  # entries: 3
  # deletions: 2
  raw key size: 41
  raw value size: 2
```

**What to look for, and what it proves:**

- **`latest_seq` is 6, not 7.** The `Merge` consumed no sequence number, because no merge operator was configured and the write was rejected. Sequence numbers are allocated to *accepted* writes.
- **Three entries, not six.** `alpha`'s versions at seq 1 and seq 2 are **gone** — the flush already collapsed them, because no snapshot was held and a newer `kTypeValue` for the same user key makes older ones unreachable. A flush is a compaction over one input; it is not a dump of the memtable. Item 14 and item 26 own this.
- **The type bytes are `1`, `0`, `7`** — `kTypeValue`, `kTypeDeletion`, `kTypeSingleDeletion`, exactly the values the pinned enum declares, out of a binary two major versions older.
- **`charlie` survived as a `SingleDelete` for a key that was never written.** Nothing checks that a tombstone has anything to delete.
- **`raw key size: 41` for 17 bytes of user key** (`5 + 5 + 7`). The difference is `3 × 8 = 24`: the trailers, counted in the file's own properties.

### 5.3 Experiment B — the descending order, in hex

To keep multiple versions alive, hold snapshots. To see the raw bytes, turn compression off — in Experiment A the 60-byte block happened to be stored uncompressed despite Snappy being configured; a block with repeated content is not.

```cpp
  Options o; o.create_if_missing = true;
  o.disable_auto_compactions = true;
  o.compression = kNoCompression;             // <-- so the block is stored raw
  DB::Open(o, "/tmp/rl/db3", &db);
  db->Put(WriteOptions(), "k", "v1");                       // seq 1
  const Snapshot* s1 = db->GetSnapshot();                   // pins seq 1
  db->Put(WriteOptions(), "k", "v2");                       // seq 2
  const Snapshot* s2 = db->GetSnapshot();                   // pins seq 2
  db->Put(WriteOptions(), "k", "v3");                       // seq 3
  FlushOptions fo; fo.wait = true; db->Flush(fo);
```

```
snap1=1 snap2=2 latest=3
flush: OK

$ sst_dump --file=db3/ --command=scan
'k' seq:3, type:1 => v3
'k' seq:2, type:1 => v2
'k' seq:1, type:1 => v1

$ od -A d -t x1z -v db3/000009.sst | head -4
0000000 00 09 02 6b 01 03 00 00 00 00 00 00 76 33 02 07  >...k........v3..<
0000016 02 02 00 00 00 00 00 00 76 32 02 07 02 01 00 00  >........v2......<
0000032 00 00 00 00 76 31 00 00 00 00 01 00 00 00 00 01  >....v1..........<
0000048 aa 59 64 00 01 6b 00 2e 00 00 00 00 01 00 00 00  >.Yd..k..........<
```

Decoded by hand, byte for byte — this is the lesson's whole claim made literal:

| Offset | Bytes | Meaning |
|---|---|---|
| 0 | `00` | shared prefix length = 0 (first entry, a restart point) |
| 1 | `09` | non-shared length = 9 = 1 user-key byte + 8 trailer bytes |
| 2 | `02` | value length = 2 |
| 3 | `6b` | user key `k` |
| 4–11 | `01 03 00 00 00 00 00 00` | trailer, LE fixed64 = `0x0000000000000301` = 769 → **seq `769 >> 8` = 3, type `0x01`** |
| 12–13 | `76 33` | value `v3` |
| 14 | **`02`** | **shared prefix length = 2** |
| 15 | `07` | non-shared = 7 |
| 16 | `02` | value length = 2 |
| 17–23 | `02 00 00 00 00 00 00` | the non-shared tail; prepend the shared `6b 01` → key `6b 01 02 00 00 00 00 00 00`, trailer `0x0201` = 513 → **seq 2, type `0x01`** |
| 24–25 | `76 32` | value `v2` |
| 26–35 | `02 07 02` + `01 00 00 00 00 00 00` | same shape → trailer `0x0101` = 257 → **seq 1, type `0x01`** |
| 36–37 | `76 31` | value `v1` |
| 38–41 | `00 00 00 00` | restart array: one restart point, at block offset 0 |
| 42–45 | `01 00 00 00` | number of restarts = 1 |
| 46 | `00` | block trailer byte 1: compression type = `kNoCompression` |
| 47–50 | `01 aa 59 64` | block trailer bytes 2–5: the 4-byte checksum |
| 51– | `00 01 6b 00 2e …` | the index block: shared 0, non-shared 1, key `6b`, handle (offset 0, size `0x2e` = 46) |

Four things fall out of this that no amount of reading the header makes as vivid:

1. **The trailers descend down the block: `0x0301`, `0x0201`, `0x0101`.** Sorted ascending as byte strings, these put sequence 3 first. The "decreasing sequence number" in the comparator's comment is not a sort key the comparator imposes on top of byte order — once you accept the little-endian trailer, it *is* byte order with one sign flip, and the block builder needed no special case for it.
2. **The shared prefix is `02`, not `01`.** Entries 2 and 3 share two bytes with their predecessor: the user key `6b` **and the type byte `01`**. That is §1's consequence (2) paying off — because `PutFixed64` is little-endian, the type sits adjacent to the user key, so successive versions of one key with one type compress one byte further than they otherwise would. Had the trailer been big-endian, the shared prefix would be 1 and the three high-entropy sequence bytes would sit next to the user key.
3. **The high-order sequence bytes are all `00` and compress to nothing.** A 56-bit counter spends most of its life in its bottom three bytes, and five zero bytes per entry are exactly what the restart-interval encoder and the block compressor are good at. The 8-byte trailer is not an 8-byte cost at rest.
4. **The index key is `6b` — one byte, no trailer.** This block's index entry carries a *user key*, which the properties confirm (`index block size (user-key? 1, delta-value? 1)`). The 8-byte trailer is a property of memtable and data-block keys, not of every key in an SST. Item 05 owns why.

### 5.4 Worth running yourself

Change `o.compression` back to `kSnappyCompression` and re-run Experiment B. The `scan` output is identical and the `od` dump is unreadable — the first byte becomes a varint of the uncompressed length. **A byte-level exercise against RocksDB silently measures nothing unless compression is off**, which is the same failure shape as a TOAST experiment that pglz eats.

## 6. Where This Breaks Down

### 6.1 `kValueTypeForSeek` is a hand-maintained constant, and it has moved

Read the same file at the two refs this run read:

| Ref | `kValueTypeForSeek` | Numeric |
|---|---|---|
| `v8.9.1` ([`dbformat.cc#L29`](https://github.com/facebook/rocksdb/blob/6659475422306eaa455b08501ef349ca45bed1b5/db/dbformat.cc#L29)) | `kTypeWideColumnEntity` | `0x16` |
| `v11.14.0` / `3f56cbf4` ([`dbformat.cc#L28`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc#L28)) | `kTypeValuePreferredSeqno` | `0x18` |

The comment above it is byte-identical in both. The constant moved because `kTypeValuePreferredSeqno` (`0x18`) was added as a new *inline* type above `kTypeWideColumnEntity` (`0x16`), and "the highest-numbered `ValueType`" therefore changed. **Nothing in the source enforces the relationship.** There is no `static_assert` that `kValueTypeForSeek` is the maximum over `IsValueType`, and `IsValueType` is itself a hand-written disjunction (§2). A future inline type numbered above `0x18` that updates the enum and `IsValueType` but not this constant would produce a `LookupKey` whose tag is *not* the smallest internal key for its user key — and the failure would be a silently missed newest version at exactly one sequence number, not a crash. Compare PostgreSQL's expression VM, whose 94 opcodes are pinned to their dispatch table by a `StaticAssertDecl` that cannot be configured off; this is the same class of invariant with none of the enforcement.

### 6.2 Eight bytes per key, and 56 bits is the ceiling

- **`kMaxSequenceNumber` = 72,057,594,037,927,935.** At a sustained 1,000,000 writes/second that is **2,284 years**, so exhaustion is not a practical concern — but it is a *hard* ceiling with no widening path, because the width is on disk in every key ever written.
- **The 8 bytes are charged per entry, not per key.** Experiment A's properties show it: 41 bytes of raw key for 17 bytes of user key. For the short keys typical of a secondary index or a counter table, the trailer is the majority of the key. Experiment B is the extreme: 27 bytes of raw key for 3 bytes of user key, 88.9% overhead before compression.
- **Compression recovers most of it but not at the memtable.** The skiplist holds the full 8 bytes per entry, uncompressed, plus the varint length prefix. A 64 MB memtable full of 16-byte user keys spends roughly a third of its key bytes on trailers.

### 6.3 The type field is 8 bits wide and semantically overloaded

The enum mixes three destinations in one numbering (§2). The cost is that *validity is a predicate, not a type*: `IsValueType`, `IsExtendedValueType`, the `assert` inside `PackSequenceAndType`, the `default:` in `GetEntryType`, and `ParseInternalKey`'s `assert(result->type <= ValueType::kMaxValue)` ([`dbformat.h#L555-L577`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h#L555-L577)) are five separate hand-maintained gates on the same question. And two of `UnPackSequenceAndType`'s assertions are **commented out on purpose**, so a corrupted trailer unpacks to a nonsense sequence number and a nonsense type without complaint — deliberately, so that `DbKvChecksumTest` can feed corrupt keys through without crashing. That is a defensible tradeoff and it is also the reason corruption detection has to live in the block checksum rather than in key parsing.

### 6.4 The packing is open-coded in at least two places

`PackSequenceAndType` exists, and `InternalKeyComparator::Compare(const Slice&, const ParsedInternalKey&)` re-derives `(b.sequence << 8) | b.type` by hand anyway ([`dbformat.cc#L220-L238`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc#L220-L238)), skipping both assertions. `LookupKey::user_key()` likewise hardcodes `- 8` rather than `- kNumInternalBytes` ([`lookup_key.h#L39-L44`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/lookup_key.h#L39-L44)). Neither is a bug. Both are places a change to the trailer width or layout would have to find, and neither would fail to compile.

### 6.5 What this lesson did *not* verify

- **That `kValueTypeForSeek` is actually the maximum over `IsValueType` at the pin.** It is, by inspection of the enum (`0x18` is the largest value satisfying the disjunction), but no test or assertion in the files read this run checks it, and no run has grepped the tree for one.
- **Anything about where sequence numbers come from.** `VersionSet::last_sequence_`, write-group allocation, and what `WriteOptions` can do to the counter are items 09–11.
- **The memtable's own key format beyond `LookupKey`'s comment.** `inlineskiplist.h` is item 12.

## Hands-On

Reproduce §5 end to end, then push it one step further. All of it runs in a container with no cluster and no network beyond the package archive.

**1. Install and confirm the version pair.**

```bash
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq rocksdb-tools librocksdb-dev
ldb --version && dpkg-query -W rocksdb-tools librocksdb-dev
```

*What to look for:* print the version next to every number you record. A distro RocksDB is not the pinned RocksDB, and a byte layout that agrees across the two is evidence; a number that does not is a finding about one of them, not about "RocksDB".

**2. Build Experiment B with compression off and dump it.**

```bash
g++ -O0 ik2.cc -o ik2 -lrocksdb && ./ik2
sst_dump --file=/tmp/rl/db3/ --command=scan
od -A d -t x1z -v /tmp/rl/db3/*.sst | head -4
```

*What to look for:* the three trailers in descending order (`01 03 …`, `01 02 …`, `01 01 …` as written, i.e. `0x0301 > 0x0201 > 0x0101` as fixed64), and the **shared prefix byte of `02`** on the second and third entries. Confirm by hand that `02` means the type byte was shared, not just the user key. If your shared byte is `01`, your build is not little-endian and much of this lesson needs restating.

**3. Flip one thing at a time and watch the trailer change.**

Replace the three `Put`s with a `Put`, a `Delete` and a `Merge` (configure `o.merge_operator = MergeOperators::CreateStringAppendOperator()` so the `Merge` is accepted), hold snapshots between each, flush, and dump. *What to look for:* the low byte of the trailer walking `0x01`, `0x00`, `0x02`, and the shared-prefix length **dropping to 1** as soon as consecutive entries stop sharing a type byte. That drop is the clean demonstration that the type byte is inside the shared prefix.

**4. Prove the flush collapses versions.**

Re-run Experiment B with the two `GetSnapshot()` calls commented out. *What to look for:* `# entries: 1`. Then put them back and watch it return to 3. A snapshot is the only thing that made the older trailers observable at all — which is why every byte-level RocksDB experiment should either hold a snapshot or state that it is measuring post-collapse output.

**5. Compute the ceiling yourself.**

```bash
python3 -c "print((1<<56)-1, ((1<<56)-1)/1e6/86400/365.25, 'years at 1M writes/s')"
```

*What to look for:* `72057594037927935` and ~2,284 years. Then read `raw key size` out of `--show_properties` for both experiments and divide by the user-key bytes you actually wrote. The overhead number is the one that matters operationally; the ceiling is the one that does not.

## Further Study

- [`db/dbformat.h` at the pin](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h) — 1,373 lines. Beyond §1–§4 it also holds `IterKey` (a 39-byte inline buffer with a secondary buffer for timestamp swaps, from L605), `InternalKeySliceTransform`, and the range-tombstone key builders near L1188.
- [`db/dbformat.cc` at the pin](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc) — 293 lines, and the only file that defines the seek constants.
- [`db/lookup_key.h` at the pin](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/lookup_key.h) — short enough to read whole in one sitting.
- [`db/dbformat.cc` at `v8.9.1`](https://github.com/facebook/rocksdb/blob/6659475422306eaa455b08501ef349ca45bed1b5/db/dbformat.cc) — the comparison that produced §6.1.

## Next Steps

1. **Item 02 — the SST footer.** `table/format.{h,cc}`: the magic number this run saw as `9863518390377041911` in Experiment A's raw dump, `format_version` (5 in 8.9.1's default output), `BlockHandle`'s varint pair, and the bootstrap order a reader must follow. The `00 2e` index handle decoded in §5.3 is a `BlockHandle` and is the smallest possible worked example.
2. **Item 03 — the data block.** The `shared / non_shared / value_length` triple and the restart array decoded in §5.3 are the block format; item 03 reads `block_builder.cc` and `block.cc` and should cite §5.3's table rather than re-deriving it.
3. **Grep for an enforcement of §6.1's invariant** before item 06 (filters) — specifically, whether any test asserts `kValueTypeForSeek` is the maximum over `IsValueType`. If there is none, that is a candidate contribution: a `static_assert` or a unit test, small and mechanical.
4. **Start `tracks/rocksdb-run-playbook.md`** — done this run, since this run measured. The 8.9.1-from-`noble/universe` recipe and the compression trap belong there, not in a lesson.

## Sources

- [`db/dbformat.h` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.h)
- [`db/dbformat.cc` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/dbformat.cc)
- [`db/lookup_key.h` @ `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/lookup_key.h)
- [`db/dbformat.cc` @ `v8.9.1` (`66594754`)](https://github.com/facebook/rocksdb/blob/6659475422306eaa455b08501ef349ca45bed1b5/db/dbformat.cc)
- Measured locally this run: RocksDB `8.9.1-2` (`rocksdb-tools`, `librocksdb-dev`) from `http://archive.ubuntu.com/ubuntu noble/universe`; `sst_dump --command=scan|raw --show_properties`, `od -A d -t x1z`, and the two C++ programs quoted in §5.

## Takeaways

- **An internal key is a user key plus `(seq << 8) | type` as a little-endian fixed64.** That one expression produces the sort order, the seek sentinels, and the range-tombstone sentinel; there is no second mechanism.
- **"Descending sequence number" costs one sign flip, not a branch.** Put the counter in the high bits and byte order does the work — the block builder, the skiplist and the merge heap all inherit it for free.
- **Little-endian puts the type byte next to the user key**, which is why successive versions of one key share *user key + 1 byte* of prefix. Measured: shared prefix `02` for a 1-byte key.
- **A flush is a compaction.** Without a snapshot, older versions of a key never reach the SST, so a byte-level experiment that forgets to hold one measures a collapsed file and reports success.
- **`kValueTypeForSeek` is an unenforced invariant that has already moved once** — `0x16` at `v8.9.1`, `0x18` at `v11.14.0` — and a future miss would show up as one silently invisible version, not as a crash.
- **56 bits is a 2,284-year ceiling at a million writes a second, and the 8 bytes are a 24-byte-per-three-entries tax you pay today.** The second number is the one to design around.
