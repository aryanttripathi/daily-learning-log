<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 20
resume-at: 21
paused-tracks: none
run-playbook: tracks/postgresql-run-playbook.md (container, tooling and measurement traps; created
  2026-12-06 out of the "Notes For The Next Run" section, which had grown to 214 lines. READ IT
  BEFORE MEASURING AND UPDATE IT IN THE SAME PUSH WHEN YOU LEARN SOMETHING ABOUT THE ENVIRONMENT.)
source-pin: Ubuntu source package postgresql-16 16.15-0ubuntu0.24.04.1, re-fetched and
  BLOB-VERIFIED per file on 2026-12-07 by the lesson 20 run. Lessons 07-20 all read this same
  release, which is also the build the pre-installed cluster runs. Cumulative byte-verified-equal
  to upstream REL_16_15 = 7d3e000c5961a544302072058a1184e9a588837b -- lesson 19 added NINE files
  across FIVE listings (access/heap, access/nbtree, access/index, commands, include/commands) plus
  three re-confirmed from the include/access listing. Lesson 20 added ELEVEN files across FOUR
  listings (storage/lmgr, include/storage, access/nbtree, access/heap), all passing first time:
  README-SSI 50d2ecca, predicate.c 44c6a136, predicate_internals.h 93f84500, predicate.h cd48afa1,
  lwlock.h cab38447, lmgr/README 45de0fd2, lock.c ec8113bd, heapam_handler.c 5a17112c,
  nbtsearch.c b4d28313, nbtinsert.c d33f814a, plus heapam.c b2516535 re-confirmed. Lesson 19's:
  vacuumlazy.c 9fa88960, vacuum.c 3185062b, vacuum.h 39fbd5f1, nbtree.c 6c5b5c69, nbtree/README 52e646c7,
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
  THERE ARE NOW **TWO** DEBIAN-PATCHED FILES THIS TRACK HAS READ, NOT ONE. bufmgr.c: local
  3a8e7f56 / 168,391 vs upstream 9c8ff00f / 168,389, line numbers argued from its single hunk
  @@ -4923,8 +4923,8 @@ being line-count preserving and 166 lines past MarkBufferDirtyHint.
  **NEW 2026-12-07: utils/misc/guc_tables.c IS PATCHED TOO** -- local 2f6ac1f2 / 132,434 vs upstream
  5b047b2def7d225b06c4f5abb30209a134521b3e, by 50-per-version-dirs.patch. Lesson 20 cited its GUC
  definitions as a LOCAL read with no upstream permalink, and confirmed the default values from
  pg_settings (source = 'default') instead, which is stronger evidence. CHECK EVERY FILE, INCLUDING
  HEADERS AND GUC TABLES -- do not assume bufmgr.c is the only one.
  RE-VERIFY THE PATCH SERIES AT EACH PART BOUNDARY: as of 2026-12-07 there are STILL 14 patches in
  debian/patches/series, unchanged since 2026-11-28, and they touch 23 files, NONE of them lesson
  20's eleven. **THE PART V BOUNDARY RE-VERIFICATION IS DUE AT LESSON 21 AND IS STILL OUTSTANDING**
  -- lesson 18 did Part IV; lessons 19 and 20 only re-confirmed the count and the file list.
  Everything about HOW to do it, the deb-src line numbers, and the big-file recovery path now lives
  in tracks/postgresql-run-playbook.md. TRUST BLOB SHAs, NOT REMEMBERED LINE COUNTS (lesson 14
  recorded subtrans.c as 391 lines; it is 374 at this commit, though its blob SHA was right), and
  **ALWAYS HASH A RECOVERED BIG FILE BEFORE EDITING IT** -- lesson 20 doubled TRACK.md by joining
  both JSON elements and caught it only on the SHA.
previous-track: JanusGraph, 28 lessons 2026-10-30 .. 2026-11-26, capstone 2026-11-27; PR-candidate
  registers live on at tracks/janusgraph-registers.md (1-64, FROZEN) and
  tracks/janusgraph-registers-2.md (65-83, next free 84) and are NOT part of this track
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 20 shipped 2026-12-07 and CLOSED PART IV in a single lesson; the next run takes lesson 21, The WAL record — the first lesson of Part V.**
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

**NOTE BLOCK POLICY, unchanged since 2026-12-06 and honoured by this run:** rotate the oldest note,
keep **two**, and cap your own at **~6 KB, written as an index into the entry rather than a
restatement of it.** Lesson 18's note was archived today (TRACK-ARCHIVE.md, row `PG 18`) and this
file is ~40 KB, down from 49 KB. **KEEP IT THERE.** Measurements belong in the entry, which is
permanent and indexed; environment and tooling knowledge belongs in the playbook; this section is
about the TRACK only. Keep it at ~95 lines and cut it when it passes ~110.

**The next item is lesson 21 — The WAL record: `XLogRecord`, block references, and the resource
manager table.** It is the first unchecked item and nothing was skipped: lessons 01-10 shipped
2026-10-20 to 2026-10-29, the track was paused 29 days, then 11 on 2026-11-28 through **20 on
2026-12-07**, one per day. All twenty are indexed in the root [`README.md`](README.md).
**Lesson 20 closed Part IV on its own, as the syllabus intended. Lesson 21 opens Part V and is a
clean break** — it reads `access/transam/README` (which this track has opened before, for
subtransactions) plus `xlogrecord.h`, `xlogreader.c` and `rmgrlist.h`, none of which it has.

**Lesson 21's starting position — one gift, two debts, one overdue obligation.**

- **GIFT: lesson 20 established exactly where the SSI check sits inside commit.**
  `PreCommit_CheckForSerializationFailure` (predicate.c L4642) sets `prepareSeqNo` and
  `SXACT_FLAG_PREPARED` at L4712-L4713 and runs **before** the commit record is written. That is
  the first time this track has cared about the internal ordering of commit, and lessons 21-23 own
  the rest of it. Lesson 23 (`XLogFlush`, `synchronous_commit`, group commit) should state where
  the SSI check falls relative to the WAL insert and the flush.
- **GIFT 2: the harness has been cheap for two runs running.** Lesson 20 needed **NO
  `postgresql.conf` edit and NO restart**, same as lesson 19. `BEGIN TRANSACTION ISOLATION LEVEL
  SERIALIZABLE [READ ONLY [DEFERRABLE]]` plus `SET enable_seqscan=off` plus per-table
  `with (autovacuum_enabled=off, fillfactor=...)` covered every experiment; the only GUC changes
  were two PGC_SIGHUP ones set and reset within the run. **See playbook traps (1c) and (21) before
  building a multi-session harness or touching `ALTER SYSTEM`.**
- **DEBT 1 (from lesson 19, UNCHANGED): the parallel vacuum path** (`vacuumparallel.c`,
  `parallel_vacuum_bulkdel_all_indexes`, `parallel_vacuum_get_dead_items`) was read only at its call
  sites and never run. The question is one hour of work: does
  `pg_stat_progress_vacuum.max_dead_tuples` still report the leader's `max_items` when `dead_items`
  lives in DSM? Give it to whichever later lesson touches shared memory again.
- **DEBT 2 IS CLOSED BY ABANDONMENT, IN WRITING, AS LESSON 19 REQUIRED.** `FRM_RETURN_IS_MULTI`
  (lesson 17) went unobserved for four lessons and **will not be attempted again.** Lesson 20 did
  not want it and had no reason to. It joins the `0x03 SUB_COMMITTED` CLOG state, abandoned on
  2026-12-06. Both are understood from the source; observing them would add a photograph, not a
  fact. **Do not re-open either as a standalone exercise.**
- **THE MISSING-COUNTER CONTRIBUTION IS NOW TWELVE INSTANCES DEEP AND IS PAST OVERDUE. WRITE IT
  BEFORE LESSON 22.** Lesson 20 added the instance with the clearest operational consequence yet:
  **nothing counts serialization failures** (`pg_stat_database` has `deadlocks` and no
  `serialization_failures`), **nothing counts granularity promotions**, and **nothing counts
  `SummarizeOldestCommittedSxact` calls** — so "has my abort rate risen because of load or because I
  crossed a promotion threshold" and "am I in the lossy summarization regime" are both
  unanswerable. Previous eleven: 09 GetVictimBuffer retries, 10 skipped cleanup locks, 11 wasted
  DeadLockChecks, 12 multixact expansion, 13 declined group clog update, 14 GetSnapshotDataReuse
  hits, 15 declined hint bits, 16 subxid overflow, 17 mXactCache hit rate, 18 discarded freeze
  plans, 19 pass-2 page visits and WAL bytes.
- **THE PART V BOUNDARY PATCH-SERIES RE-VERIFICATION IS DUE AT LESSON 21 AND NEITHER 19 NOR 20 DID
  IT.** Both only re-confirmed that the series is 14 patches and touches none of their own files.
  Lesson 20 did, however, find that it touches **guc_tables.c** — see the source-pin above and the
  playbook. Lesson 21 is the boundary; do the full per-file audit.

**Do not re-teach (lesson 20 took these in full, with measurements):** the rw-antidependency as the
only edge SI leaves unpoliced; the `Tin -> Tpivot -> Tout` dangerous structure and both of
`README-SSI`'s optimizations (Tout commits first; read-only Tin); `SERIALIZABLEXACT`'s conflict
lists and all twelve `SXACT_FLAG_*` bits; `DOOMED` as a cooperative kill and the ten reason codes
with their line numbers; the three checks inside `OnConflict_CheckForSerializationFailure` and
`PreCommit`'s two-level walk; the three `PREDICATELOCKTARGETTAG` shapes and that the hierarchy is
encoded by blanking fields; `LOCALPREDICATELOCK` being backend-local and `childLocks` being the
whole promotion mechanism; `MaxPredicateChildLocks`'s formula and both measured cliffs (3 tuples on
a page, 32 pages in a relation) **and that promotion CASCADES because acquiring a promoted lock is
itself an acquire**; coarse-lock-before-fine-release and the finest-to-coarsest check order; the
heap rules vs the index rules, including that a heap page lock does NOT cover inserts while an index
page lock IS a gap lock; that a seq scan takes a relation lock before reading a tuple; both gates
(`SerializationNeededForRead`/`ForWrite`) and the RO-safe early release; `GetSafeSnapshot`'s wait
loop, `pg_safe_snapshot_blocking_pids`, and that a DEFERRABLE reader holds ZERO locks for life.

**Lesson 20 left these OPEN and they are the best candidates if a later lesson wants SSI again:**
(1) the **summarization regime** — drive the `SERIALIZABLEXACT` pool to exhaustion and catch reason
codes 4010/4018/4057; it is the one false-positive class lesson 20 did not reach and the one
production hits first. (2) The **`DOOMED`-but-idle hole**: `README-SSI` L245-L252 says there is no
way to cancel an `idle in transaction` doomed transaction, so it pins `GlobalXmin` and blocks
VACUUM; quantifying that is the argument for the missing feature, and it connects directly to
lesson 18's `OldestXmin`. (3) **GIN vs nbtree gap-locking**: GIN has six write-side call sites and a
metapage lock at `ginget.c` L1847 against nbtree's two, which suggests a structurally worse
false-positive rate — natural home is **lesson 30** (the index AM interface). (4) Nothing was
measured about SSI under **parallel query**, where `perXactPredicateListLock` is the only reason
that field exists — natural home is **lesson 34**.

**Daily Diff procedure.** `/{today}/` is NOT live at 09:00 IST — `2026-12-07` returned
`client_error` again, as every run has found. The root `https://tdd.cat/` serves the latest
published edition and is the cheapest probe; `/archive/` lists dates with story counts. Take the
maximum fetchable UNCOVERED edition and **NEVER record an edition as "did not publish"** — record it
as "not yet published at fire time" and leave it uncovered. **Editions covered: 11-08 through
12-05 inclusive, NO GAPS. Next run takes 12-06 if it has published, else 12-07.** Unspent single
items: two from 11-06, two from 11-18, five from 12-02 (brooker, unum/usearch, anthropic, zalando,
dashbit), five from 12-03 (brooker on correctness, datadog PG Proxy, pinecone
Postgres→FoundationDB, OpenIVM, Go GOMEMLIMIT physical memory), four from 12-04 (arXiv:2608.06043
window functions — CLOSEST TO THIS TRACK, databricks admission control, uber failover validation,
radix63 bounded-buffer OOM, oldnewthing POSIX delete), and from 12-05 the three unspent
formal-methods items (dashbit Lean/BEAM, midspiral LemmaScript+Quint, tacitresearch
kernel-checked machine code) plus the VLDB DOI al.radbox.org/doi/10.14778/3827998.3828074 on
verifying LLM query rewrites with database optimizers. **kcsrk (12-02 and 12-05) IS NOW SPENT** —
lesson 20's digest took it as its deep dive.

**EVERYTHING ABOUT THE ENVIRONMENT AND THE TOOLING NOW LIVES IN
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) — READ IT BEFORE MEASURING
ANYTHING.** It was created on 2026-12-06 by the lesson 19 run, out of this section, because the
cluster facts, the blob-SHA provenance method, the big-file recovery path, the `WebFetch` behaviour,
the Mermaid rules and the now **twenty-two cumulative measurement traps** are properties of the
container and the tools, not of the syllabus, and they were what made this section 214 lines long.
**This section is about the TRACK only; put tooling discoveries in the playbook and lesson findings
in the entry.** Every run must update the playbook when it learns something about the environment —
lesson 20 added traps (1c), (21) and (22), the second Debian-patched file, and the identified cause
of the entry-size overruns.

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

-- LESSON 18 (2026-12-05) NOTE ARCHIVED ON 2026-12-07 -------------------------------------------
Lesson 18's full "AS TAUGHT" note was rotated out by the lesson 20 run to keep this block at the
two most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit 2019850b8a357d23e42ad6e581b9d4dd27c6c5e5, blob 3d94237126bd448a2c0582f052bf4a3992fa1c57
(49,238 bytes), lines 359-484. See TRACK-ARCHIVE.md, row "PG 18". Its three handoffs are carried
forward in lesson 19's and lesson 20's notes below: FRM_RETURN_IS_MULTI (now ABANDONED),
GetRedoRecPtr/DELAY_CHKPT_START/FPI volume (-> lesson 24), and the hot-standby freeze path
(-> lesson 26).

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

-- LESSON 20 (2026-12-07) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-07-postgres-ssi-dangerous-structure/README.md (single README, 62 KB, not
split -- the structure test, the lock table, the call sites and the read-only optimization are one
argument, and E3's A/B only makes sense once both the PreCommit walk and the read-only proof are in
view). Daily Diff 15 KB (2026-12-05 edition, 43 stories; deep dive on kcsrk/OCaml-5-GC
Veil+Lean modelling). Three Mermaid diagrams: the dangerous structure wired to the three
OnConflict checks and the four victim-selection outcomes; the promotion cascade across the local
and shared hash tables; and the model-vs-C verdict table in the digest. **BOTH FILES OVERRAN AND
THE CAUSE IS NOW KNOWN -- see the playbook's entry-size paragraph. It was the Sources table, not
the experiments.** THIS NOTE IS AN INDEX TO THE ENTRY, NOT A RESTATEMENT; the operational detail is
in tracks/postgresql-run-playbook.md.

SOURCE PROVENANCE: eleven files, four listings, all first try -- SHAs are in the source-pin at the
top of this file, line ranges and permalinks in the entry's Sources table. **guc_tables.c turned out
to be Debian-patched and is the SECOND such file this track has read**; it is cited as a local read
with no permalink and its default values confirmed from pg_settings instead. Series still 14
patches, touching none of the eleven. THE PART V BOUNDARY CHECK IS STILL DUE AT LESSON 21.

EVERY NUMBER IN THE ENTRY IS MEASURED -- second run in a row with no derived or estimated figures.
PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, Linux 6.18.44, ext4, 2 vCPU / 8 GB.
block_size 8192, max_connections 100, MaxBackends 122, max_prepared_transactions 0. **ALL THREE
max_pred_locks_* GUCs AT DEFAULTS (64 / -2 / 2) FOR EVERY EXPERIMENT BUT E2c; NO postgresql.conf
EDIT AND NO RESTART.** E2c set two PGC_SIGHUP ones by ALTER SYSTEM + pg_reload_conf() and reset
them in the same run, re-checking pg_settings.source = 'default'. Five experiments, which is the
right number.

AS TAUGHT, four sections (shape only): (1) the dangerous structure -- the three edge kinds, the
Cahill reduction, both optimizations, SERIALIZABLEXACT field by field, all twelve SXACT_FLAG_* bits,
the three checks in OnConflict_CheckForSerializationFailure with line numbers, PreCommit's
two-level walk, and ALL TEN reason codes as a table. (2) SIREAD locks -- the three tag shapes and
that the hierarchy is blanked fields not pointers, the two shared hash tables sharing 16 partitions
via the custom predicatelock_hash, LOCALPREDICATELOCK as a backend-local shadow, shmem sizing
(7,808 targets / 15,616 locks for the whole cluster on this box), MaxPredicateChildLocks's formula,
and coarse-before-fine release. (3) call sites -- both gates, heap rules vs index rules, the insert
asymmetry, PredicateLockTID's two early exits, and a full census of every AM's call sites.
(4) read-only -- the three levels, possibleUnsafeConflicts, RO_SAFE early release, GetSafeSnapshot's
retry loop, and the summarization/2PC machinery named but not measured.

MEASUREMENTS THAT REPRODUCED (all five in the entry with tables):
 - E2 THE HEADLINE LAW, exact to the lock: tuple->page promotion fires at the 3rd tuple on a page
   (2 tuple locks at k=2, ONE page lock and zero tuple locks at k=3) and page->relation at the 32nd
   page (31 tuple locks at p=31, ONE relation lock at p=32), matching `max_pred_locks_per_page`=2
   and `64/2-1`=31 with a strict `>`. The index relation promotes INDEPENDENTLY (14 page locks at
   p=32). **E2c IS THE REAL FIND: with page=4 and rel=5, five reads on ONE page gave a RELATION
   lock, not a page lock, because acquiring the promoted page lock is itself an acquire and bumps
   the relation counter again -- 5 tuples + 1 page = 6 > 5. PROMOTION CASCADES.**
 - E4 THE BEST ONE FOR UNDERSTANDING, a false positive manufactured by ONE extra SELECT: on
   fillfactor=70 (so the update is HOT and inserts no index entry), T1 reads ids 1..k and writes
   elsewhere, T2 reads elsewhere and HOT-updates id=100. k=2 -> both COMMIT. k=3 -> promotion to a
   page lock covers id 100, the structure closes, T2 dies. Disjoint rows in both runs.
   **THE FIRST ATTEMPT FAILED AND TAUGHT MORE: at fillfactor=100 both k aborted, because the
   non-HOT update inserts into the pkey and T1's index LEAF-PAGE lock is a gap lock covering
   ids 1..~360. Index predicate locks are coarser than heap ones by design, so fillfactor and
   whether the updated column is indexed are inputs to the abort rate.**
 - E3 THE STRUCTURAL FALSE POSITIVE AND ITS ONE-WORD FIX: a genuine three-transaction
   Tin->Tpivot->Tout chain with NO cycle (serial order T1,T2,T3 reproduces both results). T1
   READ WRITE -> T2 aborts. T1 declared **READ ONLY** -> all three COMMIT, via the
   !SxactIsReadOnly(farConflict->sxactOut) test at L4683-L4685. Same schedule, same data.
 - E5 THE SAFE SNAPSHOT, per-pid: non-deferrable SERIALIZABLE READ ONLY held 2 SIREAD locks (one
   heap page + one index leaf page) at every sample; READ ONLY DEFERRABLE held **0**, blocked on
   its FIRST READ (not at BEGIN) with wait_event IPC/SafeSnapshot, and
   pg_safe_snapshot_blocking_pids() named the writer's pid exactly.
 - E1 the canonical write skew, kept mainly for its negative result: both transactions held a
   **relation** lock, because a 4-row one-page table is seq-scanned and heapam.c L1041 locks the
   relation before examining a tuple. **Every small-table write-skew demo is a demonstration of
   table-granularity detection and teaches nothing about promotion.**
 - EVERY abort in all five experiments produced reason code 4665, "pivot, during commit attempt" --
   the signature of the cooperative kill.

STILL OPEN AFTER LESSON 20: the four candidates are listed in the section above (summarization
regime; DOOMED-but-idle pinning GlobalXmin; GIN vs nbtree gap locking -> lesson 30; SSI under
parallel query -> lesson 34). Carried unchanged: lesson 19's parallel-vacuum DSM question;
MAXDEADITEMS(MaxAllocSize) never reached; no non-nbtree AM exercised for ambulkdelete; and the
lesson 11-15 items indexed in TRACK-ARCHIVE.md, plus initdb --data-checksums / torn-page DETECTION,
never exercised. FRM_RETURN_IS_MULTI is ABANDONED, in writing, as lesson 19 required.

Throwaway tables left by this run, all in the default database: pg20_ws, pg20_g, pg20_h, pg20_k,
pg20_a, pg20_b, pg20_c. **postgresql.conf WAS NOT TOUCHED, the cluster was NOT restarted, and both
PGC_SIGHUP GUCs were reset and re-verified.** Harness scripts live in /var/tmp/pglab (NOT the
scratchpad -- the postgres user cannot read it). Lesson 21 should use pg21_*.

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
