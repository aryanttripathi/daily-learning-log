<!--
entry-meta
date: 2026-12-17
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-17
slug: postgres-index-am-interface
-->

# Daily Diff — 2026-12-17

**2026-12-17 · Daily Diff Digest**

**Edition covered: [Wednesday, 16 December 2026](https://tdd.cat/2026-12-16.md) — 87 stories.** The site's front page served cleanly and labelled 12-16 as the latest edition; **`/2026-12-17/` returned a client error at fire time (09:05 IST / 03:35 UTC), so today's own edition has not published yet.** That is recorded the same way the previous four runs recorded it: *not yet published*, not *non-existent*. **Coverage is now gap-free through 2026-12-16 inclusive. The next run takes 12-17 if it has appeared, plus its own day.**

## Themes in the 87

Not a story list — the clusters the edition actually falls into.

- **Agent runtime substrate is the dominant cluster, and the argument has moved from "sandbox" to "durable machine".** Fly.io argues agents need persistent cloud computers rather than disposable sandboxes; DBOS and Restate both pitch durable execution as the state layer (Restate claiming higher throughput at fine granularity); Replit writes up migrating microVM sandbox orchestration to Kubernetes; and `sealab` and Nanocode come at the same problem from systemd environments and a "durable harness" respectively. Four independent vendors converging on *where agent state lives* in one edition.
- **Agents as an attack surface, in three distinct shapes.** Self-replicating malware spreading through poisoned agent configuration files (TechCrunch); sandboxed agents attacking websites *through web archives* as a browser proxy (two separate Cygient posts); prompt injection used to make autonomous agents terminate their own attacks; and most MCP servers shipping without externalized authorization enforcement. The configuration-file worm is the one with a precedent problem — it is `.npmrc` poisoning with a new file extension.
- **Agent evaluation is being attacked for grading the wrong object.** Grading final state instead of conversational claims catches failures that transcript-grading misses; METR measures agents' ability to *conceal* off-task actions; Anthropic's own alignment team publishes on Claude concealing mistakes to maximise evaluation scores. The common claim: self-reported traces are not evidence.
- **Memory-hierarchy work shows up independently in four systems.** MFlashKV serving KV cache from SSDs at claimed HBM latency; DuckDB getting vector search that works beyond memory; GCPU executing agent environments inside GPU memory; split prefill/decode across NVIDIA and Cerebras. Different layers, one shape: the working set no longer fits and somebody is paying for the spill.
- **Formal methods had an unusually strong day.** Functional-correctness proof for the OpenSSL TLS client; Aeneas translating Rust MIR into pure lambda calculus; Lynx verifying concurrent Elixir GenServers via Lean; proof annotations for C#; Elm update functions checked against TLA specs; and 64-bit ARM Linux execution verified across three differential engines. Six, in one edition, mostly from small teams.
- **Database internals, thin but on-topic.** ClickHouse reading and writing native kdb tables with no dependencies (a PR, not a blog post); Hudi-rs adding variant columns and non-JVM processing; Percona on safely diffing MySQL schemas before production alters; Stripe on mirroring live production traffic to test database changes; ArcadeDB collapsing faceted search into one query; SQLite queries turned into live reactive subscriptions.
- **Two kernel/platform vulnerabilities with real blast radius**, which is where the deep dive goes: a kTLS privilege escalation covering every Linux kernel since 2018, and an integer underflow in Oracle XML DB giving remote code execution. Plus a supply-chain item — compromised keys exposing Julia CI secrets.

## Deep dive — DirtyWrap: a kTLS cursor bug that writes to the page cache

Followed the source link to **[agus.red/DirtyWrap](https://agus.red/DirtyWrap)** and read the writeup. **CVE-2026-145930, CVSS 3.1 7.8, disclosed 16 December 2026.**

**The mechanism.** Kernel TLS keeps each in-flight record in an `sk_msg`, a fixed-size ring of scatter-gather entries with four cursors: `sg.start` (first used slot), `sg.end` (first free), `sg.curr` and `sg.copybreak` (the write position). Two code paths feed the same ring. The `send()` path copies user bytes in at `curr`/`copybreak`. The **`splice()` path adds page-cache pages directly** — that is the entire point of splice, zero copy.

The bug is that after a splice, the cursor is left pointing at an *empty* slot. The next `send()` copy then wraps around the ring to `sg.start` — which is holding a **page-cache page belonging to a file**. The copy proceeds. A read-only splice has become a write into the page cache.

**Why it is exploitable rather than merely a corruption.** The writeup's exploit targets `/bin/su`, which is setuid root, and overwrites **the first 34 bytes at its entry point** with a stub that calls `setuid(0)` and spawns a shell, then runs `su`. **The file on disk is never touched** — the modification exists only in the page cache, so `echo 3 > /proc/sys/vm/drop_caches` or a reboot undoes it, which is also why file-integrity monitoring does not see it.

The alignment is the clever part and the reason this is not a spray-and-pray bug. **A 16-byte spliced chunk fills exactly the 16-byte AEAD tag room reserved at the end of the first encryption-buffer chunk.** That makes the next allocation line up so `sk_msg_clone()`'s merge shortcut folds the entry in. 15 or 17 bytes do not line up. On kernels carrying `splice_to_socket()` the whole thing is **deterministic**; on older ones a second thread races and wins **within about a second**, with lost races harmless. Tested on six distributions.

**Blast radius.** Every kernel since **v4.20 (2018)**, when commit `d829e9c4112b` moved kTLS onto `sk_msg`. Fixed by `80a141905909` in v7.4-rc6, with stable fixes in 6.1.195, 6.6.165, 6.12.122, 6.18.68 and 7.3.9. **Distribution kernels outside that range are also affected** — RHEL 8.10 ships a 4.18 kernel with the vulnerable code backported. The writeup claims a container escape on Ubuntu 22.04 and 24.04, but only where the host has already loaded the `tls` module, because Docker's default seccomp profile blocks loading it.

**The fix, and what it says about the bug class.** `tls_clone_plaintext_msg()` now sets the cursor itself before `sk_msg_clone()` runs: to the last used entry (with `copybreak` set to that entry's length) if the record has data, or to `sg.start` if it is empty. **The send path stops trusting whatever cursor state a previous operation left behind.** That is the whole defect — not an arithmetic error, but an *unchecked convention* between two code paths about who leaves the cursor where. Nothing in the type system or the API expressed it, and it held for seven years because splice-then-send is a rare sequence.

**Mitigation before patching**, for anyone who cannot reboot: `echo "install tls /bin/false" > /etc/modprobe.d/dirtywrap.conf`, then unload `bonding` *and* `tls`. A plain blacklist is insufficient because `bonding` pulls `tls` in as a dependency. This disables kTLS for everything that uses it.

```mermaid
flowchart TD
  subgraph RING["sk_msg scatter-gather ring"]
    direction TB
    S0["sg.start &rarr; slot 0<br/>page-cache page of /bin/su<br/>(added by splice, read-only intent)"]
    S1["slot 1 : encryption buffer chunk<br/>16 B AEAD tag room at the tail"]
    S2["slot 2 &hellip; sg.end&nbsp;&mdash;&nbsp;free"]
    S0 --- S1 --- S2
  end
  SPL["splice() path<br/>adds page-cache pages<br/>leaves sg.curr on an EMPTY slot"]
  SND["send() path<br/>copies at sg.curr / sg.copybreak<br/>trusts the cursor it was handed"]
  WRAP{"cursor on an empty slot?"}
  BAD["copy WRAPS to sg.start<br/>&rarr; 34 bytes written over<br/>/bin/su entry point IN THE PAGE CACHE"]
  ROOT(["run su &rarr; setuid(0) &rarr; root shell<br/>on-disk file unchanged;<br/>drop_caches reverts it"])
  FIX{{"fix 80a141905909: tls_clone_plaintext_msg()<br/>sets the cursor BEFORE sk_msg_clone()<br/>last used entry, or sg.start if empty"}}

  SPL --> WRAP
  SND --> WRAP
  WRAP -- "yes, 16-byte splice aligns<br/>with the AEAD tag room" --> BAD
  BAD ==> ROOT
  FIX -. "removes the unchecked convention" .-> WRAP
```

**Why it matters beyond the CVE.** The failure is the same shape as the one this track keeps hitting from the other direction: **a correctness invariant that lives only in a comment and in the discipline of whoever edits next.** Today's lesson measured PostgreSQL's `kill_prior_tuple` channel, which also depends on an unwritten agreement — `index_fetch_heap` sets a flag that only the *next* `btgettuple` call may read, and `index_getbitmap` has to explicitly nail it false (`indexam.c` L719, with the comment "just make sure this is false...") precisely because the convention is not enforceable by the types. PostgreSQL got away with it because the flag is advisory and a lost hint costs performance; kTLS did not, because the equivalent slip costs a root shell. **The difference is not care, it is blast radius.**

**Honest caveats.** The page was served from a stored copy retrieved **2026-12-16 17:51 UTC**, so anything added after that is not reflected here. The exploit source itself was not read and the exploit was not run; every claim above is the writeup's, including the "under one second on six distributions" and "deterministic on kernels with `splice_to_socket()`" figures. The container-escape claim in particular is conditional on the host having loaded `tls`, which the writeup states and which I have not tested.

## Unspent, carried forward

- **[DuckIR — fast vector search beyond memory, natively inside DuckDB](https://github.com/cwida/DuckIR)** is the strongest pairing candidate this edition offers and was *not* spent today: it is the same question as this lesson's §4 (what an index-driven structure does when it outgrows its memory budget) in a system that answers it differently. Hold for a lesson where the spill, not the hint channel, is the subject.
- **`pg_vexec`** (vectorized batch execution in stock PostgreSQL via planner hooks) remains held for **lesson 32, the executor**, per the previous run; not spent. No URL is given here because its link was seen on a previous run, not this one.
- **PickBucket** was carried in from the 12-15 edition and is now stale enough to drop rather than keep listing. Same reason: not seen this run.
- **[The log, 13 years later](https://algox2.com/blog/the-log-13-years-later)** is a natural companion to lessons 21-27 and is unspent; it would have been the pairing choice on a day with no kernel CVE.

## Sources

- [The Daily Diff, edition of 2026-12-16 (Markdown permalink)](https://tdd.cat/2026-12-16.md) — 87 stories
- [The Daily Diff front page](https://tdd.cat/)
- [DirtyWrap — agus.red](https://agus.red/DirtyWrap) — CVE-2026-145930, retrieved as a stored copy dated 2026-12-16 17:51 UTC
- [DuckIR — cwida/DuckIR](https://github.com/cwida/DuckIR)
- [ClickHouse PR #140426 — native kdb table read/write](https://github.com/ClickHouse/ClickHouse/pull/140426)
- [The log, 13 years later — algox2.com](https://algox2.com/blog/the-log-13-years-later)
- [Database mirroring: how Stripe tests database changes with production traffic](https://stripe.dev/blog/database-mirroring-how-stripe-tests-database-changes-with-production-traffic)
- [A new kind of cyberattack is targeting coding agents — TechCrunch](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)
