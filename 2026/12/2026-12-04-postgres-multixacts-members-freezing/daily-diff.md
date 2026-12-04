<!--
entry-meta
date: 2026-12-04
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-04
slug: postgres-multixacts-members-freezing
-->

# Daily Diff — 2026-12-04

**2026-12-04 · Daily Diff Digest**

## There is no 2026-12-04 edition

**No edition for today exists to summarise.** What was actually tried this run, in order, with the result of each:

| step | URL | result |
|---|---|---|
| 1 | `https://tdd.cat/2026-12-04/` | `client_error` — nothing retrieved |
| 2 | `https://tdd.cat/2026-12-03/` | `client_error` — nothing retrieved |
| 3 | `https://tdd.cat/` (front page) | serves the **Wednesday, December 2, 2026** edition, masthead **65 Stories** |
| 4 | `https://tdd.cat/archive/` | newest listed is **2026-12-02 (65 stories)**; 157 editions in total |

Both the front page and the archive agree that 2026-12-02 is the latest published edition. That edition was already covered by the 2026-12-03 run, whose deep dive was [praveenperera's GPU TLA+ model checker](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) with a second look at [yusufaytas on PostgreSQL → Cassandra](https://yusufaytas.com/where-the-uncertainty-went). So the digest is not short of material because of a fetch failure; there is simply nothing new. **No items are invented below.**

Two observations worth keeping for tomorrow's run:

- This is the **second consecutive day** on which the dated URL for the current day returned `client_error`. The 2026-12-03 run also found `/2026-12-03/` failing and `/2026-12-02/` working. The pattern is consistent with the dated path only appearing some hours after the edition is assembled, and the front page lagging by up to a day.
- The archive is the cheapest arbiter and should stay the third step: it lists edition dates *with story counts*, so a single fetch tells you both what exists and whether you have covered it.

**Editions covered to date: 2026-11-08 through 2026-12-02 inclusive.** 2026-12-03 and 2026-12-04 remain uncovered because neither has published; the next run should retry **2026-12-03 first**, then 2026-12-04.

## Deep dive, from the most recent available edition

Rather than leave the day's digest with nothing technical in it, this is one of the **unspent items from the 2026-12-02 edition** — explicitly not today's news, and chosen because it is the one PostgreSQL item in that edition that the 2026-12-03 run did not open.

### Circleback: "Moving meeting search off Postgres and pgvector"

[circleback.ai/blog/moving-meeting-search-off-postgres-and-pgvector](https://circleback.ai/blog/moving-meeting-search-off-postgres-and-pgvector) — item 15 in the 2026-12-02 edition.

**The claim, as the headline reads it:** replacing Postgres + pgvector with an in-house Rust engine cut meeting search from tens of seconds to tens of milliseconds.

**What the post actually says.** The decisive sentence is this one:

> We had 1.7 TB of those and no vector index, so every search scanned the chunks of every meeting you could read.

**There was no vector index.** The post names no index type and no index parameters — not HNSW, not IVFFlat, no `m`/`ef_construction`/`lists`/`probes`. So the before-state is not "pgvector was too slow"; it is "a 1.7 TB sequential scan was too slow", which is true of any storage engine ever built. That distinction is the whole mechanism of the story and the headline does not carry it.

The numbers they report:

| metric | before (Postgres + pgvector) | after (Orion) |
|---|---|---|
| vector store | 1.7 TB, **no index** | not stated |
| closest-chunk lookup, large account | ~700 ms | under 100 ms (described as a preview) |
| slowest meeting searches | 20–40 s | "tens of milliseconds" |
| typical end-to-end search | not stated | most under 1 s |
| search cost | baseline | "about one tenth" — stated as an **expectation**, not a measurement |
| search volume | 3.5 M in October, 18× January; ~9 in 10 from agents | — |

What Orion is: a Rust search engine, index in blob storage (GCS or S3) with the searchable parts in memory and on local disk, one index section per meeting, meetings sharded so a query opens only the relevant shards, permissions enforced by the application passing the allowed-meeting list into each query, embeddings generated in-house, and jemalloc instead of the default Rust allocator.

```mermaid
flowchart TB
  subgraph BEFORE["before — one Postgres cluster"]
    direction TB
    Q1["search query"]
    E1["external embedding service<br/>(the single largest cost line)"]
    T1["one chunks table, 1.7 TB<br/>NO VECTOR INDEX"]
    S1["sequential scan over every<br/>chunk the user may read"]
    P1["permission filter in SQL"]
    B1["shared_buffers + OS page cache<br/>shared with the whole application"]
    Q1 --> E1 --> T1 --> S1 --> P1
    S1 -.->|"reads 1.7 TB through"| B1
  end
  subgraph AFTER["after — Orion, separate service"]
    direction TB
    Q2["search query + allowed-meeting list<br/>(permissions resolved by the app FIRST)"]
    SH["shard router:<br/>open only the shards holding<br/>those meetings"]
    IDX["per-meeting index sections<br/>in blob storage (GCS/S3)"]
    MEM["hot parts in RAM + local disk"]
    E2["embeddings generated in-process"]
    Q2 --> E2 --> SH --> IDX
    IDX --> MEM
  end
  BEFORE -.->|"the change that matters:<br/>permission predicate moved<br/>BEFORE the scan, not after"| AFTER
```

**The mechanism, stated plainly.** Pushing the permission predicate *ahead* of the index lookup is the real win, and it is independent of language and engine. In the old shape the set of readable meetings was a filter applied to rows the scan had already produced; in the new shape it is the input that decides which shards are opened at all. A per-meeting index section plus a sharded router turns an O(corpus) scan into O(meetings this user can see). You can build that in PostgreSQL — partition by meeting or tenant, or add an HNSW index and a partial-index-per-tenant scheme — and the post does not say why that was not tried.

**One claim worth scrutinising against this track.** The post says the scans *"pushed other app data out of memory, so the whole app slowed during searches."* For `shared_buffers` specifically, that should not happen the way it is described: PostgreSQL runs a sequential scan of any relation larger than `shared_buffers/4` through a `BAS_BULKREAD` ring buffer — a small reused set of buffers — precisely so that a big scan cannot evict the working set (lesson 09's buffer manager, `GetAccessStrategy`). The **OS page cache** has no such protection and would indeed be flattened by 1.7 TB of reads, and the index-scan paths pgvector actually uses are not plain sequential scans. So the symptom is plausible but the stated cause is imprecise, and this run did not verify it against their system — no `pg_buffercache` snapshot, no `EXPLAIN (ANALYZE, BUFFERS)`, nothing. Recorded as a hypothesis, not a correction.

**What the post does not quantify:** index build time, recall or any accuracy metric (it says searches returning nothing "have become rare" and that some searches previously missed meetings, with no number), the after-state storage footprint, or the cost claim as realised rather than expected. The before/after chart is referenced but its values are not in the text.

**Takeaway.** Read this as a sharding-and-permissions post, not a database-engine post. The honest one-line summary is: *an unindexed 1.7 TB similarity scan was replaced by a per-tenant sharded index, and the 200–400× improvement is what you would expect from adding any index plus pre-filtering, not evidence about pgvector's ceiling.*

## Also in the 2026-12-02 edition, uncovered

Listed for the record; none analysed this run.

- [Building correct systems software without reviewing implementation code](https://brooker.co.za/blog/2026/11/30/correctness.html) — Marc Brooker.
- [Coding agents effectively find concurrency bugs using formal proofs](https://kcsrk.info/ocaml/verification/llm/2026/12/02/vibeproving-for-bug-finding/)
- [Vector search scales beyond RAM across GPUs and SSDs](https://www.unum.cloud/blog/usearch-v3-for-cpus-gpus-ssds) — the obvious companion read to the Circleback item.
- [Language models can identify logic bugs without bug oracles](https://www.anthropic.com/research/finding-logic-bugs)
- [Stateless streaming connectors prevent event loss during platform outages](https://engineering.zalando.com/posts/2026/12/fabric-event-streams.html)
- [Verifying Erlang and Elixir programs using embedded Lean proofs](https://dashbit.co/blog/formally-verifying-erlang-elixir-programs-with-lean)

Still unspent from earlier editions, carried forward: two items from 2026-11-06 and two from 2026-11-18.

## Sources

- [https://tdd.cat/](https://tdd.cat/) — front page, fetched this run; serving the 2026-12-02 edition, 65 stories.
- [https://tdd.cat/archive/](https://tdd.cat/archive/) — fetched this run; newest listed edition 2026-12-02, 157 editions total.
- `https://tdd.cat/2026-12-04/` and `https://tdd.cat/2026-12-03/` — both attempted this run, both `client_error`, no content retrieved.
- [Circleback — Moving meeting search off Postgres and pgvector](https://circleback.ai/blog/moving-meeting-search-off-postgres-and-pgvector) — fetched and analysed this run.
- Headline links above were read out of the fetched front page of the 2026-12-02 edition.
