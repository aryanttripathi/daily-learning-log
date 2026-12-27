<!--
track-state
subject: RocksDB
mode: lesson
started: 2026-12-23
pinned-commit: 3f56cbf410d680da46af16e6f19ab10da52be2f5
pinned-tag: v11.14.0 (released 2026-12-02; annotated tag 209b37dcd30812ca315e1b8f64f343dd5bc7108e)
upstream: facebook/rocksdb
lessons-total: 35
lessons-done: 4
resume-at: lesson 05, "Index blocks"
paused-tracks: none
rocksdb-playbook: tracks/rocksdb-run-playbook.md, STARTED 2026-12-24 by the lesson 01 run; traps R1-R10
  after the lesson 04 run, subject-specific. Container-level traps still go to
  tracks/postgresql-run-playbook-3.md and keep the global numbering; (86) was added there by lesson 01,
  (87) by lesson 02, (88) AND (89) by lesson 03, and (90) AND (91) by lesson 04.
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
-->

# Track: RocksDB

## Notes For The Next Run — READ THIS FIRST

**NOTE BLOCK POLICY, unchanged since 2026-12-06:** rotate the oldest note, keep **two**, cap your own
at **~6 KB, an index into the entry and not a restatement of it.** Measurements go in the entry,
tooling in the playbook; this section is about the TRACK. **Never write a literal comment terminator
inside a note** — that mistake published a whole note block as page text on 2026-12-18.

### AS TAUGHT — lesson 03, 2026-12-26, "The data block"

[`2026/12/2026-12-26-rocksdb-data-block/README.md`](2026/12/2026-12-26-rocksdb-data-block/README.md),
60,723 bytes. Delivered everything item 03 asked for — `block_builder.cc`'s shared-prefix encoding,
`block_restart_interval`, the restart array, `block.cc`'s binary search — plus a measured
probe-set-confirmation experiment the syllabus did not ask for. **Do not re-teach any of it.** Four
things the next runs need:

1. **THE VERSION BRIDGE IS NARROWER FOR BLOCK INTERNALS THAN IT WAS FOR THE FOOTER, AND THE GAP IS
   NOW MAPPED.** The entry encoding and the restart array are identical in 8.9.1 and at the pin. Four
   things are **not**, all measured against 8.9.1 and read at the pin, tabulated in the entry's §6.4:
   (a) 8.9.1 **does not validate restart offsets at all** — no bounds check, no monotonicity check;
   the pin added a strictly-increasing + in-range loop in `Block::Block` (`block.cc` L1657-L1686);
   (b) `DecodeEntry`'s 3-byte bounds test was an `assert` in 8.9.1 and is
   `if (UNLIKELY(limit - p < 3)) return nullptr;` at the pin (`block_util.h` L37-L39) — **the Ubuntu
   `librocksdb` is built with assertions LIVE**, so a bad probe aborts rather than reading OOB;
   (c) `restarts[0] != 0` is `Corruption: bad entry in block` at 8.9.1 and the **fv8 common-prefix
   signal** at the pin; (d) the restart interval is **absent from an 8.9.1 file entirely** (`b'restart'`
   does not occur in the bytes) and is the table property `rocksdb.data.block.restart.interval` at the
   pin. **Any Part I lesson touching block structure must state which side of (a)-(d) it is on.**
2. **ITEMS 04 AND 05 ARE PART-PAID AND MUST CITE §1/§4/§5.4 RATHER THAN RE-DERIVE.** The entry decodes
   a 12-entry 233-byte data block to the byte (`shared`/`non_shared`/`value_length`, `restarts=[0,72,144]`,
   every offset predicted arithmetically and the payload boundary **proved by re-deriving the block
   checksum**), transcribes `BinarySeekRestartPointIndex` faithfully and **cross-checks every predicted
   final key against a real `SstFileReader::Seek`**, and tabulates all four decoder functors
   (`DecodeEntry` / `DecodeKey` / `DecodeKeyV4` / `DecodeEntryV4`, `block_util.h` L29-L121).
   **Item 04 inherits a working re-stamp recipe**: mutate a block, recompute
   `Mask(CRC32C(payload ‖ compression_byte)) + (base ^ offset)`, and the reader accepts the file and
   reaches the structural code instead of failing at the CRC gate. That is new tooling, not a repeat.
3. **THE TECHNIQUE IS THE DELIVERABLE AND IT GENERALISES: CORRUPT WHAT THE SEARCH SHOULD NOT TOUCH.**
   Breaking `restarts[2]` out of range leaves `Seek(key37)` and `Seek(key63)` **correct** while
   `Seek(key10)` aborts — exactly the split the transcribed binary search predicts, because `mid`
   rounds up so the first probe is deterministic. That turns a predicted probe set into a
   *measurement*. A duplicate restart offset is accepted silently and only lengthens the scan; a full
   `sst_dump --command=scan` reports all 64 keys on **every** corrupt fixture, because forward
   iteration never indexes the array. **Reuse this for item 08 (`Open()`: what is read eagerly) and
   items 20/22 (iterator positioning).**
4. **NO NEW CONTRIBUTION CANDIDATE, AND ONE HYPOTHESIS WAS KILLED BY CHECKING.** `ScanForUniformity`
   looks like a cost every data block pays for an index-only feature — but
   `block_based_table_builder.cc` L1574 passes `-1.0 /* uniform_cv_threshold */` for the data block and
   the function returns on its first line; a positive threshold reaches only `index_builder.h`
   L236-L253. `NewDataIterator` takes no search-type argument at all: **a data block is always
   binary-searched, at every format_version.** One grep was the difference between a finding and a
   wrong claim. The register therefore still stands at **two** candidates (`kValueTypeForSeek`,
   lesson 01; the magic-number/`format_version` diagnostic, lesson 02) — per policy
   `tracks/rocksdb-registers.md` starts at **three**, and still must be preceded by a grep for an
   existing assertion. `kGuardLen = 8` and `kMaxPoorSearches = 8` are carried to item 05 unspent.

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

**SIZE DISCIPLINE, carried over because it is container knowledge and not subject knowledge.** 64 KB
(65,536 bytes) is the hard cap for a single push **call**, summed over every file in it (trap 89, which
corrects trap 83). **Plan the entry at ~50 KB**: lesson 01 landed at 42,218, lesson 02 at 52,415, lesson 03
at 60,723 and lesson 04 at **49,752 bytes** — the creep is reversed, keep it that way. The root `README.md` must
be pushed **inline** and never by reference (trap 65); it is **59,884 bytes** after this run's
edit, which grew it by 1,688 bytes — the counter and the index row were 243 of that and the rest went into
the corrections ledger (28th entry), the trap count and two provenance sentences, against the standing
instruction not to refill it — **do not refill it**, keep the *Current Track* edit
to the counter alone, and expect it to need splitting out of any shared call because it alone is 89% of the
cap. A day's push is: the entry, `daily-diff.md`, `TRACK.md`, the root `README.md`, and a playbook volume
when something was learned. This run pushed six files in **four separate calls**, bin-packed as
root-README alone / entry alone / digest + `TRACK.md` / the two playbooks.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-26 INCLUSIVE.** This run took **12-26 (41 stories,
the smallest edition of the week)**; the archive lists **no edition for 2026-12-27** — the date appears only
as a plain number on the December calendar, with no `href` and no count, so it had not published at fire
time (03:32 UTC). **The archive-then-no-slash procedure is now confirmed for a sixth consecutive run**:
fetch `https://tdd.cat/archive` live, take its own `href` for the day, drop the trailing slash. Two fetches,
nothing wasted. **TRAP (87) RECURRED FOR A THIRD CONSECUTIVE RUN and the pattern is now predictable: both
`tdd.cat` pages came back live, the deep-dive source page came back as a stored copy**
(`retrieved_at 2026-12-26 20:50 UTC`). Expect tdd.cat live and the linked source cached; read
`retrieved_at` on every fetch and state it. Digest **17,179 bytes**, the largest yet (14.5 / 14.1 / 13.9 for
the three before) because the carry-over ledger was made explicit — trim the per-section link runs next run,
not the ledger. Deep dive was **"I Finally Learned B-Tree by Writing a Learned B-Tree"**
(blog.leiysky.dev/learned-btree): PostgreSQL's `_bt_afternewitemoff` fast path in `nbtsplitloc.c` fires only
when the incoming index tuple is **exactly 28 bytes** (8 B header + two `int64`s + 4 B line pointer), so an
`(INT, BIGINT)` key splits rightward at 80.6% leaf fill while a `(UUID, BIGINT)` key at 36 bytes falls back
to 50:50 and lands at 51.5% — **entry size ×1.29, page count ×2.02**. **THIS IS A GAP IN A LESSON THIS LOG
ALREADY SHIPPED**: item 16 of the PostgreSQL track read `nbtsplitloc.c` and did not surface the 28-byte
threshold as a key-shape dependency. The post's own best finding is that a hand-written rule using the same
**byte-space** counters captured ~70% of the learned model's savings, and that counting rows instead of
bytes cost 43,000 extra WAL records and ~10% write throughput. **Unspent and strong from the 12-26 edition:**
the Ruby `iseq` copy-on-write post (the hint-bit problem in another runtime, belongs beside PostgreSQL item
02 if anyone revisits it) and **`morodb`, a multi-writer document DB on object storage with no consensus —
keep it for Part V as the contrast when compaction is the subject.** **Unspent from 12-25:** the Postgres
connection-pool Little's-law post (`tps × latency = clients`) — **prerequisite framing for item 13's
backpressure accounting, cite it rather than re-deriving**; "What survives an aborted tool call"; Unison's
hash-addressed code database; and the formal-methods group, now four items. **Unspent from 12-22:** the
k-way-merge comparison study (maksimkita.com/blog/k-way-merge.html), **prerequisite reading for items 20 and
28, already written up in the 12-23 digest — cite it, do not re-derive it.** **The 12-23 `xeno-codec` carry
was SPENT this run** in lesson 04's Further Study, as the zero-decompression counterpoint to
`block_fetcher.cc`'s decompress-then-parse split. From 12-24, `buse` is kept for items 24-28 and the other
three carries are **dropped** at three editions old.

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

