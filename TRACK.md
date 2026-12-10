<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 23
resume-at: 24
paused-tracks: none
run-playbook: tracks/postgresql-run-playbook.md (container, tooling and measurement traps; created
  2026-12-06 out of the "Notes For The Next Run" section, which had grown to 214 lines. READ IT
  BEFORE MEASURING AND UPDATE IT IN THE SAME PUSH WHEN YOU LEARN SOMETHING ABOUT THE ENVIRONMENT.)
source-pin: **CHANGED 2026-12-08; LESSON 23 (2026-12-10) REPLACED THE DRIFT RULE WITH AN EXACT
  METHOD — READ THIS BEFORE FETCHING SOURCE.** **LESSON 22's "add exactly 1 to every xlog.c line"
  IS ONLY LOCALLY TRUE AND MUST NOT BE APPLIED FILE-WIDE.** Lesson 23 recovered xlog.c at
  REL_16_15 (`get_file_contents` -> persisted file -> strip prefix -> verify blob `d9a2ce5e` /
  298,002 -> `diff -u` against the local tree) and the real diff is TEN hunks whose offset
  ACCUMULATES: +1 from 16.16 line 634, +2 from 2466, **+3 from 2500 (so XLogFlush at 2514 is 2517,
  not 2516)**, +4 from 2875, and **+8 by issue_xlog_fsync at 8273 -> 8281**. **THE METHOD IS THE
  DURABLE PART: fetch the older tag's file, let the oversized result persist, strip the
  `[Resource from github at ...] ` prefix, HASH IT AGAINST THE TAG LISTING, then `diff -u`.** Three
  files, three calls, and the answer is a hunk list instead of an argument. It also settled xact.c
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

**STATUS: active. Lesson 23 shipped 2026-12-10 with the commit path — the two gates in RecordTransactionCommit, XLogFlush's LWLockAcquireOrWait queue, commit_delay and its MinimumActiveBackends gate, and the asynchronous window; the next run takes lesson 24, checkpoints and the REDO pointer.**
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

**NOTE BLOCK POLICY, unchanged since 2026-12-06:** rotate the oldest note, keep **two**, and cap
your own at **~6 KB, written as an index into the entry rather than a restatement of it.** Lesson
21's AS TAUGHT note was archived today (TRACK-ARCHIVE.md, row `PG 21`), leaving lessons 22 and 23
in the block below. **This section is now 72 lines / ~5.6 KB — UNDER the 6 KB cap for the first
time since the cap was written**, and what did it was the thing the last three runs kept
postponing: **the pre-12-04 Daily-Diff unspent-item lines were deleted**, the five-bullet
gift/debt list was cut to three, and the source-pin news moved into the front matter where it
belongs. **KEEP IT HERE.** Measurements belong in the entry; environment and tooling knowledge
belongs in the playbook; this section is about the TRACK only. Cut it again if it passes ~110 lines.

**The next item is lesson 24 — Checkpoints: the checkpointer's spread writes and the REDO pointer.**
It is the first unchecked item and nothing was skipped: lessons 01-10 shipped 2026-10-20 to
2026-10-29, the track was paused 29 days, then 11 on 2026-11-28 through **23 on 2026-12-10**, one
per day. All twenty-three are indexed in the root [`README.md`](README.md). **No syllabus revision
was needed today — lesson 23's scope matched its title exactly, and the three-way split (two gates /
the flush queue / commit_delay) fell out of the code rather than being imposed on it.**

**Lesson 24's starting position — three gifts, one debt.**

- **GIFT 1: lesson 24 now has FOUR inherited items and they are all one subject.** (a) the retry
  has no counter, from lesson 22 — the only honest instrument proposed is `wal_fpi` against
  distinct pages touched since the checkpoint; (b) `lastImportantAt` / `XLOG_MARK_UNIMPORTANT`,
  read by lesson 22 but never exercised, whose consumer is `CreateCheckPoint`'s skip; (c) the FPI
  cost curve (WAL bytes against pages-touched-since-checkpoint, at a few `checkpoint_timeout`
  values, with and without `wal_compression`) designed by lesson 21 and given a second data point
  by lesson 22 (61 vs 222 bytes); (d) **NEW from lesson 23: `XLogWrite`'s `finishing_seg` branch
  calls `XLogCheckpointNeeded` and `RequestCheckpoint(CHECKPOINT_CAUSE_XLOG)`** — the only place in
  the flush path that can start a checkpoint. All four are the same lesson. `Insert->RedoRecPtr` is
  where they meet.
- **GIFT 2: the harness has now been cheap for FIVE runs running.** Lesson 23 needed **no
  `postgresql.conf` edit, no restart and no `ALTER SYSTEM`** — `synchronous_commit` and
  `commit_siblings` are PGC_USERSET, `commit_delay` and `track_wal_io_timing` are PGC_SUSET, so a
  per-session `set` covered a five-experiment lesson. Current defaults confirmed from pg_settings
  with `source='default'`: `synchronous_commit=on`, `commit_delay=0`, `commit_siblings=5`,
  `wal_writer_delay=200`, `wal_writer_flush_after=128`, `wal_sync_method=fdatasync`, `fsync=on`,
  `wal_buffers=512`, `wal_level=replica`, `full_page_writes=on`, `synchronous_standby_names=''`.
  `max_wal_size=1024` comes from the configuration file. **Prefer this shape; five runs in.**
- **DEBT 1 (from lesson 19, UNCHANGED, now SIX lessons old): the parallel vacuum path**
  (`vacuumparallel.c`, `parallel_vacuum_bulkdel_all_indexes`, `parallel_vacuum_get_dead_items`),
  read only at its call sites. **Lesson 34 (parallel query) is the only sensible home left — assign
  it there or abandon it in writing, as was done for `FRM_RETURN_IS_MULTI`.** This is the fourth
  run in a row that has said this. **Lesson 24 should settle it either way and stop re-reporting.**

**THE MISSING-COUNTER CONTRIBUTION IS NOW FIFTEEN INSTANCES DEEP AND IS STILL UNWRITTEN AND STILL
BLOCKED ON A HUMAN.** Posting to `pgsql-hackers` needs Aryant; an unattended run must not do it.
**Treat this as a blocked item, not a to-do.** Lesson 23's instance is the most quotable of the
fifteen: **`pg_stat_wal.wal_sync` cannot distinguish "I issued this fsync" from "someone else's
fsync covered me"** — the two have opposite remedies, the ratio between them is the entire value of
group commit, and this lesson had to derive it by hand as `commits / wal_sync`. Its second gap:
**nothing counts a `commit_delay` that was skipped because `MinimumActiveBackends(CommitSiblings)`
returned false**, which lesson 23's run E proved is a silent no-op. Previous fourteen: 09
GetVictimBuffer retries, 10 skipped cleanup locks, 11 wasted DeadLockChecks, 12 multixact
expansion, 13 declined group clog update, 14 GetSnapshotDataReuse hits, 15 declined hint bits, 16
subxid overflow, 17 mXactCache hit rate, 18 discarded freeze plans, 19 pass-2 page visits and WAL
bytes, 20 serialization failures and granularity promotions, 21 WAL per resource manager and
declined compression attempts, 22 the assemble-and-retry plus the WALInsert wait-event conflation.

**Do not re-teach — lesson 23's §1-§4 and its Takeaways are the index.** The AS TAUGHT note below
lists exactly what lesson 23 owns; read that list before writing a word of lesson 24.

**Daily Diff procedure.** `https://tdd.cat/` served **2026-12-08** (68 stories) today and
`https://tdd.cat/2026-12-08/` fetched cleanly as a **stored copy from 2026-12-09 08:03 UTC, which
was completely usable** — third run in a row to confirm that a stored copy only matters for
*existence* questions. **A 68-story edition needs TWO fetches**: the first returns characters
0-100,000 and stops at story 60, and the trailing note gives the `offset: 100000` to use. `/{today}/`
remains unpublished at 09:00 IST on every run so far: **NEVER record an edition as "did not
publish"**, record it as "not yet published at fire time" and leave it uncovered. **Editions
covered: 11-08 through 12-08 inclusive, NO GAPS. 12-09 WAS PROBED THIS RUN AND HAS PUBLISHED (54
stories) — it was deliberately left uncovered so that coverage stays gap-free, the same call the
12-08 run made. NEXT RUN TAKES 12-09; then 12-10 if it has published.** Unspent single items worth a future deep dive, pruned today to the last four editions:
12-05 (the VLDB DOI on verifying LLM query rewrites), 12-06 (SlateDB, Trickles), 12-07 (the
scattered-thoughts LSM-asymptotics post — **re-listed on 12-08 and still the strongest unspent
database item**; also the Rust Postgres parser port `pgtk`), 12-08 (PlanetScale Neki using vanilla
Postgres as a differential-testing oracle; QueryGate running migrations in PR sandboxes;
`pag-drift` cross-database range fingerprints). **The pairing rule keeps paying and 12-10 is its
best instance yet: the Karavel post names batching as its durability lever but never quantifies the
per-write sync cost, and the lesson supplies exactly that missing number.** Look for a post whose
ceiling the lesson explains, or whose gap the lesson fills — not one that shares its topic.

**EVERYTHING ABOUT THE ENVIRONMENT AND THE TOOLING LIVES IN
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) — READ IT BEFORE MEASURING
ANYTHING.** Lesson 23 added the fetch-older-tag-and-diff provenance method (which replaced the
hunk-reading method and falsified lesson 22's "+1" rule), trap (28) on psql variables inside
dollar-quoted blocks, and trap (29) on `pg_stat_wal` sync accounting. **This section is about the
TRACK only; put tooling discoveries in the playbook and lesson findings in the entry.**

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

-- LESSON 22 (2026-12-09) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-09-postgres-xloginsert/README.md (single README, 52.9 KB, not split --
the working area, the flag decision, the RedoRecPtr cache and the two-step insertion are one
mechanism and no one of them is readable without the others). **52.9 KB is ABOVE lesson 21's 48 KB
and the reason is honest: six experiments instead of five, and a provenance section that earned its
space.** The lesson-20 rule held otherwise: four numbered sections, ONE clause per file in the
Sources table. Daily Diff 12.4 KB (2026-12-07 edition, 55 stories; deep dive on
selfhost.dev's PgBouncer pool-size benchmark) -- **the first digest since 12-05 to come in under
13 KB, and what did it was compressing the theme bullets to topic phrases BEFORE writing, as the
playbook says.** Four Mermaid diagrams total (three in the lesson: the working area feeding
XLogRecordAssemble; the do-while with the under-lock recheck; the shared-memory/8-lock/WAL-buffer
layering -- plus one in the digest wiring PgBouncer's held server connection to the WAL path). All
four rendered and had their labels read back; none needed a second pass.

WHAT LESSON 22 OWNS, so 23 does not re-teach it: the per-backend statics in xloginsert.c and that
there is no handle, only `begininsert_called`; `sizeof(registered_buffer)` = 8,392 bytes dominated
by `compressed_page[COMPRESS_BUFSIZE=8,284]` (ZSTD_COMPRESSBOUND wins on a --with-zstd build);
XLR_NORMAL_MAX_BLOCK_ID=4 / XLR_NORMAL_RDATAS=20 and that XLogEnsureRecordSpace only GROWS and must
run outside the critical section; all five REGBUF_* values; `needs_backup`/`needs_data` and that
`needs_data = !needs_backup` DROPS registered per-block data when an image is taken; that
`include_image` is wider than `needs_backup` because of XLR_CHECK_CONSISTENCY; that block_ids are
SPARSE; RedoRecPtr/doPageWrites as backend-local statics refreshed only inside XLogInsertRecord on
the DML path; fpw_lsn as a minimum and the recheck-then-retry do-while; ReserveXLogInsertLocation's
spinlock and the "usable byte position" that excludes page headers; NUM_XLOGINSERT_LOCKS=8 as a
#define with cache-line padding and sticky affinity; insertingAt and WALInsertLockUpdateInsertingAt;
and WALInsertLockAcquireExclusive setting PG_UINT64_MAX on the first seven locks.

MEASUREMENTS THAT CLOSED EXACTLY, so they can be cited rather than redone: two Hash/SQUEEZE_PAGE
records at **17,050 and 143 bytes**, both reconstructed to the byte from header sizes (the pair is
the PROOF of needs_data = !needs_backup -- 8 bytes of XLogRegisterBufData present in one, dropped
in the other); the retry forced by a cross-session CHECKPOINT turning the same INSERT from **61
bytes into 222**, with ZERO bytes of WAL between the checkpoint record's end_lsn and the insert's
start_lsn, which is what makes it a proof rather than an inference (data_checksums and
wal_log_hints are both off on this cluster, so no XLOG_FPI_FOR_HINT could have refreshed the
cache); **5,363 records at LSN-span == MAXALIGN(len) and 58 at exactly +24** = SizeOfXLogShortPHD,
nothing else; the "WAL record construction" memory context at **50,200/43,824 bytes** fresh and
**83,368/68,328** after one XLogEnsureRecordSpace(6, 4+nitups); pg_switch_wal at **8.1 ms** with
16.77 MB left and **1.1 ms** with 2.33 MB (0.48 vs 0.47 ms/MB) and **0.0 ms** when already at a
segment boundary; and 12 inserters putting **9 of 12 on LWLock:WALInsert** with wal_buffers_full
+45,824 over ~51,000 pages.

LEFT OPEN, with homes: (1) **the retry has no counter** -- the only honest instrument proposed is
wal_fpi against distinct pages touched since the checkpoint, since a retry inflates wal_fpi without
inflating wal_records; lesson 24, where Insert->RedoRecPtr is actually set. (2) **wait_event
'WALInsert' conflates LWLockAcquire for an insertion lock with LWLockWaitForVar in
WaitXLogInsertionsToFinish**, which have opposite remedies and the same name -- this is MISSING
COUNTER #14. (3) `lastImportantAt` and XLOG_MARK_UNIMPORTANT were read (xlog.c L873, and the three
callers: gistxlog.c L584, standby.c L1361 and L1416, xlog.c L7663) but NOT exercised; the consumer
is CreateCheckPoint's skip, so it belongs to **lesson 24**. (4) XLogSaveBufferForHint /
XLogCheckBufferNeedsBackup cannot be exercised on this cluster at all (checksums and wal_log_hints
off) and nothing short of initdb changes that -- read-only knowledge unless lesson 25 builds a
second cluster.

Throwaway tables left by this run, all in the default database: t22, dummy22, h22 (+ index h22i),
w22_0 .. w22_11. (The pg22_* prefix lesson 21 asked for was NOT used -- the names came from the
experiments. **The convention keeps slipping; either lesson 23 uses pg23_* or the convention should
be dropped in writing.**) Harness scripts live in /var/tmp/pglab (NOT the scratchpad -- the
postgres user cannot read it).

-- LESSON 23 (2026-12-10) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-10-postgres-commit-xlogflush-group-commit/README.md (single README,
37.4 KB, not split -- the two gates, the flush queue and commit_delay are one decision path).
**37.4 KB IS THE BEST FIGURE OF THE TRACK, against 52.9 (22), 48 (21), 62 (20), and what produced
it was the lesson-20 rule applied without exception: four numbered sections, five experiments, ONE
clause per file in the Sources table, and a provenance section that is a TABLE rather than prose.**
Daily Diff 9.9 KB (2026-12-08 edition, 68 stories; deep dive on kyle.cascade.family's Karavel /
"K8s 1M problem" post) -- **the first digest UNDER 10 KB in the track**, and the lever was again
topic-phrase theme bullets written that way from the start, plus seven themes instead of a
per-story list for a 68-story edition. Four Mermaid diagrams (three in the lesson: the two gates
with the five-level enum; XLogFlush's for(;;) with LWLockAcquireOrWait's two outcomes; the
three-flushers-one-lock layering -- plus one in the digest aligning Karavel's 4096-write batch
with the LWLockAcquireOrWait queue). All four rendered and had their labels read back; none needed
a second pass.

WHAT LESSON 23 OWNS, so 24 does not re-teach it: that RecordTransactionCommit makes **TWO
independent decisions in two places with two different conditions** -- the local-flush gate at
xact.c L1467-L1468 and SyncRepWaitForLSN at L1525, which is gated only on
`wrote_xlog && markXidCommitted` and decides for itself; that the gate tests
`synchronous_commit > SYNCHRONOUS_COMMIT_OFF`, so **four of the five levels take byte-identical
local paths** and `SYNCHRONOUS_COMMIT_ON` is #defined as REMOTE_FLUSH (xact.h L68-L80); the
`|| forceSyncCommit || nrels > 0` override; XLogFlush's quick exit and its for(;;) loop;
**LWLockAcquireOrWait's contract (lwlock.c L1423) as the ENTIRE group-commit mechanism** -- losers
never acquire the lock, the winner flushes to `insertpos` rather than to its own LSN, and
`WriteRqstPtr` is raised to the global `LogwrtRqst.Write` on every pass; that the commit_delay
sleep happens WHILE HOLDING WALWriteLock and its second WaitXLogInsertionsToFinish harvests rather
than waits; MinimumActiveBackends' deliberately unlocked scan (procarray.c L3500/3495), its
skip of `proc->waitLock != NULL`, and its O(commit_siblings) early break; XLogSetAsyncXactLSN
publishing asyncXactLSN and setting the walwriter latch; and XLogBackgroundFlush's three-branch
flush decision with `flexible = false` on the async path.

MEASUREMENTS THAT CLOSED EXACTLY, so they can be cited rather than redone: **3,000 commits = 3,000
wal_sync at `on`, `local` AND `remote_write` (all three identical to the integer), 4 at `off`**,
with wal_records/wal_bytes IDENTICAL in all four (6,000 / 285,000) -- the variable is syscalls,
not bytes; **the group-commit curve at commit_delay 0, nothing tuned: 1 session = 20,000 commits /
20,000 syncs = exactly 1.00, rising to 16 sessions = 320,000 commits / 50,246 syncs = 6.37** (16x
the commits for 2.5x the syncs, 3.5x the throughput), with the 2-session row an informative
anomaly at 1.06; **the commit_delay curve and its GATE PROOF: 1000 us at commit_siblings=100
measured identically to commit_delay=0 (13,235 syncs vs 12,845/12,496) while 1000 us at
siblings=5 cost 3.8x the throughput** -- a delay above a reachable sibling count is a SILENT
no-op; the ceiling **15.95 commits/fsync at 16 sessions = the session count, so batch size is
bounded by concurrency and not by the delay**; the async window measured as **104 unflushed bytes
for between 41.6 and 61.7 ms** (closed early because XLogSetAsyncXactLSN sets the walwriter latch,
not at the 3 x wal_writer_delay = 600 ms documented bound), and 0 bytes on the first sample at
`on`; and **exactly 1.000 syncs per commit across 300 DROP TABLEs that had asked for
synchronous_commit=off**, which is `nrels > 0` proving itself.

THE HONEST QUALIFICATION, which lesson 24 must repeat if it quotes any of these ratios: **fsync on
this container costs 25-35 us** (103.672 ms / 3,000, and 77.205 / 3,000 on the repeat). That is not
a real storage device, so every throughput ratio here is a LOWER bound on what group commit buys.

LEFT OPEN, with homes: (1) **re-run the E2 curve with `fsync = off`** to separate the fsync cost
from the WALWriteLock cost -- if the curve does not flatten, the lock is the constraint on this
hardware and lesson 26 needs to know before it adds a standby. (2) **the commit_siblings boundary**
(8 sessions, siblings 7 vs 8) -- is the unlocked read sharp or fuzzy at the edge? (3) **half of
synchronous_commit was unexercisable**: remote_write / on / remote_apply differ only with a
standby, and SyncRepWaitForLSN's queue, SyncRepWakeQueue and the sync_standbys_status race are
read-only knowledge until **lesson 26** builds a second cluster.

Throwaway tables left by this run, all in the default database: pg23_e1, pg23_e2, pg23_e3, pg23_e4,
pg23_e5 and pg23_e5_1 .. pg23_e5_300 (the DROP loop deletes those 300 itself; if a run died early
some may remain). **THE pgNN_* PREFIX CONVENTION WAS FINALLY FOLLOWED** after lessons 21 and 22
both ignored it -- keep it. Harness scripts live in /var/tmp/pglab (NOT the scratchpad -- the
postgres user cannot read it).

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
