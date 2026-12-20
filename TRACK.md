<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 33
resume-at: 34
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
  - `access/nbtree` (lesson 28, the WHOLE directory bar one file): README `52e646c7`,
    nbtcompare.c `720733b7`, nbtdedup.c `d4db0b28`, nbtinsert.c `d33f814a`, nbtree.c `6c5b5c69`,
    nbtsearch.c `b4d28313`, nbtsort.c `c2665fce`, nbtsplitloc.c `43b67893`, nbtutils.c `f81afbf7`,
    nbtvalidate.c `de823ddf`, nbtxlog.c `c87e46ed`; headers nbtree.h `9020abeb` (commit `3fa81b62`
    at both tags) and nbtxlog.h `7dd9fd02` (commit `cd7cdc55` at both tags).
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
  - `access/transam`: xlog.c `a3aa997b`, xlogrecovery.c `2bc615a6`, clog.c `4a431d58`,
    generic_xlog.c `6e747bf1`, rmgr.c `7d67eda5`, xloginsert.c `258cbd70`, xlogutils.c `2352dcd6`,
    xlogfuncs.c `5044ff06`, README `6de23787`; plus pruneheap.c `95c3128a`, visibilitymap.c
    `2e18cd88`, vacuumlazy.c `9fa88960`, checkpointer.c `147abe92`, sync.c `04fcb060`,
    bgwriter.c `f2e4f23d`, walwriter.c `266fbc23`, syncrep.c `2455841d`, lwlock.c `59bbec7d`.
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

  **`nbtpage.c`'s BAND TABLE IS CONFIRMED AND DISCHARGED (lessons 28-29); Part VII never needed it
  and Part VII is now closed.** 16.16 `cd7895d8`/3,117 lines vs 16.15 `6558aea4`/3,110; the map is
  non-monotonic (trap (37)) and the full derivation, built from the commits and then independently
  re-derived by fetch-and-diff with identical results, is in lessons 28 and 29's entries.
  `access/nbtree`'s other eleven files and both headers are byte-equal at both tags.


  **THE BUG IN THE RUNNING BINARY IS STATED PER HUNK (lesson 29's assignment, discharged); the
  details live in lesson 29's entry.** Hunk 3 is `4bd8a961`: the running 16.15 binary LACKS the
  re-read of `leafleftsib`/`leafrightsib` after re-locking `leafbuf`, so with the leaf registered
  `REGBUF_WILL_INIT` redo applies a stale `leafleftsib` — **corrupted half-dead leaf pages on
  standbys.** Triggering it needs a multi-level deletion racing a split of the half-dead page's LEFT
  sibling: **NOT attempted and not claimed; open, lesson 34 is its home.**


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
at **~6 KB, an index into the entry and not a restatement of it.** Lesson 31's note was archived today
(TRACK-ARCHIVE-**2**.md, row `PG 31`), leaving 32 and 33. Measurements go in the entry, tooling in the
playbook; this section is about the TRACK.

**The next item is lesson 34 — parallel query: parallel safety, the Gather node, and shared tuple
queues, PLUS the parallel vacuum path it inherited from lesson 24.** First unchecked item, nothing
skipped: 01-10 shipped 2026-10-20 to 2026-10-29, paused 29 days, then 11 on 2026-11-28 through **33 on
2026-12-20**, one per day; all thirty-three are indexed in the root [`README.md`](README.md). **No
syllabus revision was needed** — lesson 33's scope matched all three clauses of its title exactly, and
the seam to 34 is clean and has a real hinge: **`LockRows` has no parallel variant at all**, and the
`lnext:` loop plus the per-backend `EPQState` is why. Lesson 33 took its inherited `tts_tid` item and
**abandoned it in writing** (see below); it owed nothing else.

**LESSON 34'S STARTING POSITION.**

- **GIFT 1, AND IT IS THE BIG ONE: `execMain.c` AND `heapam.c` ARE BOTH MAPPED, band tables in the
  front matter above.** That removes the two standing citation bans this track has carried longest.
  `heapam.c`'s whole row-locking neighbourhood is one &minus;17 band; `execMain.c`'s EPQ block is one
  &minus;22 band. **`execParallel.c` is `cc2b8cca` at BOTH tags — byte-equal, so lesson 34's central
  file needs no mapping at all** (read off the two directory listings this run). `nodeGather.c`
  `307fc10e` and `nodeGatherMerge.c` `9d5e1a46` are **also byte-equal at both tags**. Lesson 34 should
  not spend a single call re-deriving provenance for its core three files.
- **GIFT 2: the two-session NOWAIT probe harness is six lines of bash and answers any conflict
  question.** A holder session running `begin; <lock>; select pg_sleep(N);` in the background, then a
  probe with `NOWAIT` and a grep for `could not obtain lock` — sixteen cells in 16 s. Reusable for any
  "does X conflict with Y" question, including parallel-worker lock inheritance.
- **GIFT 3: `pg_get_wal_records_info(l0, l1)` grouped by `record_type` is the cheapest cost instrument
  this track has found since the cost-model inversion.** It separates `fpi_length` from
  `record_length`, so a per-record byte figure needs no FPI arithmetic, and the `description` column
  prints decoded infobits. `CHECKPOINT` + a 0.2 s sleep before taking `l0` is required or the window
  catches the checkpoint. **For lesson 34 it answers "does a parallel worker write its own WAL" with
  one query.** Volume 2 trap (72).
- **GIFT 4: the entry's §1-§5 are the index — do not re-teach them.** §1 the three enums and two
  translations, §2 `ExecLockRows` with its five exits, §3 `heapam_tuple_lock`'s chain walk, §4 EPQ as
  a second executor (`relsubs_done` vs `relsubs_blocked`), §5 the WAL and infomask costs.
- **DEBT, unchanged and deliberately not paid: `wal_level` is `replica`, `data_checksums` is OFF and
  `wal_log_hints` is OFF, all at `source = default`.** A lesson that turns any of them on changes
  every hint-bit and LP_DEAD number in lessons 27-30 and must say which it changed (trap (46)).

**DISCHARGED, do not carry forward.** Lesson 32's four gifts to 33: gift 1 (`tts_tid` and the two
missing `c5c36ae6` assignments) was **TAKEN AND THEN ABANDONED IN WRITING** — lesson 33 established
that `table_tuple_lock`'s TID comes from a junk `ctid` column built by `ExecBuildAuxRowMark`
(execMain.c L2500/L2511) rather than from a slot's `tts_tid`, so the `LockRows` path is NOT where the
drift bites; it names the `BEFORE UPDATE` trigger over a `LockRows` plan as the shape to try and does
not claim it. **The item is now THREE lessons old and unreproduced; lesson 35 or the capstone must
take it or abandon it for good.** Gift 2 (the `xmin` oracle) was **not needed** — §5.2 used
`pageinspect` infomask bits directly, which answer a strictly stronger question. Gift 3 (the executor
byte-equality index) was **used and extended**. Gift 4 (`OFFSET (SELECT 0)`) was **not needed**, since
every question this lesson asked was per-row rather than per-node.

**NEW OPEN ITEMS, with homes.** (1) **`heap_lock_tuple` itself is still unread** — 350 lines at 16.16
L4395, now citable thanks to the band table, along with `compute_new_xmax_infomask` (L5146),
`heap_acquire_tuplock` (L5097) and the MultiXact member walk (L7705-L7830). **The capstone is its
home unless lesson 35 wants it.** (2) **Does a MultiXact-heavy workload show up anywhere in
`pg_stat_*`?** §5.2 showed the multixact OUTLIVING both its members with nothing on the page saying
so; `relminmxid` is the only exposed handle. **Unowned.** (3) **`WHERE CURRENT OF` and `execCurrent.c`
are unread**, and `erm->curCtid` (nodeLockRows.c L251) exists precisely for them. **Small; unowned.**
(4) **EPQ's re-execution cost is attributed to no node** and was argued from the code, not measured.
Inherited and still open: `BitmapAnd`'s N x `work_mem` peak and `4bd8a961`'s actual failure and redo
past the resident working set (**all three are lesson 34's, and 34 is the last lesson that can take
them**), `execExpr.c`/`execExprInterp.c` WHOLLY UNREAD (the biggest remaining Part VII hole — capstone
must take it or state it), `nodeBitmapHeapscan.c`'s prefetch machinery (five lessons now),
bottom-up index deletion, `amcostestimate` and the Mackert-Lohman `T > b` branch and extended
statistics vs local clustering (31), the tuplecid Assert, the nine `stream_*` callbacks, the
`catalog_xmin` horizon, logical decoding on a standby and TOAST reassembly (27), the lost-wakeup race
under GDB, cascading replication and `becameHistoric`, promotion and timeline switching (26), lesson
24's hot-standby freeze path, and LP_DEAD on a standby (30).

**THE MISSING-COUNTER CONTRIBUTION IS NOW TWENTY-ONE DEEP, UNWRITTEN, BLOCKED ON A HUMAN** (needs
Aryant to post to `pgsql-hackers`; an unattended run must not). **A blocked item, not a to-do; the
entries and the two TRACK-ARCHIVE volumes hold all twenty-one — summarise and point, never re-list.**
Lesson 33 added the twenty-first and it is **the strongest of the executor-side set**: a `LockRows`
node has **five** distinct reasons to drop a row and reports none of them, and two of the five were
measured producing byte-identical `EXPLAIN ANALYZE` output 3,627x apart in runtime. The control flow
to attribute each drop already exists at each `goto lnext`. The strongest of the whole twenty-one
remains `pg_stat_replication_slots.spill_bytes` omitting `ReorderBufferDiskChange`'s 8-byte `Size`
prefix per change (230,400,000 reported vs 233,600,000 on disk).

**Do not re-teach — lesson 32's §0-§4 and lesson 33's §0-§5 are the index.** Read both AS TAUGHT
notes below before writing a word of lesson 34.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-19 INCLUSIVE.** Lesson 33 took **12-19 (61
stories)**, which the previous run had correctly recorded as not yet published at fire time — **the
honesty rule has now paid for the EIGHTH time, and this is the second consecutive run it has paid.**
**`/2026-12-20/` was absent from a cleanly-served front page at fire time; recorded the same way.
THE NEXT RUN TAKES 12-20 IF IT HAS APPEARED, PLUS ITS OWN DAY.** Endpoint behaviour unchanged: **the
front page returns every headline with its source domain, grouped by section, in ONE call.** Digest
**10.7 KB for one edition** (12.5 / 11.8 / 11.7 for the three before); **pair editions whenever there
is a backlog (~6.9 KB each).** Deep dive was **Hermitage** (`ept/hermitage`), Kleppmann's hand-run
anomaly suite, **re-executed rather than summarised**: its P4 lost-update script run on 16.15 four
ways, where **A plain/read-committed loses the update (final 11), B with `FOR UPDATE` is correct
(final 12, and T2 reads 11 where a plain SELECT reads 10), C and D both abort under repeatable read —
so `FOR UPDATE` cannot rescue a transaction snapshot.** B and D are not part of Hermitage; the run
added them. **Caveat stated in the digest: both Hermitage pages were stored copies (README
2026-10-20 01:53 UTC, postgres.md 2026-10-16 10:55 UTC) and postgres.md's own tests were run on 9.3.5;
the PostgreSQL docs page was also a stored copy (2026-12-19 17:45 UTC). The tdd.cat front page was
fetched live.** Unspent and still strong: **Jolt** (Postgres on managed disks at 94-104% of local
NVMe — a storage companion to lessons 01-10, and it has now appeared in **three consecutive
editions**), **ParadeDB's filter-aware vector search** (text and vectors in one Postgres index, new in
12-19), **quantized codecs for index-free vector search** (ClickHouse), and **MVCC implemented inside
SQLite** (12-18), which would pair with any lesson wanting the SQLite contrast the track opened with.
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
- [ ] 34 — Parallel query: parallel safety, the Gather node, and shared tuple queues — **also owns the parallel vacuum path (`vacuumparallel.c`, `parallel_vacuum_bulkdel_all_indexes`, `parallel_vacuum_get_dead_items`), assigned here by lesson 24 after lesson 19 read it only at its call sites; take it or abandon it in writing**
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


-- LESSON 32 (2026-12-19) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-19-postgres-executor-planstate-tuple-slots/README.md (single README,
52.6 KB, not split -- the two trees, the self-rewriting pointer, the slot vtable and the two bitmap
set operations are one argument about what crosses a node boundary). Daily Diff 12.5 KB for ONE
edition (99 stories). **Five numbered sections (a §0 provenance section plus §1-§4), SIX measured
arms, three diagrams, twelve source files plus seven commits: 11.5 KB OVER lesson 31** -- the
overrun is §0, which carries four line maps and a CVE narrative rather than one blob table, and §4,
which had to pay off an inherited item as well as its own. All three Mermaid diagrams rendered from
the FINISHED markdown on the first pass with every label read back; **newly confirmed on top of
lessons 27-31's set: `&sect;` inside a quoted EDGE label, `&minus;` opening a node label as a minus
sign (`&minus;1 tableoid`), a `[[double-bordered]]` subroutine node, and `&amp;` as a C address-of
inside a cylinder (`return &amp;tts_tid`).**

WHAT LESSON 32 OWNS, so no later lesson re-teaches it: **the entry's sections are the index.** §0 is
the Part VII patch audit re-run (14 series entries, 24 path lines, no executor hits), the
thirteen-file blob table, the four line maps and the `tts_tid` drift finding. §1 is the two-tree rule
(`executor/README` L49-L59), `PlanState` execnodes.h L1034-L1126 read as four field groups --
**twelve of its ~30 fields are about which KIND of slot flows through the node** -- `ExecProcNodeMtd`
L1025, `ExecInitNode` execProcnode.c L142 with **exactly 42 `case T_*` arms** (as has `ExecEndNode`
L557), and the two-step at L391 + `ExecSetExecProcNode` L425 with `nodeSeqscan.c` L140 as the worked
example. §2 is `ExecProcNode` executor.h L271-L278, `TupIsNull` tuptable.h L299, `ExecProcNodeFirst`
L443 and `ExecProcNodeInstr` L474 (**the row count is accumulated 1.0 at a time BY THE WRAPPER, not
reported by the node**). §3 is `TupleTableSlot` tuptable.h L114-L131, the 13-member
`TupleTableSlotOps` L134-L217, the four tables at execTuples.c L1063/L1083/L1100/L1117 with the
**NULL matrix -- no slot type owns BOTH a heap tuple and a minimal tuple, and the virtual slot owns
neither**; §3.1 is `slot_getsysattr` L402-L425 and `table_slot_callbacks` tableam.c L57-L88 (L84 is
the virtual-slot line); §3.2 is `slot_getsomeattrs_int` L1968 and `TTS_FLAG_SLOW` L103. §4 is
`MultiExecProcNode` execProcnode.c L502-L541 (**four arms only**), `MultiExecBitmapAnd`
nodeBitmapAnd.c L110-L167, `tbm_intersect` tidbitmap.c L539, `tbm_intersect_page` L588-L661 with the
lossy branch at **L640**, `tbm_union` L457 with its `tbm_lossify` at **L530**, and `MultiExecBitmapOr`
nodeBitmapOr.c L111-L184 with the shared-bitmap shortcut at L146-L151.
**NOT read: `execExpr.c` and `execExprInterp.c` ENTIRELY (so `ExecQual`, `ExecProject`, `ExprState`
and every `ExprEvalStep` are untouched), `ExecScan` itself, `execUtils.c`, `nodeBitmapHeapscan.c`'s
prefetch machinery, `tbm_lossify`'s victim choice, JIT, all 39 other `nodeXxx.c` files, and
`execMain.c` beyond naming `ExecutePlan`.**

MEASUREMENTS THAT CLOSED EXACTLY, in the entry's tables rather than here: **the three-way dispatch
decomposition at 3.09 / 9.21 / 64.39 ns per tuple per node** (R² 0.966 / 0.992 / 0.998 over five
depths, 7 reps, min), giving counters at +6.13 ns and two clock reads at +55.18 ns and
`TIMING ON` at **20.9x** the node itself; **prefix deforming at 0.80 ns per attribute per row with no
NULLs and 1.07 ns with one NULL at `c2`, a measured 1.34x slow-path penalty** (2,000,000 rows,
40 int columns, nine attribute positions, R² 0.95/0.98); **the `xmin` oracle, five statements, the
matching partition failing and the dropped-column one succeeding**, reproducing
`src/test/regress/expected/update.out` L846/L864; **1,000 ∩ 994 = 5 TIDs on 5 blocks** and
**994 ∩ 100,000 = 126 on 125**, both matching `ctid`-counted ground truth; **`never executed` on the
second AND child**; **the AND at 64 kB reporting `exact=822` / zero lossy / 749 rechecked against
`exact=125` at 512 kB -- 6.6x blocks, 6.9x rows, same 126 returned**; and the OR at 64 kB reporting
**`exact=714 lossy=1566` = 2,280 = the true block count**, with **994+980+987 = 2,961 = `actual
rows`**.

THE SURPRISE WORTH REPEATING, and it is two things. **First: the slot type is readable from plain
SQL, and the oracle runs the wrong way round from intuition.** A partition whose row type MATCHES its
parent's fails on `xmin` while one with a dropped column succeeds, because matching means no
conversion detour and therefore the partitioned root's own `TTSOpsVirtual` slot. **Second: a
`work_mem`-starved `BitmapAnd` does not go lossy -- it goes wrong-but-exact.** `tbm_intersect_page`
L640 keeps `a`'s page whole and sets `recheck`, so `EXPLAIN` prints the word `exact` for 822 blocks
that encode a 6.6x less selective set than 125 would, and the only tell is a `Rows Removed by Index
Recheck` line on a bitmap with no lossy pages. The OR, under identical pressure, lossifies and says
so. **Same memory, same table, opposite signature.**

HONEST LIMITS STATED IN THE ENTRY: **`execMain.c` differs across the tags and was not mapped, so
`ExecutePlan` is cited by name only**; the two missing `tts_tid` assignments are established from the
diff and **lesson 32 FAILED TWICE to reproduce a wrong `ctid` from SQL and says so rather than
filling the gap**; `BitmapAnd`'s N × `work_mem` peak is argued from the code and NOT measured;
`execExpr*.c` is named as unread rather than summarised; plain-mode timings are psql round trips
(`\timing`) not server-side, which is why the plain fit's R² is 0.966 against 0.998; every number is
single-backend, primary-only, uncontended, working set inside 128 MB of `shared_buffers`.

ONE PROCESS WIN WORTH CARRYING: **the first attempt at the pipeline-depth instrument used `OFFSET 0`
and the planner folded every subquery away, collapsing a depth-6 query to `Aggregate -> Seq Scan`.**
The plan was checked before the timings were taken, so it cost one `EXPLAIN` rather than a whole
table of meaningless numbers. **Check the plan shape before you time anything that depends on it.**
Volume 2 trap (69). A second, smaller one: `(g * 7919) % 1000` overflowed `integer` at 1,000,000 rows
AND would have been useless anyway, since `g % 1000` and `k*g % 1000` are a bijection for `k`
coprime to the modulus -- so the AND of two such predicates is identically empty. Hash-derive the
second column. Trap (70).

Objects left: **pg32_p (4,425 pages), pg32_w and pg32_wn (46,512 and 48,781 pages, 40 columns,
2,000,000 rows each -- ~740 MB together), pg32_b (5,406 pages + three indexes), plus `utrtest`/`utr1`/
`utr2`, `plain1` and `trg1`.** All rebuild from the recipes in the entry in well under 30 s.
**THIS CONTAINER IS FRESH EVERY RUN** -- none of lesson 31's three correlation-ladder tables existed,
the cluster was `down` and had to be started as root, and `apt-get source` fetched 33.8 MB in 1 s.
**Treat every "objects left" line in this file as a courtesy, never as a precondition.** `work_mem`,
`enable_seqscan`, `enable_indexscan` and `max_parallel_workers_per_gather` were moved per-session
only and never with ALTER SYSTEM; `wal_level` `replica`, `data_checksums` off, `wal_log_hints` off,
all `source = default`, untouched. No `kill -9` this run.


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
