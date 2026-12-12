<!--
entry-meta
date: 2026-12-12
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-12
slug: postgres-crash-recovery-redo-loop-page-lsn
-->

# Daily Diff — 2026-12-12

**2026-12-12 · Daily Diff Digest**

Covering the **2026-12-11 edition, 64 stories** — `/archive/` lists it as the latest at exactly 64, and 64 entries were listed, so the edition is complete rather than truncated. **The 2026-12-12 edition was not yet published at fire time (09:00 IST):** `/archive/` carries no entry for it, showing the date as a plain number with no link or count, and a direct fetch of `https://tdd.cat/2026-12-12/` returned a client error with no content. Both observations are from this run; neither is an inference from the ledger, and neither says the edition will not exist — it is **left uncovered for a later run**. Editions covered are now 11-08 through 12-11 inclusive, no gaps.

## The edition in themes

- **Formal methods went from fringe to the week's loudest cluster — six posts.** Dafny argued as a lower proof burden than Lean for verifying agent-written code; Elixir's set-theoretic types checked against mathematical laws in Lean; machine-checked proofs that a speculating JIT emits crash-free code (SafeJIT); authorization policy modelled with dependent types; differential auditing of Lean models against the real software; and, against all of that, a direct argument that system-level verification does not scale to fault-tolerant distributed systems. A proof-of-the-week and a why-it-won't-scale piece in one edition is the honest shape of this topic.
- **Testing-as-search, five posts, all property- or mutation-based.** Hypothesis finding edge cases in DuckDB commands; deterministic simulation combined with model-based testing for concurrency and protocol bugs; specification-based differential testing of Python rate limiters; mutation testing exposing green-but-blind suites when agents write their own tests; and behavioural-equivalence testing as the only real evidence an AI port is correct. The common claim: example-based tests measure the author's imagination, not the program.
- **Storage and database internals, and unusually concrete.** Aurora DSQL's snapshots as S3 log compaction (today's deep dive); Pinecone replacing managed Postgres with FoundationDB plus object storage for metadata, migrated without downtime; TigerData on what append-only workloads pay for MVCC they never use; ParadeDB on filter-aware vector search inside one Postgres index; Databricks' Lakebase running analytics on live operational rows with no CDC pipeline; rqlite overriding SQLite's non-deterministic functions so replicas agree; and a Percona piece on Aurora Postgres being easy to enter and painful to leave.
- **Agent infrastructure as a systems problem rather than a prompt problem.** Durable messaging and scoped bridges for coding agents across machines; append-only transcripts for better cache hits and preserved thinking blocks; a single code tool as the fix for context rot; schema-policy enforcement by parsing agent SQL into an AST; agent memory distilled from successful trajectories; and agent sandboxes running inside the GPU to avoid host transfers. Two security entries sit on top: hidden instruction blocks in GitLab context that steer agents past detectors, and aggregator default routing leaking code to providers whose retention terms nobody agreed to.
- **Quantization kept going below one bit.** Sub-1-bit post-training compression via binary bases; non-uniform precision allocated by gradient across hybrid MoE layers; plus a sharper negative result — severe compression pushes chain-of-thought models into non-termination, which is a failure mode no perplexity number reports.
- **Memory and the machine underneath.** Virtual memory presented as one address space rather than a stack/heap split; private NUMA nodes proposed to keep accelerator HBM out of ordinary Linux allocation; high-bandwidth flash making KV-cache latency *worse* under write-heavy serving; and the cost of multidimensional index flattening in GPU kernels. Plus PostHog's disclosure of a chained breach that extracted third-party AI inference keys.

## Deep dive — How Aurora DSQL handles snapshots

Picked as the architectural inverse of [today's lesson](README.md), and for a lever it declines to quantify.

**The mechanism.** DSQL's journal is, in the post's own words, *"approximately a write-ahead log (WAL)"*: every transaction is durable in it before acknowledgement, and storage servers subscribe and apply continuously. A background process periodically uploads batches of key-value changes from the journal to S3 as **deltas**. A separate fleet called **Snapper** reads *only* those deltas — never the storage servers — and compacts them into **incrementals** (one version per key over an LSN range) and **full snapshots** (the same merge run over incrementals). The compaction is a last-writer-wins merge the post calls *"incredibly simple"*: an ordered map, overwrite per key, write out in key order. A key is the table's PostgreSQL `oid` plus the primary key (`36648/1`), each change carries its transaction's LSN, and real LSNs are `u128` values from DSQL's clocks.

**Why it matters.** Loading a new server becomes: latest full snapshot, then incrementals after it, then deltas, then the live journal tail — and the post notes this *"can be faster than replaying the full log."* The same path then serves scaling, backup, point-in-time recovery (GA "in the next few weeks") and asynchronous DDL, where index builds backfill from snapshots on a separate fleet. The constraints are the interesting part: snapshots must retain enough history for MVCC, so with transactions allowed to run up to 5 minutes, the last 5 minutes of deltas can never be compacted away; chunks are size-based at *"about 20 MiB"* and key-sorted so a loader skips ranges it does not own; and the minimum partition size is *"around 1MiB (that's not a typo)"*, because a 100 GiB partition *"may take 15 minutes or longer"* to load while 100 × 1 GiB load in parallel.

**The structural contrast, which is what makes it worth reading today.** Both systems recover by replaying a log, and both need a rule for "is this change already present". PostgreSQL's rule is **per page, in the live buffer pool, decided by `lsn <= PageGetLSN(page)`** — measured today at 2.5M records/s single-threaded, with 600 of 1,400 block references skipped. DSQL's rule is **per key, offline, decided by delta ordering** — last write wins, and the comparison never touches a page because there are no pages in the snapshot representation. PostgreSQL pays for its choice with full-page images (lesson 24: 31.8x) and with a recovery that must run inside the server it is recovering; DSQL pays with an S3 round trip, a retention floor tied to its longest transaction, and a snapshot that is only as fresh as the last delta upload.

**The sentence it declines to put a figure on.** The post frames its motivation as traditional databases snapshotting by *scanning storage*, which *"can hurt performance if too fast and lag if too slow, and often requires complex checkpointing."* That is precisely the tradeoff lesson 24 priced: a spread checkpoint took **54.001 s** against a predicted 54.000 s while an immediate one took **0.028 s** for the same ~11,350 buffers — a factor of 1,929 between "don't hurt performance" and "don't lag". And on the replay side it says a snapshot load *"can be faster than replaying the full log"* without saying how much faster; today's E4 gives the number it is being compared against — **333 MB and 3.4M records replayed in 1.30 s** — so the log-replay baseline is only slow once the working set stops fitting in memory, which is exactly the regime DSQL's 100 GiB partition example is about. The illustrative figures in the post ("flush every 3 transactions", "10 transactions") are its own stated simplifications, and its claim that Snapper makes it *"impossible"* for Backup to affect query performance is an architectural argument, not a measurement.

```mermaid
flowchart LR
  subgraph PG["PostgreSQL 16 crash recovery, measured today"]
    W1["WAL segments in pg_wal"]
    R1["startup process, one thread<br/>ReadRecord then rm_redo"]
    C1{"lsn &le; PageGetLSN(page)?<br/>per PAGE, in shared buffers"}
    D1(["BLK_DONE: skip"])
    N1(["BLK_NEEDS_REDO: apply delta"])
    B1(["BLK_RESTORED: overwrite from FPI"])
    P1["heap and index pages, 8 kB"]
  end
  subgraph DSQL["Aurora DSQL snapshots, per the post"]
    J["journal, approximately a WAL"]
    DL["deltas uploaded to S3 in batches"]
    SN["Snapper fleet: ordered map,<br/>last write per key wins"]
    IN["incrementals, one version per key per LSN range"]
    FU["full snapshot, merge of incrementals"]
    LD["new server: full + incrementals + deltas + journal tail"]
  end
  W1 --> R1 --> C1
  C1 -->|yes| D1
  C1 -->|no| N1
  R1 -->|"image with BKPIMAGE_APPLY"| B1
  D1 --> P1
  N1 --> P1
  B1 --> P1
  J --> DL --> SN --> IN --> FU --> LD
  SN -.->|"retention floor: 5 min of deltas<br/>must survive for MVCC"| DL
  P1 -.->|"page-granular, in-process,<br/>pays full-page images"| C1
  LD -.->|"key-granular, out-of-process,<br/>pays an S3 round trip"| SN
```

## Sources

- [Daily Diff, 2026-12-11 edition](https://tdd.cat/2026-12-11/) — 64 stories; the themes above are drawn from it.
- [The Daily Diff archive](https://tdd.cat/archive/) — fetched first, per this log's procedure: 12-11 latest at 64 stories, no entry for 12-12.
- `https://tdd.cat/2026-12-12/` — probed this run, client error, no content; recorded as **not yet published at fire time**, not as non-existent.
- [How Aurora DSQL handles snapshots without scanning storage nodes](https://marc-bowes.com/dsql-snapshots.html) — the deep dive; all quoted phrases are the post's.
- Items named above whose source URLs were resolved from the edition this run: [rqlite's deterministic SQLite functions](https://philipotoole.com/loading-the-dice-in-sqlite/), [Pinecone: Postgres to FoundationDB](https://www.pinecone.io/blog/postgres-to-foundationdb/), [TigerData on MVCC for append-only data](https://www.tigerdata.com/blog/mvcc-feature-youre-paying-for-but-not-using), [ParadeDB filter-aware vector search](https://www.paradedb.com/blog/filter-aware-vector-search), [finding DuckDB bugs with property-based testing](https://wyounas.github.io/2026/10/26/finding-bugs-in-duckdb-with-property-based-testing/), [offline-first sync via durable SQLite and replay](https://github.com/VivekReddy10-08-2004/sync-sdk).
