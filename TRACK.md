<!--
track-state
subject: RocksDB
mode: lesson
started: 2026-12-23
pinned-commit: 3f56cbf410d680da46af16e6f19ab10da52be2f5
pinned-tag: v11.14.0 (released 2026-12-02; annotated tag 209b37dcd30812ca315e1b8f64f343dd5bc7108e)
upstream: facebook/rocksdb
lessons-total: 35
lessons-done: 5
resume-at: lesson 06, "Filters"
paused-tracks: none
rocksdb-playbook: tracks/rocksdb-run-playbook.md, STARTED 2026-12-24 by the lesson 01 run; traps R1-R13
  after the lesson 05 run, subject-specific. Container-level traps still go to
  tracks/postgresql-run-playbook-3.md and keep the global numbering; (86) was added there by lesson 01,
  (87) by lesson 02, (88) AND (89) by lesson 03, (90) AND (91) by lesson 04, and (92) by lesson 05.
registers: tracks/rocksdb-registers.md, OPENED 2026-12-28 by the lesson 05 run at three candidates
  (from lessons 01, 02 and 04) plus one open question (Q1). Policy, unchanged: a candidate is entered
  only after a search for an existing upstream assertion or issue, and the search is recorded beside
  it. NOTE the endpoint: file reads work against facebook/rocksdb, but issue search needs
  repo:meta/rocksdb or it returns HTTP 422 (trap 92).
run-playbook: THE THREE EXISTING VOLUMES ARE NOT RETIRED AND MUST STILL BE READ.
  tracks/postgresql-run-playbook.md (traps 1-53), -2.md (54-78, CLOSED 2026-12-22) and
  -3.md (79 on) were written for PostgreSQL but roughly a third of their content is about
  THE CONTAINER AND THE TOOLS, not about Postgres: the push ceilings (trap 83), the
  oversized-tool-result recovery, the density refusal (65), the deb822 edit (78), the
  tdd.cat procedure (80, 84, 85) and the "the container is rebuilt every run" scope rule.
  READ VOLUME 3 FIRST AND IN FULL every run; read 1 and 2 before the first measurement.
  A RocksDB-specific volume (tracks/rocksdb-run-playbook.md) is to be STARTED BY THE FIRST
  RUN THAT MEASURES ANYTHING, and container-level traps keep going into
  postgresql-run-playbook-3.md so the numbering stays continuous and nothing is duplicated.
  Trap numbering is global across all volumes and is never renumbered.
source-pin: A FRESH SUBJECT MEANS THE PROVENANCE QUESTION IS OPEN AGAIN AND MUST BE SETTLED BY
  LESSON 01, NOT ASSUMED. The PostgreSQL track spent fourteen lessons on a binary/source
  mismatch; do not repeat that by guessing. RocksDB is NOT pre-installed in this container as
  far as any run has established. The pin above is an UPSTREAM READING pin: every lesson cites
  source as a permalink at 3f56cbf4 and that is sufficient for a code-read claim. THE MOMENT A
  LESSON MEASURES A RUNNING BUILD it owes the same comparison the Postgres track ran: what was
  built, from which commit, and whether the built tree's blob SHAs match 3f56cbf4. State the
  pair in the entry. SETTLED 2026-12-24 BY LESSON 01: no source build is needed for format work.
  Ubuntu noble/universe ships rocksdb-tools + librocksdb-dev 8.9.1-2, installed in under 30 s, giving
  sst_dump, ldb and a linkable librocksdb. It is NOT 11.14.0 and must never be cited as if it were;
  the working pattern is a Section 0 table naming both artefacts and saying which claims came from
  which. See tracks/rocksdb-run-playbook.md. EXTENDED 2026-12-25 BY LESSON 02: 8.9.1 can be told to
  write format_version 6 (its ceiling), and fv6/fv7/fv8 share one 53-byte footer layout, so for the
  whole of Part I an 8.9.1 fv6 artefact stands in for a pinned fv7 one. SET format_version EXPLICITLY
  IN EVERY PART I EXPERIMENT AND STATE THE VALUE: the 8.9.1 default of 5 is a different layout.
  EXTENDED AGAIN 2026-12-28 BY LESSON 05, and this is the sharpest use of the gap yet: 8.9.1 is not
  merely an acceptable stand-in, it is THE RIGHT INSTRUMENT for any claim the pin makes about how
  OLDER readers behave. data_block_footer.h predicts what a pre-fv8 reader does with each reserved
  footer bit; 8.9.1 IS such a reader; the prediction was tested bit by bit and held, with one bit
  behaving worse than documented. Look for that shape in items 06-08: wherever the pin comments on
  backward or forward compatibility, the distro package can check it.
-->

# Track: RocksDB

## Notes For The Next Run — READ THIS FIRST

**NOTE BLOCK POLICY, unchanged since 2026-12-06:** rotate the oldest note, keep **two**, cap your own
at **~6 KB, an index into the entry and not a restatement of it.** Measurements go in the entry,
tooling in the playbook; this section is about the TRACK. **Never write a literal comment terminator
inside a note** — that mistake published a whole note block as page text on 2026-12-18.

### AS TAUGHT — lesson 04, 2026-12-27, "The block trailer and block_fetcher.cc"

[`2026/12/2026-12-27-rocksdb-block-trailer-block-fetcher/README.md`](2026/12/2026-12-27-rocksdb-block-trailer-block-fetcher/README.md),
49,752 bytes — **under the 55 KB target and 11 KB below lesson 03, so the trend is corrected.** Delivered
everything item 04 asked for — the compression byte, the checksum choice, the read / verify / decompress
path, `uncompression_dict_reader.cc` — plus two measured results the syllabus did not ask for. **Do not
re-teach any of it.** Four things the next runs need:

1. **THE TRAILER IS A PARSE, NOT JUST A CHECK, AND THAT IS NOW A TOOL.** Because
   `stored == builtin(type, payload ‖ cmp_byte) + modifier(base, off)` has one solution for the payload
   length, a run can recover **every block boundary in a file with no index at all**: start at 0, try every
   candidate length, advance by `size + 5`. Measured: 13 data blocks in each of four checksum fixtures and
   **235 blocks in a 65,420-byte partitioned fixture**, zero ambiguity over ~300,000 trials, every walk
   terminating exactly on the metaindex offset the footer gives. **Item 05 inherits this**: the index block
   could NOT be decoded this run because its values are delta-encoded, and the walk recovered its boundaries
   anyway — so item 05 should decode the index properly and check it against the walk block for block. The
   incremental-CRC implementation is in trap (R9).
2. **ITEM 06 IS PART-PAID AND ITEM 08 INHERITS A MEASURED ANSWER.** `VerifyChecksum()` performs **exactly
   205 checksum computations** on a flat 200-data-block file AND on an otherwise identical file with 16
   filter partitions + 16 index partitions. Thirty-two extra blocks, zero extra verification — a measured
   confirmation of the `FIXME? Need to verify checksums of index and filter partitions?` at
   `block_based_table_reader.cc` L3256, plus the deliberate index-block skip at L3250-L3254. What covers the
   partitions is **open** (3 computes flat vs 35 partitioned), which is why a one-bit flip in a **69-byte
   Bloom filter partition** makes `OpenForReadOnly` fail outright and blame the MANIFEST. **Item 08 should
   settle whether the gap is reachable** by calling `TableFactory::NewTableReader` with
   `prefetch_index_and_filter_in_cache = false` — it is a NewTableReader argument, not a BBTO field, so it
   cannot be reached from options; that was tried and published as a limit.
3. **TWO CONTRIBUTION CANDIDATES BECOME THREE, SO `tracks/rocksdb-registers.md` IS NOW DUE.** Candidate 3
   is the release-build overread: `GetBlockCompressionType(contents)` asserts `contents.has_trailer`, but
   `has_trailer` is inside `#ifndef NDEBUG` (`format.h` L516-L520), so in a shipped build calling it on a
   trailerless block is an unchecked one-byte overread with no diagnostic. With candidate 1
   (`kValueTypeForSeek`, lesson 01) and candidate 2 (the magic-number/`format_version` diagnostic, lesson
   02) that is **three** — per policy the register starts now, and **each entry must still be preceded by a
   grep for an existing assertion or upstream issue**. The `FIXME?` in (2) is explicitly NOT a candidate: it
   is already acknowledged upstream.
4. **LESSON 02'S UNEXPLAINED NUMBER PAIR NOW HAS A NAMED HYPOTHESIS WITH A LINE NUMBER, AND IT IS STILL A
   HYPOTHESIS.** `BlockFetcher::retry_corrupt_read_` (`block_fetcher.h` L77-L81) re-reads a
   checksum-failing block once with `opts.verify_and_reconstruct_read = true`
   (`block_fetcher_sync_and_async.h` L171-L185), which would print one pair and verify another. It requires
   `FSSupportedOps::kVerifyAndReconstructRead`, which POSIX does not advertise, so on this container the
   path is dead and both its tickers stay at zero. **Do not promote this to an explanation without
   measuring it.** Also carried: `kGuardLen = 8` and `kMaxPoorSearches = 8` are STILL unspent for item 05.

### AS TAUGHT — lesson 05, 2026-12-28, "Index blocks"

[`2026/12/2026-12-28-rocksdb-index-blocks/README.md`](2026/12/2026-12-28-rocksdb-index-blocks/README.md),
57,100 bytes — **7 KB over the 50 KB plan and 7 KB above lesson 04, so the creep is back; cut
sections, not specifics, next run.** Delivered everything item 05 asked for — `index_builder.cc`'s
four index types, the two-level partitioned index, `partitioned_index_reader.cc`,
`partitioned_index_iterator.cc`, `two_level_iterator.cc` — plus three measured results the syllabus
did not ask for. **Do not re-teach any of it.** Four things the next runs need:

1. **THE INDEX BLOCK IS FULLY DECODED AND THE DECODER IS REUSABLE; LESSON 04'S DEBT IS PAID.** The
   value codec is two cases only at `format_version <= 7` (`format.cc` L103-L184): `shared == 0`
   writes `varint(offset) ‖ varint(size)`, `shared > 0` writes a bare `varsigned64` size delta and
   **the offset is recomputed as `prev.off + prev.size + 5`** — it is never stored. There is no
   `value_length` field at `format_version >= 4` (`block_builder.cc` L10-L36, NOTE1). The entry
   decode was cross-checked against lesson 04's trailer-parse walk and agreed on **23 of 23
   blocks**, offset and size, over 250,699 trials in 0.15 s with the incremental CRC of trap (R9).
   **Items 06-08 should reuse §4's decoder and §8.1's two-level decoder rather than rebuild them**;
   the metaindex and properties parsers are in the same script.
2. **TWO MEASURED CROSS-FEATURE COUPLINGS THAT ARE NAMED IN NO OPTION, AND ITEM 06 OWNS HALF OF
   ONE.** (a) In the default coupled mode the **filter cannot cut its own partition** — it calls
   `RequestPartitionCut()` and the index grants (`partitioned_filter_block.cc` L88-L105), so one
   `metadata_block_size` governs both and the tighter one reshapes the looser. Measured on four
   fixtures identical but for `partition_filters`: 9 index partitions → **12**, 25 entries each →
   **20**, top-level index 172 B → **243 B (+41%)**. `decouple_partitioned_filters` does **not
   exist in 8.9.1**, so item 06 must measure or code-read the decoupled half. (b) A partitioned
   index is **not lazy at L0**: `BLOCK_CHECKSUM_COMPUTE_COUNT` goes 2 → **59** at open on a
   57-partition file, a difference of exactly the partition count, because `prefetch_all` is true
   for `SstFileReader` and for every L0 file (`block_based_table_reader.cc` L759-L760, L1999-L2002).
   **Item 08 should repeat that counter below L0 and expect 2.**
3. **THE RESERVED-BIT EXPERIMENT IS THE BEST TECHNIQUE THIS TRACK HAS PRODUCED AND IT GENERALISES.**
   Setting bit 30 of the index block's 4-byte `DataBlockFooter` and re-stamping the checksum (R8)
   produces a file where 8.9.1 reports `Open: OK`, `VerifyChecksum: OK`, a full 400-key scan `OK`,
   `sst_dump --command=verify` → **"The file is ok"** — and the first `Seek()` **segfaults**,
   because `(1 + num_restarts) * 4` wraps to 96 and hands back the *correct* restart offset.
   Bits 28 and 29 are caught as `Corruption: bad block contents`, exactly as the pin's comment
   predicts; bit 31 aborts on a live assertion. **This is documented and fixed upstream, so it is
   NOT a candidate** — it is a method: *use 8.9.1 as the instrument for testing the pin's own
   forward-compatibility claims, because it is literally the older reader they are about.*
4. **THE REGISTER IS OPEN AT THREE AND LESSON 05 ADDED NONE — IT ADDED ONE QUESTION.**
   [`tracks/rocksdb-registers.md`](tracks/rocksdb-registers.md) exists as of this run with
   candidates 1-3 carried from lessons 01, 02 and 04, each preceded by an upstream issue search
   (both returned empty; see trap 92 — the search endpoint needs `repo:meta/rocksdb`, not
   `facebook`). The open question is Q1: **both two-level iterators spin on a
   `while (!block_iter_.Valid())` whose own comment says nobody knows whether an empty index
   partition is possible**, while the write path appears to forbid one. Settle it by construction,
   not by reading. Also carried: §9's interpolation probe counts (4.00 vs 85.14 probes, CV 0.0274
   vs 98.23) are a **transcription of the pin's algorithm over real 8.9.1 bytes, not a timing** —
   a pin build is now owed three things together: those timings, `decouple_partitioned_filters`,
   and the fv8 common-prefix / value-delta-escape paths.


**SIZE DISCIPLINE, carried over because it is container knowledge and not subject knowledge.** 64 KB
(65,536 bytes) is the hard cap for a single push **call**, summed over every file in it (trap 89, which
corrects trap 83). **Plan the entry at ~50 KB**: lesson 01 landed at 42,218, lesson 02 at 52,415,
lesson 03 at 60,723, lesson 04 at 49,752 and lesson 05 at **57,100 bytes — the creep came back, and the
cause is diagnosable: lesson 05 ran nine numbered sections where lesson 04 ran six.** Next run, cap the
numbered sections at six and move anything that does not change a claim into the handover note here.
The root `README.md` must be pushed **inline** and never by reference (trap 65); it is **60,487 bytes**
after this run's edit, which grew it by 602 bytes — the counter, the index row, the trap range, the
registers sentence and the paused-tracks line, and nothing else, against the standing instruction not to
refill it. **Do not refill it**, keep the *Current Track* edit to the counter alone where possible, and
expect it to need splitting out of any shared call because it alone is 92% of the cap. A day's push is:
the entry, `daily-diff.md`, `TRACK.md`, the root `README.md`, and a playbook volume when something was
learned. This run pushed seven files in **five separate calls**: the two playbook volumes have grown past
39.8 KB and 33.8 KB and **no longer fit in one call together**. Bin-packing that worked: root-README
alone / entry alone / digest + `TRACK.md` / registers + `postgresql-run-playbook-3.md` /
`rocksdb-run-playbook.md` alone.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-27 INCLUSIVE.** This run took **12-27 (39 stories)**,
the edition the previous run could not take because it had not published at its fire time; the archive
lists **no edition for 2026-12-28** (days 28-31 appear on the December calendar with no `href`). **The
archive-then-no-slash procedure is confirmed for a seventh consecutive run**: fetch
`https://tdd.cat/archive` live, take its own `href` for the day, drop the trailing slash. Two fetches,
nothing wasted. **TRAP (87) RECURRED FOR A FOURTH CONSECUTIVE RUN and should now simply be assumed:
both `tdd.cat` pages came back live with no `retrieved_at`, the deep-dive source came back as a stored
copy** (`retrieved_at 2026-12-28 01:31 UTC`). Read `retrieved_at` on every fetch and state it. Digest
**12,851 bytes**, down from 17,179 — the per-section link runs were compressed to one paragraph per
section with only the two or three items worth a sentence called out, and that is the shape to keep.
Deep dive was **"Spooky False Sharing at a Distance"** (orlp.net, 2026-12-27): on an Apple M5 Pro,
concurrent relaxed-atomic *reads* of one region slow concurrent SeqCst RMWs on a non-overlapping region
by **3-4x out to gaps of ~32 KiB**, with transitions at ~4.5 KiB and ~32 KiB and a third between 6 and 7
threads (3 clusters x 6 cores, one L2 each). **The author explicitly declines to explain it** — "I have
no explanation for this" — and the digest declines too; no prefetcher story was invented. **This matters
to items 12 and 29**, both of which will read code padded to `CACHE_LINE_SIZE`
(`inlineskiplist.h`, `snapshot_impl.h`'s 16-shard list): if contention reaches 32 KiB on real silicon,
"padded to a line, therefore no false sharing" must be measured, not derived. **Spent this run:** the
k-way-merge study and the 12-26 task-scheduling post (both in lesson 05's Further Study), and the Ruby
`iseq` CoW carry, now filed against PostgreSQL item 02 and not to be carried again. **Unspent and
strong:** `morodb` (12-26, multi-writer document DB on object storage with no consensus) **for Part V as
the contrast when compaction is the subject**; the Postgres connection-pool Little's-law post (12-25)
**as prerequisite framing for item 13's backpressure accounting — cite it, do not re-derive it**; `buse`
(12-24) for items 24-28; and from 12-27, the GPU JSON parser for item 23 and dav1d 1.6.0's lock-free
scheduler for item 11. The 12-25 formal-methods group is **dropped at five editions old**.

## Syllabus

35 items, ordered so that each depends only on earlier ones. Every file named below was seen in a
directory listing at the pinned commit `3f56cbf4`. The shape follows RocksDB's own source layout
rather than a generic LSM course: **formats before writers, writers before metadata, metadata before
readers, readers before compaction**, because in this engine the read path and the compaction path
are the same merge over the same iterators and neither is comprehensible before the SST and the
MANIFEST are.

### Part I — On-disk formats (`db/dbformat.h`, `table/`, `table/block_based/`)

- [x] 01 — The internal key: `ParsedInternalKey`, the 8-byte trailer packing a 56-bit sequence number with an 8-bit `ValueType`, `InternalKeyComparator`'s two stages, and `LookupKey`
- [x] 02 — The SST footer: `table/format.{h,cc}`, the magic number, `format_version`, `BlockHandle`'s varint pair, and the bootstrap order a reader must follow
- [x] 03 — The data block: `block_builder.cc`'s shared-prefix encoding, `block_restart_interval`, the restart array, and `block.cc`'s binary search over restarts
- [x] 04 — The block trailer and `block_fetcher.cc`: the compression-type byte, the checksum choice, and the read / verify / decompress path including the dictionary (`uncompression_dict_reader.cc`)
- [x] 05 — Index blocks: `index_builder.cc`'s index types, the two-level partitioned index (`partitioned_index_reader.cc`, `partitioned_index_iterator.cc`), and `two_level_iterator.cc`
- [ ] 06 — Filters: `filter_policy.cc`'s Bloom and Ribbon implementations, `full_filter_block.cc`, and `partitioned_filter_block.cc` with `decouple_partitioned_filters`
- [ ] 07 — Meta blocks, table properties and identity: `meta_blocks.cc`, `table_properties.cc`, `sst_file_writer_collectors.h`, and `unique_id.cc`
- [ ] 08 — `block_based_table_reader.cc`'s `Open()`: what is read eagerly, what is pinned, and `cachable_entry.h`'s ownership protocol against the block cache

### Part II — The write path (`db/`, `memtable/`)

- [ ] 09 — `WriteBatch`'s record format: `write_batch.cc`, `write_batch_internal.h`, the count/sequence header, and how one batch becomes N internal keys
- [ ] 10 — The WAL: `log_format.h`'s 32 KB blocks and four fragment types, `log_writer.cc`, and `log_reader.cc`'s distinct corruption outcomes
- [ ] 11 — `write_thread.cc`: `JoinBatchGroup`, the leader/follower state machine, the write group, and what `enable_pipelined_write` changes
- [ ] 12 — The memtable: `inlineskiplist.h`'s lock-free insert and its height distribution, `skiplistrep.cc`, and arena allocation (`alloc_tracker.cc`)
- [ ] 13 — Backpressure: `write_buffer_manager.cc`'s accounting, `write_controller.cc`'s delay and stop conditions, and `write_stall_stats.cc`'s attribution
- [ ] 14 — The flush: `memtable_list.cc`'s immutable list, `flush_scheduler.cc`, and what `flush_job.cc` writes and installs

### Part III — The LSM tree as metadata (`db/version_*`)

- [ ] 15 — `version_edit.cc`: the MANIFEST record format, the tags, and exactly which fields a `VersionEdit` carries for one added file
- [ ] 16 — `version_builder.cc` and `version_set.cc`: applying edits to produce a `Version`, reference counting, and `SuperVersion` as the single atomic read snapshot
- [ ] 17 — Two caches: `table_cache.cc` keyed by file number against the block cache keyed by offset, plus `file_indexer.cc`'s level-to-level binary search hints
- [ ] 18 — Recovery: `version_edit_handler.cc`'s MANIFEST replay, WAL replay into memtables, and `repair.cc` when the MANIFEST is gone

### Part IV — The read path

- [ ] 19 — `Get`: `get_context.cc`'s state machine, the memtable then L0 then Ln walk, and every short-circuit on the way
- [ ] 20 — The merge: `merging_iterator.cc` and `iter_heap.h`'s comparison heap, child iterator lifetime, and `db_iter.cc`'s translation to user semantics
- [ ] 21 — Deletions: point tombstones, `merge_helper.cc`'s operand stack, and ranges via `range_tombstone_fragmenter.cc`, `range_del_aggregator.cc` and `range_del_block.cc`
- [ ] 22 — Seek: `block_prefix_index.cc`, `data_block_hash_index.cc`, `block_prefetcher.cc`, and `forward_iterator.cc`'s tailing mode
- [ ] 23 — `MultiGet`: `multiget_context.h`, the `_sync_and_async.h` code-generation trick, and where coroutines and async I/O actually enter

### Part V — Compaction

- [ ] 24 — `compaction_picker_level.cc`: the per-level score, file selection, `file_pri.h`'s ordering, and the L0 file-count trigger
- [ ] 25 — The other two shapes: `compaction_picker_universal.cc`'s size-ratio runs and `compaction_picker_fifo.cc`'s TTL and temperature paths
- [ ] 26 — `compaction_iterator.cc`: the one loop that decides what survives — snapshot boundaries, tombstone dropping, the compaction filter, and `kTypeMerge` collapse
- [ ] 27 — `compaction_job.cc`, `subcompaction_state.cc`, `compaction_outputs.cc`: subcompaction boundaries, file cutting, and `sst_partitioner.cc`
- [ ] 28 — `compaction_merging_iterator.cc`: why compaction does not reuse `merging_iterator.cc`, and what range tombstones force it to do differently

### Part VI — Snapshots and transactions (`utilities/transactions/`)

- [ ] 29 — Snapshots: `snapshot_impl.h`'s 16-shard per-CPU list, `snapshot_checker.h`, and `seqno_to_time_mapping.cc`
- [ ] 30 — `optimistic_transaction.cc` versus `pessimistic_transaction.cc`: `transaction_util.cc`'s write-conflict validation against a real lock manager
- [ ] 31 — `write_prepared_txn_db.cc`: the prepared-sequence map, the commit cache, and the problem WriteCommitted has that WritePrepared solves
- [ ] 32 — `write_unprepared_txn.cc`: unprepared batches, the memory bound they buy, and the rollback cost they pay

### Part VII — Operations and the numbers

- [ ] 33 — Ingestion: `external_sst_file_ingestion_job.cc`, global sequence numbers, the level chosen for an ingested file, and `import_column_family_job.cc`
- [ ] 34 — `error_handler.cc`: background error severity, which errors are recoverable, auto-resume, and how a DB enters read-only mode
- [ ] 35 — `internal_stats.cc`: the compaction stats table, write and read amplification as the engine itself computes them, and what the LOG does not report


## Completed Subjects

### PostgreSQL Internals — 35 lessons, 2026-10-20 to 2026-12-22 (capstone 2026-12-23)

Sequential deep dive through the PostgreSQL 16.16 source at `REL_16_16`
(`c0534eb02de050ac1035ad7b3ad7c3f02980f153`), in seven parts: physical storage and the heap (01–08),
shared memory — buffers and locks (09–12), MVCC and transaction management (13–19), isolation (20),
WAL, recovery and replication (21–27), access methods (28–30), and the planner and executor (31–35).
Items 01–10 shipped 2026-10-20 to 2026-10-29; the track then **paused for 29 days** so JanusGraph
could be the active subject, and resumed at item 11 on 2026-11-28, running one per day to item 35 on
2026-12-22 with nothing skipped and nothing backfilled. **No syllabus revision was needed at any
point.** Capstone:
[`2026/12/2026-12-23-postgres-capstone/README.md`](2026/12/2026-12-23-postgres-capstone/README.md).

The full 35-item syllabus and the per-lesson `AS TAUGHT` handover notes for items 34 and 35 are
preserved in this file's git history, in commit `bba270bc94cf7ba790f1b6d775b6c1ee3c8a8109` — the last
commit carrying them. Earlier notes rolled off into
[`TRACK-ARCHIVE.md`](TRACK-ARCHIVE.md) and [`TRACK-ARCHIVE-2.md`](TRACK-ARCHIVE-2.md), which record
the exact commit and blob for each lesson range. The lesson documents themselves are indexed in the
root [`README.md`](README.md), which is the real record of what was taught. The three run-playbook
volumes under [`tracks/`](tracks/) are **not archived and stay live**, because roughly a third of
their content is about this container rather than about PostgreSQL.

**The four debts, settled by the capstone and not carried forward.** (1) `execExpr.c` and
`execExprInterp.c`, named by four lessons and read by none, were **read at the pin and written up as
§2 of the capstone** — explicitly as a code read and not a measurement. (2) The 23-entry
missing-counter contribution register is **frozen at 23 and remains blocked on a human**: submitting
it means posting to `pgsql-hackers` as Aryant, which an unattended run must not do. Its strongest
entry is `pg_stat_replication_slots.spill_bytes` omitting an 8-byte per-change prefix — 230,400,000
reported against 233,600,000 on disk. (3) Nine groups of argued-but-unmeasured items are **formally
abandoned with a stated reason each**, in the capstone's §5.1; the most valuable unwritten lesson the
track leaves behind is extended statistics versus local clustering. (4) The GUC debt — `wal_level`
`replica`, `data_checksums` off, `wal_log_hints` off, all at `source = default` — was **deliberately
left unpaid** so that every hint-bit and LP_DEAD number in items 11–35 stays comparable.

**Closing summary.** An engine that is strict exactly where corruption would be unrecoverable and
loose everywhere else. A `Path` is four numbers; `ExecProcNode`, `evalfunc`, `evalfunc_private` and
`rd_tableam` are all mutable function pointers on the hot path; `TableAmRoutine`'s 37 mandatory
callbacks are enforced by 39 assertions that no shipped build contains, while the expression VM's 94
opcodes are kept aligned with their dispatch table by a `StaticAssertDecl` that cannot be configured
off. Below the slot, pins are counters and LSNs are compared on every redo. **The recurring failure
mode is a correct mechanism with a wrong summary** — `pg_stats.correlation` charging 6,950 random
fetches for 598, `tbm_intersect` calling 822 starved blocks `exact`, `spill_bytes` under-counting by
exactly 8 bytes per change — and the recurring design principle is to pay for a branch once, at
initialisation, by choosing a different instruction or a different function pointer. Which is also
why so little of it is visible from `EXPLAIN`: by the time a tuple moves, every decision has become
an address.

### JanusGraph Codebase — 28 lessons, 2026-10-30 to 2026-11-26 (capstone 2026-11-27)

Bottom-up deep dive through the JanusGraph source at pinned commit `a59ae8d8` (2026-10-28), in six
parts: the storage contract (01-07), graph ⇄ bytes (08-13), the write path (14-18), the read path
(19-22), Gremlin integration (23-24), and schema, mixed indexes and production backends (25-28).
Sessions 01-04 ran in `contributor-reading` mode and shipped with their `## My Notes` half as the
untouched template; the mode switched to `lesson` on 2026-11-03 and the 24 carried questions were
settled as the syllabus reached them. **Sessions 01-04's `## My Notes` remain Aryant's to fill at
any time and must never be edited by a run.** Capstone:
[`2026/11/2026-11-27-janusgraph-capstone/README.md`](2026/11/2026-11-27-janusgraph-capstone/README.md).

The full 28-item syllabus, the session log, and the `Verified by lesson 26/27/28` fact blocks are
preserved in this file's git history, in the commit immediately preceding the 2026-11-27 capstone
commit. The lesson documents themselves are indexed in the root [`README.md`](README.md), which is
the real record of what was taught. **The track's actual deliverable is the PR-candidate register**,
which was deliberately not archived and stays live at
[`tracks/janusgraph-registers.md`](tracks/janusgraph-registers.md) (candidates 1-64, frozen, plus
the "Still open, and who owns it" ledger) and
[`tracks/janusgraph-registers-2.md`](tracks/janusgraph-registers-2.md) (65-83, next free 84).

**Closing summary.** A property graph folded onto one sorted row per vertex, where every graph
concept is an encoding decision and the only distributed-systems machinery exists because a mixed
index commits *after* storage. Atomicity is **borrowed**, once: `PRIMARY_SUCCESS` is written inside
the storage mutation so it can serve as evidence that the storage write landed — and on default CQL
that loan does not clear, because the log is a different store in a different partition written by
a different unlogged batch. Repair is therefore **re-derivation from the edgestore, never a replay
of the log**, which is what makes it idempotent, convergent, order-free and correct even when the
log entry is wrong. The track's best transferable idea is the three-way idempotence taxonomy —
assignment, accumulation, delivery — whose dividing line has nothing to do with distribution. And
its honest qualification: **28 lessons, 20 outstanding experiments, and not one run ever executed
JanusGraph.**

### SQLite Internals — 33 lessons, 2026-09-16 to 2026-10-18 (capstone 2026-10-19)

Sequential deep dive through `btree.c`, `pager.c`, `wal.c`, the compiler and the VDBE, in five
parts: the on-disk format and the b-tree layer (01–13), the pager, journals and VFS (14–18),
write-ahead logging (19–20), the SQL compiler and bytecode engine (21–28), and operational and
advanced topics (29–33). Capstone:
[`2026/10/2026-10-19-sqlite-capstone/README.md`](2026/10/2026-10-19-sqlite-capstone/README.md).

The full 33-item syllabus, with every lesson title as taught, is preserved in this file's git
history — the last commit carrying it is the one recorded in
[`TRACK-ARCHIVE.md`](TRACK-ARCHIVE.md) under row "31 – 33". The lesson documents themselves are
indexed in the root [`README.md`](README.md), which is the real record of what was taught.

**Closing summary.** One file, one writer, a bytecode interpreter in the middle, tests instead of
types. The commit point is a filesystem operation (`unlink("-journal")` in rollback mode, a frame
header with a nonzero commit counter in WAL mode). The planner's cost channel is 10 bits wide.
And `quick_check` is a *weaker* check at nearly the same I/O as `integrity_check`, blind to index
key order — the single most useful operational fact the track produced.

