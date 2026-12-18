<!--
track-state
subject: PostgreSQL
mode: lesson
started: 2026-10-19
paused: 2026-10-30 (after lesson 10, to make JanusGraph the active track)
resumed: 2026-11-27 (JanusGraph track completed; capstone 2026-11-27)
lessons-total: 35
lessons-done: 31
resume-at: 32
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
-->

# Current Track: PostgreSQL Internals

Sequential deep dive. One lesson per day, each building on the last.

**STATUS: active. Lesson 31 shipped 2026-12-18, opened Part VII, and discharged both of its standing
debts** — the Debian boundary audit (clean, above) and the rule never to cite a GUC default from
upstream C (all five cost constants confirmed from `pg_settings` at `source = default`). The lesson's
spine is that **the cost model is closed-form arithmetic, and it can be inverted from outside**:
`cost_seqscan` reproduced to the cent twice (**22,810.00 and 20,310.00 predicted, both measured
exactly**), and every internal page count of `cost_index` and `cost_bitmap_heap_scan` was recovered
by differentiating `EXPLAIN`'s total against `random_page_cost` and `seq_page_cost` — **nine
predictions, residual <= 0.003**, with `numIndexPages` isolated by the same trick on an index-only
scan over an all-visible table (9 / 10 / 9).

**THE STRUCTURAL FINDING, AND IT IS A MEASURED COST-MODEL BLIND SPOT.** Three tables, 1,000,000 rows
and 10,310 heap blocks each, differing only in physical order: `pg31_c` (correlation **+1.000000**,
**104** blocks for `g < 20`), `pg30_t` (`g = i % 2000`, correlation **-0.004631**, **598** blocks)
and `pg30_r` (random, **+0.006190**, **6,276** blocks). `cost_index` interpolates on `csquared`
between a correlated end of `ceil(sel x pages)` and an uncorrelated end of Mackert-Lohman pages all
charged at `random_page_cost`. **So `pg30_t` and `pg30_r` — statistically indistinguishable, truly
10.5x apart — are priced within 8% of each other (28,023.28 vs 25,995.63), and `pg30_t` is charged
for 6,950 random pages when it touches 598: an 11.6x overestimate.** The formula is excellent where
its statistic is the right summary (`pg30_r` estimated to **3%**, `pg31_c` to **11%**); the statistic
is a GLOBAL Pearson coefficient and local clustering has no representation anywhere in `RelOptInfo`
or `Path`. **The bitmap cost ignores correlation entirely** — `sqrt(pages/T)` per-page interpolation,
the three tables spanning **3%** (10,616 / 10,934 / 10,721) against the index scan's **97x** — which
is precisely why the planner reaches for it.

**LESSON 30'S OPEN ITEM (2) IS DISCHARGED, AND THE ANSWER IS THAT THE `/2` IS THE PLANNER'S ALONE.**
`compute_bitmap_pages` (costsize.c L6173) triggers on plain `maxentries < heap_pages` and only then
sets `lossy_pages = Max(0, heap_pages - maxentries/2)`, a "crude approximation" by its own comment.
The executor's threshold is plain `maxentries` against the TRUE page count. Both land at `pages/16`
and **six threshold predictions closed exactly**: planner jumps at 390->391 / 434->435 / 403->404 kB
(= 6,244 / 6,950 / 6,449 over 16), executor flips at 392->393 kB for `pg30_r` (= 6,276/16) and never
lossifies for the other two (37.4 and 6.5 kB, under the 64 kB floor). **`maxentries =
work_mem_bytes/64` is thereby reconfirmed from the planner side, on a different instrument.** The gap
in one line: at 434 kB the planner prices `pg30_t` at 17,123.71 believing 3,478 of 6,950 pages go
lossy, while the executor runs it `exact=598`, zero lossy, 609 buffers.

**AND THE JOIN-ORDER SURPRISE: the search space is the EQUIVALENCE-CLASS CLOSURE of the query, not
the query.** Chain, star and clique of equijoins on one column planned within 8% of each other at
every n (9.29 / 9.31 / 9.32 ms at n=8; 2,160 / 2,284 / 2,341 ms at n=13), because `equivclass.c`
closes equality transitively and `has_eclass_joins` then turns a path into a clique. The control is
decisive: a graph that CANNOT be closed (each link on a different column pair) plans **0.947 ms
against 2,356.76 ms at n=13 — 2,489x** — and is near-perfectly linear in `n(n-1)/2` joinrels
(0.0119 / 0.0111 / 0.0121 ms per joinrel at n = 8 / 10 / 13). Visible in a plan too: one written
`t1.a = 7` produced `Index Cond: (a = 7)` on all three tables. GEQO's cutover is exactly at
`geqo_threshold = 12` — **707.13 -> 49.01 ms (14.4x) at n=12 and 2,356.76 -> 56.45 ms (41.8x) at
n=13**, near-flat where the DP triples. **The next run takes lesson 32, the executor.**


PREVIOUSLY: lesson 29 shipped 2026-12-16 with nbtree's split point, deduplication and page deletion —
`_bt_findsplitloc` as a scored candidate list rather than a formula, `record_length = 64 + bd0 + bd1`
closing four for four, 1,278 heap TIDs on one leaf, and both transient on-disk flags caught with
`kill -9`. Lesson 28 shipped 2026-12-15 with the high key and right-links.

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
at **~6 KB, an index into the entry and not a restatement of it.** Lesson 29's note was archived today
(TRACK-ARCHIVE-**2**.md, row `PG 29`), leaving 30 and 31. Measurements go in the entry, tooling in the
playbook; this section is about the TRACK.

**The next item is lesson 32 — the executor: the `PlanState` tree, `ExecProcNode`, and tuple slots.**
First unchecked item, nothing skipped: 01-10 shipped 2026-10-20 to 2026-10-29, paused 29 days, then
11 on 2026-11-28 through **31 on 2026-12-18**, one per day; all thirty-one are indexed in the root
[`README.md`](README.md). **No syllabus revision was needed** — lesson 31's scope matched all four
clauses of its title, and the seam to 32 is clean: 31 owns how a plan is *priced and chosen*, 32 owns
how the chosen one is *run*. **Lesson 31's two debts are both PAID and nothing is owed to 32**: the
Part VII audit came back clean (front matter; **no audit is outstanding now — Parts V, VI and VII are
closed and there is no Part VIII**) and every cost constant was confirmed from `pg_settings`.

**LESSON 32'S STARTING POSITION.**

- **GIFT 1: the three fixtures are characterised to the block and the formula.** `pg31_c` /
  `pg30_t` / `pg30_r`, each 1,000,000 rows and 10,310 heap blocks, correlation **+1.000000 /
  -0.004631 / +0.006190**, touching **104 / 598 / 6,276** distinct heap blocks for `g < 20`. Rebuild
  cost is ~3 s for all three (recipe in lesson 31's §3). **Do not re-derive their geometry.**
- **GIFT 2: the cost model is invertible from outside, proved nine times.** Differentiate
  `EXPLAIN`'s total against `random_page_cost` / `seq_page_cost` to recover page counts the planner
  never prints; isolate the index side with an index-only scan over an all-visible table. **The
  cheapest instrument this track has found for a planner question — reuse it rather than GDB.**
- **GIFT 3: lesson 31's §1-§5 are the index for `RelOptInfo`, `Path`, `add_path`'s four-way
  `PathCostComparison`, `STD_FUZZ_FACTOR = 1.01`, the DP, and the GEQO cutover — do not re-teach
  them.** Lesson 32 picks up at `create_plan`, where a `Path` is frozen into a `Plan`.
- **DEBT, unchanged and deliberately not paid: `wal_level` is `replica`, `data_checksums` is OFF and
  `wal_log_hints` is OFF, all at `source = default`.** A lesson that turns any of them on changes
  every hint-bit and LP_DEAD number in lessons 27-30 and must say which it changed (trap (46)).

**DISCHARGED, do not carry forward.** Lesson 30's three gifts to 31: **all three taken.** The
`pg30_t`/`pg30_r` fixtures became §3's centrepiece (`pg31_c` added for the correlated extreme);
`maxentries = work_mem_bytes/64` was **reconfirmed from the planner side**, six thresholds closing
exactly; and the two scan shapes were priced without re-deriving them. **Lesson 30's open item (2) — the `maxentries/2` reading — is RESOLVED: the `/2` is in the
planner's `compute_bitmap_pages` and nowhere else, the executor's threshold is plain `maxentries`
against the TRUE page count, and that is why lesson 30 could not reconcile its 643 kB row.**

**NEW OPEN ITEMS, with homes.** (1) **`amcostestimate` was used as a black box** — `numIndexPages`
was measured, not read, because `selfuncs.c` differs across the tags. A band table for it would let
the index-side term be cited. **Unowned, cheap.** (2) **The Mackert-Lohman `T > b` branch was never
exercised** (`T = 10,310 <= b = 482,368` in all three arms); drop `effective_cache_size` below the
relation size and check whether the `lim = 2Tb/(2T-b)` crossover closes as exactly as the `T <= b`
branch did. **Unowned.** (3) **Whether extended statistics can see what `correlation` cannot** —
`CREATE STATISTICS` offers only `ndistinct` and `dependencies`, neither a locality measure, so the
expected answer is no; worth establishing. **Unowned.** (4) **`tbm_lossify`'s admitted-bad victim
selection: taken to the boundary by 31 and DROPPED IN WRITING** — isolating victim choice from victim
count needs a modified build, and §4 only needed the threshold, which is exact. Inherited and still open: `BitmapAnd`/`BitmapOr` and `tbm_union`/`tbm_intersect`
(**lesson 32 is its home**), bottom-up index deletion (33), the tuplecid Assert, the nine `stream_*`
callbacks, the `catalog_xmin` horizon, logical decoding on a standby and TOAST reassembly (all 27),
**redo past the resident working set (25, seven lessons old — claim it in 34 or abandon it in
writing)**, the lost-wakeup race under GDB, cascading replication and `becameHistoric`, promotion and
timeline switching (all 26), lesson 24's hot-standby freeze path, LP_DEAD on a standby (30), and
`4bd8a961`'s actual failure (34).

**THE MISSING-COUNTER CONTRIBUTION IS STILL NINETEEN DEEP, UNWRITTEN, BLOCKED ON A HUMAN** (needs
Aryant to post to `pgsql-hackers`; an unattended run must not). **A blocked item, not a to-do; the
entries and the two TRACK-ARCHIVE volumes hold all nineteen — summarise and point, never re-list.**
Lesson 31 added none, for the fourth lesson running: `EXPLAIN`, `pg_settings` and `pg_stats` all
reported honestly and **every arithmetic prediction closed against them**. The 11.6x gap in §3 is a
*modelling* limit the code states openly in its own comments, not a reporting bug. The strongest of
the nineteen remains
`pg_stat_replication_slots.spill_bytes` omitting `ReorderBufferDiskChange`'s 8-byte `Size` prefix per
change (230,400,000 reported vs 233,600,000 on disk).

**Do not re-teach — lesson 30's §1-§5 and lesson 31's §1-§5 are the index.** Read both AS TAUGHT
notes below before writing a word of lesson 32.

**Daily Diff — COVERAGE IS GAP-FREE THROUGH 2026-12-17 INCLUSIVE.** Lesson 31 took **12-17 (79
stories)**, which the previous run had correctly recorded as not yet published at fire time.
**`/2026-12-18/` returned a client error on a direct probe this run while the front page served
cleanly and labelled 12-17 "Latest" at 79 — recorded the same way: not yet published at fire time.
THE NEXT RUN TAKES 12-18 IF IT HAS APPEARED, PLUS ITS OWN DAY.** That honesty rule has now paid for
the sixth time. Endpoint behaviour unchanged: **the front page returns every headline with its source
domain in ONE call; the dated `.md` is 120,000 characters, truncates at 100,000 with an explicit
note, and is worth using ONLY to resolve the specific URLs you will cite** — one of four asked for
fell past the cut. Digest **11.8 KB for one edition**, in line with 11.7 and 11.5 for the last two;
**pair editions whenever there is a backlog (~6.9 KB each).** Deep dive was **ACES (arXiv 2612.26905), assumption
contracts for agent-specialized query engines**: permitted data properties stated as
machine-checkable predicates, refinement-based verification against over-specialization and
witness-guided optimization against under-specialization; 67.9-85.8% of assumptions exploited vs
<=26.8% prior, up to 23.9x over DuckDB. **Paired because the lesson is the same problem with the knobs
at the opposite extreme** — PostgreSQL assumes nothing it cannot read out of a four-byte float and
eats an 11.6x error for it — and the pairing cuts back, since ACES verifies a static dataset and says
nothing about drift.
**Caveat stated in the digest: stored copy retrieved 2026-12-17 11:28 UTC, nothing reproduced.**
Unspent and still strong: **Jolt** (Postgres on managed disks at 94-104% of local NVMe — a storage
companion to lessons 01-10) and **quantized codecs for index-free vector search** (ClickHouse).
**pg_vexec still held for lesson 32.** Lever unchanged: ~7-8 dense topic-phrase theme bullets per
edition from the first draft, never a per-story list.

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
- [ ] 32 — The executor: the `PlanState` tree, `ExecProcNode`, and tuple slots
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

-- LESSON 30 (2026-12-17) AS TAUGHT ------------------------------------------------------------
Document: 2026/12/2026-12-17-postgres-index-am-interface/README.md (single README, 39.1 KB, not
split -- the struct, the boundary, the two costs, the bitmap and the hint channel are one argument
about a single nullable function pointer). Daily Diff 11.7 KB for ONE edition (87 stories).
**Five sections, EIGHT arms (A-H), three diagrams, 15 provenance rows: 6.3 KB UNDER lesson 29 for
three extra arms** -- the saving is that §1-§2 are code reading with no measurement, so every arm
lives in §3-§5. Three Mermaid diagrams rendered from the FINISHED markdown on the first pass with
labels read back; newly confirmed on top of lessons 27-29's set: **`&mdash;` and `&hellip;` inside a
`subgraph` title, `&rarr;` and `&ge;` inside a cylinder `[("...")]`, a `{{hexagon}}` as the join
point of two edges, and a quoted edge label carrying `&amp;` in a `flowchart LR`.**

WHAT LESSON 30 OWNS, so no later lesson re-teaches it: **the entry's five numbered sections are the
index.** §1 is `IndexAmRoutine` amapi.h L210-289 -- **`amgettuple` L279 and `amgetbitmap` L280 are
BOTH nullable and an AM supplies at least one**, plus the six-AM property table showing btree alone
with `can_order`. §2 is indexam.c as the whole executor-facing surface: `index_getnext_tid` L567,
`index_fetch_heap` L625 with **`kill_prior_tuple = all_dead` L645 the ONLY place the flag is set**,
`index_getnext_slot` L666, `index_getbitmap` L711 with **L719 forcing it false**; §2.1 is the shared
flattening -- `_bt_readpage` L1544, `_bt_saveitem` L1800, `_bt_setuppostingitems` L1830,
`_bt_savepostingitem` L1868, and `MaxTIDsPerBTreePage = (8192-24-16)/6 = 1358` sizing `items[]` at
13,580 B and `killedItems` at 5,432 B. §3 is the two costs. §4 is the TIDBitmap. §5 is
`_bt_killitems` nbtutils.c L1740 with the **`if (j == nposting)` all-or-nothing rule L1876**.
**NOT read: `tbm_union`/`tbm_intersect` (so BitmapAnd/BitmapOr are UNTOUCHED), nodeBitmapHeapscan's
prefetch machinery L357-560, `amcostestimate`, the parallel-scan trio, and `nbtsort.c` plus
`nbtutils.c` beyond `_bt_killitems` -- still unread after three lessons in that directory.**

MEASUREMENTS THAT CLOSED EXACTLY, citable rather than redoable: **index-scan heap buffer accesses ==
rows returned (10,000) and bitmap heap accesses == distinct blocks (598), both exact**, with 598
independently counted from `ctid` and **the index side 11 == 11**; the one-match-per-page arm at
**503 == 503** (index-only at 4); **`maxentries = work_mem_bytes / 64`** from
`sizeof(PagetableEntry) = 48` + 2 pointers (291 / 5 / 256 / 4, compiled standalone, not assumed),
**predicted 644.375 kB and measured 645 kB exact vs 644 kB `exact=5116 lossy=5194`**, with
`exact + lossy = 10,310` in every lossy row; **10,400 buffers identical exact vs lossy** with
**856,725 rechecks, 8.58 per returned row, 956,550 of 1,000,000 rows examined**; and the hint arm
**16 dead index tuples on exactly 3 leaves, 132 + 1,188 + 680 = 2,000 heap TIDs, `dirtied=3` matching
the leaf count, 892 -> 4 buffers (223x)** -- reproduced identically on a second, independently built
table -- against **three bitmap passes at 889 setting 0**, the bitmap then free-riding (**889 -> 4,
`ntids` 2,000 -> 0**), and the interleaved arm at **1,000 dead TIDs -> 0 hints, 892 -> 892**.

THE SURPRISE WORTH REPEATING: **the bitmap scan is a free rider on a channel it cannot use.**
`index_getbitmap` L719 nails `kill_prior_tuple` false, so `amgetbitmap` can never set an LP_DEAD
bit -- but `_bt_readpage` L1623's `ignore_killed_tuples` test is caller-agnostic, so it READS every
bit an `amgettuple` scan set and took the whole 223x. A bitmap-only workload never generates the
hints it benefits from. **Second: deduplication and LP_DEAD hinting are coupled and nothing in
EXPLAIN shows it.** `_bt_killitems` cannot kill part of a posting list, so the same optimisation that
made lesson 29's indexes six times smaller silently decides whether this channel fires -- a 223x
difference in second-scan cost between two tables identical in plan, statistics and index size.

HONEST LIMITS STATED IN THE ENTRY, not papered over: the `maxentries/2` reading of the 644 kB split
is **consistent, not proven** (`nchunks` is exposed by no view, and the 643 kB row cannot be
reconciled with it) and is carried as an open item; §5's numbers are **primary-only**, since
`genam.c` L120 disables both the setting and the reading of LP_DEAD in recovery.

ONE PROCESS FAILURE WORTH CARRYING: the first hint-channel fixture was built WITHOUT
`autovacuum_enabled=off`, and an autovacuum removed all 16 LP_DEAD entries between the scan and the
decomposition query -- which then reports a bare `0` with no error. The tell is `total_heap_tids`
dropping by exactly the deleted count. Written up as playbook volume 2 trap (63). A cheaper second
slip: `DELETE ... WHERE g = 5 AND id % 2 = 0` matched **nothing**, because `g = i % 100` makes every
g=5 id odd; it produced a useful control arm by accident, but check your key space's parity first.

Objects left: **pg30_t/pg30_t_g (81 MB + 7 MB) and pg30_r/pg30_r_g (81 MB) deliberately LEFT** as
correlated/uncorrelated bitmap fixtures with a known 10,310-page footprint; pg30_k, pg30_m, pg30_n,
pg30_o and pg30_p are fine to drop, they rebuild in under a second each.
**NOTE, AND THIS MATTERS MORE THAN THE FIXTURES: THIS CONTAINER IS FRESH EVERY RUN.** None of lesson
29's pg29_* fixtures existed, the cluster was `down` (`pg_ctlcluster 16 main start` as root, ~2 s),
and `pageinspect`/`pg_walinspect`/`pgcrypto` all had to be CREATEd again. **Treat every "objects
left" line in this file as a courtesy, never as a precondition.** `wal_keep_size` set to `4GB` and
**ALTER SYSTEM RESET at the end**; `wal_level` `replica`, `data_checksums` off, `wal_log_hints` off,
all `source = default`, untouched. No `kill -9` this run.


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
