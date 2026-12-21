<!--
entry-meta
date: 2026-12-21
type: lesson
track: PostgreSQL
lesson: 34
category: Database Internals
title: Parallel query: the safety gate, the worker ladder, and the 64 kB tuple queue
slug: postgres-parallel-query-gather-tuple-queues
-->

# Parallel query: the safety gate, the worker ladder, and the 64 kB tuple queue

**2026-12-21 · PostgreSQL Track · Lesson 34 of 35**

## Where This Fits

- **Lesson 33** ([row locking](../2026-12-20-postgres-row-locking-lockrows-epq/README.md)) ended on a hinge it named explicitly: `LockRows` has no parallel variant at all. This lesson finds the line that enforces that — a four-line arm in the planner's hazard walker — and measures what it costs a query that merely *contains* a `FOR UPDATE` somewhere.
- **This lesson** covers the whole parallel apparatus around the executor tree that lessons 31–33 built: the three-label safety gate and where it is evaluated, the `log₃` formula that picks a worker count, the two dynamic-shared-memory key namespaces, the 64 kB shared-memory ring that every tuple crosses, and `Gather`/`Gather Merge` as the two ways of draining it. It also takes the **parallel vacuum path** assigned to it by lesson 24.
- **It sets up lesson 35**, the table AM interface, by naming the parallel hooks a table AM must supply (`parallelscan_estimate`, `parallelscan_initialize`, `parallelscan_reinitialize`) and the `amparallelvacuumoptions` byte an *index* AM must supply — the last two places where "what `heap` assumes" is still unstated.

---

## §0 — Provenance, and what may be cited with a line number

The cluster is `PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`; the only source package the archive still carries is `16.16-0ubuntu0.24.04.1`. Every file below was blob-hashed locally and compared against **both** upstream tags — `REL_16_16` = `c0534eb0`, `REL_16_15` = `7d3e000c`.

**Debian patch audit**, run in the corrected form (volume 2 trap (54)): `debian/patches/series` has **14 entries**, the glob-everything form yields **24 path lines**, and **none** of them touches `executor/`, `storage/ipc/`, `access/transam/parallel.c`, `commands/vacuumparallel.c` or any header cited here. Both sanity counts matched, so the audit is trustworthy rather than merely non-empty.

**Byte-equal at both tags — cite freely.** Sixteen files, verified by local blob hash against two directory listings taken this run:

| file | blob | bytes |
|---|---|---:|
| `executor/execParallel.c` | `cc2b8cca` | 47,407 |
| `executor/nodeGather.c` | `307fc10e` | 14,278 |
| `executor/nodeGatherMerge.c` | `9d5e1a46` | 22,736 |
| `executor/tqueue.c` | `efaa3114` | 5,220 |
| `executor/execProcnode.c` | `4d288bc8` | 27,039 |
| `storage/ipc/shm_mq.c` | `d134a09a` | 40,944 |
| `access/transam/parallel.c` | `16a5b8ca` | 54,696 |
| `access/transam/README.parallel` | `e486bffc` | 12,616 |
| `commands/vacuumparallel.c` | `a79067fd` | 34,232 |
| `include/access/parallel.h` | `061f8a4c` | 2,649 |
| `include/storage/shm_mq.h` | `2e04e418` | 2,753 |
| `include/storage/latch.h` | `99cc4787` | 7,394 |
| `include/storage/spin.h` | `5d809cc9` | 2,491 |
| `include/executor/tqueue.h` | `440178bc` | 1,048 |
| `include/executor/execParallel.h` | `39a8792a` | 2,071 |
| `include/access/amapi.h` | `2d70c567` | 10,281 |

Three of these (`execParallel.c`, `nodeGather.c`, `nodeGatherMerge.c`) were handed forward by lesson 33 as already-equal; this run re-verified them from the directory listings rather than trusting the note, and also found that **`README.parallel` — the design document for the whole facility — is byte-equal too**, which is why it is quoted here rather than paraphrased.

**Differs, and the band is trivial.** `optimizer/util/clauses.c` is `a6e7dfda` (171,843 B) at 16.16 and `82d35678` (170,058 B) at 16.15. The 16.15 blob was recovered, re-hashed to confirm the recovery (`82d35678`, exact), and diffed: **the first changed hunk starts at L1248**, and `head -1247` of both files is byte-identical (`md5 b7582dbb42af79d453947dac969d7e8d`). Every parallel-hazard line this lesson cites lives in **L703–L960**, so the band table for this lesson is one row:

| file | 16.16 range cited | offset to 16.15 |
|---|---|---:|
| `clauses.c` | L703 – L1247 | **0** |

`optimizer/path/allpaths.c` is `7c87516f`, matching lesson 31's record exactly, so lesson 31's band table still applies: **0 below L1049, −14 from L1284, −15 from L3392**. `compute_parallel_worker` at 16.16 **L4225** is therefore **16.15 L4210**.

**Differs and is NOT mapped: `commands/vacuum.c`** (`8534180a` vs `3185062b`). Nothing in §6 cites it with a line number; it is referred to by function name only.

---

## §1 — The gate: three labels, six cheap tests, and one `if` that de-parallelises a join

### §1.1 Where the decision is taken, and from what

`standard_planner` decides whether the query *may* use parallelism before it plans anything, at `planner.c` **L358–L374**. Six cheap tests run first, and only if all six pass does the planner walk the tree:

| # | test | meaning |
|---|---|---|
| 1 | `(cursorOptions & CURSOR_OPT_PARALLEL_OK) != 0` | the caller is willing; a plain `DECLARE CURSOR` is not |
| 2 | `IsUnderPostmaster` | not a standalone backend |
| 3 | `parse->commandType == CMD_SELECT` | no `INSERT`/`UPDATE`/`DELETE` (`CREATE TABLE AS` arrives as a `SELECT`) |
| 4 | `!parse->hasModifyingCTE` | no data-modifying CTE |
| 5 | `max_parallel_workers_per_gather > 0` | the GUC gate |
| 6 | `!IsParallelWorker()` | workers do not spawn workers |

If any fails, the `else` branch at **L370–L373** sets `maxParallelHazard = PROPARALLEL_UNSAFE` and `parallelModeOK = false` *without scanning the tree at all* — the hazard value is a fabricated pessimism, not a finding. If all six pass, **L366** runs the scan:

```c
/* all the cheap tests pass, so scan the query tree */
glob->maxParallelHazard = max_parallel_hazard(parse);
glob->parallelModeOK = (glob->maxParallelHazard != PROPARALLEL_UNSAFE);
```

The argument of that call is **`parse`** — the raw parse tree, before `subquery_planner` runs `eval_const_expressions`. That single fact produced the first surprise of the lesson; see §1.4.

### §1.2 The walker

`clauses.c` holds four functions and one context struct (`max_parallel_hazard_context`, L95):

- **`max_parallel_hazard(Query *parse)`** L714 — five lines. Sets `max_hazard = PROPARALLEL_SAFE`, `max_interesting = PROPARALLEL_UNSAFE`, runs the walker, returns `context.max_hazard`.
- **`is_parallel_safe(PlannerInfo *root, Node *node)`** L733 — the per-expression test the path-building code calls thousands of times. Its first act (L745–L747) is a short-circuit: if the whole-query hazard was `SAFE` *and* no `PARAM_EXEC` params were generated, return `true` without walking anything. Otherwise it re-runs the same walker with `max_interesting = PROPARALLEL_RESTRICTED`, after collecting every `initPlan`'s `setParam` into `safe_param_ids` up the `parent_root` chain (L761–L768) — those params are computed at the `Gather` and handed down, so they do not count against safety.
- **`max_parallel_hazard_test(char proparallel, …)`** L774 — the whole three-label semantics in one switch: `SAFE` does nothing; `RESTRICTED` raises `max_hazard` and returns `true` **only if** `max_interesting == RESTRICTED`; `UNSAFE` raises `max_hazard` and **always returns `true`**. That asymmetry is the labels' entire meaning — "restricted" is a *conditional* stop whose condition is the caller's question.
- **`max_parallel_hazard_walker(Node *node, …)`** L809 — a `check_functions_in_node` call at **L815** that tests every function OID in the node via `func_parallel()`, then **eight** `IsA` arms:

| L | node type | verdict |
|---:|---|---|
| 830 | `CoerceToDomain` | RESTRICTED (domain constraints can call anything) |
| 836 | `NextValueExpr` | **UNSAFE** (sequence access) |
| 850 | `WindowFunc` | RESTRICTED |
| 859 | `RestrictInfo` | recurse into `rinfo->clause` |
| 870 | `SubLink` | RESTRICTED (un-planned sub-select) |
| 882 | `SubPlan` | RESTRICTED unless `subplan->parallel_safe`; then recurse into `testexpr` and `args` and **return without the generic recursion** |
| 911 | `Param` | `PARAM_EXTERN` is free; anything else is RESTRICTED unless its id is in `safe_param_ids` |
| 932 | `Query` | **the row-mark arm, below** |

Everything else falls through to `expression_tree_walker` at L943.

### §1.3 The one `if` that connects this lesson to lesson 33

Inside the `Query` arm, four lines (**L936–L940**):

```c
/* SELECT FOR UPDATE/SHARE must be treated as unsafe */
if (query->rowMarks != NULL)
{
    context->max_hazard = PROPARALLEL_UNSAFE;
    return true;
}
```

Not restricted — **unsafe**, the verdict that disables parallelism for the entire statement. And because the arm is reached through `query_tree_walker` recursion, the `Query` in question need not be the top-level one. Measured on the running cluster, with `max_parallel_workers_per_gather = 8` and both parallel cost GUCs zeroed:

| query | plan |
|---|---|
| `SELECT count(*) FROM pg34e` (28,000 pages) | `Finalize Aggregate → Gather (Workers Planned: 4) → Partial Aggregate → Parallel Seq Scan` |
| `SELECT count(*) FROM (SELECT id FROM pg34a FOR UPDATE) s, pg34e WHERE pg34e.id = s.id` | `Aggregate → Hash Join → Seq Scan on pg34e` / `Hash → Subquery Scan → LockRows → Seq Scan on pg34a` |
| the identical query with `FOR UPDATE` deleted | `Finalize Aggregate → Gather (Workers Planned: 4) → Partial Aggregate → Hash Join → Parallel Seq Scan on pg34e` |

**A `FOR UPDATE` on a 1,000-page table removes four workers from a 28,000-page scan it has nothing to do with.** The row-marked relation is 3.6% of the pages the query reads. The hazard is a single `char` on `PlannerGlobal`, computed once, with no notion of *which* relation made it unsafe — so there is nowhere to record that the other 96.4% was still eligible.

### §1.4 The label is read from the parse tree, so inlining hides the culprit

Three SQL functions over `int`, bodies identical (`SELECT $1`), marked `PARALLEL SAFE`, `PARALLEL RESTRICTED` and `PARALLEL UNSAFE`, each used in a `WHERE` clause against the 28,000-page table:

| function label | plan | filter as printed |
|---|---|---|
| `PARALLEL SAFE` | `Gather`, 4 workers | `Filter: (k < 5)` |
| `PARALLEL RESTRICTED` | `Gather`, 4 workers | `Filter: (k < 5)` |
| `PARALLEL UNSAFE` | **no Gather** | `Filter: (k < 5)` |

All three printed the *same filter*, because a one-statement SQL function gets inlined by `eval_const_expressions` and the call vanishes. The safe and restricted cases then become genuinely label-free and parallelise. **The unsafe one does not, and its plan contains no evidence of why.** `max_parallel_hazard(parse)` ran at L366 against the parse tree that still held `f_unsafe(k)`; `parallelModeOK` was latched `false` there and the comment at L383–L386 says plainly that it "can't change after this point". Inlining happens later and cannot undo it.

This is worth stating as a rule, because it is not in the documentation: **a parallel-unsafe SQL function disables parallelism even when the finished plan proves it was never going to be called.** The same is true of the five cheap tests — a query planned with `CURSOR_OPT_PARALLEL_OK` absent reports `maxParallelHazard = UNSAFE` having examined nothing.

### §1.5 RESTRICTED decides *which side of the queue* an expression runs on

Repeating the experiment with PL/pgSQL functions — never inlined — separates the three labels properly:

| placement | `PARALLEL SAFE` | `PARALLEL RESTRICTED` | `PARALLEL UNSAFE` |
|---|---|---|---|
| in the `WHERE` clause | `Gather` → `Parallel Seq Scan`, `Filter: (p_safe(k) < 5)` | **no `Gather` at all** | no `Gather` |
| in the target list | `Gather`, worker `Output: p_safe(k)` | `Gather`, **worker `Output: k`**, Gather `Output: p_restricted(k)` | no `Gather` |

`EXPLAIN VERBOSE` prints the division of labour directly:

```
 Gather
   Output: p_restricted(k)          <-- evaluated in the leader
   Workers Planned: 4
   ->  Parallel Seq Scan on public.pg34e
         Output: k                  <-- raw column crosses the queue
         Filter: (pg34e.k < 2)
```

versus, for the safe label, `Output: p_safe(k)` on the *worker* line and `Output: (p_safe(k))` on the Gather. The restricted row-filter case collapsing to a fully serial plan is not an accident either — the docs say the planner "does not defer evaluation of parallel restricted functions or aggregates to get a better plan", and name this exact shape.

**The cost of that label, measured.** An expensive PL/pgSQL function (a 200-iteration loop), applied to 39,550 rows of the 3,500-page table, 7 reps, minimum of `EXPLAIN (ANALYZE, TIMING OFF)`'s server-side `Execution Time`:

| arm | `Workers Launched` | min execution |
|---|---:|---:|
| `max_parallel_workers_per_gather = 0`, safe label | — | **313.951 ms** |
| `= 2`, `PARALLEL SAFE` | 2 | **181.886 ms** |
| `= 2`, `PARALLEL RESTRICTED` | 2 | **291.673 ms** |

The safe label buys 132.1 ms (1.73×). The restricted label gives back **109.8 ms of it — 83% — while `EXPLAIN` still reports `Workers Launched: 2`.** The workers *are* launched, they *do* scan in parallel, and then every expensive call happens in one process. Nothing in the plan output distinguishes the 181 ms shape from the 291 ms shape except the placement of an `Output:` line that `EXPLAIN` only prints under `VERBOSE`.

**The label census**, for scale: `SELECT proparallel, count(*) FROM pg_proc GROUP BY 1` on a stock cluster gives **3,028 safe, 186 restricted, 86 unsafe**. Every user-defined function is unsafe unless marked, which is the default that makes the last number matter: 86 built-ins plus everything anyone has ever written and not labelled.

---

## §2 — Choosing a worker count: a `log₃` ladder that never looks at the CPU

### §2.1 The formula

`compute_parallel_worker` (`allpaths.c` **L4225**, 16.15 L4210) is called from four places: `create_plain_partial_paths` L801, `create_partial_bitmap_paths` L4199, `costsize.c` L737 (parallel index scans) and `planner.c` L6936 (parallel index builds). Its body is 70 lines and contains **no reference to the number of CPUs, the load average, or `max_parallel_workers`**. In order:

1. If the relation has a `parallel_workers` reloption (`rel->rel_parallel_workers != -1`), use it verbatim and skip everything else.
2. Otherwise, for a `RELOPT_BASEREL`, **return 0** if `heap_pages < min_parallel_table_scan_size` or `index_pages < min_parallel_index_scan_size`. Inheritance children are exempt — they get a partial path even when individually too small.
3. Otherwise start at one worker and triple a threshold until the relation stops being three times bigger:

```c
heap_parallel_threshold = Max(min_parallel_table_scan_size, 1);
while (heap_pages >= (BlockNumber) (heap_parallel_threshold * 3))
{
    heap_parallel_workers++;
    heap_parallel_threshold *= 3;
    if (heap_parallel_threshold > INT_MAX / 3)
        break;      /* avoid overflow */
}
```

4. If both a heap and an index page count were supplied, take the **minimum** of the two ladders.
5. Cap by the caller's `max_workers`.

With the default `min_parallel_table_scan_size` of 8 MB (1,024 blocks) that gives the boundaries 1,024 / 3,072 / 9,216 / 27,648 / 82,944 blocks.

### §2.2 The ladder, measured

Five tables of `(int, int)` built to land on exact page counts, `max_parallel_workers_per_gather = 8`:

| table | `relpages` | predicted | `Workers Planned` |
|---|---:|---:|---:|
| `pg34a` | 1,000 | 0 | **0** |
| `pg34b` | 1,500 | 1 | **1** |
| `pg34c` | 3,500 | 2 | **2** |
| `pg34d` | 10,000 | 3 | **3** |
| `pg34e` | 28,000 | 4 | **4** |

Driving the same formula from the other side — one table of 28,000 pages, sweeping the GUC — closes it again:

| `min_parallel_table_scan_size` | blocks | 28000 / T | predicted | measured |
|---|---:|---:|---:|---:|
| 8 MB | 1,024 | 27.34 | 1+3 | **4** |
| 16 MB | 2,048 | 13.67 | 1+2 | **3** |
| 32 MB | 4,096 | 6.84 | 1+1 | **2** |
| 64 MB | 8,192 | 3.42 | 1+1 | **2** |
| 128 MB | 16,384 | 1.71 | 1+0 | **1** |
| 256 MB | 32,768 | 0.85 | 0 | **0** |

And the `>=` in the loop condition is exact to one block. The 1→2 transition needs `28000 >= 3T`, i.e. `T <= 9333.33` blocks:

| `T` | blocks | `Workers Planned` |
|---|---:|---:|
| 74,664 kB | 9,333 | **2** |
| 74,672 kB | 9,334 | **1** |

### §2.3 Planned is a plan property; launched is a runtime one

`Workers Planned` is baked into the `Gather` node at plan time. `Workers Launched` is whatever `LaunchParallelWorkers` (`parallel.c` L576) actually got from the postmaster, bounded by the cluster-wide `max_parallel_workers` pool. On `pg34e`, four planned:

| `max_parallel_workers` | `Workers Planned` | `Workers Launched` |
|---:|---:|---:|
| 8 | 4 | **4** |
| 4 | 4 | **4** |
| 2 | 4 | **2** |
| 1 | 4 | **1** |
| 0 | 4 | **0** |

The plan does not change, the node is not replaced, and no warning is emitted. `ExecGather` L210–L212 handles the degenerate case by flipping one boolean:

```c
/* Run plan locally if no workers or enabled and not single-copy. */
node->need_to_scan_locally = (node->nreaders == 0)
    || (!gather->single_copy && parallel_leader_participation);
```

With zero workers the leader runs the `Parallel Seq Scan` subtree itself and the plan is correct but serial — which is also exactly what the plan does on a machine whose worker pool is exhausted by other sessions. **A plan that says `Workers Planned: 4` is a statement about page counts, not about anything that will happen.**

---

## §3 — Launch: two DSM key namespaces, and 13 of 42 node types

### §3.1 Two layers, two key spaces

Parallel query is built on a general facility (`access/transam/parallel.c`) that knows nothing about executors, plus an executor-specific layer (`executor/execParallel.c`) that uses it. Each owns its own `shm_toc` key namespace, and the numbering keeps them apart on sight:

| layer | key range | count | what they carry |
|---|---|---:|---|
| `parallel.c` | `0xFFFFFFFFFFFF0001`–`…000F` | **15** | fixed state, error queue, loaded libraries, GUCs, combo CIDs, transaction snapshot, active snapshot, transaction state, entrypoint, session DSM, pending syncs, reindex state, relmapper state, uncommitted enums, client conn info |
| `execParallel.c` | `0xE000000000000001`–`…000A` | **10** | executor fixed, `PlannedStmt`, `ParamListInfo`, buffer usage, **tuple queue**, instrumentation, DSA, query text, JIT instrumentation, WAL usage |

`ParallelWorkerMain` (`parallel.c` **L1288**) is the worker's whole life: attach to the segment, attach the error queue *first* so that any later failure is reportable, restore timestamps, library state, GUCs, transaction state, combo CIDs, the session DSM, both snapshots, user id and security context, temp-namespace state, pending syncs, reindex state and the relmapper, then look up its entrypoint and call it. `README.parallel` states the design constraint behind all of it in one sentence: there is no general mechanism for making every global variable in a worker match the leader, so "we take a more pragmatic approach" and copy the specific state that known-parallel-safe code depends on. The 15 keys *are* that list. Anything not on it is why a function is labelled restricted.

### §3.2 The executor's parallel contract is opt-in, and most nodes opt out

Lesson 32 established that `ExecInitNode` (`execProcnode.c` L142) is a flat switch with **exactly 42 `case T_*` arms** — re-counted independently this run, still 42. The parallel-aware switches in `execParallel.c` are much shorter:

| function | L | arms | node types |
|---|---:|---:|---|
| `ExecParallelEstimate` | 231 | **13** | SeqScan, IndexScan, IndexOnlyScan, ForeignScan, Append, CustomScan, BitmapHeapScan, HashJoin, Hash, Sort, IncrementalSort, Agg, Memoize |
| `ExecParallelInitializeDSM` | 440 | **13** | the same thirteen |
| `ExecParallelReInitializeDSM` | 948 | **12** | the same, **minus `AggState`** |
| `ExecParallelInitializeWorker` | 1304 | **13** | the same thirteen |
| `ExecParallelRetrieveInstrumentation` | 1017 | **5** | Sort, IncrementalSort, Hash, Agg, Memoize |

**Thirteen of forty-two.** Everything else — every other scan, every other join, `Limit`, `LockRows`, `ModifyTable`, `WindowAgg`, `SetOp`, `Unique`, `Material`, the whole of `execExpr*` — participates in a parallel plan only by being placed *above* a `Gather` or by being replicated whole in each worker with no shared state. The five-arm instrumentation switch is the clearest statement of the asymmetry: of the thirteen nodes that can hold shared state, only five have any worker-side counters worth shipping back to the leader for `EXPLAIN`.

`ExecInitParallelPlan` (**L589**) is where a `Gather` first pays: it serialises the `PlannedStmt` (via `ExecSerializePlan`, L147, which strips the plan down and forces `CURSOR_OPT_PARALLEL_OK`), estimates every participant's DSM need, creates the segment, and calls `ExecParallelSetupTupleQueues` (**L537**). That function is where the number in §4 comes from.

```mermaid
flowchart TB
  subgraph PLAN["Plan time &mdash; one char and one int decided here"]
    direction TB
    G1["planner.c L358: six cheap tests"] --> G2{"all six pass?"}
    G2 -- no --> GU["L372: maxParallelHazard := UNSAFE<br/>(tree never scanned)"]
    G2 -- yes --> GW["L366: max_parallel_hazard(parse)<br/>walker, 8 IsA arms + func_parallel()"]
    GW --> GR{"rowMarks != NULL?<br/>clauses.c L936"}
    GR -- yes --> GU
    GR -- no --> GH["maxParallelHazard := SAFE or RESTRICTED"]
    GH --> CW["allpaths.c L4225: compute_parallel_worker<br/>workers = 1 + floor(log3(pages / min_parallel_table_scan_size))"]
    CW --> GN["Gather node carries num_workers"]
  end
  subgraph RUN["Run time &mdash; first ExecProcNode on the Gather"]
    direction TB
    R1["ExecGather L142: !initialized"] --> R2["ExecInitParallelPlan L589<br/>serialise PlannedStmt, size the DSM"]
    R2 --> R3["parallel.c: 15 infrastructure keys<br/>GUCs, snapshots, combo CIDs, &hellip;"]
    R2 --> R4["execParallel.c: 10 executor keys<br/>incl. PARALLEL_KEY_TUPLE_QUEUE"]
    R4 --> R5["ExecParallelSetupTupleQueues L537<br/>nworkers x 65536 bytes"]
    R3 --> R6["LaunchParallelWorkers L576<br/>nworkers_launched &le; num_workers"]
    R5 --> R6
    R6 --> R7["need_to_scan_locally L211<br/>= (nreaders == 0) || (!single_copy &amp;&amp; leader_participation)"]
  end
  GN ==> R1
```

---

## §4 — The tuple queue: 210 lines of executor code over a 64 kB ring

### §4.1 `tqueue.c` is almost nothing, and that is the point

`executor/tqueue.c` is **210 lines** and contains one struct of one member:

```c
struct TupleQueueReader
{
    shm_mq_handle *queue;       /* shm_mq to receive from */
};
```

plus a `DestReceiver` whose `receiveSlot` is five useful lines (**L54–L76**):

```c
tuple = ExecFetchSlotMinimalTuple(slot, &should_free);
result = shm_mq_send(tqueue->queue, tuple->t_len, tuple, false, false);
```

That is the entire worker-side of parallel query's data path. A worker runs an ordinary, complete executor over its slice of the plan and ships each tuple to an ordinary `DestReceiver`, exactly as a serial backend ships tuples to the client — `CreateTupleQueueDestReceiver` L119 sets `mydest = DestTupleQueue` and nothing else about the worker's executor is parallel-aware. **The tuple format on the wire is `MinimalTuple`**, which is why `ExecInitGather` L121 gives the funnel slot `TTSOpsMinimalTuple` (lesson 32's slot-type table: the minimal slot owns a minimal tuple and no heap tuple).

The read side, `TupleQueueReaderNext` (**L176–L210**), is equally thin, and its last three lines are the interesting ones:

```c
/*
 * Return a pointer to the queue memory directly (which had better be
 * sufficiently aligned).
 */
tuple = (MinimalTuple) data;
Assert(tuple->t_len == nbytes);
return tuple;
```

**No copy.** The leader reads the tuple *in place in shared memory*, and `gather_getnext` L279–L282 stores it with `shouldFree = false`. A tuple produced by a worker is written into the ring once and read from the ring once; it is never copied into the leader's memory at all unless a projection above the `Gather` demands it.

### §4.2 The ring

`shm_mq` (`storage/ipc/shm_mq.c`) is a single-producer single-consumer byte ring with a nine-member header:

```c
struct shm_mq
{
    slock_t          mq_mutex;
    PGPROC          *mq_receiver;
    PGPROC          *mq_sender;
    pg_atomic_uint64 mq_bytes_read;
    pg_atomic_uint64 mq_bytes_written;
    Size             mq_ring_size;
    bool             mq_detached;
    uint8            mq_ring_offset;
    char             mq_ring[FLEXIBLE_ARRAY_MEMBER];
};
```

The two `uint64` atomics are monotonically increasing *totals*, never wrapped; the ring offset is `bytes % ring_size` and the occupancy is `written - read`. The spinlock guards only attach/detach and the two `PGPROC` pointers — the data path touches no lock, just the two atomics and a pair of barriers (`pg_memory_barrier()` before the `memcpy` in `shm_mq_send_bytes` L1046, paired with the one in `shm_mq_inc_bytes_read` L1271).

**Each worker gets its own 64 kB ring.** `PARALLEL_TUPLE_QUEUE_SIZE` is `65536`, hard-coded at `execParallel.c` **L70**, and `ExecParallelSetupTupleQueues` allocates `nworkers × 65536` bytes in one DSM chunk (L558, L569–L570). There is **no GUC**. A four-worker `Gather` therefore has exactly 256 kB of tuple buffer, whatever `work_mem` says.

### §4.3 The quarter-ring rule, and the one caller that wants it

The interesting mechanism is what the sender does *not* do. `shm_mq_send_bytes` L1062 ends each `memcpy` with:

```c
mqh->mqh_send_pending += MAXALIGN(sendnow);
```

`mqh_send_pending` is a **backend-local** counter in the handle, not in shared memory. The shared `mq_bytes_written` is not advanced and the receiver's latch is not set. The publish happens at `shm_mq_sendv` **L539**:

```c
if (force_flush || mqh->mqh_send_pending > (mq->mq_ring_size >> 2))
```

— that is, when a caller demands it, or when **16,384 bytes** have accumulated. The receiver batches symmetrically: `shm_mq_receive` L626 holds its consumed count locally until `mqh_consume_pending > mq->mq_ring_size / 4`. `shm_mq_detach` L847–L850 flushes whatever remains.

The whole backend contains **three** callers of `shm_mq_send`/`shm_mq_sendv`, and the division is clean:

| caller | `nowait` | `force_flush` |
|---|---|---|
| `executor/tqueue.c` L63 (tuple queue) | `false` | **`false`** |
| `replication/logical/applyparallelworker.c` L1192 | `true` | `true` |
| `libpq/pqmq.c` L164 (worker error/notice messages) | `true` | `true` |

**The tuple queue is the only user in PostgreSQL that deliberately does not flush.** An error message from a worker is published immediately; a tuple waits for 16 kB of company. That is the right trade for throughput and it is the reason the per-tuple cost in §4.4 is as low as it is — but it also means a worker can be holding up to a quarter of its ring of finished tuples that the leader cannot see, and the only events that release them are a 16 kB fill, a full ring, or detach.

```mermaid
flowchart LR
  subgraph W["Worker backend"]
    direction TB
    WE["complete executor over<br/>its slice of the plan"] --> WD["DestTupleQueue<br/>tqueueReceiveSlot L54"]
    WD --> WM["ExecFetchSlotMinimalTuple"]
    WM --> WS["shm_mq_send(nowait=false,<br/>force_flush=false)"]
    WS --> WP[["mqh_send_pending<br/>BACKEND-LOCAL byte count"]]
  end
  subgraph R["DSM: one 65536-byte ring per worker"]
    direction TB
    RA(["mq_bytes_written<br/>atomic uint64, never wrapped"])
    RB["mq_ring[]<br/>offset = bytes % 65536"]
    RC(["mq_bytes_read<br/>atomic uint64, never wrapped"])
    RA --- RB --- RC
  end
  subgraph L["Leader backend"]
    direction TB
    LR["TupleQueueReaderNext L176"] --> LZ{{"tuple = (MinimalTuple) data<br/>ZERO COPY: points into mq_ring"}}
    LZ --> LS["ExecStoreMinimalTuple(&hellip;, shouldFree = false)<br/>into funnel_slot (TTSOpsMinimalTuple)"]
  end
  WP == "flush only when pending &gt; 65536 &gt;&gt; 2 = 16384 B,<br/>or ring full, or detach (L847)" ==> RA
  RB == "read in place" ==> LR
  LS -. "consume count held locally until<br/>&gt; ring_size / 4 (L626)" .-> RC
```

### §4.4 What a tuple costs to cross the funnel

Design: hold the scan constant and vary only how many tuples cross the queue. One 3,500-page table, 791,000 rows, `k = id % 1000` uniform; the predicate `k < X` reads every page and evaluates every row regardless of `X`, so the only thing that changes is the number of rows returned. Eleven selectivity points from 0 to 791,000 rows, each with `max_parallel_workers_per_gather` at 0 and at 2, `parallel_setup_cost` and `parallel_tuple_cost` zeroed so the planner keeps choosing parallel, 7 reps, minimum of `EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF)`'s server-side `Execution Time`. Plan shape checked before timing (lesson 32's process win): all 42 parallel runs reported `Workers Launched: 2`, all 42 serial runs contained no `Gather`.

| rows returned | serial (ms) | parallel, 2 workers (ms) |
|---:|---:|---:|
| 0 | 22.519 | 15.447 |
| 7,910 | 22.589 | 15.661 |
| 19,775 | 22.566 | 16.582 |
| 39,550 | 23.006 | 16.479 |
| 79,100 | 23.085 | 18.411 |
| 158,200 | 23.633 | 20.810 |
| 237,300 | 25.958 | 26.779 |
| 316,400 | 26.452 | 28.937 |
| 395,500 | 26.948 | 29.386 |
| 553,700 | 28.249 | 33.178 |
| 791,000 | 30.187 | 39.776 |

Least-squares over all eleven points:

| arm | intercept | slope | R² |
|---|---:|---:|---:|
| serial | 22.601 ms | **10.23 ns/row** | 0.9706 |
| parallel, 2 workers | 16.283 ms | **31.69 ns/row** | 0.9680 |

So **the funnel costs 21.45 ns per tuple** on top of what returning a tuple costs anyway, and the parallel plan's head start on a 3,500-page scan is **6.318 ms**. Dividing gives a fitted break-even of 294,000 rows — but the raw minima cross earlier than that, and the honest statement is the bracket rather than the extrapolation. A denser sweep, 11 reps:

| rows | serial min | parallel min | delta |
|---:|---:|---:|---:|
| 126,560 | 23.251 | 19.603 | −3.648 |
| 142,380 | 23.465 | 18.719 | −4.746 |
| 158,200 | 24.018 | 19.337 | −4.681 |
| 174,020 | 24.014 | 20.302 | −3.712 |
| 189,840 | 24.124 | 21.356 | −2.768 |
| 205,660 | 24.151 | 22.199 | −1.952 |

The advantage is monotonically eroding from 142,380 rows onward, is still 1.95 ms at 205,660, and has become a 0.82 ms *penalty* by 237,300. **The crossover is between 205,660 and 237,300 rows — 26–30% of this table.** The regression's 294,000 is an over-estimate because both series bend upward above ~200,000 rows and the fit is dominated by the low end; that discrepancy is stated rather than averaged away. Two more honest qualifications: this box has **2 vCPUs**, so two workers plus a participating leader are three processes on two cores, and `parallel_tuple_cost` was set to 0 — at its default of 0.1 the planner would itself have refused the parallel plan near the top of this range, which is precisely the number it exists to model.

### §4.5 Buffer accounting across the queue

`PARALLEL_KEY_BUFFER_USAGE` exists so that `EXPLAIN (ANALYZE, BUFFERS)` can report the whole query rather than the leader's share. Same table, same statement:

```
 Aggregate (actual rows=1 loops=1)                        Finalize Aggregate (actual rows=1 loops=1)
   Buffers: shared hit=3500                                 Buffers: shared hit=3500
   ->  Seq Scan on pg34c (actual rows=791000 loops=1)        ->  Gather (actual rows=3 loops=1)
         Buffers: shared hit=3500                                 Workers Launched: 2
                                                                  Buffers: shared hit=3500
                                                                  ->  Partial Aggregate (actual rows=1 loops=3)
                                                                        ->  Parallel Seq Scan (actual rows=263667 loops=3)
```

3,500 both times, exactly `relpages`. Two details in the right-hand plan matter when reading any parallel plan:

- **`loops=3` counts the leader.** Two workers plus a participating leader.
- **`actual rows=263667` is the per-loop *average*, not a total.** 791,000 / 3 = 263,666.67. The true row count is `actual rows × loops`, and `Gather (actual rows=3)` is the literal number of partial-aggregate results that crossed the queue.

---

## §5 — Draining it: `Gather`'s round-robin and `Gather Merge`'s heap

### §5.1 `Gather` prefers a worker tuple to its own work

`gather_getnext` (**L264–L304**) is a single loop whose order is deliberate:

```c
while (gatherstate->nreaders > 0 || gatherstate->need_to_scan_locally)
{
    if (gatherstate->nreaders > 0)
    {
        tup = gather_readnext(gatherstate);
        if (HeapTupleIsValid(tup)) { ExecStoreMinimalTuple(...); return fslot; }
    }
    if (gatherstate->need_to_scan_locally)
    {
        estate->es_query_dsa = gatherstate->pei ? gatherstate->pei->area : NULL;
        outerTupleSlot = ExecProcNode(outerPlan);
        estate->es_query_dsa = NULL;
        if (!TupIsNull(outerTupleSlot)) return outerTupleSlot;
        gatherstate->need_to_scan_locally = false;
    }
}
```

Three things are decided here. **The leader drains queues before it does any work of its own** — it only touches the local plan when every reader came back empty. **`need_to_scan_locally` is one-way**: once the leader's own copy of the subtree is exhausted it is never re-entered, and from then on the node is pure drain. And **`es_query_dsa` is installed only across the local `ExecProcNode` call** and nulled immediately after, because the leader is also an ordinary backend between tuples.

### §5.2 `gather_readnext` is sticky, not fair

`gather_readnext` (**L312–L391**) calls `TupleQueueReaderNext(reader, /* nowait */ true, &readerdone)` and:

- On `readerdone`, **`memmove`s the reader array down** over the finished entry and decrements `nreaders`; when the last one goes it calls `ExecShutdownGatherWorkers` and returns NULL. The array is compacted, so `nextreader` is an index into a shrinking set.
- On a tuple, **returns immediately without advancing `nextreader`**. The comment says why: "We used to advance the nextreader pointer after every tuple, but it turns out to be much more efficient to keep reading from the same queue until that would require blocking." Round-robin happens only on an *empty* queue.
- When `nvisited` reaches `nreaders` — every surviving queue empty — it either returns NULL so the caller can produce a local tuple, or, if the local plan is finished, blocks in `WaitLatch(MyLatch, WL_LATCH_SET | WL_EXIT_ON_PM_DEATH, 0, WAIT_EVENT_EXECUTE_GATHER)`.

That wait event is the externally visible signature of a leader starved by its workers: `pg_stat_activity.wait_event = 'ExecuteGather'`.

### §5.3 `Gather Merge` buys ordering with a heap and ten slots

`nodeGatherMerge.c` solves a different problem — preserving each worker's sort order — and pays for it in three ways `Gather` does not:

| | `Gather` | `Gather Merge` |
|---|---|---|
| per-source state | one `funnel_slot`, shared | `gm_slots[0..n]`, **one slot per source, index 0 the leader** (L390–L394) |
| selection | sticky round-robin, first non-empty wins | `binaryheap` of `nreaders + 1` entries, allocated L431 |
| lookahead | none | `MAX_TUPLE_STORE` = **10** tuples buffered per worker (L36) |
| startup | returns the first tuple available | **must have one tuple from every source** before the heap is valid |

`gather_merge_init` (L444–L518) shows the startup cost directly: it first tries every reader with `nowait = true`, then — if any source produced nothing — sets `nowait = false` (L511) and goes round again, *blocking*. A `Gather Merge` cannot emit its first tuple until its slowest worker has produced one, because the heap's invariant requires a candidate from each. `gather_merge_getnext` (L548–L590) then does the ordinary heap dance: take the first, refill that source, `binaryheap_replace_first` if it refilled or `binaryheap_remove_first` if it is exhausted.

```mermaid
flowchart TB
  subgraph GA["Gather &mdash; nodeGather.c"]
    direction TB
    GA1["gather_getnext L264"] --> GA2{"nreaders &gt; 0?"}
    GA2 -- yes --> GA3["gather_readnext L312<br/>nowait = true, STICKY reader"]
    GA3 --> GA4{"tuple?"}
    GA4 -- yes --> GA5(["return funnel_slot<br/>one shared TTSOpsMinimalTuple slot"])
    GA4 -- "no, nvisited &lt; nreaders" --> GA3
    GA4 -- "no, all queues empty" --> GA6{"need_to_scan_locally?"}
    GA2 -- no --> GA6
    GA6 -- yes --> GA7["ExecProcNode(outerPlan)<br/>leader runs its own copy"]
    GA7 -- "NULL" --> GA8["need_to_scan_locally := false<br/>ONE-WAY"]
    GA6 -- no --> GA9["WaitLatch<br/>WAIT_EVENT_EXECUTE_GATHER"]
  end
  subgraph GM["Gather Merge &mdash; nodeGatherMerge.c"]
    direction TB
    GM1["gather_merge_init L444"] --> GM2["pass 1: every reader, nowait = true"]
    GM2 --> GM3{"any source empty?"}
    GM3 -- yes --> GM4["L511: nowait := false<br/>BLOCK until each source yields one"]
    GM3 -- no --> GM5
    GM4 --> GM5["binaryheap_build L517"]
    GM5 --> GM6["gather_merge_getnext L548<br/>binaryheap_first &rarr; refill that source"]
    GM6 --> GM7(["gm_slots[i]<br/>n+1 slots, index 0 = leader<br/>MAX_TUPLE_STORE = 10 buffered each"])
  end
  GA5 -. "no ordering guarantee" .-> OUT["parent node"]
  GM7 -. "merge order preserved" .-> OUT
```

---

## §6 — Parallel vacuum: one worker per index, and the heap is never shared

This section discharges the item assigned to lesson 34 by lesson 24, which read `vacuumparallel.c` only at its call sites.

### §6.1 It is a different facility that happens to share the plumbing

`commands/vacuumparallel.c` uses `parallel.c` directly and does **not** use `execParallel.c` at all — no `PlannedStmt`, no tuple queue, no `Gather`. It has its own six keys:

| key | contents |
|---|---|
| `PARALLEL_VACUUM_KEY_SHARED` | `PVShared`: reltuples, `estimated_count`, the active index counter |
| `PARALLEL_VACUUM_KEY_DEAD_ITEMS` | **the dead-TID array, shared read-only with every worker** |
| `PARALLEL_VACUUM_KEY_QUERY_TEXT` | for error context |
| `PARALLEL_VACUUM_KEY_BUFFER_USAGE` | per-worker buffer counters |
| `PARALLEL_VACUUM_KEY_WAL_USAGE` | per-worker WAL counters |
| `PARALLEL_VACUUM_KEY_INDEX_STATS` | `IndexBulkDeleteResult` per index, written by whoever processed it |

`parallel_vacuum_get_dead_items` (**L459–L462**) is three lines — it hands back `pvs->dead_items`, which is the DSM-resident array that `vacuumlazy.c` fills during the heap pass. That is the whole data-sharing story: the leader collects dead TIDs serially, then every worker reads the same array.

### §6.2 The unit of parallelism is an index, not a block

`parallel_vacuum_compute_workers` (**L517–L574**) never looks at the heap:

1. Return 0 if `!IsUnderPostmaster || max_parallel_maintenance_workers == 0`.
2. For each index, skip it unless **both** `amparallelvacuumoptions != VACUUM_OPTION_NO_PARALLEL` **and** `RelationGetNumberOfBlocks(indrel) >= min_parallel_index_scan_size`.
3. `nindexes_parallel = Max(bulkdel-eligible, cleanup-eligible)`.
4. **`nindexes_parallel--` — "The leader process takes one index"** (L557–L558).
5. Return 0 if that is `<= 0`; else `Min(nrequested, nindexes_parallel)`, capped by `max_parallel_maintenance_workers`.

So an index AM declares its own eligibility through one byte, `IndexAmRoutine.amparallelvacuumoptions`, whose three flags are defined in `include/commands/vacuum.h`:

| flag | L | value | meaning |
|---|---:|---:|---|
| `VACUUM_OPTION_NO_PARALLEL` | 41 | 0 | never |
| `VACUUM_OPTION_PARALLEL_BULKDEL` | 47 | `1<<0` | `ambulkdelete` is parallel-safe |
| `VACUUM_OPTION_PARALLEL_COND_CLEANUP` | 54 | `1<<1` | `amvacuumcleanup` is safe only when no bulkdelete ran |
| `VACUUM_OPTION_PARALLEL_CLEANUP` | 62 | `1<<2` | `amvacuumcleanup` is always safe |

with `VACUUM_OPTION_MAX_VALID_VALUE` at L65 as `(1<<3)-1`, and an `Assert` at `vacuumparallel.c` L340–L342 forbidding `CLEANUP` and `COND_CLEANUP` together.

### §6.3 Measured: the worker count is `(eligible indexes) − 1`, exactly

Five tables, 300,000 rows of five `int` columns each, carrying 1–5 single-column btree indexes of **825 blocks** apiece (well above the 64-block default threshold); 10% of rows deleted; `max_parallel_maintenance_workers = 8`; `VACUUM (PARALLEL 4, VERBOSE)`:

| table | eligible indexes | predicted workers | `VERBOSE` reported |
|---|---:|---:|---|
| `pg34v1` | 1 | 0 | *(no parallel line at all)* |
| `pg34v2` | 2 | 1 | `launched 1 parallel vacuum worker for index vacuuming (planned: 1)` |
| `pg34v3` | 3 | 2 | `launched 2 parallel vacuum workers … (planned: 2)` |
| `pg34v4` | 4 | 3 | `launched 3 parallel vacuum workers … (planned: 3)` |
| `pg34v5` | 5 | 4 | `launched 4 parallel vacuum workers … (planned: 4)` |

Both gates confirmed separately:

- **The size gate.** A table with two indexes where one is a partial index of **2 blocks**: one eligible index, `nindexes_parallel--` takes it to 0, and `VACUUM (PARALLEL 4, VERBOSE)` ran **entirely serially with no parallel line**. A small index does not merely fail to get a worker — it fails to *count*, and on a two-index table that removes parallelism altogether.
- **The maintenance cap.** `pg34v5` (5 indexes, 4 workers above) re-vacuumed with `max_parallel_maintenance_workers = 2` reported `launched 2 parallel vacuum workers (planned: 2)`, despite `PARALLEL 4` being requested.

**The consequence worth stating plainly: `VACUUM (PARALLEL n)` does nothing at all for a table with one index, however large the table.** The heap pass — the part that scans every page, prunes, freezes and sets visibility-map bits, which is usually the expensive half — is single-process in every PostgreSQL 16 configuration. The option name suggests otherwise and the `VERBOSE` output says "for index vacuuming" exactly once, in the line it only prints when it got workers.

---

## Hands-On

Everything below runs on a stock PostgreSQL 16 cluster. Nothing here needs `ALTER SYSTEM`; every GUC is set per session.

**1 — Build the page ladder and watch the formula.** The point is to see `Workers Planned` change at page counts you chose, with no reference to your CPU count:

```sql
CREATE TABLE pg34a (id int, k int);  -- repeat for b,c,d,e
INSERT INTO pg34a SELECT g, g%1000 FROM generate_series(1,226000) g;   -- 1000 pages
INSERT INTO pg34b SELECT g, g%1000 FROM generate_series(1,339000) g;   -- 1500
INSERT INTO pg34c SELECT g, g%1000 FROM generate_series(1,791000) g;   -- 3500
INSERT INTO pg34d SELECT g, g%1000 FROM generate_series(1,2260000) g;  -- 10000
INSERT INTO pg34e SELECT g, g%1000 FROM generate_series(1,6328000) g;  -- 28000
VACUUM ANALYZE pg34a;  -- and the rest, each as its OWN statement (trap (74))
SET max_parallel_workers_per_gather = 8;
EXPLAIN (COSTS OFF) SELECT count(*) FROM pg34e;
```

**What to look for:** 0/1/2/3/4 workers at 1000/1500/3500/10000/28000 `relpages`. Then hold one table fixed and sweep `min_parallel_table_scan_size` from `'16MB'` up instead, and watch the same ladder run backwards. Then find the boundary to one block: the 1→2 edge for a 28,000-page table is `74664kB` vs `74672kB`. **An 8 kB difference in a GUC changes the plan**, and that is the `>=` on `allpaths.c` L4225's loop condition, visible from SQL.

**2 — Separate planned from launched.** With `pg34e` planning 4 workers, sweep `max_parallel_workers` from 8 down to 0 and run `EXPLAIN (ANALYZE, TIMING OFF)`:

```sql
SET max_parallel_workers = 1;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF) SELECT count(*) FROM pg34e;
```

**What to look for:** `Workers Planned: 4` never changes; `Workers Launched` follows the pool. At 0 the plan still contains `Gather` and `Parallel Seq Scan` and is executed entirely by the leader via `need_to_scan_locally`. No warning, no notice, no `pg_stat_*` counter.

**3 — Make the three labels visible, and then make them cost something.** Note that the SQL-function version of this experiment is a trap:

```sql
CREATE FUNCTION f_unsafe(int) RETURNS int AS 'SELECT $1'
  LANGUAGE sql PARALLEL UNSAFE IMMUTABLE;
EXPLAIN (COSTS OFF) SELECT count(*) FROM pg34e WHERE f_unsafe(k) < 5;
```

**What to look for:** the plan prints `Filter: (k < 5)` — the function was inlined and is *gone* — and yet there is no `Gather`. That is `planner.c` L366 having read the parse tree before inlining ran. Now repeat with PL/pgSQL (never inlined) and `EXPLAIN VERBOSE`:

```sql
CREATE FUNCTION p_restricted(x int) RETURNS int AS $$ BEGIN RETURN x; END $$
  LANGUAGE plpgsql PARALLEL RESTRICTED IMMUTABLE;
EXPLAIN (COSTS OFF, VERBOSE) SELECT p_restricted(k) FROM pg34e WHERE k < 2;
```

**What to look for:** the worker's `Output: k` against the `Gather`'s `Output: p_restricted(k)`. Swap the label to `SAFE` and the function moves down onto the worker line. Then give the function a 200-iteration loop body and time both labels against `max_parallel_workers_per_gather = 0`: the safe label should recover most of the serial-to-parallel gap and the restricted one almost none of it, with `Workers Launched: 2` printed in both cases.

**4 — De-parallelise a big scan with a tiny `FOR UPDATE`.** This is the direct continuation of lesson 33:

```sql
SET max_parallel_workers_per_gather = 8;
EXPLAIN (COSTS OFF) SELECT count(*) FROM (SELECT id FROM pg34a FOR UPDATE) s,
                                         pg34e WHERE pg34e.id = s.id;
EXPLAIN (COSTS OFF) SELECT count(*) FROM (SELECT id FROM pg34a) s,
                                         pg34e WHERE pg34e.id = s.id;
```

**What to look for:** the first plan is wholly serial including the 28,000-page side; the second plans 4 workers. One `FOR UPDATE` on 1,000 pages, four workers removed from 28,000. The line responsible is `clauses.c` L936.

**5 — Measure what a tuple costs to cross the funnel.** Hold the scan constant, vary only the rows returned:

```sql
SET parallel_setup_cost = 0; SET parallel_tuple_cost = 0;
SET max_parallel_workers_per_gather = 2;   -- then 0
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF) SELECT * FROM pg34c WHERE k < 200;
```

**What to look for:** two straight lines with very different slopes — about 10 ns/row serial against 32 ns/row through a two-worker `Gather` on this hardware — and a crossover where the parallel plan becomes *slower*. **Check the plan before you time anything**: with `parallel_tuple_cost` at its default the planner will quietly stop choosing the parallel shape partway through your sweep, and `OFFSET (SELECT 0)` as a pipeline-depth trick does not work here — it de-parallelises the query entirely.

**6 — Watch parallel vacuum count indexes.** Build five tables with 1–5 indexes of a few hundred blocks each, delete 10% of each, then:

```sql
SET max_parallel_maintenance_workers = 8;
VACUUM (PARALLEL 4, VERBOSE) pg34v3;
```

**What to look for:** `launched N parallel vacuum workers for index vacuuming (planned: N)` with `N = eligible_indexes − 1`, and **no such line at all** for the one-index table. Then add a tiny partial index (`WHERE b < 300`, two blocks) to a two-index table and watch parallelism disappear, because an index below `min_parallel_index_scan_size` does not count toward the total the leader's `--` is applied to.

**7 — Read a parallel plan's row counts correctly.** On any parallel plan with `BUFFERS`, look for `loops=3` for two workers (the leader is a loop), `actual rows` as the **per-loop average** rather than a total (791,000 / 3 = 263,667), and the `Gather`'s own `actual rows` as the literal count of tuples that crossed the queue — 3 for a parallel aggregate, 791,000 for a parallel scan. The `Buffers: shared hit` figure equals `relpages` in both the serial and the parallel plan, which is `PARALLEL_KEY_BUFFER_USAGE` doing its job.

---

## Where This Breaks Down

- **The hazard is one `char`, computed once, with no location.** `PlannerGlobal.maxParallelHazard` cannot say *which* subquery made a statement unsafe. §1.3's join loses four workers on a 28,000-page relation because of a `FOR UPDATE` on a 1,000-page one, and the structure has nowhere to record that the big side was still eligible.
- **Unsafe is latched before inlining, and before most of planning.** A plan whose every trace of the offending function has been optimised away is still serial (§1.4), and the comment at `planner.c` L383–L386 confirms `parallelModeOK` cannot change afterwards. There is no diagnostic — no `NOTICE`, no `EXPLAIN` line — naming the construct responsible.
- **`RESTRICTED` in a `WHERE` clause costs the whole parallel plan, not just the clause.** The documentation says outright that the planner will not defer a restricted qual to above the `Gather`, even where that "could sometimes be efficient". Measured, a restricted label on an expensive function gave back 83% of the parallelism while still reporting workers launched.
- **The worker count is a function of pages and nothing else.** `compute_parallel_worker` reads no CPU count, no load, no memory pressure. On this 2-vCPU box a 28,000-page table plans four workers; with the leader participating that is five processes on two cores. The only feedback loop is the `max_parallel_workers` pool, applied after planning, invisibly.
- **The tuple queue is 64 kB per worker, there is no GUC, and the sender batches by a quarter of it.** `PARALLEL_TUPLE_QUEUE_SIZE` is a `#define`; a plan has exactly `nworkers × 65536` bytes of buffer whatever `work_mem` says. Up to 16,383 bytes of *completed* worker output can sit unpublished, released only by a fill, a full ring, or detach — a floor on first-row latency that nothing reports. A worker blocked on a full ring is indistinguishable in `pg_stat_activity` from one doing work, except by `wait_event = 'MessageQueueSend'`.
- **`Gather Merge` cannot start until its slowest worker produces a tuple.** `gather_merge_init` L511 drops to blocking mode when any source is empty, because the heap needs one candidate per source. A single slow worker therefore delays the *first* row, not just the last.
- **`EXPLAIN`'s row counts under a `Gather` are averages over loops that include the leader.** `actual rows=263667 loops=3` is not 263,667 rows. This is the single most common misreading of a parallel plan and the plan text gives no hint.
- **`VACUUM (PARALLEL n)` parallelises index vacuuming only, one worker per index, leader takes one.** A one-index table gets nothing; a two-index table where one index is small gets nothing. The heap pass is never parallel in 16.
- **Everything measured here is single-backend, primary-only, uncontended, on 2 vCPUs, with the working set inside 128 MB of `shared_buffers`, `work_mem` at its 4 MB default, `wal_level = replica`, `data_checksums` off.** The 21.45 ns/tuple funnel cost and the 205,660–237,300-row crossover are properties of *this* machine; the formulas and the arm counts are not.

---

## Further Study

- [15.4. Parallel Safety](https://www.postgresql.org/docs/16/parallel-safety.html) — the three labels, the always-restricted list (CTE scans, temp tables, foreign scans without `IsForeignScanParallelSafe`, nodes with an attached `InitPlan`, nodes referencing a correlated `SubPlan`), and the explicit statement that the planner will not defer a restricted qual.
- [15.1. How Parallel Query Works](https://www.postgresql.org/docs/16/how-parallel-query-works.html) and [15.2. When Can Parallel Query Be Used?](https://www.postgresql.org/docs/16/when-can-parallel-query-be-used.html) — the user-facing framing of what §1–§2 derive from source.
- [`access/transam/README.parallel`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/README.parallel) — the design document, byte-equal at both tags. Its *State Sharing* section is the argument that produced the 15 infrastructure keys; its *Coding Conventions* section is what a new parallel facility has to obey.

---

## Next Steps

1. **Read `heap_parallelscan_nextpage` and `ParallelBlockTableScanDesc`** in `access/heap/heapam.c`. §3.2 names the thirteen nodes with a DSM contract but not *how* `Parallel Seq Scan` divides blocks — the chunked allocation and its `phs_nallocated` atomic are the actual anti-skew mechanism and are unread.
2. **Measure the 16 kB publish threshold directly.** A query returning a handful of wide rows should show the leader waiting on `ExecuteGather` while a worker has already finished; sampling `pg_stat_activity.wait_event` from a second session during a deliberately narrow `LIMIT` query would show it without a debugger.
3. **Build the `Gather Merge` startup-latency measurement** that §5.3 only argues from code: two workers, one made slow by an expensive parallel-safe function on a subset of rows, timing first-row latency against plain `Gather`.
4. **Confirm whether a parallel worker writes its own WAL** using `pg_get_wal_records_info` (volume 2 trap (72)) around a parallel `CREATE INDEX` — `PARALLEL_KEY_WAL_USAGE` exists, so the answer is almost certainly yes, but this run did not measure it.
5. **Lesson 35 should name the three table-AM parallel callbacks** (`parallelscan_estimate`, `parallelscan_initialize`, `parallelscan_reinitialize`) as part of what a non-`heap` AM must supply, and say whether an AM can decline them.

---

## Sources

Code read this run, all at the pinned commit `c0534eb02de050ac1035ad7b3ad7c3f02980f153` (`REL_16_16`), each file blob-compared against `REL_16_15` as recorded in §0:

- [`src/backend/optimizer/plan/planner.c#L340-L400`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/plan/planner.c#L340-L400) — the six cheap tests and `max_parallel_hazard(parse)`
- [`src/backend/optimizer/util/clauses.c#L703-L960`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/util/clauses.c#L703-L960) — the four hazard functions and the eight walker arms
- [`src/backend/optimizer/path/allpaths.c#L4225-L4295`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/path/allpaths.c#L4225-L4295) — `compute_parallel_worker`
- [`src/backend/executor/execParallel.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execParallel.c) — the ten executor DSM keys, `PARALLEL_TUPLE_QUEUE_SIZE` (L70), and the five parallel switches
- [`src/backend/executor/tqueue.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/tqueue.c) — all 210 lines
- [`src/backend/executor/nodeGather.c#L121-L400`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeGather.c#L121-L400) — `ExecGather`, `gather_getnext`, `gather_readnext`
- [`src/backend/executor/nodeGatherMerge.c#L36-L590`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeGatherMerge.c#L36-L590) — `MAX_TUPLE_STORE`, `gather_merge_setup`, `gather_merge_init`, `gather_merge_getnext`
- [`src/backend/storage/ipc/shm_mq.c#L915-L1080`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/ipc/shm_mq.c#L915-L1080) — `shm_mq_send_bytes`, and the flush rule at L539 / L626
- [`src/backend/access/transam/parallel.c#L65-L79`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/parallel.c#L65-L79) — the fifteen infrastructure keys; `ParallelWorkerMain` at L1288
- [`src/backend/access/transam/README.parallel`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/transam/README.parallel) — Overview, Error Reporting, State Sharing, Transaction Integration, Coding Conventions
- [`src/backend/commands/vacuumparallel.c#L440-L580`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/commands/vacuumparallel.c#L440-L580) — `parallel_vacuum_get_dead_items`, `parallel_vacuum_bulkdel_all_indexes`, `parallel_vacuum_compute_workers`
- [`src/include/commands/vacuum.h#L41-L65`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/commands/vacuum.h#L41-L65) — the four `VACUUM_OPTION_*` values
- [`src/backend/executor/execProcnode.c#L142`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/execProcnode.c#L142) — `ExecInitNode`'s 42 arms, re-counted against lesson 32

Documentation read this run:

- [PostgreSQL 16: 15.4. Parallel Safety](https://www.postgresql.org/docs/16/parallel-safety.html)
- [PostgreSQL 16: 15.1. How Parallel Query Works](https://www.postgresql.org/docs/16/how-parallel-query-works.html)
- [PostgreSQL 16: 15.2. When Can Parallel Query Be Used?](https://www.postgresql.org/docs/16/when-can-parallel-query-be-used.html)
- [PostgreSQL wiki: Parallel Query](https://wiki.postgresql.org/wiki/Parallel_Query)

---

## Takeaways

- **Parallelism is decided by one `char` on `PlannerGlobal`, computed once, from the raw parse tree.** Six cheap tests gate even the scan; if any fails the hazard is set to `UNSAFE` having examined nothing. Because the scan runs before inlining, a parallel-unsafe function can disable parallelism for a plan that contains no trace of it.
- **`RESTRICTED` is not "a bit less parallel" — it decides which side of the queue an expression evaluates on**, and in a `WHERE` clause it removes the parallel plan outright. Measured, a restricted label on an expensive function returned 83% of the parallel speedup while `EXPLAIN` still printed `Workers Launched: 2`.
- **The worker count is `1 + floor(log₃(pages / min_parallel_table_scan_size))` and knows nothing about your machine.** Verified two ways and to one block at the boundary. `Workers Planned` is a page-count statement; `Workers Launched` is the only runtime fact, and the gap between them is reported nowhere else.
- **Thirteen of the executor's forty-two node types have a parallel DSM contract, and only five ship instrumentation back.** Everything else either sits above the `Gather` or is replicated whole with no shared state.
- **The data path is 210 lines of executor code over a 64 kB shared ring per worker, zero-copy on the read side.** The leader reads `MinimalTuple`s in place in shared memory, and the sender is the only `shm_mq` caller in PostgreSQL that chooses not to flush — a worker's error message is published immediately, a worker's tuple waits for 16 kB of company.
- **The funnel costs about 21 ns per tuple here, and that buys the whole parallel advantage back somewhere around a quarter of the table.** On a 3,500-page relation the parallel plan starts 6.3 ms ahead and is behind by 237,300 rows. `parallel_tuple_cost` exists to model exactly this and defaults to 0.1 for exactly this reason.
- **`VACUUM (PARALLEL n)` parallelises index vacuuming only, at one worker per eligible index minus one for the leader** — measured 0/1/2/3/4 for 1–5 indexes, exactly. A one-index table gets nothing, a small index does not even count, and the heap pass is single-process in every PostgreSQL 16 configuration.
