<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 14
resume-at: 15
paused-tracks: none
source-pin: Ubuntu source package postgresql-16 16.15-0ubuntu0.24.04.1, re-fetched and
  BLOB-VERIFIED per file on 2026-11-30 by the lesson 13 run. Lessons 07-13 all read this same
  release. Lesson 13 byte-verified ELEVEN files equal to upstream REL_16_15 =
  7d3e000c5961a544302072058a1184e9a588837b: varsup.c 334adac0, clog.c 4a431d58, transam.c
  7629904b, xact.c 91dbfcc0, slru.c 71ac70fb, transam/README 6de23787, clog.h d99444f0,
  transam.h f5af6d30, slru.h a8a424d9, procarray.c c81c32d0, lmgr/README.barrier f78e5ac8.
  Lessons 01-06 read upstream git trees: 01 @ddd468ca, 02 @3cde90ec, 03 @f2edf5dd,
  04 @f52d4051, 05 @126976a8, 06 @0019a1ec. RE-VERIFY THE PATCH SERIES AT EACH PART BOUNDARY:
  as of 2026-11-30 there are STILL 14 patches in debian/patches/series and the backend C files
  they touch are bufmgr.c, procsignal.c, postgres.c, pgstat_database.c, extension.c, dfmgr.c,
  guc_tables.c and llvmjit.c -- extract the +++/--- paths per file, never in bulk. THE NEXT
  BOUNDARY RE-VERIFICATION IS DUE AT PART IV (lesson 20); lessons 13 and 14 both re-ran the series
  check anyway and it was unchanged from 2026-11-28, 2026-11-29 and 2026-11-30. Lesson 14 added
  FOURTEEN more byte-verified files across EIGHT directory listings: procarray.c c81c32d0,
  snapmgr.c 681ca822, heapam_visibility.c a7160013, xid8funcs.c 09500e63, subtrans.c 62bb6101,
  varsup.c 334adac0, transam/README 6de23787, postinit.c 35aa077a, snapshot.h 583a667a,
  snapmgr.h 980d37a1, transam.h f5af6d30, proc.h e16ab4a2, procarray.h d8cae3ce,
  pg_lfind.h 59aa8245. WARNING FOR THE deb-src STEP: the usual
  `sed 's/^Types: deb$/Types: deb deb-src/'` guarded by `grep -q deb-src` DOES NOTHING, because the
  stanza comment in ubuntu.sources contains the string "deb-src" and the guard passes. Edit lines
  32 and 40 by number
previous-track: JanusGraph, 28 lessons 2026-10-30 .. 2026-11-26, capstone 2026-11-27; PR-candidate
  registers live on at tracks/janusgraph-registers.md (1-64, FROZEN) and
  tracks/janusgraph-registers-2.md (65-83, next free 84) and are NOT part of this track
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 14 shipped 2026-12-01; the next run takes lesson 15, hint bits.**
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

**The next item is lesson 15 — hint bits: why the first read after a commit writes, and what that
costs.** It is the first unchecked item and nothing was skipped: lessons 01-10 shipped 2026-10-20 to
2026-10-29, the track was paused for 29 days, then 11 on 2026-11-28, 12 on 2026-11-29, 13 on
2026-11-30 and 14 on 2026-12-01. All fourteen are indexed in the root [`README.md`](README.md).
**Lesson 14 was the second of Part III's seven; lesson 15 is the third, and Part III runs to
lesson 19.**

**Lesson 14 handed lesson 15 a fully loaded gun. Six things from it are operational:**

- **THE HINT-BIT CALL SITES ARE ALREADY ENUMERATED AND LESSON 15 SHOULD NOT RE-DERIVE THEM.** In
  `HeapTupleSatisfiesMVCC` (heapam_visibility.c:962-1147): two `SetHintBits` calls on the t_xmin
  side after `TransactionIdDidCommit(t_xmin)` (HEAP_XMIN_COMMITTED / HEAP_XMIN_INVALID), and three
  on the t_xmax side (HEAP_XMAX_COMMITTED, and HEAP_XMAX_INVALID twice). Lesson 14 taught the
  *ladder* and deliberately did not open `SetHintBits` itself, `MarkBufferDirtyHint`, or the
  checksum/wal_log_hints interaction. Those are lesson 15's whole subject.
- **THE JUSTIFICATION PARAGRAPH IS THE PLACE TO START, NOT THE CODE.** The header comment of
  `HeapTupleSatisfiesMVCC` (heapam_visibility.c:939-960) explains why hint bits are written *late*
  rather than eagerly: checking the true state "would require access to high-traffic shared data
  structures" and "it would not change the result of our visibility check anyway", and the old
  eager coding called `TransactionIdIsInProgress` per tuple "to no avail". Lesson 14 quoted it in
  §5; lesson 15 should start from it and from `storage/buffer/README` rule 4.
- **`storage/buffer/README` RULE 4 (hint bits need only a shared content lock) IS STILL UNSPENT
  AFTER LESSONS 10, 11, 12, 13 AND 14.** It is the oldest reservation in the track, five lessons
  old now. Lesson 15 is the lesson it was reserved for. Spend it.
- **Do not re-teach:** SnapshotData's field layout, GetSnapshotData's loop and its four skip rules,
  the `xmax = latestCompletedXid + 1` interlock from transam/README:246-294,
  `snapXactCompletionCount` / GetSnapshotDataReuse, XidInMVCCSnapshot's three-step test,
  `pg_lfind32`'s SIMD block, GetTransactionSnapshot's RC-vs-RR policy, SnapshotResetXmin and the
  RegisteredSnapshots pairing heap, or the 32,208-byte per-snapshot malloc. All taken in full with
  measurements.
- **`pg_subtrans` INTERNALS ARE STILL LESSON 16'S, BUT ITS COST IS NOW MEASURED.** Lesson 14
  measured the suboverflow cliff from the outside: 0 `Subtrans` `blks_hit` for a 1069-row scan
  against an unoverflowed snapshot, **69,984** against an overflowed one -- 65.5 SLRU page lookups
  per tuple, because nested SAVEPOINTs make the `SubTransGetTopmostTransaction` chain walk as deep
  as the nesting. Lesson 16 owns the page/entry arithmetic and `SubTransSetParent`; it should open
  with that number rather than re-measure it.
- **Use the `pg15_*` prefix for every throwaway table.** Lessons 11-14 all held the convention.

**Source provenance: the blob-SHA method is now standard, cheap and proven five runs deep.** Compute
`sha1("blob <len>NUL" + bytes)` locally and compare against upstream's, read out of
`mcp__github__get_file_contents` DIRECTORY listings with `fields:["name","sha"]` -- no upstream file
content enters the context. Lesson 14 verified FOURTEEN files across EIGHT listings. USE IT EVERY
RUN. Part III's boundary check is done; next due at Part IV (lesson 20).

**THE postgresql-16 CLUSTER IS PRE-INSTALLED IN THIS CONTAINER AND THIS IS THE BIGGEST TIME SAVER
AVAILABLE.** `which psql` found 16.15 already present on 2026-12-01 with cluster `16/main` existing
but **down**. `pg_ctlcluster 16 main start` brought it up in under two seconds and
`select version()` reported exactly `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)` -- the same build as the
source pin. Check for it before planning any install. `apt-get source postgresql-16` is still needed
separately for the source tree (33 MB, ~1 s) and for the patch-series check.

**Entry size. LESSON 14 OVERSHOT: 64 KB with a 17 KB digest**, against 56 KB (lesson 13), 64 KB
(12) and 46 KB (11). The 45-50 KB target has now been missed four runs running, which means the
target is either wrong or unenforced; treat it as unenforced and **cut during drafting, not after**
-- two trimming passes on lesson 14 removed only 3 KB from 68 KB because rewording does not shrink a
document, deleting sections does. The things that actually cost KB: per-function Sources
annotations (keep ONE LINE PER FILE -- lesson 14 did, and it was still 4.5 KB), three large Mermaid
diagrams (2.5 KB each; two is probably right), and worked measurement tables repeated in both the
section and the Hands-On. **The real constraint on a run is output**: every file pushed must be
emitted in full as a tool argument, so edit large pre-existing files **in place on local disk with
small scripted replacements** -- the root `README.md` index is one row per line, **edit the row, do
not rebuild the table.** Lessons 11-14 all did exactly that and it works.

**Reading this file is now ONE tool call again, not two.** The lesson 11 note was rotated out on
2026-12-01, taking TRACK.md from 81 KB to **~72 KB**, which is under the MCP tool-result token
limit. If it grows past ~80 KB again, `get_file_contents` fails and saves to a local file; the
recovery, confirmed on 2026-11-30 and used again on 2026-12-01 for the root README and for a
53 KB lesson document: the saved file is a 2-element JSON array, element `[1]['text']` is itself a
JSON string, and the content is at
`json.loads(d[1]['text'])['content'][1]['resource']['text']` -- clean, no `[Resource from github
at ...]` prefix to strip, byte count matches the blob size exactly. The root `README.md` (~56 KB)
still fails this way.

**Daily Diff procedure -- 12-01 AND 11-30 WERE BOTH UNPUBLISHED, AND THE ARCHIVE'S Latest WAS
BEHIND THE NEWEST UNCOVERED EDITION.** The front page `https://tdd.cat/` is a **floor, never a
ceiling**. Try `https://tdd.cat/{today}/`; then fetch **both** the front page and
`https://tdd.cat/archive/`; take the **maximum fetchable UNCOVERED** edition across all three. On
2026-12-01: `/2026-12-01/` and `/2026-11-30/` both returned `client_error`; the front page served
**2026-11-29 (42 stories)** and `/archive/` also named **2026-11-29 as Latest across 154
editions** -- but 11-29 was already covered by the 2026-11-30 run, so this run took **2026-11-28
(36 stories)**, which lesson 13's note had flagged as fetchable-and-uncovered. **Editions covered to
date: 11-08 through 11-29 inclusive.** 11-30 and 12-01 had still not published as of 03:4x UTC on
2026-12-01, so **11-30 onward are uncovered and 11-30 should be retried first.** The remaining
unspent single items are from the 2026-11-06 edition (two) and the 2026-11-18 edition (two).

**The sub-agent tail problem stays SOLVED: ask for a re-fetch at an offset.** There is **no
`WebFetch` tool in this environment**; pages are fetched through a sub-agent. On 2026-12-01 this
worked again: `/2026-11-28/` items 1-22 verbatim then 23-36 at offset 39964, 36/36 matching the
stated count, terminating on the page's own "End of Edition" line. **Always cross-check the
recovered count against the page's own stated figure, and never accept a summarised tail** -- on
2026-12-01 the model-extracted tail summary again miscounted the total (14 instead of 36) while
getting the titles right, and the sub-agent flagged it itself. **One resumed sub-agent handled all
six fetch batches this run** (tdd.cat x4, interdb, jnidzwetzki) and that is much cheaper than
spawning new ones.

**A JS-only page is a dead end, so pick a different deep-dive item rather than guessing.** The
2026-11-28 edition's most on-topic item (Locksmith, a PostgreSQL lock inspector in WASM) served
**110 bytes of head markup and no body** -- a client-rendered app. The digest said so explicitly and
deep-dived S3-FIFO instead, where the ACM DOI also refused but **the authors' reference
implementation on GitHub was readable with `get_file_contents`**, which is strictly better evidence
than a summary page. **When a paper will not fetch, read its code.**

**Sub-agents.** State the prohibition verbatim in every sub-agent prompt -- naming `curl`, `wget`,
`gh`, `git` and `raw.githubusercontent.com`, and instructing the sub-agent to report failure rather
than find another route. It was obeyed and reported on 2026-11-26, 11-27, 11-28, 11-30 and again on
2026-12-01 (one agent, five resumes, every report stating WebFetch-only compliance explicitly).

**Mermaid.** Render every diagram with `mmdc` before pushing and then inspect the rendered SVG: grep
it for a literal backslash-n (must be zero) and read the node labels back. All four of
2026-12-01's diagrams passed first time, zero backslash-n, every label reading back correctly.
Accumulated rules: quote every node label containing parentheses, commas, `->`, `|` or angle
brackets; **do not use numeric HTML entities such as `&#40;` for parentheses -- they render as
literal `&(`** (found 2026-11-27); use named entities such as `&lt;`, `&gt;` and `&amp;` for
comparisons and ampersands (`snapshot-&gt;xmin`, `freq &gt;= 2 ?`, `xid &lt; xmin` all rendered
correctly on 2026-12-01); never escape a quote inside a label, drop the inner quotes instead; a
semicolon inside a `sequenceDiagram` message is a statement separator, so use a comma; `<br/>`
works in both edge labels and ordinary node labels; `subgraph` labels with `[16]` subscripts or
`subxids.xids[n]` render fine when the whole label is quoted; `direction TB` inside a `subgraph`
works, and so does `direction LR` on the outer flowchart with a `subgraph direction TB` inside it
(confirmed 2026-12-01 in the Daily Diff's S3-FIFO diagram).

**MEASURING WITH A MULTI-SESSION psql HARNESS: TWO TRAPS THAT COST THIS RUN ABOUT AN HOUR, BOTH NOW
SOLVED.** Lesson 14 drove 4-6 concurrent `psql -At -q -X` processes over pipes.
(1) **The end-of-result marker MUST be `\echo <marker>`, never `select '<marker>'`.** A SELECT
marker deadlocks the harness the first time any statement errors inside a transaction block,
because the marker SELECT then fails with "current transaction is aborted" and the marker line never
arrives. `\echo` is a psql meta-command and prints regardless of transaction state. Three separate
hangs this run, all this cause.
(2) **A killed harness leaves `psql` children holding open transactions, and the NEXT run's
`DROP TABLE` blocks forever behind them on AccessExclusiveLock** -- which looks exactly like a hang
in session setup. Always start with `pkill -f "psql -At -q"` plus
`select pg_terminate_backend(pid) from pg_stat_activity where backend_type='client backend' and pid
<> pg_backend_pid()`.
(3) **`pg_stat_*` deltas around a single statement read as ZERO unless you wait.**
`pgstat_report_stat` bails out early if less than `PGSTAT_MIN_INTERVAL` = 1000 ms (pgstat.c:121)
has passed. Three attempts measured 0-against-0 before `sleep 1.6` + `pg_stat_clear_snapshot()` +
`stats_fetch_consistency = none` in the reading session made the signal appear. **This is a
general-purpose fix and applies to every future lesson that measures with `pg_stat_slru`,
`pg_stat_database` or `pg_statio_*`.**
(4) **Read `pg_stat_activity.backend_xmin` for a session FROM A DIFFERENT SESSION.** Querying it
from the backend under test takes a snapshot and sets the very field you are trying to observe.
The first version of lesson 14's E5 measured its own observer and showed the same value in every
row.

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
- [ ] 15 — Hint bits: why the first read after a commit writes, and what that costs
- [ ] 16 — Subtransactions: `pg_subtrans`, the subxid cache, and combo CIDs
- [ ] 17 — MultiXacts: `pg_multixact`'s offsets and members, member flags, and multixact freezing
- [ ] 18 — Freezing and wraparound: `relfrozenxid`, `datfrozenxid`, and the anti-wraparound VACUUM
- [ ] 19 — VACUUM: the two heap passes, the dead-TID store, and index bulk deletion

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
NOTE BLOCK POLICY (set 2026-10-12, lesson 27; carried into the PostgreSQL track 2026-10-19).
This block holds the scope and handover notes for the three most recent lessons only. Older notes
are not deleted: they are preserved verbatim in this file's own git history, and TRACK-ARCHIVE.md
records exactly which commit and blob to read for each archived range. Never drop a note without
adding its archive row first.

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

-- LESSON 12 (2026-11-29) AS TAUGHT ------------------------------------------------------------
Document: 2026/11/2026-11-29-postgres-tuple-locks-locktuple-protocol/README.md (single README,
64 KB, not split -- the four strengths, the delegated conflict table, the infomask encoding, the
multixact and the LockTuple protocol are one vertical slice, and the protocol only makes sense once
you know the lock lives in the tuple. 64 KB is 15 KB too long; see the entry-size note above).

SOURCE PROVENANCE, AND THE NEW METHOD: `apt-get source postgresql-16` for the sixth run in a row,
16.15-0ubuntu0.24.04.1, same build the cluster runs; deb-src had to be re-enabled again
(`sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/ubuntu.sources`, apt-get
update). Series is STILL 14 (unchanged from 2026-11-28) and the per-file check passed: access/heap/
README.tuplock, heapam.c, include/access/{heapam,htup_details,multixact}.h, storage/lmgr/lmgr.c,
access/transam/multixact.c, include/nodes/lockoptions.h, include/storage/lock.h and
executor/nodeLockRows.c are ALL UNTOUCHED.
*** AND THEN THE STRONGER CHECK, WHICH IS THE METHODOLOGICAL FINDING OF THE RUN: git blob SHAs
computed locally (sha1("blob <len>\0" + bytes)) and compared against upstream's, read out of
mcp__github__get_file_contents DIRECTORY LISTINGS with fields:["name","sha"] -- no file content
enters the context. SIX FILES MATCHED upstream REL_16_15 = 7d3e000c5961a544302072058a1184e9a588837b
BYTE FOR BYTE: README.tuplock 16f7d78b, heapam.c b2516535, heapam.h edf8ec69, htup_details.h
e01f4f35, multixact.h 246f757f, lmgr.c 682ebcdb. Two tool calls for two whole directories. This is
strictly better than inferring identity from a patch list AND it yields the permalinks the Sources
section needs. USE IT EVERY RUN. ***
Files read IN FULL: access/heap/README.tuplock (233 lines). Read in part: access/heap/heapam.c
(10,793 lines: tupleLockExtraInfo at 144-173, the LOCKMODE_from_mxstatus / TUPLOCK_from_mxstatus /
LockTupleTuplock macros at 175-189, MultiXactStatusLock[] at 224-232, get_mxact_status_for_lock at
4330, heap_lock_tuple's first_time block at 4484-4557, the four require_sleep escape hatches at
4560/4642/4666/4709, the wait dispatch at 4764-4830, XLOG_HEAP_LOCK + out_locked/out_unlocked +
UnlockTupleTuplock at 5035-5065, heap_acquire_tuplock at 5080, DoesMultiXactIdConflict at
7682-7750), include/access/htup_details.h (811 lines: 187-272), include/access/multixact.h (165
lines: 36-66), include/nodes/lockoptions.h (341-line heapam.h was skimmed; lockoptions 21-59),
storage/lmgr/lmgr.c (1308 lines: LockTuple/ConditionalLockTuple/UnlockTuple 563-612,
XactLockTableWait 648-737), access/transam/multixact.c (3601 lines: MultiXactIdExpand 453-512),
include/storage/lock.h (SET_LOCKTAG_TUPLE 217-224).

*** THIS RUN HAD A CLUSTER AND EVERY number is measured. *** PostgreSQL 16.15
(Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, gcc 13.3.0, Linux 6.18, ext4, 2 vCPU / 8 GB RAM, ~31 GB
free. shared_buffers 128 MB, block_size 8192, deadlock_timeout 1000 ms, max_locks_per_transaction
64, wal_level replica, log_lock_waits OFF (not needed this run). Extension: pageinspect ONLY.
Database `pg12lab`.
ENVIRONMENT FACTS, ALL REUSABLE:
(a) Recipe C again, FIFTH run in a row: pg_lsclusters showed "16 main" present and DOWN,
    `pg_ctlcluster 16 main start` was the ONLY setup step. CHECK pg_lsclusters FIRST, ALWAYS.
(b) *** THE SINGLE MOST USEFUL HARNESS FINDING: FOR A 2-SESSION CONFLICT TEST YOU DO NOT NEED THE
    TWO-FIFO RIG. A backgrounded `psql -c "BEGIN; <lock>; SELECT pg_sleep(N); COMMIT;" &` as the
    holder, plus `psql -c "SET lock_timeout='1200ms'; BEGIN; <lock>; COMMIT;"` as the tester, with
    a timeout read as CONFLICT, measured the WHOLE 16-cell matrix in one shell loop. Much simpler
    than lesson 11's fifo rig, which is still the right tool when you need an exact INTERLEAVING
    rather than just a conflict verdict. ***
(c) Scripts must live in /var/tmp/lab chmod 777 AND be chown'd to postgres (`chown postgres x.sh;
    sudo -u postgres bash /var/tmp/lab/x.sh`). The scratchpad path is NOT readable by postgres.
(d) *** pg_control_checkpoint() IS STALE UNTIL YOU CHECKPOINT. next_multixact_id / next_multi_offset
    come from the last checkpoint RECORD, not live shared memory. Reading them without a CHECKPOINT
    before and after makes a multixact experiment look like it consumed NOTHING (it reported
    next_mxid=1 while mxid 8 existed). CHECKPOINT; read; work; CHECKPOINT; read. ***
(e) No debug symbols still (postgresql-16-dbgsym not in the Ubuntu 24.04 archive, lesson 09's
    finding holds) -- AND THIS LESSON DID NOT NEED ONE, see the pg_locks trick below.

TOOK, and must not be re-taught:
- *** THE HEADLINE: THERE IS NO TUPLE-LOCK CONFLICT TABLE IN THE SOURCE. README.tuplock prints a
  4x4 triangle but no such array exists. tupleLockExtraInfo[] (heapam.c:144-173) maps the four
  LockTupleModes onto FOUR HEAVYWEIGHT MODES -- AccessShareLock, RowShareLock, ExclusiveLock,
  AccessExclusiveLock -- and DoLockModesConflict() (lesson 11's conflictTab) answers every
  question. Call sites: heapam.c:5441 (test_lockmode_for_conflict) and 7721
  (DoesMultiXactIdConflict). ***
- *** AND THE STRUCTURAL PAYOFF, WHICH DISCHARGES LESSON 11'S NON-MONOTONE FINDING: the four chosen
  masks NEST. 0x100 (AccessShare) subset 0x180 (RowShare) subset 0x1fc (Exclusive) subset 0x1fe
  (AccessExclusive). So the tuple-lock hierarchy IS a genuine total order
  KEY SHARE < SHARE < NO KEY UPDATE < UPDATE, carved out of a table that has none, by skipping
  exactly modes 3,4,5,6 -- the ones whose masks do not nest. Expanding the nesting reproduces
  README's triangle cell for cell. COROLLARY: the numeric `TUPLOCK_from_mxstatus(m) >= mode`
  comparison at heapam.c:4490 IS SOUND HERE, where lesson 11's structurally identical
  `(mode) < ShareUpdateExclusiveLock` in EligibleForRelationFastPath was only a happy accident.
  Same idiom, two layers apart, legitimate once. ***
- *** THE MEASUREMENT TRICK WORTH MORE THAN THE LESSON: tupleLockExtraInfo[].hwlock IS READABLE OUT
  OF pg_locks WITH NO DEBUGGER. A blocked tuple-lock waiter's pg_locks row has locktype='tuple' and
  mode = the heavyweight mode it asked for. Four runs gave AccessShareLock / RowShareLock /
  ExclusiveLock / AccessExclusiveLock in order, i.e. the array, read from a catalog view. Generalise
  this: ANY static table that feeds a LOCKMODE is observable this way. ***
- THE 16-CELL CONFLICT MATRIX, MEASURED LIVE, 16/16 matching README.tuplock and docs Table 13.3.
  Symmetric and monotone.
- *** LESSON 10'S AND 11'S WAIT-EVENT IOU IS NOW FULLY PAID, AND THE ANSWER IS A DIVISION OF LABOUR:
  `Lock | transactionid` IS THE ONE BACKEND AT THE HEAD OF THE LINE (it HOLDS LOCKTAG_TUPLE,
  granted, and waits on LOCKTAG_TRANSACTION ShareLock, not granted); `Lock | tuple` IS EVERYONE
  QUEUED BEHIND IT. Measured at 1:8 in a single pg_locks+pg_stat_activity snapshot: pid 1058 holds
  transactionid|ExclusiveLock on its own xid (XactLockTableInsert); pid 1062 holds
  tuple|AccessExclusiveLock granted AND transactionid|ShareLock NOT granted; pids 1067-1095 want
  tuple|RowShareLock, 8 of them, not granted. page=0 tuple=8 -- lesson 11's physical address,
  attributed. ***
- *** AND IT EXPLAINS LESSON 11'S EXERCISE 4 EXACTLY: with only TWO participants neither ever queues
  for a ticket a third party holds, so both deadlock edges are LOCKTAG_TRANSACTION and no tuple edge
  exists. TUPLE EDGES REQUIRE THREE OR MORE CONTENDERS FOR ONE ROW. ***
- XactLockTableWait (lmgr.c:689-725) is `LockAcquire(ShareLock)` IMMEDIATELY FOLLOWED BY
  `LockRelease` ON THE NEXT LINE, return value discarded. The heavyweight manager is being used as
  A CONDITION VARIABLE WITH A 4-BILLION-ELEMENT NAMESPACE AND FREE DEADLOCK DETECTION. The for(;;)
  around it is the subtransaction fixup: SubTransGetTopmostTransaction + pg_usleep(1000L) from the
  second iteration on.
- THE TWO LEVELS AND WHY: README.tuplock's capacity argument (locks can't live in shared memory --
  lesson 11 bisected the pool at ~12,900 entries) and its FAIRNESS argument for level 2, which is
  the ONLY reason LockTuple exists. The 4-line protocol quoted. "at most one tuple-level lock will
  be held or awaited per backend at any time" is enforced STRUCTURALLY by UnlockTupleTuplock at
  heapam.c:5062 running on every exit path before return -- not by a counter.
- THE FOUR require_sleep ESCAPE HATCHES (heapam.c:4560 KeyShare/!KEYS_UPDATED, 4642
  Share/LOCKED_ONLY/!EXCL, 4666 NoKeyExclusive/!DoesMultiXactIdConflict, 4709 sole plain locker) and
  the TWO DELIBERATE QUEUE-SKIPS: skip_tuple_lock on upgrade (heapam.c:4501, justified in
  README.tuplock as deadlock avoidance -- an upgrader JUMPS THE QUEUE) and the first_time
  already-strong-enough switch, whose LockTupleExclusive case has to read HEAP_KEYS_UPDATED out of
  t_infomask2 inside a lock-strength test.
- *** THE ENCODING, MEASURED WITH pageinspect: HEAP_LOCK_MASK IS 0x0050 -- TWO NON-ADJACENT BITS
  (0x10 KEYSHR, 0x40 EXCL) -- AND BIT-VALUE ORDER IS NOT STRENGTH ORDER. 0x10 KEY SHARE (weakest),
  0x50 SHARE (= BOTH bits, the 4th code point), 0x40 EXCL, 0x00 none-or-pg_upgraded. Rows 11-14 of
  pg12_t under the four strengths: t_infomask 0x192 / 0x1d2 / 0x1c2 / 0x1c2. FOR UPDATE AND FOR NO
  KEY UPDATE ARE BYTE-IDENTICAL IN t_infomask; the ONLY difference in the entire tuple is
  HEAP_KEYS_UPDATED 0x2000 in t_infomask2 (numerically the same value as HEAP_UPDATED 0x2000 in
  t_infomask, different word). t_xmax = 776, the LOCKER's xid, in the field a deleter would use;
  HEAP_XMAX_LOCK_ONLY 0x80 is the only separator. *** AND: t_ctid POINTS AT EACH ROW'S OWN LINE
  POINTER ON ALL FOUR -- A LOCK CREATES NO NEW TUPLE VERSION. That is the one row-level write in
  PostgreSQL that is a true in-place update of a live tuple. ***
- MultiXactStatus is SIX values (multixact.h:40-53), not four, because a multi can hold an UPDATER;
  ISUPDATE_from_mxstatus is just `status > MultiXactStatusForUpdate`. The round trip is two tables:
  tupleLockExtraInfo[].lockstatus/.updstatus out (get_mxact_status_for_lock elog(ERROR)s on the two
  -1 cells) and MultiXactStatusLock[] back, 6 -> 4 and LOSSY BY DESIGN -- an updater and a locker at
  the same strength collapse, because for conflict purposes they are the same. The ISUPDATE
  distinction survives only in DoesMultiXactIdConflict, which ignores an ABORTED UPDATER but demands
  TransactionIdIsInProgress for a mere locker (heapam.c:7724-7735).
- *** MULTIXACT FORMATION MEASURED: three lockers (2 keysh + 1 sh) on pg12_t row 5 gave t_xmax = 8,
  mask 0x11d2, is_multi t, lockbits 0x50, and pg_get_multixact_members('8') = {777 keysh, 778 keysh,
  779 sh}. LIVE XIDS WERE 777-779, SO t_xmax=8 IS A MULTIXACTID FROM A SEPARATE COUNTER THAT IS
  ALSO A PERFECTLY PLAUSIBLE FROZEN-ERA XID. One 32-bit field, two namespaces, one discriminator
  bit. The lockbits are the STRONGEST MEMBER's strength -- a conservative summary that is never
  weakened as members finish, which is why the cheap infomask tests are documented as "useful when
  the XMAX is not a MultiXactId" and why the contended case always falls through to the member
  scan. Cost of a stale summary is WORK, not a wrong answer. ***
- *** THE QUADRATIC RESULT, AND IT IS THE BEST PRODUCTION-RELEVANT FINDING OF THE LESSON:
  MULTIXACT MEMBER CONSUMPTION IS N(N+1)/2 - 1. MultiXactIdExpand (multixact.c:453-512) DOES NOT
  APPEND -- it reads every existing member, builds an array one longer, and calls
  MultiXactIdCreateFromMembers, i.e. A BRAND-NEW MULTIXACT EVERY TIME. MEASURED: 8 sessions taking
  FOR KEY SHARE on ONE row consumed 7 MULTIXACT IDS AND 35 MEMBER SLOTS (next_mxid 32->39,
  next_member_offset 107->142) where a single 8-member multi would be 1 id and 8 slots. 35 =
  2+3+4+5+6+7+8 exactly. SO WHAT EXHAUSTS pg_multixact/members IS THE WIDTH OF THE WIDEST CONTENDED
  ROW, SQUARED -- not the transaction rate. 100 concurrent FK checks on one row = 99 ids and 5,049
  slots. NOTHING COUNTS THIS; next_multi_offset moves and nothing attributes the movement. ***
- *** THE NEGATIVE RESULT, AND IT CONTRADICTS THE PLAIN READING OF README.tuplock: THE
  ANTI-STARVATION GUARANTEE DOES NOT COVER NON-CONFLICTING LOCKERS. README says "a steady stream of
  share-lockers can easily block an exclusive locker forever" and that LockTuple prevents it -- but
  the qualifier "if there is any conflict" tests against THE XMAX ALREADY RECORDED IN THE TUPLE, not
  against the queue. An incoming FOR KEY SHARE at a tuple whose lockers are all non-key-updating
  hits the escape hatch at heapam.c:4582 and RETURNS BEFORE heap_acquire_tuplock IS REACHED, so it
  CANNOT queue behind the waiting exclusive locker. MEASURED: incumbent FOR KEY SHARE holding 8 s,
  one FOR UPDATE waiter holding tuple|AccessExclusiveLock, then 8 FOR KEY SHARE arrivals at 250 ms
  intervals -> ZERO backends on Lock|tuple, FOUR weak lockers holding the row simultaneously, the
  multixact grown to NINE members, and the FOR UPDATE acquired LAST at +4.604 s after the whole
  stream. Change the incumbent to FOR NO KEY UPDATE (so HEAP_XMAX_EXCL_LOCK is set and the incoming
  FOR SHAREs genuinely conflict) and the mechanism works as advertised: 8 waiters on Lock|tuple, the
  exclusive locker first out. THE GUARANTEE IS CONDITIONAL ON THE RECORDED XMAX CONFLICTING WITH THE
  ARRIVING REQUEST, AND AN FK WORKLOAD IS PRECISELY THE CASE WHERE IT DOES NOT. Honest limit: 9
  contenders on 2 vCPU, and the acquisition timestamps come from separate shell processes so their
  mutual order resolves only to ~1 ms -- THE WAIT-EVENT COUNTS ARE THE STRONG EVIDENCE, the ordering
  is corroboration. ***
- *** WAL COST, MEASURED AND THEN CONFIRMED WITH pg_waldump: ONE XLOG_HEAP_LOCK RECORD PER LOCKED
  ROW, NOT PER PAGE. 54 bytes, 56 after 8-byte alignment. 1,000 rows: FOR SHARE / FOR NO KEY UPDATE
  / FOR UPDATE all 56,208 bytes (56.2 B/row) -- STRENGTH DOES NOT MATTER, it is the same record with
  different infobits. A PLAIN SELECT OVER THE SAME ROWS: 0 BYTES. The 148.2 B/row outlier on the
  first pass was FULL-PAGE IMAGES after the CHECKPOINT and vanished on every later pass: 5 rows on
  one page cost 8,544 bytes right after a checkpoint (first record 59/8231 with FPW) and 320 bytes
  for the next 5 rows on the SAME page with no checkpoint between. pg_waldump prints the encoding
  by name: `infobits: [LOCK_ONLY, EXCL_LOCK, KEYS_UPDATED]`. THE DOCS SAY LOCKING "MIGHT CAUSE A
  DISK WRITE"; THIS IS THE NUMBER. ***
- FK CHECK = FOR KEY SHARE, MEASURED: one child INSERT left lockbits 0x10 / lock_only t on the
  parent row; `UPDATE parent SET hits=hits+1` (non-key) PASSED with no block; `UPDATE parent SET
  id=99` (key) BLOCKED with "ERROR: canceling statement due to lock timeout / CONTEXT: while
  updating tuple (0,2)" -- and note (0,2) not (0,1), because the non-key UPDATE had already made a
  second version in the page (lesson 07's HOT chain). 2,000 FK-checked child inserts on one hot
  parent row = 267,344 WAL bytes and the parent's xmax became a multixact.
- Commit 0ac5ad51 "Improve concurrency of foreign key locking" (Alvaro Herrera, 2013-01-23, 107
  files, +6,036/-1,500) FETCHED THIS RUN via the pgsql-committers announcement; it is the design
  document. Quoted: the two new modes and "the whole point of this patch"; that multixacts must now
  persist across crashes because they can represent updates; that HeapTupleSatisfies routines "might
  need to look up MultiXact values (i.e. possibly do pg_multixact I/O)" -- SO A VISIBILITY CHECK CAN
  NOW DO I/O, WHICH IT COULD NOT BEFORE 9.3, AND THAT IS LESSON 14'S INHERITANCE; and that locking a
  previously-updated tuple marks future versions too, with "as many [WAL records] as updated copies
  of the tuple there exist."
- LOCKTAG_TUPLE IS A LOCK ON A SLOT, NOT A ROW, and is correct ONLY because its lifetime is one
  heap_lock_tuple call -- the retry loop re-reads the tuple and takes a NEW ticket at the new
  address if the row moved. Lesson 11's physical-address problem statement is thereby RESOLVED, not
  by fixing the tag but by bounding its lifetime.
- HEAP_LOCKED_UPGRADED() is 2013 scar tissue still in the hot path: IS_MULTI + LOCK_ONLY + NEITHER
  lock bit means a 9.2-era share lock that came through pg_upgrade, and DoesMultiXactIdConflict
  returns false for it at line 7690 BEFORE READING A SINGLE MEMBER.

NOT VERIFIED THIS RUN, stated as such in the lesson: heap_lock_updated_tuple_rec() was READ, NOT
EXECUTED (the one-record-per-surviving-version claim is quoted from the commit message, not
measured); the skip_tuple_lock upgrade path was never reached; and InplaceUpdateTupleLock --
README.tuplock's last three sections, where systable_inplace_update_begin() uses LOCKTAG_TUPLE on
pg_class/pg_database rows as an alias for ExclusiveLock -- is A SECOND, UNRELATED USER OF THE SAME
LOCK TAG and was not touched at all. That last one is worth knowing because those acquire and
release per row OUTSIDE heap_lock_tuple, which complicates the tidy "one tuple lock per backend"
story.

NO SYLLABUS REVISION THIS RUN. Lesson 12's title was taught exactly as written -- the four
strengths, the conflict table (whose real answer is that it is delegated), and the
LockTuple/XactLockTableWait protocol -- plus the two things lesson 11's handover assigned by name
(LOCKTAG_TUPLE's physical address, and the Lock|tuple / Lock|transactionid split). Part II is
closed. Lesson 13's title needs no change. The Part III/IV boundary (lesson 20) is where the next
patch-series re-verification is due, since lesson 12 did Part III's early.

OPEN ITEMS HANDED FORWARD, in priority order:
(1) *** MEASURE THE UPDATE-CHAIN WAL MULTIPLIER. Hold a repeatable-read snapshot to stop pruning,
    update one row N times from separate committed transactions, then FOR KEY SHARE it and count
    XLOG_HEAP_LOCK records with pg_waldump. Expect N. This is the cheapest high-value experiment
    available (one hour, no rebuild) and it closes the one quoted-not-measured claim in lesson 12.
    Fits lesson 13 or 15. *** [LESSON 13 FOUND THIS ESTIMATE WRONG AND REASSIGNED THE ITEM TO
    LESSON 33 -- see lesson 13's NOT VERIFIED (4).]
(2) INSTRUMENT MULTIXACT EXPANSION RATE. next_multi_offset moves and nothing attributes it. This is
    now the FOURTH instance of the same accounting gap: lesson 09's GetVictimBuffer retries, lesson
    10's skipped cleanup locks, lesson 11's wasted DeadLockChecks, and this. FOUR IS NOT A PATTERN,
    IT IS A THESIS -- a pg_stat_database patch adding counters for work-done-vs-work-useful across
    these four sites would be a coherent, bounded first contribution, and lesson 12's quadratic
    result is the strongest motivating case. [LESSON 13 ADDED A FIFTH SITE; see its open item (2).]
(3) QUANTIFY THE STARVATION PROPERLY. Parameterise arrival rate lambda for the FOR KEY SHARE stream
    and measure the FOR UPDATE wait-time distribution against it. Prediction: wait time diverges as
    the mean inter-arrival gap approaches the mean hold time, with NO queue visible in
    pg_stat_activity at any point. This is a real, defensible bug report if it holds.
(4) REACH skip_tuple_lock AND SEE IF AN UPGRADER OVERTAKES A WAITING EXCLUSIVE LOCKER. Needs a
    three-party interleaving and the two-fifo rig. If it does overtake, that is a SECOND fairness
    hole with a different cause from (3).
(5) THE 40 ms SAMPLING FLOOR, NOW BLOCKING THREE LESSONS (10, 11, 12). -DLWLOCK_STATS or eBPF on
    TRACE_POSTGRESQL_LWLOCK_*; both need a rebuild. Lessons 22-23 will need it too.
(6) Carried unchanged from lesson 11: confirm the partition assignment is content-addressed (needs a
    compiled probe calling LockTagHashCode); force a genuine DS_SOFT_DEADLOCK and catch the
    reordering; measure FastPathTransferRelationLocks vs max_connections; decide whether
    maxPossibleConstraints exhaustion is reachable.
(7) For lesson 15: rule 4 of storage/buffer/README (hint bits need only a shared content lock) is
    STILL unspent -- lessons 10, 11 and 12 all left it. Lesson 15 is three lessons away; it is now
    the oldest unspent reservation in the track.

Throwaway tables left by this run (cluster does not persist; names listed only to avoid collisions
within a future run), all correctly prefixed: pg12_t, pg12_wal, pg12_mx, pg12_parent, pg12_child, in
database `pg12lab`. Lesson 13 should use pg13_*.

-- LESSON 13 (2026-11-30) AS TAUGHT ------------------------------------------------------------
Document: 2026/11/2026-11-30-postgres-xid-assignment-pg-xact/README.md (single README, 56 KB, not
split -- the counter, the two bits and the SLRU that stores them are one vertical slice, and the
crashed-vs-rolled-back result only lands once you have both the allocator and the encoding).

SOURCE PROVENANCE: `apt-get source postgresql-16` for the seventh run in a row,
16.15-0ubuntu0.24.04.1, same build the cluster runs; deb-src had to be re-enabled again
(`sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/ubuntu.sources`, apt-get
update). Series STILL 14, unchanged from 11-28 and 11-29, and the per-file check passed. THEN THE
BLOB CHECK, ELEVEN FILES, ALL MATCHING upstream REL_16_15 = 7d3e000c5961a544302072058a1184e9a588837b
BYTE FOR BYTE: varsup.c 334adac0, clog.c 4a431d58, transam.c 7629904b, xact.c 91dbfcc0, slru.c
71ac70fb, transam/README 6de23787, clog.h d99444f0, transam.h f5af6d30, slru.h a8a424d9,
procarray.c c81c32d0, lmgr/README.barrier f78e5ac8. FOUR directory listings
(access/transam, include/access, storage/ipc, storage/lmgr), no file content in context.
Files read IN FULL: include/access/clog.h (63 lines), include/access/transam.h (375 lines). Read in
part: access/transam/varsup.c (678 lines: GetNewTransactionId 49-255, ReadNextFullTransactionId
260-270, AdvanceNextFullTransactionIdPastXid 276-300, SetTransactionIdLimit 344-424),
access/transam/clog.c (1028 lines: macros 47-82, TransactionIdSetTreeStatus 112-227,
set_status_by_pages 235-265, TransactionIdSetPageStatus 267-330, ...Internal 332-396,
TransactionGroupUpdateXidStatus 398-561, TransactionIdSetStatusBit 563-620, TransactionIdGetStatus
622-661, CLOGShmemBuffers 663-700, ExtendCLOG 830-859, TruncateCLOG 862-911, CLOGPagePrecedes
913-935), access/transam/transam.c (405 lines: 30-300), access/transam/xact.c (6279 lines:
GetTopTransactionId/GetCurrentTransactionId and IfAny variants 405-475, AssignTransactionId
616-770), access/transam/slru.c (1615 lines: SlruFileName 60-95 and the segno arithmetic),
include/access/slru.h (174 lines: 16-50), access/transam/README (913 lines: 246-300),
storage/ipc/procarray.c (5263 lines: 70, 1510-1535), storage/lmgr/README.barrier (197 lines:
120-136).

*** THIS RUN HAD A CLUSTER AND EVERY number is measured. *** PostgreSQL 16.15
(Ubuntu 16.15-0ubuntu0.24.04.1), x86_64, Linux 6.18, ext4, 2 vCPU / 8 GB RAM, ~31 GB free.
shared_buffers 128 MB = 16,384 blocks => 32 CLOG buffers, block_size 8192,
autovacuum_freeze_max_age 200000000, wal_level replica, synchronous_commit on. NO EXTENSIONS
REQUIRED AT ALL (not even pageinspect). Database `pg13lab`.
ENVIRONMENT FACTS, ALL REUSABLE:
(a) Recipe C again, SIXTH run in a row: pg_lsclusters showed "16 main" present and DOWN,
    `pg_ctlcluster 16 main start` was the ONLY setup step. CHECK pg_lsclusters FIRST, ALWAYS.
(b) *** THE HARNESS FINDING OF THE RUN: A plpgsql PROCEDURE WITH `COMMIT` INSIDE THE LOOP IS THE
    XID-BURNING TOOL. `CREATE PROCEDURE pg13_burn(n int) ... FOR i IN 1..n LOOP PERFORM
    pg_current_xact_id(); COMMIT; END LOOP;` then `CALL pg13_burn(1200000)`. 125,082 xids/s for
    33k, 146,127 xids/s for 1.2M, server-side, no shell loop. This is how you reach a page or
    segment boundary, or overflow a 32-page SLRU, in seconds. DO is not enough -- it must be a
    PROCEDURE, because only CALL permits transaction control. ***
(c) *** nextXid IS READABLE FROM SQL WITH NO EXTENSION: `pg_snapshot_xmax(pg_current_snapshot())`.
    Sample it before and after a statement to get its exact xid consumption. This is how the §2
    table was built and it needs no debugger, no pageinspect, no pg_control. ***
(d) *** pg_read_binary_file('pg_xact/0000', offset, 1) READS THE CLOG BYTE DIRECTLY and works for
    any file under the data directory as superuser. THE OFFSET IS page*8192 + byteno, NOT byteno --
    forgetting the page term silently returns a different byte and cost this run two wrong
    readings. CHECKPOINT first or the page is still only in the SLRU buffer. ***
(e) *** TO GET A BACKGROUNDED psql's xid, READ pg_stat_activity.backend_xid FROM ANOTHER SESSION.
    Its stdout is buffered and `kill -9` discards it -- the first attempt got empty strings. ***
(f) `kill -9` on a backend takes the WHOLE postmaster into crash-restart (~8 s here, "redo done at"
    in the log). That is the cheap way to produce a crashed-but-not-aborted xid.
(g) Scripts must live in /var/tmp/lab chmod 777 AND be chown'd to postgres. ALSO: anything calling
    `pg_ctlcluster` must run as ROOT, not via `sudo -u postgres` -- splitting one script into a
    postgres half and a root half cost a wasted run.
(h) `ORDER BY datfrozenxid` FAILS ("could not identify an ordering operator for type xid"). Cast:
    `datfrozenxid::text::bigint`. Same for arithmetic on xid in SQL.
(i) Bit decoding in SQL needs explicit int casts: `(get_byte(...) >> bshift) & 3` errors with
    "operator does not exist: integer >> bigint" if bshift came from an xid expression.

TOOK, and must not be re-taught:
- *** THE HEADLINE, AND IT IS A MEASURED NEGATIVE: TRANSACTION_STATUS_IN_PROGRESS (0x00) MEANS BOTH
  "RUNNING" AND "CRASHED", PERMANENTLY, AND THE TWO ARE BYTE-IDENTICAL. xid 33765 did an explicit
  ROLLBACK -> bits 10. xid 33766 was `kill -9`'d mid-transaction -> bits 00 after crash recovery,
  forever. BOTH share byte 0x09 at file offset 8441 (page 1, byte 249) with xid 33764 committed
  (01) and 33767 unassigned (00). pg_xact_status() reports BOTH as 'aborted' -- that answer is
  DERIVED (not in ProcArray + not committed => aborted), not stored. Two consequences: crash abort
  costs ZERO writes, and no visibility check can use clog alone. THAT IS LESSON 14'S PREMISE AND IT
  IS NOW MEASURED RATHER THAN QUOTED. transam.c:181-185's comment says it; this run proved it. ***
- *** THE BYTE, PREDICTED THEN READ: align nextXid to a multiple of 4 (landed on 756), run
  commit/rollback/commit/rollback, CHECKPOINT, read ONE byte at offset 189 -> 0x99 = 0b10011001,
  decoding to COMMITTED/ABORTED/COMMITTED/ABORTED for 756/757/758/759 in bindex order. Byte at
  page-1 offset 8192 (xids 32768-32771) read 0x55 = four commits. FOUR TRANSACTIONS' ENTIRE DURABLE
  FATE IS ONE BYTE, and hex prints it backwards relative to xid order. ***
- LAZY ASSIGNMENT, MEASURED AS A TABLE (nextXid delta per statement, each autocommit):
  SELECT 1 = 0; SELECT count(*) = 0; FOR SHARE = 1; FOR UPDATE = 1; UPDATE one row = 1;
  *** UPDATE matching ZERO rows = 0 and DELETE matching ZERO rows = 0 *** (the xid is taken per
  MODIFIED TUPLE inside heap_update/heap_delete, not per statement that could modify one);
  CREATE TEMP TABLE = 2; VACUUM = 0; VACUUM FREEZE = 0; ANALYZE = 1; SET = 0;
  *** BEGIN; LOCK TABLE; COMMIT = 1 *** (AccessExclusiveLock must be logged for the standby at
  wal_level>=replica, and that record needs an xid); pg_current_xact_id() = 1; INSERT+ROLLBACK = 1;
  CHECKPOINT = 0; 200 separate read-only psql sessions = 0.
  The VACUUM = 0 is a property of THIS table (nothing to truncate), NOT of VACUUM -- varsup.c's own
  comment at 368-377 warns it needs one if it truncates at wal_level!=minimal. NOT CONSTRUCTED.
- WAL: *** 200 read-only transactions = EXACTLY 0 BYTES *** (first measurement said 7,936 bytes =
  39.7/txn, which was AUTOVACUUM on a table that had just taken 335k inserts; with
  autovacuum='off' it is 0. ALWAYS DISABLE AUTOVACUUM BEFORE MEASURING A WAL FLOOR.) 10,000
  xid-only transactions = 393,296 bytes = 39.3 bytes/xact, the bare XLOG_XACT_COMMIT floor.
- *** pg_xact COSTS 0.25 BYTES/XACT OF DISK AND 0.00092 BYTES/XACT OF WAL. Burning 33,000 xids
  across the page-0/1 boundary produced EXACTLY ONE pg_waldump line: `rmgr: CLOG len 30/30, tx: 0,
  desc: ZEROPAGE page 1`. tx: 0 BECAUSE ExtendCLOG RUNS INSIDE GetNewTransactionId BEFORE THE XID
  IS PUBLISHED TO MyProc -- the zeroing is attributed to nobody. File grew 8192 -> 16384 at the
  same instant: SLRU segments extend ONE PAGE AT A TIME, not preallocated. ***
- THE SLRU GEOMETRY, CONFIRMED FROM THE FILESYSTEM: CLOG_XACTS_PER_PAGE = 8192*4 = 32,768;
  SLRU_PAGES_PER_SEGMENT = 32; so 262,144 bytes = 256 KB = 1,048,576 xids per file -- pg_xact/0000
  stopped at EXACTLY 262144 and 0001 opened. Whole space = 1 GB across 4,096 files. CLOGShmemBuffers
  = Min(128, Max(4, NBuffers/512)) = 32 here; you need shared_buffers >= 64 GB to reach the cap.
- *** THE SLRU BEHAVES AS A WRITE BUFFER, NOT A CACHE, AND pg_stat_slru PROVES IT WITH NO DEBUGGER:
  over 1.2M xids, Xact blks_zeroed 10->47 (37 new pages for 1.2M xids = 36.6, matches), blks_hit
  681,008->1,881,008, blks_read 4->4, blks_written 2->8. Then pg_xact_status(756) -- an xid 1.5M
  behind, so page 0 cannot be resident -- moved blks_read 4->5, and pg_xact_status(757) on the SAME
  page moved it 0. ONE READ PER COLD PAGE, 1.88M HITS AGAINST 5 READS LIFETIME. Reads only miss for
  OLD xids, which is exactly the workload freezing exists to delete. GENERALISE: pg_stat_slru is the
  observability surface for all six SLRUs and needs no extension. ***
- THE WRAPAROUND ARITHMETIC, PREDICTED THEN READ BACK FROM THE SERVER: wrap = oldest + 0x7FFFFFFF,
  stop = wrap - 3,000,000, warn = wrap - 40,000,000, vac = oldest + autovacuum_freeze_max_age. With
  all four DBs at datfrozenxid 722: predicted wrap 2147484369; `log_min_messages=debug1` + restart
  printed "transaction ID wrap limit is 2147484369, limited by database with OID 1". EXACT MATCH.
  OID 1 = template1 is just catalog scan order when all DBs tie -- do not go hunting in it.
  *** THE 3M STOP MARGIN IS SIZED IN SLRU SEGMENTS (91.5 pages, just under three), per varsup.c's
  own comment, and at this box's measured 146k xids/s it is TWENTY SECONDS of headroom. ***
- THE ASSIGNMENT PATH'S TWO CORRECTNESS ORDERINGS, both from varsup.c's own comments: ExtendCLOG/
  ExtendCommitTs/ExtendSUBTRANS run BEFORE FullTransactionIdAdvance ("We cannot assign more XIDs
  until there is CLOG space for them", 181-186), and the ProcArray store happens INSIDE XidGenLock
  (transam/README:280-284: otherwise latestCompletedXid could pass an xid not yet visible in the
  ProcArray). The wraparound-warning path RELEASES XidGenLock before get_database_name() and
  re-reads nextXid on re-acquire (162-166); the autovac signal is throttled to (xid % 65536) == 0.
- THE FOUR-LAYER WRITE PATH: TransactionIdCommitTree/AbortTree (transam.c:240/270) ->
  TransactionIdSetTreeStatus (page split + the SUB_COMMITTED three-phase dance, clog.c:131-152 has
  the worked example) -> TransactionIdSetPageStatus (conditional lock, else group update, else
  block) -> TransactionIdSetStatusBit (8 lines of read-modify-write, and its Assert requires
  curval==0 or SUB_COMMITTED->final or already-equal: A pg_xact ENTRY IS WRITTEN AT MOST TWICE AND
  NEVER GOES BACKWARDS).
- THE ONE-ELEMENT STATUS CACHE (transam.c:33-35, three statics) is correct ONLY because it refuses
  to cache IN_PROGRESS and SUB_COMMITTED ("We only cache status that is guaranteed not to change",
  85-91), and useful only for the bulk-load access pattern its own header names. That is lesson
  15's motivation, measured.
- TransactionIdPrecedes is int32 subtraction with an escape for non-normal xids (transam.c:288-292);
  FrozenTransactionId=2 short-circuits to COMMITTED in TransactionLogFetch BEFORE touching the SLRU
  (transam.c:67-74), which is the whole trick of freezing and is LESSON 18'S to spend.

NOT VERIFIED THIS RUN, stated as such in the lesson:
(1) *** TransactionGroupUpdateXidStatus NEVER FIRED AND I COULD NOT MAKE IT. 24 pgbench clients,
    335,496 single-INSERT transactions, 20,984 tps, 3,425 wait-event samples at 40 ms: WALWrite
    2,619 (76.5%), null 535, WALSync 154, ClientRead 102, BufferContent 12, SpinDelay 2, ProcArray
    1, *** XactGroupUpdate 0, XactSLRU 0 ***. The commit path is serialised by WAL flush long
    before XactSLRULock can contend. The optimisation is dead code on 2 vCPU with
    synchronous_commit=on. THE 40 ms SAMPLING FLOOR NOW BLOCKS FOUR LESSONS (10, 11, 12, 13) -- the
    ABSENCE of samples is weak evidence; the 2,619 WALWrite samples are the strong finding. ***
(2) A PERSISTED TRANSACTION_STATUS_SUB_COMMITTED (0x03) was NOT observed. It is written then
    overwritten under one lock per page inside a single TransactionIdSetPageStatus call, so it is a
    crash-window-only value. The recipe is in Next Steps #4: a transaction whose subxids land on a
    DIFFERENT clog page than the parent (so >32,768 xids must be burned inside its lifetime), killed
    between set_status_by_pages phase 1 and phase 2.
(3) The truncating-VACUUM case that makes VACUUM consume an xid was not constructed.
(4) LESSON 12'S OPEN ITEM (1) -- THE UPDATE-CHAIN WAL MULTIPLIER -- WAS NOT DONE AND HERE IS WHY,
    so the next run does not re-discover it: reaching heap_lock_updated_tuple_rec requires locking
    an INTERMEDIATE version of a chain, but a REPEATABLE READ session that can see an old version
    gets "could not serialize access due to concurrent update" instead, and a READ COMMITTED session
    is walked forward to the latest version by EvalPlanQual before heap_lock_tuple sees it. The rig
    needs a three-party interleaving on the two-fifo setup, not the simple two-session one. IT IS
    NOT A ONE-HOUR EXPERIMENT and it does not belong in an xid lesson. REASSIGN IT TO LESSON 33
    (row locking in the executor, LockRows/EvalPlanQual), where the rig is the subject matter.

NO SYLLABUS REVISION THIS RUN. Lesson 13's title was taught exactly as written -- xid assignment,
pg_xact, and the two status bits -- plus the two things lesson 12's handover assigned by name (the
xid namespace half of t_xmax, and pg_xact/TransactionIdDidCommit, which lesson 12 had used as black
boxes). Lesson 14's title needs no change. Part III is one of seven done.

OPEN ITEMS HANDED FORWARD, in priority order:
(1) *** For lesson 15, and it is now THE oldest reservation in the track: rule 4 of
    storage/buffer/README (hint bits need only a shared content lock) is STILL unspent -- lessons
    10, 11, 12 and 13 all left it. Lesson 15 is TWO lessons away. Lesson 13 produced its motivating
    numbers (1.88M blks_hit, one-element cache, one guaranteed read per cold page); do not let
    lesson 15 re-measure them, let it measure the WRITE. ***
(2) INSTRUMENT THE GROUP CLOG UPDATE DECLINE. TransactionGroupUpdateXidStatus returns false on a
    page mismatch (clog.c:457-459) and nothing counts it. *** THIS IS NOW THE FIFTH INSTANCE OF THE
    SAME ACCOUNTING GAP: lesson 09's GetVictimBuffer retries, 10's skipped cleanup locks, 11's
    wasted DeadLockChecks, 12's multixact expansion, 13's declined group updates. FIVE IS A PATCH --
    a pg_stat_database or pg_stat_slru patch adding work-done-vs-work-useful counters across these
    five sites is a coherent, bounded first contribution, and it is the strongest contribution
    candidate the PostgreSQL track has produced. Write it up before it grows a sixth member. ***
(3) CONSTRUCT THE PERSISTED 0x03. Recipe in "NOT VERIFIED" (2) above. This is the only way to see
    SUB_COMMITTED on disk and it is a genuinely novel observation if it works. Fits lesson 16
    (subtransactions), which owns pg_subtrans anyway.
(4) MEASURE A BARRIER'S COST. Today's Daily Diff deep-dive (Nidzwetzki on memory ordering) gives no
    cycle counts for `dmb` or `lock addl`, and on x86-64 both weak barriers are no-ops, so the cost
    of the pg_write_barrier in GetNewTransactionId is UNMEASURABLE ON THIS BOX BY CONSTRUCTION. It
    would need an aarch64 machine. Park it unless one appears.
(5) THE 40 ms SAMPLING FLOOR, NOW BLOCKING FOUR LESSONS (10, 11, 12, 13). -DLWLOCK_STATS or eBPF on
    TRACE_POSTGRESQL_LWLOCK_*; both need a rebuild. Lessons 22-23 will need it too, and lesson 23
    (commit/XLogFlush/group commit) is where the WALWrite domination measured here becomes the
    subject rather than the confound -- SO THE REBUILD IS BEST DONE AT LESSON 22.
(6) Carried from lesson 12, still open: quantify the FOR KEY SHARE starvation against arrival rate;
    reach skip_tuple_lock and see if an upgrader overtakes a waiting exclusive locker.
(7) Carried from lesson 11, still open: confirm the lock partition assignment is content-addressed
    (needs a compiled probe calling LockTagHashCode); force a genuine DS_SOFT_DEADLOCK; measure
    FastPathTransferRelationLocks vs max_connections.

Throwaway tables left by this run (cluster does not persist; names listed only to avoid collisions
within a future run), all correctly prefixed: pg13_t, pg13_x, pg13_crash, pg13_bench, pg13_tmp, and
procedure pg13_burn, in database `pg13lab`. Lesson 14 should use pg14_*.

-- LESSON 14 (2026-12-01) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-01-postgres-snapshots-mvcc-visibility/README.md (single README, 64 KB,
not split -- SnapshotData, GetSnapshotData, XidInMVCCSnapshot and HeapTupleSatisfiesMVCC are one
vertical slice: the decision ladder is unreadable without the struct, and the struct is pointless
without the ladder. Three Mermaid diagrams: the GetSnapshotData loop with its four skip rules, the
XidInMVCCSnapshot three-step test with both the overflow and the recovery branches, and the full
HeapTupleSatisfiesMVCC ladder).

SOURCE PROVENANCE: `apt-get source postgresql-16` for the sixth run in a row, 16.15-0ubuntu0.24.04.1,
the same build the cluster runs. THE CLUSTER WAS ALREADY INSTALLED AND MERELY DOWN -- see the note
above, it saves minutes. deb-src re-enable: the grep-guarded sed is a NO-OP (the stanza comment
contains "deb-src"); edit lines 32 and 40 of /etc/apt/sources.list.d/ubuntu.sources by number.
PATCH CHECK DONE PER FILE, SERIES STILL 14, and it touches none of this lesson's files. Then
FOURTEEN files blob-verified equal to upstream REL_16_15 = 7d3e000c5961a544302072058a1184e9a588837b
across EIGHT directory listings: procarray.c c81c32d0 (5263 lines), snapmgr.c 681ca822 (2381),
heapam_visibility.c a7160013 (1790), xid8funcs.c 09500e63 (528), subtrans.c 62bb6101 (391),
varsup.c 334adac0 (678), transam/README 6de23787 (913), postinit.c 35aa077a (1322),
snapshot.h 583a667a (219), snapmgr.h 980d37a1 (181), transam.h f5af6d30 (375),
proc.h e16ab4a2 (466), procarray.h d8cae3ce (99), pg_lfind.h 59aa8245 (130). snapshot.h was ALSO
fetched directly through get_file_contents and its reported blob SHA agreed with the locally
computed one -- that is the control on the whole method and it is worth repeating once per track.

AS TAUGHT, section by section:
(1) SnapshotData field by field, with the naming trap (snapshot xmin/xmax are NOT tuple
    t_xmin/t_xmax) called out once, and the file's own TODO at snapshot.h:135-137 proposing a
    NodeTag split. All seven SnapshotType values named with their contracts.
(2) GetSnapshotData: the once-per-backend plain malloc (NOT palloc -- the arrays outlive every
    memory context because CurrentSnapshotData is a file-scope static); GetMaxSnapshotXidCount =
    maxProcs and GetMaxSnapshotSubxidCount = (64+1)*maxProcs; MaxBackends from postinit.c:567-568;
    xmax = latestCompletedXid + 1 with the transam/README:246-294 argument quoted (the formal
    requirement, then the STRONGER rule actually enforced, then the read-only exemption); the loop
    and its FOUR skip rules in order; UINT32_ACCESS_ONCE; the subxid memcpy with its pg_read_barrier
    pairing lesson 13's write barrier; MyProc->xmin published INSIDE the lock.
(3) The recovery shape in one paragraph, FROM COMMENTS ONLY, explicitly flagged as unmeasured --
    all xids into subxip, xip left empty, lastOverflowedXid. NEEDS A STANDBY; deferred to lesson 26.
(4) GetSnapshotDataReuse and snapXactCompletionCount: the one-uint64 test, why it is sufficient
    (ProcArrayLock held => running set cannot change; count bumped under exclusive lock), and the
    resolution problem -- the counter is CLUSTER-GLOBAL, so one commit anywhere invalidates every
    cached snapshot everywhere.
(5) XidInMVCCSnapshot (which lives in snapmgr.c:2287, NOT heapam_visibility.c -- declared in
    snapmgr.h:167) and its three-step test; pg_lfind32's four-register SIMD block with the "~40%
    faster than two registers" comment; then the division of labour made measurable via
    pg_visible_in_snapshot (= is_visible_fxid, xid8funcs.c:226-254, THREE INTEGER COMPARISONS AND
    NO CLOG ACCESS AT ALL) against pg_xact_status; then the full HeapTupleSatisfiesMVCC ladder with
    the polarity inversion between the t_xmin and t_xmax sides spelled out.
(6) GetTransactionSnapshot's RC-vs-RR policy including the CopySnapshot and the RegisteredSnapshots
    pairing heap ordered by xmin; SnapshotResetXmin line by line.
(7) Costs: the 32,208-byte malloc, the suboverflow cliff, and the "rest of the bill".

MEASUREMENTS THAT REPRODUCED (all on the pre-installed 16/main cluster, table pg14_snap):
 - xmax == latestCompletedXid + 1 exactly: A commits xid 1244, B's next snapshot is `1245:1245:`.
 - SKIP RULE 3 IS THE ONE YOU HIT FIRST ON A QUIET CLUSTER. An open writer whose xid EQUALS xmax
   appears NOWHERE in the snapshot (xcnt 0) and is still correctly invisible. One unrelated commit
   later the identical open transaction materialises into xip: `1245:1245:` -> `1245:1247:1245`.
   With three open writers: `1245:1250:1245,1247,1248`. THIS IS THE SINGLE BEST DEMONSTRATION IN
   THE LESSON and it took three tries to construct, because the obvious experiment (open a
   transaction, look at another session's snapshot) lands on the skip rule and looks like a bug.
 - The two oracles disagreeing, both directions: an xid at xmax reads `committed` from
   pg_xact_status and `f` from pg_visible_in_snapshot against a frozen RR snapshot; an ABORTED xid
   below xmin reads `aborted` and `t`. `t` means FINISHED, not "rows visible".
 - MyProc->xmin lifetime via pg_stat_activity.backend_xmin, READ FROM A THIRD BACKEND: not in a
   transaction NULL; RC idle-in-xact **NULL**; RR idle-in-xact the horizon; after COMMIT NULL;
   RC WITH AN OPEN CURSOR the horizon; after CLOSE NULL. The cursor row is the operationally
   useful one -- an unclosed cursor in an idle RC session pins the horizon as hard as RR does.
 - THE SUBXID CLIFF, THE BEST NUMBER OF THE RUN: identical `select count(*)` over 1069 rows, all
   invisible either way. Unoverflowed snapshot: **0** Subtrans blks_hit. Overflowed (69 nested
   SAVEPOINTs, cap is 64): **69,984** blks_hit, repeatable, 0 blks_read, control `select 1` = 0.
   69,984 / 1069 = **65.5 SLRU page lookups per tuple** -- i.e. the per-tuple cost is the
   SUBTRANSACTION NESTING DEPTH, not a constant, because un-RELEASEd SAVEPOINTs nest and
   SubTransGetTopmostTransaction walks one SLRU lookup per level. The `bump()` (an unrelated
   commit, to push latestCompletedXid past the subxids) is REQUIRED -- without it skip rule 3
   discharges the subxids for free and the whole effect disappears.
 - Allocation arithmetic from this cluster's GUCs: MaxBackends 122, xip 488 B, subxip 31,720 B,
   32,208 B per SnapshotData, 98% of it subxip that is empty in almost every real workload.

WHAT WAS CHECKED AND FOUND NOT TO BE AS A SECONDARY SOURCE SAID: jnidzwetzki's 2024 snapshots post
says the REPEATABLE READ snapshot is taken "when the transaction starts"; interdb §5.5 says at the
first SQL command. The CODE settles it -- GetTransactionSnapshot is driven by FirstSnapshotSet and
BEGIN calls nothing -- and E5's first row demonstrates it (BEGIN alone leaves backend_xmin NULL).
interdb is right. Both pages were fetched this run and both are cited.

ONE THING FOUND IN SOMEONE ELSE'S CODE, reported in the digest without an impact claim:
S3FIFO.c's insert path ends with `obj->S3FIFO.freq == 0;` -- a COMPARISON, not an assignment. A
no-op as written. Whether it matters depends on whether the FIFO insert path zeroes the metadata,
which was NOT verified, and the digest says so.

STILL OPEN AFTER LESSON 14:
(1) GetSnapshotDataReuse's hit rate is invisible -- no counter. Needs gdb or a patched build.
(2) Subxid-cache overflow has NO counter anywhere (varsup.c:249 sets the flag and counts nothing),
    and neither does SubTransGetTopmostTransaction. **This is the SIXTH instance of the same
    accounting gap in this track** (09 GetVictimBuffer retries, 10 skipped cleanup locks, 11 wasted
    DeadLockChecks, 12 multixact expansion, 13 declined group clog update, 14 this). SIX IS A
    PATCH and the accumulated case is now strong enough to write; it is the best contribution
    candidate the PostgreSQL track has produced.
(3) The standby snapshot shape (§3) is entirely unmeasured. Needs a streaming replica -> lesson 26.
(4) pg_visible_in_snapshot's bsearch threshold of 30 needs 31 concurrent writers below xmax to
    cross; nobody appears to have benchmarked it against pg_lfind32 at that size.
(5) Carried from lesson 13, still open: construct a persisted 0x03 SUB_COMMITTED on disk; build the
    truncating-VACUUM case that makes VACUUM consume an xid; instrument the group clog update.
(6) Carried from lesson 12, still open: quantify FOR KEY SHARE starvation against arrival rate;
    reach skip_tuple_lock.
(7) Carried from lesson 11, still open: confirm the lock partition assignment is content-addressed
    (needs a compiled probe calling LockTagHashCode); force a genuine DS_SOFT_DEADLOCK; measure
    FastPathTransferRelationLocks vs max_connections.

Throwaway tables left by this run: pg14_snap only, in the default database. Lesson 15 should use
pg15_*.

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
