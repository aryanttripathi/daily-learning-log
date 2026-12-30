<!--
entry-meta
date: 2026-12-30
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-30
slug: rocksdb-meta-blocks-properties-identity
-->

# Daily Diff — 2026-12-30

**2026-12-30 · Daily Diff Digest**

**Edition covered: Tuesday, December 29, 2026 — 55 stories.** Procedure note, trap (93): the dated path was fetched **first** this run and it worked on the first try — `https://tdd.cat/2026-12-29` returned a live 55-story edition with **no `retrieved_at` note**, i.e. not a stored copy. A second fetch of `https://tdd.cat/2026-12-30` confirmed today's edition is not yet published at 03:32 UTC / 09:02 IST (client error). Neither the archive nor the front page was touched, which is the first run in eight to find its edition without them. **Coverage is now gap-free through 2026-12-29 inclusive**, closing the one-day gap that the 12-29 run's choice of the 12-28 edition left open.

Trap (87) recurred for a **sixth** consecutive run on a *source* fetch rather than on tdd.cat: the GenDB-V repository page came back as a stored copy dated **2026-11-04 10:43 UTC**, nearly two months stale, while the deep-dive source was fresh at 2026-12-29 19:25 UTC. Read `retrieved_at` on every fetch and state it; a stale copy is still usable evidence for what a project *claims*, but not for its current state.

## The Edition, Point-Wise

Fifty-five stories, heavier on security and model-serving than on systems. Six clusters.

**Kernel and network security — the two biggest items, and they are the same bug.** `ConfusedTCP` appears twice: the [oss-security disclosure](https://www.openwall.com/lists/oss-security/2026/12/29/9) and a [technical explainer](https://agus.red/ConfusedTCP). A dual-stack IPv4/IPv6 handling flaw gives remote kernel memory corruption; it is the deep dive below. Alongside it, a [glibc character-set flaw](https://wakefield.co/research/glibc-local-privilege-escalation) turns error-message formatting into passwordless local root, and the [Ansible Galaxy zero-day](https://lava.security/blog/ansible-galaxy-zero-day-breach) compromised production servers and credentials — a supply-chain exposure for anyone pulling roles unpinned.

**Databases and storage — four items worth this log's attention.** [GenDB-V](https://github.com/GenLang-V/GenDB-V) is the one to argue with: an LLM agent writes a Rust query engine *and its Verus proofs* against `SQLSpec` (a formal SQL semantics modelled on PostgreSQL), runs only what Verus accepts, and reports **51.6× over DuckDB and 22.0× over Umbra on TPC-H (22 queries)**, 61.3×/28.3× on a 6-query SEC-EDGAR workload (arXiv 2611.02779). The honest reading: the proof is relative to SQLSpec, the page does not say the SQL→SQLSpec translation is itself verified, and no hardware, scale factor or competitor versions are given — so treat the speedups as "a specialised, workload-specific engine beat general-purpose engines by a lot", which is exactly what a per-query synthesiser should do, and the *verified* part as the real contribution. [ParadeDB's filter-aware vector search](https://www.paradedb.com/blog/filter-aware-vector-search) folds text and vector retrieval into one Postgres index so a filter can be pushed into the ANN traversal rather than applied after it. [groundcover's Bucket Streamer](https://www.groundcover.com/blog/building-a-clickhouse-ingestion-service-with-bucket-streamer) replaces ClickHouse's `S3Queue` to stop losing data during ingest bursts. And an [S3 append proxy](https://s1liconcow.github.io/s3-append-proxy/) adds an append primitive to object storage, enough to run Redis on top of it.

**Crash consistency and verification.** [Deterministic power-loss testing](https://asknau.com/en/tech-blog/2026/12/12/power-cut-replay/) is the item most directly relevant to items 10, 14 and 18 of this track, and it was fetched this run (after one server error, on retry). It runs `strace -f`, keeps only the file-mutating calls (`open`, `write`, `rename`, `unlink`, `truncate`, `fsync`), and for **every point in that log** rebuilds the directory as it would have survived a power cut there — under an **ext4-defaults model**, a **strict model** where any unsynced data may be missing, and a **"killed" model** where the process dies but the kernel lives, so unsynced data survives and the run simply stops. Writes over **4 KiB are split into 4 KiB pieces** so a cut can land mid-write. The user supplies the predicate ("does it parse", "does the database open") and the tool lists the states that fail it; the worked example, `json.dump` into `open(path, "w")`, yields **four states, one of which fails** — the config file is empty after the truncate. **Carry this to item 10 and item 18**: it is the cheapest crash-consistency harness this log has seen, it needs no power control, and RocksDB's WAL and MANIFEST are exactly the two files whose post-cut states an `fsync`-aware replayer can enumerate. Also: a [verified WebAssembly compiler](https://arxiv.org/abs/2612.42643) built from human-written specs plus AI-assisted Rocq proofs, [Leap](https://github.com/zksecurity/leap) (a verified Lean 4 kernel in Rust), and [Merkle tree certificates](https://blog.magnolia-ca.eu/signer/) for bounding CA-compromise damage on append-only logs.

**Compilers and small systems, the fun end.** [sectorc](https://github.com/xorvoid/sectorc) fits a working C compiler in a 512-byte boot sector. [Fil-C](https://media.ccc.de/v/40c3-2821-how-fil-c-makes-c-memory-safe) makes legacy C memory-safe by pointer instrumentation, with a [companion piece on what enabling FFI costs](https://fil-c.org/extern_fil) that pairs instructively with ConfusedTCP: both are about what happens when a pointer's type is believed rather than checked. [Carnage](https://github.com/stefanpenner/carnage) isolates crate changes to cut redundant Rust rebuilds, and [edge counter placement for exact block profiling is proved NP-complete](https://arxiv.org/abs/2612.33260).

**Models on small hardware.** [254 KB neural speech synthesis on an ESP32-C3](https://kantiai.com/), [lossless BF16 weight compression](https://github.com/AmaLS367/AmaFloat), [ShrinkRay](https://github.com/tarulahsan/ShrinkRay) (quantise and check whether it fits in flash *and* RAM), [tinytranslate](https://github.com/dkaraush/tinytranslate) across 82 languages on-device, [DrawerLLM](https://yazlabs.com/case-studies/drawerllm/) turning idle Android phones into Vulkan llama servers, and a result that [lower weight-reconstruction error during quantisation can worsen perplexity](https://pradeepto.qzz.io/writing/when-better-reconstruction-hurts-perplexity) — a reminder that the proxy metric is not the objective.

**Agents, and the parts of that cluster with real content.** [Prior answers make agents skip verification](https://arxiv.org/abs/2612.43858) — existing notes and peer answers cause LLM agents to stop looking for evidence, which is a finding about *this* log's own method, not just about agents. [MinefieldBench](https://security.domainfa.com/minefieldbench) benchmarks resilience against deceptive tarpits, a [conlang bypasses prompt guardrails](https://media.ccc.de/v/40c3-3192-i-broke-your-secure-agent-by-teaching-it-a-novel-conlang), [tool-call style attributes open models to their proprietary teachers](https://arxiv.org/abs/2612.43650), and [pass@k with cheap models can beat one frontier attempt on a fixed budget](https://lukasschwab.me/blog/gen/pass-at-k). Also [Shopify moving context-heavy tasks to self-hosted post-trained open models](https://shopify.engineering/open-model-task-experts) and [small open groundedness models for RAG hallucination detection](https://ctxflow.sh/blog/open-groundedness-models-for-rag/).

## Deep Dive: ConfusedTCP — a Placeholder Nobody Marked

**Why this one.** It is objectively the edition's biggest item (two stories, a CVE, three stable branches unpatched at publication), and its mechanism is the exact shape of today's lesson: **a value written into a structure with nothing in the structure saying what the value means.** Lesson 07 spent its day on a zero placeholder whose only marker is a separate property, and on reserved footer bytes whose meaning is inferred from a version number. This is that failure mode in the Linux kernel, nineteen years old.

Source: [agus.red/ConfusedTCP](https://agus.red/ConfusedTCP), fetched this run (`retrieved_at` 2026-12-29 19:25 UTC, stored copy).

**The mechanism, in four steps.**

1. **No field says which family a socket speaks.** `struct sock.sk_family` stays `AF_INET6` on a socket that is currently sending IPv4. Dual-stack is a property of the *traffic*, not of the struct, and the struct has no place to record it.
2. **The placeholder.** Accepted IPv6 connections get `127.0.0.6` written into `sk_daddr`, `sk_rcv_saddr` and `inet_saddr`, **with nothing marking it as fake.** It is a sentinel that looks exactly like a real loopback address.
3. **The lookup.** An ICMPv4 "fragmentation needed" error quoting a packet with `127.0.0.6` as both addresses makes the kernel find that socket from the quoted header. Before the fix, `ipv4_sk_update_pmtu()` in `net/ipv4/route.c` did not check that the socket was actually speaking IPv4, and stored a `struct rtable` into `sk_dst_cache`.
4. **The confusion.** The IPv6 send path, `ip6_xmit()`, reads `sk_dst_cache` as a `struct rt6_info`. `rtable` is **176 bytes**; `rt6_info` is **224**. The read runs **32 bytes past the end** of the IPv4 route.

```mermaid
flowchart TB
  A["accept() on AF_INET6 socket<br/>sk_family = AF_INET6 (stays)"] --> B["v4-mapped peer:<br/>sk_daddr = sk_rcv_saddr = 127.0.0.6<br/>NO field marks this as a placeholder"]
  B --> C["attacker sends ICMPv4<br/>'fragmentation needed'<br/>quoting 127.0.0.6 -> 127.0.0.6"]
  C --> D{"reach the socket<br/>under the IPv4 key?"}
  D -->|"hash collision: ~2^32 guesses,<br/>4 packets each, avg 16.1 h/server (6 tests);<br/>keys fixed until reboot, so reusable"| E
  D -->|"SYN cookie on v4-mapped: ~2^29 ACKs,<br/>no feedback per guess; lab panic in 48 min"| E
  D -->|"L2TP over UDP/IPv6 bound to ::<br/>no guessing, non-default config"| E
  E["ipv4_sk_update_pmtu()<br/>net/ipv4/route.c<br/>(pre-fix: no IPv4 check)"] --> F["sk_dst_cache := struct rtable<br/>176 bytes"]
  F --> G["ip6_xmit() reads it as<br/>struct rt6_info, 224 bytes"]
  G --> H["out-of-bounds read 32 bytes<br/>past the IPv4 route<br/>-> memory corruption, lab RCE"]
  I["FIX in v7.4 (10d1066aa67c):<br/>tcp_v4_err / udp_err / ipv4_sk_update_pmtu<br/>ignore errors for non-IPv4 sockets<br/>(TCP checks icsk_af_ops, UDP the local address)"] -.->|"blocks step 4, not step 2"| E
  style B fill:#ffe0e0,stroke:#cc0000
  style H fill:#ffd0d0,stroke:#cc0000
```

**What it changes.** CVE-2026-157840, CVSS 3.1 **8.1**. Introduced in `1da177e4c3f4` (2.6.12-rc2, **2005**); memory corruption became reachable in v3.6 (2012, `80d0a69fc577`); the L2TP route appeared in v3.8 and the SYN-cookie route in v5.12. Fixed in **v7.4** (`10d1066aa67c`), with stable releases **7.3.11** and **6.18.71** — and, per the page, **no patch for 6.12, 6.6 or 6.1 at publication**, which is why the PoC is withheld despite a demonstrated lab RCE.

**The determinism claim deserves care, and the page is honest about it.** "Deterministic" applies to the *corruption given the right socket*, not to reaching it. The hash route needs ~2³² guesses at four packets each and averaged **16.1 hours per server over 6 tests** — but the hash keys are fixed until reboot, so a found tuple is permanently reusable, which is the part that makes it practical. The SYN-cookie route is ~2²⁹ single-ACK guesses with **no feedback on a wrong guess** (the kernel drops SYNs from v4-mapped addresses but not ACKs) and produced a lab panic in 48 minutes. Only the L2TP-over-IPv6-on-`::` route needs no guessing, and it is not a default configuration.

**Mitigations if unpatched**, both namespace-local and neither surviving reboot: drop inbound ICMP destination-unreachable packets from non-loopback interfaces quoting `127.0.0.6` (an `iptables` u32 match on `0x7f000006`), and for L2TP tunnels over UDP/IPv6 with no peer port, `net.ipv4.ip_no_pmtu_disc=2` — which also disables IPv4 PMTU discovery and can hang connections.

**The carry into this track, stated as a principle rather than an analogy.** The patch fixes the *check* and leaves the *design* — a struct that cannot say what it holds — in place, which the page says in as many words. Today's lesson found three instances of the same design in one SST: the global-seqno zero placeholder, recognisable as a placeholder only because a *different* property says the file is external; the 16 reserved footer bytes and 8 feature-flag bytes, whose meaning is inferred from a `format_version` in a different part of the footer; and `rocksdb.format.version`, which is `00` on an 8.9.1 file and means nothing. RocksDB's version of the mitigation is the one ConfusedTCP lacked: the **extended magic number** `3e 00 7a 00`, chosen so that a corrupted `format_version` decodes as obviously invalid handles rather than as plausible ones ([`format.cc` L245-L249](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L245-L249)). **That is what marking a placeholder looks like, and it is four bytes.** Carry the pattern to **item 15** (`version_edit.cc`'s tagged MANIFEST records, where every field *is* self-describing — the contrast is the point) and to **item 34** (`error_handler.cc`, which has to decide what a structure means when it is already damaged).

## Sources

- [https://tdd.cat/2026-12-29](https://tdd.cat/2026-12-29) — the edition, 55 stories, fetched live this run (no `retrieved_at` note)
- [https://agus.red/ConfusedTCP](https://agus.red/ConfusedTCP) — deep-dive source, `retrieved_at` 2026-12-29 19:25 UTC (stored copy)
- [https://github.com/GenLang-V/GenDB-V](https://github.com/GenLang-V/GenDB-V) — `retrieved_at` 2026-11-04 10:43 UTC (stored copy, ~2 months stale; trap 87)
- [https://asknau.com/en/tech-blog/2026/12/12/power-cut-replay/](https://asknau.com/en/tech-blog/2026/12/12/power-cut-replay/) — fetched on retry after one server error
- [`table/format.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc) at `3f56cbf4` — the extended-magic rationale quoted above
- Story links in the point-wise section are as they appeared in the fetched 2026-12-29 edition; only the three pages above were opened this run.
