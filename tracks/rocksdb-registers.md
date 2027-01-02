# RocksDB Track — Contribution Candidate Register

**Opened 2026-12-28 by the lesson 05 run. Seven candidates and one open question as of 2027-01-02
(C4 by the lesson 07 run, C5 by the lesson 08 run, C6 by the lesson 09 run, C7 by the lesson 10
run).** Under the policy
this track has carried since lesson 01:
a register starts once there are **three** candidates, and **no entry is made without first searching
for an existing upstream assertion, comment or issue.** The search is recorded beside each entry, and
"the search returned nothing" is recorded as weak evidence, not as proof of novelty.

**Numbering is permanent and never reused.** `C<n>` is a candidate — something that could become a
patch or an issue. `Q<n>` is an **open question** — something a run noticed and could not settle;
a question is promoted to a candidate only when a run settles it.

**Nothing here is submitted.** Posting to `github.com/meta/rocksdb` as Aryant is a human action and
an unattended run must not take it. This file is the queue, not the outbox — the same rule the
PostgreSQL track's 23-entry register ended on.

**Search endpoint, learned the hard way (trap 92, extended 2026-12-31).** `mcp__github__get_file_contents`
works against `facebook/rocksdb`. `mcp__github__search_issues`, `search_pull_requests` **and
`search_code`** all fail for that owner — 422 for the issue endpoints, and `search_code` returns a
well-formed `total_count: 0` with `incomplete_results: true`, which is **worse, because it looks like a
real negative**. All three must be given `repo:meta/rocksdb`.

---

## C1 — `kValueTypeForSeek` changed value between shipped releases and nothing records it in the file

**From lesson 01 (2026-12-24).** `kValueTypeForSeek` is `kTypeWideColumnEntity` (`0x16`) at `v8.9.1`
and `kTypeValuePreferredSeqno` (`0x18`) at the pin. It is the type byte stamped into a *shortened
separator* by `FindShortestInternalKeySeparator` and `FindShortInternalKeySuccessor`
(`index_builder.cc` L81-L123, re-read this run), so its value is embedded in index blocks of every
SST written by a given release — in a file whose header records no such thing.

**Why it may matter.** `dbformat.h`'s own comment says the enum values are embedded in on-disk data
structures and must not change. `kValueTypeForSeek` is a *sentinel chosen from* that enum, and
changing which member it names changes the bytes written without changing any member's value, so the
comment's rule is technically satisfied while the written bytes differ between releases.

**Status: argued, not demonstrated.** No run has yet produced a case where a reader behaves
differently because of it — the sentinel only has to sort above every real type, which both values
do. **To settle it, construct a file with a key whose own type byte sits between `0x16` and `0x18`
and compare seek results across the two readers.** Until then this is a documentation candidate at
most. **Search:** not yet run for this entry specifically.

## C2 — A bad magic number is reported as an unsupported `format_version`

**From lesson 02 (2026-12-25).** Truncating one byte off a valid `format_version = 6` SST produces
`Corrupt or unsupported format_version: 1536`. The real fault is the magic number, but
`enforce_table_magic_number` defaults to 0, so the only gate reached is
`IsSupportedFormatVersionForRead`'s fall-through and the message names the wrong field.

**Why it matters.** This is the first error an operator sees on a truncated or misidentified SST,
and it sends them to look at `format_version` compatibility — a configuration question — when the
file is simply not an SST, or not intact. The fix is a message, not a behaviour change.

**Status: reproduced, specific, low risk.** `Footer::DecodeFrom` (`table/format.cc`, re-read this
run at L1-L180) already distinguishes the legacy magic and the extended magic; a third branch that
says "this does not look like a block-based SST" when the magic matches nothing known is a few
lines. **Search 2026-12-28:** `repo:meta/rocksdb is:open corrupt or unsupported format_version
error message misleading magic number` → **0 results**.

## C3 — `GetBlockCompressionType` is an unchecked one-byte overread in a release build

**From lesson 04 (2026-12-27).** `GetBlockCompressionType(contents)` asserts
`contents.has_trailer`, but `has_trailer` lives inside `#ifndef NDEBUG` (`format.h` L516-L520). In
a shipped build the assertion is gone **and so is the field**, so calling it on a trailerless block
reads `data[size]` — one byte past the block — with no diagnostic of any kind.

**Why it matters.** It is the only guard on that call, and it is compiled out of every build anyone
actually runs. The read is one byte, so it is unlikely to fault, which is precisely what makes it
the kind of thing that is never noticed.

**Status: read, not triggered.** No run has produced a caller that reaches it with a trailerless
block; `VerifyChecksumInBlocks` passes `maybe_compressed = false` and takes a different path
(lesson 04 §4). **To settle it, find a caller.** If none exists the candidate is a hardening patch
rather than a bug fix — still worth the issue, because the next caller added will not know.
**Search 2026-12-28:** `repo:meta/rocksdb is:open block trailer compression type assertion
overread release build` → **0 results**.

---

## C4 — `BLOCK_CHECKSUM_COMPUTE_COUNT` undercounts every table open by exactly one

**From lesson 07 (2026-12-30).** `RecordTick(ioptions_.stats, BLOCK_CHECKSUM_COMPUTE_COUNT)` exists
in exactly one place in the codebase: `BlockFetcher::CheckBlockChecksum` (`block_fetcher.cc`
L65-L72). The properties block is the one block whose checksum verification does **not** go through
`BlockFetcher` — `ReadTablePropertiesHelper` fetches it with `verify_checksums = false`, parses it,
and then calls the bare `VerifyBlockChecksum` directly (`meta_blocks.cc` L612-L630). That call ticks
nothing.

**Why it matters.** The ticker is documented as counting block checksum computations and is used
exactly that way — this log used it as a coverage oracle in lessons 04, 05 and 07, and the RocksDB
wiki presents it as the way to tell what an operation touched. It is wrong by one per table open,
always in the same direction, and the one it misses is the block every other subsystem reads first.
Any inference of the form "the counter did not move, so nothing was verified" is false by one.

**Measured.** `SstFileReader::Open` on three fv6 fixtures, 400 keys each, `kCRC32c`,
`Options::statistics = CreateDBStatistics()`: **2** on a no-filter flat-index file (metaindex +
index), **3** with a Bloom filter, **5** with one index partition and one filter partition
(metaindex + top-level index + 1 index partition + top-level filter + 1 filter partition). In all
three the properties block is verified — corrupting one bit of `rocksdb.num.entries` fails the open
with `block checksum mismatch … offset 16633 size 898` — and contributes zero.

**Status: measured, reproducible in 30 seconds, and the smallest fix in the register.** It is one
`RecordTick` (and a matching `BLOCK_CHECKSUM_MISMATCH_COUNT` on the corruption branch) next to the
`VerifyBlockChecksum` calls in `meta_blocks.cc`, or a documented exclusion if the omission is
intentional — but nothing in the code says it is. The one judgement call for whoever files it: the
properties path verifies *twice* on the global-seqno retry branch (L622-L630), so the patch has to
decide whether that counts as one computation or two. Say which in the issue.
**Search 2026-12-30:** `repo:meta/rocksdb is:issue BLOCK_CHECKSUM_COMPUTE_COUNT properties block
checksum not counted statistics ticker` → **0 results**.

---

## Q1 — Can an index partition be empty? Two iterators spin because nobody knows

**From lesson 05 (2026-12-28).** `PartitionedIndexIterator::FindBlockForward`
(`partitioned_index_iterator.cc` L128-L144) is a `do { ... } while (!block_iter_.Valid())` whose own
comment reads: *"the while loop inherits from two-level-iterator. We don't know whether a block can
be empty so it can be replaced by an 'if'."* The inherited loop is
`TwoLevelIndexIterator::SkipEmptyDataBlocksForward` (`two_level_iterator.cc` L155-L169), and
`SkipEmptyDataBlocksBackward` is its mirror.

**What the write path suggests.** `PartitionedIndexBuilder::MaybeFlush`
(`index_builder.cc` L247-L263) refuses to cut when `sub_index_builder_->index_block_builder_` is
empty, and `Finish` (L327-L337) pops a trailing empty partition before counting. So on the face of
it an empty leaf partition cannot be produced by this writer.

**Why it is a question and not a candidate.** "This writer cannot produce one" is not "no file
contains one": SSTs are written by other releases and, in principle, by other tools. Turning the
loops into `if`s is only safe if a malformed file with an empty partition is *rejected* rather than
silently iterated — and lesson 05 §7.2 showed that 8.9.1 happily accepts a block its own reader
cannot seek. **Settle it by construction**: build an SST whose partitioned index contains an empty
leaf, by any means including hand-editing and re-stamping the checksums (trap R8), and see what the
pin does with it. If it is rejected at `Block::Block`, the `while` is provably an `if` and that is a
small, verifiable patch. If it is accepted, the loop is load-bearing and the comment should say so.

**Search 2026-12-28:** `repo:meta/rocksdb is:open partitioned index two level index block
interpolation search` → **0 results**. (Broad on purpose; a narrower query for the loop itself
found nothing either.)

---

## C5 — A read-only DB reports no block-cache statistics at all for point lookups

**From lesson 08 (2026-12-31). Measured on 8.9.1; the mechanism is unresolved and is recorded that way.**
Identical DB directory, identical `Options` object (the same `statistics` shared_ptr, `set_stats_level(kAll)`),
identical 572 point lookups of present keys — a 2×2 over {`DB::Open`, `DB::OpenForReadOnly`} × {`Get`, batched
`MultiGet`} has **exactly one blind cell**:

| open | read API | bytes demonstrably inserted (ΔGetUsage) | `BLOCK_CACHE_ADD` | `..._DATA_ADD` | `..._BYTES_WRITE` | `MEMTABLE_MISS` |
|---|---|---|---|---|---|---|
| `DB::Open` | `Get` | 459,592 | 111 | 109 | 457,584 | 572 |
| `DB::Open` | batched `MultiGet` | 459,544 | 111 | 109 | 457,552 | 572 |
| `OpenForReadOnly` | batched `MultiGet` | 459,464 | 111 | 109 | 457,456 | 572 |
| **`OpenForReadOnly`** | **`Get`** | **459,432** | **2** | **0** | **7,616** | **0** |

459 KB of data blocks entered the block cache and `BLOCK_CACHE_BYTES_WRITE` reported **7,616** — the open-time
index and filter inserts and nothing else. `NUMBER_KEYS_READ`, `BYTES_READ` and `GET_HIT_L0` are zero too. The
legacy `MultiGet(ro, keys, values)` overload is blind with `Get`; only the batched overload reports.
`DB::GetDBOptions().statistics.get()` compares **equal** to the pointer passed in, in every row, so the
statistics object is not the cause.

**Why it matters.** `DB::OpenForReadOnly` is what read-replicas, offline tooling and most analysis scripts
use, and the block-cache tickers are the documented way to answer "is my cache working". On that handle they
answer **zero**, silently, for the most-used read API — and the failure is undetectable from inside, because
the counters that *do* work (`BLOOM_FILTER_*`, `BLOCK_CHECKSUM_COMPUTE_COUNT`) move normally. This log used
`BLOCK_CHECKSUM_COMPUTE_COUNT` on read-only handles for four lessons without noticing, and lesson 08 nearly
published a table of zeros.

**The control that makes it a finding rather than a broken harness.** The same 572 lookups against **absent**
keys give `BLOOM_FILTER_USEFUL` 565 and `BLOOM_FILTER_FULL_POSITIVE` 7 — **identical to the digit in both
open modes**, and 565 + 7 = 572 — while `BLOCK_CACHE_FILTER_HIT` is 572 read-write and 0 read-only. The split
is exactly where the `RecordTick` lives: inside the table reader on `rep_->ioptions.stats` it survives;
routed through `GetContext::get_context_stats_` or recorded by the DB layer it does not.

**What the source says.** `~GetContext() = default` (`table/get_context.h` L141) and `ReportCounters()`
(`table/get_context.cc` L265) must be called by hand; a code search across the pin finds it in four files,
`db/version_set.cc` not among them. At 8.9.1 `Version::Get` *does* call it (`db/version_set.cc` L2435, L2444,
L2517, each guarded by `db_statistics_ != nullptr`, itself initialised from `cfd_->ioptions()->stats` at
L2188) and `DBImplReadOnly::GetImpl` *does* exist with its own `RecordTick(stats_, MEMTABLE_MISS)`
(`db/db_impl/db_impl_readonly.cc` L116). **At the pin the whole override is gone** — no `Get`, no `GetImpl`,
only `MultiGet*` — so a read-only point lookup falls through to `DBImpl`.

**Status: measured and reproducible in two minutes; cause not established and the pin NOT tested.** Either the
8.9.1 override is off the path this `Get` takes, or `Version::db_statistics_` is null while
`ImmutableOptions::stats` is not. **This one must not be filed until a source build settles which**, because
"read-only statistics are broken" filed against a version where the override has already been deleted is
noise. That source build is Next Step 1 of the lesson 08 entry and would be the first of this track.
**Search 2026-12-31:** `repo:meta/rocksdb is:open block cache statistics tickers not recorded for point
lookup Get path GetContext ReportCounters` → **0 results**; `repo:meta/rocksdb BLOCK_CACHE_DATA_ADD zero
BLOCK_CACHE_BYTES_WRITE missing point lookup statistics wrong` → **2 results, neither related**
([#16000](https://github.com/meta/rocksdb/issues/16000), [#16001](https://github.com/meta/rocksdb/issues/16001)).
`repo:meta/rocksdb GetContext ReportCounters Version::Get statistics block cache` over pull requests → **1
result**, [#3490](https://github.com/meta/rocksdb/pull/3490) (2018, merged), *"Avoid unnecessary big for-loop
when reporting ticker stats stored in GetContext"*, whose body confirms the reporting call has lived in
`Version::Get` since at least then. **That PR is the strongest single piece of evidence here** and whoever
files this should open with it.

---

## C6 — A `WriteBatch` whose count field lies leaves a database that no recovery mode will open, and the project's own write-flow doc says otherwise

Entered 2027-01-01 by the lesson 09 run. **This is the register's first candidate that is a
documentation defect rather than a code one, and the scope is narrow on purpose — read the "what this
is NOT" paragraph before citing it.**

**The measurement (8.9.1).** A valid three-`Put` batch, its 4-byte count field overwritten with `1`,
reconstructed through the **public** `WriteBatch(const std::string& rep)` constructor and handed to
`DB::Write`:

| probe | result |
|---|---|
| `db->Write(...)` | `Corruption: WriteBatch has wrong count` |
| sequence advance | **1** — the forged count, not the record count |
| `Get("low1")` / `("low2")` / `("low3")` | `a` / `NotFound` / `NotFound` |
| `rocksdb.background-errors` | **`0`** |
| every later `Put`, `Flush`, `Resume` | same `Corruption` |
| `DB::Open` after `delete db` | **`Corruption: WriteBatch has wrong count`, permanently** |

The reopen failure was reproduced across **all four `wal_recovery_mode`s — `kAbsoluteConsistency`,
`kTolerateCorruptedTailRecords`, `kPointInTimeRecovery` and `kSkipAnyCorruptedRecords` — with
`paranoid_checks` both `true` and `false`. Eight configurations, eight identical failures.**
`RepairDB` recovered the directory completely, including **all three** records of the batch that
claimed to hold one, with correct values (`base=ZERO k0=AAA k1=BBB k2=CCC keep=KEEP`). The
count-too-high case (claim 5, supply 2) bricks the database identically while landing nothing.

**The mechanism, read at the pin.** `total_count += WriteBatchInternal::Count(writer->batch)`
(`db_impl_write.cc` L1306) → `seq_inc = total_count` (L1344) → `WriteGroupToWAL` (L1396-L1399) →
`InsertInto` (L1484-L1488) → the `found != Count()` check at the **end** of `Iterate`
(`write_batch.cc` L783-L788). The count is read to size the sequence reservation and the bytes are made
durable, both before anything parses the records.

**WHAT THIS IS NOT, and this is two thirds of the behaviour.** Do not file, and do not let a later run
restate this as "RocksDB bricks on a corrupt batch":

- **The partial visibility is a guardrail working.** All three records were inserted, at sequence 2, 3
  and 4; only 2 fell inside the reservation, so `SetLastSequence` was never reached. The pin's own
  `docs/components/write_flow/05_sequence_numbers.md` L65 states the intent: *"If memtable insertion
  fails (partial batch write), the sequence is not published to prevent readers from seeing incomplete
  data."* That is the design preventing a torn write, and it worked.
- **The whole-DB stop is deliberate and commented.** `DBImpl::HandleMemTableInsertFailure`
  (`db_impl_write.cc` L2160-L2170): *"A non-OK status on memtable insert indicates that the state
  implied by the WAL has diverged from the in-memory state. This could be because of a corrupt
  write_batch (very bad)…"*, followed by an unconditional `SetBGError(..., kMemTable)`. **Control run:**
  the identical experiment with `paranoid_checks = false` produced a row-for-row identical table, which
  is what distinguishes this path from `WriteStatusCheck` (L2092-L2103), the one that *is* gated.

**THE CANDIDATE IS THE TWO DOCUMENTATION GAPS, AND NOTHING ELSE:**

1. **The same doc line (L65) promises WAL truncation that does not happen** — *"the WAL may be truncated
   to remove the failed write"*. It was not truncated in any of the eight configurations. Either the doc
   is wrong or the truncation is conditional on something the doc does not name. **This is the stronger
   half: it is a factual claim in the repository, checkable, and measured false on 8.9.1.**
2. **The public string constructor is documented in one line.**
   `// Constructor with a serialized string object` (`include/rocksdb/write_batch.h` L476-L478) — no
   warning that an internally inconsistent `rep_` is durably fatal, that the count field is trusted
   before it is validated, or that no `wal_recovery_mode` will recover from it. This is the constructor
   a replication shipper or WAL-tailing consumer reaches for.

**Searches, both run 2027-01-01, both `repo:meta/rocksdb` per trap 92/95, both with
`"incomplete_results": false` so both are genuine nulls:**

- `is:issue` on the unopenable-database outcome after a corrupt `WriteBatch` → **0 results**.
- `is:issue` on `kSkipAnyCorruptedRecords` failing to skip a corrupt `WriteBatch` payload → **0 results**.
- `search_code` for `"WriteBatch has wrong count"` → **3 hits**, all the check itself
  (`db/write_batch.cc` twice, `utilities/write_batch_with_index/write_batch_with_index.cc` once). No
  test, no doc, no comment anywhere explains the recovery consequence.
- The only open `WriteBatch` issue either search surfaced is
  [#15204](https://github.com/meta/rocksdb/issues/15204), a 3.8 % construction-speed regression with
  explicit CF handles — unrelated.

**Before filing, two things this run could not do.** (a) **The measurement is 8.9.1 and the pin was read,
not run.** The ordering is visibly unchanged and the `Status` strings match, but the recovery rows in
particular must be re-run at the pin — the same source build register C5 is blocked on. (b) **Settle the
`repair.cc` divergence first.** `RepairDB` tolerates exactly the mismatch `DB::Open` refuses, over the
same WAL bytes. Naming which reader each uses would turn a bug report into a patch, and item 18 owns it.

---

## C7 — The WAL's "safely skipped by older readers" promise has an undocumented version floor, and 8.9.1 is below it

Added 2027-01-02 by the lesson 10 run. **A documentation defect, not a code one** — the second in a
row after C6, and scoped narrowly on purpose.

**The claim in the repository.** `docs/components/write_flow/03_wal.md` L53 at the pin:

> Types with bit 7 set (`kRecordTypeSafeIgnoreMask = 0x80`) **may be safely skipped by older readers
> that do not understand them**. `kMaxRecordType` is `kRecyclePredecessorWALInfoType` (131).

**What was measured.** 8.9.1 *is* an older reader that does not understand type 130. Forging a
`kPredecessorWALInfoType` (130) record into an 8.9.1-written WAL with the CRC correctly re-stamped
over the 7-byte-header span does **not** get it skipped. It produces
`Corruption: unknown record type 130`, and `DB::Open` **fails** under
`kTolerateCorruptedTailRecords` and `kAbsoluteConsistency`. The DB's own LOG records
`dropping 25 bytes; Corruption: unknown record type 130`.

**Mechanism, read at both commits and unambiguous.** The pin's `ReadRecord` `default:` branch tests
the mask before reporting (`db/log_reader.cc` L339-L346,
`if ((record_type & kRecordTypeSafeIgnoreMask) == 0) { ... ReportCorruption ... }`). v8.9.1's
`default:` branch is an unconditional `ReportCorruption` with no mask test
(`db/log_reader.cc` L308-L317 at `49ce8a10`), because neither the constant nor the two type values
existed. Tag bisection: **absent at v9.0.0** (`98a14783`), **present at v10.2.1** (`4b212257`).

**The candidate is the missing condition, and only that.** The mechanism works exactly as designed
for any reader at or after the version that introduced the mask. The sentence as written says
"older readers" without a floor, and for readers older than the mask itself the outcome is not a
safe skip but a failed open. One clause would fix it.

**Exposure, stated so the candidate is not oversold.** `track_and_verify_wals` defaults to `false`
(`include/rocksdb/options.h` L725 at the pin), so no type-130 record is written unless an operator
turns it on. Triggering this needs a deliberate downgrade across roughly five major versions with a
non-default option enabled. **This is a doc clarity issue, not a data-loss bug**, and must be filed
as one.

**Searches, both `incomplete_results: false`, both zero results.**
`repo:meta/rocksdb WAL record type older reader safely skipped kRecordTypeSafeIgnoreMask backward
compatibility unknown record type` and `repo:meta/rocksdb PredecessorWALInfo record breaks older
version reading WAL corruption unknown record type 130`. The second returned eight open WAL issues
(#15249, #13333, #15857, #15854, #11613, #15930, #15914, #15826) and **none** concerns unknown
record types or forward compatibility.

**Blocked on the same thing as C5 and C6, for a different reason.** A related anomaly turned up in
the instrument and is *not* part of this candidate: on the distro build, forged types **12-16 are
consumed silently** and type **17** reports `checksum mismatch`, where upstream v8.9.1's source says
all of them should report `unknown record type`. Types >= 18 match the source exactly, and C7 rests
only on that band. Until a source build explains the 12-17 band, **do not claim C7 covers the whole
type space** — claim it for the band that was verified against source.

## Explicitly NOT candidates

Recorded so that no future run re-opens them:

- **The `FIXME?` on index and filter partition checksum coverage**
  (`block_based_table_reader.cc` L3256, lesson 04). Acknowledged upstream in the source.
- **`ScanForUniformity` as a per-data-block cost** (lesson 03). It returns on its first line for
  data blocks, because `block_based_table_builder.cc` L1574 passes `-1.0`. One grep killed it.
- **The `DataBlockFooter` bit-30 overflow** (lesson 05 §7.2). Documented in
  `data_block_footer.h`'s own forward-compatibility note *and* fixed at the pin, which now rejects
  the bit outright and validates every restart offset. It is a **method**, recorded in the run
  playbook as (R12), not a finding.
- **"A clean scan plus a clean `VerifyChecksum()` is not a soundness check."** True, demonstrated
  twice, and not a defect — it is what those two operations are specified to do.
- **The forged SST unique-ID collision (lesson 07).** Two external SSTs with different data were
  made to report the same 128-bit unique ID by overwriting one 20-byte
  `rocksdb.creating.session.identity` value and re-stamping the properties block's CRC. The CRC
  *does* cover that value; the collision required defeating it on purpose. Same reasoning as the
  `num_probes` forgery above. **What is worth carrying is the fact, not the forgery:** the ID is a
  pure function of three property strings and is reproducible in ~30 lines of Python.
- **The eight-byte global-seqno checksum exemption (lesson 07).** Any in-range sequence number can
  be written into `rocksdb.external_sst_file.global_seqno` with the block CRC untouched and the
  tools accept it, because `ReadTablePropertiesHelper` re-verifies against a zeroed copy of those
  eight bytes on failure. **This is not a candidate**, and it is the clearest case in the register
  of why: the code comment states the reason (*"Older ingestion could rewrite this value without
  updating the block checksum"*), the field is only honoured on files that also carry
  `rocksdb.external_sst_file.version == 2`, and a live DB with a known `largest_seqno` rejects a
  mismatch. It is a documented compatibility trade, not an oversight. Filing it would be noise.
- **The partial-batch invisibility and the whole-DB stop after a corrupt `WriteBatch` (lesson 09).**
  Both are intended and both say so in the repository — `docs/components/write_flow/05_sequence_numbers.md`
  L65 for the unpublished sequence, and `HandleMemTableInsertFailure`'s own comment for the stop. Recorded
  here so that no run re-opens the loud part of C6 and mistakes it for the narrow part. **C6 is about two
  sentences of documentation, not about the engine's behaviour.**
- **8.9.1's batched `MultiGet` not ticking `BLOCK_CHECKSUM_COMPUTE_COUNT` (lesson 08).**
  `RetrieveMultipleBlocks` verifies every block with a bare `VerifyBlockChecksum` and records nothing
  (v8.9.1 `block_based_table_reader_sync_and_async.h` L225) — measured as `cksum` **3** after a batched
  `MultiGet` that read 109 data blocks, against **112** for the same work through `Get`. **Already fixed at
  the pin**, where `RecordTick(ioptions.stats, BLOCK_CHECKSUM_COMPUTE_COUNT)` sits beside the verify
  (L936-L941). It is the same shape as C4 and it is the reason C4 is worth filing: the project has already
  accepted this exact patch once, in the neighbouring function. **Cite it in C4's issue as precedent; do not
  file it separately.**
