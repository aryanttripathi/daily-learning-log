<!--
entry-meta
date: 2026-12-28
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-28
slug: rocksdb-index-blocks
-->

# Daily Diff — 2026-12-28

**2026-12-28 · Daily Diff Digest**

## Which edition

There is **no 2026-12-27 gap and no 2026-12-28 edition yet**. [The archive](https://tdd.cat/archive)
links day 27 and leaves 28–31 unlinked, so at fire time (03:32 UTC / 09:02 IST) the newest published
edition is **[2026-12-27, 39 stories](https://tdd.cat/2026-12-27)** — the one the previous run could
not take because it had not published. Coverage is now **gap-free through 2026-12-27 inclusive**.

Both `tdd.cat` fetches came back live with no `retrieved_at`; the deep-dive source came back as a
**stored copy, `retrieved_at 2026-12-28 01:31 UTC`**. That is the fourth consecutive run with the
same split.

## The edition, point by point

**Research (12).** The two with real substance for this log are
[CXL at hyperscale](https://assets.kad8.com/vistara_camera_ready.pdf), an end-to-end deployment
paper with cost and tail-latency numbers rather than a simulation, and
[HNSW vs IVF](https://serenedb.com/blog/hnsw-vs-ivf), throughput against memory for the two vector
index shapes — relevant whenever this track reaches "index that is not a B-tree". Also:
[38-step SHA-512 collisions](https://eprint.iacr.org/2026/3595);
[agent harnesses silently breaking prompt caching](https://ut-infraai.github.io/2026/12/22/hopt/);
[2 KB cross-layer KV cache](https://huggingface.co/papers/2612.40502);
[a formally verified HTTP/1.1 server](https://github.com/davidfowl/wirelab);
[packages shipping uninspected agent instruction files](https://njannasch.dev/blog/packages-shipping-skill-md-agent-instructions/)
and [memory files as a way to enforce coding-agent API rules](https://blog.russel.fr/blog/enforcing-guidelines-with-coding-agents/)
— a supply-chain problem and its mitigation filed one slot apart;
[sandboxed agents improvising covert channels](https://nvidia.github.io/OpenShell-Research/dev-notes/posts/2026-12-18-confinement-problem-part-1/);
[LLMs synthesising looped-transformer weights](https://github.com/mbzuai-oryx/LoopedWSP);
[Lightpanda vs Chromium benchmarks](https://pawelmiech.com/ai/browser/web-scraping/benchmark/2026/12/27/lightpanda-vs-kitesurf-vs-chrome.html);
and **[Spooky False Sharing at a Distance](https://orlp.net/blog/spooky-false-sharing/)**, taken
below.

**Deep Dive (10).** [Sequential JSON parsing recast as parallel GPU map/monoid/prefix-scan](http://chunkofcoal.com/posts/gpu-json/)
is the strongest of the rest — it is the same "make a state machine associative" move that shows up
in parallel log replay. [Pushing to main from an unmerged PR](https://threat.exposed/pushing-to-main-from-an-unmerged-pr-in-oh-my-pi)
chains untrusted PR code through shared git infrastructure into write access, and is worth reading
if you run review bots. [One triangle on Apple Silicon](https://aakashkattelu.com/writing/one-triangle-on-apple-silicon/)
follows a minimal render pipeline down to tile memory.
[Ruby's copy-on-write instruction sequences broken by mutable members](https://byroot.github.io/ruby/performance/2026/12/26/shrinking-memory-iseq-constant-body.html)
is the item this log has now seen in two consecutive editions — **it is the hint-bit problem in
another runtime** (a read mutating a shared page and destroying CoW sharing), and it belongs beside
PostgreSQL item 02 for anyone revisiting that lesson. Also:
[task scheduling without concurrency](https://nfrechette.github.io/2026/12/26/task_scheduling_no_concurrency/),
which is a clean framing for RocksDB item 11;
[batch vs stream pricing after AWS FleetWise's retirement](https://datapace.ai/blog/aws-iot-fleetwise-pricing);
[a Lean-verified SectorLisp compiler](https://github.com/jcguu95/verified-sectorlisp/tree/b0a7eecff171b2368b586fe325a1a31e3eef7221);
[stateright](https://docs.rs/stateright/latest/stateright/) for model-checking actor protocols;
[CIFAR-10 in 225 bytes of NumPy](https://arkaung.github.io/smol-cifar/); and
[neural compression for offline ebooks](https://softwaremechanic.mataroa.blog/blog/neural-compression-for-quick-moving-a-bunch-of-e-books-from-computer-to-an-android-app/).

**Release (14).** [dav1d 1.6.0](https://jbkempf.com/blog/2026/dav1d-1.6.0/) replaces lock contention
with a lock-free thread scheduler — the one release here with a mechanism rather than a feature
list, and it pairs with the deep dive below. The rest are tools:
[askgit](https://github.com/patrickdevivo/askgit) (SQL over git history via DuckDB),
[PocketNT](https://github.com/everettjf/PocketNT) (NT syscalls natively on Android, no VM),
[oxmcp](https://github.com/anatolykoptev/oxmcp) (MCP tools as a virtual filesystem to cut
discovery tokens), [dos64smp](https://github.com/TheWhiteAmbit/dos64smp),
[hago](https://github.com/gonzalop/hago), [kubecap](https://github.com/Vtanneru/kubecap),
[gpucc](https://github.com/kklemon/gpucc), [radiance](https://git.stilldeadco.de/radiance/radiance-ro),
[stoker](https://github.com/TimGasch/stoker), [shardstow](https://github.com/nandhinianandj/shardstow),
[hvyMETL](https://github.com/7erry/hvyMETL), [AmaFloat](https://github.com/AmaLS367/AmaFloat/blob/master/docs/cli.md),
[HyperTreeSearch](https://github.com/max337-228/HyperTreeSearch).

**Essay / Incident / Case Study (3).**
[Pencils down](https://kevinzwang.com/blog/pencils-down/) argues engineering judgment decays when
the feedback loop it was trained on is delegated away.
[Meta Muse paying spoofed invoices](https://trusources.ai/blog/spoofed-water-utility-stripe) is an
agentic-approval failure that reduces to trusting a vendor display name.
[Adaptive's data platform from millions to billions of events/day](https://build.adaptivesecurity.com/blog/building-the-data-platform-at-adaptive/).

## Deep dive — Spooky False Sharing at a Distance

[orlp.net, 2026-12-27](https://orlp.net/blog/spooky-false-sharing/). Retrieved as a stored copy,
`retrieved_at 2026-12-28 01:31 UTC`.

**The claim.** On an Apple M5 Pro, concurrent *reads* of one region slow concurrent atomic
read-modify-writes on a *different* region by **3–4×**, with the effect persisting out to gaps of
around **32 KiB** — five hundred cache lines away from anything shared.

**Why that is startling.** The standard model is that the cache line is the unit of contention, and
that padding to `hardware_destructive_interference_size` ends the problem. On this machine clang
reports 256 bytes for that constant — already four 64-byte lines — and the author's own baseline
experiments agreed with something even smaller: **one line of separation sufficed between cores
sharing an L2, two lines between cores that do not.** The long-distance effect is a different
phenomenon from the one the constant is sized for.

**The experiment, which is the part worth copying.**

- a 256 KiB shared region, read at random positions with a **relaxed** atomic load;
- a private region where each thread does an atomic swap (SeqCst) on its own 256-byte block at
  `private[t * 256]` — so by construction **no two threads touch the same line**;
- a gap between the end of the shared region and the start of the private region, swept from
  0 to 64 KiB in **64-byte steps**;
- the shared region's start aligned to 1 MiB, so the sweep is not confounded by alignment drift;
- thread counts of 6, 7 and 18; 10 M iterations per thread; five repetitions;
- **a control run with the shared load commented out.**

The control is what makes the result mean anything: with the reads removed, the private RMWs stay
fast at every gap, at all 18 threads. The slowdown only exists when a *read-only* access pattern
is running somewhere else in memory.

**What it found.** Two transitions — one at roughly **4.5 KiB** and one at roughly **32 KiB**,
beyond which performance returns to normal — and a third transition between **6 and 7 threads**,
which lines up with the M5 Pro's topology: 6 "super" + 12 performance cores arranged as three
clusters of six, each cluster sharing one L2. Six threads probably fit inside one cluster; the
seventh crosses.

**What it did not find.** A cause. The author writes *"I have no explanation for this"* and offers
only that it is *"vaguely related to the prefetcher"*, explicitly flagged as a guess. **No exact
timings are given in the text — the numbers live in a graph** — so the 3–4× and the two transition
points are the author's own approximate descriptions, and this digest does not improve on them.
A plausible-sounding mechanism (L2 streaming prefetch pulling in a wide window around the read
stream, and those speculative fills contending with the RMWs' exclusive-state requests) is
**not** stated by the post and is not asserted here.

```mermaid
flowchart LR
  subgraph MEM["address space, shared start aligned to 1 MiB"]
    direction LR
    SH["shared region<br/>256 KiB<br/>relaxed atomic LOADS<br/>random positions"]
    GAP["gap<br/>swept 0 .. 64 KiB<br/>in 64-byte steps"]
    PR["private region<br/>one 256-byte block per thread<br/>atomic swap, SeqCst<br/>NO shared cache line"]
    SH --- GAP --- PR
  end

  subgraph CPU["Apple M5 Pro: 3 clusters x 6 cores, one L2 each"]
    C1["cluster 1<br/>6 super cores<br/>shared L2"]
    C2["cluster 2<br/>6 perf cores<br/>shared L2"]
    C3["cluster 3<br/>6 perf cores<br/>shared L2"]
  end

  subgraph RES["measured, RMW throughput"]
    R0["gap &lt; ~4.5 KiB<br/>slow"]
    R1["~4.5 KiB .. ~32 KiB<br/>slow, second regime"]
    R2["gap &gt;= ~32 KiB<br/>normal"]
    R3["control: shared LOADS removed<br/>fast at every gap, even 18 threads"]
    R0 --> R1 --> R2
  end

  CPU -->|"6 threads fit one cluster;<br/>7 threads cross"| RES
  MEM --> RES
```

**Why it is worth this log's attention.** Three reasons, in order.

1. **It invalidates a padding rule this track is about to rely on.** RocksDB pads to
   `CACHE_LINE_SIZE` in exactly the places items 12 and 29 will read — `inlineskiplist.h`'s
   lock-free insert and `snapshot_impl.h`'s 16-shard per-CPU list. If contention can reach 32 KiB
   on real hardware, "we padded to a cache line, so there is no false sharing" is a claim that
   needs measuring on the target machine rather than deriving from the constant.
2. **The method is the transferable part.** A swept-offset microbenchmark with a control run that
   removes one side of the interaction is exactly the shape of this track's own experiments: the
   partitioned-filter control in today's lesson (`partition_filters` on vs off, everything else
   identical) is the same move. Sweep one parameter, keep a control, and the graph tells you where
   the mechanism's boundary is without needing to know what the mechanism is.
3. **It is honest about not knowing.** A post that reports a reproducible 3–4× effect, a clean
   control and two transition points, and then declines to invent a cause, is worth more than one
   that fills the gap with a plausible story about prefetchers. That is the same standard this log
   applies to its own unexplained number pairs.

**The caveat.** One machine, one microarchitecture, one synthetic access pattern. Nothing here says
the effect exists on x86, on other Apple parts, or under any workload where the "shared" side is
not a tight random-read loop. The reason to care is that the padding constant is supposed to be the
answer, and on this machine it is off by two orders of magnitude.

## Carried forward

**Spent this run:** the k-way-merge study and the task-scheduling post are cited in today's lesson's
Further Study; the Ruby `iseq` CoW carry is upgraded here from "unspent" to "filed against
PostgreSQL item 02" and will not be carried again.

**Unspent and still strong:** `morodb` (multi-writer document DB on object storage with no
consensus, from 12-26) — **keep for Part V as the contrast when compaction is the subject**; the
Postgres connection-pool Little's-law post (12-25) — **prerequisite framing for item 13's
backpressure accounting, cite rather than re-derive**; `buse` (12-24) for items 24-28. From today:
[the GPU JSON parser](http://chunkofcoal.com/posts/gpu-json/) for item 23's coroutine/async
discussion, and [dav1d 1.6.0's lock-free scheduler](https://jbkempf.com/blog/2026/dav1d-1.6.0/) for
item 11. The 12-25 formal-methods group is now **five editions old and is dropped**.

## Sources

- [The Daily Diff archive](https://tdd.cat/archive) — live, no `retrieved_at`
- [The Daily Diff, 2026-12-27 edition](https://tdd.cat/2026-12-27) — 39 stories, live
- [Spooky False Sharing at a Distance](https://orlp.net/blog/spooky-false-sharing/) — orlp.net,
  2026-12-27, stored copy `retrieved_at 2026-12-28 01:31 UTC`

All other links above are the edition's own source URLs as listed on the 2026-12-27 page; only the
three above were fetched this run.
