<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 25
resume-at: 26
paused-tracks: none
run-playbook: tracks/postgresql-run-playbook.md (container, tooling and measurement traps; created
  2026-12-06 out of the "Notes For The Next Run" section, which had grown to 214 lines. READ IT
  BEFORE MEASURING AND UPDATE IT IN THE SAME PUSH WHEN YOU LEARN SOMETHING ABOUT THE ENVIRONMENT.)
source-pin: **LESSON 25 (2026-12-12) ADDED FOUR BYTE-EQUAL-AT-BOTH-TAGS FILES AND TWO NEW BAND
  TABLES, AND CORRECTED THE BAND FORMULA ITSELF.** Byte-equal at BOTH tags, so their 16.16 line
  numbers describe the running 16.15 binary exactly: **xlogutils.c `2352dcd6`** (the file the
  per-page LSN comparison lives in), **xlogutils.h `d0545248`**, **generic_xlog.c `6e747bf1`**;
  xloginsert.c `258cbd70` re-confirmed a third time. **DIFFER, with band tables built by diff and
  spot-checked line-for-line:** xlogrecovery.c (16.16 `2bc615a6` / 16.15 `512abcc6`, 3 hunks, 16.15
  = 16.16 **-6** from L328, **-7** from L2137, **-33** from L4482) and xlogreader.c (16.16
  `452fdc06` / 16.15 `6db8dc00`, 12 hunks, 16.15 = 16.16 **-3** from L174, **-2** from L1613).
  heapam.c ALSO differs (`52999bd0` / `b2516535`) and lesson 25 dropped it rather than diff a 342 KB
  file; pruneheap.c `95c3128a`, visibilitymap.c `2e18cd88`, vacuumlazy.c `9fa88960`, clog.c
  `4a431d58`, rmgr.c `7d67eda5` and transam/README `6de23787` are all equal at both tags if a later
  lesson wants them. **THE FORMULA CORRECTION, which cost three failed spot checks: the per-band
  offset is `(o+ol)-(n+nl)` ASSIGNED, NOT ACCUMULATED.** `off += (o+ol)-(n+nl)` double-counts the
  start offset and gave -13 where the truth is -7. Lesson 24's xlog.c table is unaffected because it
  lists absolute per-band values, which is what that expression already is.
  **LESSON 24 (2026-12-11) FINISHED THE JOB: THE xlog.c LINE MAP IS NOW AN EXACT BAND
  TABLE AND NO OFFSET RULE SHOULD EVER BE CARRIED FORWARD AGAIN.** Lesson 24 re-ran the recovery
  (blob `d9a2ce5e` / 298,002, verified) and took the complete `@@` header list rather than the
  first few: **ten hunks, and the drift is NOT monotonic.** 16.16 line -> add: **+0** below 628,
  **+1** from 628, **+2** from 2460, **+3** from 2494, **+4** from 2871, **+6** from 5350,
  **+5** from 5404 *(a hunk that ADDS a line, so the drift goes BACKWARD here — this is precisely
  why lesson 22's "add 1 everywhere" rule was wrong)*, **+6** from 5833, **+7** from 7338,
  **+8** from 8131. **CreateCheckPoint and CheckPointGuts are all in the +6 band.** Seven
  spot-checks against the recovered file landed exactly. Lesson 23's hunk starts (634/2466/2500/
  2875/8273) were read off the OLD file's numbering and are superseded by the list above, which is
  in 16.16 numbering. **THE METHOD IS THE DURABLE PART: fetch the older tag's file, let the
  oversized result persist, strip the `[Resource from github at ...] ` prefix, HASH IT AGAINST THE
  TAG LISTING, then `diff -u` and read the `@@` headers.** One call per file. Lesson 23 also
  settled xact.c
  (differs at `91dbfcc0`, but all four hunks start at line 2378, so **the whole commit path
  L1283-L1530 is byte-identical in both releases**) and procarray.c (differs at `c81c32d0`, ONE
  hunk `@@ -2568,8 +2568,13 @@`, so everything below shifts by -5 and MinimumActiveBackends at
  3500 is 3495). Lesson 23 re-verified byte-equal AT BOTH TAGS: syncrep.c `2455841d`,
  walwriter.c `266fbc23`, lwlock.c `59bbec7d`, lwlocknames.txt `6c7cf6c2`, xact.h `7d3b9446`,
  xlog.h `287b8af4`, xlogfuncs.c `5044ff06`.
  **THE OLDER COMMIT-READING METHOD, kept because it tells you WHY a file changed rather than just
  where:** `list_commits` with `path=src/backend/access/transam/xlog.c` gives `2a04624d` as the
  newest commit at REL_16_15 and `889df21e` at REL_16_16, so EXACTLY TWO commits separate them: `f0089b76` (+4/-3,
  hunks at old lines 5410 and 7426, both restartpoint/recovery code) and `889df21e` (+0/-9,
  removing `static TimeLineID LocalMinRecoveryPointTLI;` and its eight assignments — only ONE
  deleted line, at old line 631, lies above `XLogInsertRecord`). **Use `get_commit` with
  `detail: "full_patch"` on a small backpatch commit to locate hunks — it is cheap and it beats
  guessing.** Lesson 22 re-verified byte-equal at BOTH tags: xloginsert.c `258cbd70`,
  xloginsert.h `31785dc5`, transam/README `6de23787`, lwlock.c `59bbec7d`; plus xlogrecord.h
  `f355e08e` and xlog.h `287b8af4` against the REL_16_15 listing, and hashovfl.c `39bb2cb9`
  against REL_16_16 only. Ubuntu source
  package postgresql-16 **16.16-0ubuntu0.24.04.1**. The old pin, 16.15-0ubuntu0.24.04.1, which
  lessons 07-20 all read and which is still the build the pre-installed cluster runs, **HAS LEFT THE
  UBUNTU ARCHIVE**: `apt-get source postgresql-16=16.15-0ubuntu0.24.04.1` now fails with
  `E: Can not find version`. `apt-cache policy` reports Installed 16.15, Candidate 16.16. So the
  source tree and the running server are DIFFERENT RELEASES from lesson 21 onward, and every cited
  file must be blob-compared against **BOTH** upstream tags, not one. Upstream REL_16_16 =
  c0534eb02de050ac1035ad7b3ad7c3f02980f153; REL_16_15 = 7d3e000c5961a544302072058a1184e9a588837b.
  Lesson 21 verified NINE files, all byte-equal to the local 16.16 tree, and compared all nine
  across the two tags: EIGHT are byte-identical in 16.15 and 16.16, so their line numbers still
  describe the running binary — xlogrecord.h f355e08e, rmgrlist.h 463bcb67, xlogreader.h da32c7db,
  xlog_internal.h b0fd338a, xloginsert.h 31785dc5, rmgr.c 7d67eda5, xloginsert.c 258cbd70,
  transam/README 6de23787. **ONE DIFFERS: xlogreader.c is 452fdc06 at 16.16 but 6db8dc00 at 16.15**,
  and lesson 21 identified the two backpatched commits responsible rather than guessing —
  4c271dc2 (ResetDecoder in XLogReaderFree) and bcb9d905 (decode errors reporting the wrong LSN).
  Its line numbers are 16.16's and may be off by a few against the binary; the entry says so.
  ALSO NOW KNOWN TO DIFFER ACROSS THE TAGS, so never cite one at 16.15 line numbers from a 16.16
  tree: htup_details.h (e01f4f35 -> 77462b50), tableam.h, xact.c, xlog.c, multixact.c, twophase.c,
  xlogrecovery.c, gin_private.h, gist.h, reloptions.h, tupdesc.h, tupmacs.h.
  **ALSO NEW 2026-12-11 (lesson 24), all verified byte-equal AT BOTH TAGS**, so their line numbers
  describe the running 16.15 binary exactly: checkpointer.c `147abe92`, sync.c `04fcb060`,
  bgwriter.c `f2e4f23d`, buf_internals.h `98cd2499`; plus pg_control.h `dc953977` and xlog.h
  `287b8af4`, each confirmed unchanged across the tags by `list_commits` on its own path (newest
  commit `c8e1ba73` and `2a04624d` respectively, the SAME at both tags) — **a cheap substitute for
  a huge src/include/catalog or src/include/access listing; use it whenever you need one header's
  cross-tag answer and not a whole directory's.** xlog.c at 16.16 is `a3aa997b` and equals the local
  tree, so the local tree IS upstream 16.16.
  Earlier runs' verified blobs are still valid AS 16.15 BLOBS and are archived in TRACK-ARCHIVE.md
  and in lessons 07-20; do not reuse one as a 16.16 blob without re-checking.
  THE TWO DEBIAN-PATCHED FILES ARE UNCHANGED: bufmgr.c (local 3a8e7f56 / 168,391 vs upstream
  9c8ff00f / 168,389, line numbers argued from its single line-count-preserving hunk
  @@ -4923,8 +4923,8 @@, 166 lines past MarkBufferDirtyHint) and utils/misc/guc_tables.c
  (50-per-version-dirs.patch; confirm GUC defaults from pg_settings source='default', not the C).
  **THE PART V BOUNDARY PATCH AUDIT IS DONE — lesson 21 closed it.** 14 patches in
  debian/patches/series, 24 path lines / 23 real files (the 24th is a legacy
  postgresql-9.2-9.2~beta1/ prefix inside the pg_service.conf patch), none of them lesson 21's.
  Next boundary audit is due at **Part VI, lesson 28**. TRUST BLOB SHAs, NOT REMEMBERED LINE COUNTS,
  and **STRIP THE `[Resource from github at ...]` PREFIX** when recovering a big file — lesson 21's
  first TRACK.md recovery was 130 bytes long for exactly that reason and the blob SHA caught it.
previous-track: JanusGraph, 28 lessons 2026-10-30 .. 2026-11-26, capstone 2026-11-27; PR-candidate
  registers live on at tracks/janusgraph-registers.md (1-64, FROZEN) and
  tracks/janusgraph-registers-2.md (65-83, next free 84) and are NOT part of this track
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 25 shipped 2026-12-12 with crash recovery — the one enum that decides recovery happens, the eight-step apply loop, the `lsn <= PageGetLSN(page)` comparison split 400/600/400 across 1,400 block references (400 of the 600 skips decided by EQUALITY), `wal_consistency_checking` priced at 45.9x the WAL and 7.7x the redo time, and a zeroed WAL tail that silently destroyed 20,000 committed rows; 986,485 records / 94,758,576 bytes accounted to ZERO bytes. The next run takes lesson 26, streaming replication — and it finally needs the second cluster that lessons 23, 24 and 25 all deferred to it.**
The syllabus was written on 2026-10-19, the day the SQLite track's capstone shipped. The track was
paused on 2026-10-30 at Aryant's request so that JanusGraph could be the active subject; that track
ran 28 lessons and closed with its capstone on 2026-11-27, and **this file was restored from commit
`b15be247946f61b279b6fc0491fd9db5b8228b0b` (blob `334867d68ca1a206a738886ba23de59d1d8d38be`,
83,498 bytes) by that run, byte-for-byte verified before editing.** `tracks/postgresql.md` was
deleted in the same commit, as its own "How to resume" instructions required. Nothing in the
syllabus or the NOTE BLOCK below changed while the track was paused.

The order follows PostgreSQL's actual source layout rather than a textbook outline. It was built
from two pieces of primary evidence read on 2026-10-19: the chapter list of
[Part VII Internals](https://www.postgresql.org/docs/current/internals.html) in the official
documentation, and the set of in-tree design documents in `postgres/postgres@45fc51fc`, which is
where the project writes down how each module actually works:

```
src/backend/access/{brin,gin,gist,hash,nbtree,spgist,rmgrdesc}/README
src/backend/access/heap/README.HOT        src/backend/access/heap/README.tuplock
src/backend/access/transam/README         src/backend/access/transam/README.parallel
src/backend/executor/README               src/backend/optimizer/README
src/backend/replication/README            src/backend/storage/aio/README.md
src/backend/storage/buffer/README         src/backend/storage/freespace/README
src/backend/storage/lmgr/README           src/backend/storage/lmgr/README-SSI
src/backend/storage/lmgr/README.barrier   src/backend/storage/page/README
src/backend/storage/smgr/README           src/backend/utils/mmgr/README
src/backend/utils/{fmgr,mb,misc,resowner}/README
```

Those files are the backbone of this track; the documentation and `doxygen.postgresql.org` are the
supplement. The layering runs: on-disk format → shared-memory buffers and locks → MVCC →
isolation → WAL and recovery → access methods → planner and executor.

**Why PostgreSQL after SQLite.** The four tradeoffs the capstone identified — catalog placement,
writer concurrency, cost-model resolution, and the verification oracle — are each resolved the
*opposite* way here: a catalog of real tables, many concurrent writers with per-tuple visibility,
a floating-point cost model, and no `integrity_check` at all. Every lesson in this track should be
readable as the other answer to a question SQLite already answered.

## Notes For The Next Run — READ THIS FIRST

**NOTE BLOCK POLICY, unchanged since 2026-12-06:** rotate the oldest note, keep **two**, cap your own
at **~6 KB, written as an index into the entry, not a restatement of it.** Lesson 23's AS TAUGHT note
was archived today (TRACK-ARCHIVE.md, row `PG 23`), leaving 24 and 25 below. **This section was 7.1 KB
and over the cap; it is now 6.1 KB — still a shade over, but back from 7.1, by doing the two things the last run asked for: the
missing-counter roll-call is one line, and the Daily-Diff unspent list is one line.** Measurements go
in the entry, tooling in the playbook; this section is about the TRACK only.

**The next item is lesson 26 — Streaming replication: walsender, walreceiver, and physical
replication slots.** First unchecked item, nothing skipped: 01-10 shipped 2026-10-20 to 2026-10-29,
paused 29 days, then 11 on 2026-11-28 through **25 on 2026-12-12**, one per day; all twenty-five are
indexed in the root [`README.md`](README.md). **No syllabus revision was needed** — lesson 25's scope
matched its title and its four sections fell out of `StartupXLOG` → `PerformWalRecovery` →
`XLogReadBufferForRedoExtended` → `ReadRecord`.

**LESSON 26 HAS TO BUILD THE SECOND CLUSTER — three lessons have deferred work to it and it is the
only way to discharge any of them.** Lesson 23: `remote_write`/`on`/`remote_apply` and
`SyncRepWaitForLSN`'s queue. Lesson 24: the hot-standby freeze path. Lesson 25: **`minRecoveryPoint`
is `0/0` through all of crash recovery, which makes `CheckRecoveryConsistency` (xlogrecovery.c L2142,
early return L2152) a no-op on every record — on a standby it is the whole safety mechanism.** Budget
a `pg_basebackup` into a second data directory on a second port, **and build it with
`initdb --data-checksums`**, which closes lesson 22's `XLogSaveBufferForHint` item for free.

**Lesson 26's starting position.**

- **GIFT 1: the apply loop is mapped and shared.** A standby runs the SAME loop and the SAME eight
  steps; only the record source and `minRecoveryPoint` differ. **Lesson 25 §2 owns it — do not
  re-teach it.** Genuinely new in 26: `WaitForWALToBecomeAvailable` (L3509), `XLogPageRead`'s three
  sources (L3265), and the walsender/walreceiver pair.
- **GIFT 2: a redo baseline on three independent streams.** 2.47M / 2.68M / 2.62M records/s, up to
  245 MB/s, ~95% CPU in one process. Any lag claim can be checked against "could the apply loop keep
  up", and here it can, by a wide margin, until the working set leaves `shared_buffers`.
- **GIFT 3: `wal_consistency_checking` is a known instrument.** `PGC_SUSET`, one `set` in the same
  `-c` as the DML. It is the only way to prove a standby's pages match the primary's byte for byte;
  priced at 45.9x WAL, 7.7x redo, 2.5 µs per masked comparison. **Arm it for one experiment.**
- **DEBT 2 (per-tablespace min-heap) IS DISCHARGED with a stated limit, and is not an open item.**
  Three tablespaces held dirty buffers (1663: 11,091, 65536: 3,531, 1664: 1) so `num_spaces == 3`
  and the heap ran; `progress_slice` 1.31 / 4.11 / 14,524; one CHECKPOINT covered all three.
  **The write order is not observable from userspace and lesson 25 said so instead of claiming
  verification.**

**NEW OPEN ITEMS, with homes.** (1) **`BLK_NOTFOUND` / `XLogCheckInvalidPages` unexercised** — needs
a relation dropped or truncated inside the redo window; lesson 35 or any spare ten minutes.
(2) **redo past the resident working set is unmeasured** — every rate above is a page-cache number;
lesson 26 or 34, and `recovery_prefetch` only matters past that point.

**THE MISSING-COUNTER CONTRIBUTION IS NOW SEVENTEEN DEEP, UNWRITTEN, BLOCKED ON A HUMAN** (posting to
`pgsql-hackers` needs Aryant; an unattended run must not). **A blocked item, not a to-do. The first
sixteen are in the lesson entries and TRACK-ARCHIVE.md — summarise and point, never re-list.**
Seventeen is the most self-contained yet: **nothing counts the three redo outcomes.** `BLK_RESTORED`,
`BLK_DONE` and `BLK_NEEDS_REDO` were returned 1,049,091 times in one recovery and tallied nowhere, so
"how much of my recovery was wasted re-application" needs a debugger; three counters plus a
`pg_stat_recovery` view would close it. Second gap: **`pg_stat_wal.wal_fpi` conflates applied FPIs
with consistency-check images** (40,196 counted, 30 applied), so it changes meaning when that GUC is on.

**Do not re-teach — lesson 25's §1-§4 and its Takeaways are the index.** Read both AS TAUGHT notes
below before writing a word of lesson 26.

**Daily Diff — THE LEDGER IS CURRENT; KEEP IT THAT WAY.** **Covered 11-08 through 12-11 inclusive, NO
GAPS. NEXT RUN TAKES 12-12, and if a second edition is outstanding, TAKE BOTH.** Lesson 25 fetched
`/archive/` FIRST (12-11 latest, 64 stories, no entry for 12-12) and then probed `/2026-12-12/`,
which returned a client error with no content, so 12-12 is recorded as **not yet published at fire
time and left uncovered** — never as non-existent, and never on a ledger line alone. The 64-story 12-11 edition
came to 10.2 KB against the 9.9 KB record; the lever is unchanged, ~6 theme bullets per edition as
dense topic phrases from the first draft, never a per-story list. Unspent deep-dive items, take or
drop: 12-07 LSM asymptotics (**five runs running — DROP unless taken**), 12-09 ClickHouse two-node
synchronous-replication WAL listener (**the natural pairing for lesson 26 — take it**), 12-10
TigerData branching and ParadeDB. **Best pairing yet, 12-12:** DSQL snapshots is the architectural
INVERSE of the lesson (per-key compaction in S3 vs per-page comparison in a buffer pool) and declines
to quantify two levers the lesson had measured. **Prefer a candidate that inverts the lesson over one
that merely shares its topic, and scan it for the sentence it will not put a figure on.**

**EVERYTHING ABOUT THE ENVIRONMENT AND THE TOOLING LIVES IN
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) — READ IT BEFORE MEASURING
ANYTHING.** Lesson 25 added traps (35)-(40): the zombie/socket-lock restart failure after `kill -9`;
the end-of-recovery checkpoint recycling the WAL you just replayed; the band-offset formula; how many
prewarm passes evict a dirty buffer; that an idle cluster never cleans; and the log timestamps as a
millisecond stopwatch.

## Syllabus

### Part I — Physical storage and the heap (`access/heap`, `storage/page`, `storage/smgr`)

- [x] 01 — The cluster on disk: `base/<dboid>/<relfilenode>`, the three forks, and 1 GB segment files
- [x] 02 — The page: `PageHeaderData`'s 24 bytes, `pd_lower`/`pd_upper`, the line pointer array, and special space
- [x] 03 — `HeapTupleHeaderData`: `t_xmin`, `t_xmax`, `t_ctid`, `t_infomask`/`t_infomask2`, and `t_hoff`
- [x] 04 — Attribute storage: MAXALIGN padding between attributes, 1-byte vs 4-byte varlena headers, `atthasmissing`, and TOAST
- [x] 05 — The Free Space Map: the FSM tree pages and how a page with room is found
- [x] 06 — The Visibility Map: `PD_ALL_VISIBLE`, all-frozen, and the index-only scan it enables
- [x] 07 — HOT updates and page pruning: redirect line pointers, `heap_page_prune()`, and the HOT chain
- [x] 08 — `smgr` and `md.c`: relation extension, the segment map, and the fsync request queue

### Part II — Shared memory: buffers and locks (`storage/buffer`, `storage/lmgr`)

- [x] 09 — The buffer manager: `BufferDesc`, the clock-sweep victim search, and the strategy ring
- [x] 10 — Buffer pins versus content locks, and the LWLock implementation
- [x] 11 — The heavyweight lock manager: `LOCKTAG`, lock partitions, and the deadlock detector
- [x] 12 — Tuple locks: the four strengths, the conflict table, and the `LockTuple`/`XactLockTableWait` protocol

### Part III — MVCC and transaction management (`access/transam`)

- [x] 13 — Transaction identifiers: xid assignment, `pg_xact`, and the two status bits per transaction
- [x] 14 — Snapshots: `SnapshotData`'s `xmin`/`xmax`/`xip`, and `HeapTupleSatisfiesMVCC`'s decision order
- [x] 15 — Hint bits: why the first read after a commit writes, and what that costs
- [x] 16 — Subtransactions: `pg_subtrans`, the subxid cache, and combo CIDs
- [x] 17 — MultiXacts: `pg_multixact`'s offsets and members, member flags, and multixact freezing
- [x] 18 — Freezing and wraparound: `relfrozenxid`, `datfrozenxid`, and the anti-wraparound VACUUM
- [x] 19 — VACUUM: the two heap passes, the dead-TID store, and index bulk deletion

### Part IV — Isolation (`storage/lmgr/README-SSI`)

- [x] 20 — Serializable Snapshot Isolation: SIREAD locks, the dangerous-structure test, and false positives

### Part V — WAL, recovery, and replication (`access/transam`, `replication`)

- [x] 21 — The WAL record: `XLogRecord`, block references, and the resource manager table
- [x] 22 — `XLogInsert`: WAL insertion locks, registered buffers, and full-page images
- [x] 23 — Commit: `XLogFlush`, `synchronous_commit` levels, and group commit
- [x] 24 — Checkpoints: the checkpointer's spread writes and the REDO pointer
- [x] 25 — Crash recovery: the redo loop and the per-page LSN comparison
- [ ] 26 — Streaming replication: walsender, walreceiver, and physical replication slots
- [ ] 27 — Logical decoding: the reorder buffer and the output plugin callbacks

### Part VI — Access methods (`access/nbtree`, `indexam`)

- [ ] 28 — nbtree: the Lehman-Yao variant, the high key, and right-links
- [ ] 29 — nbtree page splits, deduplication, and the half-dead page deletion dance
- [ ] 30 — The index AM interface: `amgettuple`, `amgetbitmap`, and the bitmap heap scan

### Part VII — Planner and executor (`optimizer`, `executor`)

- [ ] 31 — The planner: `RelOptInfo`, `Path`, the cost constants, and the join-order search
- [ ] 32 — The executor: the `PlanState` tree, `ExecProcNode`, and tuple slots
- [ ] 33 — Row locking in the executor: `LockRows`, `table_tuple_lock`, and EvalPlanQual re-checks
- [ ] 34 — Parallel query: parallel safety, the Gather node, and shared tuple queues — **also owns the parallel vacuum path (`vacuumparallel.c`, `parallel_vacuum_bulkdel_all_indexes`, `parallel_vacuum_get_dead_items`), assigned here by lesson 24 after lesson 19 read it only at its call sites; take it or abandon it in writing**
- [ ] 35 — The table AM interface: what `heap` assumes and what a different table AM must supply

<!--
NOTE BLOCK POLICY (set 2026-10-12, lesson 27; carried into the PostgreSQL track 2026-10-19;
AMENDED 2026-12-06 BY THE LESSON 19 RUN, which took BOTH options lesson 18 offered).
This block holds the scope and handover notes for the **TWO** most recent lessons only (it was
three until 2026-12-06), and **a new AS TAUGHT note is capped at ~6 KB and must be an INDEX into
its entry, not a restatement of it** -- the entries are permanent and indexed, so a note that
repeats them is duplication. Operational knowledge about the container and the tooling does NOT
belong here either: it lives in tracks/postgresql-run-playbook.md, created by the same run.
Older notes are not deleted: they are preserved verbatim in this file's own git history, and
TRACK-ARCHIVE.md records exactly which commit and blob to read for each archived range. Never drop
a note without adding its archive row first.

-- SQLITE TRACK CLOSED 2026-10-19 (capstone). --------------------------------------------------
The SQLite track's lessons 31-33 notes were archived on that run; see TRACK-ARCHIVE.md, row
"31 - 33". The capstone document (2026/10/2026-10-19-sqlite-capstone/README.md) closes the track
and records which items were deliberately left unread. None of these carry forward into the
PostgreSQL track. Do not hand them to a PostgreSQL lesson.

-- LESSON 10 (2026-10-29) NOTE ARCHIVED ON 2026-11-30 -------------------------------------------
Lesson 10's full "AS TAUGHT" note was rotated out by the lesson 13 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 10bab0a1fef4635ae51e3e8543f4e7f8e2897184, blob 1998603bb600d8703035f075464168d82ca4919a
(83,421 bytes), lines 236-476. See TRACK-ARCHIVE.md, row "PostgreSQL 10". Its three reusable
environment facts are carried forward above and in lessons 11-13's notes.

-- LESSON 11 (2026-11-28) NOTE ARCHIVED ON 2026-12-01 -------------------------------------------
Lesson 11's full "AS TAUGHT" note was rotated out by the lesson 14 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit b496a87cdd0915ae13a692e5552d99f00796dad9, blob 1e9d7be5bf53cc075921c51ca9568de4a1f2c4a3
(81,146 bytes), lines 251-504. See TRACK-ARCHIVE.md, row "PG 11". Its still-open item (confirm the
lock partition assignment is content-addressed; force a genuine DS_SOFT_DEADLOCK; measure
FastPathTransferRelationLocks vs max_connections) is carried forward in lesson 14's note below.

-- LESSON 12 (2026-11-29) NOTE ARCHIVED ON 2026-12-02 -------------------------------------------
Lesson 12's full "AS TAUGHT" note was rotated out by the lesson 15 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit e3e8dd516c18012f8eb1b598335f4fca540cbb5d, blob d0efb83cb92b6bb2f536c989f3bef0c80d1e08cc
(72,650 bytes, 906 lines), lines 312-549. See TRACK-ARCHIVE.md, row "PG 12". Its one durable
finding is carried forward in the summary above and in the root README: row locks do not live in
the lock manager at all -- they are two bits in t_infomask, with a short-lived heavyweight lock
used only as a fairness ticket. Its entry-size complaint (64 KB, "15 KB too long") is now the
entry-size note at the top of this file.

-- LESSON 13 (2026-11-30) NOTE ARCHIVED ON 2026-12-03 -------------------------------------------
Lesson 13's full "AS TAUGHT" note was rotated out by the lesson 16 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 16dbce10ae67524217d51284c608b306dca00899, blob 893083f959daf4f41fae6239538332e8b1bc2eea
(60,655 bytes, 767 lines), lines 336-528. See TRACK-ARCHIVE.md, row "PG 13" -- at 60 KB that blob
still reads in ONE get_file_contents call, which the newer ones do not. Its durable findings are
carried forward above: TRANSACTION_STATUS_IN_PROGRESS (0x00) means both "running" and "crashed",
byte-identically and permanently; and the whole reusable measurement recipe (pre-installed cluster,
pg_snapshot_xmax(pg_current_snapshot()) as a no-extension nextXid probe, pg_read_binary_file with
offset page*8192+byteno, and the plpgsql PROCEDURE-with-COMMIT xid burner, re-used by lesson 16 at
134,318 xids/s). Its still-open item -- construct a persisted 0x03 SUB_COMMITTED on disk -- is
carried in lesson 16's note below and is now three lessons old.

-- LESSON 14 (2026-12-01) NOTE ARCHIVED ON 2026-12-04 -------------------------------------------
Lesson 14's full "AS TAUGHT" note was rotated out by the lesson 17 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit a6918e7ed6d81fb4c7d49d56b591b20f6ee28cab, blob c37ef50f0d1907b6dcbf5cdd986fcfcbf553db8c
(58,208 bytes, 745 lines), lines 383-489. See TRACK-ARCHIVE.md, row "PG 14". Its durable findings
are carried forward above and in lessons 15-17's notes: xmax == latestCompletedXid + 1 exactly;
SNAPSHOT SKIP RULE 3 (an open writer whose xid EQUALS xmax appears nowhere in the snapshot and
needs an unrelated "bump" commit to materialise) which is now trap (8); the subxid cliff at 65.5
SLRU lookups per tuple which lesson 16 refined into the exact D+1 law; MyProc->xmin's lifetime
including that an unclosed cursor in an idle READ COMMITTED session pins the horizon as hard as
REPEATABLE READ does; and the 32,208-byte SnapshotData of which 98% is an almost-always-empty
subxip array. Its still-open items (GetSnapshotDataReuse's invisible hit rate;
pg_visible_in_snapshot's bsearch threshold of 30) are carried in lesson 16's note below.

-- LESSON 15 (2026-12-02) NOTE ARCHIVED ON 2026-12-05 -------------------------------------------
Lesson 15's full "AS TAUGHT" note was rotated out by the lesson 18 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit ad5b0903a85056b3761fd2716e070b9f129095cc, blob d2b23e73093b3015d3f347358d4a95ff33c6698c
(64,387 bytes, byte-verified by that run), lines 425-501. See TRACK-ARCHIVE.md, row "PG 15". ALL
THREE of the items it reserved for lesson 18 are now DISCHARGED and written up in
2026/12/2026-12-05-postgres-freezing-wraparound/README.md: the frozen-tuple exception to
buffer/README rule 4 (sections 1), what FREEZE_PAGE's 227 bytes contain (section 3, reproduced
exactly as one plan plus 81 offsets), and why its E5 fpi_size was 0 (section 3 -- no CHECKPOINT
intervened, so the pages were already imaged and lazy_scan_prune's third disjunct never armed). Its
remaining reservations stand: initdb --data-checksums is still a gap (wal_log_hints was the stand-in
and cannot exercise torn-page DETECTION), the standby claims are still unmeasured -> LESSON 26, and
GetRedoRecPtr/DELAY_CHKPT_START/FPI-volume -> LESSON 24. Its two reusable techniques (the Debian-
patched-file line-number argument, and fetch-whole-file-and-hash for a file too big to verify from
a listing) are carried forward in the source-pin above.


-- LESSON 16 (2026-12-03) AND LESSON 17 (2026-12-04) NOTES ARCHIVED ON 2026-12-06 ---------------
Both notes were rotated out together by the lesson 19 run, which changed this block's policy from
three notes to TWO and capped a new note at ~6 KB. They are preserved verbatim in this file's git
history: read TRACK.md at commit 27c00a706bac76b76618df23c763ae26966f3a9e, blob
ea19a22605393a5c199455ba0296c135043c9da3 (68,296 bytes, 856 lines) -- lesson 16 at lines 418-540,
lesson 17 at lines 541-676. See TRACK-ARCHIVE.md, row "PG 16 - 17". Lesson 16 is subtransactions
(pg_subtrans, the PGPROC subxid cache, combo CIDs, and the exact D+1 SLRU-lookup law); lesson 17 is
multixacts (the two SLRUs, member flags, expansion, multixact freezing, and the single-locker pin).
Their still-open items are carried forward above: FRM_RETURN_IS_MULTI (lesson 17 item 3, now three
lessons old and a candidate for abandonment), the concurrency shape of the two multixact SLRU locks,
the released-savepoint question, PL/pgSQL EXCEPTION blocks as a quadratic multixact generator, and
the "members" limit exceeded path. Lesson 13's 0x03 SUB_COMMITTED item, which lesson 16's note was
carrying, is CLOSED BY ABANDONMENT -- see the reasoning in the section above.

-- LESSON 18 (2026-12-05) NOTE ARCHIVED ON 2026-12-07 -------------------------------------------
Lesson 18's full "AS TAUGHT" note was rotated out by the lesson 20 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 2019850b8a357d23e42ad6e581b9d4dd27c6c5e5, blob 3d94237126bd448a2c0582f052bf4a3992fa1c57
(49,238 bytes), lines 359-484. See TRACK-ARCHIVE.md, row "PG 18". Its three handoffs are carried
forward in lesson 19's and lesson 20's notes below: FRM_RETURN_IS_MULTI (now ABANDONED),
GetRedoRecPtr/DELAY_CHKPT_START/FPI volume (-> lesson 24), and the hot-standby freeze path
(-> lesson 26).

-- LESSON 19 (2026-12-06) NOTE ARCHIVED ON 2026-12-08 -------------------------------------------
Lesson 19's full "AS TAUGHT" note was rotated out by the lesson 21 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 171483125386ec752df00f99f6d1c5d2f36e16c2, blob 44b2c014e8c58986437c1798c46b70c1b1f26d81
(46,781 bytes, 596 lines), lines 368-449. See TRACK-ARCHIVE.md, row "PG 19". Lesson 19 is VACUUM
itself -- the two heap passes as one state machine, the dead-TID store and all four clamps, index
bulk deletion through ambulkdelete, and the four bypasses. Three of its findings are worth knowing
without reading it: the **ceil(ndead/MAXDEADITEMS) index-scan law**, verified exact at four
maintenance_work_mem points, with extra rounds costing ~1,378 buffer reads each against a
1,374-page index and **flat WAL** -- extra rounds are read amplification, not write amplification;
the **bypass cliff is a strict `<`** at 2% of pages (19 of 1,000 bypassed, 20 did not); and its
**contribution-grade finding**, that without DISABLE_PAGE_SKIPPING the `continue` at vacuumlazy.c
L877 means `nonempty_pages` counts only SCANNED pages, so the rel_pages/16 truncation heuristic
fires on a table it should not, and the field comment at L196 ("last nonempty page + 1") is wrong
in the skipping case. Its still-open parallel-vacuum DSM question is carried as DEBT 1 above.

-- LESSON 20 (2026-12-07) NOTE ARCHIVED ON 2026-12-09 -------------------------------------------
Lesson 20's full "AS TAUGHT" note was rotated out by the lesson 22 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 21d659e11bee4a2c18e9c9ad6346120e59ff795d, blob 3e9ac0f5353121de0db831a7f3b738549e6c66aa
(45,848 bytes, 586 lines), lines 385-464. See TRACK-ARCHIVE.md, row "PG 20". Lesson 20 is
Serializable Snapshot Isolation -- SIREAD locks, the dangerous-structure test, the three
OnConflict call sites, the promotion cascade and the read-only optimization. Three of its findings
are worth knowing without reading it: the dangerous structure is tested **incrementally at three
different call sites** rather than by any graph walk; **granularity promotion is lossy and
irreversible**, so a promoted predicate lock produces false positives for the rest of the
transaction; and the **4 KB entry budget is per-page, not per-transaction**, which is why the
promotion thresholds interact the way they do. Its measurement traps (21) and (22) live in
tracks/postgresql-run-playbook.md.

-- LESSON 21 (2026-12-08) NOTE ARCHIVED ON 2026-12-10 -------------------------------------------
Lesson 21's full "AS TAUGHT" note was rotated out by the lesson 23 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit d1db47d4cdaf74b333b058f14003e85fbbb6fa21, blob 8bc26ca1061548a794372662b111165603b69bd7
(45,118 bytes, 577 lines), lines 398-464. See TRACK-ARCHIVE.md, row "PG 21". Lesson 21 is the WAL
record format -- the 24-byte XLogRecord header, block references, the rmgr table and the reader.
Three of its findings are worth knowing without reading it: **the block-reference list has no
terminator**, so the loop is `while (remaining > datatotal)` and an optimistic parser produces
confident nonsense rather than an error; **the 51-byte resolution**, block data =
SizeOfHeapHeader (5) + (lp_len - SizeofHeapTupleHeader 23), where 23 is offsetof(t_bits) and NOT
t_hoff = 24; and the same INSERT measured 100 bytes with no FPI, 230 with an uncompressed image
and 128 with pglz -- 2.3x on checkpoint timing alone. Its four still-open items are discharged or
rehomed above: declined-compression rate and BKPBLOCK_WILL_INIT -> lessons 24/25,
XLR_CHECK_CONSISTENCY plus the nine rm_mask callbacks -> lesson 25, custom rmgrs read-only.

-- LESSON 22 (2026-12-09) NOTE ARCHIVED ON 2026-12-11 -------------------------------------------
Lesson 22's full "AS TAUGHT" note was rotated out by the lesson 24 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 8f4bf4074976e0aec060886de1f864d6926314de, blob 5887b755faa6fb8b50eac6ad8a302d15947155e1
(47,514 bytes, 597 lines), lines 420-477. See TRACK-ARCHIVE.md, row "PG 22". Lesson 22 is
XLogInsert -- the construction working area, the full-page-image decision, and the eight insertion
locks. Four of its findings are worth knowing without reading it: **needs_data = !needs_backup**, so
taking an image DROPS registered per-block data (proved by two Hash/SQUEEZE_PAGE records at 17,050
and 143 bytes, reconstructed to the byte); **RedoRecPtr and doPageWrites are backend-local statics**
refreshed only inside XLogInsertRecord on the DML path, which is the cache lesson 24's triggers and
retry-oracle both turn on; **the recheck-then-retry do-while**, whose only direct observation
anywhere in the log is that note's 61-bytes-to-222-bytes measurement with zero intervening WAL; and
NUM_XLOGINSERT_LOCKS = 8 with cache-line padding and sticky affinity. Its open items are discharged:
the retry counter and lastImportantAt went to lesson 24 and are closed there; XLogSaveBufferForHint
remains unexercisable on this cluster (checksums and wal_log_hints both off) unless lesson 25 builds
a second cluster.

-- LESSON 23 (2026-12-10) NOTE ARCHIVED ON 2026-12-12 -------------------------------------------
Lesson 23's full "AS TAUGHT" note was rotated out by the lesson 25 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit feac2f3a19b452ba95d77b5440673c64a5aad42d, blob a9cf3f46a7ab4a418f7b19a00799969ed69ab160
(52,082 bytes, 647 lines), lines 446-510. See TRACK-ARCHIVE.md, row "PG 23". Lesson 23 is commit --
the two independent decisions in RecordTransactionCommit, XLogFlush's for(;;), LWLockAcquireOrWait
as the entire group-commit mechanism, and commit_delay's silent gate. Three of its findings are
worth knowing without reading it: **3,000 commits = 3,000 wal_sync at `on`, `local` AND
`remote_write`, but 4 at `off`**, with wal_records/wal_bytes identical in all four -- the variable is
syscalls, not bytes; the **group-commit curve** rising from 1.00 syncs/commit at one session to 6.37
at sixteen, with the ceiling **15.95 commits/fsync at 16 sessions = the session count**, so batch
size is bounded by concurrency and not by the delay; and **commit_delay above a reachable
commit_siblings count is a SILENT no-op** (1000 us at siblings=100 measured identically to
commit_delay=0, while 1000 us at siblings=5 cost 3.8x the throughput). Its honest qualification
carries forward and still applies to every ratio in lessons 24 and 25: **fsync on this container
costs 25-35 us**, so it is not a real storage device and every durability-cost ratio measured here
is a LOWER bound. Its three left-open items are all lesson 26's now and are listed above.

-- LESSON 24 (2026-12-11) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-11-postgres-checkpoints-redo-spread-writes/README.md (single README,
49.8 KB, not split -- the triggers, the REDO pointer, the spread writes and the FPI cost are one
mechanism and the REDO pointer is the hinge of all four). **49.8 KB is WORSE than lesson 23's 37.4
and sits between 48 (21) and 52.9 (22). The honest reason: five experiments, THREE diagrams, EIGHT
cited files, four inherited items discharged, and a 10-hunk provenance diff -- and the lesson-20
levers were all applied (four numbered sections, one clause per file in Sources, provenance as a
TABLE). The one NEW lever found today and worth keeping: strip inline permalinks and cite bare
`file L123`, pointing at Sources for the URLs -- that alone saved 4.1 KB over 31 citations and
reads better. Apply it from the FIRST draft next time.** Daily Diff 13.2 KB but covering TWO
editions (12-09 and 12-10) = ~6.6 KB per edition, against the 9.9 KB single-edition record.
Four Mermaid diagrams (three in the lesson: the checkpointer loop with its three causes and two
early exits; the WAL byte-order timeline showing redo vs the record; BufferSync's two passes with
the tablespace heap and the delay -- plus one in the digest contrasting FILE_COPY against
snapshot+crash-recovery). All four rendered and had their labels read back; none needed a second
pass, and pipes inside a QUOTED node label survive fine.

WHAT LESSON 24 OWNS, so 25 does not re-teach it: the checkpointer's for(;;) with its unlocked
ckpt_flags hint vs the locked fetch that increments ckpt_started; the asymmetry that makes
timed_checkpoints count firings and not records; CheckPointSegments = (int)(max_wal_size_segs /
(1 + completion_target)) = 33 here, and XLogCheckpointNeeded's `new_segno >= old_segno +
(CheckPointSegments - 1)` double-check with the GetRedoRecPtr() refresh between the two tests;
last_checkpoint_time recording the START so spacing stays predictable, and the failed-restartpoint
`now - CheckPointTimeout + 15` retry; the idle skip's exact equality `last_important_lsn ==
ControlFile->checkPoint` and why it IS exact (ControlFile->checkPoint = ProcLastRecPtr, a record
START, and lastImportantAt also points at a start); GetLastImportantRecPtr taking all 8 locks
LW_EXCLUSIVE because they have no shared mode; **the four XLOG_MARK_UNIMPORTANT call sites and the
bgwriter's `last_snapshot_lsn <= GetLastImportantRecPtr()` companion**; the page-header skip that
keeps checkPoint.redo off a page boundary (SizeOfXLogShortPHD 24 / LongPHD 40); the THREE copies of
RedoRecPtr and their three different protections; why a failed checkpoint deliberately leaves it too
far forward; CheckPointGuts' fixed order with CheckPointTwoPhase LAST and the two DELAY_CHKPT fences
that call AbsorbSyncRequests inside their 10 ms spin; BufferSync's mask (BM_DIRTY | BM_PERMANENT
unless SHUTDOWN/END_OF_RECOVERY/FLUSH_ALL), its two passes, ckpt_buforder_comparator's four keys,
CkptTsStatus.progress_slice = num_to_scan/ts.num_to_scan and the binaryheap round-robin; that
progress advances for buffers NOT written; CheckpointWriteDelay's AmCheckpointerProcess() bail, its
four-way guard, the flat 100 ms WAIT_EVENT_CHECKPOINT_WRITE_DELAY nap, WRITES_PER_ABSORB = 1000, and
that ImmediateCheckpointRequested() is re-read PER BUFFER; IsCheckpointOnSchedule's two deadlines
and the monotone ckpt_cached_elapsed floor; UpdateCheckPointDistanceEstimate's bump-up/0.90-0.10-decay;
XLOGfileslop's 1.10 x (1 + target) x estimate clamped into [min_wal_size-1, max_wal_size-1].

MEASUREMENTS THAT CLOSED EXACTLY, so they can be cited rather than redone: **write = 54.001 s
against a predicted 0.9 x 60 = 54.000 s**, draining a FLAT 844-845 buffers per 4 s sample
(= 211/s; 11,358/54.001 = 210.3), with wait_event = CheckpointWriteDelay on 11 consecutive samples
and CheckpointerMain on either side -- **against 0.028 s for the same ~11,350 buffers under a manual
CHECKPOINT, a factor of 1,929**; the redo-to-record gap at **56 bytes quiesced (exactly one
Standby/RUNNING_XACTS, len=50, MAXALIGN 56) and 25,395,776 bytes under three writers (95,915
records, accounted to within 17 bytes)**; the CHECKPOINT_ONLINE record at **114 = 24 + 2 + 88** with
sizeof(CheckPoint) = 88 derived field by field; the idle skip as **timed_checkpoints 6 -> 7 with
ControlFile->checkPoint unmoved**, after a 100 s window in which WAL grew by exactly ONE 50-byte
unimportant record (not the six LOG_SNAPSHOT_INTERVAL_MS alone predicts); the **FPI cliff at 31.8x**
(8,386,000 bytes for a first touch of 2,000 pages vs 264,000 for the same work with no intervening
checkpoint = 4,193 vs 132 bytes/page), with **pglz 554 bytes/image BEATING lz4's 600 by 8.3%** and
uncompressed images averaging 4,128 bytes because the hole is stripped at fillfactor 50; the
**FPI identity exact at 2,000 of 2,000 and 0 of 2,000**; and the distance-estimate decay reproducing
the logged value on **four consecutive transitions** (215631/58892/199957, 199957/95684/189529,
150156/108786/146019, 106461/61529/101968 -- the last off by one in kB because the server computes
in bytes and prints (int)(x/1024.0)).

THE SURPRISE WORTH REPEATING: **the full-page image did not ride on the UPDATE.** On a table with
dead tuples, heap_page_prune_opt reached each page first, so all 2,000 images landed on Heap2/PRUNE
records (8,184,000 bytes, fpi 8,064,000) while the 2,000 Heap/HOT_UPDATEs that provoked them carried
fpi = 0. On a freshly vacuumed table there is no pruning and the images ride on the HOT_UPDATEs
instead. **Which statement pays the FPI tax depends on which code path reaches the page first, and
it can be opportunistic maintenance the user never issued.**

LEFT OPEN, with homes: (1) **the sync phase is unmeasured and unmeasurable here** -- every sync=
figure is 0.001 s because fsync on this container is 25-35 us (lesson 23). Until it is measured on
real storage, "the sync phase is where checkpoints hurt" is received wisdom, not a result from this
log; lesson 25 or 26 if either gets different storage. (2) **the per-tablespace min-heap** -- DEBT 2
above. (3) **E4's overshoot is explained but not bounded**: the trigger predicted 48 MB and the
measured redo-to-redo distances were 61-87 MB (1.3-1.8x) across 8 CAUSE_XLOG checkpoints for 528 MB
of WAL. A tighter model would need the segment-boundary quantisation AND the request-to-redo lag
measured separately.

Throwaway tables left by this run: NONE -- pg24_e1, pg24_e2, pg24_e4, pg24_e5 and pg24_flush were
all dropped and `pg_tables where tablename like 'pg24%'` returns empty. **THE pgNN_* PREFIX
CONVENTION HELD for the second run running -- keep it, and keep dropping them.** ALTER SYSTEM
changes (checkpoint_timeout, max_wal_size) were reset and re-verified; postgresql.auto.conf holds
only its two comment lines. Harness scripts live in /var/tmp/pglab (NOT the scratchpad -- the
postgres user cannot read it).


-- LESSON 25 (2026-12-12) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-12-postgres-crash-recovery-redo-loop-page-lsn/README.md (single README,
38.9 KB, not split -- deciding recovery is needed, the loop, the per-page comparison and where redo
stops are one path). **38.9 KB against 49.8 (24), 37.4 (23), 52.9 (22). The 11 KB gain over lesson 24
came from ONE thing, exactly as its note predicted: bare `file L123` citations in the body with
permalinks only in Sources, applied FROM THE FIRST DRAFT. Keep it. Everything else was identical --
four sections, five experiments, three diagrams, seven cited files, one clause per file in Sources,
provenance as a TABLE. THIS NOTE IS 7.0 KB AGAINST THE ~6 KB CAP -- the overrun is entirely the
"WHAT LESSON 25 OWNS" paragraph, which is the index lesson 26 needs most; the next run should cut it
to a pointer rather than cut a measurement.** Daily Diff 10.2 KB for ONE 64-story
edition, against the 9.9 KB record -- the theme-bullet lever worked, the overrun is the deep dive's
three quoted-constraint paragraphs and is honest. Four Mermaid diagrams (three in the lesson: the
pg_control state switch down to the redo start; the apply loop with ApplyWalRecord's eight steps as a
subgraph; XLogReadBufferForRedoExtended's four outcomes with both PANIC gates -- plus one in the
digest contrasting per-page redo against DSQL's per-key compaction). All four rendered from the
FINISHED markdown with labels read back, none needing a second pass; stadium nodes `([""])` and
`&le;` both work and a `|` inside a quoted label survives again.

WHAT LESSON 25 OWNS, so 26 does not re-teach it: that recovery is triggered by
`ControlFile->state != DB_SHUTDOWNED` (xlog.c L5121) and nothing else, with the four-way state switch
at L5069-L5092; InitWalRecovery reading CheckPointLoc and RedoStartLSN as two SEPARATE fields
(xlogrecovery.c L797/L799) and writing DB_IN_CRASH_RECOVERY (L949) before replaying anything;
`if (RedoStartLSN < CheckPointLoc)` backing up to re-read the record AT the redo point (L1670-L1690),
and that only a shutdown checkpoint has redo == record; that `redo starts at` prints ReadRecPtr AFTER
the first ReadRecord, and `redo done at` is the START LSN of the last GOOD record while the
`invalid record length` line names the LSN after it; the apply loop's do-while (L1710-L1799), its
three exits and the deliberately unlocked recoveryPauseState read; **ApplyWalRecord's EIGHT steps in
fixed order (L1874): xid advance L1888, TLI check, replayEndRecPtr publish L1938, xlogrecovery_redo
L1954, rm_redo L1957, verifyBackupPageConsistency L1965, lastReplayedEndRecPtr L1976,
CheckRecoveryConsistency L2017** -- and that step 8 returns immediately in crash recovery because
minRecoveryPoint is invalid (L2152), so there is no partial consistency and nothing to resume from;
**XLogReadBufferForRedoExtended (xlogutils.c L376) in full: lsn = record->EndRecPtr (L381), the two
WILL_INIT/RBM_ZERO PANIC gates in both directions, the XLogRecBlockImageApply branch (L410) ->
RestoreBlockImage -> BLK_RESTORED (L444), the `lsn <= PageGetLSN(page)` test (L458) -> BLK_DONE /
BLK_NEEDS_REDO, and BLK_NOTFOUND (L464) feeding log_invalid_page (L105) / XLogCheckInvalidPages
(L248)**; generic_redo (generic_xlog.c L479-L525) as the minimal consumer, where BLK_RESTORED and
BLK_DONE are both handled by DOING NOTHING; that `include_image = needs_backup || XLR_CHECK_CONSISTENCY`
(xloginsert.c L634) while BKPIMAGE_APPLY is set only `if (needs_backup)` (L708), which is the whole
difference between restore and compare; verifyBackupPageConsistency's skip list, its own
`PageGetLSN > EndRecPtr` guard (L2492) and the FATAL at L2524; that only **9 distinct rm_mask
callbacks cover 10 of 22 rmgrs** (heap_mask serves Heap and Heap2) and the other twelve compare raw;
and ValidXLogRecordHeader's test ORDER (xlogreader.c L1142): length, rmgr id, **prev-link (L1170/
L1186) BEFORE the CRC (L1224)**.

MEASUREMENTS THAT CLOSED EXACTLY, so they can be cited rather than redone: **986,485 records /
94,758,576 bytes replayed in 0.40 s, accounted to ZERO bytes** -- 94,059,507 record bytes + 421,357
MAXALIGN padding + 277,712 page headers (11,563 short + 5 long) = the LSN span exactly; **2,466,212
records/s and 225.9 MB/s with 0.38 s of CPU inside 0.40 s elapsed**, i.e. single-threaded and
CPU-bound on a resident working set, reproduced at 2.68M and 2.62M records/s on two other streams;
**1,049,091 block references over 7,869 distinct blocks against 7,877 buffers written by the
end-of-recovery checkpoint** (within 8); only **30 of 1,049,091 references carried an image** in a
bulk load because 6,350 are `+INIT` references on pages the WAL initializes; the redo-to-checkpoint
gap at **56 bytes** quiesced, twice, matching lesson 24; **E2's designed split: 1,400 block
references = 400 BLK_RESTORED / 600 BLK_DONE / 400 BLK_NEEDS_REDO, and 400 of the 600 skips were
decided by EQUALITY (lsn == PageGetLSN), not by strict less-than** -- so `<` instead of `<=` would
redundantly re-apply 29% of the block work in that one experiment; **wal_consistency_checking at
45.9x the WAL (3,878,863 -> 177,877,411 bytes for IDENTICAL statements) and 7.7x the redo time
(15 ms -> 116 ms), i.e. 2.5 us per masked comparison**, with 40,165 images present and NOT applied
against 30 applied; and **E4: an interrupted recovery restarted at the byte-identical
`redo starts at 0/25BC2AB8`** with pg_control reading `in crash recovery` / minRecoveryPoint `0/0`,
replaying all 3,404,785 records again in 1.30 s for correct final data.

THE SURPRISE WORTH REPEATING: **a zeroed WAL tail destroys committed data silently and the cluster
reports a clean start.** 12.7 MB of zeros written from the flush LSN produced
`invalid record length ... expected at least 24, got 0`, redo stopped at the previous record,
**20,000 committed rows were gone**, and the next log line was
`database system is ready to accept connections`. Nothing says recovery stopped short of your last
commit, because nothing knows where it was. Second variant, a mechanism finding: **4,096 bytes of
random garbage never reached the CRC** -- it failed on `record with incorrect prev-link`, a 64-bit
back-link being a far cheaper filter than a checksum over the payload.

LEFT OPEN, with homes: (1) **BLK_NOTFOUND / XLogCheckInvalidPages** -- see the open items above.
(2) **redo past the resident working set** -- every rate here is a page-cache number. (3) **the sync
phase is still unmeasurable here** (fsync 25-35 us, lesson 23), so "the sync phase is where
checkpoints hurt" remains received wisdom in this log. (4) **the per-tablespace write ORDER** is not
observable from userspace; the slice arithmetic is exercised and its inputs are exact, which is all
lesson 25 claimed.

Throwaway objects left by this run: NONE -- all eleven pg25_* tables and tablespace pg25_ts2 are
dropped, `pg_tables where tablename like 'pg25%'` is empty, pg_tablespace is back to 2 rows.
**THE pgNN_* PREFIX CONVENTION HELD for the third run running.** `wal_keep_size` was ALTER SYSTEM
RESET and re-verified at `0 / default`. **NOTE: E5 deliberately left the tail of WAL segment ...03E
corrupted** -- harmless, recovery truncated there and the cluster is consistent, but a later run
inspecting old WAL should not be surprised. Harness scripts live in /var/tmp/pglab.

-->

## Completed Subjects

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
