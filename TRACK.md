<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 32
resume-at: 33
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
  closed, and the syllabus has no Part VIII.** The two files Debian DOES patch and that this track works around are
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
  - `backend/executor/execMain.c` (16.16 `6ba5fbd3` / 16.15 `6a60fb33`) — **NOT mapped. Cite
    `ExecutePlan` and `InitPlan` BY NAME ONLY, never with a line number.**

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

**STATUS: active. Lesson 32 shipped 2026-12-19, ran the executor end to end and DISCHARGED the
inherited `BitmapAnd`/`BitmapOr` + `tbm_union`/`tbm_intersect` item whose home it was.** The
lesson's spine is that **the executor's whole abstraction is one self-rewriting function pointer and
one vtable with deliberate holes**: `ExecInitXxx` installs its method, `ExecSetExecProcNode`
displaces it into `ExecProcNodeReal` and substitutes `ExecProcNodeFirst`, and the first tuple
decides between `ExecProcNodeInstr` and the real method for good.

**THE MEASURED RESULT, AND IT IS A CLEAN THREE-WAY DECOMPOSITION.** With `OFFSET (SELECT 0)` as the
pipeline-depth instrument (plain `OFFSET 0` is folded away — volume 2 trap (69)), a pass-through
`Limit` node over 1,000,000 tuples costs **3.09 ns per tuple per node** (R² 0.966);
`EXPLAIN (ANALYZE, TIMING OFF)` costs **9.21 ns** (R² 0.992); `TIMING ON` costs **64.39 ns**
(R² 0.998). So the row counters add **6.13 ns** and the two clock reads a further **55.18 ns**, and
`EXPLAIN ANALYZE` makes a node **20.9x** more expensive than production. Overhead scales with
*tuples × nodes*, not runtime.

**THE STRUCTURAL FINDING IS A SQL-VISIBLE SLOT-TYPE ORACLE, AND IT RUNS THE RIGHT WAY ROUND.**
`slot_getsysattr` (tuptable.h L409) answers `tableoid` (L412) and `ctid` (L417) from base-struct
fields with **no dispatch at all**, and delegates `xmin`/`xmax`/`cmin`/`cmax` to
`tts_ops->getsysattr`, which `TTSOpsVirtual` (L140) and `TTSOpsMinimalTuple` (L528) implement as an
unconditional `ereport(ERROR, 0A000, "cannot retrieve a system column in this context")`. Measured on
a two-partition fixture: the partition whose row type **matches** the root FAILS on `xmin` (the root
slot is `TTSOpsVirtual`, because `tableam.c` L84 gives any `RELKIND_PARTITIONED_TABLE` or
`RELKIND_VIEW` a virtual slot), and the partition with a **dropped column** SUCCEEDS, because the
conversion detour routes the projection through the partition's own buffer-heap slot. **A dropped
column makes `xmin` work.** `ctid` and `tableoid` come back from both. **So the four system
attributes split into two classes with OPPOSITE failure modes — the delegated ones fail loudly, the
fast-path ones cannot fail at all — which is exactly why the missing `tts_tid` assignments above are
a silent wrong answer rather than an error. The loud path is the trustworthy one.**

**AND THE BITMAP ASYMMETRY, WITH THE NUMBERS CLOSING EXACTLY.** `tbm_union` (tidbitmap.c L457)
calls `tbm_lossify` (L530); **`tbm_intersect` (L539) NEVER DOES** — when `b`'s page is lossy it sets
`apage->recheck = true` (L640) and keeps `a`'s page **exact and unrefined**. Measured on `pg32_b`
(1,000,000 rows, 5,406 pages): at 4 MB the AND reports `exact=125` against a true 125 blocks /
126 rows; at 64 kB it reports **`exact=822`, ZERO lossy, 749 rows removed by Index Recheck** — 6.6x
the blocks and 6.9x the rows examined for the same 126 returned, **and nothing in the plan says
`lossy`**. The OR at the same 64 kB reports `exact=714 lossy=1566` openly (714+1566 = 2,280 = the
true block count; 994+980+987 = 2,961 = `actual rows` exactly). **`Rows Removed by Index Recheck` on
an all-`exact` Bitmap Heap Scan is the ONLY signal PostgreSQL gives that a `BitmapAnd` was starved of
`work_mem`.** Also exact: 1,000 ∩ 994 = 5 TIDs on 5 blocks; 994 ∩ 100,000 = 126 on 125; the
selective child is ordered first so `a` is the short side; and `tbm_is_empty` (L155) prints as
**`never executed`** on the sibling. **The next run takes lesson 33, row locking.**


PREVIOUSLY: lesson 31 shipped 2026-12-18 with the planner — `cost_seqscan` reproduced to the cent
twice, nine cost derivatives recovered by differentiating `EXPLAIN` against the page-cost GUCs, the
`pg_stats.correlation` blind spot (two statistically identical tables 10.5x apart priced within 8%),
and GEQO's cutover exactly at `geqo_threshold = 12`. Lesson 30 shipped 2026-12-17 with the index AM
interface.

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
at **~6 KB, an index into the entry and not a restatement of it.** Lesson 30's note was archived today
(TRACK-ARCHIVE-**2**.md, row `PG 30`), leaving 31 and 32. Measurements go in the entry, tooling in the
playbook; this section is about the TRACK.

**The next item is lesson 33 — row locking in the executor: `LockRows`, `table_tuple_lock`, and
EvalPlanQual re-checks.** First unchecked item, nothing skipped: 01-10 shipped 2026-10-20 to
2026-10-29, paused 29 days, then 11 on 2026-11-28 through **32 on 2026-12-19**, one per day; all
thirty-two are indexed in the root [`README.md`](README.md). **No syllabus revision was needed** —
lesson 32's scope matched all three clauses of its title and it absorbed the inherited bitmap item
without crowding, and the seam to 33 is clean: 32 owns how a tuple *moves between nodes*, 33 owns
what a node does when the tuple turns out to be the wrong version. **Lesson 32 owed nothing and paid
one inherited debt (`BitmapAnd`/`BitmapOr`, `tbm_union`/`tbm_intersect`) in full, with code and
numbers.** No boundary audit is outstanding — Parts V, VI and VII are closed and there is no
Part VIII.

**LESSON 33'S STARTING POSITION.**

- **GIFT 1, AND IT IS THE ONE THAT MATTERS: `tts_tid` is the field lesson 33 is about, and the
  running binary sometimes fails to set it.** The front matter above has the whole provenance: the
  two missing `c5c36ae6` assignments in `ExecForceStoreHeapTuple`, the caller list, and the fact that
  lesson 32 **failed twice** to reproduce a wrong `ctid` from SQL. `table_tuple_lock` takes a TID.
  **Start there, and do not re-derive the slot machinery — lesson 32's §3 is the index.**
- **GIFT 2: the `xmin` slot-type oracle.** `select ... returning ctid, tableoid, xmin` tells you,
  from plain SQL with no debugger, whether a given executor path is holding a virtual/minimal slot or
  a heap/buffer-heap one. The two-partition fixture (root + one partition with a dropped column) is
  six DDL statements and is in lesson 32's §3.1 and Hands-On. **Reuse it rather than guessing which
  slot a node has.**
- **GIFT 3: the executor byte-equality index and the four line maps are in the front matter above.**
  Nine of thirteen files are citable freely; `execnodes.h` needs +1 in L967-L2218; `executor.h` is
  safe below L586; `execTuples.c` needs +37 at the ops tables; **`execMain.c` must never be cited
  with a line number.** `nodeModifyTable.c` and `nodeLockRows.c` are NOT yet blob-checked.
- **GIFT 4: the cost-model inversion trick is still the cheapest planner instrument this track has
  (volume 2 trap (68)), and `OFFSET (SELECT 0)` is now the cheapest EXECUTOR instrument** — it adds
  pass-through pipeline nodes without adding work, so any per-node overhead question is a regression
  on depth rather than a profiling exercise. Volume 2 trap (69).
- **DEBT, unchanged and deliberately not paid: `wal_level` is `replica`, `data_checksums` is OFF and
  `wal_log_hints` is OFF, all at `source = default`.** A lesson that turns any of them on changes
  every hint-bit and LP_DEAD number in lessons 27-30 and must say which it changed (trap (46)).

**DISCHARGED, do not carry forward.** Lesson 31's four gifts to 32: gifts 1 and 2 (the three-table
correlation ladder and the cost-model inversion) were **not needed** — lesson 32's questions are
per-tuple and per-node, not per-page, so it built its own fixtures and said so; gift 3 (do not
re-teach §1-§5) was **honoured**, §1 opens at `create_plan`'s output rather than re-deriving `Path`.
**And the inherited `BitmapAnd`/`BitmapOr` + `tbm_union`/`tbm_intersect` item, carried since lesson
30, is CLOSED** — `MultiExecProcNode`'s four-arm switch, the fold in `MultiExecBitmapAnd`, the
`tbm_is_empty` break, `tbm_intersect_page`'s three branches and `BitmapOr`'s shared-bitmap shortcut
are all read and measured, with the lossy-input asymmetry as the finding.

**NEW OPEN ITEMS, with homes.** (1) **Can a 16.15 binary be made to return a wrong `ctid`?** Lesson
32 failed twice — `UPDATE ... RETURNING ctid` behind a BEFORE trigger projects from the post-update
slot, and partition-routed `INSERT ... RETURNING ctid` returned the true TID. The ten `trigger.c`
callers are where to look. **Lesson 33 is its natural home and should take it or abandon it in
writing.** (2) **Does `BitmapAnd` really peak at N × `work_mem`?** `nodeBitmapOr.c` L146-L151 gives
the OR a shared bitmap and the AND cannot have one, so N children allocate N bitmaps; the code says
so but no measurement does, because per-backend bitmap memory is not exposed. **Lesson 34 (parallel)
is the home, where it becomes N × workers × `work_mem`.** (3) **`execExpr.c`/`execExprInterp.c` are
WHOLLY UNREAD** — `ExecQual`, `ExecProject`, `ExprState` and the `ExprEvalStep` interpreter, i.e. the
second half of `backend/executor/README`. Nothing on the syllabus claims them. **Unowned, large, and
the biggest remaining hole in Part VII; the capstone must either take it or state that it is unread.**
(4) **`nodeBitmapHeapscan.c`'s prefetch machinery is still unread after four lessons in its
neighbourhood.** Inherited and still open: bottom-up index deletion (33), `amcostestimate` as a black
box and the Mackert-Lohman `T > b` branch and extended statistics vs local clustering (all 31,
unowned), the tuplecid Assert, the nine `stream_*` callbacks, the `catalog_xmin` horizon, logical
decoding on a standby and TOAST reassembly (all 27), **redo past the resident working set (25, eight
lessons old — claim it in 34 or abandon it in writing)**, the lost-wakeup race under GDB, cascading
replication and `becameHistoric`, promotion and timeline switching (all 26), lesson 24's hot-standby
freeze path, LP_DEAD on a standby (30), `tbm_lossify`'s victim selection (dropped in writing by 31),
and `4bd8a961`'s actual failure (34).

**THE MISSING-COUNTER CONTRIBUTION IS NOW TWENTY DEEP, UNWRITTEN, BLOCKED ON A HUMAN** (needs Aryant
to post to `pgsql-hackers`; an unattended run must not). **A blocked item, not a to-do; the entries
and the two TRACK-ARCHIVE volumes hold all twenty — summarise and point, never re-list.** Lesson 32
added the twentieth and it is the weakest of the set *because its author signposted it*:
`nodeBitmapAnd.c` L164 and `nodeBitmapOr.c` L182 are both
`InstrStopNode(node->ps.instrument, 0 /* XXX */ )`, so **`BitmapAnd` and `BitmapOr` can only ever
print `actual rows=0`**, while their `BitmapIndexScan` children report honestly because
`nodeBitmapIndexscan.c` L105 accumulates `nTuples` and L119 passes it. `result->nentries` is sitting
right there. The strongest of the twenty remains
`pg_stat_replication_slots.spill_bytes` omitting `ReorderBufferDiskChange`'s 8-byte `Size` prefix per
change (230,400,000 reported vs 233,600,000 on disk).

**Do not re-teach — lesson 31's §1-§5 and lesson 32's §0-§4 are the index.** Read both AS TAUGHT
notes below before writing a word of lesson 33.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-18 INCLUSIVE.** Lesson 32 took **12-18 (99
stories)**, which the previous run had correctly recorded as not yet published at fire time.
**`/2026-12-19/` returned a client error on a direct probe this run while the front page served
cleanly and still labelled 12-18 "Latest" at 99 — recorded the same way: not yet published at fire
time. THE NEXT RUN TAKES 12-19 IF IT HAS APPEARED, PLUS ITS OWN DAY.** That honesty rule has now paid
for the seventh time. Endpoint behaviour unchanged: **the front page returns every headline with its
source domain in ONE call.** Digest **12.5 KB for one edition** (11.8 / 11.7 / 11.5 for the three
before); **pair editions whenever there is a backlog (~6.9 KB each).** Deep dive was **Sirius, the
GPU-native SQL engine shipped as a DuckDB core extension** (NVIDIA + UW-Madison): DuckDB still parses
and optimises, Sirius replaces the executor wholesale — push instead of pull, Arrow-shaped columnar
batches shared zero-copy with libcudf instead of one `TupleTableSlot` per call, stateless operators
instead of `PlanState`. **8.3x over DuckDB on TPC-H SF100 hot and GPU-resident, against 3.25-5.50x
cold from S3 at SF100-SF10K — and that gap is the useful number, not either figure.** Data larger
than GPU memory is unsupported outright. **Paired because it is lesson 32 with the knobs at the
opposite extreme** — the 3.09 ns/tuple/node dispatch only has a meaning in a tuple-at-a-time engine —
and the pairing cuts back, since both systems silently do something far more expensive than asked
(`tbm_intersect`'s unreported recheck, Sirius's CPU fallback) and in both the only tell is a status
line you had to know to look for.
**Caveat stated in the digest: the arXiv HTML was a stored copy retrieved 2026-11-11 04:32 UTC;
nothing reproduced. The DuckDB docs and the NVIDIA post were fetched live.**
Unspent and still strong: **Jolt** (Postgres on managed disks at 94-104% of local NVMe — a storage
companion to lessons 01-10, and it appeared AGAIN in the 12-18 edition), **quantized codecs for
index-free vector search** (ClickHouse), and **MVCC implemented inside SQLite** (12-18), which would
pair with any lesson that wants the SQLite contrast the track opened with. **`pg_vexec` did NOT
appear in the 12-18 edition and no URL for it was seen this run, so it is NOT citable; it stays held
for whichever run sees it.** Lever unchanged: ~7-8 dense topic-phrase theme bullets per edition from
the first draft, never a per-story list.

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
- [ ] 33 — Row locking in the executor: `LockRows`, `table_tuple_lock`, and EvalPlanQual re-checks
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

-- LESSON 31 (2026-12-18) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-18-postgres-planner-reloptinfo-path-cost-model/README.md (single README,
41.1 KB, not split -- the two structures, the constants, the two interpolations and the join search
are one argument about a four-number summary of a plan). Daily Diff 11.8 KB for ONE edition (79
stories). **Five numbered sections plus a §0 provenance section, SEVEN arms, three diagrams, eleven
sources: 2.0 KB UNDER lesson 30 for one fewer arm but a whole extra section** -- the saving is that
§1 and §5's code half are reading with no measurement, and the provenance went in a TABLE (two of
them: blob status and band offsets) rather than prose. All three Mermaid diagrams rendered from the
FINISHED markdown on the first pass with labels read back; **newly confirmed on top of lessons 27-30's
set: `&sup2;` and `&rArr;` inside quoted labels, `&minus;` standing in for `->` in a C member
reference (`rel&minus;>pathlist` reads correctly), and a `[("...")]` cylinder carrying a colon.**

WHAT LESSON 31 OWNS, so no later lesson re-teaches it: **the entry's sections are the index.** §0 is
the Part VII audit and the two provenance tables. §1 is `RelOptInfo` pathnodes.h L844-L1031 as the
memo entry (one per `relids` L856, with `rows` L862, `pages`/`tuples`/`allvisfrac` L927-L929,
`pathlist` L883, the two cheapest pointers L886-L887) against **`Path` L1609-L1656 being only 48
lines and four estimates -- `rows`, `startup_cost`, `total_cost`, `pathkeys` -- with NO field for
which pages or how clustered**; plus relnode.c's `build_simple_rel` L191 / `build_join_rel` L645 and
plancat.c's `estimate_rel_size`. §2 is the five constants at costsize.c L120-L129 confirmed from
`pg_settings`, and `cost_seqscan` L256 as a closed form. §3 is `cost_index` L521: the `csquared`
interpolation, `index_pages_fetched` L870 (Mackert-Lohman, `b = ceil(ECS x T / total_pages)`), and
the blind spot. §4 is `cost_bitmap_heap_scan` L985 + `compute_bitmap_pages` L6173. §5 is
`compare_path_costs_fuzzily` pathnode.c L171 (`COSTS_DIFFERENT`, `STD_FUZZ_FACTOR` L52), `add_path`
L427, `standard_join_search` allpaths.c L3434, `join_search_one_level` joinrels.c L71's three
phases, and the GEQO switch L3395-L3400. **NOT read: `equivclass.c` itself (its
EFFECT is measured in §5 but its code is unread, and it differs across the tags), `geqo/*`,
`joinpath.c` and the three join-cost functions, `indxpath.c`'s path construction, `clausesel.c` and
`selfuncs.c`'s selectivity estimation, and `create_plan` -- all of `plan/` is untouched.**

MEASUREMENTS THAT CLOSED EXACTLY, in the entry's tables rather than here: **`cost_seqscan` to the
cent twice** (22,810.00, 20,310.00); **nine cost derivatives, residual <= 0.003**, from
d/d(rpc) = `numIndexPages + (1-c^2) x ML + c^2` and d/d(spc) = `c^2 x (ceil(sel x T) - 1)`;
**`numIndexPages` = 9/10/9** isolated on an index-only scan over an all-visible table; **ML pages
6,244/6,950/6,449**, correlated-end pages **93/109/97**, `T = 10,310 <= b = 482,368` so the `T > b`
branch never ran; **the bitmap `sqrt` interpolation exact on all three, with the invariant that its
two derivatives sum to `pages_fetched + numIndexPages`** because the sqrt terms cancel
(1,253.79 + 5,706.21 = 6,960.00 = 6,950 + 10); **six lossy thresholds at `pages/16`, all exact**, with
`exact + lossy = 6,276` in every lossy row; and **chain/star/clique within 8% at every n against a
non-closable path graph at 0.947 vs 2,356.76 ms at n=13 (2,489x)**, the path graph linear in
`n(n-1)/2` at 0.0111-0.0121 ms per joinrel, GEQO at 49.01 (n=12) and 56.45 ms (n=13).

THE SURPRISE WORTH REPEATING, and it is two things. **First: the cost model is fully invertible from
outside.** `EXPLAIN` prints one number, but that number is linear in each page-cost GUC, so two
`EXPLAIN`s at different `random_page_cost` recover a page count the planner never prints -- no debug
build, no GDB, and it closed nine times running. **Second: `pg_stats.correlation` is a GLOBAL Pearson
coefficient and cannot see local clustering, so two tables that are statistically identical and
physically 10.5x apart get the same price.** `pg30_t` is charged for 6,950 random pages and touches
598. The formula is not the problem -- it estimates the genuinely random table to 3% and the
genuinely clustered one to 11% -- the *statistic* is the wrong summary, and §1's field tables show
there is nowhere in `RelOptInfo` or `Path` to put a better one. The error is asymmetric in the
dangerous direction: it over-prices the index scan on the one table where it is cheapest.

HONEST LIMITS STATED IN THE ENTRY: `selfuncs.c` differs across the tags so **no line number from it
is cited and `numIndexPages` is measured instead**; `equivclass.c`'s effect is measured but its code
unread; GEQO timed but not read; every number single-backend, primary-only and uncontended with the
working set inside 128 MB of `shared_buffers`; costs unitless.

ONE PROCESS FAILURE WORTH CARRYING: the first bitmap-derivative table was built with several
`set_config()` calls inside one SELECT list, whose evaluation order is not guaranteed -- two columns
came back byte-identical and a third carried a stale `random_page_cost`, which looks like a real
result rather than an error. **Any GUC sweep must be sequential `SET` statements, one per
`EXPLAIN`.** Written up as playbook volume 2 trap (67). A second slip, caught by the hash check doing
its job in reverse: a recovered file was declared BAD against an expected blob SHA that was itself
wrong (TRACK-ARCHIVE-2.md's, copied from the wrong row of a root listing) -- **take the expected SHA
from a listing of the file's own directory, not from whichever listing is in context.**

Objects left: **pg30_t/pg30_t_g, pg30_r/pg30_r_g and pg31_c/pg31_c_g (~81 MB each + ~7 MB indexes)
deliberately LEFT** as the three-point correlation ladder, plus schema `j` with 13 trivial tables for
join-search timing. **THIS CONTAINER IS FRESH EVERY RUN** -- none of lesson 30's fixtures existed,
the cluster was `down`, and all three extensions had to be CREATEd again; the three big tables
rebuild in ~3 s total. **Treat every "objects left" line in this file as a courtesy, never as a
precondition.** `work_mem`, `random_page_cost` and `seq_page_cost` were moved per-session only and
never with ALTER SYSTEM; `wal_level` `replica`, `data_checksums` off, `wal_log_hints` off, all
`source = default`, untouched. No `kill -9` this run.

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
