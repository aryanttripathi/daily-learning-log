<!--
entry-meta
date: 2026-12-29
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-29
slug: rocksdb-bloom-ribbon-filters
-->

# Daily Diff — 2026-12-29

**2026-12-29 · Daily Diff Digest**

**Which edition, and why.** `https://tdd.cat/` was fetched live at the start of this run and still showed
**2026-12-27** as its latest edition (`retrieved_at 2026-12-29 01:04 UTC`, stored copy); `https://tdd.cat/archive`
came back as a **stale stored copy** from `2026-12-28 03:49 UTC`, listing 12-28 and later as plain numbers with no
`href`. Fetching `https://tdd.cat/2026-12-28` directly returned a **live, published edition of 77 stories** — so the
archive index and the front page were both behind the edition itself. **This digest covers 2026-12-28**, which was
the newest edition not yet covered: the 2026-12-27 edition (39 stories) was the previous run's subject, and there is
no 2026-12-29 edition at this run's fire time (09:02 IST / 03:32 UTC). Coverage stays gap-free.

> **Procedure note for the next run.** The "archive, then drop the trailing slash" recipe that worked for seven
> consecutive runs **failed here** — the archive copy was a day old. The front page was *also* behind. What worked
> was fetching the dated path directly. Try the dated path first from now on, and treat a missing `href` in a stale
> archive copy as no evidence at all.

---

## The edition, point-wise

77 stories, roughly twice the size of recent editions. Grouped by what they are actually about, with only the items
worth a sentence called out.

**Memory, caches and false sharing (the strongest cluster).** David Álvarez-Rosa's
[cache-exploration post](https://david.alvarezrosa.com/posts/exploring-cpu-caches/) walks access latency against line
granularity from first principles. [Roaring bitmaps](https://github.com/RoaringBitmap/RoaringBitmap) reappears as the
compressed-bitset reference. Robin Linacre measures that
[adding RAM beats adding cores for DuckDB](https://www.robinlinacre.com/duckdb_2_ec2_scaling/) — directly relevant to
any LSM read path, where the block cache is the real budget. And **orlp's "Spooky False Sharing at a Distance" appears
again** (story 34); it was the previous run's deep dive and is not re-covered.

**Hashing, and the adversary nobody models.** Orson Peters'
[black-box hashdos](https://orlp.net/blog/black-box-hashdos/) is the one item this track should actually read:
attacking a hash table's collision behaviour *without* knowing its hash function. Every false-positive-rate number in
today's filter lesson assumes keys were not chosen by someone who has seen the filter, and this post is the argument
that the assumption is cheap to break. It is cited in that lesson's Further Study.

**Compression and file formats.** Two items, and the deep dive below is one of them:
["Why gzip's random-access trick silently corrupts Zstd"](https://nieyuanhong.github.io/en/posts/zstd-checkpoint/),
plus [safe-Rust `lz4_flex` beating unsafe and C implementations](https://flexineering.com/posts/lz4-1-0/) and
[Vortex Go validating its format against the reference Rust implementation](https://fclairamb.github.io/vortex-go/rust.html).

**Databases and storage.** Percona on
[logical failover slots preserving replication continuity across a PostgreSQL failover](https://www.percona.com/blog/logical-failover-slots-for-subscriptions-a-postgresql-part1-built-in-features/)
— the natural sequel to the PostgreSQL track's items 13 and 14.
[How PostgreSQL migration statements quietly block concurrent writes](https://yamen-morgan1213.github.io/) is the
lock-escalation trap written up again.
[Deterministic replay making SQLite `synchronous=NORMAL` safe](https://obeli.sk/blog/group-fsync/) proposes group
fsync with replay as the durability argument, which is a claim about the same commit-point question the SQLite track
closed on. [TigerBeetle on protocol-aware deterministic simulation testing](https://tigerbeetle.com/blog/2026-08-20-protocol-aware-dst/)
tests replica invariants rather than outputs.

**Systems and verification.** GitHub published a
[re-architecture of its internal DNS stack](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)
for resilience. Fuchsia's RFC on
[verified components](https://fuchsia.googlesource.com/fuchsia/+/892b02ca7f9e221fc7eed657f3f07ccd5a5c9257/docs/contribute/governance/rfcs/0000_verified_components.md)
quantifies the memory overhead process isolation imposes on small components. Microsoft Edge's
[Rust and Verus write-up](https://microsoftedge.github.io/edgevr/posts/From-Bug-Hunting-to-Bug-Prevention-with-Rust-and-Verus/)
argues formal verification catches the logic flaws memory safety does not. Tony Finch on
[counting large numbers of events in small floating-point registers](https://dotat.at/@/2026-12-02-approx-count.html)
is the approximate-counter primitive, useful wherever a statistics counter must not cost a cache line.

**Security.** An [SMB multichannel nonce-reuse GHASH key recovery](https://github.com/dinosn/CVE-2026-126983)
(CVE-2026-126983), an [LDAP pass-back credential-exposure write-up](https://nelsar.github.io/Axia/blog/ldap-pass-back-attack/),
[Google's Googlebot verification rule accepting any Google Cloud server](https://crawlcheck.io/blog/googles-googlebot-verification-rule-passes-any-google-cloud-server),
a [Lean web editor sandbox escape from missing Bubblewrap flags](https://blog.trailofbits.com/2026/12/22/escaping-the-lean-web-editors-sandbox/),
and a 40C3 talk on [iOS kernel read/write from PDF rendering despite MIE](https://media.ccc.de/v/40c3-3460-forcedentry-from-pdf-to-ios-kernel-read-write-with-mie).

**Compilers and runtimes.** [A Clang fork claiming 10× faster compilation via persistent headers](https://github.com/bonninr/clangwerk),
[LuaJato's copy-and-patch JIT for stock Lua](https://edubart.github.io/luajato/), and
[zero-cost failure injection for testing error recovery in Zig](https://mitchellh.com/writing/tripwire).

**Agents and LLM tooling.** The largest group by count — roughly 30 of the 77 — and the least load-bearing. The
items with an actual measurement: [async compaction preventing latency spikes in coding agents](https://mkagenius.com/writing/learnings-after-43b-tokens-use/)
(43 billion tokens of usage behind it), [multi-agent debate often losing to a single-agent baseline](https://arxiv.org/abs/2502.08788),
and [agent swarms being fast but not inherently smarter](https://jeremycai.com/writing/swarms-december-26).
[LWN on attaching seals to restrict file-descriptor capabilities in containers](https://lwn.net/SubscriberLink/1114754/3bfddc26bdba67ac/)
is in this cluster's orbit but is a real kernel-interface item.

---

## Deep dive — "Why gzip's random-access trick silently corrupts Zstd"

**Source:** [nieyuanhong.github.io/en/posts/zstd-checkpoint/](https://nieyuanhong.github.io/en/posts/zstd-checkpoint/),
published 2026-12-13 (fetched this run, no `retrieved_at` reported, i.e. live).

**Why this one.** It is a format-level correctness failure with an exact mechanism, and it sits on top of the same
question this track has been circling for a week: *when is a block boundary a safe place to resume?* Lesson 04
established that a RocksDB block trailer is self-delimiting and that block boundaries are recoverable with no index
at all. This post is the counterexample from a neighbouring format — boundaries that are findable and still not
resumable — and RocksDB stores Zstd-compressed blocks, so the distinction is not academic here.

### The gzip trick, which does work

zlib ships `zran.c`: scan a gzip stream once, and every few megabytes record **the bit offset of a deflate block plus
the 32 KiB of uncompressed output immediately before it**. To read near some offset, jump to the nearest checkpoint,
prime the inflate window with those 32 KiB, and continue. This is sound because a deflate block carries **its own
Huffman tables** and shares no other state with its predecessor. The 32 KiB window is the entire inter-block
dependency, and 32 KiB is exactly deflate's maximum match distance.

### Why the same move breaks Zstd

A Zstd block can inherit three kinds of state that are not in the window:

| Inherited state | Mechanism | Header tell |
|---|---|---|
| **Huffman literal tree** | `Literals_Block_Type == 3` (`Treeless_Literals_Block`) skips the tree and reuses the previous block's | present in the block header |
| **FSE tables** (literal-length, offset, match-length) | each can use `Repeat_Mode` (mode 3) to reuse the previous block's table | present in the block header |
| **Three repeat-offset registers** | a frame starts them at 1, 4, 8; they carry across blocks, and a sequence can name one by *code* instead of giving a distance | **not in the header at all** |

A cold resume with `ZSTD_decompressBegin_usingDict` + `ZSTD_decompressContinue` restores none of it. The outcome then
splits by *which* kind of state the block relied on, and the split is the whole point:

- **Loud failure.** A block needing an inherited Huffman tree or FSE table has nothing to decode with, and `libzstd`
  returns an error — in the author's tests, `Dictionary is corrupted`. You find out.
- **Silent failure.** A block that carries its own tables can still name a repeat offset by code. After a reset that
  register holds 1 instead of whatever it held, so the decoder copies from a *valid, in-bounds* distance. Nothing
  overflows, nothing is corrupt by `libzstd`'s lights, no error is raised, **and the output is wrong.**

The first two are advertised in the block header; the third is not, which is why it is the one that fails silently.

### The numbers, and the worked silent case

The author's measurements on an npm 11.21.3 tarball (13,837,312 bytes, `zstd` 1.5.7, `-T1`) — a cold resume attempted
at every non-first block boundary:

| Level | Non-first blocks | Hard errors | **Silently wrong** | Exact |
|---|---|---|---|---|
| `-1` | 133 | 10 | **35** | 88 |
| `-3` | 148 | 13 | **44** | 91 |
| `-9` | 200 | 107 | **20** | 73 |
| `-19` | 213 | 93 | **27** | 93 |

At `-3`, **30 % of block boundaries are silently wrong resume points** and only 9 % announce themselves. Higher levels
invert the ratio — more blocks inherit tables, so more fail loudly — which means *the safer-looking compression level
is the one that lies more often*. The error counts match the number of blocks using treeless literals or repeat-mode
FSE tables, which is the author's check that the mechanism is the one described.

The concrete silent case: block 2 of the `-3` file has its own tree and its own FSE tables, so its header advertises
nothing inherited. Its first sequence emits one literal `'p'` and then copies 20 bytes from **repeat offset #1**. In a
sequential decode that register had carried over from block 1 and pointed 1,536 bytes back, into the previous tar
entry's path. After a cold resume it holds 1 — so the decoder copies the byte before the cursor, twenty times, and
emits **twenty `p`s**. Valid output, correct length, wrong bytes, clean return code.

**The conclusion the author draws, and it is the transferable one:** a clean return from `ZSTD_decompressContinue`
does not prove a block boundary is a safe checkpoint.

### What to do instead, and what it costs

- **Serialise the internal state** — window, previous Huffman tree, three FSE tables, three repeat offsets. The author
  reports `libzstd` exposes no public API for this, so it means reaching into internal structs pinned to one library
  build. *(Stated by the author; not independently verified here.)*
- **Write independent frames.** A frame resets the window, the tables and the repeat offsets, so any frame is a legal
  entry point with the standard API. This is what the Zstd Seekable Format does, appending a skippable frame holding
  a seek table that a plain `zstd -d` ignores.

Framing is not free (single frame at `-3` / `-9`: 2,621,661 / 2,258,242 B):

| Frame size | `-3` | `-9` |
|---|---|---|
| 1,024 KiB | +6.2 % | +10.8 % |
| 256 KiB | +15.1 % | +20.7 % |
| 128 KiB | +22.2 % | +29.7 % |

At 256 KiB frames and `-3` the result is 3,017,891 B — still slightly under the gzipped tarball's 3,023,371 B. So the
honest framing of the trade is: **you can buy random access for roughly the compression ratio gzip was giving you
anyway, and you should, because the alternative is a 30 % chance of silently wrong bytes per boundary.**

```mermaid
flowchart TB
  subgraph SEQ["Sequential decode — all state carried forward"]
    direction LR
    B1["block 1<br/>own tree + own FSE"] --> B2["block 2<br/>own tree + own FSE<br/>seq: 1 literal, copy 20 @ rep#1"]
    B1 -. "window (prior output)" .-> B2
    B1 -. "Huffman tree" .-> B2
    B1 -. "3 FSE tables" .-> B2
    B1 == "rep#1 = 1536" ==> B2
    B2 --> OK["correct: copies 1,536 B back<br/>(previous tar entry's path)"]
  end

  subgraph COLD["Cold resume at the block-2 boundary"]
    direction LR
    CP["checkpoint:<br/>ZSTD_decompressBegin_usingDict<br/>+ N MiB of prior output as dict"] --> B2b["block 2<br/>(byte-identical)"]
    CP -. "window: RESTORED" .-> B2b
    CP -. "Huffman tree: RESET" .-> B2b
    CP -. "FSE tables: RESET" .-> B2b
    CP == "rep#1: RESET to 1" ==> B2b
    B2b --> BAD["in-bounds, no error,<br/>WRONG: twenty 'p' bytes"]
  end

  subgraph CLASS["Which reset is detectable"]
    direction TB
    H["Treeless_Literals_Block (type 3)<br/>needs inherited Huffman tree"] --> LOUD["header says so<br/>-> libzstd errors<br/>'Dictionary is corrupted'"]
    F["FSE Repeat_Mode (mode 3)<br/>needs inherited table"] --> LOUD
    R["repeat-offset code<br/>needs inherited rep#1/2/3"] --> SILENT["NOTHING in the header<br/>-> valid distance, valid output,<br/>clean return, wrong bytes"]
  end

  B2b --> CLASS
```

### Where it lands for this track

RocksDB writes each block's compressed payload independently and re-derives nothing across blocks — trap R10's zstd
check decompressed a `kZSTD` block payload in isolation and got back the `kNoCompression` fixture **byte-identical at
4,040 bytes**. So RocksDB is on the right side of this by construction: it pays the per-block framing cost that this
post concludes you should pay, which is part of why a 4 KB block compresses worse than a 4 MB stream would. The item
is therefore not a bug report against RocksDB — it is the measurement of what RocksDB's block granularity buys, taken
from the format next door where the bill was not paid. **Carry it to item 23** (`MultiGet` and async I/O) and to
**Part V**, where compaction rewrites whole files and the temptation to compress across block boundaries is strongest.

## Sources

- [tdd.cat — 2026-12-28 edition](https://tdd.cat/2026-12-28) (77 stories; fetched live this run)
- [tdd.cat front page](https://tdd.cat/) (`retrieved_at 2026-12-29 01:04 UTC`, stored copy — still showing 12-27)
- [tdd.cat archive](https://tdd.cat/archive) (`retrieved_at 2026-12-28 03:49 UTC`, stored copy — stale, no `href` for 12-28)
- [Why gzip's random-access trick silently corrupts Zstd](https://nieyuanhong.github.io/en/posts/zstd-checkpoint/) — the deep-dive source
- [Attacking hash tables without knowing their hash function](https://orlp.net/blog/black-box-hashdos/) — carried into today's lesson
