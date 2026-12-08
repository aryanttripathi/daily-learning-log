<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 21
resume-at: 22
paused-tracks: none
run-playbook: tracks/postgresql-run-playbook.md (container, tooling and measurement traps; created
  2026-12-06 out of the "Notes For The Next Run" section, which had grown to 214 lines. READ IT
  BEFORE MEASURING AND UPDATE IT IN THE SAME PUSH WHEN YOU LEARN SOMETHING ABOUT THE ENVIRONMENT.)
source-pin: **CHANGED 2026-12-08 BY LESSON 21 — READ THIS BEFORE FETCHING SOURCE.** Ubuntu source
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

**STATUS: active. Lesson 21 shipped 2026-12-08 and OPENED PART V with the on-disk WAL record format; the next run takes lesson 22, `XLogInsert`.**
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

**NOTE BLOCK POLICY, unchanged since 2026-12-06:** rotate the oldest note, keep **two**, and cap your
own at **~6 KB, written as an index into the entry rather than a restatement of it.** Lesson 19's
AS TAUGHT note was archived today (TRACK-ARCHIVE.md, row `PG 19`), leaving lessons 20 and 21 in the
block below, and this file is ~45 KB. **KEEP IT THERE.** **This section is 105 lines / ~8.6 KB — over
the 6 KB cap, and saying so rather than quietly resetting the cap.** The overrun is the source-pin
change, which is genuinely load-bearing for the next run; the next one should be back under 6 KB once
the pin is no longer news. Measurements belong in the entry, which is permanent and indexed;
environment and tooling knowledge belongs in the playbook; this section is about the TRACK only.
Keep it at ~95 lines and cut it when it passes ~110.

**The next item is lesson 22 — `XLogInsert`: WAL insertion locks, registered buffers, and full-page
images.** It is the first unchecked item and nothing was skipped: lessons 01-10 shipped 2026-10-20 to
2026-10-29, the track was paused 29 days, then 11 on 2026-11-28 through **21 on 2026-12-08**, one per
day. All twenty-one are indexed in the root [`README.md`](README.md). **Lesson 21 opened Part V with
the on-disk format and deliberately stayed below `XLogInsert`; lesson 22 is the writer path and is
the natural continuation** — it owns `XLogRegisterBuffer`, `XLogRegisterBlock`, `XLogRegisterData`,
`XLogRegisterBufData`, `XLogSetRecordFlags`, the `REGBUF_*` flags, `XLogEnsureRecordSpace`, and the
WAL insertion locks. Lesson 21 read `xloginsert.c` only for `XLogRecordAssemble`'s output.

**THE SOURCE PIN CHANGED ON 2026-12-08 — THE MOST IMPORTANT THING ON THIS PAGE.** The 16.15 source
package is gone from the Ubuntu archive; the tree is now 16.16 while the cluster binary is still
16.15. **Read the `source-pin` block above in full before citing anything.** Lesson 22 will cite
`xloginsert.c` heavily — blob `258cbd70`, identical in both tags, so its line numbers are safe.
`xlog.c`, which 22 and 23 both need, **differs** (`d9a2ce5e` at 16.15, `a3aa997b` at 16.16): verify
before citing a line number from it.

**Lesson 22's starting position — three gifts, two debts.**

- **GIFT: lesson 21 established the format `XLogRecordAssemble` emits**, byte by byte, three records
  hand-parsed out of `pg_wal` with the arithmetic closing exactly (100, 230, 128 bytes). Lesson 22
  need not re-explain the block headers, flags, hole or rmgr table — see §1-§4 of
  [lesson 21](2026/12/2026-12-08-postgres-wal-record/README.md). It owes the *other* side: how the
  registration calls fill `registered_buffers`, and what the insertion locks serialise.
- **GIFT 2: the FPI decision is already isolated to one line.** `needs_backup = (page_lsn <=
  RedoRecPtr)` at xloginsert.c L607, with `needs_data = !needs_backup` at L621 and the measured
  consequence (230 vs 100 bytes for the same insert). Lesson 22 should explain *where `RedoRecPtr`
  comes from and when a backend's copy of it is stale*, which is the part lesson 21 could not reach
  and which connects to lesson 24.
- **GIFT 3: the harness has now been cheap for THREE runs running.** Lesson 21 needed **no
  `postgresql.conf` edit, no restart, and no `ALTER SYSTEM`** — `CHECKPOINT` ordering (trap 7b),
  per-table `with (autovacuum_enabled=off, fillfactor=100)`, and a session-local
  `set wal_compression = pglz` (PGC_SUSET) covered every experiment, and `pg_settings` confirmed
  `source = 'default'` afterwards. Prefer this shape.
- **DEBT 1 (from lesson 19, UNCHANGED, now four lessons old): the parallel vacuum path**
  (`vacuumparallel.c`, `parallel_vacuum_bulkdel_all_indexes`, `parallel_vacuum_get_dead_items`), read
  only at its call sites. Does `pg_stat_progress_vacuum.max_dead_tuples` still report the leader's
  `max_items` when `dead_items` lives in DSM? **Lesson 34 (parallel query) is now the obvious home —
  assign it there or abandon it in writing, as was done for `FRM_RETURN_IS_MULTI`.**
- **DEBT 2: the FPI cost curve.** Lesson 21 measured one point (230 vs 100 on a single page) and
  wrote the experiment design for the curve in its Next Steps: WAL bytes against
  pages-touched-since-checkpoint, at a few `checkpoint_timeout` values, with and without
  `wal_compression`. **This belongs to lesson 24 (checkpoints), not 22.**

**THE MISSING-COUNTER CONTRIBUTION IS NOW THIRTEEN INSTANCES DEEP AND IS STILL UNWRITTEN.** It was
due before lesson 22 and it is not something an unattended run should ship on its own: writing it
means posting to `pgsql-hackers`, which needs Aryant. **The material is complete; stop treating this
as a to-do for the next run and treat it as a blocked item needing a human.** Lesson 21's instance is
the sharpest yet for tuning: **nothing counts WAL per resource manager** (`pg_stat_wal` has only
`wal_records`, `wal_fpi`, `wal_bytes`, `wal_buffers_full`, `wal_write`, `wal_sync` and two time
columns), so "which subsystem is producing my WAL" requires dumping segments that may already be
recycled; and **nothing counts declined compression attempts** (xloginsert.c L998-L999), so the one
number that decides whether `wal_compression` earns its CPU does not exist. Previous twelve: 09
GetVictimBuffer retries, 10 skipped cleanup locks, 11 wasted DeadLockChecks, 12 multixact expansion,
13 declined group clog update, 14 GetSnapshotDataReuse hits, 15 declined hint bits, 16 subxid
overflow, 17 mXactCache hit rate, 18 discarded freeze plans, 19 pass-2 page visits and WAL bytes,
20 serialization failures and granularity promotions.

**Do not re-teach — lesson 21's §1-§4 and its Takeaways are the index.** In short: the whole
`XLogRecord` header field by field (pad bytes inside the CRC, `xl_info`'s nibble split,
`XLogRecordMaxSize`, `XLR_SPECIAL_REL_UPDATE` having no in-tree consumer); `xl_prev` as a torn-page
guard with two validation modes; the body-then-header CRC order and why the prev-link forces it; the
fragment id partition and the short/long main-data header; **that there is no terminator and the loop
is `while (remaining > datatotal)`**; all four `BKPBLOCK_*` flags; the hole's **two-mode
`hole_length`**; that an image suppresses per-block data; the `PG_RMGR` double-include trick, the
callback sparsity, and the 22..127 id hole; and that `heap_insert` logs from `SizeofHeapTupleHeader`
= 23, not `t_hoff` = 24.

**Lesson 21 left these OPEN, with homes:** (1) the **declined-compression rate** — `pg_waldump`,
summing `fpi_length` for `HAS_HOLE` records with no `method:`; lesson 24, or an aside in 22.
(2) **`BKPBLOCK_WILL_INIT`'s effect on redo**, read but not exercised; wants a page the standby has
never seen, so **25 or 26**. (3) **`XLR_CHECK_CONSISTENCY` / `wal_consistency_checking`** plus the
nine `rm_mask` callbacks is a whole experiment; **lesson 25**. (4) **Custom rmgrs** need a C
extension in `shared_preload_libraries` — beyond a lesson's budget; read-only knowledge.

**Daily Diff procedure.** For the first time the root `https://tdd.cat/` was **ahead** of this log:
at fire time it served **2026-12-07** (55 stories), while the next uncovered edition was 12-06.
`https://tdd.cat/2026-12-06/` fetched cleanly and was taken, so coverage stays gap-free. `/{today}/`
remains unpublished at 09:00 IST on every run so far — **NEVER record an edition as "did not
publish"**, record it as "not yet published at fire time" and leave it uncovered. **Editions covered:
11-08 through 12-06 inclusive, NO GAPS. Next run takes 12-07, whose 55-item listing was fetched and
is in lesson 21's digest Sources; then 12-08.** Unspent single items, by edition: 11-06 (2), 11-18 (2),
12-02 (5: brooker, unum/usearch, anthropic, zalando, dashbit), 12-03 (5: brooker on correctness,
datadog PG Proxy, pinecone Postgres&rarr;FoundationDB, OpenIVM, Go GOMEMLIMIT), 12-04 (4, of which
**arXiv:2608.06043 on window functions is the closest to this track**), 12-05 (three formal-methods
items plus the VLDB DOI on verifying LLM query rewrites), 12-06 (SlateDB, Trickles). **From the 12-07
listing the two most on-beat are "Simple LSM tree descriptions break asymptotics under deletions"
(scattered-thoughts) and "Deleting database rows fails to securely erase cryptographic keys" — the
second pairs beautifully with lesson 21, since the WAL carries the full tuple image.**

**EVERYTHING ABOUT THE ENVIRONMENT AND THE TOOLING LIVES IN
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) — READ IT BEFORE MEASURING
ANYTHING.** Lesson 21 added the archive-moved pin change, the prefix-stripping trap, the
transcript-recovery path for a file whose blob you need but cannot re-fetch cheaply, trap (23), and
the two-tag verification method. **This section is about the TRACK only; put tooling discoveries in
the playbook and lesson findings in the entry.**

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

-- LESSON 21 (2026-12-08) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-08-postgres-wal-record/README.md (single README, 48 KB, not split --
the header, the block references, the rmgr table and the reader are one format and the byte
arithmetic in Hands-On is what proves all four). **48 KB is the best figure since lesson 15 and the
rule that produced it is lesson 20's: four sections, five experiments, and ONE clause per file in
the Sources table.** Daily Diff 14.5 KB (2026-12-06 edition, 36 stories; deep dive on boringsql's
PostgreSQL branching post). Three Mermaid diagrams: the record layout with the measured byte sums,
the reader's validation-gate and decode-loop chain, and clone-vs-branch in the digest. THIS NOTE IS
AN INDEX TO THE ENTRY; operational detail is in tracks/postgresql-run-playbook.md.

SOURCE PROVENANCE -- **THE PIN CHANGED; READ THE source-pin BLOCK AT THE TOP OF THIS FILE.** The
16.15 source package left the Ubuntu archive on this run's date, so the tree is 16.16 while the
cluster binary is still 16.15. Nine files verified, **each against BOTH tags**: eight byte-identical
across 16.15 and 16.16, xlogreader.c not, with the two backpatched commits named (4c271dc2,
bcb9d905) via list_commits on the path. **THE PART V BOUNDARY PATCH AUDIT IS DONE** -- 14 patches,
24 path lines / 23 real files, none of this lesson's. Next audit due at Part VI, lesson 28.

EVERY NUMBER IN THE ENTRY IS MEASURED -- third run in a row with no derived or estimated figures.
PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1). block_size 8192, wal_level replica,
full_page_writes on, wal_compression off, all at source='default'. **NO postgresql.conf EDIT, NO
RESTART, NO ALTER SYSTEM** -- third run running. Four experiments, which is the right number.

AS TAUGHT, four sections (shape only): (0) provenance and the two-tag verification table. (1) the
24-byte header field by field -- the pad bytes inside the CRC, xl_info's nibble split,
XLR_SPECIAL_REL_UPDATE having no in-tree consumer, XLogRecordMaxSize's 4 MB shortfall, xl_prev's two
validation modes as a torn-page guard, and the body-then-header CRC order forced by the prev-link
being unknown at assembly time. (2) block references -- the fragment id partition, that **there is
no terminator and the loop is `while (remaining > datatotal)`**, all four BKPBLOCK_* flags,
SAME_REL as a one-entry dictionary, the hole's two-mode hole_length, and that an image suppresses
per-block data. (3) the rmgr table -- the PG_RMGR double-include producing both the enum and
RmgrTable, callback sparsity (22 redo/desc/identify, 4 startup+cleanup, 9 mask, 6 decode), and the
22..127 id hole. (4) what pg_walinspect's columns map onto.

MEASUREMENTS THAT REPRODUCED (all four in the entry):
 - E1/E2 THE HEADLINE, three records hand-parsed out of pg_wal with the arithmetic EXACT:
   no-FPI heap INSERT 24 + 22 header + 54 payload = **100**; FPI with hole, uncompressed,
   24 + 27 + 179 = **230**; FPI with hole, pglz, 24 + 29 + 75 = **128**. Same INSERT, 2.3x on
   checkpoint timing alone. hole_offset 32 = pd_lower and hole_length 8016 = pd_upper - pd_lower,
   both confirmed from heap_page_items. prev_lsn chained exactly across five records.
 - THE BEST ONE FOR UNDERSTANDING, and it came from a BUG in the harness: dropping the
   `> datatotal` condition made the parser read the 51-byte payload's first byte as a block id and
   fabricate a plausible fragment (block id 2, data_length 2050, relation 1667457891). **A format
   with no terminator punishes an optimistic parser with confident nonsense, not an error.**
 - E3 THE CONDITIONAL FIELD: `set wal_compression = pglz` (PGC_SUSET, session-local) made the
   XLogRecordBlockCompressHeader appear, header 27 -> 29 bytes, hole_length 8016 now STORED;
   bimg_info 0x03 -> 0x07; "compression saved: 104" = 176 - 72.
 - E4 THE ID HOLE: 22 builtin rmgrs, max id 21, custom range starts at 128, so 22..127 can never
   appear in valid WAL. rm_id maps to rmgrlist.h line order exactly (id = line - 28), which is how
   the raw byte xl_rmid=10 is proved to be Heap.
 - THE 51-BYTE RESOLUTION, which is the trap most worth remembering: block data = SizeOfHeapHeader
   (5) + (lp_len 69 - **SizeofHeapTupleHeader 23**) = 51. It is offsetof(t_bits) = 23, NOT
   t_hoff = 24, so the WAL carries one alignment byte the page skips and reasoning from t_hoff
   gives 50.

STILL OPEN AFTER LESSON 21: the four items are listed in the section above (declined-compression
rate -> 24 or an aside in 22; BKPBLOCK_WILL_INIT's redo effect -> 25 or 26; XLR_CHECK_CONSISTENCY
plus the nine rm_mask callbacks -> 25; custom rmgrs, read-only knowledge). Carried unchanged:
lesson 19's parallel-vacuum DSM question (DEBT 1, now four lessons old -> assign to 34 or abandon in
writing); lesson 20's four SSI candidates (still in its own note below and in the section
above); MAXDEADITEMS(MaxAllocSize) never reached; no non-nbtree AM exercised for
ambulkdelete; initdb --data-checksums / torn-page DETECTION never exercised.

Throwaway tables left by this run, all in the default database: wrec, wcmp. (Lesson 21 did not use
the pg21_* prefix lesson 20 asked for -- the names came from the experiment, not the convention.
**Lesson 22 should use pg22_* and the prefix convention is worth keeping.**) Harness scripts live
in /var/tmp/pglab (NOT the scratchpad -- the postgres user cannot read it).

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
