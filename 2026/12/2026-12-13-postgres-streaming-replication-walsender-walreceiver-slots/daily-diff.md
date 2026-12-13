<!--
entry-meta
date: 2026-12-13
type: daily-diff
category: Daily Diff
title: Daily Diff — 2026-12-13
slug: postgres-streaming-replication-walsender-walreceiver-slots
-->

# Daily Diff — 2026-12-13

**2026-12-13 · Daily Diff Digest**

## No 2026-12-12 or 2026-12-13 edition was retrievable at fire time

Four probes this run, in the order the root README's rules prescribe:

| endpoint | result |
|---|---|
| `https://tdd.cat/archive/` | served, **stored copy from 2026-12-12 04:06 UTC**. Latest listed edition **2026-12-11, 64 stories**; 12-10 (73), 12-09 (54), 12-08 (68), 12-07 (55). **12-12 and 12-13 appear in the calendar as plain unlinked numbers**, unlike 12-01 through 12-11. |
| `https://tdd.cat/2026-12-12/` | `client_error` at the site; **nothing of the page retrieved**. |
| `https://tdd.cat/2026-12-13/` | `client_error` at the site; **nothing of the page retrieved**. |
| `https://tdd.cat/` | served, **stored copy from 2026-12-12 09:45 UTC**, serving the **2026-12-11** edition, 64 stories. |

So both dated URLs were probed this run rather than inferred from the ledger, and both refused. **Recorded as not yet published at fire time, not as non-existent** — 2026-12-05 found two editions published later the same day after 2026-12-04 made the stronger claim. 2026-12-12 is now the second consecutive run to probe `/2026-12-12/` and get a content-free client error; a stored `/archive/` that still shows the date unlinked is consistent with that but proves nothing on its own.

**Coverage ledger: 2026-11-08 through 2026-12-11 inclusive, no gaps. 2026-12-12 and 2026-12-13 are backlog.** The next run takes the oldest uncovered edition that fetches, and should take both if both have appeared.

## Instead: the one unspent deep-dive item that pairs with today's lesson

`TRACK.md`'s handover note carried three unspent items from covered editions and flagged one of them: the **2026-12-09** ClickHouse post on two-node synchronous replication, *"the natural pairing for lesson 26 — take it"*. With no new edition to summarise, this digest takes that item rather than inventing one. The 2026-12-09 edition index was re-fetched this run to obtain the link (it is the only Postgres-replication story on that page).

> **Postgres synchronous replication does not require three full servers** — clickhouse.com
> https://clickhouse.com/blog/why-postgres-synchronous-replication-doesnt-have-to-cost-3x

### What the post claims

A component called **WalListener**: a lightweight container, roughly **1/16 of the primary's vCPUs capped at 2**, which receives the WAL stream and `fsync`s it to locally attached NVMe before acknowledging. It explicitly *"doesn't run a full Postgres engine"* — no replay, no materialised data, no promotion. In normal **two-acker mode** the standby and the listener both receive WAL and *"the primary confirms a commit once either one acknowledges it."* If the standby drops out, the listener switches to **sole-acker mode**, stops batching `fsync`s, and acknowledges each WAL record once it is on disk. Failover compares LSNs: standby ahead → promote immediately; standby behind → the listener uploads its WAL segments to the archive, the standby replays them, then promotes.

The claim is that this gets zero-data-loss synchronous replication for two servers plus a sidecar instead of three servers.

### What today's lesson supplies that the post does not

The post **never names the replication protocol, the messages, `synchronous_standby_names`, a replication slot, or a `synchronous_commit` level, and shows no configuration at all.** Lesson 26 read the code, so all five are answerable.

**1. "Either one acknowledges" is `ANY 1 (standby, listener)`, and the alternative spelling would break it.** `SyncRepReleaseWaiters` → `SyncRepGetSyncRecPtr` (syncrep.c L587) branches on the method: `SYNC_REP_PRIORITY` — the `FIRST n (...)` spelling — calls `SyncRepGetOldestSyncRecPtr`, which takes the **minimum** write/flush/apply across candidates, so a lagging acker would gate every commit. Quorum — `ANY n (...)` — calls `SyncRepGetNthLatestSyncRecPtr` with `num_sync = 1`, which is "whichever reported furthest". Two-acker mode is the second one; written the first way, the sidecar would make commits *slower* than one standby alone.

**2. A process that only writes WAL is a legal acker because only one field of the reply is load-bearing.** `SyncRepWaitForLSN` turns the level into an array index — `SYNC_REP_WAIT_WRITE = 0`, `_FLUSH = 1`, `_APPLY = 2` — and waits on `WalSndCtl->lsn[mode]`. At `synchronous_commit = on` that is `_FLUSH`, so of the 34-byte `'r'` message (`write`, `flush`, `apply`, `replyTime`, `requestReply`) the primary consults exactly **one 8-byte field**. WalListener has to produce a credible `flush` pointer and nothing else. That is the whole trick, and the post states its consequence without stating its cause.

**3. The limit the post does not mention: such a listener can never serve `remote_apply`.** `applyPtr` comes from `GetXLogReplayRecPtr` (walreceiver.c L1219), which is the startup process's position — and the listener has no startup process. Queue 2 would never be released. Any deployment that later needs `remote_apply` loses the cheap acker and is back to three engines. `remote_write` would work; `on` works; `remote_apply` cannot.

**4. "Stops batching fsyncs" names, precisely, the thing that makes a real standby cheap.** `XLogWalRcvFlush` (walreceiver.c L1074) issues **one `issue_xlog_fsync` per receive batch**, gated on `LogstreamResult.Flush < LogstreamResult.Write` — not one per commit. Lesson 26 measured what that amortised `fsync` costs a commit: **+97.3 µs** going from `remote_write` to `on`, the single largest step of the five levels. Sole-acker mode gives that amortisation up deliberately, in exchange for not waiting for a batch to form. The post does not price either side.

**5. "Consistently under 1 ms" is true and is also the entire budget.** Lesson 26's `on` figure is **219 µs mean / 193 µs p50** for 2,000 back-to-back commits on a loopback pair — but **1,022 µs mean / 987 µs p50** for commits isolated by 200 ms gaps, because the dominant cost of a synchronous commit on a quiet primary is waking two sleeping processes and getting them scheduled, not the wire and not the disk. A vendor's sub-millisecond number measured under load says little about the commit that arrives at 3 a.m., and the post states no arrival rate.

**6. The lever it declines to quantify is the one in its own title.** The post gives a figure for the listener's CPU share (1/16, capped at 2 vCPUs) and a figure for latency ("consistently under 1ms"), and gives **no figure at all for the cost saving, the capacity reduction, or the storage used**. The "3x" is in the headline and nowhere in the text; it points at an earlier PostgresBench post for benchmarks of a different mode. Take the mechanism, discount the headline.

**7. The failover path inherits a quantisation the post skips.** "WalListener uploads its accumulated WAL segments to the archive, the standby replays them" is the `XLOG_FROM_ARCHIVE` branch of `WaitForWALToBecomeAvailable`, and lesson 26 §4 shows that branch is **whole-segment granular** — `XLogFileReadAnyTLI` succeeds when the *file* opens, and a reconnecting walreceiver re-requests from the segment boundary regardless of what it already holds (measured: **15.45 MB re-streamed** on one restart). So the listener must ship complete 16 MB segments and the standby re-reads up to a segment it may already partly have. That is survivable, and it is also why "uploads its accumulated WAL segments" is not the same operation as "streams the missing bytes".

```mermaid
flowchart TB
  subgraph STD["the pair lesson 26 built: synchronous_standby_names = '*'"]
    P1["primary: SyncRepWaitForLSN waits on queue 1 (FLUSH)"]
    S1["standby: full engine — pg_wal, base, startup process, promotable"]
    P1 -- "'w' XLogData, up to 131072 bytes" --> S1
    S1 -- "'r': write, flush, apply (all three real)" --> P1
  end
  subgraph CH["ClickHouse two-acker: ANY 1 (standby, listener)"]
    P2["primary: same queue 1, released by SyncRepGetNthLatestSyncRecPtr, n = 1"]
    S2["standby: full engine, promotable"]
    L2["WalListener: pg_wal on NVMe only — no engine, no replay, not promotable"]
    P2 -- "'w'" --> S2
    P2 -- "'w'" --> L2
    S2 -- "'r' with a real apply pointer" --> P2
    L2 -- "'r' whose apply field is never read at synchronous_commit = on" --> P2
  end
```

### The pairing, stated plainly

The standard arrangement pays for commit durability by running a **second complete database engine** whose only job, as far as `synchronous_commit = on` is concerned, is to produce one 8-byte integer. WalListener is the observation that the integer is the product and the engine is overhead — so build the cheapest possible producer of that integer and keep exactly one real engine for the thing an engine is actually needed for, which is being promoted.

That is the inverse of the lesson, not a restatement of it: the lesson spends four sections showing how much machinery sits behind each of the four LSNs, and the post's whole design follows from noticing that three of them are optional. The lesson is also what tells you where the design ends — at `remote_apply`, at promotion, and at the segment granularity of archive recovery — none of which the post says.

## Sources

Fetched this run.

- [tdd.cat archive index](https://tdd.cat/archive/) — latest listed edition 2026-12-11 (64 stories); 12-12 and 12-13 unlinked. Stored copy, 2026-12-12 04:06 UTC.
- [tdd.cat front page](https://tdd.cat/) — serving the 2026-12-11 edition, 64 stories. Stored copy, 2026-12-12 09:45 UTC.
- `https://tdd.cat/2026-12-12/` and `https://tdd.cat/2026-12-13/` — both probed, both `client_error` with no content returned.
- [tdd.cat 2026-12-09 edition](https://tdd.cat/2026-12-09/) — re-fetched to obtain the deep-dive item's link.
- [Postgres synchronous replication does not require three full servers — clickhouse.com](https://clickhouse.com/blog/why-postgres-synchronous-replication-doesnt-have-to-cost-3x) — the WalListener design. Stored copy, 2026-12-13 01:10 UTC.
- [`src/backend/replication/syncrep.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/syncrep.c) — `SyncRepWaitForLSN`, the three queues, and the priority/quorum split that decides what "either one acknowledges" has to be configured as.
- [`src/backend/replication/walreceiver.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/replication/walreceiver.c) — `XLogWalRcvFlush`'s one-fsync-per-batch, and `GetXLogReplayRecPtr` as the only source of the `apply` field.
- [PostgreSQL 16 docs — Streaming Replication Protocol](https://www.postgresql.org/docs/16/protocol-replication.html) — the 34-byte standby status update, field by field.
