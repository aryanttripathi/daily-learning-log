<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 16
resume-at: 17
paused-tracks: none
source-pin: Ubuntu source package postgresql-16 16.15-0ubuntu0.24.04.1, re-fetched and
  BLOB-VERIFIED per file on 2026-12-03 by the lesson 16 run. Lessons 07-16 all read this same
  release. Cumulative byte-verified-equal to upstream REL_16_15 =
  7d3e000c5961a544302072058a1184e9a588837b: lesson 13 eleven files, lesson 14 fourteen, lesson 15
  eleven, lesson 16 TWELVE across six directory listings -- subtrans.c 62bb6101, subtrans.h
  46a473c7, combocid.c 0e94bc93, combocid.h 2b496ee6, xact.c 91dbfcc0, proc.h e16ab4a2,
  procarray.c c81c32d0, transam/README 6de23787, varsup.c 334adac0, transam.c 7629904b,
  htup_details.h e01f4f35, slru.h a8a424d9. Lesson 15 additionally proved the strong variant
  (fetch a whole file from upstream and hash the fetched bytes) on numeric.c fde1fd50.
  bufmgr.c is STILL the ONE file read so far that Debian patches: local 3a8e7f56 / 168,391 vs
  upstream 9c8ff00f / 168,389, line numbers argued from its single hunk @@ -4923,8 +4923,8 @@
  being line-count preserving and 166 lines past MarkBufferDirtyHint.
  RE-VERIFY THE PATCH SERIES AT EACH PART BOUNDARY: as of 2026-12-03 there are STILL 14 patches in
  debian/patches/series, unchanged since 2026-11-28, and the per-file check passed again.
  THE NEXT BOUNDARY RE-VERIFICATION IS DUE AT PART IV (lesson 20). Extract the series file list
  with '^\+\+\+ ' and strip ANY prefix -- '^+++ b/' silently misses
  pgstat-report-conflicts-immediately.patch, which uses i/ and w/ prefixes. WARNING FOR THE deb-src
  STEP: the usual `sed 's/^Types: deb$/Types: deb deb-src/'` guarded by `grep -q deb-src` DOES
  NOTHING, because the stanza comment in ubuntu.sources contains the string "deb-src" and the guard
  passes. Edit lines 32 and 40 by number -- confirmed again 2026-12-03, still exactly lines 32/40.
  ONE CORRECTION TO THE RECORD: lesson 14's note gave subtrans.c as 391 lines; it is 374 at this
  commit. The blob SHA it recorded (62bb6101) was right; the line count was not. Trust blob SHAs,
  not remembered line counts
previous-track: JanusGraph, 28 lessons 2026-10-30 .. 2026-11-26, capstone 2026-11-27; PR-candidate
  registers live on at tracks/janusgraph-registers.md (1-64, FROZEN) and
  tracks/janusgraph-registers-2.md (65-83, next free 84) and are NOT part of this track
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 16 shipped 2026-12-03; the next run takes lesson 17, MultiXacts.**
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

**The next item is lesson 17 — MultiXacts: `pg_multixact`'s offsets and members, member flags, and
multixact freezing.** It is the first unchecked item and nothing was skipped: lessons 01-10 shipped
2026-10-20 to 2026-10-29, the track was paused for 29 days, then 11 on 2026-11-28, 12 on 2026-11-29,
13 on 2026-11-30, 14 on 2026-12-01, 15 on 2026-12-02 and 16 on 2026-12-03. All sixteen are indexed
in the root [`README.md`](README.md). **Lesson 16 was the fourth of Part III's seven; lesson 17 is
the fifth, and Part III runs to lesson 19.**

**Lesson 17 inherits three debts and one gift.**

- **THE GIFT: lesson 16 leaves the SLRU measurement harness fully worked out, and `pg_multixact` is
  the same shape.** `pg_subtrans` is 4 bytes per xid, 2,048 entries per 8 KB page,
  `NUM_SUBTRANS_BUFFERS` 32 -> a 65,536-xid resident window. `pg_multixact` has TWO SLRUs (offsets
  and members) with different entry widths, so **the first thing lesson 17 should do is the same
  page/entry arithmetic and read the bytes off disk with `pg_read_binary_file`** — the exact recipe
  is in lesson 16 §2 and Hands-On 1, including that the offset is
  `((xid/2048)%32)*8192 + (xid%2048)*4` and that a `CHECKPOINT` is required first or you read stale
  bytes. The multixact file name is also `%04X` of the segment (`slru.c` L63-L64, one macro for all
  SLRUs). Reuse `pg_stat_slru` with `pg_stat_reset_slru('MultiXactOffset')` /
  `('MultiXactMember')` exactly as lesson 16 used `('Subtrans')`.
- **Lesson 12's multixact debt is now TWO lessons old and lesson 17 owns it.** Lesson 12 taught the
  four tuple-lock strengths and said row locks live in `t_infomask`, with multixact *expansion*
  deliberately unopened and flagged as having no counter. Lesson 16 then showed
  `HeapTupleSatisfiesMVCC` L1025-L1041 taking the `HEAP_XMAX_IS_MULTI` branch and calling
  `HeapTupleGetUpdateXid` — that is the entry point lesson 17 should open from.
- **Lesson 16 left the two-SLRU question explicitly open:** why does `pg_multixact` need an offsets
  file at all when `pg_subtrans` and `pg_xact` are both flat arrays indexed directly by xid?
  Answer it in §1, because it is the whole reason multixacts are the expensive SLRU.
- **Carried from lesson 13 and STILL open after three lessons:** construct a persisted `0x03`
  `SUB_COMMITTED` state on disk. Lesson 16 read the two-phase protocol
  (`transam/README` L352-L368 — the sub-commit phase only happens when a transaction's status
  spreads across more than one CLOG page, 32,768 xids) but did not catch it persisted. If lesson 17
  wants it, the construction is a transaction whose subxids straddle a CLOG page boundary, killed
  between phase 1 and phase 2.

**Do not re-teach (lesson 16 took these in full, with measurements):** `pg_subtrans`'s page/entry
arithmetic and the on-disk parent-pointer layout; `SubTransSetParent` and its write-once assertion;
`SubTransGetParent`; `SubTransGetTopmostTransaction` and the **D+1 law**; `PGPROC_MAX_CACHED_SUBXIDS`
= 64 and the `XidCacheStatus` struct; `AssignTransactionId`'s ancestors-first `parents[]` loop and
its five-step ordering; `varsup.c` L234-L250's subxid-cache registration and `pg_write_barrier`;
`TransactionIdIsInProgress`'s four steps and `cachedXidIsNotInProgress`'s negative-only memoisation;
`XidInMVCCSnapshot`'s `suboverflowed` fork; `TransactionIdDidCommit`/`DidAbort`'s `SUB_COMMITTED`
recursion; `XidCacheRemoveRunningXids`; **combo CIDs in full** (`combocid.c` end to end,
`HEAP_COMBOCID` 0x0020, the hash-plus-array reuse, `TopTransactionContext` lifetime, the parallel
serialize/restore); `SimpleLruReadPage_ReadOnly` L481-L526; and the `pg_visible_in_snapshot` subxid
blind spot with its three documentation citations. **Lesson 18 inherits** lesson 15's frozen-tuple
exception to `buffer/README` rule 4, what `FREEZE_PAGE`'s 227 bytes per page contain, and now also
**multixact freezing's interaction with `relfrozenxid`** if lesson 17 does not finish it.
**Lesson 24 inherits** `GetRedoRecPtr()`, `DELAY_CHKPT_START` and the FPI-volume question.
**Lesson 26 inherits** the hot-standby halves of BOTH subtransaction paths — `KnownAssignedXids`,
`lastOverflowedXid` (`procarray.c` L1365-L1366, L1573-L1574), the
`snapshot->takenDuringRecovery` branch of `XidInMVCCSnapshot` (L2345-L2378), and the
`XLOG_XACT_ASSIGNMENT` record (`xact.c` L740-L773), none of which were observed.

**Lesson 16's headline numbers, for anyone who needs to cite them:** the per-tuple cost of an
overflowed subxid cache is **exactly nesting depth + 1** SLRU lookups — 500 invisible rows gave
0 / 35,500 / 70,500 / 105,500 `Subtrans` `blks_hit` at depths 60 / 70 / 140 / 210, i.e. 0 / 71.0 /
141.0 / 211.0 per tuple, with **`blks_read` = 0 in every run**. Wall clock ~2.0 ms vs ~0.14 ms
(14x), which puts one `SimpleLruReadPage_ReadOnly` hit at **~18 ns**. After burning 200,000 xids
past the 65,536-xid window, the same scan took **exactly 1** `blks_read` and 1 `blks_written` —
the chain lives on ONE page because ancestors are assigned xids before children, so a transaction's
xids are consecutive. 1,000 dry `SAVEPOINT`s consumed **0** xids; 1,000 writing ones consumed 1,001.
Combo CIDs: two rows deleted by the same command shared combo CID 0, a third got 1, and a tuple
inserted by subxid 1759 / deleted by subxid 1760 still carried `HEAP_COMBOCID`.

**THE postgresql-16 CLUSTER IS PRE-INSTALLED IN THIS CONTAINER AND THIS IS THE BIGGEST TIME SAVER
AVAILABLE.** Confirmed again 2026-12-03 (eighth run in a row): `pg_lsclusters` showed `16 main`
present and **down**, `pg_ctlcluster 16 main start` (as ROOT) brought it up in under two seconds,
and `select version()` reported exactly `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)` — the same build as
the source pin. CHECK `pg_lsclusters` FIRST, ALWAYS. `apt-get source postgresql-16` is still needed
separately for the source tree (33 MB, ~2 s). Lesson 16 needed **only `pageinspect`**.

**Source provenance: the blob-SHA method is proven seven runs deep.** Compute
`sha1("blob <len>NUL" + bytes)` locally and compare against upstream's, read out of
`mcp__github__get_file_contents` DIRECTORY listings with `fields:["name","sha"]` — no upstream file
content enters the context. Lesson 16 verified **twelve** files across six listings
(`access/transam`, `include/access`, `utils/time`, `storage/ipc`, `include/storage`,
`include/utils`). USE IT EVERY RUN. Part III's boundary check is done; **the next due is Part IV
(lesson 20)**. Two refinements from lesson 15 still stand and are worth reusing: for a file Debian
patches, argue the line numbers from the hunk header rather than dropping the file; and for a file
too big for a listing to be convincing, fetch it whole and hash the fetched bytes.

**THE BIG-FILE RECOVERY PATH, USED TWICE THIS RUN AND IT WORKS.** `get_file_contents` on anything
over ~55 KB overflows the token limit and saves the raw JSON to a local file. Recover with
`json.load(f)[0]['text']` and strip the leading `[Resource from github at ...]` prefix with a regex
— **note this is `[0]`, not the `[1]['text']` path the older note gave**; element 0 is the prefixed
content and element 1 is the raw JSON envelope. Both `TRACK.md` (60 KB) and the root `README.md`
(66 KB) now need this, and `TRACK-ARCHIVE.md` (34 KB) is close. After recovery, verify by computing
the blob SHA and comparing against the listing — lesson 16 did this for all three files.

**Entry size: LESSON 16 CAME IN AT 54.9 KB AGAINST THE 45-50 KB TARGET, WITH A 15.1 KB DIGEST.**
Against 48.7 KB (15), 64 KB (14), 56 KB (13), 64 KB (12). The overrun is honest and the cause is
known: **seven experiments, and trimming prose does not shrink a document.** Lesson 16 proved
lesson 14's finding again from the other direction — a full rewording pass over the whole entry
removed 1.2 KB, while deleting one Hands-On exercise and condensing one subsection removed 1.4 KB
in two edits. **If the next run wants 48 KB, decide BEFORE writing that it gets five sections and
four Hands-On exercises, not six and five.** The things that actually cost KB, cumulative: Sources
blocks with per-function line ranges (~7 KB at one line per file — collapse the ranges to bare
`L..-L..` lists), Mermaid diagrams at ~2.5 KB each (**two is right**; lesson 16 used two in the
lesson and one in the digest), and measurement tables repeated between a section and the Hands-On.
**The real constraint on a run is output**: every file pushed must be emitted in full as a tool
argument, so edit large pre-existing files **in place on local disk with small scripted
replacements** — the root `README.md` index is one row per line, **edit the row, do not rebuild the
table.** Lessons 11-16 all did this and it works.

**Reading this file is ONE tool call only if it stays under ~55 KB — IT NO LONGER DOES.** At 61 KB
it overflowed on 2026-12-03 and had to be recovered via the path above. The lesson 16 run rotated
**lesson 13's** note out under the NOTE BLOCK POLICY below and still landed at ~58 KB, because
lesson 16's own note block is long. **KEEP ROTATING ON EVERY RUN, and write the new note as a short
index into this section rather than a second copy of it** — that is what got lesson 15 from 74 KB
to 60 KB and it is the only lever that works.

**THERE IS A `WebFetch` TOOL IN THIS ENVIRONMENT — DO NOT SPAWN SUB-AGENTS FOR FETCHING.** Confirmed
again 2026-12-03: `ToolSearch select:WebFetch,WebSearch` loaded it directly and it handled all five
fetches (tdd.cat x3, praveenperera, yusufaytas) with no sub-agent. **It paginates:** a long page
reports `characters N to 100000` and gives you the `offset` to continue with. On 2026-12-03 the
tdd.cat edition page was 107,545 characters and the second fetch at `offset: 100000` returned only
the last four headlines plus the closing line — **so pagination recovers the tail but NOT the
middle**; cross-check the recovered count against the masthead and the archive rather than assuming
you have every item.

**Daily Diff procedure — THE DATED URL IS UNRELIABLE IN BOTH DIRECTIONS AND THE ARCHIVE IS THE
ARBITER.** On 2026-12-03, `https://tdd.cat/2026-12-03/` returned `client_error` (not yet published),
the front page served the **2026-12-01** edition (61 stories, already covered), and
`https://tdd.cat/2026-12-02/` fetched fine with **65 stories** — i.e. the front page was STALE by a
day while a dated URL that had failed the day before now worked. Procedure, now settled: try
`/{today}/`, then the front page, then **`/archive/`, which lists the newest editions with their
story counts and is the cheapest way to learn what exists**; take the maximum fetchable UNCOVERED
edition. **Editions covered to date: 11-08 through 12-02 inclusive.** 12-03 onward are uncovered;
retry 12-03 first. The remaining unspent single items are from the 2026-11-06 edition (two) and the
2026-11-18 edition (two).

**A thin page is as dead an end as a JS-only one — pick a different deep-dive item.** Precedent now
covers three failure modes: a client-rendered page (2026-11-28), a paywalled DOI (same), and a
content-free product announcement (2026-12-02). **When a page will not yield a mechanism, read the
code it describes.** 2026-12-03's deep dive (warpspec, TLA+ model checking on a GPU) was the
opposite problem and worth noting as the good case: the post discloses its own scope mismatch (a
4,600x figure comparing TLC's TOTAL runtime against GPU SEARCH time), so **say so in the digest
rather than repeating the headline number unqualified**. The run also analysed a second item
(yusufaytas, PostgreSQL -> Cassandra) that contains no measurements at all, and the digest says that
explicitly instead of inventing significance.

**Mermaid.** Render every diagram with `mmdc` before pushing, then inspect the rendered SVG: grep
for a literal backslash-n (must be zero) and read the node labels back out of the `nodeLabel`
spans. **The label extraction needs `re.S` and inner-tag stripping** — labels contain `<br/>`-split
child spans, so a naive `<span class="nodeLabel">[^<]*</span>` grep returns nothing and looks like a
render failure; replace inner tags with `|` and `html.unescape` the result. All three of
2026-12-03's diagrams passed first time. Accumulated rules: quote every node label containing
parentheses, commas, `->`, `|`, `|=` or angle brackets; **do not use numeric HTML entities such as
`&#40;`** — they render as literal `&(` (2026-11-27); use named entities `&lt;`, `&gt;`, `&amp;`
(verified again 2026-12-03 with `snapshot-&gt;suboverflowed`, `X &lt; snapshot-&gt;xmin` and
`state &lt; 64 bits`); never escape a quote inside a label, drop the inner quotes instead; a
semicolon inside a `sequenceDiagram` message is a statement separator, so use a comma; `<br/>`
works in edge and node labels; quoted edge labels on a decision node render fine; `direction TB`
inside a `subgraph` works, including inside an outer flowchart, and lesson 16 used three subgraphs
across two diagrams with no trouble.

**MEASURING: THE TRAPS, CUMULATIVE.** (1) In a multi-session `psql` harness the end-of-result marker
MUST be `\echo <marker>`, never `select '<marker>'` — a SELECT marker deadlocks the first time any
statement errors inside a transaction block. **(1b) NEW 2026-12-03 AND IT REPLACES THE WHOLE MARKER
PROBLEM: do not build a FIFO harness at all.** Put the holding session's script in a file ending
`select pg_sleep(N); rollback;`, run it with `psql -f ... &`, `sleep 4`, then run the measuring
session in the foreground and `wait`. Five of lesson 16's seven experiments used this and none of
the multi-session traps applied. (2) A killed harness leaves `psql` children holding open
transactions and the next run's `DROP TABLE` blocks forever on AccessExclusiveLock; always start
with `pkill -f "psql -At"` plus `select pg_terminate_backend(pid) from pg_stat_activity where
backend_type='client backend' and pid <> pg_backend_pid()`. (3) `pg_stat_*` deltas around a single
statement read as ZERO unless you wait — `pgstat_report_stat` bails out below
`PGSTAT_MIN_INTERVAL` = 1000 ms (pgstat.c:121); use `sleep 1.6` + `pg_stat_clear_snapshot()` +
`stats_fetch_consistency = none`. **This applies to `pg_stat_slru` too and lesson 16 relied on it.**
(4) Read `pg_stat_activity.backend_xmin`/`backend_xid` for a session FROM A DIFFERENT SESSION.
(5) Prefer `EXPLAIN (ANALYZE, BUFFERS)` over `pg_stat_*` wherever it will do — **but NOT for SLRU
work: `pgBufferUsage` does not cover SLRU at all**, so `pg_stat_slru` plus trap (3) is the only
route (lesson 16). (6) `dirtied` in `EXPLAIN (BUFFERS)` UNDERCOUNTS hint-bit activity; read the
bytes, not the counter. (7) `pg_walinspect` needs a FLUSHED LSN range and a FRESH table per
measurement. **(8) NEW 2026-12-03: `latestCompletedXid` will eat your experiment.** Anything that
depends on a reader examining another backend's in-progress xid needs an **unrelated third-session
commit ("the bump") after that xid is assigned**, or `XidInMVCCSnapshot`'s `xid >= xmax` test (and
`TransactionIdIsInProgress`'s equivalent at `procarray.c` L1475) answers first and the effect
vanishes entirely. Lesson 14 found this as snapshot "skip rule 3"; it bit again here and the
measurement reads as a flat zero, which looks like the mechanism not existing. **(9) NEW: to read
an uncommitted xid from ANOTHER session, use `pageinspect`:**
`select t_xmin from heap_page_items(get_raw_page('t',0))` bypasses MVCC entirely. This is how
lesson 16 learned a held-open subxid's value without any side channel, and it is far simpler than
`backend_xid` (which only ever reports the TOP-level xid — `pg_current_xact_id()` likewise, see
`xid8funcs.c` L366-L399). **(10) NEW: a row's `xmin` system column IS the subxid that inserted it**,
which is the cheapest way to enumerate a savepoint chain's xids from inside the session.
**(11) NEW: `pg_visible_in_snapshot` IS WRONG FOR SUBXIDS BY DESIGN** — the SQL `pg_snapshot` type
has no `subxip` field (`xid8funcs.c` L60-L75), so it reports a running subtransaction as finished.
Documented in `func.sgml` in three places. Use `pg_xact_status` for anything that might be a subxid.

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


-- LESSON 16 (2026-12-03) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-03-postgres-subtransactions-subxid-cache-combocid/README.md (single
README, 54.9 KB, not split -- pg_subtrans, the PGPROC cache and combo CIDs are one vertical slice:
all three exist because ONE transaction tree can act on a tuple more than once, and the cost
argument needs the page layout, the 64-slot cache and the walk all in view). Daily Diff 15.1 KB.
Two Mermaid diagrams: the full resolution ladder from a tuple's t_xmin down to pg_subtrans, and the
t_cid / combo-CID indirection with its parallel-query copy. Read the operational detail at the top
of this file first; this block is the index to it.

SOURCE PROVENANCE: `apt-get source postgresql-16` 16.15-0ubuntu0.24.04.1, tenth run in a row, same
build the cluster runs. Series STILL 14, unchanged since 2026-11-28, and touches NONE of this
lesson's files. TWELVE files byte-verified equal to upstream REL_16_15 across SIX directory
listings (access/transam, include/access, utils/time, storage/ipc, include/storage, include/utils):
subtrans.c 62bb6101, subtrans.h 46a473c7, combocid.c 0e94bc93, combocid.h 2b496ee6, xact.c
91dbfcc0, proc.h e16ab4a2, procarray.c c81c32d0, transam/README 6de23787, varsup.c 334adac0,
transam.c 7629904b, htup_details.h e01f4f35, slru.h a8a424d9. Read IN FULL: subtrans.c (374 lines),
subtrans.h (29), combocid.c (364). Read in part: xact.c (AssignTransactionId 626-774,
SubTransactionIsActive 779-810, TransactionIdIsCurrentTransactionId 926-1010,
AtSubCommit_childXids 1622-1698), procarray.c (XIDCACHE_DEBUG 312-347, TransactionIdIsInProgress
1371-1620, XidCacheRemoveRunningXids 3931-4020), varsup.c (195-255), transam.c (125-245),
proc.h (25-51, 260-262, 374-377), transam/README (148-188, 190-221, 270-294, 342-396),
snapmgr.c (XidInMVCCSnapshot 2287-2381), heapam_visibility.c (962-1050),
slru.c (SlruFileName 63-64, SimpleLruReadPage_ReadOnly 481-526), slru.h (34),
htup_details.h (122-132, 195, 386-414), xid8funcs.c (60-75, 222-254, 366-445),
doc/src/sgml/func.sgml (the three subxid caveats).

*** EVERY NUMBER IS MEASURED. *** PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), x86_64,
Linux 6.18, ext4, 2 vCPU / 8 GB RAM. block_size 8192, shared_buffers 128 MB,
NUM_SUBTRANS_BUFFERS 32, data_checksums off, wal_log_hints off, synchronous_commit on.
pageinspect ONLY. Seven experiments; the harness pattern is note (1b) at the top of this file and
it is the single biggest process improvement of the run.

AS TAUGHT, section by section:
(0) The hint-bit hinge, stated first because lesson 15 asked for it: hint bits DO eliminate the
    walk permanently once HEAP_XMIN_COMMITTED is set (heapam_visibility.c L970 gates the whole
    in-progress branch, so XidInMVCCSnapshot is never reached), and eliminate NOTHING while the
    writing transaction is open, because SetHintBits needs a settled verdict. That is the whole
    window in which the cost is paid.
(1) The three records of one fact -- TransactionState stack (local, unbounded), PGPROC.subxids
    (shared, 64 HARD), pg_subtrans (disk, unbounded) -- with the `/* XXX guessed-at value */`
    quoted and transam/README L276-L280's weaker guarantee for subxids ("present OR the overflow
    flag is set") identified as the cliff. Then AssignTransactionId's five steps and the
    ancestors-first parents[] loop.
(2) pg_subtrans layout: SUBTRANS_XACTS_PER_PAGE = 2048, 65,536 xids per 262,144-byte segment,
    SlruFileName %04X, and the exact byte offset formula. Then WHY the chain is walked and not
    flattened (TransactionIdDidCommit needs the IMMEDIATE parent recursively; the entry is
    write-once by assertion), and the "allowed to lie" licence that also buys no-WAL.
(3) The resolution ladder: XidInMVCCSnapshot's suboverflowed fork AND
    TransactionIdIsInProgress's four steps, including that cachedXidIsNotInProgress memoises only
    NEGATIVE answers -- which is exactly why a scan over N tuples written by a running subxid pays
    N full walks.
(4) Combo CIDs end to end: the t_field3 union, HEAP_COMBOCID 0x0020, HeapTupleHeaderAdjustCmax
    (including that it tests the hint bit first "because it's cheaper", and is separate from
    SetCmax because it can palloc and must not fail in a critical section), the hash+array reuse,
    the 92,682-command worst case, TopTransactionContext lifetime, and the
    serialize/restore for parallel workers. The REASON lives in heapam_visibility.c L1016/L1037.
(5) The pg_visible_in_snapshot subxid blind spot, measured -- and correctly framed as a DOCUMENTED
    caveat (func.sgml states it in three places), not a discovery.
(6) The cost assembled: 4 bytes + 1 cache slot + 1 WAL record per 64, versus the per-tuple walk.

MEASUREMENTS THAT REPRODUCED:
 - E1 THE BEST ONE FOR UNDERSTANDING: eight nested writing savepoints -> top 743, subxids 744-750,
   and reading pg_subtrans off disk gives the chain 750->749->...->744->743->0 one entry at a time.
   Ordinary top-level xids 742 and 751 read 0 because NOTHING writes their entries.
   pg_subtrans/0000 was exactly 8192 bytes = one page = 2048 entries.
 - E3 THE HEADLINE AND IT IS AN EXACT LAW: 500 invisible rows, all written at the deepest level.
   depth 60 -> 0 blks_hit. 70 -> 35,500. 140 -> 70,500. 210 -> 105,500. That is exactly
   500*(D+1), i.e. D+1 SubTransGetParent calls: D to walk to the top, plus one on the top xid that
   returns InvalidTransactionId and ends the loop. blks_read 0 in ALL FOUR. The step at 65 is a
   step, not a slope.
 - E6: after burning 200,000 xids (1.489 s, 134,318 xids/s) past the 65,536-xid window, the same
   scan took blks_hit 35,499 / blks_read 1 / blks_written 1. ONE read, because a transaction's xids
   are consecutive so the whole chain is on one page. pg_subtrans was then 0000/0001/0002 at
   262,144 bytes + 0003 at 24,576 = 99 pages for 202,335 xids, matching xid/2048 exactly.
 - E7: wall clock, same 500 rows, three runs each. depth 60: 0.584 / 0.090 / 0.184 ms.
   depth 210: 2.145 / 2.071 / 1.936 ms. ~14x, and (2.05-0.14)ms / 105,500 = ~18 ns per SLRU hit.
   SO THE CLIFF IS LOCK TRAFFIC, NOT I/O -- 35,500 shared SubtransSLRULock acquisitions, each
   followed by a linear scan of up to 32 slots, for one count(*).
 - E5: 1,000 SAVEPOINTs with no writes consumed ZERO xids (pg_current_xact_id_if_assigned returned
   NONE); 1,000 with one INSERT each consumed 1,001 (top 752, deepest subxid 1752, nextXid 1753).
   Also: D bare SAVEPOINTs plus ONE insert at the deepest level assigns all D+1 xids at once.
 - E4: one transaction, 4 commands. Rows deleted by the same command SHARE combo CID 0; the next
   distinct (cmin,cmax) pair got 1; the control row (inserted by committed xid 1754) carried its
   RAW cmax 3 with HEAP_COMBOCID clear. E4b: insert in savepoint a (subxid 1759), delete in
   savepoint b (subxid 1760) -> still HEAP_COMBOCID, because the array is per TOP transaction.
 - E2: snapshot 1762:1766:1762 with ONE subxid (cache NOT overflowed). pg_visible_in_snapshot(1762)
   = f (correct), (1763) = t (WRONG, it is running), pg_xact_status both "in progress", and a plain
   count(*) correctly returned 0. The SQL pg_snapshot type has no subxip field at all.

STILL OPEN AFTER LESSON 16:
(1) *** THE CONTRIBUTION CANDIDATE IS NOW RIPE AND IT SHOULD BE WRITTEN BEFORE LESSON 20. *** The
    missing-counter tally is EIGHT instances of one shape -- a cheap correct optimisation whose
    failure is invisible in production: 09 GetVictimBuffer retries, 10 skipped cleanup locks,
    11 wasted DeadLockChecks, 12 multixact expansion, 13 declined group clog update,
    14 GetSnapshotDataReuse hits, 15 declined hint bits, 16 subxid overflow. THE SUBXID CASE IS THE
    STRONGEST SINGLE EXAMPLE BECAUSE THE INSTRUMENTATION ALREADY EXISTS AND IS COMPILED OUT:
    procarray.c L312-L347 defines xc_by_recent_xmin, xc_by_main_xid, xc_by_child_xid,
    xc_no_overflow, xc_slow_answer and DisplayXidCache, all behind #ifdef XIDCACHE_DEBUG, which no
    distribution ships. The ask is therefore small (expose them through pg_stat_* instead of a
    #define) and the operational case is measured above.
(2) The CONCURRENCY shape of SubtransSLRULock is entirely unmeasured -- everything was
    single-threaded. N readers against one overflowed transaction, find where shared-lock
    acquisition stops scaling. This is the number operators actually need.
(3) Does a RELEASEd savepoint ever free its PGPROC cache slot? AtSubCommit_childXids passes xids UP
    the stack but nothing removes them from PGPROC.subxids, and XidCacheRemoveRunningXids only runs
    on ABORT. Predict: 100 sequential SAVEPOINT/RELEASE pairs overflow exactly as 100 nested ones
    do. UNTESTED.
(4) PL/pgSQL EXCEPTION blocks are internal subtransactions (transam/README L179-L186). A loop with
    one per iteration should overflow at iteration 65 if they nest and never if they are released.
    Untested, and it is the most likely real-world trigger of the whole cliff.
(5) usedComboCids is invisible from SQL; a one-line function exposing it would make the quadratic
    case observable.
(6) Carried from lesson 13, STILL open: a persisted 0x03 SUB_COMMITTED on disk.
(7) Carried from lesson 14, still open: GetSnapshotDataReuse hit rate (needs gdb or a patched
    build); pg_visible_in_snapshot's bsearch threshold of 30.
(8) Carried from lesson 12, still open: quantify FOR KEY SHARE starvation; reach skip_tuple_lock.
(9) Carried from lesson 11, still open: confirm the lock partition assignment is content-addressed;
    force a genuine DS_SOFT_DEADLOCK; measure FastPathTransferRelationLocks vs max_connections.

Throwaway tables left by this run, all in the default database: pg16_e1, pg16_e2, pg16_e2_probe,
pg16_e3_60, pg16_e3_70, pg16_e3_140, pg16_e3_210, pg16_e4, pg16_e4b, pg16_e5, pg16_e6, plus the
procedures pg13_burn and pg16_burn. Lesson 17 should use pg17_*.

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
