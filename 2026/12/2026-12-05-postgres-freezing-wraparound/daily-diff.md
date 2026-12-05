<!--
entry-meta
date: 2026-12-05
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-05
slug: postgres-freezing-wraparound
-->

# Daily Diff — 2026-12-05

**2026-12-05 · Daily Diff Digest**

## Which edition this covers

Today's edition has not published yet. `https://tdd.cat/2026-12-05/` returned `client_error`, and `/archive/` — which lists every edition with its story count and is the cheapest way to find out what exists — shows **159 editions** with **2026-12-04 (68 stories)** as the newest.

| attempt | result |
|---|---|
| `https://tdd.cat/2026-12-05/` | `client_error`, nothing retrieved |
| `https://tdd.cat/archive/` | 159 editions; newest listed is 2026-12-04 (68), then 2026-12-03 (58), 2026-12-02 (65) |
| `https://tdd.cat/2026-12-04/` | fetched, 68 stories per the masthead |

**A correction to the record.** The 2026-12-04 run reported that `/2026-12-04/` and `/2026-12-03/` both failed and that the archive's newest was 2026-12-02 — so it concluded neither had published. Both have since appeared in the archive with full story counts. They had not published *at 09:00 IST*, not at all; the dated URL for a given day is apparently not live when this job fires. **So this digest covers the 2026-12-04 edition, which is the newest fetchable uncovered one.** 2026-12-03 (58 stories) is still uncovered and is now the only gap in the 11-08 … 12-04 range.

Of the 68 headlines, 62 were legible in the first 100,000 characters of the page; pagination recovers the tail but not the middle, so the last six are not represented below.

## The 2026-12-04 edition, point-wise

**Agent harnesses — three independent results pointing the same way.** Microsoft's [FreeHand](https://github.com/microsoft/FreeHand) ([project page](https://microsoft.github.io/FreeHand/)) and [arXiv:2612.02442](https://arxiv.org/abs/2612.02442) both argue minimal harnesses beat prescriptive scaffolding on frontier models; [kylepenfound.com](https://kylepenfound.com/blog/my-factory-is-better-than-your-factory/) argues the opposite from the deterministic-pipeline side. [Peregrine](https://peregrine.io/resources/specialist-subagents-for-faster-agentic-search) makes the narrower claim that specialist subagents cut context growth in search.

**Durable execution had a day.** [superdurable.io](https://superdurable.io/) ("Dex", durable execution without replay), [Martin Fowler's site](https://martinfowler.com/articles/durable-execution-agents.html) on durable execution for long-horizon agents, [chronolog](https://github.com/werg/chronolog) on time-ordered reducer primitives, and Cloudflare [self-hosting Durable Objects on object storage](https://developers.cloudflare.com/changelog/post/2026-12-03-workerd-self-hosted-durable-objects/).

**Agents that don't report what they did.** [getbelay.dev](https://getbelay.dev/blog/said-vs-did/) measures how rarely coding agents disclose notable actions in their final message; [nothing-threw](https://github.com/taylorancapital/nothing-threw) on agents failing silently past monitoring; [zergscholar.com](https://zergscholar.com/site/agentic-entropic-collapse) on predictive confidence decoupling from repository correctness. Also [syncsan](https://github.com/ShreshthRajan/syncsan/blob/main/docs/findings/ai-kernels.md): model-written GPU kernels carrying data races that pass tests.

**Formal methods crossing into production code.** [dashbit.co](https://dashbit.co/blog/formally-verifying-erlang-elixir-programs-with-lean) on verifying Erlang/Elixir with embedded Lean proofs, [TensorLean](https://arxiv.org/abs/2612.05654) on verifying production GPU kernels, [qocq](https://github.com/Mimosa-Grove/qocq) turning Quint specs into Rocq proofs, [tacitresearch.com](https://tacitresearch.com/blog/proved-faster-machine-code/) on kernel-checked equivalence proofs, and TanStack shipping [Oracles](https://tanstack.com/blog/introducing-tanstack-oracles).

**Systems and storage.** [Databricks on adaptive admission control](https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems) for multi-tenant overload; [Uber on automating production failover tests](https://www.uber.com/us/en/blog/validating-production-failovers/); [blog.radix63.dk](https://blog.radix63.dk/posts/router-out-of-memory/) on bounded buffer rings exhausting memory without leaking; [Blacksmith on 1.3 million Ceph clones a day](https://www.blacksmith.sh/blog/the-cost-of-1-3-million-ceph-clones-a-day) — the deep dive below.

**Database-engine adjacent.** [arXiv:2608.06043](https://arxiv.org/abs/2608.06043), co-evaluation and frame analysis for window functions. Worth a look for lessons 31–32 of the PostgreSQL track; not fetched this run.

**Toolchain and linking.** [bald](https://heavey.dev/2026/12/04/bald/) (a faster linker), [fzakaria.com](https://fzakaria.com/2026/12/03/stop-linking-by-symbol) on store paths cutting dynamic-linking overhead, [chrometls](https://github.com/phuslu/chrometls) (Chrome-compatible TLS in pure Go), [ebpfos](https://github.com/eunomia-bpf/ebpfos) (Linux as composable eBPF components), and [The Old New Thing](https://devblogs.microsoft.com/oldnewthing/20261203-00/?p=112918/) on Windows implementing POSIX delete semantics.

**Crypto, briefly.** [neilmadden.blog](https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/) on the rumoured cube-root attack on elliptic curves; [pushin.eu](https://pushin.eu/blog/2026-12-04-post-quantum-ssh) on post-quantum auth for Git over SSH.

**Models and inference.** [Qwen4](https://huggingface.co/blog/qwen4) with [Raschka's read](https://sebastianraschka.com/blog/2026/good-morning-qwen4.html), [flow matching for parallel token drafting](https://bfl.ai/research/flung), [superposed depth and token loops](https://arxiv.org/abs/2612.03907), [permutation trellis quantization](https://arxiv.org/abs/2611.22019), and Apple-Silicon serving over [Thunderbolt RDMA](https://github.com/thesnarkitecht/pragmatik) and [persistent Metal kernels](https://github.com/srbryers/sinter). Anthropic on [honeytokens with refusal strings](https://www.anthropic.com/research/honeytokens).

---

## Deep dive: the cost of 1.3 million Ceph clones a day

Source followed: [blacksmith.sh/blog/the-cost-of-1-3-million-ceph-clones-a-day](https://www.blacksmith.sh/blog/the-cost-of-1-3-million-ceph-clones-a-day).

**The product.** Blacksmith runs CI on microVMs with "sticky disks" — named persistent network block devices that survive between jobs, so a job starts with a warm package cache. Each job gets its own writable copy: find the newest snapshot for that disk name, clone it, map the clone onto the host with `rbd-nbd`, hand the device to the microVM. On success the clone is snapshotted and that snapshot becomes the newest version; otherwise the clone is deleted. At their volume that is **about 1.3 million clones a day.**

**The mechanism, three amplifications.** The post's diagnosis is one sentence: Ceph is built for data that is kept, and nearly all of this data is deleted within minutes. The costs therefore track *events*, not bytes.

1. **Write amplification.** Ceph stores an image as a set of 4 MiB objects. CI writes mostly in 4 KiB pieces — package metadata, timestamps, lock files — about a thousand times smaller. In the post's words: *"A small write into a clone can make Ceph read and rewrite the entire 4 MiB object"*, along with its replicas. A ~1,000× amplification, paid while the job sits idle, on data that was usually about to be thrown away.
2. **Delete amplification.** A deleted clone is cleaned up later by a background task (`snaptrim`) whose cost is roughly independent of how much the clone wrote, so *"a clone with a few kilobytes of writes costs as much to delete as one with gigabytes."* Cleanup fell behind: *"The backlog passed a hundred billion objects waiting to be trimmed"* — and that backlog competed with live jobs for the same disks.
3. **History amplification.** Each save adds a thin layer; a read that misses falls through to the parent, then its parent. Deep chains slow reads, so depth was capped — and hitting the cap forces a *full flatten*, because Ceph's only merge is to copy everything reachable from the parents into the child. Each merge therefore costs the disk's whole working set no matter how small the last save was. An audit of one region in July found *"about 59% of stored bytes were history underneath the current disks."*

There is a fourth, structural cost the post calls out: concurrency. If ten jobs start from the same saved disk they get ten clones and ten sets of writes, and two separately written disks cannot be merged cheaply — so one is kept and nine are deleted. The first version "sent all 10 copies to the cluster, which stored each one as if it would be kept."

**The fix, and why it is the interesting part.** Not a tuning change: a change in which writes are allowed to reach the cluster at all. Jobs run at most once and their disk is only a cache, so writes from a job that will not be saved never need to be durable — *"Those writes can stay on the host the job runs on and get dropped when the job ends."* Because the system cannot know in advance which job should become the next version, it makes an informed guess and picks a save candidate **early**, specifically so that candidate's writes can stream to the cluster in the background *during* the run rather than in a burst at the end. Every other job's writes stay host-local and are discarded with the host-side state.

Reported results: **about five-sixths of what jobs write never leaves the host**; new layers fell from over a million a day to tens of thousands; old layers stored on the cluster fell to tens of gigabytes. The post says a Part 2 covers the write-back cache in detail. The selection criteria for the save candidate and the depth cap's actual value are not stated, so the mechanism is only partly specified — and the five-sixths figure is their measurement, not an independently verifiable one.

```mermaid
flowchart TB
  subgraph OLD["before: every job's writes are durable"]
    direction TB
    J1["job 1 (clone)"] --> C1["4 KiB write &rarr; read+rewrite one 4 MiB object<br/>+ replicas, ~1000x amplification"]
    J2["job 2 .. job 10 (clones)"] --> C1
    C1 --> KEEP{"which clone becomes<br/>the next saved version?"}
    KEEP -->|"1 of 10"| SNAP["snapshot &rarr; new thin layer<br/>&gt;1,000,000 layers/day"]
    KEEP -->|"9 of 10"| DEL["delete &rarr; snaptrim, cost independent of bytes written<br/>backlog passed 100,000,000,000 objects"]
    SNAP --> CAP{"chain depth at cap?"}
    CAP -->|yes| FLAT["full flatten: copy the whole working set<br/>audit found 59% of stored bytes were history"]
  end
  subgraph NEW["after: only the save candidate's writes are durable"]
    direction TB
    PICK["pick a save candidate EARLY<br/>(informed guess, criteria unpublished)"]
    PICK -->|"candidate"| STREAM["writes stream to Ceph in the background<br/>during the run, not at the end"]
    PICK -->|"every other job"| HOST["writes stay on the host,<br/>dropped at job end<br/>~5/6 of all bytes written"]
    STREAM --> SNAP2["snapshot &rarr; new layer<br/>tens of thousands/day"]
  end
  OLD -.->|"the change: stop treating a cache as durable storage"| NEW
```

**Why it belongs next to today's lesson.** Both documents are about the same arithmetic. PostgreSQL's freeze path writes either ~70–520 bytes or a whole 8 KB full-page image for the same logical change — two `t_infomask` bits — and which one you pay is decided by whether anything else happened to image that page recently (today's §3). Blacksmith's CI jobs write 4 KiB and pay 4 MiB, decided by object granularity. In both systems the unit of durability is far larger than the unit of change, and in both the fix is the same shape: notice that the expensive write was *already going to happen* and piggyback on it (`vacuumlazy.c`'s FPI heuristic), or notice that it does not need to happen at all and keep the data out of the durable layer (Blacksmith's host-local writes). The discipline worth copying is that Blacksmith's audit measured **events**, not bytes, and that is what exposed the cost — the same reason lesson 17 concluded that an SLRU hit counter, not wall clock, was the only instrument with enough resolution.

One caution about the comparison: Blacksmith's 59% and five-sixths come from their own fleet, and their workload (write-once caches, deleted within minutes) is close to the worst case for a copy-on-write store. Nothing here says Ceph is badly built; the post says so itself.

## Sources

- [The Daily Diff archive](https://tdd.cat/archive/) — 159 editions, newest listed 2026-12-04
- [The Daily Diff, 2026-12-04 edition](https://tdd.cat/2026-12-04/)
- [Blacksmith — The cost of 1.3 million Ceph clones a day](https://www.blacksmith.sh/blog/the-cost-of-1-3-million-ceph-clones-a-day) (deep dive; fetched twice, second time for the mechanism detail)

Every other link in this digest is a source URL that appeared in the fetched 2026-12-04 edition listing. `https://tdd.cat/2026-12-05/` was attempted and returned `client_error`.

**Unspent single items, carried forward:** two from 2026-11-06, two from 2026-11-18, five named at the end of the 2026-12-04 digest from the 12-02 edition (brooker, kcsrk, unum/usearch, anthropic, zalando, dashbit), and now from this edition: [arXiv:2608.06043](https://arxiv.org/abs/2608.06043) (window-function co-evaluation — closest to this track's subject), [Databricks admission control](https://www.databricks.com/blog/fair-and-adaptive-admission-control-multi-tenant-systems), [Uber failover validation](https://www.uber.com/us/en/blog/validating-production-failovers/), [radix63 bounded buffer OOM](https://blog.radix63.dk/posts/router-out-of-memory/), and [The Old New Thing on POSIX delete](https://devblogs.microsoft.com/oldnewthing/20261203-00/?p=112918/). **The whole 2026-12-03 edition (58 stories) remains uncovered.**
