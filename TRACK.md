<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 18
resume-at: 19
paused-tracks: none
source-pin: Ubuntu source package postgresql-16 16.15-0ubuntu0.24.04.1, re-fetched and
  BLOB-VERIFIED per file on 2026-12-05 by the lesson 18 run. Lessons 07-18 all read this same
  release, which is also the build the pre-installed cluster runs. Cumulative byte-verified-equal
  to upstream REL_16_15 = 7d3e000c5961a544302072058a1184e9a588837b -- lesson 18 added THIRTEEN
  files across SEVEN listings (commands, access/heap, access/transam, postmaster, include/access,
  include/commands, storage/buffer), all passing first time: vacuum.c 3185062b, heapam.c b2516535,
  vacuumlazy.c 9fa88960, varsup.c 334adac0, transam.c 7629904b, clog.c 4a431d58,
  autovacuum.c 246ac2be, transam.h f5af6d30, heapam_xlog.h db65621c, htup_details.h e01f4f35,
  vacuum.h 39fbd5f1, heapam.h edf8ec69, buffer/README 011af7af. Earlier runs also verified:
  multixact.c 0778a7c9, multixact.h 246f757f, README.tuplock 16f7d78b, heapam_visibility.c
  a7160013, slru.c 71ac70fb, slru.h a8a424d9, subtrans.c 62bb6101, subtrans.h 46a473c7,
  combocid.c 0e94bc93, combocid.h 2b496ee6, xact.c 91dbfcc0, proc.h e16ab4a2, procarray.c
  c81c32d0, transam/README 6de23787, page/README e30d7ac5, bufpage.c 9a302ddc, xloginsert.c
  258cbd70, xlog.c d9a2ce5e, xlog.h 287b8af4, bufmgr.h 166524c5, buf_internals.h 98cd2499.
  Lesson 15 additionally proved the strong variant (fetch a whole file from upstream and hash the
  fetched bytes) on numeric.c fde1fd50.
  bufmgr.c is STILL the ONE file read so far that Debian patches: local 3a8e7f56 / 168,391 vs
  upstream 9c8ff00f / 168,389, line numbers argued from its single hunk @@ -4923,8 +4923,8 @@
  being line-count preserving and 166 lines past MarkBufferDirtyHint.
  RE-VERIFY THE PATCH SERIES AT EACH PART BOUNDARY: as of 2026-12-05 there are STILL 14 patches in
  debian/patches/series, unchanged since 2026-11-28, and the per-file check passed again. LESSON 18
  WAS THE PART IV BOUNDARY RE-VERIFICATION and it is done; THE NEXT ONE IS DUE AT PART V
  (lesson 21). Extract the series file list with '^\+\+\+ ' and strip ANY prefix -- '^+++ b/'
  silently misses pgstat-report-conflicts-immediately.patch, which uses i/ and w/ prefixes.
  WARNING FOR THE deb-src STEP: the usual `sed 's/^Types: deb$/Types: deb deb-src/'` guarded by
  `grep -q deb-src` DOES NOTHING, because the stanza comment in ubuntu.sources contains the string
  "deb-src" and the guard passes. Edit lines 32 and 40 by number -- confirmed again 2026-12-05,
  still exactly lines 32/40. TRUST BLOB SHAs, NOT REMEMBERED LINE COUNTS (lesson 14 recorded
  subtrans.c as 391 lines; it is 374 at this commit, though its blob SHA was right)
previous-track: JanusGraph, 28 lessons 2026-10-30 .. 2026-11-26, capstone 2026-11-27; PR-candidate
  registers live on at tracks/janusgraph-registers.md (1-64, FROZEN) and
  tracks/janusgraph-registers-2.md (65-83, next free 84) and are NOT part of this track
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 18 shipped 2026-12-05; the next run takes lesson 19, VACUUM itself — the last item of Part III.**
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

**THIS SECTION WAS CUT ON 2026-12-05**, as lesson 17's note instructed, from 216 lines to ~105, at
the same time as lesson 15's note was rotated out. Nothing removed was lost: it was either
discharged by lesson 18 or is recorded in a lesson note below. **AND IT STILL WAS NOT ENOUGH: the
file went 64,387 -> just over 68,000 bytes anyway**, because a rotated-out note is replaced by a ~1.5 KB stub
while each new AS TAUGHT note costs 9-12 KB. **THE ARITHMETIC DOES NOT CLOSE AND THE NEXT RUN SHOULD
STOP PRETENDING IT DOES.** Lesson 19 should either (a) archive BOTH lesson 16's and lesson 17's
notes, keeping only two full notes instead of three, or (b) amend the NOTE BLOCK POLICY below to cap
an AS TAUGHT note at ~6 KB and hold the detail in the entry. Option (b) is the better one: the
entries are permanent and indexed, so a note that restates them is duplication. **Keep this section
at ~105 lines; if it passes ~115, cut it, do not just rotate.** Lesson-specific measurements belong
in the AS TAUGHT notes, not here; this section is operational only.

**The next item is lesson 19 — VACUUM: the two heap passes, the dead-TID store, and index bulk
deletion.** It is the first unchecked item and nothing was skipped: lessons 01-10 shipped 2026-10-20
to 2026-10-29, the track was paused 29 days, then 11 on 2026-11-28 through 18 on 2026-12-05, one per
day. All eighteen are indexed in the root [`README.md`](README.md). **Lesson 19 is the LAST item of
Part III**; lesson 20 opens Part IV (SSI) and is a clean break.

**Lesson 19's starting position — three gifts, three debts.**

- **GIFT 1: lesson 18 measured the failsafe from the outside and left its wreckage in place.**
  `vacuum_failsafe_age` is `PGC_USERSET`, so `SET vacuum_failsafe_age = 0` plus a low
  `autovacuum_freeze_max_age` reaches `lazy_check_wraparound_failsafe` (vacuumlazy.c L2614) on
  demand. It switches OFF `bstrategy`, `do_index_vacuuming`, `do_index_cleanup`, `do_rel_truncate`,
  `VacuumCostActive`, `VacuumCostBalance` — **lesson 19 owns what those four DO when on.** The run
  left 5,000 dead item identifiers on `pg18_old` with live index entries pointing at them; that is
  lesson 19's opening measurement, already built.
- **GIFT 2: the xid burner.** A PL/pgSQL `BEGIN ... EXCEPTION` block is an internal subtransaction,
  and an INSERT into a **TEMP** table assigns it an xid without writing WAL. Measured repeatedly:
  100,000 xids in ~300 ms, 2.2 million in ~5 s. Cheapest xid burner the track has found.
- **GIFT 3:** the proven harness — pre-installed cluster, `pageinspect`, `pg_walinspect`,
  `pg_visibility`, `/var/tmp/pglab`, and the trap list at the bottom of this section.
- **DEBT 1, carried from lesson 13 and now FIVE lessons old:** construct a persisted `0x03`
  `SUB_COMMITTED` state on disk (subxids straddling a CLOG page boundary, 32,768 xids, killed
  between phase 1 and phase 2 of `transam/README` L352-L368). **Lesson 19 should either do it or
  declare it abandoned in writing.**
- **DEBT 2, new from lesson 18:** the heap's SECOND pass (`lazy_vacuum_heap_rel`) was never
  measured, only inferred from the failsafe's omission of it; nor was `VacDeadItems` sizing against
  `maintenance_work_mem` (vacuum.h L286-L292) or the forced-second-index-scan case. All three are
  lesson 19's core subject.
- **DEBT 3:** `FRM_RETURN_IS_MULTI` (lesson 17) still unobserved. Low value now; may be skipped.

**Do not re-teach (lesson 18 took these in full, with measurements):** that a frozen tuple is
`t_infomask & 0x0300` and `t_xmin` is NEVER rewritten; the `buffer/README` L68-L70 exception to
rule 4 and why it is mechanical rather than stylistic; the xmin/xmax asymmetry (no
`HEAP_XMAX_FROZEN` — xmax is erased); **that `OldestXmin` decides what CAN be frozen (heapam.c
L6971) while `FreezeLimit` only decides whether the page MUST be (`heap_tuple_should_freeze`,
heapam.c L7966)**; the six `VacuumCutoffs` fields and the two silent clamps (`/2`, `*0.95`); the
FOUR page trackers and the L1797 three-way disjunct; the exact `XLOG_HEAP2_FREEZE_PAGE` byte
formula; `vac_update_datfrozenxid`'s pg_class seqscan and in-place write; `vac_truncate_clog`'s call
order; the four `varsup.c` limits; and that `autovacuum = off`, `autovacuum_enabled = off` and
`datallowconn = false` are ALL overridden by anti-wraparound vacuuming. **`relfrozenxid` advancement
is not lesson 19's subject.**

**Who inherits what.** Lesson 20: Part IV in full, plus the patch-series re-verification at the
Part V boundary (lesson 21). Lesson 24: `GetRedoRecPtr()`, `DELAY_CHKPT_START`, and now the sharp
form of the FPI-volume question — lesson 18 proved a freeze costs 227 bytes or 8,218 depending only
on where the last CHECKPOINT fell, so "how much of a busy cluster's FPI volume is freezing" is
well-posed and measurable. Lesson 26: the hot-standby halves of both subtransaction paths
(`KnownAssignedXids`, `lastOverflowedXid` at procarray.c L1365-L1366 / L1573-L1574, the
`takenDuringRecovery` branch of `XidInMVCCSnapshot` L2345-L2378, `XLOG_XACT_ASSIGNMENT` at xact.c
L740-L773) and now `xl_heap_freeze_page.snapshotConflictHorizon` / `isCatalogRel` and the
`visibility_cutoff_xid`-vs-`OldestXmin` choice at vacuumlazy.c L1832-L1848. Lessons 29-30: nbtree's
`LP_DEAD` index hint and `kill_prior_tuple`. Lessons 31-32: arXiv:2608.06043 (window-function
co-evaluation), surfaced in the 2026-12-04 Daily Diff and left unspent.
**THE MISSING-COUNTER CONTRIBUTION IS NOW TEN INSTANCES DEEP AND OVERDUE — WRITE IT BEFORE LESSON
21.** See lesson 18's note, STILL OPEN (1).

**THE postgresql-16 CLUSTER IS PRE-INSTALLED IN THIS CONTAINER AND IS THE BIGGEST TIME SAVER
AVAILABLE.** Confirmed again 2026-12-05 (tenth run in a row): `pg_lsclusters` showed `16 main`
present and **down**, `pg_ctlcluster 16 main start` (as ROOT) brought it up in under two seconds,
`psql -V` reported exactly `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)` — the source pin's build. CHECK
`pg_lsclusters` FIRST, ALWAYS. `apt-get source postgresql-16` is still needed separately for the
source tree (33 MB, ~3 s). **The `postgres` user cannot read the scratchpad directory**, so `psql -f`
on a script written there fails with `Permission denied`: write every harness script to
`/var/tmp/pglab`. Lesson 18 also edited `postgresql.conf` and restarted, which is safe here and is
the ONLY way to reach the wraparound rungs — but it makes `autovacuum_enabled=off` meaningless, so
measure anything needing tables left alone BEFORE the restart.

**Source provenance: the blob-SHA method is proven nine runs deep.** Compute
`sha1("blob <len>NUL" + bytes)` locally and compare against upstream's, read out of
`mcp__github__get_file_contents` DIRECTORY listings with `fields:["name","sha"]` — no upstream file
content enters the context. Lesson 18 verified THIRTEEN files across SEVEN listings, all first try.
Seven is more than lesson 17's four and the cost is visible: `src/include/access` alone is ~90
entries. **Group files by directory and prefer a listing you are already fetching**; if a file sits
alone in a huge directory, weigh the citation against the listing.

**THE BIG-FILE RECOVERY PATH, AND THE HASH TRAP IS NOW FULLY UNDERSTOOD.** `get_file_contents` on
anything over ~55 KB overflows the token limit and saves the raw JSON locally. Recover with
`json.load(f)` and take **element 0 ONLY** — element 0 is the prefixed content, element 1 is the raw
JSON envelope. **Joining both elements doubles the file (129,990 bytes instead of 64,387) and that,
not the newline, was the real cause of lesson 17's mismatch.** Strip the leading
`[Resource from github at ...] ` prefix with a regex, then `open(f,'w',newline='').write(t)` and
hash: lesson 18 got `d2b23e73` / 64,387 bytes on TRACK.md, exactly the repo blob, trailing newline
INTACT. Take element 0, strip the prefix, change nothing else. `TRACK.md`, the root `README.md`
(74 KB) and `TRACK-ARCHIVE.md` (37 KB) all need this path.

**Entry size: LESSON 18 CAME IN AT 52.7 KB, WITH A 14.0 KB DIGEST.** Against 54.7 (17), 54.9 (16),
48.7 (15), 64 (14), 56 (13). **FOUR sections and four Hands-On, decided before writing, is what
brought it back to 52.7 KB** — that answers the question lessons 16 and 17 left open: five sections
at this depth cannot hit 45-50 KB, four can. **Use four.** Two Mermaid diagrams at ~2.5 KB each is
still right. The digest overran because the 2026-12-04 edition had 68 stories and the previous run's
record needed correcting; 9-10 KB is the target. **The real constraint on a run is output**: every
file pushed must be emitted in full as a tool argument, so edit large pre-existing files **in place
on local disk with small scripted replacements** — the root `README.md` index is one row per line,
**edit the row, do not rebuild the table.** Lessons 11-18 all did this and it works.

**THERE IS A `WebFetch` TOOL HERE — DO NOT SPAWN SUB-AGENTS FOR FETCHING.** Confirmed again
2026-12-05: `ToolSearch select:WebFetch,WebSearch` loaded it directly. **It paginates** (`characters
N to 100000` plus an `offset` to continue; pagination recovers the tail but NOT the middle).
**NEW 2026-12-05: fetching two pages of the SAME host in one turn gets one of them
`RATE_LIMIT_EXCEEDED`** — one page per host per turn, or pair fetches across different hosts.

**Daily Diff procedure — THE DATED URL IS NOT LIVE AT 09:00 IST, AND THE 2026-12-04 RUN DREW THE
WRONG CONCLUSION FROM THAT.** That run found `/2026-12-04/` and `/2026-12-03/` both `client_error`
with the archive's newest at 2026-12-02, and concluded neither had published. On 2026-12-05 the
archive lists 159 editions including **2026-12-03 (58)** and **2026-12-04 (68)**: they publish LATE,
not never. **So: `/{today}/` will probably fail; go to `/archive/` FIRST (it lists dates with story
counts and is the cheapest probe), take the maximum fetchable UNCOVERED edition, and NEVER record an
edition as "did not publish"** — record it as "not yet published at fire time" and leave it
uncovered. **Editions covered: 11-08 through 12-02 inclusive, plus 12-04. THE 2026-12-03 EDITION
(58 stories) IS UNCOVERED AND IS THE ONLY GAP** — next run takes 12-05 if it has published, else
12-03. Unspent single items: two from 11-06, two from 11-18, five from 12-02 (brooker, kcsrk,
unum/usearch, anthropic, zalando, dashbit), five from 12-04 named at the end of the 2026-12-05
digest (arXiv:2608.06043 window functions — CLOSEST TO THIS TRACK, databricks admission control,
uber failover validation, radix63 bounded-buffer OOM, oldnewthing POSIX delete).

**A thin page is as dead an end as a JS-only one — pick a different deep-dive item.** Five failure
modes on record: a client-rendered page (11-28), a paywalled DOI (same), a content-free product
announcement (12-02), a post whose headline misattributes its own result (12-04), and a second page
of the same host refused by the rate limiter (12-05). The rule that keeps working: **quote the post's
own disclosing sentence and let it do the work.** When a post's claim contradicts a mechanism this
track has read, call it a hypothesis you did not verify; do not promote it to a correction. **And
when the deep-dive item rhymes with the day's lesson, say so in a closing paragraph** — 12-05 paired
Blacksmith's 4 KiB write / 4 MiB object amplification with the lesson's 2-bit change / 8 KB FPI, and
that paragraph is the most useful part of the digest.

**Mermaid.** Render every diagram with `mmdc` before pushing, then inspect the SVG: grep for a
literal backslash-n (must be zero) and read the node labels back out. **Label extraction needs
inner-tag stripping** — `class="nodeLabel"[^>]*>(.*?)</(?:span|p)>` with `re.S`, then replace inner
tags with `|` and `html.unescape`. All three of 2026-12-05's diagrams passed first time. **NOTE: a
successful `mmdc` run followed by `grep -c` returning 0 exits NONZERO and looks like a failure —
check the SVG exists and is >5 KB before believing an error.** Rules: quote every node label
containing parentheses, commas, `->`, `|`, `|=` or angle brackets; **never numeric HTML entities
such as `&#40;`** (they render as literal `&(`); named entities `&lt;` `&gt;` `&amp;` `&mdash;`
`&rarr;` all work (verified 12-05); never escape a quote inside a label, drop the inner quotes;
a semicolon in a `sequenceDiagram` message is a statement separator, use a comma; `<br/>` works in
edge and node labels; quoted edge labels on a decision node are fine; `direction TB` inside a
`subgraph` works, nested included. Lesson 18 used three subgraphs in `flowchart TB`, four in
`flowchart LR`, and a dotted inter-subgraph edge (`OLD -.->|"label"| NEW`), all correct.

**MEASURING: THE TRAPS, CUMULATIVE.** (1) In a multi-session `psql` harness the end-of-result marker
MUST be `\echo <marker>`, never `select '<marker>'` — a SELECT marker deadlocks the first time any
statement errors inside a transaction block. **(1b) DO NOT BUILD A FIFO HARNESS AT ALL.** Put each
holding session's script in a file ending `select pg_sleep(N); rollback;`, run it with
`psql -f ... &`, `sleep` past the stagger, then run the measuring session in the foreground and
`wait`; give holder *i* a leading `select pg_sleep((i-1)*0.5)` for a deterministic lock order
(proven to TWENTY holders). (2) A killed harness leaves `psql` children holding open transactions and
the next run's `DROP TABLE` blocks forever on AccessExclusiveLock; always start with
`pkill -f "psql -At"` plus `select pg_terminate_backend(pid) from pg_stat_activity where
backend_type='client backend' and pid <> pg_backend_pid()`. (3) `pg_stat_*` deltas around a single
statement read as ZERO unless you wait — `pgstat_report_stat` bails out below `PGSTAT_MIN_INTERVAL`
= 1000 ms (pgstat.c:121); use `sleep ~2` + `stats_fetch_consistency = none`. **(3b) a backend INSIDE
a transaction never idles long enough to flush its pending stats**, so run each configuration as its
own transaction and read the counter after COMMIT. (4) Read `pg_stat_activity.backend_xmin`/
`backend_xid` for a session FROM A DIFFERENT SESSION. (5) Prefer `EXPLAIN (ANALYZE, BUFFERS)` where
it will do — **but NOT for SLRU work: `pgBufferUsage` does not cover SLRU at all.** (6) `dirtied`
in `EXPLAIN (BUFFERS)` UNDERCOUNTS hint-bit activity; read the bytes, not the counter.
(7) `pg_walinspect` needs a FLUSHED LSN range and a FRESH table per measurement. **The cheapest
flush is `insert into <dummy> values(1); checkpoint;` after the statement you measured**; without it
`pg_get_wal_records_info` fails with `could not find a valid record after <lsn>`. (8)
`latestCompletedXid` will eat your experiment: anything depending on a reader examining another
backend's in-progress xid needs an unrelated third-session commit ("the bump"). (9) To read an
uncommitted xid from ANOTHER session use `pageinspect`. (10) A row's `xmin` system column IS the
subxid that inserted it. (11) `pg_visible_in_snapshot` IS WRONG FOR SUBXIDS BY DESIGN
(`xid8funcs.c` L60-L75); use `pg_xact_status`. (12) `mxid_age(0)` returns `INT_MAX`, not an error
(`xid.c` L124-L125). (13) `EXECUTE 'savepoint s1'` inside PL/pgSQL fails — generate the SAVEPOINT
statements into a `.sql` file with a shell loop. (14) Re-locking a row at an EQUAL-OR-WEAKER
strength from a sibling subtransaction creates NO multixact and consumes NO xid (heapam.c
L4466-L4530); every lock must be a genuine UPGRADE. (15) `count(distinct t_xmax)` fails with `could
not identify an ordering operator for type xid`; cast to text. **(16) NEW 2026-12-05:
`pg_control_checkpoint().next_xid` is the value from the LAST CHECKPOINT, not the live counter** — it
sat at `0:768` while 100,000 xids were burned. Use `pg_snapshot_xmax(pg_current_snapshot())`.
**(17) NEW: `oldest_xid` from `pg_control_checkpoint()` is of type `xid`, which has no `+ integer`
operator** — cast `::text::bigint` before doing limit arithmetic. **(18) NEW AND IT INVALIDATES
POST-HOC SNAPSHOTS: once `autovacuum_freeze_max_age` is low, anti-wraparound workers re-vacuum your
experiment tables behind you, `autovacuum_enabled=off` notwithstanding.** Read the numbers off
`VACUUM VERBOSE` DURING the run; a `pageinspect` read taken afterwards is worthless.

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

-- LESSON 17 (2026-12-04) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-04-postgres-multixacts-members-freezing/README.md (single README,
54.7 KB, not split -- the two SLRUs, the member flags, expansion and freezing are one vertical
slice: the quadratic member cost is unarguable only once the group layout, the 256-entry cache and
FreezeMultiXactId are all in view). Daily Diff 9.4 KB. Two Mermaid diagrams: the members-page
20-byte group layout with the address arithmetic beside it, and the full resolution path from
t_xmax down through the local cache and both SLRUs. Read the operational detail at the top of this
file first; this block is the index to it.

SOURCE PROVENANCE: `apt-get source postgresql-16` 16.15-0ubuntu0.24.04.1, eleventh run in a row,
same build the cluster runs. Series STILL 14, unchanged since 2026-11-28, and touches NONE of this
lesson's files. ELEVEN files byte-verified equal to upstream REL_16_15 =
7d3e000c5961a544302072058a1184e9a588837b across FOUR directory listings (access/transam,
access/heap, include/access, commands): multixact.c 0778a7c9 (3601 lines), multixact.h 246f757f
(165), README.tuplock 16f7d78b (233), heapam.c b2516535 (10793), heapam_visibility.c a7160013,
htup_details.h e01f4f35, slru.c 71ac70fb, slru.h a8a424d9, vacuum.c 3185062b, vacuumlazy.c
9fa88960, heapam.h edf8ec69. Also subtrans.c 62bb6101 and clog.c 4a431d58 for the
SimpleLruReadPage_ReadOnly comparison. Read IN FULL: multixact.h. Read in part (the entry's Sources table has the
exact ranges): multixact.c 1-68 / 109-180 / 315-325 / 400-565 / 877-1072 / 1180-1260 / 1364-1596 /
1630-1762 / 2352-2420 / 2646 / 2896-2897 / 3524-3583; heapam.c 149-245 / 4455-4530 / 5129-5290 /
6532-6830 / 7004-7100 / 7533-7690; heapam_visibility.c 1008-1110; htup_details.h 190-280;
vacuum.c 392 + 1146 + 1212-1218; README.tuplock 1-30 / 76-153; xid.c 119-128.

*** EVERY NUMBER IS MEASURED. *** PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), x86_64,
Linux 6.18, ext4, 2 vCPU / 8 GB RAM. block_size 8192, shared_buffers 128 MB, data_checksums off,
wal_log_hints off, synchronous_commit on, autovacuum_multixact_freeze_max_age 400000000,
vacuum_multixact_freeze_min_age 5000000. pageinspect + pg_walinspect. Six experiments; the
twenty-concurrent-holder pattern is trap (1b) at the top of this file and is the reusable
process result of the run.

AS TAUGHT, section by section:
(1) WHY TWO SLRUs -- lesson 16's open question, answered: a multixact is a VARIABLE-LENGTH array,
    so the offsets file is a prefix sum. Quoted the rejected one-file alternative (L19-L25), the
    "unlike subtrans.c, we have to preserve state across crashes" line (L43-L49) with
    README.tuplock L101-L105's reason (a multi may contain an UPDATE), and the deliberately
    INVERTED WAL rule (L27-L41). Comparison table against pg_xact and pg_subtrans.
(2) THE BYTE LAYOUT, exactly: 2048 offsets/page, 65,536 mxids per 262,144-byte segment; the 20-byte
    member group, 409 groups and 1636 members per page, 12 bytes abandoned, all four address
    macros. A member gets a WHOLE BYTE (MXACT_MEMBER_BITS_PER_XACT 8) of which only 0x00-0x05 is
    used, bought for an aligned uint32 flag-word write.
(3) THE MEMBER FLAGS ARE THE ENUM, and readers never read them: the six statuses,
    ISUPDATE_from_mxstatus as one comparison, the LOSSY reverse map MultiXactStatusLock[],
    GetMultiXactIdHintBits reducing the array to four bits, and THE HINGE --
    heapam_visibility.c L1082 short-circuits BEFORE L1085. Then the LW_EXCLUSIVE finding.
(4) THE WRITE PATH: MultiXactIdExpand does not expand (L440-L443), which makes
    MultiXactIdIsRunning's false permanent; its three steps including the dead-member filter whose
    comment says freezing depends on it. Then the quadratic law, mXactCacheGetBySet as the
    counterweight, the 256-entry cliff.
(5) FREEZING: five FRM_* verdicts, the five-step ladder, the proof that cutoffs->OldestMxact
    (vacuum.c L1146) and NOT MultiXactCutoff decides the common case, the two measured laws, and
    the TWO separate 32-bit wraparound axes.

MEASUREMENTS THAT REPRODUCED:
 - E1 THE BEST ONE FOR UNDERSTANDING: two FOR SHARE lockers then a FOR KEY SHARE on a virgin
   cluster. t_xmax went 745 (plain xid, infomask 0x03d2) -> 1 (0x13d2, +HEAP_XMAX_IS_MULTI) -> 2.
   Offsets entries 0..4 read 0,1,3,6,0 off disk: entry 0 reserved, nmembers(1)=3-1=2,
   nmembers(2)=6-3=3, entry 4 STILL 0 so the lookahead is EXACTLY ONE. Members group 0 =
   `00 01 01 01 | 00000000 | e9020000 | ea020000 | e9020000` -- slot 0 is the RESERVED slot with
   xid 0 and status 0, exactly as GetNewMultiXactId L1222-L1229 and GetMultiXactIdMembers
   L1573-L1580 describe. Both segment files were exactly 8192 bytes.
 - E2 ALL SIX STATUSES FROM ONE TRANSACTION, legal per README.tuplock L89-L94: five escalating
   savepoint locks plus an UPDATE gave mxid 6 = {752:0x00, 753:0x01, 754:0x02, 755:0x03, 756:0x04}
   and a second row gave mxid 7 = {757:0x00, 758:0x05}, with the on-disk status BYTES matching
   pg_get_multixact_members member for member. offsets 6/8/11/15/20/22 -> sizes 2,3,4,5,2.
   TWO UNPLANNED FINDINGS: (a) the new HOT version's t_xmax was a REUSED mxid 5 (the lockers-only
   subset) -- a measured mXactCacheGetBySet hit on the SET lookup; (b) the first attempt produced
   NO multixact at all because equal-or-weaker re-locks hit heap_lock_tuple's first_time
   short-circuit, which is ALSO how lesson 12's open item was closed: skip_tuple_lock = true at
   heapam.c L4509 is reached when a sibling subxact UPGRADES inside an existing multi.
 - E3 THE HEADLINE AND IT IS AN EXACT LAW: 20 real concurrent sessions, 0.5 s stagger, all FOR
   SHARE on ONE row. next_multixact_id 8 -> 27 (19 = N-1) and next_multi_offset 22 -> 231
   (209 = N(N+1)/2 - 1). Both exact. 1,045 bytes of member storage for one row.
 - E4 THE 256-ENTRY CLIFF: 200 distinct mxids give blks_hit 200 at ONE pass and 200 at TWO passes
   (second pass FREE). 400 give 400 / 800 / 1200 at 1 / 2 / 3 passes (every pass FULL price).
   blks_read 0 in all five runs -- 400 mxids is one offsets page and 800 members is one members
   page, so this is pure lock-and-scan traffic. Identical on MultiXactOffset and MultiXactMember.
 - E6 THE BEST PAIR IN THE LESSON: 2,000 rows, every t_xmax a LIVE lock-only multi. Two full
   sequential scans = 4,000 visibility checks = MultiXactOffset 0 / MultiXactMember 0 / Subtrans 0.
   A plain VACUUM over the identical 25 pages = EXACTLY 1 and 1, because all 2,000 rows share one
   mxid and the local cache served the other 1,999. Set against lesson 16's 105,500 Subtrans
   lookups for 500 tuples, this is the same SLRU primitive with the opposite cost model.
 - E5 THE PINNING LAW: with two lockers LIVE, both `VACUUM` and `VACUUM (FREEZE)` left relminmxid
   at 628 and t_xmax at 628/0x13d2 untouched (FRM_NOOP). Once the lockers were gone a PLAIN
   `VACUUM` set t_xmax to 0 with HEAP_XMAX_INVALID and advanced relminmxid to 629. Also: two
   transactions locking 2,000 rows consumed ONE mxid (627 -> 628) and TWO member slots.
 - E4 TIMING, A DELIBERATE NEGATIVE: 400 mxids took 1.394 / 0.914 / 1.014 ms per pass and 200 took
   0.547 / 0.533 / 0.445 ms -- ~2.4 us per resolution EITHER WAY. At lesson 16's ~18 ns per SLRU
   hit the 400 extra hits are 0.7% of the pass, so wall clock CANNOT see this cliff and the entry
   says so instead of inventing a speedup.

STILL OPEN AFTER LESSON 17:
(1) *** THE CONTRIBUTION CANDIDATE IS NOW RIPE AND SHOULD BE WRITTEN BEFORE LESSON 20. *** The
    missing-counter tally is NINE instances of one shape -- a cheap correct optimisation whose
    failure is invisible in production: 09 GetVictimBuffer retries, 10 skipped cleanup locks,
    11 wasted DeadLockChecks, 12 multixact expansion, 13 declined group clog update,
    14 GetSnapshotDataReuse hits, 15 declined hint bits, 16 subxid overflow, and NOW 17 --
    NEITHER mXactCache hit rate (by id or by set) has a counter, and neither does the eviction.
    The subxid case remains the strongest single example because procarray.c L312-L347's
    instrumentation already exists behind #ifdef XIDCACHE_DEBUG, which no distribution ships; the
    multixact case is the strongest OPERATIONAL example because the 256-entry cliff is a hard
    discontinuity that no view exposes.
(2) THE CONCURRENCY SHAPE OF THE TWO MULTIXACT SLRU LOCKS IS ENTIRELY UNMEASURED and it is the
    number operators actually need. Everything in lesson 17 was single-threaded. N backends each
    resolving distinct mxids in a loop, N = 1..32, find where aggregate throughput stops rising.
    Borodin's 2020 pgsql-hackers thread reports 80% MultiXactOffsetLock / 20% IO DataFileRead from
    a real production cluster and that raising NUM_MXACTOFFSET_BUFFERS from 8 helped; reproducing
    that on 2 vCPUs would make the case for a GUC or a per-page lock.
(3) FRM_RETURN_IS_MULTI was NOT observed. Needs a multi straddling FreezeLimit with two or more
    members worth keeping. -> lesson 18.
(4) Does a RELEASEd savepoint's lock survive in the multixact? MultiXactIdExpand keeps members that
    are TransactionIdIsInProgress, and a released subxid of a running transaction still answers
    true. Predict: releasing does NOT shrink the member array. UNTESTED, and it pairs with lesson
    16's open item (3) about PGPROC cache slots.
(5) PL/pgSQL EXCEPTION blocks are internal subtransactions (transam/README L179-L186). A loop with
    one per iteration taking an UPGRADED lock on one row should grow a multixact quadratically, and
    is the most plausible accidental route to member-space exhaustion in real application code.
    Untested from BOTH the subxid side (lesson 16) and the multixact side (now).
(6) The ERROR: multixact "members" limit exceeded path (GetNewMultiXactId L1231-L1260,
    OFFSET_WARN_SEGMENTS 20) has never been triggered; the quadratic law makes it reachable with
    ~65,000 lockers on one row.
(7) Carried from lesson 15, now THREE lessons old and lesson 18 OWNS it: the frozen-tuple exception
    to buffer/README rule 4; FREEZE_PAGE's 227 bytes per page; why lesson 15's E5 fpi_size was 0.
(8) Carried from lesson 13, FOUR lessons old: a persisted 0x03 SUB_COMMITTED on disk.
(9) Carried from lesson 14: GetSnapshotDataReuse hit rate (needs gdb or a patched build);
    pg_visible_in_snapshot's bsearch threshold of 30.
(10) Carried from lesson 12: quantify FOR KEY SHARE starvation against arrival rate. NOTE that
    lesson 12's OTHER open item -- reach skip_tuple_lock -- IS NOW CLOSED (E2, heapam.c L4509).
(11) Carried from lesson 11: confirm the lock partition assignment is content-addressed (needs a
    compiled probe calling LockTagHashCode); force a genuine DS_SOFT_DEADLOCK; measure
    FastPathTransferRelationLocks vs max_connections.

Throwaway tables left by this run, all in the default database: pg17_e1, pg17_e2, pg17_e3,
pg17_e4, pg17_c200, pg17_c400, pg17_f, plus the le32() helper function. Harness scripts live in
/var/tmp/pglab (NOT the scratchpad -- the postgres user cannot read it). Lesson 18 should use
pg18_*.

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
