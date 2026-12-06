<!--
entry-meta
date: 2026-12-06
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-06
slug: postgres-vacuum-two-passes
-->

# Daily Diff — 2026-12-06

**2026-12-06 · Daily Diff Digest**

**Which edition this covers, and why.** `https://tdd.cat/2026-12-05/` returned a client error at fire time (09:00 IST) — consistent with the pattern this log has recorded for three weeks: the dated URL is not live at 09:00 IST and editions publish later in the day. The archive's newest listed edition is **2026-12-04 (68 stories)**, already covered by yesterday's digest, and the **2026-12-03 edition (58 stories)** was the single remaining gap in this log's coverage. So this digest takes **2026-12-03**. The 2026-12-05 edition is recorded as *not yet published at fire time* and remains uncovered.

Edition: [tdd.cat, 2026-12-03](https://tdd.cat/2026-12-03/) — 58 stories.

## The edition, point-wise

**Databases and storage engines** (the thread this log cares about most)

- **[Unifying text search and vectors in one Postgres index](https://www.paradedb.com/blog/filter-aware-vector-search)** (paradedb.com) — filters evaluated to a bitset *before* any vector work. The deep dive below.
- **[How PG Proxy handles four trillion queries a month](https://www.datadoghq.com/blog/open-source-pg-proxy/)** (datadoghq.com) — Datadog open-sourcing its Postgres proxy layer.
- **[Replacing managed Postgres with FoundationDB and object storage](https://www.pinecone.io/blog/postgres-to-foundationdb/)** (pinecone.io) — a vector database vendor moving its control plane off managed Postgres.
- **[Lakeserve: realtime SQL on Iceberg](https://github.com/contrastdata/lakeserve)** and **[OpenIVM: incremental view maintenance on DuckDB](https://github.com/openivm/openivm)** — two different attacks on "the warehouse is too slow for this query".
- **[Continuously stream Iceberg table row changes using Apache Beam](https://beam.apache.org/blog/iceberg-cdc-source/)** (beam.apache.org) — an Iceberg CDC source.
- **[Three settings and columnar indexing double Elasticsearch log ingestion](https://www.elastic.co/search-labs/blog/elasticsearch-log-ingestion-benchmark)** (elastic.co).

**Correctness, verification and testing** — an unusually strong cluster in this edition

- **[Building correct systems software without reading implementation code](https://brooker.co.za/blog/2026/11/30/correctness)** (brooker.co.za) — Marc Brooker on specification-level reasoning. The second Brooker post this log has left unspent.
- **[Rare event schedules expose common distributed system bugs](https://fzakaria.com/2026/11/03/why-does-shuffling-the-schedule-find-so-many-bugs)** (fzakaria.com) — why schedule shuffling finds so many concurrency bugs.
- **[Building a deterministic hypervisor enables reproducible simulation testing](https://testflows.com/blog/so-we-did-write-a-deterministic-hypervisor/)** (testflows.com), and **[Terminal-Bench 4.0.0 contains widespread scoring defects](https://epoch.ai/benchmarks/terminal-bench-4/review)** (epoch.ai) — a benchmark review that is itself a correctness story.
- **[Language models can identify logic bugs without bug oracles](https://www.anthropic.com/research/finding-logic-bugs)** (anthropic.com) — pointed, for a track that keeps complaining about missing counters.

**Systems and performance**

- **[Untouched Go slices consume physical memory under GOMEMLIMIT](https://peng.fyi/post/unused-virtual-memory-can-use-physical-memory/)** (peng.fyi) — the same accounting surprise as PostgreSQL's `rel_pages × 291` over-allocation: reserved is not free.
- **[Loop unrolling on GPUs costs registers and reduces occupancy](https://streamhpc.com/blog/2026-12-03/aoko-3-unrolling-and-inlining/)** (streamhpc.com), **[parallelized futex wakeups](https://arxiv.org/abs/2612.03917)** (arXiv), **[trigram-indexed grep for large codebases](https://github.com/microsoft/tgrep)** (github.com/microsoft), and **[self-hosted Durable Objects on clustered workerd](https://developers.cloudflare.com/changelog/post/2026-12-03-workerd-self-hosted-durable-objects/)** (cloudflare).

**Security** — **[arbitrary code execution via submodule configs in mcp-server-git](https://yusefsyed.github.io/writing/mcp-server-git-submodule-config/)**, **[honeytokens with refusal strings for containing rogue agents](https://www.anthropic.com/research/honeytokens)** and **[honeypots that exploit autonomous pentest agents without prompt injection](https://github.com/NebuSec/ArtexPot)** — the same idea from both sides — plus **[cross-referencing transcripts with network logs to verify agent actions](https://metr.org/notes/2026-12-01-takeaways-from-practicing-incident-investigation/)** (metr.org).

**Agents, inference and models** — roughly half the edition. The substantive ones: [minimalist harnesses beating prescriptive workflows](https://microsoft.github.io/FreeHand/), [harness choice changing cost and performance](https://fariszr.com/benchmarks/), [agentic search over event logs beating specialised memory systems](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory), [sub-one-bit entropy coding for fused CUDA inference](https://github.com/Sceeps/entrolut), [748B DeepSeek on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090), and [autoresearch loops that optimise benchmarks while breaking cryptographic soundness](https://chiefofautism.com/blog/autoresearch-loops/).

## Deep dive — ParadeDB's filter-aware vector search

**Why this one.** Of the four database items in the edition, this is the only one that is a claim about *index internals* rather than about deployment architecture, and it is a claim about a custom Postgres index — which makes it the natural companion to today's lesson on `ambulkdelete`.

### The mechanism

The post's central sentence is unambiguous about ordering, and the ordering is the whole idea:

> *Before doing any vector-related work, ParadeDB first evaluates the filter(s) into a bitset of matching document identifiers.*

That is only possible because the filterable fields and the vectors live in the **same** index. The post's example DDL puts them there explicitly:

```sql
CREATE INDEX ... USING paradedb (id, title, ("by"::pdb.literal), time, emb vector_cosine_ops);
```

Four scalar/text columns and a vector column in one index definition. The contrast the post draws with pgvector and friends is that there, *"filters are applied after vector candidates are found"* — so a highly selective predicate means the ANN search does a full round of work and then discards nearly all of it.

Underneath, the vector half is **cluster-based, in the SPANN and Quake lineage** rather than graph-based (HNSW). Clusters can be arranged into a hierarchy, so centroid comparison is itself indexed. Each cluster stores **quantized** vectors, and the quantization is two 1-bit layers: the first quantizes the residual from the cluster centroid, the second quantizes the error the first layer left behind.

The two design choices compose in a way graph indexes cannot easily match. In a cluster index, the candidate set is enumerated *as a list of identifiers you are about to score*, so a pre-computed bitset turns into a single cheap probe per candidate — the post: *"If a vector's identifier fails the filter, we skip its quantized vector."* In a graph index, skipping a node does not save you the traversal that found it, and filtering out neighbours can disconnect the search.

```mermaid
flowchart TB
  Q["SQL: text/field predicate + ORDER BY emb &lt;=&gt; query LIMIT k"]
  subgraph PRE["Step 1 &mdash; filter FIRST, before any vector work"]
    direction TB
    F1["evaluate the predicate(s) inside the same paradedb index"]
    F2["materialise a BITSET of matching document identifiers"]
    F1 --> F2
  end
  subgraph CL["Step 2 &mdash; cluster selection (SPANN / Quake lineage)"]
    direction TB
    C1["compare query vector against cluster centroids"]
    C2["optional hierarchy of clusters, so centroid comparison is itself indexed"]
    C3["pick the candidate clusters to open"]
    C1 --> C2 --> C3
  end
  subgraph SC["Step 3 &mdash; scan the chosen clusters"]
    direction TB
    S1{"candidate id in bitset ?"}
    S2["SKIP: cost is one bitset probe, no vector touched"]
    S3["score the QUANTIZED vector:<br/>layer 1 = 1 bit per dim on the centroid residual<br/>layer 2 = 1 bit per dim on layer 1's error"]
    S1 -->|"no"| S2
    S1 -->|"yes"| S3
  end
  R["Step 4 &mdash; rerank the survivors, return top k"]
  CONTRAST["pgvector / vectorchord / pg_vectorsearch:<br/>filter is applied AFTER candidates are found,<br/>so a selective filter throws away finished work"]
  Q --> PRE
  PRE --> CL
  CL --> SC
  SC --> R
  R -.->|"the claim this design makes: 0.01% text filter,<br/>90.32 QPS at 100% recall on 28M Hacker News rows"| CONTRAST
```

### The numbers, as reported

| Benchmark | ParadeDB | Comparison |
|---|---|---|
| Hacker News 28 M rows, 0.01% text filter | 90.32 QPS @ 100% recall | Turbopuffer 23.28 @ 99.1%; vectorchord 0.12 @ 99.2%; pg_vectorsearch 0.01 @ 78% |
| Text filters at 0.01% / 0.001% selectivity | 3.9× / 5.6× Turbopuffer throughput, 100% measured recall | — |
| Filter cost at 95% recall, 1% filter | — | vectorchord throughput ÷70; pg_vectorsearch ÷92 (estimated) |
| Unfiltered MS MARCO, 113 M vectors, top-10 | 1.7× Turbopuffer, 95.2% recall | Turbopuffer 94% recall |
| Index build, 113 M vectors | 145.4 min | vectorchord 554.1 min |

**Read these as the vendor's own benchmark, which is what they are.** The 0.12 and 0.01 QPS competitor figures are measuring a pathology, not a ranking — a 750× gap usually means the other system fell back to a different plan shape, and the post shows no competitor query plans. "100% measured recall" at a 0.01% filter describes a candidate set small enough to scan exhaustively, the easy end of the regime. And the post itself notes Turbopuffer's build time includes data loading, so 145 vs 554 minutes is not apples to apples. The *mechanism* is worth taking seriously; the multipliers are marketing until someone independent reproduces them.

### Where it touches today's lesson

The post never uses the phrase "index access method", and so does not say the one thing a Postgres person most wants confirmed. But `USING paradedb` is `CREATE INDEX` syntax, which means there is an entry in `pg_am` with an `amhandler`, which means — by the contract read in today's lesson — **this index must supply an `ambulkdelete`**. `index_bulk_delete` (`indexam.c` L741) does nothing but `CHECK_REL_PROCEDURE(ambulkdelete)` and dispatch; `vac_bulkdel_one_index` hands it `vac_tid_reaped` and a sorted array of heap TIDs; and `lazy_vacuum_heap_rel` will not run until that call returns.

So every design decision in the post has a VACUUM consequence the post does not discuss:

- **Quantized vectors in clusters still have to be found by heap TID.** `ambulkdelete` is called with a TID predicate, not with keys. A cluster-based index must therefore be able to locate and delete an entry given only its heap TID — which generally means a full physical scan of the index per round, exactly like `btvacuumscan`. The 145-minute build time hints at how much data that scan has to walk.
- **nbtree's rule — a cleanup lock on every leaf page, deletable entries or not — is not nbtree's choice.** It follows from TID recycling, as today's lesson established: an index scan may hold a pin on a page whose TIDs it has not yet visited in the heap. Any index AM that lets a scan hold references across a heap visit inherits the same obligation, and the obligation is what forces the heap's second pass to wait.

Which is the pairing worth carrying out of today: a post about making *reads* filter-aware, and a lesson about the price the *writer side* pays for every index that exists. ParadeDB's claim is that one index serving both text and vectors removes a whole class of wasted read work. Today's lesson measured what each additional index costs the other direction — one complete physical scan per VACUUM round, 1,378 buffer accesses for a 1,374-page btree, multiplied by the number of indexes and by `ceil(ndead / max_items)`. A single combined index is not just fewer plans to consider; it is one fewer `ambulkdelete` in every VACUUM for the life of the table.

## Unspent items

Carried forward and still unspent: two from 11-06, two from 11-18, five from 12-02 (brooker, kcsrk, unum/usearch, anthropic, zalando, dashbit), five from 12-04 (arXiv:2608.06043 window-function co-evaluation — closest to this track, reserved for lessons 31–32; databricks admission control; uber failover validation; radix63 bounded-buffer OOM; oldnewthing POSIX delete). From **this** edition: Brooker on correctness without reading code, the Datadog PG Proxy post, the Pinecone Postgres→FoundationDB migration, OpenIVM, and the Go `GOMEMLIMIT` physical-memory post.

**Coverage after this digest:** 2026-11-08 through 2026-12-04 inclusive, with no gaps. 2026-12-05 was not yet published at fire time.

## Sources

- [tdd.cat — 2026-12-03 edition (58 stories)](https://tdd.cat/2026-12-03/) — fetched this run; every story link above came from it.
- [tdd.cat archive](https://tdd.cat/archive/) — fetched this run to establish which editions exist.
- [ParadeDB — Filter-aware vector search](https://www.paradedb.com/blog/filter-aware-vector-search) — fetched this run; the deep-dive subject. All quotes and benchmark figures above are from this page.
- `src/backend/access/index/indexam.c` L741 and `src/backend/commands/vacuum.c` L2530, read this run at upstream `REL_16_15` `7d3e000c5961a544302072058a1184e9a588837b` — see today's lesson's **Sources** table for the permalinks and blob verification.
