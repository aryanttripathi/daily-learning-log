<!--
entry-meta
date: 2026-12-07
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-07
slug: postgres-ssi-dangerous-structure
-->

# Daily Diff — 2026-12-07

**2026-12-07 · Daily Diff Digest**

**Edition covered: 2026-12-05, 43 stories.** `https://tdd.cat/` served that edition at fire time (as a stored copy, `retrieved_at: 2026-12-06 14:09 UTC`), and the dated URL for today, `https://tdd.cat/2026-12-07/`, returned `client_error` — today's edition is **not yet published at fire time**, which is the same result every run has had at 09:00 IST. 2026-12-05 was also the next uncovered edition in this log's sequence, so coverage stays gap-free through it.

## The edition, by theme

**Formal methods meeting agents — the strongest cluster in the edition, and new.** Four separate items, all pointing the same way: proofs used as *localisation* tools rather than as end products.

- [Coding agents effectively find concurrency bugs using formal proofs](https://kcsrk.info/ocaml/verification/llm/2026/12/02/vibeproving-for-bug-finding/) — 124 issues filed against the OCaml 5 GC in fifteen days. **Deep dive below.**
- [Verifying Erlang and Elixir programs using embedded Lean proofs](https://dashbit.co/blog/formally-verifying-erlang-elixir-programs-with-lean) — Lean proofs embedded in BEAM-language source.
- [Connecting LemmaScript contracts to Quint closes verification gaps](https://midspiral.com/blog/lemmascript-quint-checking-lemmascript-contracts-against-quint-protocols/) — contract-level specs checked against a protocol-level model, which is the same model-vs-implementation gap the deep dive turns on.
- [Kernel-checked equivalence proofs enable trustworthy agent optimization beyond compilers](https://tacitresearch.com/blog/proved-faster-machine-code/) — an agent rewrites machine code and a kernel-checked equivalence proof is the acceptance test.

**Databases and query execution.** Thin for a 43-story day, but one item is directly on this log's beat:

- [DuckPGQ executes graph queries via joins or ephemeral CSRs](https://ladybugdb.com/duckdb-for-graphs/) — a teardown of DuckDB's SQL/PGQ extension. The mechanism is worth having: fixed-length `MATCH` patterns are rewritten into ordinary DuckDB joins by `PGQMatchFunction::MatchBindReplace`, so they inherit the optimizer and MVCC for free; anything that cannot be flattened (variable-length paths, `ANY SHORTEST`, reachability, WCC, PageRank) makes DuckPGQ "scan your tables to construct an ephemeral in-memory Compressed Sparse Row (CSR) structure on the fly" — an offsets array indexed by dense vertex ID plus a flat neighbours array — and discard it at query end. Its sharpest technical claim is that `CreateCsrVertexFunction` indexes those C arrays "directly with DuckDB's raw storage rowid… with no bounds checking" — a segfault after an uncommitted insert, an out-of-range throw after a committed delete left a rowid hole. **This is a competitor's post** (LadybugDB), its runs are described on the page itself as "independent and unaudited", and the numbers cut both ways: on LSQB, DuckDB won 7 of 9 (Q3 by 27.49×) while Ladybug won the two queries producing 269-285M intermediate rows (Q9 by 44.01×); on LDBC SNB SF1 Ladybug won 22 of 30 for a 1.65× geometric mean but a **total of 79.24 ms against 84.35 ms** — a 6% difference dressed as a win. Take the CSR-vs-joins mechanism and the rowid-indexing bug class; discount the multipliers.
- [Using database optimizers to verify language model query rewrites](https://al.radbox.org/doi/10.14778/3827998.3828074) — a VLDB DOI; not fetched.
- [Unifying text search and vectors in one Postgres index](https://www.paradedb.com/blog/filter-aware-vector-search) — already the deep dive of [2026-12-06's digest](../2026-12-06-postgres-vacuum-two-passes/daily-diff.md).

**Agent harnesses and the filesystem as an interface.** A visible convergence this week: [Mounting MCP servers as read-only filesystems](https://github.com/openai/mcpfs), [Using filesystems as a universal integration boundary for agents](https://github.com/chativy/raf), [Minimalist agent harnesses outperform prescriptive workflows on frontier models](https://microsoft.github.io/FreeHand/), [WebMCP standardizes structured tools for reliable agent actuation](https://developer.chrome.com/docs/ai/webmcp), and [Detecting when an MCP server secretly changes its tools](https://axium-lab.com/blog/mcp-rug-pull) — the last being the supply-chain problem the first four create.

**Agent security, as a distinct cluster from agent capability.** [Enforcing security rules in code outperforms prompting agents](https://postquantumdspygepa.vercel.app), [Markdown rules files fail as controls for coding agents](https://arxiv.org/abs/2611.27112), [Sound engineering solves security issues caused by agents](https://ghuntley.com/answer/), [Cross-agent KV reuse breaks LLM security review fidelity](https://arxiv.org/abs/2612.03697), and [AI agents enable cheap mass profiling by automating investigations](https://arxiv.org/abs/2612.02638). The first two make the same claim from opposite directions: a rule expressed as prose in a context window is not a control.

**Low-level performance.** [Optimizing ASCII validation from scalar loops to fast SIMD](https://modulovalue.com/blog/vectorizing-ascii-decoding/), [Hand-tuning a CPU-only inference engine doubles generation speed](https://github.com/haschka/qe), [Optimising inference on Nvidia GPUs with hand-written PTX kernels](https://github.com/lingster/decodrs), [Faster Rust compilation by replacing LLVM with C emission](https://github.com/Ataraxy-Labs/flint), and [Running unmodified Linux binaries inside an unprivileged process](https://github.com/gfire-sigs/gvx).

**Model architecture and training.** [Replacing transformer feed-forward networks with per-token column attention](https://github.com/jiaminres/drop-the-ffn), [Recurrent depth loops improve reasoning without modifying base weights](https://blog.tiltastech.com/projects/looped-qwen4-35b-recurrent-depth/), [Commitment tuning trains reasoning models without annotated rationales](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/), [PocketRL trains competitive mathematical reasoning models under five dollars](https://dualverse-ai.github.io/pocketrl/), and [Scaling agentic reinforcement learning across ten thousand accelerator clusters](https://huggingface.co/blog/MiniMaxAI/forge-v2).

**Also in the edition**, by one-line topic: [semantic collapse in interacting LLMs](https://www.nature.com/articles/s42256-026-01345-2) (listed twice, once with a cookie-error URL) · [precision in type-system design](https://dashbit.co/blog/precision-in-type-system-design) · [context propagation as a weakest-link problem](https://contextpropagation.io/) · [gumption traps for agents](https://draft.caps.is/posts/gumption-traps-for-agents/) · [orbital AI and chip operating temperature](https://theorbiteconomy.com/research/orbital-ai-heat) · [post-quantum Git over SSH](https://pushin.eu/blog/2026-12-04-post-quantum-ssh) · [post-quantum secure boot for microcontrollers](https://github.com/microtun/microtun-boot) · [Rails as a compilation target spec](https://github.com/roundhouse-rb/roundhouse) · [diskless workerd-os](https://workerd-os.pages.dev/) · [differential fuzzing of token masking](https://github.com/Flotrpy/sieve-df) · [proactive compute for idle agents](https://proactive-compute.stanford.edu/) · [visual harnesses for multimodal models](https://vista-research.github.io/) · [LLM inference engines from kernels up](https://ai-inference-engineering-from-scrat.vercel.app/) · [LLMs as verified stochastic compilers](https://github.com/Fortuna-laboratories/lemma/) · [Claude learns to paint](https://claude-learns-to-paint.pages.dev/).

---

## Deep dive: proofs that find bugs by failing

**[Coding agents effectively find concurrency bugs using formal proofs](https://kcsrk.info/ocaml/verification/llm/2026/12/02/vibeproving-for-bug-finding/)**

### What was actually done

The target is the **OCaml 5 runtime's garbage collector** — about 60k lines of C and assembly, and the component where OCaml 5's multicore story lives or dies. Coding agents (DeepSeek v4.1 Flash and Kimi K3.1 Pro, with Codex and Claude on the hardware work) were pointed at it with two jobs: write C-audit reports, and build a **model** of the collector as a transition system.

The model was written first in [Veil](https://veil.dev), a Lean framework for transition systems that discharges obligations with cvc5, and later in plain Lean. The main theorem is `reachable_inv`: **256 actions, 45,312 proof obligations, all closed in Lean's kernel with no `sorry`.**

The scoping sentence is the one that matters, and the post states it itself: *"The proof only tells us that the model satisfies its invariant. It does not tell us that the model matches the C."*

### The mechanism: a failed proof is a localiser, not a detector

This is the part worth taking away, because it inverts the usual pitch for formal methods. The post is explicit that **none of the 124 bugs was first found by a proof.** The accounting, from the post:

| Where the defects came from | Count |
|---|---|
| Reading the C | 47 |
| Running the model | 3 |
| **The proofs themselves** | **0** |

So what is the proof for? It is the thing that forces the model to be honest about interleavings. The workflow:

1. An agent splits each C operation into **several model actions wherever another domain could run in between**. This is the step that does the real work — it is a mechanical obligation to enumerate the interleaving points, and the C does not document them.
2. The model checker then explores those interleavings. For bug **#15304** it found a **10-step interleaving**, and the proof failed at the same write.
3. A proof failure that is *not* a bug is a model error, and fixing it teaches you something about the C. One failed proof produced two extra assumptions; the team then found that the model allowed root marking while minor heaps still held blocks, whereas the runtime waits until they are empty. The model was corrected and the two assumptions dropped.
4. **Vacuity is checked by making every known bug a switch in the model.** With the switch off, Lean finds a reachable state violating an invariant clause; with it on, the same steps are refused. A theorem that holds for the wrong reason fails this test.

### The bug, concretely

**#15304**: a domain sweeping a weak array can overwrite a store another domain has just made with `Weak.set`, so `Weak.get` subsequently returns `None` for a value that is live. Reproduction rates from the post: **50 of 50** with a test-only hook, and without one, **3 times on trunk and 55 times on 5.5.0**. That spread between trunk and 5.5.0 for the same race is itself the argument for the method — timing-dependent reproduction at 3/N is exactly the regime where testing stops being a reliable oracle.

Fifteen days (5-20 November) produced **124 issues: 83 public, 41 private, 67 of them concurrency**. Only **5 of the 22 public issues from the direct C audit** were concurrency bugs, while **six came out of the Veil model** (#15288, #15293, #15299, #15304, #15305, #15308). The model's yield per issue on concurrency specifically is far higher than the audit's, even though the audit found more issues overall.

```mermaid
flowchart TB
  subgraph REAL["The artefact: OCaml 5 GC, ~60k lines C and asm"]
    direction TB
    C["the C, with undocumented<br/>interleaving points"]
  end
  subgraph MODEL["The model: Veil then plain Lean, 256 actions"]
    direction TB
    SPLIT["agent splits each C operation into<br/>several actions wherever another<br/>domain could run in between"]
    MC["model checker explores interleavings<br/>e.g. the 10-step trace for #15304"]
    PROOF["reachable_inv: 45,312 obligations<br/>closed in Lean's kernel, no sorry"]
    SPLIT --> MC
    SPLIT --> PROOF
  end
  subgraph VERDICTS["What each outcome means"]
    direction TB
    V1["proof fails AND the C agrees<br/>= a real bug (6 issues)"]
    V2["proof fails AND the C disagrees<br/>= a MODEL error; fixing it is<br/>where the C gets understood"]
    V3["proof succeeds<br/>= the MODEL is sound.<br/>Says NOTHING about the C"]
  end
  subgraph VAC["Vacuity check: every known bug is a switch"]
    direction TB
    S1["switch off: Lean finds a reachable<br/>state breaking an invariant clause"]
    S2["switch on: the same steps are refused"]
    S1 --> S2
  end
  C --> SPLIT
  MC --> V1
  PROOF --> V2
  PROOF --> V3
  V3 --> S1
  V2 -. "corrected model, 2 assumptions dropped" .-> SPLIT
```

### Why this pairs with today's lesson

Today's entry is about a **sound-but-incomplete runtime test**: SSI watches for a two-edge local structure, aborts on it, and accepts false positives because the complete check — a global cycle search — is unaffordable. The gap between "dangerous structure" and "actual anomaly" is the cost of the approximation, and §4's experiment E3 pays it in full: a transaction rolled back to prevent an anomaly that provably could not occur.

The OCaml post is the same tradeoff relocated from runtime to design time, and it comes out the other way. Its artefact — the 256-action model — is a *conservative over-approximation of the interleavings*, and its false positives are proof failures that turn out to be model errors rather than bugs. The difference is what each system does with its false positives. SSI throws them away: an abort is a cost, the transaction retries, nothing is learned. The modelling workflow treats each one as the deliverable — a failed proof that is not a bug sends you back to the C, and that is where 47 of 50 defects came from.

There is a sharper way to say it. Both systems are checking a safety property they cannot decide exactly, and both pick an approximation that errs toward complaining. **SSI's complaints are discharged by aborting a transaction; the model's complaints are discharged by a human understanding the code better.** Which is to say: the honest reading of the OCaml result is not "proofs find concurrency bugs" — the post's own table says they found zero. It is that *the obligation to write a model precise enough to prove something forces you to enumerate the interleavings*, and enumerating interleavings is what finds races. That is a claim about process, and it is more useful than a claim about tooling.

## Sources

- [tdd.cat](https://tdd.cat/) — the 2026-12-05 edition as served at fire time (stored copy, `retrieved_at: 2026-12-06 14:09 UTC`). `https://tdd.cat/2026-12-07/` returned `client_error`; today's edition is not yet published at fire time.
- [kcsrk.info — Coding agents effectively find concurrency bugs using formal proofs](https://kcsrk.info/ocaml/verification/llm/2026/12/02/vibeproving-for-bug-finding/) — the deep-dive item (stored copy, `retrieved_at: 2026-12-06 21:34 UTC`).
- [ladybugdb.com — DuckDB for graphs](https://ladybugdb.com/duckdb-for-graphs/) — the DuckPGQ teardown (stored copy, `retrieved_at: 2026-12-06 22:15 UTC`).
- All other links above are the source URLs as listed in that edition of tdd.cat; they were seen in the edition listing this run and not individually fetched.
