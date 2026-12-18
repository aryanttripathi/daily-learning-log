<!--
entry-meta
date: 2026-12-18
type: lesson
track: PostgreSQL
lesson: 31
category: Database Internals
title: The planner: RelOptInfo, Path, the cost constants, and the join-order search
slug: postgres-planner-reloptinfo-path-cost-model
-->

# The planner: `RelOptInfo`, `Path`, the cost constants, and the join-order search

**2026-12-18 · PostgreSQL Track · Lesson 31 of 35**

## Where This Fits

- **Lesson 30** ([`index AM interface`](../2026-12-17-postgres-index-am-interface/README.md)) established the two *shapes* an index access method offers the executor: `amgettuple`, which hands back one TID at a time and can set `kill_prior_tuple`, and `amgetbitmap`, which fills a `TIDBitmap` and cannot. It measured what each one costs in buffers — 10,011 against 609 for the same 10,000 rows on 598 distinct blocks — and derived `maxentries = work_mem_bytes / 64` for the bitmap's memory bound.
- **This lesson** adds the half that *chooses* between them: the two structures the search runs on (`RelOptInfo`, the memo entry; `Path`, the candidate), the five cost constants, the closed-form arithmetic that turns page and tuple counts into a `Cost`, and the dynamic-programming search over join orders. Lesson 30 asked what a scan costs to *run*; this one asks what the planner *thinks* it costs, and measures the gap.
- **It sets up lesson 32** (the executor), which takes the winning `Path` after `create_plan` has frozen it into a `Plan` and walks the resulting `PlanState` tree. `BitmapAnd`/`BitmapOr` and `tbm_union`/`tbm_intersect`, deliberately unread by lesson 30, are lesson 32's; this lesson prices a bitmap tree without descending into how two bitmaps combine.
- **Part VII opens here**, and both of its standing debts are discharged below: the Debian-patch boundary audit (§0) and the rule never to cite a GUC default from upstream C (§2 confirms all five constants from `pg_settings` instead).

---

## §0 — Provenance, and the Part VII boundary audit

**Version pair, unchanged and re-checked this run.** `apt-cache policy postgresql-16` after `apt-get update` reports `Installed: 16.15-0ubuntu0.24.04.1` / `Candidate: 16.16-0ubuntu0.24.04.1`; `select version()` reports `PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`. The source tree and the running binary are still different minor releases, so every cited line is blob-compared against **both** upstream tags: `REL_16_16` = `c0534eb02de050ac1035ad7b3ad7c3f02980f153`, `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b`.

**The Part VII Debian-patch boundary audit is DISCHARGED and CLEAN.** Run with playbook volume 2's corrected one-liner (trap (54)), not volume 1's broken one. Both sanity checks pass on the nose: `wc -l debian/patches/series` = **14**, extracted `+++` path lines = **24** for 23 real files. Grepping those 23 for `optimizer`, `executor`, `nodes/`, `pathnode`, `costsize`, `allpaths`, `joinrels`, `relnode`, `clausesel`, `selfuncs`, `plancat` and `planner` returns **nothing**. Debian patches no file this lesson reads.

That is a *passing* audit from an instrument that was proven to fail-by-passing seven lessons running, so it was independently corroborated: the eleven optimizer files below were hashed locally as `sha1("blob <len>\0" + bytes)` against the upstream 16.16 blob SHAs, and **all eleven matched exactly**, which is only possible if Debian left them alone.

| file | 16.16 blob | bytes | status at the two tags |
|---|---|---:|---|
| `optimizer/README` | `2ab4f3db` | 81,141 | **byte-equal** |
| `path/costsize.c` | `38b28743` | 208,455 | **byte-equal** |
| `path/indxpath.c` | `1e179f71` | 123,566 | **byte-equal** |
| `util/plancat.c` | `d5f00345` | 79,463 | **byte-equal** |
| `util/joininfo.c` | `968a5a48` | 4,023 | **byte-equal** |
| `util/restrictinfo.c` | `c1fbbb6b` | 23,604 | **byte-equal** |
| `nodes/pathnodes.h` | `299fe031` | 133,747 | differs, net −21 lines |
| `util/relnode.c` | `fd4159e0` | 82,086 | differs, net −64 lines |
| `util/pathnode.c` | `cc4971d1` | 146,564 | differs, net −2 lines |
| `path/allpaths.c` | `7c87516f` | 149,090 | differs, net −15 lines |
| `path/joinrels.c` | `1a94b39f` | 64,637 | differs, net −21 lines |

**`costsize.c` — the file this lesson is mostly about — is byte-equal at both tags, so every line number quoted for the cost model describes the running 16.15 binary exactly.** So are the `README`, `indxpath.c` and `plancat.c`. The five that differ were recovered at 16.15, hash-verified against their 16.15 blobs, and diffed locally at zero context to build band tables; **every cited line was then checked by reading the text back at the mapped line, and all twenty-three matched.**

| file | 16.16 → 16.15 offset for the lines cited here |
|---|---|
| `pathnodes.h` | 0 below L1533; **−19** for L1562–2624 (so L1563→1544, L1609→1590, L1656→1637) |
| `relnode.c` | **0** — every change is at L1872 and above, all citations below it |
| `pathnode.c` | **0** below L1268; −2 for L≥1271 (no citation there) |
| `allpaths.c` | 0 below L1049; **−14** from L1284 (L3328→3314); **−15** from L3392 (L3395→3380, L3434→3419) |
| `joinrels.c` | 0 below L636; **−21** for L≥681 (L710→689) |

**One file is deliberately cited without line numbers: `utils/adt/selfuncs.c`.** `list_commits` on that path reports `30f67bdac5a0c8d038157addcdc31b293edf2844` at 16.16 against `591192e2ec76922f847e39e01d4d4d3ababc5178` at 16.15 — a CVE-2026-120148 backpatch landed between the tags — so its line numbers are not valid for the running binary and no band table was built for it. `genericcostestimate` and `btcostestimate` are named by function only, and the one quantity this lesson needs from them (`numIndexPages`) is established by **measurement** in §3 rather than by citation.

---

## §1 — Two structures: the memo entry and the candidate

The planner's search is a memoised enumeration, and its two central structures divide along that line. The asymmetry between them is the first thing to notice, because it is doing real work.

**`RelOptInfo` (`pathnodes.h` L844–L1031, 188 lines) is the memo entry.** There is exactly one per *set of relations* — identified by `relids` (L856), a `Bitmapset` of range-table indexes — and it holds everything known about producing that set, independent of how:

| field | line | what it carries |
|---|---:|---|
| `reloptkind` | L850 | `RELOPT_BASEREL` / `RELOPT_JOINREL` / `..._UPPER_REL` (enum at L810–L818) |
| `relids` | L856 | the identity: which base relations this node produces |
| `rows` | L862 | the estimated output cardinality — **one number for the whole node** |
| `consider_startup` | L868 | whether cheap-startup paths are worth keeping |
| `pathlist` | L883 | the surviving candidates |
| `partial_pathlist` | L885 | the surviving *parallel* candidates |
| `cheapest_startup_path` / `cheapest_total_path` | L886 / L887 | the two winners `set_cheapest` picks |
| `indexlist` | L923 | `IndexOptInfo` per usable index |
| `pages` / `tuples` / `allvisfrac` | L927 / L928 / L929 | **the physical facts the cost model gets** |
| `baserestrictinfo` / `baserestrictcost` | L964 / L966 | single-rel quals and what they cost to evaluate |
| `joininfo` | L970 | clauses mentioning this rel and something else |

**`Path` (L1609–L1656, 48 lines) is one candidate.** It is strikingly small — twelve fields — and only four of them are estimates:

```c
    Cardinality rows;        /* estimated number of result tuples */
    Cost        startup_cost;/* cost expended before fetching any tuples */
    Cost        total_cost;  /* total cost (assuming all tuples fetched) */
    List       *pathkeys;    /* sort ordering of path's output */
```

The rest is identity (`pathtype`, `parent`, `pathtarget`, `param_info`) and parallel bookkeeping. **There is no field for "which pages", "how clustered", or "what the last scan actually did".** A `Path` is a four-number summary of a plan, and §3 is about what that costs.

`RelOptInfo`s are created in `relnode.c`: `setup_simple_rel_arrays` L93 allocates the array, `build_simple_rel` L191 fills one base rel from the catalog, `find_base_rel` L405 looks one up by relid, and `build_join_rel` L645 creates or finds the node for a *pair* of lower nodes — the memo lookup that makes the dynamic programming work. The physical numbers in `pages` / `tuples` / `allvisfrac` come from `plancat.c`'s `estimate_rel_size`, which reads `pg_class.relpages` / `reltuples` / `relallvisible` and scales them to the relation's *current* physical size.

```mermaid
flowchart TB
  subgraph CAT["catalog facts, per base relation"]
    PGC[("pg_class: relpages, reltuples, relallvisible")]
    PGS[("pg_statistic: correlation, MCV, histogram, n_distinct")]
  end
  subgraph MEMO["the memo: one RelOptInfo per relids set"]
    R1["RelOptInfo {1}&nbsp;&mdash; pages, tuples, allvisfrac, rows"]
    R2["RelOptInfo {2}"]
    R12["RelOptInfo {1,2}&nbsp;&mdash; built by build_join_rel"]
  end
  subgraph CAND["candidates: many Paths per RelOptInfo"]
    P1["SeqPath&nbsp;&mdash; rows, startup_cost, total_cost, pathkeys"]
    P2["IndexPath"]
    P3["BitmapHeapPath"]
  end
  PGC --> R1
  PGS --> R1
  R1 --> P1
  R1 --> P2
  R1 --> P3
  P1 --> AP{{"add_path: keep if it dominates on ANY dimension"}}
  P2 --> AP
  P3 --> AP
  AP -- "survivors" --> PL["rel&minus;>pathlist"]
  PL --> SC["set_cheapest &rarr; cheapest_total_path"]
  R1 --> R12
  R2 --> R12
  SC --> R12
```

The shape to hold on to: **the catalog supplies a handful of scalars per relation; the cost model turns those scalars into a `Cost`; and nothing downstream ever revisits them.** Every number in §3 and §4 is a consequence of that one-way flow.

---

## §2 — The five constants, and a closed form that closes to the cent

The constants are GUCs, declared in `costsize.c` L120–L129 as plain `double`s initialised from `DEFAULT_*` macros. **Per this track's standing rule, their values are confirmed from the running server rather than from upstream C — `guc_tables.c` is one of the two files Debian patches, so an upstream permalink with a line number would be a lie.** `select name, setting, boot_val, source from pg_settings`:

| GUC | `costsize.c` | setting | `source` |
|---|---:|---:|---|
| `seq_page_cost` | L120 | 1 | `default` |
| `random_page_cost` | L121 | 4 | `default` |
| `cpu_tuple_cost` | L122 | 0.01 | `default` |
| `cpu_index_tuple_cost` | L123 | 0.005 | `default` |
| `cpu_operator_cost` | L124 | 0.0025 | `default` |
| `effective_cache_size` | L129 | 524288 (8 kB units = 4 GB) | `default` |
| `work_mem` | — | 4096 kB | `default` |
| `geqo_threshold` / `join_collapse_limit` | — | 12 / 8 | `default` |

`shared_buffers` is 16384 buffers (128 MB), `source = configuration file`. Everything the cost model reads is at its boot value.

**Every cost in PostgreSQL is a pure function of those constants and the `RelOptInfo` scalars, and `cost_seqscan` (`costsize.c` L256) is short enough to check by hand.** Stripped of parallelism and tlist costs it is three lines:

```c
disk_run_cost = spc_seq_page_cost * baserel->pages;
cpu_per_tuple = cpu_tuple_cost + qpqual_cost.per_tuple;
cpu_run_cost  = cpu_per_tuple * baserel->tuples;
```

For a 1,000,000-row / 10,310-page table with one `int4` comparison as the filter, `qpqual_cost.per_tuple` is one `cpu_operator_cost`:

```
total = 1 x 10310  +  (0.01 + 0.0025) x 1000000  =  10310 + 12500 = 22810.00
```

> **Measured: `Seq Scan on pg30_t (cost=0.00..22810.00 rows=10483 width=49)`.** And with the filter removed, `0.01 x 1000000 + 10310 = 20310.00`, measured `cost=0.00..20310.00`. **Two for two, exact to the cent.**

That is the whole epistemic position of the cost model in one example: it is *arithmetic*, not a heuristic, and it is reproducible from the outside to the last decimal place. Which means that when it is wrong, it is wrong for a reason you can name — and the rest of this lesson names one.

---

## §3 — `cost_index`: the correlation interpolation, and what it cannot see

`cost_index` (`costsize.c` L521) prices an index scan by **interpolating between two extremes** on the square of the index's correlation with physical order. The decisive five lines, with the interpolation last:

```c
/* max_IO_cost is for the perfectly uncorrelated case (csquared=0) */
max_IO_cost = pages_fetched * spc_random_page_cost;
/* min_IO_cost is for the perfectly correlated case (csquared=1) */
pages_fetched = ceil(indexSelectivity * (double) baserel->pages);
if (pages_fetched > 0) {
    min_IO_cost = spc_random_page_cost;
    if (pages_fetched > 1)
        min_IO_cost += (pages_fetched - 1) * spc_seq_page_cost;
}
...
csquared = indexCorrelation * indexCorrelation;
run_cost += max_IO_cost + csquared * (min_IO_cost - max_IO_cost);
```

So the two endpoints are built from different page counts:

- **correlated end**: `ceil(selectivity x pages)` pages, the first at `random_page_cost` and the rest at `seq_page_cost` — a clustered range walked in order.
- **uncorrelated end**: `index_pages_fetched(...)` pages, *every one* at `random_page_cost`.

`index_pages_fetched` (L870) is the **Mackert and Lohman** formula. `T` is the table's page count; `b` is a pro-rated share of `effective_cache_size`, `b = ceil(effective_cache_size x T / (total_table_pages + index_pages))`; and when `T <= b` — the whole table is assumed to fit in the pro-rated cache — the estimate is

```
pages_fetched = ceil( 2TN / (2T + N) )        for N = tuples fetched
```

### The fixtures: three tables that differ only in physical order

Lesson 30 left two fixtures whose footprint this lesson needed, and the container is rebuilt every run, so all three were rebuilt from scratch — reproducing lesson 30's geometry exactly (10,310 heap blocks, ~896 index pages, 1,000,000 rows). A third was added to occupy the correlated extreme.

| table | built as | `pg_stats.correlation` | heap blocks for `g < 20` |
|---|---|---:|---:|
| `pg31_c` | `pg30_t` re-inserted `ORDER BY g, id` | **+1.000000** | **104** |
| `pg30_t` | `g = i % 2000` | **−0.004631** | **598** |
| `pg30_r` | `g = (random()*1999)::int` | **+0.006190** | **6,276** |

All three are 1,000,000 rows and 10,310 heap blocks with `relallvisible = relpages`. The 598 reproduces lesson 30's figure on the nose. **Note the middle row: `pg30_t` is physically clustered — 20 consecutive rows out of every 2,000 match, so the matches fall in ~500 short runs — and yet its global Pearson correlation is statistically indistinguishable from the fully random table's.** A sawtooth has no linear trend.

### Pinning the model's internals from outside

`EXPLAIN` prints a total, not the terms. But the total is linear in each page-cost GUC, so **differentiating it recovers the page counts** — no debug build, no GDB.

```
d(total_cost)/d(random_page_cost) = numIndexPages + (1 - c^2) x pages_fetched_ML + c^2 x 1
d(total_cost)/d(seq_page_cost)    = c^2 x (ceil(selectivity x pages) - 1)
```

`numIndexPages` was measured separately, by the same trick on an **index-only** scan: with `allvisfrac = 1` the heap term is `ceil(pages x (1 - allvisfrac)) = 0`, so the whole derivative is the index side. Measured 193.12→202.12, 223.88→233.88, 200.61→209.61, i.e. **9, 10, 9**.

| | `pg31_c` | `pg30_t` | `pg30_r` |
|---|---:|---:|---:|
| plan `rows` | 8,954 | 10,483 | 9,382 |
| `b` (pro-rated cache, pages) | 482,368 | 482,368 | 482,713 |
| `T <= b`? | yes | yes | yes |
| Mackert–Lohman `pages_fetched` | 6,244 | 6,950 | 6,449 |
| `ceil(sel x T)` (correlated end) | 93 | 109 | 97 |
| `c^2` | 1.000e+00 | 2.145e−05 | 3.832e−05 |
| **predicted d/d(rpc)** | **10.000** | **6,959.851** | **6,457.753** |
| **measured d/d(rpc)** | **10.00** | **6,959.85** | **6,457.75** |
| predicted d/d(spc) | 92.000 | 0.002 | 0.004 |
| measured d/d(spc) | 92.00 | 0.01 | 0.00 |

> **Three for three, residual ≤ 0.003 — below the hundredth `EXPLAIN` prints.** The model is fully pinned: its Mackert–Lohman page count, its correlated-end page count, and its index-side page count are all now known from the outside.

### The finding: the estimate is right, and the answer is wrong

| | `pg31_c` | `pg30_t` | `pg30_r` |
|---|---:|---:|---:|
| index-scan `total_cost` | **289.12** | **28,023.28** | **25,995.63** |
| buffers (`shared hit+read`) | 115 | 10,011 | 9,402 |
| **true distinct heap blocks** | **104** | **598** | **6,276** |
| model's heap-page estimate | 93 | 6,950 | 6,449 |
| **estimate ÷ truth** | **0.89x** | **11.6x** | **1.03x** |

Read the last row carefully, because it is the whole lesson:

- **`pg30_r` — genuinely scattered — is estimated to 3%.** Mackert and Lohman is an excellent formula. 6,449 predicted against 6,276 actual.
- **`pg31_c` — genuinely clustered — is estimated to 11%.** The correlated branch predicts 93 pages; 104 are read. `c^2 = 1` selects it exactly.
- **`pg30_t` is overestimated 11.6-fold**, and `pg30_t` and `pg30_r` are priced within 8% of each other (28,023 vs 25,996) while their true page counts differ **10.5-fold**.

The reason is structural, not a tuning miss. **The only locality input the cost model has is one scalar, and that scalar is a global Pearson correlation between key order and physical position.** `pg30_t` is locally clustered and globally trendless; the statistic reports ≈0, the interpolation therefore selects the uncorrelated extreme, and the uncorrelated extreme assumes *every* fetch is a random page. No field in `RelOptInfo` and no field in `Path` can express "clustered in 500 runs of 20". §1's table is not missing a row by accident — there is nowhere to put it.

The error is also *asymmetric in the dangerous direction*: the model over-prices the index scan on the one table where the index scan is cheapest. 598 blocks is 5.8% of the relation; the planner believes it is 67%.

```mermaid
flowchart LR
  SEL["indexSelectivity x baserel&minus;>tuples = tuples_fetched"] --> ML["index_pages_fetched&nbsp;&mdash; Mackert &amp; Lohman"]
  SEL --> CE["ceil(selectivity x baserel&minus;>pages)"]
  ML --> MAXIO["max_IO_cost = pages x random_page_cost"]
  CE --> MINIO["min_IO_cost = random_page_cost + (pages &minus; 1) x seq_page_cost"]
  CORR[("pg_statistic correlation&nbsp;&mdash; ONE global scalar")] --> CSQ["csquared = correlation&sup2;"]
  MAXIO --> INTERP{{"run_cost += max_IO + csquared x (min_IO &minus; max_IO)"}}
  MINIO --> INTERP
  CSQ --> INTERP
  INTERP --> OUT["Path.total_cost"]
  BLIND["local clustering: 500 runs of 20 rows&nbsp;&mdash; 598 blocks, not 6,950"] -. "no representation anywhere" .-> CORR
```

---

## §4 — `cost_bitmap_heap_scan`, and a planner/executor gap worth 11.6x

The bitmap path is costed by a *different* interpolation, and the difference is the point.

```c
if (pages_fetched >= 2.0)
    cost_per_page = spc_random_page_cost -
        (spc_random_page_cost - spc_seq_page_cost) * sqrt(pages_fetched / T);
else
    cost_per_page = spc_random_page_cost;
run_cost += pages_fetched * cost_per_page;
```

`cost_bitmap_heap_scan` is `costsize.c` L985; the page count comes from `compute_bitmap_pages` L6173. **Correlation appears nowhere in either.** The bitmap scan visits blocks in physical order by construction, so the model prices it on *density* — what fraction of the table the bitmap covers — rather than on order.

The same derivative trick pins this one too. Since `pages x cost_per_page = pages x rpc − pages x (rpc − spc) x sqrt(pages/T)`:

```
d/d(rpc) = numIndexPages + pages x (1 - sqrt(pages/T))
d/d(spc) =                 pages x sqrt(pages/T)
```

| | `pg31_c` | `pg30_t` | `pg30_r` |
|---|---:|---:|---:|
| bitmap `total_cost` (rpc 4, spc 1) | 10,616.14 | 10,934.07 | 10,721.03 |
| `pages_fetched` | 6,244 | 6,950 | 6,449 |
| `sqrt(pages/T)` | 0.778219 | 0.821036 | 0.790891 |
| predicted d/d(rpc) | 1,393.80 | 1,253.80 | 1,357.53 |
| **measured d/d(rpc)** | **1,393.79** | **1,253.79** | **1,357.55** |
| predicted d/d(spc) | 4,859.20 | 5,706.20 | 5,100.36 |
| **measured d/d(spc)** | **4,859.20** | **5,706.21** | **5,100.46** |

> **Exact again.** And the two derivatives sum to a clean invariant: for `pg30_t`, `1,253.79 + 5,706.21 = 6,960.00` = `pages_fetched (6,950) + numIndexPages (10)`, because the `sqrt` terms cancel identically.

**The three bitmap costs span 3%** (10,616 / 10,934 / 10,721) across correlations of +1.000, −0.005 and +0.006 and true page counts of 104, 598 and 6,276 — and the entire 3% is the differing `rows` estimate, not correlation. Compare the index-scan costs for the same three tables: **289 / 28,023 / 25,996, a 97-fold spread.** That asymmetry *is* why the planner flips to a bitmap scan: it is the shape whose cost does not depend on a statistic the planner cannot trust.

### The lossy-page estimate, and lesson 30's open item

Lesson 30 derived `maxentries = work_mem_bytes / 64` from `sizeof(PagetableEntry) = 48` plus two pointers, predicted a 10,310-page bitmap's threshold at 644.375 kB, and measured it at 645 kB exact / 644 kB lossy. It carried forward an open item: **the `maxentries/2` reading of that split was "consistent but NOT proven", and the 643 kB row could not be reconciled with it.** `compute_bitmap_pages` settles it:

```c
heap_pages = Min(pages_fetched, baserel->pages);
maxentries = tbm_calculate_entries(work_mem * 1024L);
...
if (maxentries < heap_pages) {
    /* Crude approximation of the number of lossy pages. ... */
    lossy_pages = Max(0, heap_pages - maxentries / 2);
    exact_pages = heap_pages - lossy_pages;
```

**The `/2` is in the planner, and only in the planner.** It never governs *whether* lossification happens — the trigger is the plain comparison `maxentries < heap_pages` — it only governs how many pages the planner *assumes* go lossy once triggered, and the code calls itself a "crude approximation" in its own comment. Lesson 30 was looking for a planner constant in executor behaviour.

Both thresholds are measurable, and they predict differently. With `maxentries = work_mem_kB x 16`:

- **planner** trips at `work_mem_kB < heap_pages / 16`, where `heap_pages` is the *estimate*;
- **executor** trips at `work_mem_kB < true_pages / 16`, where `true_pages` is what the bitmap actually holds.

| | predicted planner threshold | measured cost jump | predicted executor threshold | measured `Heap Blocks` crossover |
|---|---:|---|---:|---|
| `pg31_c` | 6,244/16 = **390.25** | 390 → 391 ✓ | 104/16 = 6.5 | never lossy (below the 64 kB floor) ✓ |
| `pg30_t` | 6,950/16 = **434.375** | 434 → 435 ✓ | 598/16 = 37.4 | never lossy (below the 64 kB floor) ✓ |
| `pg30_r` | 6,449/16 = **403.06** | 403 → 404 ✓ | 6,276/16 = **392.25** | 392 → 393 ✓ |

> **Six predictions, six exact hits.** The planner's cost jumps at `work_mem` = 435 kB for `pg30_t` (17,123.71 → **10,934.07**, a 36% drop for one kilobyte — the "increases very sharply" the comment advertises). The executor's `exact`/`lossy` split for `pg30_r` flips between 392 kB (`exact=3098 lossy=3178`) and 393 kB (`exact=6276`, zero lossy). **`exact + lossy = 6,276` in every lossy row**, reproducing lesson 30's invariant.

And the gap, stated plainly: **at `work_mem = 434 kB` the planner prices `pg30_t`'s bitmap at 17,123.71 on the belief that 3,478 of its 6,950 pages will be lossy, while the executor runs it at `exact=598`, zero lossy, 609 buffers.** The planner is wrong about whether lossification happens *at all*, and it is wrong by precisely the 11.6x of §3 — the same bad `heap_pages` propagating into a second decision. On `pg30_r`, where the page estimate is good to 3%, the two thresholds land 403 against 392, **2.8% apart.** The lossy model is exactly as accurate as the page-count model it is built on, and no more.

---

## §5 — `add_path`'s frontier, and the search over join orders

### Keeping more than the winner

If a `Path` were only a cost, the planner could keep one per `RelOptInfo`. It keeps a **Pareto frontier**, because a path can be worth keeping for a reason other than being cheapest. `compare_path_costs_fuzzily` (`pathnode.c` L171) returns one of four verdicts, declared L39–L45:

```c
COSTS_EQUAL, COSTS_BETTER1, COSTS_BETTER2,
COSTS_DIFFERENT   /* neither path dominates the other on cost */
```

`COSTS_DIFFERENT` is the interesting one: it is returned when one path is fuzzily worse on **total** cost but fuzzily better on **startup** cost, so neither dominates. The fuzz is `STD_FUZZ_FACTOR` at L52 — `1.01`, with the comment *"XXX is it worth making this user-controllable? It provides a tradeoff between planner runtime and the accuracy of path cost comparisons."* Costs within 1% are deliberately treated as a tie, and `add_path` (L427) then breaks that tie on the non-cost dimensions: `pathkeys`, parameterization, row count and parallel safety. `add_path_precheck` (L649) applies the same factor to reject a path before building it. `set_cheapest` (L249) runs afterwards and reduces the survivors to `cheapest_startup_path` and `cheapest_total_path`.

### The dynamic program

`make_rel_from_joinlist` (`allpaths.c` L3328) picks the algorithm at L3395–L3400:

```c
if (join_search_hook)
    return (*join_search_hook) (root, levels_needed, initial_rels);
else if (enable_geqo && levels_needed >= geqo_threshold)
    return geqo(root, levels_needed, initial_rels);
else
    return standard_join_search(root, levels_needed, initial_rels);
```

`standard_join_search` (L3434) is a bottom-up DP: `join_rel_level[1]` is the base relations, and for `lev = 2..levels_needed` it calls `join_search_one_level`, then runs `set_cheapest` on each new joinrel. `join_search_one_level` (`joinrels.c` L71) does three things per level:

1. **left/right-sided joins** — every level-1 rel against every `(level−1)` rel it shares a clause with, via `make_rels_by_clause_joins` (L297); a rel with no clauses at all falls through to `make_rels_by_clauseless_joins` (L331) and Cartesian products.
2. **bushy joins** — pairs of `k` and `level−k` rels for `2 <= k <= level/2`, and *only* where a join clause or order restriction exists, explicitly "to avoid unreasonable growth of planning time".
3. **a last-ditch Cartesian pass**, guarded by `elog(ERROR, "failed to build any %d-way joins", level)` when there are no special joins or lateral references to excuse the failure.

`make_join_rel` (L710) is where `build_join_rel` memoises: `(a join b) join c` and `(b join c) join a` are the *same* `RelOptInfo`, reached twice, accumulating different `Path`s. That is the memo, and it is why the search is `2^n` and not `n!`.

```mermaid
flowchart TB
  subgraph L1["level 1"]
    A["{t1}"]
    B["{t2}"]
    C["{t3}"]
  end
  subgraph L2["level 2&nbsp;&mdash; join_search_one_level(2)"]
    AB["{t1,t2}"]
    BC["{t2,t3}"]
    AC["{t1,t3}&nbsp;&mdash; built ONLY if a clause links them"]
  end
  subgraph L3["level 3"]
    ABC["{t1,t2,t3}&nbsp;&mdash; one RelOptInfo, reached 3 ways"]
  end
  A --> AB
  B --> AB
  B --> BC
  C --> BC
  A --> AC
  C --> AC
  AB --> ABC
  BC --> ABC
  AC --> ABC
  EC[("equivclass.c: t1.a=t2.a AND t2.a=t3.a&nbsp;&rArr; t1.a=t3.a is DERIVED")] -. "creates the AC link" .-> AC
  ABC --> FIN["linitial(join_rel_level[n]) &rarr; the chosen Path tree"]
```

### The search space is not the query you wrote

The obvious experiment is to time the planner on differently-shaped join graphs. With `geqo = off`, `join_collapse_limit = 30` and 13 single-column tables of 1,000 rows, timing the best of three `EXPLAIN (SUMMARY ON)` runs:

| n | chain `t(i).a = t(i+1).a` | star `t1.a = t(k).a` | clique, all pairs |
|---:|---:|---:|---:|
| 8 | 9.290 ms | 9.308 ms | 9.320 ms |
| 10 | 72.725 ms | 74.044 ms | 75.315 ms |
| 13 | 2,160.359 ms | 2,284.221 ms | 2,340.629 ms |

**All three shapes cost the same.** A chain has `n(n−1)/2 = 78` joinable subsets at n=13 and a clique has `2^n − n − 1 = 8,178`; they planned within 8% of each other. The explanation is `equivclass.c`: **equality predicates are closed transitively into equivalence classes, so a chain of equijoins on the same column is a clique.** `t1.a = t2.a AND t2.a = t3.a` puts all three columns in one class, from which `t1.a = t3.a` is derived, `has_eclass_joins` is true for every rel, and step 2 of `join_search_one_level` generates every bushy pair.

The control makes it decisive. A join graph that *cannot* be closed — each link on a different column pair, `t(i).a = t(i+1).b`, so no single class spans the query:

| n | true path graph | one equivalence class | ratio |
|---:|---:|---:|---:|
| 8 | 0.333 ms | 10.827 ms | 32.5x |
| 10 | 0.501 ms | 82.895 ms | 165.5x |
| 12 | 0.790 ms | 707.129 ms | 895.1x |
| 13 | **0.947 ms** | **2,356.760 ms** | **2,488.7x** |

> **2,489x at thirteen relations, for two queries a reader would draw as the same path.** The true path graph's planning time is near-perfectly linear in the predicted joinrel count `n(n−1)/2` — 0.0119 ms/joinrel at n=8, 0.0111 at n=10, 0.0121 at n=13 — while the closed graph tracks `2^n`, growing ~3.1x per added relation.

The closure is visible in a plan, not just in a timer. Writing `t1.a = t2.a AND t2.a = t3.a AND t1.a = 7` — one constant, on one table — yields:

```
->  Index Only Scan using t1_pkey on t1    Index Cond: (a = 7)
->  Index Only Scan using t2_pkey on t2    Index Cond: (a = 7)
->  Index Only Scan using t3_pkey on t3    Index Cond: (a = 7)
```

Two of those three conditions were never written. The un-closable version propagates one hop (`t2.b = 7`) and stops; `t3` gets a seq scan.

### `geqo` is a different algorithm, and the cutover is exactly at the threshold

With `geqo = on` and `geqo_threshold = 12`, the same equivalence-class chain:

| n | DP (`geqo = off`) | GEQO (`geqo = on`) | speedup |
|---:|---:|---:|---:|
| 11 | 226.218 ms | 254.546 ms (still DP: 11 < 12) | — |
| 12 | 707.129 ms | **49.011 ms** | **14.4x** |
| 13 | 2,356.760 ms | **56.446 ms** | **41.8x** |

> The switch lands exactly where `levels_needed >= geqo_threshold` says it does, and GEQO's cost is near-flat (49 → 56 ms) where the DP's triples. It is a genetic search that does not enumerate the space, and it does not promise the DP's answer — only an answer, quickly.

---

## Hands-On

Everything below runs against the fixtures this lesson built. `pg_ctlcluster 16 main start` as root first; the container is rebuilt every run, so nothing is pre-made.

**1. Recover the model's page counts from the outside.** This is the lesson's central technique and it needs no debug build.

```sql
SET enable_bitmapscan=off; SET enable_seqscan=off; SET max_parallel_workers_per_gather=0;
SET random_page_cost=4; EXPLAIN SELECT * FROM pg30_t WHERE g < 20;
SET random_page_cost=5; EXPLAIN SELECT * FROM pg30_t WHERE g < 20;
```

**What to look for:** the difference in `total_cost` is `numIndexPages + (1 − c²)·pages_fetched + c²`. Subtract the index-only-scan derivative (same two queries, `SELECT g` instead of `SELECT *`) to isolate `numIndexPages`, then check the remainder against `ceil(2TN/(2T+N))` with `T = relpages` and `N` the plan's `rows`. It should close to the hundredth.

**2. Make the correlation blindness appear and then disappear.**

```sql
SELECT count(*), count(DISTINCT (ctid::text::point)[0]::int) FROM pg30_t WHERE g < 20;
CREATE TABLE pg31_c AS SELECT * FROM pg30_t ORDER BY g, id;  -- then index + VACUUM ANALYZE
SELECT tablename, correlation FROM pg_stats WHERE attname='g';
```

**What to look for:** `pg30_t` returns 10,000 rows on ~598 blocks with correlation ≈ 0, and the reordered copy returns 10,000 on ~104 with correlation = 1. The *data is identical*; only the physical order changed, and the cost falls from ~28,000 to ~289. Then confirm the reverse direction with `EXPLAIN (ANALYZE, BUFFERS)` — `pg30_t` really does read ~609 buffers through a bitmap scan, against the 6,950 pages the model charges it for.

**3. Catch the planner and the executor disagreeing about lossiness.**

```sql
SET enable_indexscan=off; SET enable_indexonlyscan=off; SET enable_seqscan=off;
SET work_mem='434kB'; EXPLAIN (ANALYZE, BUFFERS, TIMING OFF) SELECT * FROM pg30_t WHERE g < 20;
SET work_mem='435kB'; EXPLAIN SELECT * FROM pg30_t WHERE g < 20;
```

**What to look for:** the estimated cost drops ~36% between 434 and 435 kB, while `Heap Blocks:` says `exact=598` with no `lossy=` at either setting — the executor never lossifies at all. Then repeat on `pg30_r`, where `Heap Blocks` really does flip between 392 kB and 393 kB, and watch `exact + lossy` sum to 6,276 in every lossy row. **Set `autovacuum_enabled=off` on the fixtures** — playbook trap (63) is an autovacuum erasing the state between the scan and the query that counts it.

**4. Watch an equivalence class eat the search space.** Build 13 trivial tables, then time `EXPLAIN (SUMMARY ON)` on `t(i).a = t(i+1).a` against `t(i).a = t(i+1).b` with `geqo=off` and `join_collapse_limit=30`.

**What to look for:** a ~2,500x planning-time difference at n=13 between two queries with the same drawn shape, and `Index Cond: (a = 7)` appearing on tables where no such condition was written. Then set `geqo=on` and confirm the discontinuity at exactly 12 relations.

---

## Where This Breaks Down

- **The locality input is one scalar, and it is the wrong statistic for clustered-but-trendless data.** This is the lesson's measured failure: an 11.6x page overestimate on a table whose correlation is statistically zero. `pg_stats.correlation` is a global Pearson coefficient; there is no representation anywhere in `RelOptInfo` or `Path` for run-length, block-level density, or any local measure. `CLUSTER` fixes the *data* to suit the statistic rather than fixing the statistic.
- **The bitmap lossy estimate inherits that error and calls itself crude.** `lossy_pages = Max(0, heap_pages - maxentries/2)` is a step function applied to an estimate that was already wrong, which is how one kilobyte of `work_mem` moves a cost by 36%.
- **`tbm_lossify`'s victim selection is admitted-bad in its own comment** ("essentially random order… should be paying some attention to the number of bits set") and this lesson did **not** price it. Isolating victim choice from victim count needs a modified build or GDB; it is an executor question and it does not belong in a lesson about costing. **Taken as far as the boundary and dropped in writing** — it is a `tbm_lossify` question, and §4 only needed the threshold, which is exact.
- **`STD_FUZZ_FACTOR = 1.01` is a planner-runtime/accuracy tradeoff with an `XXX` beside it** and no way to tune it. Two plans within 1% are a tie regardless of how large 1% is in absolute terms.
- **The search space is the equivalence-class closure of the written query, and nothing in `EXPLAIN` says so.** `join_collapse_limit = 8` and `geqo_threshold = 12` are defences against a blowup whose *size* the author of the query cannot see.
- **GEQO changes the answer, not just the speed.** Above 12 relations the plan is whatever a genetic search found; `geqo_seed` makes it reproducible, not optimal.
- **Every number here is single-backend, primary-only, uncontended, with the whole working set in 128 MB of `shared_buffers` and `effective_cache_size` at 4 GB.** `T <= b` held in all three cases, so the Mackert–Lohman `T > b` branch was never exercised. Costs are also unitless: a `total_cost` of 28,023 is only comparable to another `total_cost`.

---

## Further Study

- [`src/backend/optimizer/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/README) — 81 KB, byte-equal at both tags, and the design document for everything above: the `RelOptInfo`/`Path` split, equivalence classes, and the join-search contract are all stated there before they are coded.
- [Planner/Optimizer](https://www.postgresql.org/docs/16/planner-optimizer.html) and [Planner Method Configuration](https://www.postgresql.org/docs/16/runtime-config-query.html) in the PostgreSQL 16 manual.
- [`equivclass.c` at 16.16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/path/equivclass.c) — the file behind §5's 2,489x, and **not read this run**; it differs across the tags.
- [`geqo/`](https://github.com/postgres/postgres/tree/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/geqo) — the genetic search measured but not read in §5.

## Next Steps

1. **Lesson 32 — the executor**: the `PlanState` tree, `ExecProcNode`, tuple slots, and the `Path` → `Plan` → `PlanState` freeze. It inherits `BitmapAnd`/`BitmapOr` and `tbm_union`/`tbm_intersect` from lesson 30, which is where one bitmap's lossiness can infect another.
2. **Price `amcostestimate` properly.** `btcostestimate` was used as a black box here and `numIndexPages` was measured rather than read, because `selfuncs.c` differs across the tags. A band table for it would let the index-side term be cited rather than inferred.
3. **Exercise the Mackert–Lohman `T > b` branch** by dropping `effective_cache_size` below the relation size, and check whether the `lim = 2Tb/(2T−b)` crossover closes as exactly as the `T <= b` branch did.
4. **Test whether extended statistics can see what `correlation` cannot.** `CREATE STATISTICS` supports `ndistinct` and `dependencies`; neither is a locality measure, so the expected answer is no — worth establishing rather than assuming.

## Sources

Read this run. Code permalinks are at the pinned 16.16 commit `c0534eb02de050ac1035ad7b3ad7c3f02980f153`; per the playbook's strongest size lever, line numbers are cited bare in the body and each file appears once here.

- [`optimizer/path/costsize.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/path/costsize.c) — the constants, `clamp_row_est`, `cost_seqscan`, `cost_index`, `index_pages_fetched`, `cost_bitmap_heap_scan`, `compute_bitmap_pages`.
- [`optimizer/util/pathnode.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/util/pathnode.c) — `STD_FUZZ_FACTOR`, `compare_path_costs_fuzzily`, `add_path`, `set_cheapest`.
- [`optimizer/util/relnode.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/util/relnode.c) — `build_simple_rel`, `find_base_rel`, `build_join_rel`.
- [`optimizer/path/allpaths.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/path/allpaths.c) — `make_one_rel`, the GEQO switch, `standard_join_search`.
- [`optimizer/path/joinrels.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/path/joinrels.c) — `join_search_one_level`'s three phases, `make_join_rel`.
- [`include/nodes/pathnodes.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/nodes/pathnodes.h) — `RelOptKind`, `RelOptInfo`, `ParamPathInfo`, `Path`.
- [`optimizer/util/plancat.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/util/plancat.c) — `estimate_rel_size`, the catalog → `RelOptInfo` step.
- [`optimizer/path/indxpath.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/path/indxpath.c) — index path construction; byte-equal at both tags.
- [`optimizer/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/README) — the module design document.
- [`postgres/postgres@30f67bda`](https://github.com/postgres/postgres/commit/30f67bdac5a0c8d038157addcdc31b293edf2844) and [`@591192e2`](https://github.com/postgres/postgres/commit/591192e2ec76922f847e39e01d4d4d3ababc5178) — the two `selfuncs.c` tips that prove it differs across the tags.
- [PostgreSQL 16: Planner/Optimizer](https://www.postgresql.org/docs/16/planner-optimizer.html) and [Query Planning configuration](https://www.postgresql.org/docs/16/runtime-config-query.html).

## Takeaways

- **A `Path` is four numbers — `rows`, `startup_cost`, `total_cost`, `pathkeys` — and the cost model is closed-form arithmetic over those numbers and five GUCs.** `cost_seqscan` reproduced to the cent twice; every internal page count of `cost_index` and `cost_bitmap_heap_scan` was recovered from outside by differentiating `EXPLAIN`'s total against `random_page_cost` and `seq_page_cost`, closing to within 0.003 on nine predictions.
- **The index-scan cost interpolates on `correlation²`; the bitmap-scan cost interpolates on `sqrt(pages/T)` and ignores correlation entirely.** That is why the planner reaches for a bitmap scan when it distrusts order: 97x spread in index-scan cost across three tables against 3% in bitmap cost.
- **The model's only locality input is a global Pearson coefficient, and local clustering is invisible to it.** A table clustered into 500 short runs reports correlation ≈ 0 and is charged for 6,950 random pages when it touches 598 — an 11.6x overestimate, priced within 8% of a genuinely random table whose true page count is 10.5x higher. The genuinely random table is estimated to 3% and the genuinely clustered one to 11%; the formula is good, the statistic is the wrong summary.
- **The planner's lossy-bitmap `maxentries/2` is the planner's alone.** The executor's threshold is plain `maxentries` against the true page count, both landing exactly at `pages/16`; six threshold predictions, six hits. The planner's lossy estimate is exactly as accurate as the page count feeding it — 2.8% out on `pg30_r`, and wrong about whether lossification occurs at all on `pg30_t`.
- **The join-order search runs on the equivalence-class closure of your query, not on your query.** A chain, a star and a clique of equijoins on one column plan in the same time; a path that cannot be closed plans 2,489x faster at 13 relations. `join_collapse_limit` and `geqo_threshold` guard a blowup whose size nothing in `EXPLAIN` reveals.
