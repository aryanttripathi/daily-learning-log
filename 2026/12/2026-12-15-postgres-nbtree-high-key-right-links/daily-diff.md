<!--
entry-meta
date: 2026-12-15
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-15
slug: postgres-nbtree-high-key-right-links
-->

# Daily Diff — 2026-12-15

**2026-12-15 · Daily Diff Digest**

**Edition covered: 2026-12-14, 73 stories.** TRACK.md's coverage ledger ran gap-free through 2026-12-13 and recorded 12-14 as *not yet published at fire time* — probed directly by the previous run and returning `client_error`. It has since published. This run re-probed it and found it complete, which is the third time the playbook's "two failed fetches are not a death certificate" rule has paid.

**How it was found, and what did not serve.** `/archive/` listed `2026-12-14: 73` alongside 12-13 (54), 12-12 (48), 12-11 (64), 12-10 (73). The dated page `/2026-12-14/` returned `client_error`; the dated Markdown permalink `/2026-12-14.md` served the full edition. `/2026-12-15/` returned `client_error` and is recorded as **not yet published at fire time** — not as non-existent. The edition needed two fetches: the first returned 114,437 characters and covered stories 1–65, the second (`offset: 100000`) recovered the tail of 8. **65 + 8 = 73, which cross-checks against the archive's own count**, so the coverage is complete rather than assumed complete.

## The edition, point-wise

Seven themes carry the 73 stories. Topic phrases, not a per-story list.

- **GPU virtualization without the vendor licence, twice in one edition.** Open-IOV brings NVIDIA vGPU to KVM with stock drivers, and a separate project splits one RTX 3090 across four VMs; the tested result is near-passthrough CUDA throughput but roughly a third less OpenGL. A third entry, VRAMShare, does zero-copy VRAM sharing across *mismatched* NVIDIA and AMD cards. The common move is refusing the vendor's partitioning layer and rebuilding it at the driver or memory-mapping boundary.
- **Agents that audit other agents, because self-reports do not hold up.** Belay audits what actually changed on disk against what the agent said it did; Zeroshot adds an adversarial disproof step to a multi-harness review graph; Google argues external guardrails are required because unmonitored agents pass their own tests and fail independent checks; Nectere adds file reservations so parallel agents in one repo do not collide. The claim underneath all four is the same and it is empirical: the final report omits most of the actions.
- **Formal methods arriving as ordinary tooling.** TLA+ models of the Rails connection pool; Specular generating TLA+ specs from code to find concurrency bugs; Lean 4 proof checking run locally by agents with no external API; `ttsort`'s formally verified constant-time sorting networks; and Ocelot, a language that model-checks concurrent state machines and rejects race patterns at build time. Against that, an audit finding AI-produced Lean formalizations that diverge from the theorems they claim to state — the verification layer itself needing verification.
- **Query-engine internals.** DataFusion's partitioned top-k operator (the deep dive below); a store-forwarding stall at the CPU level explaining a DuckDB.NET list-write slowdown; DuckDB's argument that compatibility concerns keep engines on older Parquet encodings; and two entries arguing single-node DuckDB cannot deliver distributed execution, one of them reporting a 192-vCPU DuckDB instance beating serverless Athena on TPC-H at scale factor 1000.
- **Measurement that indicts the harness rather than the system.** A Postgres benchmark where the *Python client* was the bottleneck — idle-in-transaction time capped throughput and a Go harness did far better; a Buildkite incident where queued stale jobs saturated worker pools; and two network postmortems (Microsoft, FAA) where routine changes failed over into already-degraded paths. Nobody asked the network.
- **The economics of cheap patches.** Go reports rising change volume with falling merge acceptance; LLVM maintainers describe review cost rising faster than contribution value; Oxide's RFD 0801 argues the engineering artifact must stay primary under review. One entry finds the reviewer's prompt and model profile drive strictness more than who wrote the code.
- **The single highest-impact security result in the edition**, and it is not the deep dive: a study recovering **over 410,000 private keys** from billions of real signatures by exploiting weak ECDSA nonces. Alongside it, a Vite dev-server backdoor that memory-patches the server to hide an RPC endpoint and harvest AI developer credentials, and a survey finding scanners cannot separate malicious from benign MCP package capabilities.

## Deep dive: DataFusion's partitioned top-k operator

**Source followed:** the Apache DataFusion blog post of 2026-12-11, *TopK Per Partition*. **Disclosure:** the fetch returned a **stored copy retrieved 2026-12-14 06:16 UTC**, not a live read. Everything below is from that copy, and where the post is silent I say so rather than filling the gap.

### The query shape

"Top K rows per group" is written in SQL as a windowed rank filter:

```sql
SELECT ... FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY category ORDER BY revenue DESC) AS rn
  FROM sales
) WHERE rn <= 3;
```

### What the plan used to be

```text
ProjectionExec
└─ FilterExec            rn <= 3
   └─ BoundedWindowAggExec
      └─ SortExec        category ASC, revenue DESC
         └─ RepartitionExec  Hash([category], 16)
            └─ DataSourceExec
```

Three operators do work that is then thrown away. `SortExec` orders **the whole dataset**. `BoundedWindowAggExec` assigns `rn` to **every row**. `FilterExec` discards all but K per group. For 10M rows and K = 2, that is 10M rows sorted and numbered to keep a few thousand.

### What it is now

```text
ProjectionExec
└─ PartitionedTopKExec   fn=row_number, fetch=3, partition=[category],
│                        order=[revenue DESC], emit=[rn]
   └─ RepartitionExec     Hash([category], 16)
      └─ DataSourceExec
```

The sort, the window operator and the filter are **all gone**, and the input is no longer sorted at all. The new operator lives in `datafusion/physical-plan/src/sorts/partitioned_topk.rs`; the optimizer rule that recognises the pattern is in `datafusion/physical-optimizer/src/window_topn.rs`.

### The mechanism

`PartitionedTopKExec` keeps **one bounded heap of at most K rows per window partition** — a "books" heap and a "magazines" heap, not one heap for the stream. Per incoming row:

| State | Action |
|---|---|
| heap not full | keep the row |
| heap full, row beats the root | evict the root, insert the row (the post's example: `300` evicts `100`) |
| heap full, row below the root | discard (the post's example: `150` dropped against a root of `200`) |

On end of input each heap emits its survivors in descending order with `rn` = 1…K. The post never says "min-heap" in those words, but the eviction rule only works if the root is the *smallest retained* value, so it is one.

Two things follow that matter more than the operator itself:

1. **The ordering requirement moved from the data to the comparator.** The old plan satisfied `ORDER BY revenue DESC` by physically sorting; the new one satisfies it by comparing each row against a K-element frontier. This is the same trade a B-tree makes against a sorted file, and it is the reason today's lesson and this item sit well together: ordered output without an ordering pass is the whole business of an index.
2. **The memory bound is now a function of the *schema*, not the data.** O(K × P × row_size) with P the number of window partitions. That is a bound you can reason about before the query runs — but it is also the operator's failure mode, since P is data-dependent in exactly the way the old plan's O(N) was.

| | time | memory |
|---|---|---|
| sort + window + filter | O(N log N) | O(N × row_size) |
| `PartitionedTopKExec` | O(N log K) | O(K × P × row_size) |

### What it is worth, measured

H2O-modified window benchmark, 10M-row Parquet, `ROW_NUMBER()` for the two largest `v2` per group, median of five runs on an M4 Max:

| Window partitions | Disabled | Enabled | Speedup |
|---:|---:|---:|---:|
| 100 | 190.8 ms | 35.9 ms | 5.32× |
| 1,000 | 173.6 ms | 35.7 ms | 4.86× |
| 10,000 | 149.7 ms | 33.0 ms | 4.54× |
| 100,000 | 151.1 ms | 49.1 ms | 3.08× |

**Read the enabled column, not the speedup column.** The enabled timing is flat — 35.9 / 35.7 / 33.0 ms — across three orders of magnitude of partition count, and then jumps 49% at 100,000 partitions. That inflection is the O(K × P) memory term becoming real: 100,000 heaps of 2 rows is 200,000 retained rows, and the per-heap bookkeeping stops being free. The speedup column *falls* from 5.32× to 3.08× mostly because the baseline got **cheaper** (190.8 → 151.1 ms) as groups got smaller, not because the new operator got much worse.

### Where it does not apply

The rule fires only when the function is `ROW_NUMBER`, `RANK` or `DENSE_RANK`, the window has a `PARTITION BY`, and the filter compares the rank to an **integer literal**. A correlated bound, a parameter, or `NTILE` falls back to the old plan. It is **on by default in DataFusion 57**; in 55 and 56 it needs `datafusion.optimizer.enable_window_topn = true` and was off because it can be slower for some queries — which is the honest admission in the post, and the post does not say which queries.

**What the post does not do, and I am not going to supply it:** there is no threshold pushdown into the scan. The heap root is a perfectly good dynamic filter — once the books heap's root is 200 you could skip Parquet row groups whose `revenue` max is below 200 — and the post links its earlier dynamic-filter work only as background. No measured memory figures are given either, only the asymptotic ones. One internal inconsistency worth noting for anyone reading it: the introduction says "top two" while the worked example uses three rows and `fetch=3`.

## Sources

- [The Daily Diff — archive](https://tdd.cat/archive/) — edition dates with story counts; 2026-12-14 listed at 73.
- [The Daily Diff — 2026-12-14 edition (Markdown permalink)](https://tdd.cat/2026-12-14.md) — the edition itself, read in two fetches (stories 1–65, then the tail of 8).
- [TopK Per Partition — Apache DataFusion blog, 2026-12-11](https://datafusion.apache.org/blog/2026/12/11/topk-per-partition/) — the deep-dive source. Served as a stored copy retrieved 2026-12-14 06:16 UTC.
- [Breaking ECDSA with weak nonces at scale](https://arxiv.org/abs/2612.18307) — the 410,000-key recovery result, listed in the edition and not fetched this run.
- [Benchmarking the Python benchmark](https://richyen.com/postgres/2026/12/14/benchmarking_the_python_benchmark.html) — the client-side Postgres bottleneck, listed in the edition and not fetched this run.
- [Query engines limit Parquet compression — DuckDB](https://duckdb.org/2025/01/22/parquet-encodings) — listed in the edition and not fetched this run.

**Unspent, take or drop:** the ECDSA weak-nonce paper (highest absolute impact in the edition, zero overlap with the track) and the DuckDB `.NET` store-forwarding stall (a genuine CPU-level mechanism, and the right pairing for a lesson about cache and memory layout rather than one about page structure). The ParadeDB unified text+vector index, carried since 12-10 and passed over three times, is **dropped** as the previous run instructed.
