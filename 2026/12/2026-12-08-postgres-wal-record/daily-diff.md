<!--
entry-meta
date: 2026-12-08
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-08
slug: postgres-wal-record
-->

# Daily Diff — 2026-12-08

**2026-12-08 · Daily Diff Digest**

**Edition covered: 2026-12-06, 36 stories.** At fire time `https://tdd.cat/` served the **2026-12-07** edition (55 stories), so for the first time in a while the root was *ahead* of this log rather than behind it. 2026-12-06 was the next uncovered edition in sequence and `https://tdd.cat/2026-12-06/` fetched cleanly, so that is the one taken — coverage stays gap-free. **2026-12-07 (55 stories, fetched and listed this run) and 2026-12-08 are now the uncovered backlog**, and the next run should take 12-07.

## The edition, by theme

**Postgres, and one item squarely on this log's beat.**

- [Why concurrent writes break live Postgres database clones](https://boringsql.com/posts/how-postgresql-branching/) — `STRATEGY = FILE_COPY`, reflinks, ZFS snapshots, and why only a full-datadir copy plus crash recovery is actually correct. **Deep dive below**, and it pairs directly with today's lesson.
- [PostgreSQL performance dashboard analyzes cluster health and query regressions](https://github.com/dbulashev/dasha) and [Self-hosted webhook delivery on your own Postgres database](https://stafett.dev/) — Postgres as substrate rather than subject.
- [SlateDB runs embedded LSM-trees directly on object storage](https://github.com/slatedb/slatedb) — the week's other storage-engine item; an embedded LSM whose only durable medium is an object store, which is the same "no local disk" premise as FloeDB in the 12-07 edition.

**Formal methods, now a standing cluster rather than a spike.** [Formal methods and property testing for concurrency bugs](https://goteleport.com/blog/formal-methods-property-based-testing-p-language/) (the P language, Teleport) and [How to build your own minimal model checker](https://ahelwer.ca/post/2026-12-06-tla-tutorial/) — the latter carried two days running, also appearing in the 12-07 edition. Natural next rung after [2026-12-07's digest](../2026-12-07-postgres-ssi-dangerous-structure/daily-diff.md), which argued that writing the model is what finds the bugs.

**Agent memory, two posts arguing from opposite sides.** [Agentic search over event logs outperforms specialized memory systems](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) says the raw log beats purpose-built memory; [Event logs offer strong agent memory baselines yet fall short](https://www.maximem.ai/blog/raw-event-log-vs-agent-memory) concedes the baseline and marks where it breaks. Worth reading together.

**Minimal harnesses — the third consecutive edition making this claim.** [Minimal agent harnesses outperform rigid scaffolding](https://arxiv.org/abs/2612.02442), [bare-minimum agent kernels](https://sikemux.com/blog/bare-minimum-agent-kernel), [executable tools beating procedural documents](https://arxiv.org/abs/2610.03564), and [agent workflows as conversion funnels](https://matmati.dev/posts/software-factory-is-a-conversion-funnel/). The third is sharpest, and it is the same claim the 12-05 agent-security cluster made about rules-as-prose.

**Local and constrained inference.** [Mirage, multimodal vision in 22 MB](https://cactuscompute.com/blog/mirage), [AirMind in pure Zig and Metal](https://github.com/fxsjy/AirMind), [CPU engine streaming experts](https://github.com/Eric-Lautanen/qw4), [legacy GPUs for MoE](https://github.com/christopherrobertbrooks-tech/legacy-gpu-llm-notes), [storage-to-core memory movement kernels](https://www.cerebellumlabs.ai/blog/kernel-optimization/), and [ExoJIT](https://xdsl.dev/blog/2026/11/22/exojit/).

**Measurement honesty.** [Headline inference speeds are misleading](https://blog.thepixelary.com/post/835211620290609152/how-to-properly-measure-llm-speed-finale) and [coding agents clear static warnings without fixing the bugs](https://arxiv.org/abs/2612.02421) — the second is the better finding, and a Goodhart problem rather than a model problem.

**Also in the edition**, by one-line topic: [rotation-invariant factual representations](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key) · [mid-conversation system-instruction updates that keep the prompt cache](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) · [offline family medical assistant on Apple Silicon](https://ashutoshai.com/showcase/guides/local-family-medical-companion) · [Rust edge gateway for agent traffic](https://github.com/csa7mdm/a2a-gateway) · [control vectors instead of checkpoint re-uploads](https://www.msuiche.com/posts/autoresearch-abliteration-without-redistributing-the-model/) · [learned step critics for contact physics](https://haddyalchaer.com/playwm) · [one code model over huge binaries](https://fzakaria.com/2026/12/05/huge-binaries-one-code-model-to-rule-them-all) · [RAG vs MCP as a question of who fetches](https://openrouter.ai/blog/insights/rag-vs-mcp/) · [hash-pinning Python dependencies](https://astral.sh/blog/securing-from-supply-chain-attacks) · [reward optimization encouraging motivated reasoning](https://arxiv.org/abs/2612.04113) · [small models for text-to-Cypher](https://memgraph.com/blog/small-language-model-text-to-cypher) · [million-rps architecture notes](https://github.com/grfdsasdvef/awesome-highload-architecture) · [online-learning transformers for compression](https://tufalabs.ai/research/tufazip/) · [Trickles, stateless server connections (NSDI '05)](https://www.usenix.org/legacy/publications/library/proceedings/nsdi05/tech/full_papers/shieh/shieh_html/index.html) · [uFork's stack machine for actors](https://ufork.org/tutorial/index.html) · [monitoring agents degrading their own success](https://twitter.com/srikar1651/status/2129314190296809860).

---

## Deep dive: a file copy has no redo point

**[Why concurrent writes break live Postgres database clones](https://boringsql.com/posts/how-postgresql-branching/)**

### The experiment that makes the post worth reading

`CREATE DATABASE ... STRATEGY = FILE_COPY` with `file_copy_method = clone` uses filesystem reflinks and is startlingly fast — the post clones a 6 GB database in **212 ms**. It also refuses to run while anyone else is connected:

```
ERROR:  source database "myapp" is being accessed by other users
```

Most writeups would stop at "so take the lock". The post instead **patches that error down to a warning and clones anyway**, with sessions open. The clones succeed. From which the author draws the right conclusion rather than the convenient one: the connection check is a *proxy*, and a bad one. Idle sessions are harmless. Concurrent **writes** are the hazard, and the check cannot tell the two apart.

### Why a file-level copy of one database cannot be made correct

The mechanism is a layering violation that MVCC makes unavoidable, and it is the part to take away:

- **A tuple's visibility is not stored with the tuple.** `xmin` and `xmax` are, but whether those xids committed lives in **`pg_xact`**, which sits outside any database directory and is **shared by the whole cluster**. `FILE_COPY` copies `base/<oid>` only.
- **So the clone reads the source's commit log.** The post's example: a session inserts under xid 4711 and has not committed; the copy captures the heap page carrying that tuple; the source then commits 4711. The clone now shows a row that was never inserted into it. Nothing was corrupted — every byte is internally consistent — and the answer is still wrong.
- **Files are copied one at a time**, so a heap and its index can land on opposite sides of a concurrent write, leaving index entries pointing at tuples the clone's heap does not contain. The post notes page checksums catch torn pages but not this kind of skew, which is exactly right: a checksum is per-page and this is a cross-file inconsistency.
- **And there is no redo point.** This is the sentence the whole post turns on. Crash recovery repairs precisely this class of damage by replaying WAL forward from a known-good position — but a same-cluster file copy has no such position recorded anywhere, so nothing ever reconciles the files.

### What a branch does differently

A **branch** copies the *entire* data directory — `base`, `pg_xact` and `pg_wal` together — and starts a second server on it. That server finds no clean shutdown and treats the copy as a crash:

```
redo starts at 0/9D000028
redo done at 0/9D000080
```

Three things follow, and each is a direct consequence of today's lesson:

1. **In-flight transactions become aborted, permanently.** A transaction with no commit record in the branch's WAL never has its `pg_xact` bits set, so xid 4711 stays invisible in the branch no matter what the source does afterwards. The branch has its *own* commit log, which is the whole fix.
2. **Torn and skewed pages get repaired** because `full_page_writes` is on by default: the first change to a page after a checkpoint logs the entire page, so replay overwrites whatever half-written state the copy captured.
3. **It costs a whole server process**, and in exchange the source never has to stop.

```mermaid
flowchart TB
  subgraph SRC["Source cluster, still taking writes"]
    direction TB
    S1["base/&lt;oid&gt;/ &mdash; heap and index files"]
    S2["pg_xact &mdash; commit status, CLUSTER-WIDE,<br/>outside any database directory"]
    S3["pg_wal &mdash; the records, and the redo point"]
  end
  subgraph CLONE["CLONE: CREATE DATABASE ... STRATEGY = FILE_COPY"]
    direction TB
    C1["copies base/&lt;oid&gt; ONLY, file at a time"]
    C2["forces cluster-wide checkpoints:<br/>one per copy pass, plus one on DROP DATABASE"]
    C3["refuses while other sessions are connected:<br/>source database is being accessed by other users"]
    C4["BROKEN under concurrent writes:<br/>xid 4711 uncommitted when the heap page is copied,<br/>then committed in the source &rarr; shared pg_xact<br/>makes the row visible in a clone that never wrote it"]
    C5["heap and its index land on opposite sides<br/>of a write &rarr; index points at absent tuples"]
    C6["NO redo point, so nothing reconciles the skew"]
    C1 --> C4
    C1 --> C5
    C5 --> C6
  end
  subgraph BRANCH["BRANCH: copy the WHOLE data directory, start a second server"]
    direction TB
    B1["copies base + pg_xact + pg_wal together"]
    B2["second server treats the copy as a CRASH:<br/>redo starts at 0/9D000028, redo done at 0/9D000080"]
    B3["in-flight xids have NO commit record in the<br/>branch's WAL &rarr; 4711 stays invisible forever,<br/>whatever the source does later"]
    B4["full_page_writes on: first change to a page<br/>after a checkpoint logs the WHOLE page,<br/>so replay overwrites half-written pages"]
    B5["cost: a whole extra server process.<br/>benefit: the source never stops"]
    B1 --> B2 --> B3
    B2 --> B4
    B4 --> B5
  end
  S1 --> C1
  S2 --> C4
  S1 --> B1
  S3 --> B2
```

The recipes are specific. A ZFS branch took **414 KiB on a 1.94 GB cluster**, and deleting two million rows grew that to **892 MB** — worth remembering before treating copy-on-write branches as free. The paused-replica variant (pause replay, `CHECKPOINT`, `cp -a --reflink=always`, resume, `pg_ctl promote`) cost **1 MB on a 1,025 MB copy**, and promotion matters for pure WAL reasons: it moves the copy to timeline `00000002` so its segment names stop colliding with the primary's. On the same timeline both generate identical names — the post's example is `00000001000000000000009D` — and an `archive_command` keyed on the file name overwrites the source's archive. Also: `pg_tblspc/` symlinks are absolute, so an uncloned tablespace means the branch writes into the source's live storage, and unlogged tables come up empty because crash recovery truncates them.

### Why this pairs with today's lesson

Today's entry dissects one WAL record down to its bytes, and the line of C it keeps returning to is `xloginsert.c` L607:

```c
needs_backup = (page_lsn <= RedoRecPtr);
```

*Has this page changed since the last checkpoint's redo point?* If not, log the whole 8 kB page. The lesson measured that on a trivial insert: **230 bytes with the full-page image, 100 without** — a 2.3× swing, 176 bytes of it one page's image, decided by nothing but checkpoint timing. From inside a single backend that looks like pure overhead, and the tuning instinct is to ask whether it can be switched off.

The branching post is the answer to that instinct. Its whole correctness argument for branches rests on the two artefacts today's lesson took apart: **the redo point**, without which a file copy has no starting position and skew is unrepairable, and **the full-page image**, without which replay cannot overwrite a half-written page. Those 176 bytes are what makes an atomic-only-by-luck copy of a running cluster recoverable at all. `FILE_COPY`'s failure is exactly what you get keeping the pages and discarding both.

There is a sharper version. `FILE_COPY` and a branch copy almost the same bytes; the difference is that the branch also copies **the log that says what those bytes mean** — `pg_xact` for commit status and `pg_wal` for the redo point. Today's §3 made the same point about a different byte: `xl_rmid = 10` means "Heap" only because line 38 of `rmgrlist.h` says so, and a reader without that table has a valid record it cannot interpret. Data without its interpreting log is not data. That holds at the scale of one `uint8` and at the scale of a 6 GB database, and `FILE_COPY`'s connection check fails because it is guarding the bytes instead of the log.

## Sources

- [tdd.cat](https://tdd.cat/) — served the 2026-12-07 edition (55 stories) at fire time; listed and recorded as backlog, not covered.
- [tdd.cat/2026-12-06/](https://tdd.cat/2026-12-06/) — the edition covered here, 36 stories (stored copy, `retrieved_at: 2026-12-07 08:25 UTC`).
- [boringsql.com — How PostgreSQL branching works](https://boringsql.com/posts/how-postgresql-branching/) — the deep-dive item (stored copy, `retrieved_at: 2026-12-07 13:01 UTC`).
- [PostgreSQL 16 documentation — WAL Internals](https://www.postgresql.org/docs/16/wal-internals.html) — fetched this run for the companion lesson; cited here for `full_page_writes` and the `pg_control` → checkpoint → REDO startup path.
- All other links above are the source URLs as listed in that edition of tdd.cat; they were seen in the edition listing this run and not individually fetched.
