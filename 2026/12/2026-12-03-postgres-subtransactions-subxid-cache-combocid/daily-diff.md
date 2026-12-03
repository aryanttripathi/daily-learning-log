<!--
entry-meta
date: 2026-12-03
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-03
slug: postgres-subtransactions-subxid-cache-combocid
-->

# Daily Diff — 2026-12-03

**2026-12-03 · Daily Diff Digest**

**Which edition this covers, and why.** At 09:04 IST today `https://tdd.cat/2026-12-03/` returned
a client error — today's edition had not published yet. The front page served the **2026-12-01**
edition (61 stories), which the 2026-12-02 run already covered, and
[`/archive/`](https://tdd.cat/archive/) confirms the newest edition in existence is
**2026-12-02, 65 stories**, closing with "End of Edition — Wednesday, December 2, 2026". So this
digest covers the 2026-12-02 edition — the newest edition that exists and the newest one not yet
covered. Editions covered to date are now 11-08 through 12-02 inclusive.

## The edition, point-wise

The 65-story edition is unusually heavy on **formal methods actually being run at scale**, which is
new. Three of the top five stories are verification tooling, and two of them are about making
verification fast enough to use in a loop rather than as a one-off audit.

- **Formal methods, now with a performance story.** TLA+ model checking on a GPU claiming 4,600×
  over TLC (the deep dive below); coding agents finding concurrency bugs by *proving* them
  ([kcsrk.info](https://kcsrk.info/ocaml/verification/llm/2026/12/02/vibeproving-for-bug-finding/));
  Quint specs elaborated into Lean modules
  ([quint-co/quint](https://github.com/quint-co/quint/tree/main/lean)); Erlang and Elixir verified
  with embedded Lean proofs ([dashbit.co](https://dashbit.co/blog/formally-verifying-erlang-elixir-programs-with-lean));
  DeepMind pairing agent teams with formal verification to find faster quantum algorithms
  ([deepmind.google](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)).
  Marc Brooker's "building correct systems software without reviewing implementation code"
  ([brooker.co.za](https://brooker.co.za/blog/2026/11/30/correctness.html)) is the editorial thesis
  under all of it, and it carried over from the 12-01 edition.
- **Storage and database items.** Vector search scaling beyond RAM across GPUs and SSDs
  ([usearch v3](https://www.unum.cloud/blog/usearch-v3-for-cpus-gpus-ssds)); a team moving meeting
  search off Postgres and pgvector
  ([circleback.ai](https://circleback.ai/blog/moving-meeting-search-off-postgres-and-pgvector));
  a retrospective on choosing Cassandra over PostgreSQL for multi-region identity replication
  ([yusufaytas.com](https://yusufaytas.com/where-the-uncertainty-went), second analysis below);
  and the Mooncake post arguing lake-transactional/analytical processing beats replication for
  Postgres ([neon.com](https://neon.com/blog/pg-mooncake-is-gone-long-live-mooncake)).
- **Low-level systems.** Zig unifying float formatting and parsing primitives
  ([ziglang/zig#37793](https://codeberg.org/ziglang/zig/pulls/37793)); Rust's "relink, don't
  rebuild" goal, hashing public APIs so dependent crates skip recompilation
  ([goals.rust-lang.org](https://goals.rust-lang.org/2026/relink-dont-rebuild.html)); a Linux guest
  running inside a Go process with no hypervisor
  ([roomette](https://github.com/adrianliechti/roomette)); and an argument that the AI-training
  transport fight (RDMA vs TCP vs Homa vs Ultra Ethernet) is really about pacing
  ([vertexfrontier.com](https://vertexfrontier.com/rdma-vs-tcp-vs-homa-vs-ultra-ethernet/)).
- **Agent infrastructure**, as usual the largest bucket: stateless streaming connectors at Zalando
  ([engineering.zalando.com](https://engineering.zalando.com/posts/2026/12/fabric-event-streams.html)),
  Figma on securing a multiplayer agent platform by narrowing authority
  ([figma.com](https://www.figma.com/blog/how-we-secure-figmas-multiplayer-agent-platform/)),
  Anthropic on finding logic bugs without a bug oracle
  ([anthropic.com](https://www.anthropic.com/research/finding-logic-bugs)), private repos with
  permissioned spaces ([knotless.dev](https://knotless.dev/docs/guide/private/)), and the claim
  that agentic search over event logs beats purpose-built agent memory
  ([hatchery.build](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)).

---

## Deep dive: TLA+ breadth-first model checking on a GPU

**[TLA+ model checking 4600x faster on a GPU](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/)** —
the edition's lead item, and the one with a real mechanism to inspect. The tool is `warpspec`.

### What was actually moved

`warpspec` is not a GPU port of TLC. It is a **compiler**: it takes a TLA+ spec plus its TLC config
and emits a single `no_std` Rust state machine, which then runs either on a CPU driver or as
`cuda-oxide` GPU kernels. What runs on the GPU is the successor function, the per-action builders
that compute each next state, the hash, and the insert. Liveness checking and counterexample trace
replay stay on the CPU.

The justification for compiling rather than interpreting is a profile, and it is the number that
makes the whole project make sense: on EWD998, **76% of TLC's samples are in computing next
states**, not in the graph search. TLC's BFS is cheap; evaluating the spec is what costs. So
`warpspec` keeps the algorithm — same breadth-first expansion, level at a time, invariants checked
on each new state, stop when a level produces nothing new — and replaces only the evaluator.

### State representation: the part that makes GPU work possible

A GPU cannot chase pointers through a heap-allocated set of TLA+ values, so the generator removes
the heap entirely:

- Constants are evaluated ahead of time. Each variable's type is taken from a `TypeOK` invariant,
  or inferred from `Init` plus `Next`.
- Each type becomes a **fixed-width field**: integers offset and bit-packed, finite sets as
  bitsets, records flattened into fields, sequences requiring a length bound.
- Fields pack into `u64` words. `PaxosCommit` with RM = 3 fits in **five words — 40 bytes**;
  `MCKVSSafetyLarge` fits in a single integer.
- Each action is precompiled into bit operations over that array, and a state is a `Copy`
  `[u64; W]` with **no allocation anywhere**.

That is the real trick, and it is a familiar one from storage engines: fix the width, pack the
fields, turn semantics into bit operations, and the parallel hardware becomes usable. The same
reasoning that makes a database page a fixed-size byte array with offsets.

### The visited set

Two designs, chosen by state size:

- **States under 64 bits** go into a flat array of 8-byte slots, addressed by XOR-ing the state with
  a fixed seed and applying `splitmix64`'s reversible mixer. Because that mapping is a **bijection**,
  distinct states *cannot* collide — and the output is never `0`, which is reserved as the
  empty-slot marker. A hash table with a proof of no false positives.
- **Larger states** fall back to a 64-bit fingerprint, exactly as TLC does, so a collision could in
  principle hide a state. For big runs a compact table uses 64-byte buckets, indexing by part of the
  fingerprint and storing the remaining bits plus 4 bookkeeping bits — about **5.93 bytes per state
  at 90% load**.
- Inserts are a 64-bit compare-and-swap (`DeviceAtomicU64`).

The frontier is a pair of GPU buffers, current level and next level, appended with an atomic
counter.

### The kernel-shape bug, which is the most transferable part

The first kernel inlined the insert code into each of **28 action branches**. The result was
instruction-cache starvation: about **95% of warp time waiting on instruction fetch**. The fix was
to split the work in two — each thread first builds a **bitmask of enabled actions**, then loops
over the set bits and sends every successor through **one shared hash-and-store path**. On
`LamportMutex` with `maxClock = 5`, that single restructuring raised the GPU's speedup over 24 CPU
threads from **3.6× to 26.9×**.

That is a 7.5× win from moving code, not from changing the algorithm, and the failure mode —
duplicated hot code blowing the instruction cache — is one that does not show up in a CPU profile
the same way.

```mermaid
flowchart TB
  SPEC["TLA+ spec + TLC config"] --> GEN["warpspec generator (CPU)<br/>constants folded, types from TypeOK or Init+Next"]
  GEN --> PACK["fixed-width packing<br/>ints offset + bit-packed, finite sets as bitsets,<br/>records flattened, sequences length-bounded"]
  PACK --> ST["state = Copy array [u64; W], no allocation<br/>PaxosCommit RM=3 → 5 words / 40 bytes"]
  ST --> RS["no_std Rust state machine<br/>each action precompiled to bit ops"]
  RS --> CPUD["CPU driver"]
  RS --> PTX["cuda-oxide GPU kernels (PTX)"]

  subgraph lvl ["one BFS level on the GPU"]
    direction TB
    FR["frontier buffer: current level"]
    K1["kernel pass 1: expand<br/>thread builds bitmask of enabled actions,<br/>then ONE shared hash-and-store path per successor"]
    K2["kernel pass 2: filter + insert<br/>no locks needed in the compact table"]
    NX["frontier buffer: next level<br/>appended via atomic counter"]
    FR --> K1 --> K2 --> NX
  end
  PTX --> FR
  NX -. "swap buffers, repeat until a level adds nothing" .-> FR

  subgraph vs ["visited set"]
    direction TB
    SMALL["state &lt; 64 bits: flat 8-byte slots,<br/>XOR seed + splitmix64 mixer.<br/>bijective, so NO collisions. 0 = empty"]
    BIG["larger: 64-bit fingerprint (as TLC),<br/>64-byte buckets, ~5.93 B/state at 90% full.<br/>collision could hide a state"]
  end
  K2 --> SMALL
  K2 --> BIG
  SMALL --> CAS["insert = 64-bit compare-and-swap<br/>DeviceAtomicU64"]
  BIG --> CAS

  CPUD --> LIVE["liveness, fairness, and bounded<br/>counterexample trace replay stay on the CPU"]
```

### What 4,600× measures, exactly

| | value |
|---|---|
| spec | `PaxosCommit`, RM = 3 |
| distinct states | 1,357,590,081 |
| baseline | TLC on 24 workers, **4 h 40 min total** (default fingerprint set) |
| `warpspec` | RTX 5090, **3.65 s search time** |
| ratio | 16,800 s ÷ 3.65 s ≈ **4,600×** |

**The comparison is not like-for-like and the post says so**: the baseline is TLC's *total*
runtime, the GPU figure is *search time only*. The post also shows TLC's own configuration moves
the number — switching to its off-heap fingerprint set cuts EWD998 N = 4 from 401.5 s to 330.1 s.
Against that, `warpspec` imposes a discipline worth respecting: a speedup only counts when its
distinct, generated and depth counts **match TLC's exactly**. And coverage is reported honestly —
of 191 `tlaplus/Examples` configs, **152 compile and match TLC, 39 are refused at generation time**.

### Why it matters, and where it stops

The interesting claim is not the multiplier; it is that a 1.36-billion-state safety check becomes a
**3.65-second** operation. At minutes, model checking is an audit you run before a release. At
seconds it is a test you run on every commit, which is a different thing entirely — and it is the
same transition that made property-based testing routine.

The limits are real and squarely in the way of that:

- **Safety only on the GPU.** Liveness and fairness are CPU work; traces come from a bounded CPU
  replay after a failure, not from the GPU search itself.
- **VRAM is the hard ceiling.** Table and frontiers must fit in GPU memory — 32 GB on the RTX 5090
  — with no spill to host RAM or disk. That is the limit that matters, because TLC's whole disk-based
  design exists to exceed RAM.
- **Frontend and typing limits.** It uses `tla-mc`'s parser rather than SANY; every variable needs
  a type from `TypeOK` or `Init`; parameterized `INSTANCE` only works for modules without
  variables.
- **Recompilation.** Changing a spec or its constants means regenerating and recompiling Rust, and
  PTX must be rebuilt for other GPU generations. The edit-check loop is not yet seconds even if the
  check is.
- **Collisions are unquantified** for multi-word states, where the 64-bit fingerprint is back and
  the post does not report collision probabilities.

The honest summary: a compiler-plus-bitpacking result, with the headline number resting on a
scope mismatch the author discloses, and a VRAM ceiling that decides whether it generalises.

---

## Second item: choosing Cassandra over PostgreSQL, and the measurement that was never taken

**[Where the uncertainty went](https://yusufaytas.com/where-the-uncertainty-went)** is a
decision-record piece, and it is worth noting here precisely because it is thin where it should be
thick — which is the useful lesson.

The system maps cookies, device IDs and user IDs to a common visitor ID: 20 million unique visitors
a day, on the critical path, p99 target **30 ms**, reads and writes served locally in every region.
PostgreSQL was the default candidate because the team knew it. It was dropped because
"replication was going to be nasty": native logical replication was new at the time, and a proof of
concept showed they would have to stream WAL changes across regions, resolve conflicting writes,
and recover from replication interruptions themselves. Cassandra won on replication topology, at the
cost of handling consistency in the application — when a shared identifier links two visitor IDs,
the merge keeps the oldest and remaps the rest.

What the post does **not** contain is any measured replication lag or p99 result for either option,
and the author's own retrospective conclusion is that the team should have agreed on an acceptable
replication lag and infrastructure cost *before* evaluating either database. That makes it a
cleaner illustration than a benchmark would have been: the decision was made on **operational
surface area**, not on any property of either storage engine.

It is also the exact counterpart to the question lesson 26 of this track will open. Today's lesson
read the mechanism that makes `pg_subtrans` crash-discardable and WAL-free; the replication story is
about what PostgreSQL *does* put in the WAL and what it costs to ship across a WAN. Worth re-reading
alongside `walsender` and physical replication slots when that lesson lands.

## Sources

- [The Daily Diff, archive index](https://tdd.cat/archive/) — confirmed 2026-12-02 (65 stories) as the newest existing edition; no 2026-12-03 edition.
- [The Daily Diff, front page](https://tdd.cat/) — served the 2026-12-01 edition (61 stories) at the time of fetching.
- [The Daily Diff, 2026-12-02 edition](https://tdd.cat/2026-12-02/) — the edition this digest covers; headline list and closing line read in two paginated fetches.
- [TLA+ model checking 4600x faster on a GPU](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) — the deep-dive source: state packing, visited-set design, the instruction-cache fix, the PaxosCommit numbers and the stated limitations.
- [Where the uncertainty went](https://yusufaytas.com/where-the-uncertainty-went) — the PostgreSQL-to-Cassandra decision record.

Other links above were seen as headline targets in the 2026-12-02 edition listing and are cited as
such, not as pages read this run.
