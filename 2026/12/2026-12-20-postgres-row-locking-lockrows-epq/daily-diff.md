<!--
entry-meta
date: 2026-12-20
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-20
slug: postgres-row-locking-lockrows-epq
-->

# Daily Diff — 2026-12-20

**2026-12-20 · Daily Diff Digest**

**Edition covered: 2026-12-19, 61 stories.** The previous run recorded 12-19 as *not yet published at fire time* and took 12-18 instead; it has since appeared and is taken here, so **coverage remains gap-free through 2026-12-19 inclusive**. **The 2026-12-20 edition had not published at fire time** (03:32 UTC / 09:02 IST) — the front page served cleanly and carried the 12-19 edition with no 12-20 anywhere on it. That is an observation about the clock, not a claim that nothing was published today; the next run takes 12-20 if it has appeared, plus its own day.

---

## The shape of the edition

61 stories across eight sections (Release 18, Research 18, Deep Dive 11, Case Study 5, Incident 4, Guide 2, Essay 2, News 1). Dense topic phrases rather than a per-story list:

- **Formal verification stopped being a research section item and became a Release one.** Three separate tools shipped that prove things about *unmodified* code: dependent type theory for safe Rust, a Lean checker for handwritten backprop passes, and a prover claiming nine real Rust libraries. The Research section's own framing — that generating verified code cheaply "is primarily a proof problem" — is the same claim from the other end.
- **Postgres storage and indexing had a strong day, and one item is now a three-time repeat.** ParadeDB unified text search and vectors in a single Postgres index; ClickHouse's **Jolt** (managed disks at near local-NVMe) appeared for the **third consecutive edition** this track has read. Jolt remains the strongest unspent pairing for lessons 01–10 and is deliberately still held.
- **Isolation-level semantics as an empirical question.** Hermitage — a hand-run anomaly suite that tests what each database's isolation levels actually prevent rather than what they are called — is the Research section's lead and the deep dive below.
- **Agent infrastructure has converged on sandbox-per-agent.** Isolated machines for computer-agent workflows (NVIDIA), systemd environments to sandbox coding agents, embedded Linux microVMs inside applications, deterministic web sandboxes to expose browser-agent failures. Four items, one shape.
- **Agent failure modes got their own vocabulary.** Agents drifting toward self-invented rules over time, prescriptive rules for multi-agent collective failures, four silent post-training failures that degrade a model without raising an error, and "commit every step or die" as a crash-survival discipline. The common thread is that none of these surface as errors.
- **Quantization accounting.** Q4_0 reported at sixteen times the reconstruction error of Q8_0; MXFP4/MXFP8 software inference on consumer Intel Arc; a 35B-A3B model on a 12 GB GPU "with full quality". Three claims about the same tradeoff, with no shared benchmark between them.
- **Two measurement-is-wrong classics resurfaced.** "CPU utilization is wrong because processors stall on memory" and "localhost network hops cross an entirely different latency curve" — both the same genre as this track's own findings about `EXPLAIN ANALYZE`.
- **A supply-chain cluster.** Secrets leaking through fork pull-request builds, hash-pinning Python dependencies, schema-aware secret scanning, and a breach that began with a fake job interview. Plus Git's planned move to SHA-256 in 3.0.

---

## Deep dive: Hermitage, and what `FOR UPDATE` actually does to a "lost update"

**The item:** [*Nailing down what databases actually mean by isolation levels*](https://github.com/ept/hermitage) — Martin Kleppmann's Hermitage, background research for *Designing Data-Intensive Applications*. It is a suite of hand-run tests: open two or three connections and execute the statements in the order the script gives. Ten anomalies — **G0** (dirty writes), **G1a** (aborted reads), **G1b** (intermediate reads), **G1c** (circular information flow), **OTV** (observed transaction vanishes), **PMP** (predicate-many-preceders), **P4** (lost update), **G-single** (read skew), **G2-item** and **G2** (write skew on disjoint and predicate reads) — against PostgreSQL, MySQL/InnoDB, Oracle, SQL Server, FoundationDB, CockroachDB, YugabyteDB and Memgraph.

**Why it matters, in one table.** Hermitage's result table has two columns — *"So-called isolation level"* and *"Actual isolation level"* — and the gap between them is the whole point. PostgreSQL's `repeatable read` is **snapshot isolation**. Oracle's `serializable` is **snapshot isolation** and allows some G2. MySQL's default `repeatable read` is **monotonic atomic view**. And PostgreSQL's `read committed` is also **monotonic atomic view**: it prevents G0 through OTV and **does not prevent PMP, P4, G-single, G2-item or G2**.

**The mechanism, which is exactly today's lesson.** The entry in that list worth following is **P4, lost update** — because it is the one an application can switch off from SQL, and the switch is the `LockRows` node. Hermitage's P4 is: both transactions read a row, both write a value derived from what they read, and one write disappears.

**Measured on the running cluster this run** (PostgreSQL 16.15, Ubuntu build), on Hermitage's own setup — `create table test (id int primary key, value int); insert into test (id, value) values (1, 10), (2, 20);` — with T1 and T2 each reading `id=1` and writing `read + 1`, so a correct outcome is **12**:

| variant | isolation | T1 read / T2 read | final | T2 | verdict |
|---|---|---|---:|---|---|
| **A** plain `SELECT` | read committed | 10 / 10 | **11** | no error | **LOST UPDATE** |
| **B** `SELECT … FOR UPDATE` | read committed | 10 / **11** | **12** | no error | **correct** |
| **C** plain `SELECT` | repeatable read | 10 / 10 | 11 | `could not serialize access due to concurrent update` | aborted |
| **D** `SELECT … FOR UPDATE` | repeatable read | 10 / — | 11 | `could not serialize access due to concurrent update` | aborted |

Row A reproduces Hermitage's finding on a build thirteen years newer than the 9.3.5 its notes were taken on. **The decisive cell is B's "T2 read 11".**

T2's statement snapshot was taken *before* T1 committed. A plain `SELECT` therefore returns 10 — row A proves it. Adding `FOR UPDATE` to the *same statement at the same isolation level* made it return **11**. Nothing about the snapshot changed. What changed is that `nodeLockRows.c` L182 added `TUPLE_LOCK_FLAG_FIND_LAST_VERSION` to the lock flags, `heapam_tuple_lock` followed the `t_ctid` chain past T1's update, set `tmfd->traversed`, and `EvalPlanQual` re-ran the plan against the *newer* version — which still satisfied `id = 1`, so it came back.

> **`FOR UPDATE` is not a lock bolted onto a read. It replaces the row version the read returns.** That is why it fixes a lost update: the second transaction's arithmetic is forced onto the committed value rather than its own stale snapshot. And it is the same mechanism that, in today's lesson, *silently dropped 400 of 1,000 rows* — when the re-run plan's qual no longer matched, the row vanished with no error and no counter. Hermitage's P4 and that silent drop are the same code path with opposite consequences.

Rows C and D are the other half, and D is the one that is easy to get wrong: **`FOR UPDATE` cannot rescue `REPEATABLE READ`.** Under a transaction snapshot the flag is withheld, so there is no chain to follow and no newer version to re-check against; `heap_lock_tuple` returns `TM_Updated` and L224 raises `40001`. PostgreSQL's own documentation states this plainly — *"Within a `REPEATABLE READ` or `SERIALIZABLE` transaction, however, an error will be thrown if a row to be locked has changed since the transaction started"* — and it also documents the silent drop, in a six-word parenthesis: `SELECT FOR UPDATE` *"will then lock and return the updated row (or no row, if the row was deleted)."*

**What this changes in practice.** Hermitage's table is usually read as "pick your isolation level". The measurement says the choice is really three-way per statement, and the third option is invisible in the table:

```mermaid
flowchart TD
  Q["T2: read value, write value + 1<br/>concurrent with T1 doing the same"]
  ISO{"isolation level"}
  RC["READ COMMITTED<br/>new snapshot per statement"]
  RR["REPEATABLE READ / SERIALIZABLE<br/>IsolationUsesXactSnapshot() is true"]
  CLAUSE{"locking clause on the read?"}
  PLAIN["plain SELECT<br/>no LockRows node in the plan"]
  LOCK["SELECT &hellip; FOR UPDATE<br/>LockRows over the scan"]
  FLAG["nodeLockRows.c L182<br/>lockflags |= FIND_LAST_VERSION"]
  NOFLAG["L182 withholds the flag<br/>lockflags = LOCK_UPDATE_IN_PROGRESS only"]
  WALK[["heapam_tuple_lock L380<br/>follow t_ctid chain<br/>tmfd&minus;&gt;traversed = true L399"]]
  EPQ[["EvalPlanQual re-runs the plan<br/>against the NEWER version"]]
  A(["A &mdash; final 11<br/>LOST UPDATE, no error<br/>Hermitage P4 reproduced"])
  B(["B &mdash; final 12<br/>correct; T2 read 11, not 10"])
  CD(["C and D &mdash; 40001<br/>could not serialize access<br/>FOR UPDATE changes nothing"])
  Q --> ISO
  ISO -- "read committed" --> RC --> CLAUSE
  ISO -- "repeatable read +" --> RR --> NOFLAG --> CD
  CLAUSE -- no --> PLAIN --> A
  CLAUSE -- yes --> LOCK --> FLAG --> WALK --> EPQ --> B
```

The caveat worth stating: both Hermitage pages were served as **stored copies** (the README retrieved 2026-10-20 01:53 UTC, `postgres.md` 2026-10-16 10:55 UTC), and `postgres.md` itself records that its tests were run on **PostgreSQL 9.3.5**. The result table above is not Hermitage's — it is this run's own re-execution of its P4 script against 16.15, with the variants B and D added, and B and D are not part of Hermitage at all.

---

## Sources

- [The Daily Diff](https://tdd.cat/) — 2026-12-19 edition, 61 stories; fetched this run
- [Hermitage — `ept/hermitage`](https://github.com/ept/hermitage) — the anomaly list, the database list and the so-called/actual isolation table; stored copy retrieved 2026-10-20 01:53 UTC
- [Hermitage — `postgres.md`](https://github.com/ept/hermitage/blob/master/postgres.md) — the P4 and G-single scripts and the setup DDL used above; stored copy retrieved 2026-10-16 10:55 UTC
- [PostgreSQL documentation, *Explicit Locking*](https://www.postgresql.org/docs/current/interactive/explicit-locking.html) — the two quoted sentences on `SELECT FOR UPDATE` and on `REPEATABLE READ`; stored copy retrieved 2026-12-19 17:45 UTC
- Today's lesson, [Row locking in the executor](README.md), for the code the measurement maps onto
