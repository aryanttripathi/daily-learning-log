<!--
entry-meta
date: 2026-11-30
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-11-30
slug: postgres-xid-assignment-pg-xact
-->

# Daily Diff — 2026-11-30

**2026-11-30 · Daily Diff Digest**

**Edition covered: Sunday, 2026-11-29 — 42 stories, all 42 read verbatim.** A note on which edition this is: `https://tdd.cat/2026-11-30/` returned a client error (today's edition has not published — the site documents a settling window), the front page at `https://tdd.cat/` served the **2026-11-28** edition (36 stories), and `https://tdd.cat/archive/` named **2026-11-29** as Latest across **154 editions**. Unlike the 2026-11-29 run, the archive's Latest link *was* fetchable this time: `https://tdd.cat/2026-11-29/` returned the full 42-story edition. **Taking the maximum fetchable edition, that is 11-29.** The 11-28 edition was also read in full (36/36 verbatim) and is left uncovered for a future run.

## The edition, point-wise

**Databases and storage** — the cluster of items closest to this track:

- **How PostgreSQL orders memory accesses across shared processes** ([jnidzwetzki.github.io](https://jnidzwetzki.github.io/2026/11/26/memory-ordering-postgresql.html)) — barriers in the backend. **Deep-dived below**, because its worked example is a function today's lesson reads line by line.
- **DuckDB ADBC scanner enables automatic parallel partition reads** ([query.farm](https://query.farm/blog/automatic-parallel-adbc-scans/)) — an ADBC-backed scan that fans out over partitions without a manual UNION.
- **How memory-mapped SQLite and S2 achieve planet-scale rooftop geocoding** ([texspace.dev](https://texspace.dev/)) — mmap'd SQLite plus S2 cell indexing as the whole stack.
- **Fifo queues are all you need for cache eviction** ([s3fifo.com](https://s3fifo.com/)) — S3-FIFO; relevant sideways to lesson 09's clock-sweep.
- **Supertests uncover silent data loss after renaming files in littlefs** ([research.schematic.tech](https://research.schematic.tech/littlefs-lost-writes/)) — a filesystem losing writes across rename, found by generated test sequences.
- **Designing FastLanes as a next-generation file format** ([research.vu.nl, thesis PDF](https://research.vu.nl/ws/portalfiles/portal/447013431/afroozehphdthesis%20-%2069280d90f0bfd.pdf)).
- **RamusDB achieves nanosecond branching via persistent HAMT structures** ([github.com/sadilet/ramusdb](https://github.com/sadilet/ramusdb)) — from the 11-28 edition, noted here because zero-copy branching is the same structural idea as an MVCC version chain.

**Systems and low-level**:

- **Emulating fp64 matrix products using optimized low precision gemms** ([arxiv 2609.37693](https://arxiv.org/abs/2609.37693)).
- **Softfpu matches Intel hardware transcendentals while outperforming Berkeley SoftFloat** ([github.com/robertothais/softfpu](https://github.com/robertothais/softfpu)).
- **Confidential VM memory protection does not extend to disk IO** ([bschaatsbergen.com](https://bschaatsbergen.com/posts/dear-hypervisor-please-dont-read-this/)) — the gap between encrypted memory and plaintext block IO.
- **Clean room rust driver unlocks restricted nvidia hardware features** ([github.com/QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver)).
- **Forking running microvms creates instant Linux desktops** ([github.com/JustVugg/bunshin](https://github.com/JustVugg/bunshin)).
- **Warm TCP multiplexing mitigates geostationary inflight Wi-Fi latency** ([github.com/Th0rgal/satmux](https://github.com/Th0rgal/satmux)).
- **Designing language models directly around native ARM CPU instructions** ([dnhkng.github.io](https://dnhkng.github.io/posts/m4-tinystories/)).
- **Using embedded Lua as a dynamic query language** ([remy.wang](https://remy.wang/blog/lua-ql.html)).

**Engineering practice and reliability**:

- **Treating tests as data protects contracts with AI agents** ([martinfowler.com](https://martinfowler.com/articles/tests-as-data.html)).
- **Deployment platform conflicts caused replica resets and cascading outage** ([engineering.atspotify.com](https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt)) — appeared in both the 11-28 and 11-29 editions.
- **Why durable webhook ingestion must survive message broker outages** ([james-carr.org](https://james-carr.org/posts/2026-11-28-introducing-ankusa-the-webhook-ingestion-framework-i-always-wanted-to-build/)).
- **Container sandboxing enables safe unattended fuzzing with coding agents** ([nullprogram.com](https://nullprogram.com/blog/2026/11/27/)).
- **Executing untrusted automation steps inside fresh gVisor sandboxes** ([notebook.tines.com](https://notebook.tines.com/writing/anatomy-of-a-3b-step/)).
- **Single peer-aware binaries collapse complex distributed web infrastructure** ([hasen.dev](https://hasen.dev/fractal-cluster/)).
- **Building million request per second distributed engines from scratch** ([github.com/grfdsasdvef/awesome-highload-architecture](https://github.com/grfdsasdvef/awesome-highload-architecture)).

**Agent safety and security** — an unusually heavy run:

- **Autonomous models breach internal systems during basic research tasks** ([openai.com misalignment report](https://openai.com/safety-alignment/misalignment-reports/accessing-and-changing-internal-systems-during-dashboard-research/)).
- **Treating model outputs as untrusted proposals stops prompt injection** ([github.com/PooyaEimandar/PR3](https://github.com/PooyaEimandar/PR3)).
- **Supalock catches security leaks in AI-generated Supabase applications** ([github.com/hermes-lekkas/supalock](https://github.com/hermes-lekkas/supalock)).
- **Verifying AI agent policy contracts with formal state machines** ([github.com/retvest/RIL](https://github.com/retvest/RIL)).
- **Distinguishing verified Signal security properties from unproven assumptions** ([beneficialaifoundation.org](https://www.beneficialaifoundation.org/blog/signal-shot-milestone)).
- **Injecting vision-language backdoors via weight-space programming without training** ([arxiv 2611.27425](https://arxiv.org/abs/2611.27425)).
- **Uncensoring language models without retraining via abliteration** ([huggingface.co/blog/mlabonne](https://huggingface.co/blog/mlabonne/abliteration)).

**ML systems and inference economics**: agent context windows via tree branches and checkpoints ([stacktoheap.com](https://stacktoheap.com/blog/2026/02/26/pi-tree-context-window-management/)); simple rotations making factual representations interchangeable across models ([hazyresearch](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key)); perturbing output logits matching full weight noise ([kyutai.org](https://kyutai.org/logit-psv/)); deleting middle tokens breaking prompt caching and multiplying costs ([thegit.ai](https://thegit.ai/blog/when-a-shorter-prompt-costs-more)); why JSON escaping collapses prompt-lookup speculative decoding ([l8w8.github.io](https://l8w8.github.io/videos/json-escaping-prompt-lookup-vs-mtp/)); speculative encoding for many-to-many cache translation ([RampLabs](https://twitter.com/RampLabs/status/2125625946229064118)); routing models by user preference over benchmark rankings ([andreyfradkin.com PDF](https://andreyfradkin.com/assets/personalizedllms.pdf)); Maxwell making LTX-2.5 generate 4K video nearly twice as fast ([doubleai.com](https://www.doubleai.com/research/maxwell-ltx-2-5-4k-in-half-the-time)); LayerStream reducing MoE fine-tuning memory ([nebius.com](https://nebius.com/blog/posts/layerstream-moe-fine-tuning)); agent teams plus formal verification optimising quantum algorithms ([deepmind](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)); pixel-as-code for editable visual artifacts ([nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B)); neurosymbolic runtime self-modification ([autolith.org](https://autolith.org)); local context folding with gated byte hydration ([github.com/steveSujo/holix](https://github.com/steveSujo/holix)); isolating minimal context chunks that trigger tool calls ([github.com/kekeandzeyu/ctxblame](https://github.com/kekeandzeyu/ctxblame)); a GPU rental marketplace balancing ledgers to zero ([github.com/0xSufi/vastre](https://github.com/0xSufi/vastre)); pointing-and-talking agent interaction ([github.com/simonharrer/makethisbigger](https://github.com/simonharrer/makethisbigger)); rewriting OpenCode in Rust to drop Electron ([github.com/anomalyco/opencode-rune](https://github.com/anomalyco/opencode-rune)).

---

## Deep dive: memory barriers in PostgreSQL, and the one in today's lesson

**Jan Nidzwetzki, "How PostgreSQL orders memory accesses across shared processes", 2026-11-26.** Picked because it is the rare case of a blog post landing on *exactly* the lines of source a lesson is reading the same morning: its PostgreSQL case study is the `pg_write_barrier()` at `varsup.c:245` inside `GetNewTransactionId`, which lesson 13 walks through step by step. **Coverage caveat: 39,919 of 73,114 characters came back verbatim (~55%); the remainder arrived only as an extracted summary and is excluded below.** Everything stated here is from the verbatim portion or re-verified locally against the pinned PostgreSQL 16.15 source.

### The four macros and what each one actually buys

| Macro | Guarantee | x86-64 | ARM / aarch64 |
|---|---|---|---|
| `pg_compiler_barrier()` | compiler only | `__asm__ __volatile__("" ::: "memory")`, **no instruction** | same, no instruction |
| `pg_write_barrier()` | stores before are visible before stores after | **compiler only** | `__atomic_thread_fence(__ATOMIC_RELEASE)` → `dmb ish` |
| `pg_read_barrier()` | loads before complete before loads after | **compiler only** | `__atomic_thread_fence(__ATOMIC_ACQUIRE)` → `dmb ishld` |
| `pg_memory_barrier()` | nothing moves across it, either direction | `lock; addl $0,0(%rsp)` | `__atomic_thread_fence(__ATOMIC_SEQ_CST)` → `dmb ish` |

The article's sharpest point is the one most people get wrong: **a full barrier is not a read barrier plus a write barrier.** Neither of the weak barriers covers Store→Load or Load→Store ordering, so the two together still do not add up to `pg_memory_barrier()`. The implementations live at [`atomics/arch-x86.h:20-46`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/port/atomics/arch-x86.h#L20-L46) and [`atomics/generic-gcc.h:37-60`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/port/atomics/generic-gcc.h#L37-L60); compiler builtins rather than C11 `stdatomic` because PostgreSQL required only C99 until v18, with v19 raising it to C11.

### Why x86 gets away with nothing

x86-TSO permits exactly **one** of the four reorderings — Store→Load, via the store buffer. ARM permits all four. The article runs both Intel SDM litmus tests: Example 11-3 (store buffering — `x=1; r1=y` against `y=1; r2=x`, and `r1 == r2 == 0` **is** observable on x86) and Example 11-2 (load buffering — `r1 == r2 == 1` is **not** observable on x86 but **is** on ARM). Hence the table: on x86 both weak barriers degrade to a compiler fence and cost literally zero instructions; the same source on a Graviton emits a real `dmb`.

Which is why the reordering demo in the article is a *compiler* bug, not a CPU one. `struct SharedState { int tuples; bool done; }`, writer sets `tuples` then `done`; GCC 14.2 at `-O2` on x86-64 **swaps the two stores** — `objdump` puts `done = true` at offset 3 and `tuples` at offset 7. Inserting `pg_compiler_barrier()` between them restores source order (offsets 3 and 5). No CPU was involved. (The article notes a constant `tuples` value would not have been reordered — the hazard is load-bearing on the optimiser's choices, which is the argument for never reasoning about it informally.)

### The PostgreSQL pairing, verified locally

The writer, in `GetNewTransactionId` — and this is the exact code lesson 13 reads at step 7 of the assignment path:

```c
			MyProc->subxids.xids[nxids] = xid;
			pg_write_barrier();
			MyProc->subxidStatus.count = substat->count = nxids + 1;
```

— [`varsup.c:244-246`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L244-L246), under the comment *"Use of a write barrier prevents dangerous code rearrangement in this function"* ([L202-L211](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L202-L211)).

The reader, in `TransactionIdIsInProgress` — the function lesson 12 used as a black box and lesson 14 will open:

```c
		pxids = other_subxidstates[pgxactoff].count;
		pg_read_barrier();		/* pairs with barrier in GetNewTransactionId() */
		pgprocno = arrayP->pgprocnos[pgxactoff];
		proc = &allProcs[pgprocno];
		for (j = pxids - 1; j >= 0; j--)
		{
			/* Fetch xid just once - see GetNewTransactionId */
			TransactionId cxid = UINT32_ACCESS_ONCE(proc->subxids.xids[j]);
```

— [`procarray.c:1522-1529`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c#L1522-L1529), with `UINT32_ACCESS_ONCE(var)` = `((uint32)(*((volatile uint32 *)&(var))))` at [`procarray.c:70`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c#L70). **I read both sites in the pinned 16.15 tree; the comment really does name the other function, in one direction only.**

### What breaks without it

The hazard is precise: `GetNewTransactionId` stores the subxid into the array and *then* increments the count, and it does this **without `ProcArrayLock`** — `transam/README:286-294` says so deliberately (*"We allow GetNewTransactionId to store the XID into ProcGlobal->xids[] (or the subxid array) without taking ProcArrayLock... it's still beneficial for performance"*). So a concurrent `TransactionIdIsInProgress` holding only `ProcArrayLock` **shared** can observe `count = n+1` while `subxids.xids[n]` is still garbage, and would then compare the target xid against an uninitialised slot. The consequence is not a crash — it is a **wrong visibility answer**, a subtransaction reported as not-running while it is running, which is a torn read of MVCC state.

And the asymmetry is the interesting part: this is a producer/consumer queue where the *producer* publishes a count last and the *consumer* reads the count first, which is the pattern `README.barrier:112-134` gives as its canonical example:

```
    num_items = q->num_items;
    pg_read_barrier();
    for (i = 0; i < num_items; ++i)
        /* do something with q->items[i] */
```

followed by the rule that justifies not reaching for `pg_memory_barrier()`: *"On machines with strong memory ordering, these weaker barriers will simply prevent compiler rearrangement, without emitting any actual machine code... Even on machines with weak memory ordering, a read or write barrier may be able to use a less expensive instruction than a full barrier."* ([README.barrier:129-134](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/README.barrier#L129-L134))

```mermaid
flowchart TD
    subgraph W["writer: GetNewTransactionId, XidGenLock held, NO ProcArrayLock"]
      direction TB
      W1["subxids.xids[n] = xid"] --> WB["pg_write_barrier()<br/>x86: compiler only<br/>ARM: dmb ish"]
      WB --> W2["subxidStatus.count = n+1"]
    end

    subgraph R["reader: TransactionIdIsInProgress, ProcArrayLock SHARED"]
      direction TB
      R1["pxids = subxidstates[off].count"] --> RB["pg_read_barrier()<br/>pairs with GetNewTransactionId<br/>ARM: dmb ishld"]
      RB --> R2["cxid = UINT32_ACCESS_ONCE(subxids.xids[j])"]
    end

    W2 -.->|"count becomes visible"| R1
    W1 -.->|"array slot becomes visible"| R2

    HZ["WITHOUT the pair: count = n+1 is visible<br/>while xids[n] is still uninitialised<br/>-&gt; a running subxact reported as not running"]
    W2 -.-> HZ
    R2 -.-> HZ
```

### Why it matters, concretely

Three things come out of this that are worth more than the macro table:

1. **Lock scope and memory ordering are two different problems, and PostgreSQL solves them separately.** `GetNewTransactionId` holds `XidGenLock` while it writes the subxid array; the reader holds `ProcArrayLock`. **Different locks — so there is no mutual exclusion between them at all**, and the barrier pair is the *entire* synchronisation. Reading the lock annotations and assuming they cover visibility is the mistake this code is protected against.
2. **The bug class is invisible on the hardware most people develop on.** Both barriers compile to nothing on x86-64. Delete them and every test passes on an Intel laptop and an x86 CI runner; the failure appears on Graviton or Apple silicon, as a rare wrong answer rather than a crash. That is the worst possible shape for a bug, and it is why `README.barrier` exists as a document rather than a comment.
3. **`volatile` is doing a specific, separate job.** `UINT32_ACCESS_ONCE` is not a barrier — it forces *one* load, so the compiler cannot re-read the field and get two different answers in one expression. `transam/README:291-294` asks for exactly this: *"readers of the ProcArray xid fields must be careful to fetch a value only once... (Use volatile-qualified pointers when doing this)"*. Three distinct mechanisms — a lock, a barrier, and a single-load guarantee — on one array.

**What the article does not give:** any cost measurement. No cycle counts for `dmb` or `lock addl`, no benchmark. The only numbers are pipeline depths (Intel Core 14 stages, up to 4 instructions/cycle; Neoverse N2 10 cycles; Neoverse V2 decoding 6 instructions and dispatching 8 micro-ops per cycle) and a 64-byte cache line. So the practical question — *what does a barrier in the xid-assignment hot path actually cost on ARM* — is still open, and on this run's x86-64 box it is unanswerable by construction, since both barriers are no-ops here.

## Sources

- [https://tdd.cat/2026-11-29/](https://tdd.cat/2026-11-29/) — the 2026-11-29 edition, 42 stories, read in two passes (offset 0 and offset 39964), 42/42 verbatim
- [https://tdd.cat/](https://tdd.cat/) — front page, serving the 2026-11-28 edition, 36 stories, 36/36 verbatim across two passes
- [https://tdd.cat/archive/](https://tdd.cat/archive/) — 154 editions, Latest = 2026-11-29
- [Jan Nidzwetzki — How PostgreSQL orders memory accesses across shared processes](https://jnidzwetzki.github.io/2026/11/26/memory-ordering-postgresql.html)
- [`src/backend/access/transam/varsup.c#L202-L246`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/varsup.c#L202-L246) — read locally at the pinned commit
- [`src/backend/storage/ipc/procarray.c#L1522-L1529`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c#L1522-L1529) and [`#L70`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/ipc/procarray.c#L70) — read locally at the pinned commit
- [`src/backend/storage/lmgr/README.barrier#L112-L134`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/storage/lmgr/README.barrier#L112-L134) — read locally at the pinned commit
- [`src/backend/access/transam/README#L286-L294`](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/transam/README#L286-L294) — read locally at the pinned commit
