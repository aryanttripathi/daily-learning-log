<!--
track-state
subject: RocksDB
mode: lesson
started: 2026-12-23
pinned-commit: 3f56cbf410d680da46af16e6f19ab10da52be2f5
pinned-tag: v11.14.0 (released 2026-12-02; annotated tag 209b37dcd30812ca315e1b8f64f343dd5bc7108e)
upstream: facebook/rocksdb
lessons-total: 35
lessons-done: 0
resume-at: lesson 01, "The internal key"
paused-tracks: none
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
  pair in the entry. Expect to build from source (the repo is CMake/Makefile and gcc exists
  here per trap 81); a distro librocksdb package will NOT be 11.14.0 and must not be cited as
  if it were.
-->

# Track: RocksDB

## Notes For The Next Run — READ THIS FIRST

**NOTE BLOCK POLICY, unchanged since 2026-12-06:** rotate the oldest note, keep **two**, cap your own
at **~6 KB, an index into the entry and not a restatement of it.** Measurements go in the entry,
tooling in the playbook; this section is about the TRACK. **Never write a literal comment terminator
inside a note** — that mistake published a whole note block as page text on 2026-12-18.

**THIS IS LESSON 01 OF A NEW SUBJECT. THERE IS NO PREVIOUS ENTRY IN THIS TRACK.** The PostgreSQL
track completed on 2026-12-22 at lesson 35 and its capstone shipped
[2026-12-23](2026/12/2026-12-23-postgres-capstone/README.md). `## Where This Fits` in lesson 01
therefore links the **capstone**, not a PostgreSQL lesson, and says in one bullet what the subject
change is for. Do not write a lesson 01 that re-teaches LSM trees from a blog-post level; the
syllabus below starts at a byte layout on purpose.

**WHY ROCKSDB, AND THE ONE SENTENCE THE WHOLE TRACK IS ARGUING AGAINST.** Three subjects are done:
SQLite (one file, one writer, a bytecode VM), JanusGraph (a property graph folded onto one sorted
row per vertex), PostgreSQL (a mutable page addressed by block number, with MVCC in the tuple
header). RocksDB inverts the last one: **the unit of storage is an immutable file addressed by key
range, and version visibility is a 56-bit sequence number in an 8-byte key trailer rather than a
pair of xids in a tuple header.** Almost every tradeoff the Postgres capstone listed flips sign.
Lesson 01 should make that concrete at the byte level and nowhere else.

**WHAT LESSON 01 OWES.** `db/dbformat.h` (52,456 bytes at the pin) is the whole subject's foundation
and the single highest-leverage file in the repo. It must deliver: `ParsedInternalKey`; the
**8-byte trailer packing a 56-bit sequence number and an 8-bit `ValueType`** into one `uint64`;
`kValueTypeForSeek` and why the pack is ordered so that a *larger* sequence number sorts *first*
for the same user key; `InternalKeyComparator`'s two-stage comparison; and `LookupKey`
(`db/lookup_key.h`) as the one place the memtable's key format is constructed. **The exercise should
make a real internal key visible as bytes**, which `table/sst_file_dumper.cc` and the `sst_dump`
tool can do without a running DB — check that before planning anything that needs a cluster.

**THE PIN AND WHAT IT IS GOOD FOR.** `3f56cbf410d680da46af16e6f19ab10da52be2f5` is the commit of the
annotated tag `v11.14.0`, released 2026-12-02 and confirmed as the latest release this run. The
permalink form is
`https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/<path>`. **Note
that `get_latest_release` returned an `html_url` under `meta/rocksdb`, not `facebook/rocksdb`** — the
canonical owner may have changed and the old name redirects. `facebook/rocksdb` worked for every
`get_file_contents` call this run, including `sha`-pinned reads. **Use `facebook/rocksdb` and do not
switch on the strength of one `html_url`; if a call ever 404s, that is the moment to test `meta`, and
whichever answers goes in the playbook as a trap.**

**DIRECTORY LISTINGS ALREADY TAKEN AT THE PIN, so the syllabus below is not guesswork and lesson 01
need not re-list them:** `db/` (190 entries), `db/compaction/` (33), `table/` (56),
`table/block_based/` (68), `memtable/` (16), `utilities/transactions/` (33). Every file named in the
syllabus was seen in one of those listings. **Not yet listed and therefore not named anywhere in the
syllabus with confidence: `cache/`, `file/`, `util/`, `env/`, `options/`, `db/blob/`, `db/wide/`,
`utilities/transactions/lock/`.** A lesson that needs one of those lists it first.

**SIZE DISCIPLINE, carried over because it is container knowledge and not subject knowledge.** 64 KB
is the hard cap for a single file on **both** push paths (trap 83). The Postgres track's last entry
had to be trimmed from 66,103 to 64,729 bytes at push time, which cost twenty minutes. **Plan the
entry at ~55 KB.** The root `README.md` must be pushed **inline** and never by reference (trap 65),
and it is now 53,535 bytes after the PostgreSQL narrative rolled off, leaving about
11 KB of headroom — do not refill it. A day's push is: the entry, `daily-diff.md`, `TRACK.md`, the root `README.md`, and
a playbook volume when something was learned.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-22 INCLUSIVE.** The capstone run took **12-22
(88 stories)**; 12-23 had not published at fire time. **The procedure gained its best instrument yet
and it is cheap: `https://tdd.cat/archive` is an index of every edition that exists** (177 of them;
December 2026 ran 1-22 with 22 the latest). It turns "not yet published" from an inference about a
404 into a read fact, and the front page's day-long lag — five consecutive runs now — stops
mattering. **New standing rule: fetch the archive FIRST, take the maximum uncovered date it lists,
and only then fetch that edition.** Second new rule, learned the hard way this run: **a dated URL's
client error can be transient.** `/2026-12-22/` failed, and the identical URL retried later in the
same run returned all 88 stories. The archive is what justifies a retry. Both are recorded as traps
(84) and (85) in playbook volume 3. Digest **13.6 KB**, back inside the band (16.2 / 14.1 / 10.7 /
12.5 for the four before). Deep dive was **tournament trees in k-way merge**
(maksimkita.com/blog/k-way-merge.html), measured in *comparisons per output element* rather than
wall-clock: a loser tree is the **worst of five structures on six of seven real ClickBench columns**
(8.000 comparisons against a heap's 1.000-1.658 on low-cardinality data) and best only on a
near-unique column, because it replays ~log K matches unconditionally and **keeps no record of the
next minimum** — which is precisely what disqualifies it from the batching that took a ClickHouse
`ORDER BY` from 4.154 s to 0.482 s. **This is prerequisite reading for syllabus items 20 and 28**
(`table/merging_iterator.cc`, `table/iter_heap.h`, `table/compaction_merging_iterator.cc`) and the
digest already states the connection, so those lessons should cite the digest rather than re-derive
it. **Unspent and strong from the 12-22 edition:** WarpStream's record-transcoding removal, Raft
head-of-line blocking split by commutativity, and the tenant-filter precedence bug. **Unspent from
12-21 and still the best index-AM pairing ever found:** ParadeDB's filter-aware vector search —
but it is a PostgreSQL item and this track will probably never spend it. **`pg_vexec` was never
citable and is now out of scope; stop carrying it.**


## Syllabus

35 items, ordered so that each depends only on earlier ones. Every file named below was seen in a
directory listing at the pinned commit `3f56cbf4`. The shape follows RocksDB's own source layout
rather than a generic LSM course: **formats before writers, writers before metadata, metadata before
readers, readers before compaction**, because in this engine the read path and the compaction path
are the same merge over the same iterators and neither is comprehensible before the SST and the
MANIFEST are.

### Part I — On-disk formats (`db/dbformat.h`, `table/`, `table/block_based/`)

- [ ] 01 — The internal key: `ParsedInternalKey`, the 8-byte trailer packing a 56-bit sequence number with an 8-bit `ValueType`, `InternalKeyComparator`'s two stages, and `LookupKey`
- [ ] 02 — The SST footer: `table/format.{h,cc}`, the magic number, `format_version`, `BlockHandle`'s varint pair, and the bootstrap order a reader must follow
- [ ] 03 — The data block: `block_builder.cc`'s shared-prefix encoding, `block_restart_interval`, the restart array, and `block.cc`'s binary search over restarts
- [ ] 04 — The block trailer and `block_fetcher.cc`: the compression-type byte, the checksum choice, and the read / verify / decompress path including the dictionary (`uncompression_dict_reader.cc`)
- [ ] 05 — Index blocks: `index_builder.cc`'s index types, the two-level partitioned index (`partitioned_index_reader.cc`, `partitioned_index_iterator.cc`), and `two_level_iterator.cc`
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
