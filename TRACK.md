<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 34
resume-at: 35
paused-tracks: none
run-playbook: tracks/postgresql-run-playbook.md (volume 1, traps 1-53) PLUS
  tracks/postgresql-run-playbook-2.md (volume 2, traps 54 on). READ BOTH BEFORE MEASURING AND
  UPDATE VOLUME 2 IN THE SAME PUSH WHEN YOU LEARN SOMETHING ABOUT THE ENVIRONMENT.
  **Volume 1's Debian-patch audit one-liner is WRONG and is superseded by trap (54) in volume 2.**

source-pin: **Ubuntu source package postgresql-16 = 16.16-0ubuntu0.24.04.1; the running cluster is
  still the 16.15 build.** 16.15-0ubuntu0.24.04.1 has LEFT THE UBUNTU ARCHIVE (`apt-get source
  postgresql-16=16.15-...` fails with `E: Can not find version`), so the source tree and the binary
  are DIFFERENT MINOR RELEASES and every cited file must be blob-compared against **BOTH** upstream
  tags. Upstream REL_16_16 = `c0534eb02de050ac1035ad7b3ad7c3f02980f153`;
  REL_16_15 = `7d3e000c5961a544302072058a1184e9a588837b`. Run `apt-get update` BEFORE believing
  `apt-cache policy`, and do the deb-src edit on lines 32 and 40 by number.

  **PROVENANCE NARRATIVE COMPRESSED 2026-12-15 (lesson 28).** The HOW lives in the playbook
  (band-table build at trap (52); oversized-fetch recovery and the `list_commits`-per-path shortcut
  in volume 1), the per-lesson reasoning in the entries; what remains below is the flat index. Full
  narrative in git history at commit `04925f7f8a85fb720f581887eb532258027244e4`, blob
  `705197bf5257b3e06db72f2c99cd988ad8790a98` (70,591 bytes), front matter lines 1-157.

  **VERIFIED BYTE-EQUAL AT BOTH TAGS, so their 16.16 line numbers describe the running 16.15 binary
  exactly.** Cite these freely.
  - **`access/nbtree` (lesson 28): the WHOLE directory bar `nbtpage.c` is byte-equal at both tags,
    plus `nbtree.h` `9020abeb` and `nbtxlog.h` `7dd9fd02` (both re-confirmed this run from the
    16.16/16.15 `include/access` listings). Part VI is closed and nothing in items 34-35 touched it,
    so the eleven per-file blobs are pointed to rather than carried: they are in lesson 28's entry
    and in this file's git history at blob `705197bf` (compressed 2026-12-15).
  - **`executor/` + `nodes/tidbitmap.c` (again) + `tableam.c` (lesson 32, nine of thirteen files
    byte-equal, verified by local blob hash against BOTH tags this run):** `executor/README`
    `642d63be` (22,433 B), execProcnode.c `4d288bc8` (27,039 B), nodeSeqscan.c `4da0f28f`,
    nodeBitmapAnd.c `4c5eb2b2`, nodeBitmapOr.c `0bf8af96`, nodeBitmapIndexscan.c `83ec9ede`,
    tidbitmap.c `29a18584` (third confirmation), `access/table/tableam.c` `771438c8` (24,899 B);
    header tuptable.h `4210d6d8` (17,351 B). **Cite these freely.**
  - **`access/index` + `nodes/tidbitmap.c` + the three scan executor nodes + `heapam_handler.c`
    (lesson 30, ALL byte-equal, verified by local blob hash against BOTH tags this run):**
    indexam.c `715e91e2` (29,900 B), genam.c `67246406`, amapi.c `8b02cdbe`,
    tidbitmap.c `29a18584` (44,297 B), nodeBitmapHeapscan.c `143bb290`,
    nodeBitmapIndexscan.c `83ec9ede`, nodeIndexscan.c `4540c778`, nodeIndexonlyscan.c `5df96bea`,
    nodeBitmapAnd.c `4c5eb2b2`, heapam_handler.c `5a17112c` (76,500 B); headers amapi.h `2d70c567`,
    relscan.h `d03360ea`, genam.h `7188d428`, tidbitmap.h `b64e3643`. **Cite these freely — no band
    table is owed to lesson 31 either.**
  - **`optimizer` (lesson 31, Part VII's first read): `path/costsize.c` `38b28743` (208,455 B),
    `path/indxpath.c` `1e179f71`, `util/plancat.c` `d5f00345`, `util/joininfo.c` `968a5a48`,
    `util/restrictinfo.c` `c1fbbb6b`, and `optimizer/README` `2ab4f3db` (81,141 B) are ALL
    BYTE-EQUAL at both tags — cite freely**; `costsize.c` being equal means every cost-model line
    number is exact for the running binary. **DIFFER, band tables built and text-verified by lesson
    31 (16.16 -> 16.15 offsets): `pathnodes.h` `299fe031` (0 below L1533, -19 for L1562-2624);
    `relnode.c` `fd4159e0` (every change at L1872+, so all lower citations are 0); `pathnode.c`
    `cc4971d1` (0 below L1268, -2 above L1270); `allpaths.c` `7c87516f` (0 below L1049, -14 from
    L1284, -15 from L3392); `joinrels.c` `1a94b39f` (0 below L636, -21 for L>=681).** Also differing
    and NOT line-cited: `joinpath.c`, `equivclass.c`, `clausesel.c`, `pathkeys.c`, `util/clauses.c`,
    `util/var.c`, and **`utils/adt/selfuncs.c` (`30f67bda` vs `591192e2`, a CVE-2026-120148
    backpatch) — lesson 31 MEASURED `numIndexPages` rather than cite it.**
  - `access/transam` (Part V, closed): README `6de23787`, clog.c `4a431d58`, generic_xlog.c
    `6e747bf1`, rmgr.c `7d67eda5`, xloginsert.c `258cbd70`, xlogutils.c `2352dcd6`, xlogfuncs.c
    `5044ff06`; plus vacuumlazy.c `9fa88960` (re-confirmed this run) and lwlock.c `59bbec7d`.
    **`xlog.c` and `xlogrecovery.c` DIFFER at 16.16 vs 16.15** and their earlier equal blobs are
    superseded — the per-file list for the rest is in lessons 21-25's entries.
  - **`replication` + `replication/logical` + `replication/pgoutput` (lessons 26-27): ELEVEN files
    and fourteen headers all verified byte-equal at both tags, full blob list in this file's git
    history at commit `edbd51c5aa01676b23097307d38e76fb23d05502`, blob `00d020ae` (47,152 bytes).**
    Part V is closed and no remaining syllabus item (32 executor, 33 row locking, 34 parallel query,
    35 table AM) touches `replication/*`, so the list is pointed to rather than carried. `snapbuild.c`
    differs across tags but its ONE hunk is line-count preserving.

  - **Row locking (lesson 33), ALL FOUR byte-equal at both tags and verified by local blob hash
    this run — cite freely:** `executor/nodeLockRows.c` `e459971d` (10,712 B, the WHOLE node),
    `nodes/lockoptions.h` `bc5e9833` (1,884 B), `access/heap/README.tuplock` `16f7d78b` (12,622 B),
    and `access/heap/heapam_handler.c` `5a17112c` (4th confirmation). `executor/README` `642d63be`
    re-confirmed. **`include/access/tableam.h` DIFFERS (16.16 `6c5b0f17` / 16.15 `3893c24a`) but has
    exactly ONE hunk, a TOAST-slice bounds check at 16.16 L1922 — so every line below L1922 is
    IDENTICAL at both tags**, which covers `TM_Result` L71-L102, `TM_FailureData` L146-L151, the two
    lock flags L264/L266, the vtable slot L554 and the `table_tuple_lock` inline L1583.
  - **`access/heap/heapam.c` IS NOW MAPPED for the whole row-locking neighbourhood (lesson 33),
    reversing lesson 25's deliberate drop.** 16.16 `52999bd0` (342,774 B) / 16.15 `b2516535`
    (341,768 B), EIGHT hunks: **0 for L1-L718, &minus;4 for L724-L737, &minus;2 for L746-L2090,
    &minus;4 for L2093-L3397, &minus;15 for L3417-L3591, &minus;17 for L3594-L7742, &minus;18 for
    L7746-L9272, &minus;21 for L9276-L9331, &minus;30 for L9341-L10823.** **Every function row
    locking touches is in the single &minus;17 band**, confirmed by nine anchors: heap_insert
    1886->1884, heap_delete 2581->2577, heap_update 3050->3046, then heap_lock_tuple 4395->4378,
    heap_acquire_tuplock 5097->5080, compute_new_xmax_infomask 5146->5129,
    test_lockmode_for_conflict 5427->5410, heap_lock_updated_tuple 5518->5501 and
    MultiXactIdGetUpdateXid 7631->7614. Also verified by direct read at both tags: heap_update's
    `if (need_toast || newtupsize > pagefree)` 3637->3620 and its `XLOG_HEAP_LOCK` XLogInsert 3715.
  - **Parallel query (lesson 34), SIXTEEN files byte-equal at both tags, verified by local blob
    hash against two directory listings this run — cite freely:** `executor/execParallel.c`
    `cc2b8cca` (47,407 B), `nodeGather.c` `307fc10e`, `nodeGatherMerge.c` `9d5e1a46`, `tqueue.c`
    `efaa3114` (5,220 B, the WHOLE file), `execProcnode.c` `4d288bc8` (re-confirmed, 42 arms
    re-counted); `storage/ipc/shm_mq.c` `d134a09a` (40,944 B); `access/transam/parallel.c`
    `16a5b8ca` (54,696 B) and **`README.parallel` `e486bffc` (12,616 B — the design document)**;
    `commands/vacuumparallel.c` `a79067fd` (34,232 B); headers `access/parallel.h` `061f8a4c`,
    `access/heapam.h` `edf8ec69` (NEW this run), `storage/shm_mq.h` `2e04e418`, `storage/latch.h`
    `99cc4787`, `storage/spin.h` `5d809cc9`, `executor/tqueue.h` `440178bc`,
    `executor/execParallel.h` `39a8792a`, `access/amapi.h` `2d70c567` (third confirmation).
    **`optimizer/path/allpaths.c` is still `7c87516f`, so lesson 31's band holds and
    `compute_parallel_worker` at 16.16 L4225 is 16.15 L4210.**
  - **`optimizer/util/clauses.c` DIFFERS and its band is ONE ROW (lesson 34).** 16.16 `a6e7dfda`
    (171,843 B) / 16.15 `82d35678` (170,058 B); the 16.15 blob was recovered, re-hashed to confirm
    the recovery, and diffed. **The first changed hunk starts at L1248 and `head -1247` of both files
    is byte-identical (`md5 b7582dbb42af79d453947dac969d7e8d`), so every citation in L703-L1247 is
    at offset 0** — which covers the whole parallel-hazard neighbourhood. **`commands/vacuum.c`
    DIFFERS (`8534180a`/`3185062b`) and is NOT mapped; lesson 34 cites it by function name only.**
  - **`executor/nodeModifyTable.c` is PARTIALLY mapped (lesson 33).** 16.16 `e2c0cbc5` (153,940 B) /
    16.15 `20056748` (152,550 B). **Below 16.16 L1282 the alignment is NON-MONOTONIC and was NOT
    verified — cite nothing there with a line number.** Anchor-confirmed bands above it:
    **L1282-L1919 &minus;15** (ExecDelete 1354->1339), **L1920-L2694 &minus;8** (ExecUpdate
    1933->1925, `redo_act:` 2367->2359), **L2748-L3721 &minus;23**, **L3752-L4749 &minus;24**
    (ExecModifyTable 3778->3754, ExecInitModifyTable 4181->4157).

  **KNOWN TO DIFFER ACROSS THE TAGS — never cite one at 16.15 line numbers from a 16.16 tree.**
  htup_details.h, tableam.h, xact.c, multixact.c, twophase.c, gin_private.h, gist.h, reloptions.h,
  tupdesc.h, tupmacs.h, heapam.c (342 KB, deliberately dropped by lesson 25), xlogreader.c,
  reorderbuffer.c, decode.c, logical.c, reorderbuffer.h, pgoutput.c, walsender.c, walreceiver.c,
  slot.c, procarray.c. **Band tables for all of these are in the entries that built them
  (23, 24, 25, 26, 27); do not rebuild one without checking there first.**

  **`nbtpage.c`'s BAND TABLE IS CONFIRMED AND DISCHARGED (lessons 28-29)**: 16.16 `cd7895d8` vs
  16.15 `6558aea4`, non-monotonic (trap (37)), full derivation in lessons 28-29's entries. Part VII
  never needed it; no remaining item does.


  **THE BUG IN THE RUNNING BINARY (`4bd8a961`) IS STATED PER HUNK in lesson 29's entry**: the running
  16.15 binary lacks the `leafleftsib`/`leafrightsib` re-read after re-locking `leafbuf`, so redo
  applies a stale `leafleftsib` — corrupted half-dead leaf pages on standbys. Reproducing it needs a
  multi-level deletion racing a split of the half-dead page's LEFT sibling. **It was lesson 34's and
  lesson 34 did not take it: EXPIRED, the capstone's or nobody's.**


  **DEBIAN PATCHES — THE PART VII BOUNDARY AUDIT IS DISCHARGED AND CLEAN (lesson 31, 2026-12-18),
  AND IT IS THE FIRST ONE RUN WITH A WORKING INSTRUMENT.** Volume 2 trap (54)'s one-liner, both
  sanity checks exact: 14 series entries, **24** `+++` path lines, 23 real files; **none touches
  `optimizer/*`, `executor/*`, `nodes/*`, `costsize.c`, `selfuncs.c` or `plancat.c`.** Independently
  corroborated: all eleven optimizer files lesson 31 cites hashed locally to their upstream 16.16
  blobs, which is only possible if Debian left them alone. Part VI's was closed by lesson 28 (none
  touching `access/nbtree/*`). **NO BOUNDARY AUDIT IS NOW OUTSTANDING — Parts V, VI and VII are all
  closed, and the syllabus has no Part VIII.** Lesson 33 re-ran trap (54) on the fresh 16.16 tree:
  **14 series entries, 24 `+++` path lines, both sanity checks matching, and none of the 24 touches
  `executor/`, `access/heap/`, `lockoptions.h`, `tableam.h` or `execnodes.h`** — independently
  corroborated by all nine of lesson 33's files hashing locally to their upstream 16.16 blobs. The two files Debian DOES patch and that this track works around are
  `storage/buffer/bufmgr.c` (local `3a8e7f56` vs upstream `9c8ff00f`) and `utils/misc/guc_tables.c`
  (local `2f6ac1f2` vs upstream `5b047b2d`) — **never cite an upstream permalink with line numbers
  for a GUC definition; confirm defaults from `pg_settings`, where `source = 'default'` is stronger
  evidence than the C.** Lesson 31 did exactly that for all five cost constants.

  **FOUR EXECUTOR-SIDE FILES DIFFER ACROSS THE TAGS (lesson 32), with line maps built from local
  diffs of the REL_16_15 files, each blob-hash verified before use:**
  - `include/nodes/execnodes.h` (16.16 `35143f12` / 16.15 `74718fa2`, 103,231 B) — TWO hunks:
    `SubPlanState.hashtablestale` added at 16.16 L969 (commit `06e46b65`) and
    `MemoizeState.keyparamids`'s comment reflowed at L2218 (commit `b5ad785b`).
    **Every 16.16 line in L967-L2218 is ONE GREATER than the 16.15 line**; outside that range they
    are equal. `PlanState` = 16.16 L1034-L1126 = 16.15 L1033-L1125.
  - `include/executor/executor.h` (16.16 `d0930f72` / 16.15 `baef7e03`, 26,623 B) — three hunks,
    **all at L586 and below, so L1-L585 are IDENTICAL at both tags** and the `ExecProcNode` inline
    at L271-L278 is safe to cite as-is.
  - `backend/executor/execTuples.c` (16.16 `994cf3ca` / 16.15 `d76651d5`, 63,452 B) — SEVEN hunks;
    cumulative offset is **+37** at the four `TTSOps*` tables (16.16 L1063/L1083/L1100/L1117 =
    16.15 L1026/L1046/L1063/L1080, confirmed by direct grep of both files). Three commits:
    `c5c36ae6` (the two missing `tts_tid` assignments), `aa2d0aef` (CVE-2026-120139) and
    `0c8ffa1a` (CVE-2026-6460, attribute versioning).
  - **`backend/executor/execMain.c` IS NOW MAPPED (lesson 33) — lesson 32's name-only rule is
    DISCHARGED.** 16.16 `6ba5fbd3` (95,070 B) / 16.15 `6a60fb33` (94,524 B), TWO pure insertions:
    **0 for L1-L1623, &minus;16 for L1640-L2241, &minus;22 for L2248-L3116**; L1624-L1639
    (`ExecCloseTrigTargetRelations` extracted) and L2242-L2247 (`WCO_VIEW_CONFLICT_CHECK`) are new in
    16.16. Anchors across all three bands: `InitPlan` 828=828, `ExecutePlan` 1689->1673,
    `ExecBuildSlotValueDescription` 2314->2292. **All eight `EvalPlanQual*` entry points are in the
    &minus;22 band (`EvalPlanQual` 2570, `EvalPlanQualBegin` 2853, `EvalPlanQualStart` 2920,
    `EvalPlanQualEnd` 3084).** Cite execMain.c freely with the band table.

  **THE RUNNING 16.15 BINARY IS MISSING `c5c36ae6`'s TWO `tts_tid` ASSIGNMENTS** in
  `ExecForceStoreHeapTuple` (16.16 L1527 buffer-heap branch, L1546 virtual branch). Its own commit
  message says the consequence is wrong query results and, if the tuple is then locked, data
  corruption. Callers are `trigger.c` (10), `nodeModifyTable.c` (2), `nodeIndexscan.c` and
  `nodeAgg.c`. **Lesson 32 FAILED TWICE to reproduce a wrong `ctid` from SQL and said so**; this is
  a fact about the binary established from the diff, not an observed behaviour. **Lesson 33 starts
  from `tts_tid` and inherits this.**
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
at **~6 KB, an index into the entry and not a restatement of it.** Lesson 32's note was archived today
(TRACK-ARCHIVE-**2**.md, row `PG 32`), leaving 33 and 34. Measurements go in the entry, tooling in the
playbook; this section is about the TRACK.

**The next item is lesson 35 — the table AM interface: what `heap` assumes and what a different table
AM must supply. IT IS THE LAST LESSON OF THE TRACK; the run after it writes the capstone.** First
unchecked item, nothing skipped: 01-10 shipped 2026-10-20 to 2026-10-29, paused 29 days, then 11 on
2026-11-28 through **34 on 2026-12-21**, one per day; all thirty-four are indexed in the root
[`README.md`](README.md). **No syllabus revision was needed** — lesson 34's title named three things
and the entry delivered all three plus the inherited vacuum item. The seam to 35 is already cut:
lesson 34's §3.2 names `parallelscan_estimate` / `parallelscan_initialize` /
`parallelscan_reinitialize` as table-AM callbacks it did NOT read, and §6.2 names
`IndexAmRoutine.amparallelvacuumoptions` as the one byte by which an *index* AM declares vacuum
eligibility. **Both are lesson 35's by name.**

**LESSON 35'S STARTING POSITION.**

- **GIFT 1: lesson 35's central header is already effectively mapped, and the front matter says so.**
  `include/access/tableam.h` DIFFERS (`6c5b0f17` 77,968 B / `3893c24a` 77,710 B) **but lesson 33
  established it has exactly ONE hunk, a TOAST-slice bounds check at 16.16 L1922 — so every line
  below L1922 is identical at both tags**, which is the whole vtable. Only citations ABOVE L1922 need
  work, and lesson 35 should re-confirm the one-hunk claim before relying on it (one diff, not a band
  table). `tableam.c` `771438c8` and `heapam_handler.c` `5a17112c` are recorded byte-equal (lessons
  30 and 32), `amapi.h` `2d70c567` was re-verified a third time this run, and **`access/heapam.h` is
  `edf8ec69` at BOTH tags — newly verified this run, cite freely.**
- **GIFT 2: the two-way ladder sweep is a reusable shape.** A closed-form function of one catalog
  number, swept twice — once by varying the table, once by varying the GUC that divides it — plus a
  two-point probe at the predicted boundary, closed `compute_parallel_worker` to **one block**
  (9,333 → 2 workers, 9,334 → 1). Any AM threshold with a GUC on one side pins the same way.
- **GIFT 3: `EXPLAIN (COSTS OFF, VERBOSE)` is a projection-placement oracle and it is free.** The
  worker's `Output:` line against the `Gather`'s `Output:` line says which side of a boundary an
  expression is evaluated on, with no timing and no instrumentation. Lesson 34 used it to separate
  PARALLEL SAFE from PARALLEL RESTRICTED; **for lesson 35 it answers "does this AM's work happen
  inside the scan node or above it".**
- **GIFT 4: the entry's §0-§6 are the index — do not re-teach them.** §1 the gate (six cheap tests,
  eight walker arms, three labels), §2 the log3 worker ladder, §3 the two DSM key namespaces and
  13-of-42, §4 the 64 kB ring and the quarter-ring flush, §5 Gather vs Gather Merge, §6 parallel
  vacuum.
- **DEBT, unchanged and deliberately not paid: `wal_level` is `replica`, `data_checksums` is OFF and
  `wal_log_hints` is OFF, all at `source = default`.** A lesson that turns any of them on changes
  every hint-bit and LP_DEAD number in lessons 27-30 and must say which it changed (trap (46)).

**DISCHARGED, do not carry forward.** Lesson 33's four gifts to 34: gift 1 (the `execMain.c` and
`heapam.c` band tables) was **not needed** — every file lesson 34 cited turned out byte-equal except
`clauses.c`, whose band is one row and whose cited range is at offset 0. Gift 2 (the two-session
`NOWAIT` probe harness) was **not needed**: no conflict question arose, because parallel workers
inherit the leader's locks through group locking rather than contending. Gift 3
(`pg_get_wal_records_info`) was **declined in writing for the third consecutive lesson** — it answers
per-record byte questions and lesson 34's questions were per-tuple latency questions; it remains the
right instrument for "does a parallel worker write its own WAL", which §Next Steps hands to lesson 35
or the capstone. Gift 4 (§1-§5 as the index) was **used**.

**NEW OPEN ITEMS, with homes.** (1) **`heap_parallelscan_nextpage` and `ParallelBlockTableScanDesc`
are unread** — the chunked block allocation and its `phs_nallocated` atomic are the real anti-skew
mechanism and §3.2 names the thirteen DSM-aware nodes without saying how any of them divides work.
**Lesson 35's by subject.** (2) **The 16 kB publish threshold was derived from code and NOT observed
from outside**; the shape to try is sampling `pg_stat_activity.wait_event` from a second session
during a deliberately narrow `LIMIT` query. **Unowned; cheap.** (3) **`Gather Merge` startup latency
is argued from `gather_merge_init` L511 and not measured.** **Unowned.** (4) **A numeric HTML entity
inside a Mermaid label renders as a literal `&` followed by the character** — caught by reading the
SVG back, which is why that check exists. Playbook volume 2 trap (76).

**Inherited, now EXPIRED.** Lesson 32's `tts_tid` item is FOUR lessons old and unreproduced; lesson
34 did not touch the slot layer and says so. **Lesson 35 is a table-AM lesson, so the shape fits —
it or the capstone must take it or abandon it for good.** `BitmapAnd`'s N × `work_mem` peak and
`4bd8a961`'s failure past the resident working set were **lesson 34's to take and it did not take
them**: formally expired, the capstone's or nobody's. Still open and unowned: `execExpr.c` /
`execExprInterp.c` WHOLLY UNREAD (**the biggest remaining Part VII hole — the capstone must take it
or state it**), `nodeBitmapHeapscan.c`'s prefetch machinery (six lessons now), `heap_lock_tuple`'s
350-line body and the MultiXact member walk (33), MultiXact visibility in `pg_stat_*` (33),
`WHERE CURRENT OF` and `execCurrent.c` (33), EPQ's unattributed re-execution cost (33), bottom-up
index deletion, `amcostestimate` and the Mackert-Lohman `T > b` branch and extended statistics vs
local clustering (31), the tuplecid Assert, the nine `stream_*` callbacks, the `catalog_xmin`
horizon, logical decoding on a standby and TOAST reassembly (27), the lost-wakeup race under GDB,
cascading replication and `becameHistoric`, promotion and timeline switching (26), lesson 24's
hot-standby freeze path, and LP_DEAD on a standby (30).

**THE MISSING-COUNTER CONTRIBUTION IS NOW TWENTY-THREE DEEP, UNWRITTEN, BLOCKED ON A HUMAN** (needs
Aryant to post to `pgsql-hackers`; an unattended run must not). **A blocked item, not a to-do; the
entries and the two TRACK-ARCHIVE volumes hold all twenty-three — summarise and point, never
re-list.** Lesson 34 added two, and both are parallel-plan observability: **(22)** a `Gather` reports
`Workers Launched` but nothing distinguishes a plan whose expensive expression runs in the workers
from one where a PARALLEL RESTRICTED label pins it to the leader — measured at **181.886 ms vs
291.673 ms with identical `Workers Launched: 2`**, the only tell being an `Output:` line that
`EXPLAIN` prints solely under `VERBOSE`. **(23)** `PlannerGlobal.maxParallelHazard` is a single `char`
with no location, so a `FOR UPDATE` on a 1,000-page relation silently removes four workers from a
28,000-page scan in the same query and nothing names the construct responsible. The strongest of the
whole twenty-three remains `pg_stat_replication_slots.spill_bytes` omitting `ReorderBufferDiskChange`'s
8-byte `Size` prefix per change (230,400,000 reported vs 233,600,000 on disk).

**Do not re-teach — lesson 33's §0-§5 and lesson 34's §0-§6 are the index.** Read both AS TAUGHT
notes below before writing a word of lesson 35.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-20 INCLUSIVE.** Lesson 34 took **12-20 (56
stories)**, which the previous run had correctly recorded as not-yet-published at its own fire time —
**the honesty rule has now paid for the NINTH time, and this is the THIRD consecutive run it has
paid.** The pattern is now stable enough to state as a rule rather than a hope: **the dated URL for
today lands roughly a day late, so the normal state of a run is one edition behind, and the front
page lags even that.** This run saw it directly: `https://tdd.cat/` returned a **stored copy from
2026-12-20 03:43 UTC** still showing only 12-19, `/2026-12-21/` returned a **client error**, and
`/2026-12-20/` fetched live and in one call. **THE NEXT RUN TAKES 12-21 IF IT HAS APPEARED, PLUS ITS
OWN DAY; pair them (~6.9 KB each) if both are there.** Digest **14.1 KB for one edition** (10.7 / 12.5
/ 11.8 for the three before) — over the usual band because the deep dive is a direct architectural
comparison against the lesson rather than a summary. Deep dive was **Hardcharger** (gizmodata.com),
GizmoData's distributed DuckDB server, **read against lesson 34's own numbers rather than
summarised**: its eligibility rule ("row or masking policies, `SET ROLE` sessions, or volatile
functions stay on one node") is `max_parallel_hazard` in three sentences, its `-> hash | -> broadcast
| -> gather` stage vocabulary uses PostgreSQL's node name, and its partial-then-finish aggregation is
`Partial Aggregate` → `Finalize Aggregate`. **The divergence is four orders of magnitude in the queue
— 21 ns per tuple in a 64 kB shared ring against tens of ms per statement over object storage — and
that is what buys runtime Bloom filters, HLL/Theta sketches and whole-statement racing.** Caveat
stated in the digest: the Hardcharger page was a **stored copy (2026-12-20 05:07 UTC)** and its 6.4×
figure (105.6 s vs 675.8 s, 22 TPC-H-derived queries at SF1000) is vendor-run and was not reproduced.
Unspent and still strong: **Jolt** (Postgres on managed disks at 94-104% of local NVMe — **now in
three consecutive editions**), **MVCC implemented inside SQLite** (12-18), and from 12-20 the
**`gve` hardware-GRO driver silently discarding TCP payloads**, which is the instrument-rot category
in a NIC. **`pg_vexec` is STILL not citable — no URL for it has been seen in any edition.** Lever
unchanged: ~7-8 dense topic-phrase theme bullets per edition from the first draft, never a per-story
list.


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
- [ ] 35 — The table AM interface: what `heap` assumes and what a different table AM must supply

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


-- LESSON 33 (2026-12-20) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-20-postgres-row-locking-lockrows-epq/README.md (single README, 54.8 KB,
not split -- the node, the AM call and the re-check are one argument about what happens when the
tuple turns out to be the wrong version). Daily Diff 10.7 KB for ONE edition (61 stories).
**Six numbered sections (a §0 provenance section plus §1-§5), FIVE measured arms, three diagrams in
the lesson plus one in the digest, ten sources: 2.2 KB OVER lesson 32** -- the overrun is §0, which
carries THREE new band tables, and §5, which has two independent cost measurements. All four Mermaid
diagrams rendered from the FINISHED markdown with every label read back; **newly confirmed on top of
lessons 27-32's set: `&ndash;` inside a quoted node label, `&quot;` inside a quoted label producing
real double quotes, `§N of 5` inside an EDGE label, and a `{{hexagon}}` carrying `()` in its text.**

WHAT LESSON 33 OWNS, so no later lesson re-teaches it: **the entry's sections are the index.** §0 is
the three band tables (execMain.c, heapam.c, nodeModifyTable.c), the nine-file blob table and the
trap (54) re-run. §1 is `lockoptions.h`'s three enums (L22-L27, L36-L42, L47-L58), the
`ROW_MARK_*`->`LockTupleMode` switch at nodeLockRows.c L161-L178, and **`tupleLockExtraInfo[]`
heapam.c L144-L171 as the real conflict matrix**, with `LOCKMODE_from_mxstatus` L176-L177 and
`MultiXactStatusLock[]` L224 routing the multi path through the same column. §2 is `ExecLockRows`
L37-L280: the `lnext:` label L58, the junk-ctid read L117 (named by `ExecBuildAuxRowMark`,
execMain.c L2500/L2511), the SEVEN `TM_Result` arms L191-L245, the FIVE `goto lnext` sites
(L146/L195/L212/L239/L275) and **the one `if` at L182-L183**. §3 is `heapam_tuple_lock`
heapam_handler.c L358-L571 -- `tuple_lock_retry:` L375, the `FIND_LAST_VERSION` test L380,
`tmfd->traversed = true` L399, `InitDirtySnapshot` L406, the partition sentinel L409-L412, the
wait-policy arms L448-L468 (**the SECOND place wait_policy is honoured**), the Halloween guard L486,
and `ExecStorePinnedBufferHeapTuple` L568. §4 is EPQ as a **second executor**: `EPQState`
execnodes.h L1173-L1234, `EvalPlanQualStart` execMain.c L2920, the
`memcpy(relsubs_done, relsubs_blocked)` L2876 and the `chgParam` rescan L2908, `EvalPlanQualNext`
L2837 (four lines), and the two callers (`LockRows` L271 vs `ExecDelete`'s `EvalPlanQual()` at
nodeModifyTable.c L1616 / `ExecUpdate`'s `redo_act:` L2367). §5 is the WAL and infomask costs.
**NOT read: `heap_lock_tuple`'s 350-line body, `compute_new_xmax_infomask`, `heap_acquire_tuplock`,
`heap_lock_updated_tuple`, the MultiXact member walk L7705-L7830, `multixact.c` ENTIRELY,
`GetMultiXactIdMembers`, the `XLTW_*` taxonomy, `execCurrent.c` / `WHERE CURRENT OF`, `ROW_MARK_COPY`
and the `wholerow` junk path, `RefetchForeignRow` and all FDW locking, and MERGE's EPQ re-entry.**

MEASUREMENTS THAT CLOSED EXACTLY, in the entry's tables rather than here: **the 4x4 tuple conflict
matrix and the 4x4 table-level submatrix, identical in all sixteen cells** (ten conflicts; the
diagonal shows KEY SHARE and SHARE as the only self-compatible modes, which is exactly the set that
can go multi); **600 of 1,000 rows returned with 400 dropped silently under READ COMMITTED at
1929.322 ms, and `40001` on the identical script under REPEATABLE READ**; **`SKIP LOCKED` producing
byte-identical plan output at 0.532 ms, 3,627x apart**; **54 bytes per lock record with
main_data_length 8, identical across all four modes (500 records / 51,507 B / mean 103.0 / 24,492 B
FPI in each), re-lock free, upgrade +54**; **`heap_update`'s hidden LOCK records at 100/0/19 against
HOT counts of 0/100/81, closing to 100 in all three**; and the **infomask transition table**, where
`t_xmax` goes 812 -> 7 and STAYS 7 after both lockers commit. Digest: **Hermitage P4 re-executed four
ways, 11 / 12 / abort / abort.**

THE SURPRISE WORTH REPEATING, and it is two things. **First: the row-lock conflict matrix is the
table-lock conflict matrix, and nothing says so.** Both tables are in the documentation, one section
apart, and reading them against each other is the whole proof -- `tupleLockExtraInfo[].hwlock` is the
only code involved. **Second: `FOR UPDATE` changes which row VERSION a statement returns, not just
whether it is locked.** T2's snapshot predates the commit; a plain SELECT returns 10, the same
statement with `FOR UPDATE` returns 11. That single fact is simultaneously why `FOR UPDATE` fixes a
lost update and why it silently drops rows: same chain walk, same EPQ re-run, opposite consequence
depending on whether the newer version still satisfies the qual.

HONEST LIMITS STATED IN THE ENTRY: **nodeModifyTable.c below 16.16 L1282 is non-monotonic and was NOT
verified, so nothing there is cited with a line number**; `heap_lock_tuple`'s body is **named as
unread rather than summarised**; EPQ's re-execution cost is **argued from the code and NOT measured**;
the inherited `tts_tid` item was **taken and abandoned in writing** with the next shape to try named;
the §4.4 timings are psql round trips, not server-side; every number is single-backend, primary-only,
uncontended beyond the two or three sessions each test uses, working set inside 128 MB of
`shared_buffers`, `work_mem` at its 4 MB default.

ONE PROCESS WIN WORTH CARRYING: **a Hermitage-style two-session script must order T1's UPDATE BEFORE
T2's locking read, or T2's read blocks and the harness scrapes an empty value.** The first attempt
put both reads first and variants B and D came back with `T2 read` blank and a nonsense final value;
the fix is one line of reordering, and the tell was the blank cell rather than a wrong number.
Volume 2 trap (73). A second: **`psql -c "a; b; c"` runs all statements in ONE transaction**, so a
setup script containing `VACUUM` fails with "VACUUM cannot run inside a transaction block" and rolls
back the whole setup -- use `-f` or separate `-c` flags. Trap (74). A third: **the `postgres` OS user
cannot read this agent's scratchpad directory**; SQL files for `su postgres -c psql -f` must live
somewhere world-readable such as `/var/tmp`. Trap (75).

Objects left: **pg33 (1,000 rows, 6 blocks, PK + unique index), pg33c and pg33f (2,000 rows each,
fillfactor 100 and 50), epq and epq2 (1,000 rows each), mx (1 row), test (2 rows)** -- a few hundred
kB in total, all rebuilding in well under 5 s from the recipes in the entry's Hands-On.
**THIS CONTAINER IS FRESH EVERY RUN** -- none of lesson 32's six fixtures existed, the cluster was
`down` and had to be started as root, and `apt-get source` fetched 33.8 MB in 3 s.
**Treat every "objects left" line in this file as a courtesy, never as a precondition.**
`pg_walinspect` and `pageinspect` were installed this run and left installed; `pgcrypto` was not
needed. No GUC was changed at all this run -- not even per-session -- and nothing was
`ALTER SYSTEM`-ed; `wal_level` `replica`, `data_checksums` off, `wal_log_hints` off, all
`source = default`, untouched. `CHECKPOINT` was issued repeatedly by the WAL harness. No `kill -9`.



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
