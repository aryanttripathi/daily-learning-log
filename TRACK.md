<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 19
resume-at: 20
paused-tracks: none
run-playbook: tracks/postgresql-run-playbook.md (container, tooling and measurement traps; created
  2026-12-06 out of the "Notes For The Next Run" section, which had grown to 214 lines. READ IT
  BEFORE MEASURING AND UPDATE IT IN THE SAME PUSH WHEN YOU LEARN SOMETHING ABOUT THE ENVIRONMENT.)
source-pin: Ubuntu source package postgresql-16 16.15-0ubuntu0.24.04.1, re-fetched and
  BLOB-VERIFIED per file on 2026-12-06 by the lesson 19 run. Lessons 07-19 all read this same
  release, which is also the build the pre-installed cluster runs. Cumulative byte-verified-equal
  to upstream REL_16_15 = 7d3e000c5961a544302072058a1184e9a588837b -- lesson 19 added NINE files
  across FIVE listings (access/heap, access/nbtree, access/index, commands, include/commands) plus
  three re-confirmed from the include/access listing, all passing first time: vacuumlazy.c
  9fa88960, vacuum.c 3185062b, vacuum.h 39fbd5f1, nbtree.c 6c5b5c69, nbtree/README 52e646c7,
  indexam.c 715e91e2, genam.h 7188d428, pruneheap.c 95c3128a, heapam_xlog.h db65621c,
  htup_details.h e01f4f35. Earlier runs also verified: heapam.c b2516535, varsup.c 334adac0,
  transam.c 7629904b, clog.c 4a431d58, autovacuum.c 246ac2be, transam.h f5af6d30, heapam.h edf8ec69,
  buffer/README 011af7af, multixact.c 0778a7c9, multixact.h 246f757f, README.tuplock 16f7d78b,
  heapam_visibility.c a7160013, slru.c 71ac70fb, slru.h a8a424d9, subtrans.c 62bb6101, subtrans.h
  46a473c7, combocid.c 0e94bc93, combocid.h 2b496ee6, xact.c 91dbfcc0, proc.h e16ab4a2, procarray.c
  c81c32d0, transam/README 6de23787, page/README e30d7ac5, bufpage.c 9a302ddc, xloginsert.c
  258cbd70, xlog.c d9a2ce5e, xlog.h 287b8af4, bufmgr.h 166524c5, buf_internals.h 98cd2499.
  Lesson 15 proved the strong variant (fetch a whole file from upstream and hash the fetched bytes)
  on numeric.c fde1fd50. NOT blob-verified: include/catalog/index.h (lesson 19 read itemptr_encode
  from it locally and said so in its Sources table rather than inventing a permalink).
  bufmgr.c is STILL the ONE file read so far that Debian patches: local 3a8e7f56 / 168,391 vs
  upstream 9c8ff00f / 168,389, line numbers argued from its single hunk @@ -4923,8 +4923,8 @@
  being line-count preserving and 166 lines past MarkBufferDirtyHint.
  RE-VERIFY THE PATCH SERIES AT EACH PART BOUNDARY: as of 2026-12-06 there are STILL 14 patches in
  debian/patches/series, unchanged since 2026-11-28, and they touch 23 files, NONE of them lesson
  19's. **THE PART V BOUNDARY RE-VERIFICATION IS DUE AT LESSON 21 AND IS STILL OUTSTANDING** --
  lesson 18 did Part IV, lesson 19 only re-confirmed the count and the file list. Extract the
  series file list with '^\+\+\+ ' and strip ANY single-letter prefix -- '^+++ b/' silently misses
  pgstat-report-conflicts-immediately.patch, which uses i/ and w/ prefixes.
  WARNING FOR THE deb-src STEP: the usual `sed 's/^Types: deb$/Types: deb deb-src/'` guarded by
  `grep -q deb-src` DOES NOTHING, because the stanza comment in ubuntu.sources contains the string
  "deb-src" and the guard passes. Edit lines 32 and 40 by number -- confirmed again 2026-12-06,
  still exactly lines 32/40. TRUST BLOB SHAs, NOT REMEMBERED LINE COUNTS (lesson 14 recorded
  subtrans.c as 391 lines; it is 374 at this commit, though its blob SHA was right)
previous-track: JanusGraph, 28 lessons 2026-10-30 .. 2026-11-26, capstone 2026-11-27; PR-candidate
  registers live on at tracks/janusgraph-registers.md (1-64, FROZEN) and
  tracks/janusgraph-registers-2.md (65-83, next free 84) and are NOT part of this track
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 19 shipped 2026-12-06 and CLOSED PART III; the next run takes lesson 20, Serializable Snapshot Isolation — the whole of Part IV on its own.**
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

**THE NOTE BLOCK POLICY CHANGED ON 2026-12-06 AND BOTH OPTIONS WERE TAKEN.** Lesson 18's note asked
lesson 19 to choose between (a) keeping two AS TAUGHT notes instead of three and (b) capping a note
at ~6 KB. Doing only one would not have closed the arithmetic, so this run did both: lessons **16
and 17 were archived together** (TRACK-ARCHIVE.md, row `PG 16 – 17`), the block now holds **two**
notes, and lesson 19's own note below is **~5 KB, written as an index into the entry rather than a
restatement of it**. Result: `TRACK.md` went 68,296 → ~48,000 bytes. **KEEP IT THERE.** The rule for
every future run: rotate the oldest note, keep two, and cap your own at ~6 KB. Measurements belong
in the entry, which is permanent and indexed; this file is operational only. Keep this section at
~105 lines and cut it when it passes ~115.

**The next item is lesson 20 — Serializable Snapshot Isolation: SIREAD locks, the dangerous-structure
test, and false positives.** It is the first unchecked item and nothing was skipped: lessons 01-10
shipped 2026-10-20 to 2026-10-29, the track was paused 29 days, then 11 on 2026-11-28 through 19 on
2026-12-06, one per day. All nineteen are indexed in the root [`README.md`](README.md). **Lesson 19
closed Part III. Lesson 20 is the whole of Part IV on its own and is a clean break** — it reads
`storage/lmgr/README-SSI` and `predicate.c`, neither of which this track has opened.

**Lesson 20's starting position — two gifts, two debts.**

- **GIFT 1: lesson 19 established the TID-recycling interlock from both sides**, which SSI needs:
  `nbtree/README` L166-L202 requires a cleanup lock on EVERY leaf page during `btbulkdelete`
  precisely because an index scan may hold a leaf pin over heap TIDs it has not yet visited, and
  that is what forces the heap's second pass to wait. SSI's predicate locks are held against pages
  and tuples, so what VACUUM may recycle bounds `SIREAD` granularity promotion. Start there.
- **GIFT 2:** the harness is cheaper than it has been all track. **Lesson 19 needed NO config change
  and NO restart** — stock `autovacuum_freeze_max_age`, stock `vacuum_failsafe_age`, 64 MB
  `maintenance_work_mem`, and `with (autovacuum_enabled=off, fillfactor=100)` on every table was
  enough to keep seven experiments deterministic. `VACUUM (VERBOSE, PARALLEL 0, TRUNCATE OFF,
  INDEX_CLEANUP OFF|ON, DISABLE_PAGE_SKIPPING ON)` is a complete control panel; use it before
  touching `postgresql.conf`. For SSI, `SET default_transaction_isolation = 'serializable'` plus
  multi-session holders is the same shape — see trap (1b) for the holder pattern.
- **DEBT 1 IS CLOSED BY ABANDONMENT, IN WRITING, AS LESSON 18 REQUIRED.** The persisted `0x03`
  `SUB_COMMITTED` CLOG state (carried from lesson 13, six lessons) **will not be constructed and
  should not be attempted again.** Reason: it requires killing a backend inside the window between
  phase 1 and phase 2 of `transam/README` L352-L368 while 32,768 subxids straddle a CLOG page
  boundary — a race with no hook to stop on without a debugger, and `postgresql-16-dbgsym` is not in
  the Ubuntu 24.04 archive (recorded in the PG 09 note). The state is already understood from the
  source; observing it on disk would add a photograph, not a fact. **If it is ever wanted, lesson 25
  (crash recovery) is the only lesson with a legitimate reason to kill a backend mid-commit and
  should take it incidentally or not at all.** Do not re-open it as a standalone exercise.
- **DEBT 2, new from lesson 19:** the parallel vacuum path (`vacuumparallel.c`,
  `parallel_vacuum_bulkdel_all_indexes`, `parallel_vacuum_get_dead_items`) was read only at its call
  sites and never run — every measurement used `PARALLEL 0`. The specific open question is one hour
  of work: does `pg_stat_progress_vacuum.max_dead_tuples` still report the leader's `max_items` when
  `dead_items` lives in DSM? Give it to whichever later lesson touches shared memory again.
- **DEBT 3:** `FRM_RETURN_IS_MULTI` (lesson 17) still unobserved after three lessons. **Declare it
  abandoned too if lesson 20 does not want it.**

**Do not re-teach (lesson 19 took these in full, with measurements):** why the second heap pass
exists (TID recycling, not space); `lp_flags` 1 → 3 → 0 and that a tombstone is 4 bytes with
`lp_len = 0`; that `VERBOSE`'s `tuples: N removed` is a pass-1 number and can read 0 while a hundred
thousand tombstones are discharged; `VacDeadItems`'s 8-byte header and 6 bytes per TID,
`MAXDEADITEMS` and all four of its clamps; that `max_dead_tuples` reports `max_items` verbatim; that
`rounds = ceil(ndead / max_items)` is exact and each extra round costs exactly one full physical
index scan (1,378 buffer accesses against a 1,374-page btree, three times) with WAL flat;
`vac_tid_reaped`'s bound-test-then-bsearch; the `IndexVacuumInfo` / `IndexBulkDeleteResult` contract
and which four of seven fields reset per round; the 2% bypass cliff measured at 19 vs 20 pages of
1,000; the four ways pass 2 does not happen; `PRUNE = 55 + 2N` and `HEAP2 VACUUM = 48 + 2N` bytes;
and that `should_attempt_truncation` computes `possibly_freeable` from **scanned** pages only, so an
effective visibility map makes the `rel_pages/16` filter pass everything. **The one-pass (no-index)
strategy is also fully taught.**

**Who inherits what.** Lesson 21: the patch-series re-verification at the Part V boundary — **IT IS
DUE AT LESSON 21 AND LESSON 19 DID NOT DO IT** (lesson 19 only confirmed the series is still 14
patches and touches none of its own files). Lesson 24: `GetRedoRecPtr()`, `DELAY_CHKPT_START`, and
the FPI-volume question, now sharpened twice — lesson 19 measured a 4,935-byte btree `VACUUM` record
against a 50-byte heap one for the same page's work, the difference being only the checkpoint
position. Lesson 26: the hot-standby halves of both subtransaction paths (`KnownAssignedXids`,
`lastOverflowedXid` at procarray.c L1365-L1366 / L1573-L1574, the `takenDuringRecovery` branch of
`XidInMVCCSnapshot` L2345-L2378, `XLOG_XACT_ASSIGNMENT` at xact.c L740-L773) plus
`xl_heap_freeze_page.snapshotConflictHorizon` / `isCatalogRel` and the
`visibility_cutoff_xid`-vs-`OldestXmin` choice at vacuumlazy.c L1832-L1848. Lessons 28-30: nbtree's
`LP_DEAD` index hint, `kill_prior_tuple`, the cycle-ID backtrack at nbtree.c L1188-L1193, and page
recycling (`pages_free` read 0 after 1,370 pages were deleted — recycle safety needs a later
VACUUM). Lessons 31-32: arXiv:2608.06043 (window-function co-evaluation), still unspent.
**THE MISSING-COUNTER CONTRIBUTION IS NOW ELEVEN INSTANCES DEEP AND IS OVERDUE — WRITE IT BEFORE
LESSON 21.** Lesson 19 added the strongest OPERATIONAL instance: **nothing anywhere counts pass-2
page visits or pass-2 WAL bytes.** The only report is the `DEBUG2` line at vacuumlazy.c L2477, which
no production cluster enables, so "how much of this VACUUM was the second heap pass" is
unanswerable. Previous ten: 09 GetVictimBuffer retries, 10 skipped cleanup locks, 11 wasted
DeadLockChecks, 12 multixact expansion, 13 declined group clog update, 14 GetSnapshotDataReuse hits,
15 declined hint bits, 16 subxid overflow, 17 mXactCache hit rate, 18 discarded freeze plans.

**EVERYTHING ABOUT THE ENVIRONMENT AND THE TOOLING NOW LIVES IN
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) — READ IT BEFORE MEASURING
ANYTHING.** That file was created on 2026-12-06 by this run, out of this section, because the
cluster facts, the blob-SHA provenance method, the big-file recovery path, the `WebFetch` behaviour,
the Mermaid rules and the **twenty cumulative measurement traps** are properties of the container
and the tools, not of the syllabus, and they were what made this section 214 lines long. **This
section is now about the TRACK only; put tooling discoveries in the playbook and lesson findings in
the entry.** Every run must update the playbook when it learns something about the environment.

**Daily Diff procedure.** `/{today}/` is NOT live at 09:00 IST — `2026-12-05` returned
`client_error` again. Go to `/archive/` FIRST (cheapest probe, lists dates with story counts), then
**probe today's dated URL anyway** because the archive page may be a stored copy. Take the maximum
fetchable UNCOVERED edition and **NEVER record an edition as "did not publish"** — record it as "not
yet published at fire time" and leave it uncovered. **Editions covered: 11-08 through 12-04
inclusive, NO GAPS. Next run takes 12-05 if it has published, else 12-06.** Unspent single items:
two from 11-06, two from 11-18, five from 12-02 (brooker, kcsrk, unum/usearch, anthropic, zalando,
dashbit), five from 12-04 (arXiv:2608.06043 window functions — CLOSEST TO THIS TRACK, databricks
admission control, uber failover validation, radix63 bounded-buffer OOM, oldnewthing POSIX delete),
and five from 12-03 (brooker on correctness, datadog PG Proxy, pinecone Postgres→FoundationDB,
OpenIVM, Go GOMEMLIMIT physical memory).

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

- [ ] 20 — Serializable Snapshot Isolation: SIREAD locks, the dangerous-structure test, and false positives

### Part V — WAL, recovery, and replication (`access/transam`, `replication`)

- [ ] 21 — The WAL record: `XLogRecord`, block references, and the resource manager table
- [ ] 22 — `XLogInsert`: WAL insertion locks, registered buffers, and full-page images
- [ ] 23 — Commit: `XLogFlush`, `synchronous_commit` levels, and group commit
- [ ] 24 — Checkpoints: the checkpointer's spread writes and the REDO pointer
- [ ] 25 — Crash recovery: the redo loop and the per-page LSN comparison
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
- [ ] 34 — Parallel query: parallel safety, the Gather node, and shared tuple queues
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

-- LESSON 18 (2026-12-05) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-05-postgres-freezing-wraparound/README.md (single README, 52.7 KB, not
split -- the frozen bit, the two cutoffs, the WAL record and the cluster ladder are one vertical
slice, and the cost argument only lands once the byte formula and the FPI branch are both in view).
Daily Diff 14.0 KB (large because the 2026-12-04 edition had 68 stories and the previous run's
record needed correcting). Two Mermaid diagrams: the cutoffs-to-trackers decision flow across the
three scopes (cutoffs / tuple / page), and the relfrozenxid -> datfrozenxid -> oldestXid -> four
limits ladder with the failsafe hanging off it. FOUR sections and four Hands-On, decided BEFORE
writing, and that is what finally brought an entry back near the target. Read the operational detail at
the top of this file first; this block is the index to it.

SOURCE PROVENANCE: `apt-get source postgresql-16` 16.15-0ubuntu0.24.04.1, twelfth run in a row,
same build the cluster runs. Series STILL 14, unchanged since 2026-11-28, and touches NONE of this
lesson's files. THIS WAS THE PART IV BOUNDARY RE-VERIFICATION; the next is due at Part V (lesson
21). THIRTEEN files byte-verified equal to upstream REL_16_15 =
7d3e000c5961a544302072058a1184e9a588837b across SEVEN directory listings (backend/commands,
backend/access/heap, backend/access/transam, backend/postmaster, include/access, include/commands,
backend/storage/buffer): vacuum.c 3185062b (2649 lines), heapam.c b2516535 (10793),
vacuumlazy.c 9fa88960 (3473), varsup.c 334adac0 (678), transam.c 7629904b (405),
clog.c 4a431d58 (1028), autovacuum.c 246ac2be (3553), transam.h f5af6d30 (375),
heapam_xlog.h db65621c (420), htup_details.h e01f4f35 (811), vacuum.h 39fbd5f1 (386),
heapam.h edf8ec69 (14,115 bytes), buffer/README 011af7af (276). THE ENTRY'S SOURCES TABLE HAS THE
EXACT LINE RANGES READ FOR EACH FILE; they are not duplicated here.

*** EVERY NUMBER IS MEASURED except the xidWarnLimit/xidStopLimit/xidWrapLimit row, which is
labelled as derived from the varsup.c formulas and says so in the entry. *** PostgreSQL 16.15
(Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, Linux 6.18, ext4, 2 vCPU / 8 GB RAM. block_size 8192,
shared_buffers 128 MB, data_checksums off, wal_log_hints off. Sections 1 and 3 at stock
autovacuum_freeze_max_age 200000000; section 2's three-age table and all of section 4 at
autovacuum_freeze_max_age 100000, autovacuum_multixact_freeze_max_age 10000, autovacuum off,
log_autovacuum_min_duration 0 (requires a RESTART -- it is PGC_POSTMASTER). pageinspect +
pg_walinspect + pg_visibility. Eight experiments.

AS TAUGHT, section by section:
(1) WHAT FROZEN IS: four reserved xid values; TransactionIdPrecedes as a signed-32 subtraction and
    therefore a 2^31 window; HEAP_XMIN_FROZEN = 0x0300 as a sentinel honest hint-bit setting can
    never produce, GetXmin returning 2 while GetRawXmin returns the inserter; the buffer/README
    L68-L70 exception explained mechanically (0x0100 CACHES a pg_xact lookup, 0x0300 ASSERTS pg_xact
    need not exist); the xmin/xmax asymmetry.
(2) THE TWO CUTOFFS: heapam.c L6971 against heap_tuple_should_freeze L7966; the L1193-L1200 clamp
    making FreezeLimit <= OldestXmin always; the six VacuumCutoffs fields with both clamps measured;
    the FOUR page trackers and the L1797 three-way disjunct choosing between two pairs.
(3) THE WAL RECORD: verify-then-mutate-then-log, the pg_xact checks deliberately ignoring hint bits
    because this is the last moment the xid is readable, heap_log_freeze_plan's deduplication, the
    exact byte formula, the FPI branch with the HeapPageFreeze L145-L147 policy comment.
(4) THE LADDER: relfrozenxid -> datfrozenxid (pg_class seqscan, ExclusiveLock, in-place write) ->
    oldestXid -> four limits, TruncateCLOG at segment granularity, and the three overrides.

MEASUREMENTS THAT REPRODUCED:
 - E1 THE BEST ONE FOR UNDERSTANDING, and it is three readings of one page: t_xmin 743 UNCHANGED
   throughout; t_infomask 0x0802 -> 0x0902 (plain VACUUM adds HEAP_XMIN_COMMITTED only) -> 0x0B02
   (VACUUM FREEZE adds HEAP_XMIN_INVALID, completing 0x0300); VM f/f -> t/f -> t/t; relfrozenxid
   742 -> 743 -> 744. The 743 is the no-freeze tracker (oldest xmin ON THE PAGE); the 744 is
   OldestXmin, which VERBOSE prints as `removable cutoff`. VACUUM FREEZE logged `aggressively
   vacuuming` because vacuum.c L388-L394 zeroes freeze_table_age too.
 - E2 THE HEADLINE LAW: one unchanged plain VACUUM, three ages, three behaviours -- age 2 (no
   freeze, +1), age 60,004 (NOT aggressive but freeze_required fires: 19/19 pages, 2,000 tuples,
   +60,004), age 110,007 (`aggressively vacuuming`: 187/187 pages, 20,000 tuples, +110,007). When
   a page freezes, relfrozenxid lands on OldestXmin; when it does not, on the oldest unfrozen xid.
   `new relfrozenxid: N, which is K XIDs ahead` with K == the age going in is the fingerprint of a
   fully frozen table. This is lesson 17's multixact law with OldestXmin for OldestMxact -- the
   prediction HELD. The one thing that does NOT carry over: there is no xid equivalent of lesson
   17's single-locker pin, because OldestXmin is a snapshot horizon that holds the whole relation
   back uniformly rather than pinning one value behind an advanced cutoff.
 - E3 THE EXACT FORMULA, seven points, no FPI: 53 + 12*nplans + 2*ntuples. (1,1)=67, (1,10)=85,
   (1,50)=165, (1,81)=227, (1,100)=265, (1,226)=517, (2,80)=237; main_data_length = 7 in all seven
   = SizeOfHeapFreezePage from outside. **The 81-tuple run was a PREDICTION of lesson 15's 227 and
   came back 227.** With an FPI: 3,882 / fpi 3,824 / hole 4,368 at 50 tuples, 8,218 / 8,160 / hole
   32 at 226 -- plan arrays omitted per the L7325-L7331 comment.
 - E4 THE FPI COUPLING, lesson 15's open question closed: two IDENTICAL tables, 300 rows each
   updated, plain VACUUM, stock GUCs. `INSERT; UPDATE; CHECKPOINT; VACUUM` froze 1 page / 21
   tuples; `CHECKPOINT; INSERT; UPDATE; VACUUM` froze 0 / 0. Only the CHECKPOINT position differs.
 - E5 THE COST: 187 pages frozen = 375 records, 188 FPIs, 1,554,801 bytes = 8,315 bytes/page.
 - E6 TRUNCATION: 2,220,788 xids burned -> pg_xact {0000 262144, 0001 262144, 0002 24576}; after
   VACUUM (FREEZE) of every database, only {0002 32768} -- 548,864 bytes unlinked in one step.
   32,768 xids/page, 1,048,576/segment, truncation at SEGMENT granularity.
 - E7 THE ONE AN OPERATOR NEEDS: with `autovacuum` reading `off` for the whole run, 29,238
   automatic vacuums were logged and ALL 29,238 were anti-wraparound, across 233 worker PIDs:
   28,158 in postgres, 540 in template1, 540 in TEMPLATE0 (datallowconn = false, never connected
   to by psql, datfrozenxid tracked the others exactly), and 444 on tables carrying
   reloptions {autovacuum_enabled=off}. Three independent overrides, all measured.
 - E8 THE FAILSAFE: SET vacuum_failsafe_age = 0 with autovacuum_freeze_max_age 100000 puts the
   floor at 105,000; at age 110,004 the WARNING fires `after 0 index scans` (the L497 precheck),
   5,000 dead item identifiers are left on 187 pages with live index entries, 0 FPIs, and
   relfrozenxid still advances the full 110,004. It skips index vacuuming, index cleanup, heap
   truncation, the BAS_VACUUM ring and cost delays -- NEVER freezing.

STILL OPEN AFTER LESSON 18:
(1) *** THE CONTRIBUTION CANDIDATE IS NOW RIPE AND IS OVERDUE -- WRITE IT BEFORE LESSON 21. *** The
    missing-counter tally is TEN instances of one shape -- a cheap correct optimisation whose
    failure is invisible in production: 09 GetVictimBuffer retries, 10 skipped cleanup locks,
    11 wasted DeadLockChecks, 12 multixact expansion, 13 declined group clog update,
    14 GetSnapshotDataReuse hits, 15 declined hint bits, 16 subxid overflow, 17 mXactCache hit rate
    and eviction, and NOW 18 -- **there is no counter anywhere for a page whose freeze plans were
    PREPARED AND DISCARDED at vacuumlazy.c L1861.** VERBOSE reports pages frozen; nothing reports
    pages that were one disjunct away from being frozen, which is exactly the number needed to tell
    whether the opportunistic FPI path is firing on a given workload. The subxid case remains the
    strongest single example (procarray.c L312-L347's instrumentation already exists behind
    #ifdef XIDCACHE_DEBUG, which no distribution ships); the discarded-freeze-plan case is the
    strongest OPERATIONAL one because the alternative diagnostic is reading WAL.
(2) THE WARN AND STOP RUNGS WERE NOT REACHED. They are 2.1 billion xids away. At ~300 ms per
    100,000 xids the burner would need ~1.8 hours of wall clock to get there, which is feasible in
    principle but not in a one-run budget. The specific untested question worth the time: is the
    3,000,000-xid reserve above xidStopLimit actually enough for a rescue VACUUM on a large
    database, given that the docs now say single-user mode is unnecessary?
(3) THE SECOND HEAP PASS was never measured, only inferred from the failsafe's omission of it.
    -> LESSON 19 (next), along with VacDeadItems sizing and the forced-second-index-scan case.
(4) xl_heap_freeze_page.snapshotConflictHorizon and isCatalogRel were read but never exercised.
    The visibility_cutoff_xid-vs-OldestXmin choice at vacuumlazy.c L1832-L1848 needs a standby to
    observe -> LESSON 26.
(5) FRM_RETURN_IS_MULTI still not observed (lesson 17 item 3). Lesson 18 did not reach it either.
(6) Carried from lesson 13, now FIVE lessons old: a persisted 0x03 SUB_COMMITTED on disk. Lesson 19
    should either do it or declare it abandoned in writing.
(7) Carried from lesson 17, all unchanged: the concurrency shape of the two multixact SLRU locks
    (N backends, N = 1..32); the released-savepoint question; PL/pgSQL EXCEPTION blocks as a
    quadratic multixact generator; the "members" limit exceeded path.
(8) Carried from lessons 11, 12, 14 and 15 and unchanged: see lesson 17's note, items (9)-(11),
    plus initdb --data-checksums / torn-page DETECTION, which has never been exercised.

Throwaway tables left by this run, all in the default database: pg18_e1, pg18_fpi_a, pg18_fpi_b,
pg18_w, pg18_w2, pg18_n1, pg18_n10, pg18_n50, pg18_n100, pg18_n226, pg18_81, pg18_2p, pg18_old,
pg18_mid, pg18_flush. **THE CLUSTER WAS LEFT WITH autovacuum_freeze_max_age = 100000 AND
autovacuum = off APPENDED TO postgresql.conf** -- harmless in an ephemeral container, but if a run
ever reuses a persistent cluster, strip those lines first. Harness scripts live in /var/tmp/pglab
(NOT the scratchpad -- the postgres user cannot read it). Lesson 19 should use pg19_*.

-- LESSON 19 (2026-12-06) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-06-postgres-vacuum-two-passes/README.md (single README, 60.5 KB, not
split -- the ordering constraint, the TID store, the AM contract and the four bypasses are one
argument and the first section's correctness claim is what every later section rests on).
Daily Diff 13.8 KB (ParadeDB filter-aware vector search; 2026-12-03 edition, 58 stories -- the one
gap in this log's coverage, taken because 2026-12-05 was not live at fire time). Three Mermaid
diagrams: the pass-1/gate/index/pass-2 state machine with the forced-round loop, the
dead_items_max_items clamp chain with the flat allocation, and the ParadeDB filter-first query path
in the digest. **THIS NOTE IS DELIBERATELY SHORT. The entry is the record; this is the index to it,
and the operational detail is in tracks/postgresql-run-playbook.md.**

SOURCE PROVENANCE: nine files, five listings, all first try -- see the source-pin at the top of
this file for the SHAs and the entry's Sources table for the exact line ranges and permalinks.
Series still 14 patches, touching none of this lesson's files. THE PART V BOUNDARY CHECK IS STILL
DUE AT LESSON 21.

EVERY NUMBER IN THE ENTRY IS MEASURED. No derived or estimated figures at all this time, which is a
first for this track. PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, Linux 6.18, ext4,
2 vCPU / 8 GB. block_size 8192, shared_buffers 128 MB, maintenance_work_mem 64 MB, data_checksums
off, wal_log_hints off, STOCK autovacuum_freeze_max_age and vacuum_failsafe_age. **NO CONFIG CHANGE
AND NO RESTART WAS NEEDED** -- a first since lesson 13, achieved with per-table
`with (autovacuum_enabled=off, fillfactor=100)` plus VACUUM's own options. pageinspect +
pg_walinspect + pg_visibility. Seven experiments, which is TWO TOO MANY for a 50-54 KB entry.

AS TAUGHT, four sections (the entry has the detail; this is only the shape): (1) two passes as one
state machine -- the TID-recycling argument, six frames of call chain, lazy_vacuum_heap_page's five
steps, the "No more, no less" assertion at L2469, pass 2's plain exclusive lock vs pass 1's cleanup
lock, and the WAL LSN order as proof. (2) the dead-TID store -- the 8+6N layout, MAXDEADITEMS and
all four clamps, max_items as a function of the TABLE, the 291-slot headroom check at L911, the
round arithmetic, vac_tid_reaped. (3) index bulk deletion -- four-frame dispatch to ambulkdelete,
IndexVacuumInfo and IndexBulkDeleteResult field by field and which four of seven reset per round,
nbtree/README's cleanup-lock-on-every-leaf-page as the other half of the same interlock, the cycle
ID, bulkdelete vs cleanup as separate switches. (4) the four bypasses and truncation.

MEASUREMENTS THAT REPRODUCED (all seven in the entry with full tables):
 - E1 THE BEST ONE FOR UNDERSTANDING, three readings of one page: lp_flags 81/0/0 -> 61/20/0 ->
   61/0/20, all 20 tombstones with lp_len 0, VM f/f -> f/f -> t/t. And the trap that teaches most:
   the second VACUUM reported `tuples: 0 removed` while removing 100 dead item identifiers.
 - E2 THE HEADLINE LAW: 500,000 dead tuples, 6,173 heap pages, 1,374-page pkey. index scans = 3,2,1,1
   at maintenance_work_mem 1/2/4/16 MB, matching ceil(ndead/MAXDEADITEMS) EXACTLY at all four
   points. Buffer deltas 30,881 / 29,503 / 28,125 / 28,125 -> **1,378 per extra round, twice,
   against a 1,374-page index**. WAL flat: 22,627 vs 22,625 records, 4,293,481 vs 4,293,381 bytes.
   Extra rounds are read amplification, NOT write amplification.
 - E3 BOTH SIZING BRANCHES, read live from pg_stat_progress_vacuum: max_dead_tuples = 174,761 on a
   6,173-page table (= MAXDEADITEMS(1MB)) and 29,100 on a 100-page table (= 100*291, the clamp).
 - E5 THE EXACT FORMULAE, four points each, no FPI on the heap records:
   PRUNE = 55 + 2N (57/75/155/217 at N=1/10/50/81, main_data 9) and
   HEAP2 VACUUM = 48 + 2N (50/68/148/210, main_data 2 = SizeOfHeapVacuum).
   The Btree VACUUM record in between carried an FPI: 4,935 bytes to delete ONE index entry.
 - E4 THE BYPASS CLIFF: 19 pages of 1,000 (1.90%) bypassed; 20 (2.00%) did not. Strict `<`.
 - E6 TRUNCATION, AND THE ONLY GENUINE SURPRISE OF THE RUN: with DISABLE_PAGE_SKIPPING the
   rel_pages/16 threshold is exact (9 freeable -> no truncation, 10 -> truncated 160 to 150).
   WITHOUT it, k=9 truncated anyway, because `continue` in the skip path at L877 means
   nonempty_pages only ever counts SCANNED pages -- so possibly_freeable came out as 160-0 and the
   heuristic waved it through. The field comment at L196 says "last nonempty page + 1" and is
   wrong in the skipping case. Correctness comes from count_nondeletable_pages under
   AccessExclusiveLock, not from the heuristic. **This is the contribution-grade finding of the
   lesson if a documentation or comment fix is ever wanted.**
 - E7 PASS 2 SCOPE: 20 of 1,000 heap pages visited, via the DEBUG2 line at L2477 -- which is the
   ONLY report of pass 2 that exists anywhere.

STILL OPEN AFTER LESSON 19:
(1) *** THE MISSING-COUNTER CONTRIBUTION IS ELEVEN INSTANCES DEEP AND OVERDUE -- WRITE IT BEFORE
    LESSON 21. *** Lesson 19's instance is the strongest operational one: no counter for pass-2 page
    visits or pass-2 WAL bytes anywhere. See the section above for the full tally.
(2) The parallel vacuum path was never run (DEBT 2 above). One hour of work.
(3) MAXDEADITEMS(MaxAllocSize) = 178,956,969 and the INT_MAX clamp were computed, never reached.
    Needs a table big enough for maintenance_work_mem > 1 GB to matter; probably not worth it.
(4) No non-nbtree index AM was exercised, so section 3 is nbtree's instance of the AM contract, not
    a survey. GIN's ambulkdelete would be the interesting second data point (pending posting lists).
(5) Carried from lesson 17 and unchanged: FRM_RETURN_IS_MULTI; the two multixact SLRU locks under
    N backends; the released-savepoint question; EXCEPTION blocks as a quadratic multixact
    generator; the "members" limit exceeded path.
(6) Carried from lessons 11-15 and unchanged, plus initdb --data-checksums / torn-page DETECTION,
    which has never been exercised. See the archived notes indexed in TRACK-ARCHIVE.md.

Throwaway tables left by this run, all in the default database: pg19_e1, pg19_e2, pg19_e2c, pg19_e2d,
pg19_e2_2mb, pg19_e2_4mb, pg19_e2_16mb, pg19_small, pg19_small2, pg19_big, pg19_byp19, pg19_byp20,
pg19_tr9, pg19_tr10, pg19_trb9, pg19_trb10, pg19_wal, pg19_flush. **postgresql.conf WAS NOT
TOUCHED and the cluster was left stock** -- unlike lesson 18, which left autovacuum_freeze_max_age
and autovacuum=off appended. Harness scripts live in /var/tmp/pglab (NOT the scratchpad -- the
postgres user cannot read it). Lesson 20 should use pg20_*.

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
