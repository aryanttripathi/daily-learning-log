<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 15
resume-at: 16
paused-tracks: none
source-pin: Ubuntu source package postgresql-16 16.15-0ubuntu0.24.04.1, re-fetched and
  BLOB-VERIFIED per file on 2026-12-02 by the lesson 15 run. Lessons 07-15 all read this same
  release. Cumulative byte-verified-equal to upstream REL_16_15 =
  7d3e000c5961a544302072058a1184e9a588837b: lesson 13 eleven files, lesson 14 fourteen, lesson 15
  ELEVEN more across five directory listings -- heapam_visibility.c a7160013, buffer/README
  011af7af, page/README e30d7ac5, bufpage.c 9a302ddc, transam.c 7629904b, xloginsert.c 258cbd70,
  xlog.c d9a2ce5e, htup_details.h e01f4f35, xlog.h 287b8af4, bufmgr.h 166524c5,
  buf_internals.h 98cd2499 -- plus numeric.c fde1fd50 (302,599 bytes) verified the strong way, by
  fetching it whole from upstream and hashing the fetched bytes. bufmgr.c is the ONE file read so
  far that Debian patches: local 3a8e7f56 / 168,391 vs upstream 9c8ff00f / 168,389, and its line
  numbers are argued from its single hunk @@ -4923,8 +4923,8 @@ being line-count preserving and
  166 lines past MarkBufferDirtyHint. RE-VERIFY THE PATCH SERIES AT EACH PART BOUNDARY: as of
  2026-12-02 there are STILL 14 patches in debian/patches/series, unchanged since 2026-11-28.
  THE NEXT BOUNDARY RE-VERIFICATION IS DUE AT PART IV (lesson 20). Extract the series file list
  with '^\+\+\+ ' and strip ANY prefix -- '^+++ b/' silently misses
  pgstat-report-conflicts-immediately.patch, which uses i/ and w/ prefixes. WARNING FOR THE deb-src
  STEP: the usual `sed 's/^Types: deb$/Types: deb deb-src/'` guarded by `grep -q deb-src` DOES
  NOTHING, because the stanza comment in ubuntu.sources contains the string "deb-src" and the guard
  passes. Edit lines 32 and 40 by number
previous-track: JanusGraph, 28 lessons 2026-10-30 .. 2026-11-26, capstone 2026-11-27; PR-candidate
  registers live on at tracks/janusgraph-registers.md (1-64, FROZEN) and
  tracks/janusgraph-registers-2.md (65-83, next free 84) and are NOT part of this track
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 15 shipped 2026-12-02; the next run takes lesson 16, subtransactions.**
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

**The next item is lesson 16 — subtransactions: `pg_subtrans`, the subxid cache, and combo CIDs.** It
is the first unchecked item and nothing was skipped: lessons 01-10 shipped 2026-10-20 to 2026-10-29,
the track was paused for 29 days, then 11 on 2026-11-28, 12 on 2026-11-29, 13 on 2026-11-30, 14 on
2026-12-01 and 15 on 2026-12-02. All fifteen are indexed in the root [`README.md`](README.md).
**Lesson 15 was the third of Part III's seven; lesson 16 is the fourth, and Part III runs to
lesson 19.**

**Lesson 16 inherits two debts, one of them fully measured:**

- **THE SUBTRANS COST IS ALREADY MEASURED AND MUST NOT BE RE-MEASURED.** Lesson 14 bought the
  suboverflow cliff from the outside: 0 `Subtrans` `blks_hit` for a 1,069-row scan against an
  unoverflowed snapshot, **69,984** against an overflowed one — 65.5 SLRU page lookups per tuple,
  step function at the 65th subxid, because nested SAVEPOINTs make the
  `SubTransGetTopmostTransaction` chain walk as deep as the nesting. **Open with that number.**
  Lesson 16 owns the page/entry arithmetic, `SubTransSetParent`, combo CIDs, and why the chain is
  walked rather than flattened.
- **Lesson 15 added the half that makes the cliff survivable, and lesson 16 should say which half.**
  Hint bits cache the `pg_xact` lookup, so a second scan pays none of it — but they cache only the
  four `t_infomask` bits, not the subxid-to-topmost mapping. Lesson 16 should state up front which
  of its lookups hint bits can eliminate and which they cannot. That is the natural hinge between
  the two lessons and it is currently unwritten.

**Do not re-teach (lesson 15 took these in full, with measurements):** `SetHintBits` and its
four escapes; the asynchronous-commit LSN interlock and `TransactionIdGetCommitLSN`'s three
imprecisions; `buffer/README` rule 4 — **now spent, after five lessons of reservation**;
`MarkBufferDirtyHint`'s unlocked fast exit, its `RecoveryInProgress` early return, the
`DELAY_CHKPT_START` kluge, and `PageSetLSN` under the buffer header lock with
`BufferGetLSNAtomic` as its reciprocal; `storage/page/README` in full; `XLogSaveBufferForHint`,
the page copy, the `lsn <= RedoRecPtr` gate and `XLOG_FPI_FOR_HINT`. **Lesson 18 inherits rule 4's
frozen-tuple exception** (both xmin bits together = critical, exclusive lock, WAL-logged) — quoted
in lesson 15 §1 but deliberately not opened, along with what `FREEZE_PAGE`'s 227 bytes per page
contain. **Lesson 24 inherits** `GetRedoRecPtr()`, `DELAY_CHKPT_START` and the "how much of a busy
cluster's FPI volume is hint bits" question.

**Lesson 15's headline numbers, for anyone who needs to cite them:** `SELECT count(*)` over a
1,235-page / 10,117,120-byte heap dirtied **1,235 of 1,235 pages** and 0 on the second pass; with
`wal_log_hints = on` the same read wrote **10,123,544 bytes of WAL** (1,235 `XLOG/FPI_FOR_HINT`
records, 8,124 bytes of FPI and 49 bytes of header each, `main_data_length = 0`) — 1.0006× the
table; `VACUUM (FREEZE)` straight after the load did the same job in **391,976 bytes**, 25.8× less,
after which the first read was free. The async-commit interlock was caught in the act:
`t_infomask` `0x0800` → `0x0900` across a WAL flush with no data change.

**THE postgresql-16 CLUSTER IS PRE-INSTALLED IN THIS CONTAINER AND THIS IS THE BIGGEST TIME SAVER
AVAILABLE.** Confirmed again 2026-12-02: `which psql` found 16.15, cluster `16/main` present but
**down**, `pg_ctlcluster 16 main start` up in under two seconds, `select version()` reporting exactly
`16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)` — the same build as the source pin. Check for it before
planning any install. `apt-get source postgresql-16` is still needed separately for the source tree
(33 MB, ~1 s). `data_checksums` and `wal_log_hints` are both **off** by default here;
`wal_log_hints` is `PGC_POSTMASTER`, so `alter system set` plus `pg_ctlcluster 16 main restart`
(~2 s) is the way to flip it, and that worked cleanly.

**Source provenance: the blob-SHA method is proven six runs deep.** Compute
`sha1("blob <len>NUL" + bytes)` locally and compare against upstream's, read out of
`mcp__github__get_file_contents` DIRECTORY listings with `fields:["name","sha"]` — no upstream file
content enters the context. Lesson 15 verified **eleven** files across five listings. USE IT EVERY
RUN. Part III's boundary check is done; **the next due is Part IV (lesson 20)**.

**TWO NEW PROVENANCE TECHNIQUES FROM 2026-12-02, BOTH WORTH REUSING.**
(1) **For a file Debian patches, argue the line numbers from the hunk header instead of giving up.**
`bufmgr.c` diverges by 2 bytes, but its only hunk is `@@ -4923,8 +4923,8 @@` — line-count
preserving, and 166 lines *after* `MarkBufferDirtyHint` — so every cited line below 4923 is
identical in both trees. State the argument in the entry.
(2) **For a file too big for a directory listing to be convincing, fetch it whole and blob it.**
`get_file_contents` on a 300 KB file overflows the token limit and saves to a local JSON file; the
content is at `json.loads(d[1]['text'])['content'][1]['resource']['text']`, and hashing *that*
proves byte-equality directly and lets you verify cited line numbers against the upstream text
itself. Done for `numeric.c` (302,599 bytes, `fde1fd50`). Same recovery works for reading TRACK.md
or a big entry back: it was used this run and the byte count and blob SHA matched exactly.

**PATCH-SERIES TRAP, NEW AND IMPORTANT.** Extracting the patched-file list with
`grep '^+++ b/'` **silently misses `pgstat-report-conflicts-immediately.patch`**, which uses
`i/` and `w/` prefixes rather than `a/`/`b/`. Match `'^\+\+\+ '` and strip whatever prefix follows.
With that fix the series is **unchanged from 2026-11-28 onward**: 14 entries, and the backend C
files touched are `bufmgr.c`, `procsignal.c`, `postgres.c`, `pgstat_database.c`, `extension.c`,
`dfmgr.c`, `guc_tables.c`, `llvmjit.c`, plus `procsignal.h`, `tcopprot.h`, `guc.h`,
`psql/settings.h`, `fe_utils/print.h`, `pg_config_manual.h` and `src/tutorial/README`.
**The `deb-src` warning still stands:** the usual `sed 's/^Types: deb$/Types: deb deb-src/'` guarded
by `grep -q deb-src` DOES NOTHING, because the stanza comment in `ubuntu.sources` contains the
string. Edit lines 32 and 40 by number.

**Entry size: LESSON 15 CAME IN AT 48.7 KB WITH A 13.7 KB DIGEST, THE FIRST RUN ON TARGET IN FIVE.**
Against 64 KB (14), 56 KB (13), 64 KB (12), 46 KB (11). What worked was **writing to the structure
once rather than trimming afterwards** — lesson 14 proved two trimming passes remove only 3 KB,
because rewording does not shrink a document, deleting sections does. Hold 45-50 KB. The things that
actually cost KB: per-function Sources annotations (**one line per file**, which lesson 15 held),
Mermaid diagrams at ~2.5 KB each (**two is right**, and lesson 15 used exactly two), and worked
measurement tables repeated in both the section and the Hands-On. **The real constraint on a run is
output**: every file pushed must be emitted in full as a tool argument, so edit large pre-existing
files **in place on local disk with small scripted replacements** — the root `README.md` index is one
row per line, **edit the row, do not rebuild the table.** Lessons 11-15 all did this and it works.

**Reading this file is ONE tool call, with about 20 KB of headroom.** The lesson 15 run rotated
**lesson 12's** note out under the NOTE BLOCK POLICY below and took this file from ~74 KB to
**~60 KB** — the smallest it has been in this track. Two things made that work, and both are worth
repeating: lesson 15's own note block was written as a short *index* into this section rather than a
second copy of it, and the rotated block was 238 lines. **Keep rotating on every run**; if the file
grows past ~80 KB, `get_file_contents` fails and saves to a local file — recover with the
`[1]['text']` path above. The root `README.md` (~61 KB) always fails this way.

**THERE IS A `WebFetch` TOOL IN THIS ENVIRONMENT AGAIN — DO NOT SPAWN SUB-AGENTS FOR FETCHING.**
This reverses the 2026-11-26..12-01 note. On 2026-12-02 `WebFetch` was loaded directly with
`ToolSearch select:WebFetch,WebSearch` and handled all seven fetches (tdd.cat ×4, AWS, danolivo,
brandur, postgresql.org) with no sub-agent at all, which is far cheaper. **It paginates:** a long
page reports `characters N to 100000` and gives you the `offset` to continue with. Use that for the
tail rather than accepting a summarised one, and always cross-check the recovered item count against
the page's own stated figure and its closing line.

**Daily Diff procedure — THE FRONT PAGE CAN BE *NEWER* THAN THE DATED URLS. THIS IS NEW AND IT
CHANGED THE OUTCOME.** On 2026-12-02, `https://tdd.cat/2026-12-02/` AND `https://tdd.cat/2026-12-01/`
both returned `client_error`, while **the front page served the 2026-12-01 edition, 61 stories**.
The earlier note called the front page "a floor, never a ceiling"; it is better stated as **the dated
URL is unreliable in both directions, so always fetch the front page and trust whichever edition is
newest and uncovered**. Procedure: try `/{today}/`, then the front page, then `/archive/`; take the
**maximum fetchable UNCOVERED** edition across all three. **Editions covered to date: 11-08 through
12-01 inclusive.** 12-02 onward are uncovered; retry 12-02 first. The remaining unspent single items
are from the 2026-11-06 edition (two) and the 2026-11-18 edition (two).

**A thin page is as dead an end as a JS-only one — pick a different deep-dive item.** On 2026-12-02
the edition's biggest *news* was AWS putting DuckDB under Athena, but the announcement is ~400 words
of product copy with no engine version, no execution detail and no compatibility notes: nothing to
analyse. The digest **said so explicitly and deep-dived the PostgreSQL `numeric` fast-path item
instead**, where the mechanism was verifiable against `numeric.c` at the track's own pinned commit.
Precedent now covers three failure modes: a client-rendered page (2026-11-28), a paywalled DOI
(same), and a content-free announcement (2026-12-02). **When a page will not yield a mechanism, read
the code it describes.**

**Mermaid.** Render every diagram with `mmdc` before pushing, then inspect the rendered SVG: grep for
a literal backslash-n (must be zero) and read the node labels back out of the `nodeLabel` spans. All
three of 2026-12-02's diagrams passed first time. Accumulated rules: quote every node label
containing parentheses, commas, `->`, `|`, `|=` or angle brackets; **do not use numeric HTML entities
such as `&#40;` — they render as literal `&(`** (2026-11-27); use named entities `&lt;`, `&gt;`,
`&amp;` (`tuple-&gt;t_infomask`, `BufferGetLSNAtomic(buffer) &lt; commitLSN` and
`&lt;=` all rendered correctly on 2026-12-02); never escape a quote inside a label, drop the inner
quotes instead; a semicolon inside a `sequenceDiagram` message is a statement separator, so use a
comma; `<br/>` works in edge and node labels; **quoted edge labels on a decision node
(`-- "no: commit record already on disk" -->`) render fine and are the cleanest way to label a
multi-way branch**; `direction TB` inside a `subgraph` works, including inside an outer flowchart.

**MEASURING: THE TRAPS, CUMULATIVE.** (1) In a multi-session `psql` harness the end-of-result marker
MUST be `\echo <marker>`, never `select '<marker>'` — a SELECT marker deadlocks the first time any
statement errors inside a transaction block. (2) A killed harness leaves `psql` children holding open
transactions and the next run's `DROP TABLE` blocks forever on AccessExclusiveLock; always start with
`pkill -f "psql -At -q"` plus `select pg_terminate_backend(pid) from pg_stat_activity where
backend_type='client backend' and pid <> pg_backend_pid()`. (3) `pg_stat_*` deltas around a single
statement read as ZERO unless you wait — `pgstat_report_stat` bails out below
`PGSTAT_MIN_INTERVAL` = 1000 ms (pgstat.c:121); use `sleep 1.6` + `pg_stat_clear_snapshot()` +
`stats_fetch_consistency = none`. (4) Read `pg_stat_activity.backend_xmin` for a session FROM A
DIFFERENT SESSION. **(5) NEW 2026-12-02: prefer `EXPLAIN (ANALYZE, BUFFERS)` over `pg_stat_*`
wherever it will do** — it reports `pgBufferUsage` directly, so trap (3) does not apply at all.
**(6) NEW: `dirtied` in `EXPLAIN (BUFFERS)` UNDERCOUNTS hint-bit activity**, because
`MarkBufferDirtyHint` only counts a page that was not already dirty. Lesson 15's E3 reported
`dirtied=0` in both the hint-set and hint-declined cases; the evidence had to come from
`heap_page_items(...).t_infomask` instead. When measuring anything that writes under a shared lock,
read the bytes, not the counter. **(7) NEW: `pg_walinspect` has two traps.** It fails with
`could not find a valid record after <lsn>` if the LSN range is not yet FLUSHED — force a flush with
any `synchronous_commit = on` transaction before querying. And re-running a hinting read on an
already-hinted table produces a zero-length range and the same error, so **always use a fresh
table per measurement**. Its column is named `"resource_manager/record_type"`, quoted, and the
argument names come from `select unnest(proargnames) from pg_proc where proname='pg_get_wal_stats'`.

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

-- LESSON 12 (2026-11-29) NOTE ARCHIVED ON 2026-12-02 -------------------------------------------
Lesson 12's full "AS TAUGHT" note was rotated out by the lesson 15 run to keep this block at the
three most recent lessons. It is preserved verbatim in this file's git history: read TRACK.md at
commit e3e8dd516c18012f8eb1b598335f4fca540cbb5d, blob d0efb83cb92b6bb2f536c989f3bef0c80d1e08cc
(72,650 bytes, 906 lines), lines 312-549. See TRACK-ARCHIVE.md, row "PG 12". Its one durable
finding is carried forward in the summary above and in the root README: row locks do not live in
the lock manager at all -- they are two bits in t_infomask, with a short-lived heavyweight lock
used only as a fairness ticket. Its entry-size complaint (64 KB, "15 KB too long") is now the
entry-size note at the top of this file.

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

-- LESSON 15 (2026-12-02) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-02-postgres-hint-bits/README.md (single README, 48.7 KB, not split --
hint bits are one vertical slice from the t_infomask bit through MarkBufferDirtyHint to
XLOG_FPI_FOR_HINT, and the cost argument only lands once all three layers are in view). Daily Diff
13.7 KB. **First run in five to hit the 45-50 KB target**; what worked was writing to the structure
once instead of trimming afterwards. Note that the "Notes For The Next Run" section at the top of
this file is unusually complete for this lesson and carries the operational detail that would
normally be repeated here -- read it first and treat this block as the index to it.

SOURCE PROVENANCE: `apt-get source postgresql-16` 16.15-0ubuntu0.24.04.1, ninth run in a row.
ELEVEN files byte-verified equal to upstream REL_16_15 across FIVE directory listings:
heapam_visibility.c a7160013, buffer/README 011af7af, page/README e30d7ac5, bufpage.c 9a302ddc,
transam.c 7629904b, xloginsert.c 258cbd70, xlog.c d9a2ce5e, htup_details.h e01f4f35,
xlog.h 287b8af4, bufmgr.h 166524c5, buf_internals.h 98cd2499.
TWO NEW TECHNIQUES, both in the notes section above and both reusable:
(1) bufmgr.c is the FIRST file the track has had to read that Debian actually patches. Rather than
drop it, the entry argues its line numbers from the patch hunk: the only bufmgr.c hunk is
@@ -4923,8 +4923,8 @@, line-count preserving and 166 lines past the end of MarkBufferDirtyHint,
so every cited line below 4923 is identical in both trees. Local 3a8e7f56 / 168,391 bytes vs
upstream 9c8ff00f / 168,389.
(2) numeric.c (needed by the Daily Diff) was verified by fetching the WHOLE upstream file and
hashing the fetched bytes -- fde1fd50, 302,599 bytes, identical. Stronger than a listing, and it
also lets cited line numbers be checked against the upstream text itself.

AS TAUGHT, in order: (1) the justification, from HeapTupleSatisfiesMVCC's header comment
L939-L960 and buffer/README rule 4 L58-L70 -- the three properties that license the whole design
(idempotent, monotone-and-derivable, single-word) and rule 4's frozen-tuple EXCEPTION, which is
lesson 18's. (2) SetHintBits, heapam_visibility.c L115-L134 in full: four escapes, and the
asynchronous-commit hazard they exist for; TransactionIdGetCommitLSN transam.c L368-L405 and its
three imprecisions, all safe in the same direction. (3) MarkBufferDirtyHint bufmgr.c L4625-L4757:
the pin-plus-EITHER-lock assertion, the unlocked fast exit and why a lost update is priced in,
XLogHintBitIsNeeded() = (DataChecksumsEnabled() || wal_log_hints) at xlog.h L115, the
RecoveryInProgress early return, the DELAY_CHKPT_START kluge, and PageSetLSN under the buffer
HEADER lock with BufferGetLSNAtomic L3631-L3655 as the reciprocal obligation. (4) the torn page:
page/README in full (64 lines), XLogSaveBufferForHint xloginsert.c L1052-L1116, why it copies the
page instead of using the registered-buffer FPI path, the pd_lower/pd_upper hole skip, and the
lsn <= RedoRecPtr gate that bounds it to one FPI per page per checkpoint cycle. (5) measurements.

THE NUMBERS (lab cluster, data_checksums=off, full_page_writes=on, fillfactor=100,
100k rows x 60-byte pad = 1,235 pages / 10,117,120 bytes / 81 tuples per page):
- E1: `SELECT count(*)` dirtied 1,235 of 1,235 pages. Second read: 0. t_infomask uniformly 0x0902.
- E3: synchronous_commit=off -> the hint is DECLINED. page_lsn 0/214AF20, flush_lsn 0/2130000,
  t_infomask 0x0800 (no HEAP_XMIN_COMMITTED). After a WAL flush, the same read gives 0x0900.
  BOTH reads reported dirtied=0, because the pages were still dirty from the INSERT.
- E4: wal_log_hints=on -> the same read wrote 10,123,544 bytes of WAL (reproduced: 10,123,504 on a
  second table), i.e. 1.0006x the heap. 1,235 XLOG/FPI_FOR_HINT records, record_size 60,515 total
  (49 B each), fpi_size 10,029,640 (8,124 B each), main_data_length 0, hole offset 348 length 68.
- E5: VACUUM (FREEZE) straight after the load: 391,976 bytes -- 25.8x less -- as 1,235
  Heap2/FREEZE_PAGE (280,275 B, fpi_size 0) + 1,235 Heap2/VISIBLE (81,062 B) + 2 incidental
  FPI_FOR_HINT. First read afterwards: 0 WAL, 0 dirtied. t_infomask 0x0b02, VM all_frozen = t.
  HONEST CAVEAT recorded in the entry: fpi_size 0 only because there was no CHECKPOINT between the
  INSERT and the VACUUM, so those pages were already FPI'd in that checkpoint cycle.

WHAT LESSON 15 DELIBERATELY DID NOT OPEN, and who owns it:
- pg_subtrans page/entry arithmetic, SubTransSetParent, combo CIDs -> LESSON 16 (next).
- Why both xmin bits together are NOT derivable; what FREEZE_PAGE's 227 bytes per page contain;
  why E5's fpi_size would not be 0 after a checkpoint -> LESSON 18.
- GetRedoRecPtr, DELAY_CHKPT_START from the checkpointer's side, and "how much of a busy cluster's
  FPI volume is hint bits" -> LESSON 24.
- nbtree's LP_DEAD index hint and the kill_prior_tuple protocol -- a SECOND, separate hint-bit
  family, named in the entry's scope list and reserved -> LESSONS 29-30.
- initdb --data-checksums. Everything measured used wal_log_hints as a stand-in, which the docs
  explicitly endorse, but it IS a stand-in and cannot exercise torn-page DETECTION.
- The standby claims in section 3 are from comments, not measurement. Needs a replica -> LESSON 26.

STILL-OPEN ITEM, now THREE lessons deep and ready to write up as one proposal rather than three
notes: PostgreSQL has no counter for a DECLINED hint (SetHintBits's return at
heapam_visibility.c L128), none for a race-lost hint in MarkBufferDirtyHint, none for subxid
overflow events (lesson 14, varsup.c L249), and none for GetSnapshotDataReuse hits (lesson 14).
All four are the same shape: a cheap, correct optimisation whose failure mode is invisible in
production. The accumulated case is strong enough to take to pgsql-hackers.

TRAPS THIS RUN HIT, all now in the notes section above: EXPLAIN (BUFFERS) `dirtied` UNDERCOUNTS
hint activity; pg_walinspect needs a FLUSHED LSN range and a FRESH table per measurement; and
`grep '^+++ b/'` silently misses the one Debian patch that uses i/ and w/ prefixes.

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
