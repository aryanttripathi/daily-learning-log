<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 35
resume-at: CAPSTONE -- all 35 items are checked, so the next run writes the capstone (Case C)
paused-tracks: none
run-playbook: THREE volumes now. tracks/postgresql-run-playbook.md (volume 1, traps 1-53),
  tracks/postgresql-run-playbook-2.md (volume 2, traps 54-78, CLOSED 2026-12-22), and
  tracks/postgresql-run-playbook-3.md (volume 3, traps 79 on). READ ALL THREE BEFORE MEASURING AND
  UPDATE VOLUME 3 IN THE SAME PUSH WHEN YOU LEARN SOMETHING ABOUT THE ENVIRONMENT.
  **Volume 1's Debian-patch audit one-liner is WRONG and is superseded by trap (54) in volume 2.**
  **Volume 2's claim that the by-reference push path escapes the 64 KB cap is WRONG and is
  superseded by trap (83) in volume 3 -- 64 KB is the cap for BOTH paths, and the lesson 35 entry
  had to be trimmed from 66,103 to 64,729 bytes to go out at all.**

source-pin: **THE GAP CLOSED ON 2026-12-22. The running binary IS 16.16 and the source package IS
  16.16 -- `postgresql-16 = 16.16-0ubuntu0.24.04.1`, `Installed` == `Candidate` == the extracted
  tree, and `SELECT version()` agrees.** Upstream REL_16_16 =
  `c0534eb02de050ac1035ad7b3ad7c3f02980f153`. A file whose local blob equals its REL_16_16 blob now
  has line numbers that are **EXACT for the running binary with no offset at all**. REL_16_15
  (`7d3e000c5961a544302072058a1184e9a588837b`) is no longer relevant and **NO BAND TABLE IS OWED TO
  ANY FUTURE RUN.** Still do the two cheap checks every run -- `apt-get update` BEFORE believing
  `apt-cache policy`, and the deb822 edit `Types: deb` -> `Types: deb deb-src` on lines 32 and 40 by
  number (trap (78)) -- and **state the pair in the entry, because the image can drift again in
  either direction.** `apt-get source` fetched 33.8 MB in 3 s this run.

  **BAND TABLES ARE RETIRED.** Every 16.16 -> 16.15 offset table built by lessons 21-34
  (`xlogreader.c`, `execnodes.h`, `executor.h`, `execTuples.c`, `execMain.c`, `heapam.c`,
  `nodeModifyTable.c`, `pathnodes.h`, `relnode.c`, `pathnode.c`, `allpaths.c`, `joinrels.c`,
  `clauses.c`) described a binary that is no longer installed. They stay verbatim in git history and
  in their own entries; **do not carry them forward and do not re-derive them.** The provenance
  procedure is now ONE directory listing per directory at REL_16_16 plus a local `git hash-object`,
  and the only question left is "did the Debian packaging patch this file", which trap (54)'s audit
  answers separately. **The lesson 32 `tts_tid` warning is also void**: the running binary now has
  `c5c36ae6`'s two `ExecForceStoreHeapTuple` assignments, and lesson 35 closed the item anyway.

  **STILL TRUE AND STILL THE RULE: never cite an upstream permalink with line numbers for a GUC
  definition.** `utils/misc/guc_tables.c` is Debian-patched (`extension_destdir` contributes it;
  trap (54)) and `storage/buffer/bufmgr.c` was found patched by lesson 31. Confirm defaults from
  `pg_settings`, where `source = 'default'` is stronger evidence than the C.

  **VERIFIED BYTE-EQUAL AT REL_16_16 THIS RUN -- cite freely.** `include/access/tableam.h`
  `6c5b0f17` (77,968 B), `relscan.h` `d03360ea` (6,829 B), `heaptoast.h` `5c0a796f` (4,899 B),
  `heapam.h` `edf8ec69` (14,115 B), `amapi.h` `2d70c567` (10,281 B), `table/tableam.c` `771438c8`
  (24,899 B), `table/tableamapi.c` `d7798b6a` (4,773 B), `heap/heapam_handler.c` `5a17112c`
  (76,500 B), `heap/heapam.c` `52999bd0` (342,774 B), `heap/heaptoast.c` `5bf0ff4a` (23,942 B),
  `index/indexam.c` `715e91e2` (29,900 B). **`tableam.h`'s one-hunk caveat from lesson 33 is void:
  at 16.16 it IS the binary's own header and every line, above and below L1922, is exact.** The
  per-directory blob indexes recorded by lessons 28-32 for `access/nbtree`, `executor/`, `optimizer`
  and `access/index` remain correct **as 16.16 blobs** and are still usable; what changed is that
  their "and also at 16.15" half is now redundant rather than load-bearing.

  **PROVENANCE NARRATIVE COMPRESSED TWICE.** The lesson 28 compression (2026-12-15) is at commit
  `04925f7f8a85fb720f581887eb532258027244e4`, blob `705197bf5257b3e06db72f2c99cd988ad8790a98`
  (70,591 bytes), front matter lines 1-157. The full two-tag narrative this block replaced on
  2026-12-22 is at commit `d46fcfc9a45dbecbb1c677b02f09bff513716f18`, blob
  `b82d4b0f625ffd29255469dd923fb9c9b6891de1` (62,776 bytes), front matter **lines 17-185** -- read
  it only if the image ever reverts to a binary older than its source tree.
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 33 shipped 2026-12-20, took row locking end to end, and DISCHARGED TWO
PROVENANCE DEBTS — `execMain.c` (lesson 32's "name only") and `heapam.c` (lesson 25's deliberate
drop) are both MAPPED, with the band tables in the front matter above.** The lesson's spine is that
**there is no tuple-lock conflict matrix**: `tupleLockExtraInfo[].hwlock` (heapam.c L144-L171) maps
the four tuple lock modes onto AccessShare / RowShare / Exclusive / AccessExclusive, and
`DoLockModesConflict()` — the ordinary lock manager's test, the same one `LOCK TABLE` uses — answers
everything. **Measured both ways: the 4x4 tuple matrix and the 4x4 table-level submatrix are
IDENTICAL IN ALL SIXTEEN CELLS** (ten conflicts, six not), and `README.tuplock` prints only the lower
triangle, so the six mirror cells had never been stated anywhere. The documentation prints both
tables and never says they are one table.

**THE SECOND FINDING IS ONE `if`, AND IT IS WORTH MORE THAN THE MATRIX.** `nodeLockRows.c` L182,
`if (!IsolationUsesXactSnapshot()) lockflags |= TUPLE_LOCK_FLAG_FIND_LAST_VERSION;`, is the entire
difference between silently dropping rows and aborting. Measured on one fixture (1,000 rows all
`status='open'`, a concurrent session closing 400 and committing while the reader blocks): under READ
COMMITTED the plan reads **`LockRows (actual rows=600)` directly above `Seq Scan (actual rows=1000)`,
Execution Time 1929.322 ms, no error, and the number 400 appears NOWHERE** — no counter, no `EXPLAIN`
line, no `pg_stat_*`; the only trace anywhere in PostgreSQL is the arithmetic gap between a
`LockRows` node's `actual rows` and its child's. Under REPEATABLE READ the identical script is
`ERROR: could not serialize access due to concurrent update`. **And `SELECT ... FOR UPDATE` therefore
does not merely lock a row — it replaces the version the statement returns**, which is why it turns
Hermitage's P4 lost update off (digest: T2's snapshot predates the commit, a plain SELECT returns 10,
the same statement with `FOR UPDATE` returns 11, final 12 instead of 11).

**THE SHARPEST ONE IS THE AMBIGUITY.** `nodeLockRows.c` has **exactly five `goto lnext` statements**
(L146 FDW, L195 `TM_WouldBlock`, L212 `TM_SelfModified`, L239 `TM_Deleted`, L275 EPQ qual failed) and
all five drop the row before `return slot` at L280, i.e. before the instrumentation wrapper counts
it. **`FOR UPDATE SKIP LOCKED` against a holder locking the same 400 rows produced plan output
IDENTICAL line for line to the EPQ case — same 600, same 1,000 — at 0.532 ms against 1929.322 ms, a
3,627x runtime difference by a different exit 80 lines away.** Only the timing separates them.

**AND THE COSTS CLOSED EXACTLY.** A row lock is **54 bytes of WAL with `main_data_length = 8`**, and
**all four lock modes write byte-identical WAL** (500 records, 51,507 B, mean 103.0 with four FPIs,
in every mode) because the mode rides in `infobits_set`. **Re-locking in the same mode writes
nothing; an upgrade writes a second 54-byte record.** The unexpected one: **`heap_update` emits an
`XLOG_HEAP_LOCK` record per NON-HOT update and none per HOT update** (16.16 L3637's
`if (need_toast || newtupsize > pagefree)`, the comment at L3650, the XLogInsert at L3715) — measured
**100 LOCK / 99 UPDATE / 1 UPDATE+INIT / 0 HOT at fillfactor 100; 0 LOCK / 100 HOT at fillfactor 50;
19 LOCK / 19 UPDATE / 81 HOT on the second pass** — so the WAL stream is a HOT-ratio oracle. And the
infomask table: `t_xmax` **812 -> 7** when a second KEY SHARE locker arrives (`HEAP_XMAX_IS_MULTI`
being the only thing distinguishing two disjoint ID spaces in one 32-bit field) **and it STAYS 7
after both commit**; `FOR UPDATE` is `EXCL_LOCK` + `KEYS_UPDATED` (0x03C2 / mask2 0x2000).
**The next run takes lesson 34, parallel query.**


PREVIOUSLY: lesson 32 shipped 2026-12-19 with the executor — the self-rewriting `ExecProcNode`
pointer, the 3.09 / 9.21 / 64.39 ns three-way dispatch decomposition, the `xmin` slot-type oracle
that runs the opposite way to intuition, and `tbm_intersect`'s wrong-but-exact `BitmapAnd`. Lesson 31
shipped 2026-12-18 with the planner and its cost-model inversion.


The syllabus was written on 2026-10-19, the day the SQLite track's capstone shipped. The track was
paused on 2026-10-30 at Aryant's request so that JanusGraph could be the active subject; that track
ran 28 lessons and closed with its capstone on 2026-11-27, and this file was restored from commit
`b15be247946f61b279b6fc0491fd9db5b8228b0b` (blob `334867d68ca1a206a738886ba23de59d1d8d38be`,
83,498 bytes) by that run, byte-for-byte verified before editing. `tracks/postgresql.md` was
deleted in the same commit, as its own "How to resume" instructions required. Nothing in the
syllabus changed while the track was paused.

The order follows PostgreSQL's actual source layout rather than a textbook outline. It was built from
two pieces of primary evidence read on 2026-10-19: the chapter list of
[Part VII Internals](https://www.postgresql.org/docs/current/internals.html), and the ~25 in-tree
design documents under `src/backend/{access,executor,optimizer,replication,storage,utils}/**/README*`
in `postgres/postgres@45fc51fc`, which is where the project writes down how each module actually
works. The full list is in this file's git history at commit
`04925f7f8a85fb720f581887eb532258027244e4`. Those READMEs are the backbone of this track; the
documentation and `doxygen.postgresql.org` are the supplement. The layering runs: on-disk format → shared-memory buffers and locks → MVCC →
isolation → WAL and recovery → access methods → planner and executor.

**Why PostgreSQL after SQLite.** The four tradeoffs the capstone identified — catalog placement,
writer concurrency, cost-model resolution, and the verification oracle — are each resolved the
*opposite* way here: a catalog of real tables, many concurrent writers with per-tuple visibility,
a floating-point cost model, and no `integrity_check` at all. Every lesson in this track should be
readable as the other answer to a question SQLite already answered.

## Notes For The Next Run — READ THIS FIRST

**NOTE BLOCK POLICY, unchanged since 2026-12-06:** rotate the oldest note, keep **two**, cap your own
at **~6 KB, an index into the entry and not a restatement of it.** Lesson 33's note was archived today
(TRACK-ARCHIVE-**2**.md, row `PG 33`), leaving 34 and 35. Measurements go in the entry, tooling in the
playbook; this section is about the TRACK.

**ALL 35 ITEMS ARE CHECKED. THE NEXT RUN WRITES THE CAPSTONE — THIS IS CASE C, NOT CASE B.** Do not
invent a lesson 36 and do not start a new subject before the capstone exists. Items 01-10 shipped
2026-10-20 to 2026-10-29, the track paused 29 days for JanusGraph, then 11 on 2026-11-28 through
**35 on 2026-12-22**, one per day with nothing skipped and nothing backfilled; all thirty-five are
indexed in the root [`README.md`](README.md). **No syllabus revision was needed at any point in Part
VII** — lesson 35's title named two things ("what `heap` assumes" and "what a different table AM must
supply") and the entry delivered both, plus the two items lesson 34 handed it by name and the
`tts_tid` item it inherited from lesson 32.

**WHAT THE CAPSTONE OWES, in priority order.** It is the whole system end to end, one diagram
covering every layer, the cross-cutting tradeoffs, and a project-scale exercise — and this track has
four specific debts it must either pay or abandon **in writing**:

1. **`execExpr.c` / `execExprInterp.c` are WHOLLY UNREAD after four consecutive lessons naming them.**
   This is the largest hole in Part VII and the capstone is the last chance. Pay it or state the
   abandonment with the reason.
2. **The missing-counter contribution register is TWENTY-THREE deep, unwritten, and BLOCKED ON A
   HUMAN** (it needs Aryant to post to `pgsql-hackers`; an unattended run must not). It is a blocked
   item, not a to-do. The entries and the two TRACK-ARCHIVE volumes hold all twenty-three —
   **summarise and point, never re-list.** The strongest remains
   `pg_stat_replication_slots.spill_bytes` omitting `ReorderBufferDiskChange`'s 8-byte `Size` prefix
   per change (230,400,000 reported vs 233,600,000 on disk). Lesson 35 adds no new one and says so:
   its two candidates (the 2x TOAST `index_fetch_tuple`, and the absence of any view reporting
   parallel-scan chunk size) are **written as §Next Steps items 3 and 4 rather than register entries**,
   because neither was confirmed from outside a custom extension.
3. **Expired and unowned, the capstone's or nobody's:** `BitmapAnd`'s N x `work_mem` peak and
   `4bd8a961`'s failure past the resident working set (lesson 32's, formally expired at 34);
   `nodeBitmapHeapscan.c`'s prefetch machinery (seven lessons now); `heap_lock_tuple`'s 350-line body
   and the MultiXact member walk (33); MultiXact visibility in `pg_stat_*` (33); `WHERE CURRENT OF`
   and `execCurrent.c` (33); EPQ's unattributed re-execution cost (33); bottom-up index deletion,
   `amcostestimate` and the Mackert-Lohman `T > b` branch, extended statistics vs local clustering
   (31); the tuplecid Assert, the nine `stream_*` callbacks, the `catalog_xmin` horizon, logical
   decoding on a standby, TOAST reassembly (27); the lost-wakeup race under GDB, cascading
   replication and `becameHistoric`, promotion and timeline switching (26); lesson 24's hot-standby
   freeze path; LP_DEAD on a standby (30); and from 34, the 16 kB publish threshold and `Gather
   Merge`'s startup latency, both argued from code and never measured.
4. **The standing GUC debt, never paid and deliberately so:** `wal_level` is `replica`,
   `data_checksums` is OFF and `wal_log_hints` is OFF, all at `source = default`. A capstone exercise
   that turns any of them on changes every hint-bit and LP_DEAD number in lessons 27-30 and must say
   which it changed (trap (46)).

**WHAT THE CAPSTONE INHERITS THAT IS GOOD.**

- **GIFT 1: the provenance problem is SOLVED, not merely managed.** The binary and the source tree
  are both 16.16. See `source-pin` above: one directory listing per directory plus a local
  `git hash-object`, no band tables, no second tag. Budget two tool calls, not twenty.
- **GIFT 2: a table AM can be built, compiled and registered in this container in about ten
  minutes**, and lesson 35's entry carries the whole recipe in its Hands-On (trap (81) carries the
  operational half). **The same technique censuses any function-pointer table in the engine** —
  `IndexAmRoutine`, `tsmapi.h`, an FDW. If the capstone wants one new measurement rather than a
  synthesis of old ones, this is the cheapest strong one available.
- **GIFT 3: exact page counts are free.** `char(1000)` gives exactly 7 rows per 8,192-byte page, so
  `target * 7` rows lands on any block count on the first attempt. Lesson 35 built 4,095, 4,096 and
  6,144 with no trimming loop. Any block-threshold question in the engine pins in two statements.
- **GIFT 4: lesson 34's §0-§6 and lesson 35's §0-§6 are the index for Part VII's last two days.**
  Do not re-teach them; cite them by section.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-21 INCLUSIVE.** Lesson 35 took **12-21 (70
stories)**. **The trailing-slash discovery changes the standing rule**: the front page still lags by a
day (it returned a stored copy dated 12-20 this run), but a dated URL that 404s with a trailing slash
may resolve without one — `/2026-12-21/` was a client error and `/2026-12-21` fetched live and whole.
**So the honesty rule is now: try BOTH URL forms before recording an edition as unpublished.** Lesson
34's run recorded 12-21 as not-yet-published and was right about the day but for the wrong reason;
that is the tenth time the rule has paid and the fourth consecutive run. **THE NEXT RUN TAKES 12-22
IF IT HAS APPEARED, PLUS ITS OWN DAY; pair them (~7 KB each) if both are there.** Digest **16.2 KB
for one edition** (14.1 / 10.7 / 12.5 / 11.8 for the four before) — over the band again, same cause
as lesson 34: the deep dive is a direct architectural read against the lesson rather than a summary.
Deep dive was **`chmig`** (github.com/ClickHouse/chmig), ClickHouse's Postgres migration tool for
managed instances with no WAL access, read against lesson 35's own measurements: **its 128 MB copy
chunks are `ctid` ranges, which is a `TidRangeScan`, which exists only because two OPTIONAL table-AM
callbacks exist** (`scan_set_tidrange` / `scan_getnextslot_tidrange`, census arm N), and **the one
failure mode its design has to engineer around — "a non-HOT update can move a row into a chunk that
hasn't been read yet" — is `heap`'s TID instability**, the one thing §6.1 says an AM cannot escape.
Published numbers the digest quotes: **91 s snapshotted with dead tuples growing 25k to 93k in 60 s,
against 133 s chunked with dead tuples flat at 4k-22k**; statement triggers **-7 %** TPC-B against a
row trigger's **-10 %**, and 2.5x vs 5.9x on a bulk DELETE. Caveat stated: v0.1, and the applier's
55k keys/s is a local figure the design itself says will be lower cross-network.
**Unspent and strong: ParadeDB's filter-aware vector search** (one index for text, vectors and
filters, filters into a bitset BEFORE a vector is loaded, 90.32 QPS at 100 % recall on 28M rows,
and `pg_search` really does set both `amgettuple` and `amgetbitmap` — **the index-AM mirror of lesson
30 and the obvious capstone pairing**), **pg2redis** (RESP server as a background worker over
catalog tables via SPI), **Jolt** (Postgres on managed disks at 94-104 % of local NVMe, now in four
consecutive editions), **MVCC implemented inside SQLite** (12-18), and the **`gve` hardware-GRO
driver silently discarding TCP payloads** (12-20), which is instrument rot in a NIC.
**`pg_vexec` is STILL not citable — no URL for it has been seen in any edition.** Lever unchanged:
~7-8 dense topic-phrase theme bullets per edition from the first draft, never a per-story list.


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
- [x] 26 — Streaming replication: walsender, walreceiver, and physical replication slots
- [x] 27 — Logical decoding: the reorder buffer and the output plugin callbacks

### Part VI — Access methods (`access/nbtree`, `indexam`)

- [x] 28 — nbtree: the Lehman-Yao variant, the high key, and right-links
- [x] 29 — nbtree page splits, deduplication, and the half-dead page deletion dance
- [x] 30 — The index AM interface: `amgettuple`, `amgetbitmap`, and the bitmap heap scan

### Part VII — Planner and executor (`optimizer`, `executor`)

- [x] 31 — The planner: `RelOptInfo`, `Path`, the cost constants, and the join-order search
- [x] 32 — The executor: the `PlanState` tree, `ExecProcNode`, and tuple slots
- [x] 33 — Row locking in the executor: `LockRows`, `table_tuple_lock`, and EvalPlanQual re-checks
- [x] 34 — Parallel query: parallel safety, the Gather node, and shared tuple queues — **also owns the parallel vacuum path (`vacuumparallel.c`, `parallel_vacuum_bulkdel_all_indexes`, `parallel_vacuum_get_dead_items`), assigned here by lesson 24 after lesson 19 read it only at its call sites; take it or abandon it in writing**
- [x] 35 — The table AM interface: what `heap` assumes and what a different table AM must supply — **delivered by BUILDING a second table access method: 300 lines of C compiled against the running server's headers, `CREATE ACCESS METHOD`-ed, 41 of 45 slots wrapped with counters. Paid both of lesson 34's debts (the three `parallelscan_*` slots, `amparallelvacuumoptions`) and closed the inherited `tts_tid` item.**

<!--
NOTE BLOCK POLICY (set 2026-10-12, lesson 27 of the SQLite track; carried into the PostgreSQL track
2026-10-19; AMENDED 2026-12-06 BY THE LESSON 19 RUN, which took BOTH options lesson 18 offered).
This block holds the scope and handover notes for the **TWO** most recent lessons only (it was
three until 2026-12-06), and **a new AS TAUGHT note is capped at ~6 KB and must be an INDEX into
its entry, not a restatement of it** -- the entries are permanent and indexed, so a note that
repeats them is duplication. Operational knowledge about the container and the tooling does NOT
belong here either: it lives in the two run-playbook volumes under tracks/.
Older notes are not deleted: they are preserved verbatim in this file's own git history, and
TRACK-ARCHIVE.md records exactly which commit and blob to read for each archived range. Never drop
a note without adding its archive row first.

-- ARCHIVED NOTES: SQLITE 01-33, POSTGRESQL 01-26 -----------------------------------------------
CONSOLIDATED 2026-12-15 BY THE LESSON 28 RUN. This block previously held sixteen near-identical
per-lesson stubs (PostgreSQL 10 through 25), each repeating a commit SHA, a blob SHA and a line
range that TRACK-ARCHIVE.md already records authoritatively. At ~18 KB they were a third of this
comment block and every run had to re-emit them to add one new stub. They are replaced by this
paragraph; NOTHING has been lost and no archive row has been dropped.

  * **TRACK-ARCHIVE.md is the authoritative index.** Every archived note range has a row there
    naming the exact commit and blob to read, including SQLite rows up to "31 - 33" and PostgreSQL
    rows "PostgreSQL 10", "PG 11" through "PG 25", and now "PG 26".
  * **The notes themselves are intact in this file's git history.** Reading one is: take the
    commit from its TRACK-ARCHIVE.md row, `get_file_contents` TRACK.md at that commit (the older
    blobs, around 60 KB, still return inline; the newer ones do not and need the
    oversized-result recovery in playbook volume 1), and read the line range the row gives.
  * **Durable findings were never left only in a note.** Each was carried forward into the front
    matter above, into the root README's narrative, or into a playbook volume as a numbered trap.
    The notes are a record of what a run *believed*, which is why they are kept at all.
  * **The sixteen stubs are themselves preserved** in this file's git history at commit
    `04925f7f8a85fb720f581887eb532258027244e4`, blob
    `705197bf5257b3e06db72f2c99cd988ad8790a98` (70,591 bytes), lines 360-583.

-- LESSON 26 (2026-12-13) NOTE ARCHIVED ON 2026-12-15 -------------------------------------------
Lesson 26's note (streaming replication) was rotated out by the lesson 28 run. Verbatim in this
file's git history: TRACK.md at commit `04925f7f8a85fb720f581887eb532258027244e4`, blob
`705197bf5257b3e06db72f2c99cd988ad8790a98` (70,591 bytes), lines 584-673. **Row "PG 26" in
TRACK-ARCHIVE-2.md records what was carried forward** -- the `replication/` byte-equality index, the
three band tables, the lost-wakeup bug `2ac618d7` present in the running binary, and the two-cluster
recipe plus Debian config trap now living as playbook volume 1 traps (41)-(46). Its one still-open
item, that race under GDB, is in the open-items list above.

-- LESSON 28 (2026-12-15) NOTE ARCHIVED ON 2026-12-17 ------------------------------------------
Lesson 28's note (nbtree's high key and right-links) was rotated out by the lesson 30 run. Verbatim
in this file's git history: TRACK.md at commit `f414300193e3e08da40379da67668178eccc48f3`, blob
`a0cf1b3a51535a2ecbe0a7b32b6ab18ece3e728a` (46,762 bytes), lines 398-465 (5,885 bytes). **Row
"PG 28" in TRACK-ARCHIVE-2.md records what was carried forward** -- the access/nbtree byte-equality
index (re-verified by lesson 30), the discharged nbtpage.c band table, and the Debian-patch
instrument-rot finding now living as playbook volume 2 trap (54).

-- LESSON 29 (2026-12-16) NOTE ARCHIVED ON 2026-12-18 ------------------------------------------
Lesson 29's note (nbtree splits, deduplication, page deletion) was rotated out by the lesson 31 run,
leaving 30 and 31 below as the policy requires. Verbatim in this file's git history: TRACK.md at
commit `edbd51c5aa01676b23097307d38e76fb23d05502`, blob
`00d020ae8231fdfdaa172e9dbcb0e5a85154fa38` (47,152 bytes), lines 402-470 (5,981 bytes). **Row
"PG 29" in TRACK-ARCHIVE-2.md records what was carried forward** -- the discharged nbtpage.c band
table (compressed into the front matter above), the `_bt_findsplitloc` / dedup / page-deletion
section index, the `record_length = 64 + bd0 + bd1` closure, and playbook volume 2 traps (58)-(62).

-- LESSON 30 (2026-12-17) NOTE ARCHIVED ON 2026-12-19 ------------------------------------------
Lesson 30's note (the index AM interface) was rotated out by the lesson 32 run, leaving 31 and 32
below as the policy requires. Verbatim in this file's git history: TRACK.md at commit
`844c2ce7d06fe2ced6a4f5632f5edeb00ebcd3c5`, blob
`39c91f3de808beca386c51a058839948d7a14689` (47,315 bytes), lines 396-465 (5,936 bytes). **Row
"PG 30" in TRACK-ARCHIVE-2.md records what was carried forward** -- the `access/index` +
`tidbitmap.c` + scan-node byte-equality index (re-verified in part by lesson 32), the
`IndexAmRoutine` / indexam.c section index, `MaxTIDsPerBTreePage = 1358`, `maxentries =
work_mem_bytes / 64` (reconfirmed from the planner side by 31 and from the AND side by 32), the
`_bt_killitems` all-or-nothing rule, and playbook volume 2 traps (63)-(65). Its open item (2), the
`maxentries/2` reading, was RESOLVED by lesson 31; `tbm_union`/`tbm_intersect` and
`BitmapAnd`/`BitmapOr` were RESOLVED by lesson 32. Still open from it: LP_DEAD on a standby, and
`nodeBitmapHeapscan.c`'s prefetch machinery.

-- LESSON 31 (2026-12-18) NOTE ARCHIVED ON 2026-12-20 ------------------------------------------
Lesson 31's note (the planner: RelOptInfo, Path, the cost constants, the join-order search) was
rotated out by the lesson 33 run, leaving 32 and 33 below as the policy requires. Verbatim in this
file's git history: TRACK.md at commit `538262459b8c538ca6dbdd7a569f8a46fbe67070`, blob
`59bc2d4b0fc867d81e6ad2eb6f678a15f6dfc8c4` (53,654 bytes), lines 461-535 (6511 bytes). **Row
"PG 31" in TRACK-ARCHIVE-2.md records what was carried forward** -- the optimizer byte-equality index
and the five band tables (all compressed into the front matter above), the cost-model inversion
trick as playbook volume 2 trap (68), the `pg_stats.correlation` blind spot, the GEQO cutover at
`geqo_threshold = 12`, and the resolution of lesson 30's `maxentries/2` open item. Its still-open
items -- `amcostestimate` as a black box, the Mackert-Lohman `T > b` branch, and extended statistics
vs local clustering -- are in the open-items list above.


-- LESSON 32 (2026-12-19) NOTE ARCHIVED ON 2026-12-21 ------------------------------------------
Rotated out on schedule by the lesson 34 run; archive row `PG 32` in TRACK-ARCHIVE-2.md gives the
commit, blob and line range. Durable findings were carried forward before it was dropped: the
executor byte-equality index is folded into the front matter above; the three-way dispatch
decomposition (3.09 / 9.21 / 64.39 ns per tuple per node, and EXPLAIN ANALYZE at 20.9x the node) and
the `tbm_intersect` wrong-but-exact finding are in the entry, which is permanent; `OFFSET (SELECT 0)`
is playbook volume 2 trap (69) -- **and lesson 34 found its boundary: it de-parallelises a query
entirely, trap (77)**; the `(g * 7919) % 1000` overflow is trap (70). Its `tts_tid` item is listed
in the open-items section above, now four lessons old.


-- LESSON 34 (2026-12-21) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-21-postgres-parallel-query-gather-tuple-queues/README.md (single README,
59.6 KB, not split -- the gate, the worker count, the DSM, the ring and the two drains are one
argument about what a tuple costs to leave the process that produced it). Daily Diff 14.1 KB for ONE
edition (56 stories). **Seven numbered sections (a §0 provenance section plus §1-§6), SIX measured
arms, three diagrams in the lesson plus one in the digest, seventeen sources: 4.8 KB OVER lesson 33**
-- the overrun is §1, which carries four separate plan-shape tables, and §4, which carries two
regressions and a crossover bracket. All four Mermaid diagrams rendered from the FINISHED markdown
with every label read back out of the SVG; **newly confirmed on top of lessons 27-33's set:
`&sup1;&sup2;` adjacent inside a quoted label (rendering 2^12), `:=` inside a node label, `&rArr;`
opening a label, and `direction TB` inside a subgraph of a `flowchart LR`. NEWLY BROKEN:
`&#8323;` -- a NUMERIC entity renders as a literal `&` followed by the character. Named entities
only. Trap (76).**

WHAT LESSON 34 OWNS, so no later lesson re-teaches it: **the entry's sections are the index.** §0 is
the trap (54) re-run (14 series entries, 24 path lines, no hits), a SIXTEEN-file byte-equal table,
the one-row `clauses.c` band and the `vacuum.c` name-only ban. §1 is the gate: planner.c L358-L374's
**six cheap tests** and the `else` at L370-L373 that fabricates UNSAFE without scanning, the four
clauses.c functions (`max_parallel_hazard` L714, `is_parallel_safe` L733 with its L745 short-circuit
and L761-L768 `safe_param_ids` loop, `max_parallel_hazard_test` L774 whose three-arm switch IS the
label semantics, `max_parallel_hazard_walker` L809), the **eight `IsA` arms** at
L830/836/850/859/870/882/911/932, and **the rowMarks arm L936-L940**. §1.4 is the inlining finding,
§1.5 the SAFE/RESTRICTED projection-placement distinction, §1.6 the 3028/186/86 census. §2 is
`compute_parallel_worker` allpaths.c L4225 (16.15 L4210) and its four callers. §3 is the **two DSM key
namespaces** (parallel.c's 15 at 0xFFFF…, execParallel.c's 10 at 0xE00…), `ParallelWorkerMain` L1288's
restore sequence, and the **13/13/12/13/5 arm counts against `ExecInitNode`'s 42**. §4 is tqueue.c
WHOLE (210 lines), `PARALLEL_TUPLE_QUEUE_SIZE` 65536 at execParallel.c L70, `struct shm_mq`'s nine
members, the quarter-ring flush at shm_mq.c L539 / L626, the three-caller `force_flush` table, and
`TupleQueueReaderNext` L176's zero-copy return. §5 is `gather_getnext` L264, `gather_readnext` L312
(sticky, not fair), and nodeGatherMerge's `gm_slots[0]`-is-the-leader layout with
`MAX_TUPLE_STORE` 10 and the two-phase `nowait` init at L444-L518. §6 is parallel vacuum.
**NOT read: `heap_parallelscan_nextpage` / `ParallelBlockTableScanDesc` ENTIRELY (so how any of the
thirteen nodes divides work is untouched), `dsa.c`/`dsm.c`, `shm_mq_receive_bytes`'s wrap handling,
lmgr's group-locking rules, parallel `CREATE INDEX`, `applyparallelworker.c`, `vacuumlazy.c`'s side
of the dead-items array, and `execExpr*.c` still, for the third consecutive lesson.**

MEASUREMENTS THAT CLOSED EXACTLY, in the entry's tables rather than here: **the worker ladder
0/1/2/3/4 at 1000/1500/3500/10000/28000 relpages**, confirmed a second way by sweeping
`min_parallel_table_scan_size` over six values on ONE 28,000-page table (4/3/2/2/1/0, every value
predicted first) and **pinned to one block at the 1->2 edge (74664kB -> 2 workers, 74672kB -> 1)**;
**`Workers Planned: 4` unchanged while `Workers Launched` went 4/4/2/1/0** across
`max_parallel_workers` 8/4/2/1/0; **the parallel-safety matrix**, where a PL/pgSQL RESTRICTED label in
a WHERE clause removes the Gather entirely while the same label in a target list keeps it and moves
the function above it (worker `Output: k` vs Gather `Output: p_restricted(k)`); **181.886 ms SAFE vs
291.673 ms RESTRICTED vs 313.951 ms serial** on 39,550 rows -- the label giving back **83% of a 1.73x
speedup with identical `Workers Launched: 2`**; **the two-slope queue regression** (serial
22.601 ms + **10.23 ns/row**, R² 0.971; two workers 16.283 ms + **31.69 ns/row**, R² 0.968 -- so
**21.45 ns per tuple** of funnel and a **6.318 ms** head start) with the crossover **bracketed between
205,660 and 237,300 rows** by raw minima; **buffer aggregation at `shared hit=3500` = relpages in
both the serial and the parallel plan**; and **parallel vacuum launching exactly
(eligible indexes − 1) workers: 0/1/2/3/4 for 1-5 indexes**, with a 2-block partial index failing to
*count* (two-index table -> zero workers) and `max_parallel_maintenance_workers = 2` capping a
5-index table at 2 despite `PARALLEL 4`.

THE SURPRISE WORTH REPEATING, and it is two things. **First: the hazard is read from the RAW PARSE
TREE, so a parallel-unsafe SQL function disables parallelism for a plan that contains no trace of
it.** A one-statement SQL function is inlined by `eval_const_expressions`, which runs *after*
planner.c L366; all three labels printed the identical `Filter: (k < 5)` and only the UNSAFE one lost
its Gather. The comment at L383-L386 says `parallelModeOK` "can't change after this point" and that
is exactly why. **Second: one `FOR UPDATE` on a 1,000-page table removes four workers from a
28,000-page scan in the same query.** `clauses.c` L936 sets UNSAFE -- not RESTRICTED -- on any `Query`
with `rowMarks`, and `query_tree_walker` reaches subqueries, so the row-marked relation being 3.6% of
the pages read does not matter. Deleting the two words restores a 4-worker plan. That is lesson 33's
hinge, measured.

HONEST LIMITS STATED IN THE ENTRY: **the box has 2 vCPUs**, so a 4-worker plan is five processes on
two cores; `parallel_tuple_cost` was **set to 0** for the queue sweep, which is exactly the number
that would otherwise have stopped the planner choosing the shape; **the fitted break-even of 294,000
rows DISAGREES with the measured bracket of 205,660-237,300, and the entry states the disagreement
and its cause** (both series bend upward above ~200k rows; the fit is dominated by the low end)
rather than averaging it away; the 16 kB publish threshold and `Gather Merge`'s startup latency are
**argued from code and NOT measured**; every number is single-backend, primary-only, uncontended,
128 MB `shared_buffers`, 4 MB `work_mem`.

ONE PROCESS WIN WORTH CARRYING: **trap (69)'s `OFFSET (SELECT 0)` pipeline instrument CANNOT be used
inside a parallel plan -- it de-parallelises the query completely.** The first attempt at isolating
per-tuple queue cost wrapped the scan in `OFFSET (SELECT 0)` to force every row above the aggregate,
and `EXPLAIN` came back `Aggregate -> Limit -> InitPlan -> Seq Scan` with no Gather at all. One
`EXPLAIN`, not a table of meaningless numbers -- lesson 32's rule paid again. The fix was to hold the
scan constant and vary only selectivity, which is a better instrument anyway. Trap (77). A second:
**the deb822 `sources.list.d/ubuntu.sources` edit is `Types: deb` -> `Types: deb deb-src` on lines 32
and 40**; the playbook gave the line numbers but not the substitution, and `sed 's/^# deb-src/deb-src/'`
is a silent no-op on this format. Trap (78).

Objects left: **pg34a-e (1,000/1,500/3,500/10,000/28,000 pages, ~355 MB together), pg34v1-v5
(300,000 rows each with 1-5 btree indexes of 825 blocks), pg34vs (two indexes, one of 2 blocks), and
seven test functions.** The five page-ladder tables rebuild in **4.8 s** from the Hands-On recipes.
**THIS CONTAINER IS FRESH EVERY RUN** -- none of lesson 33's eight fixtures existed, the cluster was
`down` and had to be started as root, `apt-get source` fetched 33.8 MB in 3 s.
**Treat every "objects left" line in this file as a courtesy, never as a precondition.**
**No extension was needed or installed this run** -- not `pageinspect`, not `pg_walinspect`. Nothing
was `ALTER SYSTEM`-ed; all six parallel GUCs were moved **per-session only**; `wal_level` `replica`,
`data_checksums` off, `wal_log_hints` off, `source = default`, untouched. No `CHECKPOINT`, no
`kill -9`.

-- LESSON 35 (2026-12-22) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-22-postgres-table-am-interface/README.md (single README, 66.1 KB, not
split -- the vtable, the guard, the census and the chunk ladder are one argument about what "a
different table AM" actually has to do). Daily Diff 16.2 KB for ONE edition (12-21, 70 stories).
**Seven numbered sections (a §0 provenance section plus §1-§6), 23 measured arms, three diagrams in
the lesson plus one in the digest, 22 sources: 6.5 KB OVER lesson 34** -- the overrun is §3, which
is three census tables of 21 arms, and §4.3, which carries four measurement tables. All four Mermaid
diagrams rendered from the FINISHED markdown with every label read back out of the SVG; **newly
confirmed on top of lessons 27-34's set: `&ge;` and `&amp;` inside a quoted node label (the latter
rendering a literal ampersand in `&heapam_methods`), `&rArr;` mid-label, `direction TB` inside a
subgraph of a `flowchart TB`, and the word `div` as a readable stand-in for `/` in a formula.**

**THE METHOD IS THE FINDING AND IT IS REUSABLE.** This lesson did not read `heap` from inside; it
**built a second table access method** and made `heap` answer by being wrapped. `apt-get install
postgresql-server-dev-16 build-essential` works in this container (network allowlist covers the
Ubuntu archive), `gcc` and `make` are present, and a PGXS extension compiles clean against
/usr/include/postgresql/16/server in ~10 s. **Volume 2 trap (81) has the whole recipe.** The handler
is `memcpy(&m, GetHeapamTableAmRoutine(), sizeof(TableAmRoutine))` then replace slots with counting
wrappers; `tamtrace_report()` returns `(callback, calls, first_seq)` from per-backend statics, so
one `psql -f` session is one measurement series and `reset`/statement/`report` is the unit.
**Anything in this engine that is reached through a function-pointer table can now be censused the
same way** -- the index AM (`IndexAmRoutine`), the tablesample AM (`tsmapi.h`), an FDW.

WHAT LESSON 35 OWNS, so the capstone does not re-teach it: **the entry's sections are the index.**
§1 is the 45 slots in eleven groups with each group's first line, the 37/2/6 mandatory/paired/
optional split, `heap` filling 44 of 45 (`finish_bulk_insert` is its one NULL), and
`GetTableAmRoutine`'s 39 Asserts at tableamapi.c L52-L105. §2 is `heap_getnext`'s pointer-identity
guard at heapam.c L1153 and its two in-handler callers (L1329 `index_build_range_scan`, L1810
`index_validate_scan`), plus `heapam_relation_toast_am` L2085 returning `rel->rd_rel->relam`. §3 is
the 21-arm callback census. §4 is the three `parallelscan_*` slots, their 40 bytes, and
`table_block_parallelscan_nextpage`'s chunk formula. §5 is the TOAST double hop. §6 is what an AM
cannot change, the `tts_tid` closure, and the `amparallelvacuumoptions` table.
**NOT read: `heapam_index_build_range_scan`'s 190-line body (L1562-L1753), `rewriteheap.c` and the
`relation_copy_for_cluster` tuple-rewrite path, `dsa.c`/`dsm.c` still, `table_block_relation_size`'s
smgr side, `tsmapi.h` and the sample-scan AM entirely, `execExpr*.c` STILL (fourth consecutive
lesson), and any out-of-tree table AM.**

MEASUREMENTS THAT CLOSED EXACTLY, in the entry's tables rather than here: **the 21-arm callback
census**, of which the sharpest rows are an `Index Only Scan` calling `index_fetch_tuple` **0 times
on an all-visible table and 101,000 times after 1,000 inserts with the same plan node**; a bare
`EXPLAIN` calling **`scan_begin` and `scan_end`** for a plan that never runs; `COPY` calling
`slot_callbacks` **1,000 times per 1 `multi_insert`**; `ON CONFLICT` reaching the two speculative
slots **only when there is no conflict** (conflicting: `index_fetch_tuple` 1 and nothing else);
`VACUUM` calling `relation_vacuum` **twice** on a one-table database because the TOAST relation
inherited the AM; and `CREATE INDEX` calling `parallelscan_estimate`/`initialize` **with
`max_parallel_workers_per_gather = 0`**. **The chunk ladder closed to one block**: dominant
run-length **1 at 4,095 blocks and 2 at 4,096**, and **4 at 6,144**, every value predicted from
`min(nextpow2(max(nblocks div 2048, 1)), 8192)` before measuring, with the 64-chunk rampdown visible
as 101 runs of 1 in ttp2 and 58 runs of 2 plus 96 runs of 1 in ttp3 (predicted: last 128 and last
256 blocks). **Every block appeared exactly once -- 4,095 / 4,096 / 6,144 lines for 4,095 / 4,096 /
6,144 blocks**, which is the `phs_nallocated` atomic verified by count. **TOAST: `index_fetch_tuple`
= 2 x ceil(len/1996) over four lengths (4/8/18/66 for 2/4/9/33 chunks), and `relation_fetch_toast_
slice` = 1 per value regardless of size.**

THE SURPRISE WORTH REPEATING, and it is two things. **First: the table AM contract compiles to
nothing.** `debug_assertions` is `off` and `pg_config --configure` shows `--enable-debug` with no
`--enable-cassert`, so all 39 Asserts are no-ops on the binary every Ubuntu user runs. A handler
with `scan_getnextslot = NULL` took `CREATE TABLE` and `INSERT` without complaint and then gave
**signal 11, `all server processes terminated; reinitializing`, 1.86 s of redo and a 456 MB
end-of-recovery checkpoint** on the first `SELECT`. **Second: `heap_getnext` tests POINTER IDENTITY,
not capability.** A byte-for-byte `memcpy` of `heapam_methods` cannot `CREATE INDEX` or create a
TOAST table -- `ERROR: 0A000 only heap AM is supported`, `LOCATION: heap_getnext, heapam.c:1154` --
and the fix is to assign `rel->rd_tableam = GetHeapamTableAmRoutine()` around three callbacks, which
*proves* it is identity and nothing else. The comment at heapam.c L1147-L1152 says the identity test
exists precisely so regression tests can reuse the heap handler.

HONEST LIMITS STATED IN THE ENTRY: **the per-tuple cost of the vtable was NOT measurable and the
entry claims no number** -- 2M rows, 10,811 blocks, seven interleaved pairs, medians 116.0 ms heap
against 106.2 ms wrapped, i.e. the wrapped AM measured *faster* inside a ±30 % noise band on 2 vCPUs;
the 2x TOAST `index_fetch_tuple` was counted from inside a custom AM and **not observed from any
system view**; `heapam_index_build_range_scan`'s body is **named as unread rather than summarised**;
the three `rd_tableam`-swap wrappers are **not a supported technique** and the entry says so; every
number is single-backend, primary-only, uncontended beyond the three processes a parallel scan uses,
128 MB `shared_buffers`, 4 MB `work_mem`.

ONE PROCESS WIN WORTH CARRYING: **a plain `static bool` in an extension does not reach a parallel
worker, and a `PGC_USERSET` custom GUC does.** The first block trace logged only the leader's pid and
accounted for 2,274 of 4,095 blocks; `DefineCustomBoolVariable` in `_PG_init` fixed it in one edit
because `ParallelWorkerMain` restores the leader's GUC state. **That failure is the cheapest proof
available that a worker is a different process, and the run-length histogram is useless without the
fix.** Trap (82). A second: **a trailing slash decides whether a dated tdd.cat URL resolves** --
`/2026-12-21/` was a client error and `/2026-12-21` fetched live and whole, which means lesson 34's
run reached the right conclusion about 12-21 for the wrong reason. Trap (80). A third:
**`repeat('t', 60000)` does NOT produce an external TOAST datum** -- pglz compressed it to 697 bytes
inline, `pg_column_size` 697 against `length` 60,000, and `relation_fetch_toast_slice` was never
called. Build wide values from `string_agg(md5(...))`. Trap (79). A fourth: **exact page counts are
trivial with `char(1000)`** -- 7 rows per 8,192-byte page, so `target * 7` rows landed on 4,095,
4,096 and 6,144 blocks on the first attempt with no trimming loop.

Objects left: **tt1 (100k rows, 1,031 blocks, three indexes, a TOAST table on the custom AM), ttp1/
ttp2/ttp3 (4,095 / 4,096 / 6,144 blocks exactly, ~115 MB together), ttn_h and ttn_t (2M rows,
10,811 blocks each), ttk/ttt2 (TOAST fixtures), ttc, ttnull** -- plus the `tamtrace` extension
installed into /usr/lib/postgresql/16/lib and /usr/share/postgresql/16/extension, and
`postgresql-server-dev-16` + `build-essential` installed. **THIS CONTAINER IS FRESH EVERY RUN** --
none of lesson 34's twelve fixtures existed, the cluster was `down` and had to be started as root.
**Treat every "objects left" line in this file as a courtesy, never as a precondition** -- and note
that the `tamtrace` source is NOT in the repo, only in the entry's Hands-On, which is deliberate.
The cluster **crashed once on purpose** (§1.3) and recovered by itself in 1.86 s. No GUC was
`ALTER SYSTEM`-ed; parallel GUCs and `tamtrace.blocktrace` were moved per-session only; `wal_level`
`replica`, `data_checksums` off, `wal_log_hints` off, `source = default`, untouched. No `kill -9`.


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
