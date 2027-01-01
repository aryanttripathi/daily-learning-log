<!--
entry-meta
date: 2027-01-01
type: daily-diff
category: Daily Diff
title: Daily Diff — 2027-01-01
slug: rocksdb-write-batch-record-format
-->

# Daily Diff — 2027-01-01

**2027-01-01 · Daily Diff Digest**

## Which edition this is

**`https://tdd.cat/2027-01-01` returned `client_error` at 03:32 UTC / 09:02 IST** — the normal
"not published yet" signal for today's dated path at this hour, for the third consecutive run. Per the
standing procedure this digest covers the most recent edition not yet covered: **Thursday, December 31,
2026, 62 stories**, fetched first try from `https://tdd.cat/2026-12-31`. Neither the front page nor the
archive was touched. **The fetch carried no `retrieved_at` note**, so it is taken as live.

## The edition, point-wise

**Agents doing systems work, and the isolation that implies** — the largest cluster in the edition and the
one that has grown most across the week.

- **lld rewritten by coding agents, byte-identical output** — Fangrui Song on using LLM agents to produce a
  faster ELF linker whose output matches the original bit for bit, which is the only acceptance test that
  means anything for a linker.
- **Agents need their own identity, not the developer's** — argues for per-agent credentials and Git
  signing rather than agents committing as the human.
- **Two sandboxes in one edition**: `hsh` (gVisor plus proxy controls, aimed at credential exfiltration) and
  a bubblewrap argument that **system prompts cannot enforce a read-only code reviewer and OS-level
  isolation can**. The second is the sharper framing of the two.
- **Persistent hypothesis trees** (`arbor`) — agent experiments organised in trees with isolated worktrees,
  which is the same "make the trial-and-error durable" instinct as a run playbook.
- **Agents building planners from scratch** (arXiv) and **proof kernels rejecting fluent-but-wrong agent
  proofs** — the second is the load-bearing one: a type checker accepts what a kernel rejects.

**Databases and storage**

- **Pgfork** — live PostgreSQL query migration between microVMs. **Today's deep dive**, below.
- **Stripe's database mirroring** — mirror production traffic at the **database proxy** to test changes
  against real load. Retrieved as a **stored copy, `retrieved_at` 2026-12-31 12:39 UTC**; published
  2026.12.15. Mechanism worth knowing: the proxy copies supported requests to a mirror shard with the
  database name rewritten, maps source cursor IDs to mirror cursor IDs for `getMore`, gives each mirrored
  transaction its own session and ordered worker, and **tags mirrored writes so the shared CDC system
  filters them out**. Mirrors are provisioned by restoring a snapshot to a seed node, rewriting
  `_mdb_catalog` with new database names and shard identity, then chaining the file copy node-to-node for
  **~4.5× per-node throughput**; a ~20 TB shard is ready in about nine hours, down from days. Mirroring is
  enabled once oplog lag is under 2–3 s. **What the post does not claim is the interesting part**: it
  compares latency, errors and resource metrics, *not* response contents — there is no divergence detector
  described, and non-determinism is not addressed. Read it as a load-and-regression harness, not a
  correctness oracle.
- **Multi-writer document DB on plain object storage** (`morodb`) — S3-style primitives only, no consensus
  cluster. The claim to check is how multi-writer conflict resolution works without one.
- **`musefs`** — a filesystem for music tagging, with an argument about why copy-on-write is the wrong
  primitive for rewriting tags in place.

**Kernel and low-level**

- **Futex ping** (LWN) — a faster priority-inheritance path for futexes.
- **Seals on file descriptors** (LWN) — proposed Linux seals restricting what an fd can do once passed to
  something untrusted; the natural primitive under the sandboxing cluster above.
- **Anchorsort** (orlp.net) — stable, in-place, optimal-time sorting without the bit-packing tricks the
  existing results rely on.
- **A custom kernel for Firecracker** — lower startup latency and memory overhead, with trade-off
  benchmarks.
- **Ruby 4.1.0** — per-Ractor GC and reduced memory overhead, framed around hardware cost.

**Security**

- **Compromised Milvus `latest` Docker images harvested environment secrets** — an advisory, and the most
  immediately actionable item in the edition for anyone running Milvus from a floating tag.
- **DuckDuckGo extension message-passing flaw** leaking data to pages.
- Two Project Zero reprints (the zero-click iMessage chain, and the 2020 radio-proximity iOS exploit).

**Models and inference** — the usual long tail: `ZeroLattice` (95B MoE on one 32 GB GPU at sub-3-bit),
4-bit AdamW with stochastic rounding, **fixing GPU reduction orders for batch-invariant serving** (the one
with the clearest correctness story), repeated sampling beating frontier models under a fixed budget, PTX
emulated on CPU, and a C compiler running on Apple GPUs via Metal.

---

## Deep dive: Pgfork, moving a live PostgreSQL query between microVMs

**Source:** Temitayo Daniel Akinnusotu, *Pgfork: live query migration*, dated 2026-12-30.
**Fetch note:** returned as a **stored copy with no `retrieved_at` timestamp**, so the text is taken as
evidence of what the project *claims*; all figures below are the author's own, self-reported, and none were
reproduced here.

### The problem, which is exactly the PostgreSQL track's material

A long `COPY orders TO STDOUT` holds `AccessShareLock`. A following `ALTER TABLE … RENAME COLUMN` wants
`AccessExclusiveLock` and queues behind it — and then **every writer queues behind the rename**, because
the lock queue is ordered. The standard options are both bad: wait, and writes stall for the length of the
export; or cancel the export, and throw away the rows already streamed to the client.

Pgfork's third option is to **move the running read to another machine**, release the lock on the source,
and keep the client's TCP connection alive throughout.

### The mechanism

The part that makes this more than a thought experiment is that **PostgreSQL is not modified at all** —
stock 16–19 images, no patched binaries, no custom driver. Everything is done to the microVM around it and
to the socket underneath it.

1. **Lock-queue guard (`src/guard.rs`).** The DDL is attempted inside a subtransaction with
   `lock_timeout = 50 ms`. On SQLSTATE `55P03` (`lock_not_available`) it rolls back and records the blocking
   backends, matched by **`(pid, virtualtransaction)`** rather than pid alone — the right call, because pids
   are reused. Only rename, add/drop column and certain `ALTER COLUMN` forms trigger an eviction.
2. **Two-stage snapshot (`src/moving.rs`).** Snapshot #1 is taken *while the client is still streaming*, and
   places base disk and memory layers on the target worker. A TCP proxy then briefly holds the downstream
   stream while snapshot #2 captures the dirty delta; the copy VM boots from that delta on a private network
   with egress disabled. Pgfork checks the copy's transaction-ID counter has not advanced, cancels the
   source backend, **skips the bytes the client already received**, and streams the tail from the copy.
   Handoff budget: 3 s cross-worker, 15 s single-worker, and **if the copy is not ready the move aborts
   before the source is touched**.
3. **Rebuilding the TCP peer (`far-end.c`, `rebuild()`).** This is the interesting half. The restored
   backend in the copy VM still holds a socket bound to the old IP and expecting the old client, so the
   helper `SIGSTOP`s the backend, turns on **`TCP_REPAIR`**, reads the send and receive queues, sequence
   numbers, window and `TCP_INFO`, closes the old endpoint, creates an **`IP_TRANSPARENT`** peer with a
   netlink policy route (table 77) so packets for the old client IP loop locally, restores window and
   options (WSCALE, MSS, SACK, TIMESTAMPS), and `SIGCONT`s. It reports `(got, acknowledged, waiting)` back
   to pgfork, which reconciles them against byte offsets tracked by a PostgreSQL **wire-protocol parser**
   (`src/wire.rs`) — that parser is what locates the seam between source-produced and copy-produced bytes.
4. **One detail that reads like hard-won experience:** the helper never kills anything and sleeps in
   `pause()` until the VM is deleted, *because PostgreSQL runs as PID 1 in these images and treats a dying
   child as a crash.*

### What actually moves

Executor memory, open temp files, the MVCC snapshot, page cache, and the bytes sitting in the kernel's TCP
send buffer. The unit of migration is the **whole microVM**, which is why no Postgres change is needed — and
why the granularity is a whole backend rather than a query.

```mermaid
flowchart LR
  subgraph W1["worker-1 (source VM)"]
    C1["client TCP conn"] --> B1["backend pid 76<br/>COPY ... TO STDOUT<br/>holds AccessShareLock"]
    DDL["ALTER TABLE ... RENAME<br/>lock_timeout = 50ms"] -.->|"55P03 lock_not_available<br/>guard.rs records (pid, virtualtransaction)"| B1
  end
  B1 -->|"snapshot #1 'ahead'<br/>base disk + memory layers"| S1["staged on worker-2"]
  B1 -->|"snapshot #2 'dirty delta'<br/>proxy holds downstream briefly"| S2["delta"]
  S1 --> V2
  S2 --> V2
  subgraph W2["worker-2 (copy VM, private net, egress off)"]
    V2["restored backend<br/>same MVCC snapshot + temp files"]
    FE["far-end.c rebuild()<br/>SIGSTOP / TCP_REPAIR / IP_TRANSPARENT<br/>netlink route table 77 / SIGCONT"]
    V2 --- FE
  end
  FE -->|"(got, acknowledged, waiting)"| PX["pgfork proxy<br/>wire.rs byte offsets<br/>finds the seam"]
  PX -->|"reply 'G', then piece() pumps"| C1
  B1 -.->|"source backend cancelled<br/>AccessShareLock released"| DDL

  style FE fill:#e6f0ff
  style PX fill:#fff4cc
```

### The numbers, as reported

Two 16 vCPU / 32 GiB machines, Virtax 0.1.22, PostgreSQL 19, a 10 s export:

| strategy | elapsed | longest write gap | notes |
|---|---|---|---|
| wait for the export | 9.509 s | **9.519 s** | writers blocked for the whole export |
| cancel and rerun | 0.005 s | — | **discards 1,199 rows already sent** |
| `pgfork move` | 1.867 s | 1.883 s | |
| `pgfork migrate` | 2.148 s | **0.205 s** | 129 updates committed during the move |

Across PG 16.16 / 17.12 / 18.7 / 19.0 the longest write gap was 0.505 / 0.513 / 0.285 / 0.576 s, and all
20,000 rows arrived byte-exact. A separate check had PG 19 reclaim 5,000 dead rows on the source while the
moved report still saw them — the correct MVCC outcome, and the one that would be hardest to fake. CI runs
1,003 randomised moves plus 20 daemon kills mid-move.

### Why it matters, and what to distrust

**Why it matters.** The usual framing of "online DDL" is about making the *DDL* cheaper. This inverts it:
the DDL is unchanged, and the *reader* is relocated. That is only possible because the snapshot boundary is
drawn around the whole machine rather than around the database process, and it is a concrete argument that
microVM snapshotting is a database primitive and not just a deployment one. The TCP-repair half is the part
most likely to be reused elsewhere — the same trick would move any long-lived stateful connection, and it
is independent of Postgres.

**What to distrust.** Everything here is self-reported, from a stored copy, with no independent
reproduction. The honest limitations the author does state are substantial and narrow the scope a lot: only
a **single read-only `SELECT` or `COPY … TO STDOUT` outside an explicit transaction** can move; writers,
lock-waiters, parallel `pg_dump` with shared snapshots, foreign tables and functions that might write all
stay put; and correctness **depends on PostgreSQL volatility declarations being accurate**, which in a real
schema is an assumption and not a guarantee. The failure mode is stated and is not free: if the copy dies
*after* the source backend was cancelled, the client connection is dropped and the query is not rerun. The
whole thing is Linux-specific by construction.

The benchmark is also one shape — 20,000 rows, 10–30 s, two machines. Nothing here says what happens to a
two-hour export with a large working set, which is the case that would actually motivate the feature.

## Sources

- [tdd.cat edition, 2026-12-31](https://tdd.cat/2026-12-31) — 62 stories, live fetch, no `retrieved_at`
- [Pgfork: live query migration](https://www.timidan.xyz/blog/pgfork-live-query-migration-virtax) — deep dive; **stored copy, no `retrieved_at`**, dated 2026-12-30
- [Stripe: database mirroring](https://stripe.dev/blog/database-mirroring-how-stripe-tests-database-changes-with-production-traffic) — **stored copy, `retrieved_at` 2026-12-31 12:39 UTC**, published 2026.12.15
