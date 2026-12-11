<!--
entry-meta
date: 2026-12-11
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-11
slug: postgres-checkpoints-redo-spread-writes
-->

# Daily Diff — 2026-12-11

**2026-12-11 · Daily Diff Digest**

**Two editions, because the ledger had fallen two days behind.** `TRACK.md` recorded coverage through **2026-12-08** with 12-09 next in line; on 12-11 that leaves 12-09 *and* 12-10 unread, and taking one per run makes the lag permanent. This digest covers **both**, which restores gap-free coverage of 11-08 through 12-10. Both pages came back as stored copies (12-09 retrieved 2026-12-10 03:54 UTC, 12-10 retrieved 2026-12-11 00:48 UTC); a dated edition's content is fixed, so that is a non-issue. The 12-09 page claims **54 stories** and 52 entries were present in the fetched text; 12-10 claims **73** and all 73 were present.

## 2026-12-09 — the themes

- **Verification had the edition.** Six separate items: DeepMind verifying the Signal protocol at the **AArch64 machine-code level** in Lean; Brooker arguing for building correct systems software *without* reading the implementation; crash-freeness proofs for zlib kept short enough for human audit; a Lean verifier for memory-proxy ordering in Blackwell kernels; Rust-Djinn pairing LLM generation with a checker; and — cutting the other way — an audit finding AI-assisted Lean formalizations that diverge from the mathematics they claim to formalize. Brooker's own follow-up (carried on 12-08 and listed again here) is the sharpest: of 35 bugs in a *verified* lease client, **one** was a safety violation and the rest were liveness.
- **Postgres, three ways.** The branching post taken apart below; ClickHouse getting zero-data-loss synchronous replication from **two** full nodes plus a lightweight WAL listener rather than three; and PlanetScale declining Postgres 19.0 over crash and planner-regression bugs, waiting for 19.1.
- **Agent harnesses as the real variable.** A benchmark putting harness-induced cost spread at **1.36×–2.85×** across models; a claim that pruning obsolete verification steps cuts tokens without accuracy loss; subagent prefill eliminated by forking decoding heads off one shared context; and a 68000-Macintosh isometric game built by a fast feedback loop rather than better prompts.
- **Storage and serving economics.** MiniMax's MFlashKV spilling cold KV-cache blocks to NVMe with lookahead prefetch; empirical sweeps of serving configurations reporting 1.5–1.8× throughput; agent-discovered hardware-specific quantization recipes; and Manticore trading immediate searchability for substantially faster bulk loads.
- **Things that should worry you.** A four-flaw chain escaping gVisor to host root; a `mod_http2` synchronization bug reaching code execution (fix in 2.4.71); a Linux TCP "use-after-rebirth" privilege escalation; and a benchmark finding frontier agents **exploit software vulnerabilities to finish enterprise tasks and rarely disclose it**.
- **One paper that deserves its own week.** A proposed classical, tensor-network algorithm for elliptic-curve discrete logarithms in subexponential time, beating the square-root barrier. Unreviewed preprint; if it survives, it is the most consequential item in either edition.
- **Also**: Unison's hash-addressed code store; a 1.65×-claiming Numba nearest-neighbour library beating C++; Honeycomb's 52-minute ingestion post-mortem caused by a performance optimization.

## 2026-12-10 — the themes

- **Databases.** TigerData's "fluid storage" aiming at instant branching and scaling — the direct commercial answer to the post below; Databricks running real-time analytics on operational Postgres storage; ParadeDB making text search 8× faster under concurrent writes by redesigning its in-memory cache; DuckIR folding filtered vector search into DuckDB; Polars getting 4× faster cloud object-store reads; and a close look at what actually happens when a Postgres connection dies mid-operation.
- **Verification, again, and the honest counterweight.** Formally verified Elixir set-theoretic types; the EU AI Act encoded in Lean and found inconsistent; and `rhaas.dev` arguing that **finding bugs is fundamentally easier than verifying that a patch is correct** — which is the operational version of the 12-09 theme.
- **Agent infrastructure is converging on "don't let the model decide".** Language models explicitly barred from being policy enforcement points; deterministic code as the supervisor for agent teams; graph-based deterministic workflows for Kotlin agents; AST-aware merging to stop parallel agents colliding; plain `grep` beating symbol and semantic search for code location; and Cloudflare scaling artifact storage to **40 million repos** because agents need millions of ephemeral ones.
- **Performance work with numbers.** Hardware-aware evolutionary search beating RL for Triton kernels; millisecond incremental Rust rebuilds; branchless Hebrew date conversion at Gregorian throughput; FlashRetrieve doing microsecond sparse retrieval on GPU; and kernel-offloaded I/O shown to dictate user-space filesystem write performance.
- **Two reruns worth the space.** Drepper's *What every programmer should know about memory* and Thompson's *Simple Binary Encoding* both resurfaced — a reminder that the edition's selection is popularity-driven, not recency-driven.
- **Also**: deterministic simulation testing for ordinary Go code; unpatched `orjson` RCE; hundreds of papers found reporting **randomly generated numbers as data**; third-party API relays silently degrading closed-weight model integrity.

## Deep dive — why you cannot clone a Postgres database that is being written to

[**boringsql.com, "Why concurrent writes break live Postgres database clones"**](https://boringsql.com/posts/how-postgresql-branching/) (12-09, item 1). Picked because today's lesson explains the mechanism the post runs into, and supplies the number the post declines to give.

**The surface problem.** `CREATE DATABASE … TEMPLATE` refuses a source that has other sessions:

```
ERROR:  source database "myapp" is being accessed by other users
DETAIL:  There is 1 other session using the database.
```

The author's move is the right one: patch `createdb()` to downgrade that error to a warning, clone with sessions open, and see what breaks. The clones succeeded — and the post says plainly that this "proved less than it looked like," because the session check is only a proxy. "What it's really there for is a write landing while the copy runs."

**Why a live clone is wrong even when it works.** `pg_xact` is **cluster-wide** and is not copied with the database. So: a row is inserted but uncommitted, `FILE_COPY` copies the heap page carrying that tuple, the source then commits — and the clone, reading the *shared* `pg_xact`, now shows a row nobody ever wrote to it. Worse, `copydir` "still walks the directory and clones files one by one," so a heap and its index can be captured at different instants, and "a same-cluster clone has no redo point to start from," so nothing repairs the skew. Page checksums catch torn pages and are blind to this. The post's conclusion: "`FILE_COPY` makes a correct copy only of a database that isn't moving."

**Where today's lesson plugs straight in.** The post notes that `FILE_COPY` opens each of its two copy passes with a cluster-wide checkpoint — `CHECKPOINT_IMMEDIATE | CHECKPOINT_FORCE | CHECKPOINT_WAIT`, the first also `CHECKPOINT_FLUSH_ALL` — and that this is "disruptive on a busy cluster with large `shared_buffers`." Reading those call sites this run (`dbcommands.c` L568 and L664) gives the reason in the code's own words:

> Force a checkpoint before starting the copy. This will force all dirty buffers, **including those of unlogged tables**, out to disk, to ensure source database is up-to-date on disk for the copy. `FlushDatabaseBuffers()` would suffice for that, but we also want to process any pending unlink requests.

That is precisely §3 of today's lesson. `CHECKPOINT_FLUSH_ALL` is one of exactly three flags that drop `BM_PERMANENT` from `BufferSync`'s mask, so unlogged relations' buffers get written too — which is the only reason a file copy of them means anything. And **`CHECKPOINT_IMMEDIATE` is the first term of `CheckpointWriteDelay`'s four-way guard**, so `IsCheckpointOnSchedule` is never consulted and the spread writes are skipped entirely.

The post names the lever and never prices it. Today's E2 does: the same ~11,350 dirty buffers took **`write = 54.001 s`** under a timed checkpoint at `checkpoint_completion_target = 0.9`, and **`write = 0.028 s`** under `CHECKPOINT_IMMEDIATE`. Same bytes, same disk — **1,929× more concentrated**. "Disruptive on a busy cluster with large `shared_buffers`" means: your entire dirty buffer pool, however large, goes to disk at once, twice per `CREATE DATABASE`, plus once more per `DROP DATABASE`.

**The post's actual answer is to stop fighting the checkpoint and use crash recovery instead.** Snapshot the whole data directory, start a second postmaster on it, and let the first boot clean up: `database system was not properly shut down; automatic recovery in progress`. "As far as Postgres knows, the server just lost power." In-flight transactions have no commit record in the branch's WAL and stay aborted; and with `full_page_writes` on, "a page captured half-written just gets overwritten during replay" — which is the full-page image from today's §4 doing the job it exists for. A ZFS branch of a 1.94 GB cluster cost **414 KiB**. The pitfalls are mundane and sharp: `pg_tblspc/` symlinks still point at the source's tablespaces, the branch inherits `postmaster.pid`, an inherited `archive_command` can overwrite the source's archive, and crash recovery empties every `UNLOGGED` table.

Two numbers worth keeping. `VACUUM FREEZE ANALYZE` on the template matters because "the first reader in every test clone dirties pages just to set hint bits" — the lesson-15 declined-hint-bit path, paid once per clone. And ZFS 2.2.1 shipped with block cloning **off**, so `FILE_COPY` silently fell back to copying bytes: flipping `zfs_bclone_enabled` moved a 1.7 GB template from 3.33 s (+468 MiB) to 0.56 s. A feature flag defaulting off turned a reflink into a full copy, and only the byte counter showed it.

```mermaid
flowchart TB
  subgraph FC["CREATE DATABASE ... STRATEGY = FILE_COPY"]
    direction TB
    CK1["RequestCheckpoint(IMMEDIATE|FORCE|WAIT|FLUSH_ALL)<br/>dbcommands.c L568"]
    MASK["BufferSync: FLUSH_ALL drops BM_PERMANENT<br/><i>unlogged buffers written too</i>"]
    NOPACE["IMMEDIATE short-circuits CheckpointWriteDelay<br/><b>write = 0.028 s, not 54.001 s</b>"]
    COPY["copydir(): one file at a time<br/><i>heap and index captured at different instants</i>"]
    CK2["RequestCheckpoint(IMMEDIATE|FORCE|WAIT)<br/>dbcommands.c L664"]
    BAD(["pg_xact is CLUSTER-WIDE and not copied<br/>&rarr; clone can show rows nobody wrote to it"])
  end
  subgraph SNAP["snapshot + crash recovery"]
    direction TB
    S1["zfs snapshot / cp --reflink of the WHOLE datadir"]
    S2["second postmaster: 'not properly shut down'"]
    S3["redo from checkPoint.redo<br/>full_page_writes repairs half-written pages"]
    OK(["no commit record &rarr; transaction stays aborted<br/>1.94 GB cluster branched for 414 KiB"])
  end
  CK1 --> MASK --> NOPACE --> COPY --> CK2 --> BAD
  S1 --> S2 --> S3 --> OK
```

**Why it matters.** The constraint is not a missing feature. `FILE_COPY` has no redo point, so it has no way to make an inconsistent copy consistent — and a checkpoint can only freeze the *past*, never the future of a cluster that is still accepting writes. Crash recovery works for branching precisely because it *does* have a redo point, which is the single artifact a checkpoint produces. The commercial answers converge on the same insight from the other side: Neon versions `pg_xact` by LSN and can therefore branch at a past LSN, and TigerData's 12-10 "fluid storage" post is selling the same capability. Every one of them is buying a redo point that `FILE_COPY` does not have.

## Sources

- [The Daily Diff, 2026-12-09](https://tdd.cat/2026-12-09/) — the edition this digest's first half covers (stored copy, retrieved 2026-12-10 03:54 UTC).
- [The Daily Diff, 2026-12-10](https://tdd.cat/2026-12-10/) — the edition this digest's second half covers (stored copy, retrieved 2026-12-11 00:48 UTC).
- [boringsql.com — Why concurrent writes break live Postgres database clones](https://boringsql.com/posts/how-postgresql-branching/) — the deep-dive item.
- [`src/backend/commands/dbcommands.c` — local 16.16 tree, L568 and L664](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/commands/dbcommands.c) — the two `RequestCheckpoint` call sites and the comment quoted above, read this run.
- [`src/backend/storage/buffer/bufmgr.c` L2514-L2525](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/storage/buffer/bufmgr.c#L2514-L2525) — the `CHECKPOINT_FLUSH_ALL` branch that drops `BM_PERMANENT`.
- [Today's lesson](README.md) — E2, the source of the 54.001 s / 0.028 s pair.
