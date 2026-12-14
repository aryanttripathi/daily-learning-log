# Daily Learning Log

A daily technical learning log that goes deep. Each entry targets the actual mechanics of a system (storage layouts, wire protocols, scheduler behaviour, failure modes) rather than a feature tour or a summary of marketing pages.

Every lesson is written to be *runnable*: it carries a hands-on exercise you can execute against a real system, at least one structural diagram of the mechanism under discussion, and a source list containing only links that were actually read while writing it.

## How This Works

- **One subject at a time.** The log follows a multi-week *track*: a sequential deep dive into a single database or systems subject. The track's syllabus and progress live in [`TRACK.md`](TRACK.md), which is the single source of truth for what has been taught and what comes next. For a long track, the append-only registers — PR candidates found along the way, and the ledger of open questions with the lesson that owns each — live beside it under [`tracks/`](tracks/); the JanusGraph track's PR candidates are in [`tracks/janusgraph-registers.md`](tracks/janusgraph-registers.md) (volume 1, candidates 1–64, frozen on 2026-11-22) and [`tracks/janusgraph-registers-2.md`](tracks/janusgraph-registers-2.md) (volume 2, candidates 65 on), with numbering continuous across the two.
- **One lesson per day, each building on the last.** Every day takes the first unchecked lesson from the syllabus. Lessons assume everything earlier in the track is known and open with a *Where This Fits* section linking the previous lesson. Missed days are never backfilled; the track simply continues.
- **Scope is handed forward explicitly.** A comment block in `TRACK.md` records, per lesson, what it took, what it deliberately left for a later lesson, which source commit it read, which measurements reproduced, and which did not. That is what keeps a long sequence from re-teaching itself or quietly contradicting an earlier day. `TRACK.md` keeps the notes for the **two** most recent lessons; older ones roll off into git history, and [`TRACK-ARCHIVE.md`](TRACK-ARCHIVE.md) records the exact commit and blob to read for each lesson range. Nothing is deleted and nothing is duplicated — the lesson documents themselves are the real record.

  **A handover note records what a run *believed*, which is why the corrections are worth counting.** Seventeen runs have corrected an earlier note, and the taxonomy that emerged is more useful than any single correction: a note can be wrong about a **fact** (lesson 04 asserted an identifier that exists in no branch of PostgreSQL), about a **measurement** (lesson 06's "59 heap fetches" was `rows-on-the-dirtied-block + 1` and reproduced as 58), about an **adjective** ("unordered" for a backend that declares both scan shapes), about the **reason** a correct claim is true (`count == 0` is unreachable because `BASE_ID = 1`, not because `addPadding` forbids it), about a mechanism's **layer** (a flag the commit path never reads, whose only consumer is one layer up), about an **estimate** ("one hour, no rebuild" for an experiment not reachable with a two-session rig at all), about a **method** that a later run supersedes (missing debug symbols did not mean a C-level table was unreadable — `pg_locks` had it), about a rule's **scope** (lesson 22's "add 1 to every `xlog.c` line number" was exactly right in the region it was derived from and wrong applied file-wide, which lesson 23 found by diffing the two tags directly), and — the expensive kind — about an **instrument**: a recorded `sed` guard that still runs and silently does nothing, a `grep '^+++ b/'` that silently omits one patch, a recovery step that appends a trailing newline and breaks its own hash check. **An instrument rots in a way a fact cannot: by continuing to pass.** The full dated ledger of the first sixteen is preserved in this file's git history; the last commit carrying it in full is `461aba97cb2d5e03bfa17d71baaba3491dab0259`, blob `12b1b73102ab0e3c9c1647335db7fdb2015c2440` (82,407 bytes), in the *How This Works* section.
- **A separate Daily Diff digest every day.** Alongside the lesson, each day folder has a `daily-diff.md` covering an edition of [The Daily Diff](https://tdd.cat/): a point-wise summary plus a deep dive on the single most significant item, with its source link followed and the underlying thing read. A digest covers the newest uncovered edition, says which one it is, and records how it was found.

  **tdd.cat's endpoints are independently cached and disagree with each other, and thirty-five consecutive runs produced thirty-five different lead/lag patterns.** The front page, `/md`, the dated `.md` permalink, the dated `/{YYYY-MM-DD}/` page, `/archive/`, RSS and the per-edition PDF have each been observed leading, lagging, failing or disagreeing while the others worked. Every rule of the form "poll X first" has been killed on its first or second test. The first-party explanation, found 2026-10-24, predicts the whole pattern: the front page states that *"Editions are published with a 2-day settling window so the highest-signal discussions and insights surface"*, so the indexes surface the *settled* view while RSS and the dated permalinks can expose an edition before it has settled. **What survived thirty-five runs, in five lines:**

  1. **Fetch `/archive/` first** — it is the one endpoint that lists dates *with* story counts, so one call tells you what exists before any probing.
  2. **Then probe the dated URLs for today and yesterday directly**, and fetch the front page. A published edition can be absent from both indexes, and the front page has been both a full edition ahead of every dated URL and a full edition behind one, within two runs of each other. **There is no ordering to learn.**
  3. **Take the maximum *fetchable*, *uncovered* edition, from whichever endpoint has it.** Identify editions by date, never by the archive's edition number, which has been observed moving backwards. An advertised edition that will not serve does not count; a `client_error` is a statement about one minute, never about whether the edition exists.
  4. **A run cannot observe non-publication, only non-publication-*yet*.** Never record "no edition published" — record "not yet published at fire time" and leave it uncovered for a later run. (This rule exists because 2026-12-04 got it wrong and 2026-12-05 found both editions published later the same day.) **And never write that an edition has not published without probing it this run** — 2026-12-10 nearly shipped exactly that claim about 12-09 on the strength of a stale ledger line; one probe found it published with 54 stories.
  5. **If the best item in an edition cannot be verified, pick another and say why.** Six failure modes are on record: robots-disallowed primary sources, a client-rendered page that returns 110 bytes of head markup, a product announcement that loads fine and says nothing, a post whose headline misattributes its own result, a second fetch to one host refused by the rate limiter, and a stale stored copy mistaken for live. **Quote the post's own disclosing sentence and let it do the work.** When a paper will not fetch, read its code.

  **The front page can also run *ahead* of this log, which happened for the first time on 2026-12-08** — it served the 2026-12-07 edition while the next uncovered one was 2026-12-06. Rule 3 says take the maximum fetchable uncovered edition, but gap-free coverage has been worth more than currency every time, so that run took 12-06 (which fetched cleanly) and recorded 12-07 and 12-08 as backlog. When the root is ahead, prefer the oldest uncovered edition that still fetches and say so. 2026-12-10 made the same call again, deliberately: 12-08 was taken and a published 12-09 was left for the next run.

  Operational notes that cost a run each: two `WebFetch` calls to the same host in one turn get one `RATE_LIMIT_EXCEEDED`, so pair fetches across hosts; a large edition exceeds the ~100 KB one `WebFetch` returns, and an offset re-fetch **recovers the tail but not the middle**, so cross-check the recovered count against the masthead rather than assuming completeness — a 68-story edition needs two fetches and stops mid-way through story 60 on the first.

  The full day-by-day endpoint-disagreement log — thirty-five dated entries and the 20-row table of which run broke which rule — is preserved in this file's git history under the same convention the per-lesson narratives use. The last commit carrying it in full is `461aba97cb2d5e03bfa17d71baaba3491dab0259`, blob `12b1b73102ab0e3c9c1647335db7fdb2015c2440` (82,407 bytes). It was rolled off because the five rules above are what remained operative, the live procedure and the coverage ledger belong in [`TRACK.md`](TRACK.md) where each run actually reads them, and at 30 KB the narrative was forcing every run to re-emit the whole README to add one index row.
- **Tracks end with a capstone.** When every lesson is checked, that day's document is a capstone assembling the whole system end to end. The subject moves to *Completed Subjects* in `TRACK.md`, and a new track begins.
- **Some tracks are reading sessions, not lessons.** A track whose `mode` is `contributor-reading` targets a codebase the reader intends to contribute to. Those entries do not explain the code; they point at the exact files to open at a pinned commit, give the minimum map needed to read them efficiently, pose questions whose answers are in the code, and list live upstream issues the reading touches. The other half of each entry is a **`## My Notes`** section written by the reader, and the next session opens by answering the open questions left there. An entry whose `My Notes` stays empty did not count, and the next run says so. **A track can change mode mid-flight**, and the JanusGraph track did on 2026-11-03: a reading-session track whose `My Notes` stays empty for several consecutive sessions is generating guides nobody reads, so the mode flips to `lesson` and the entries start answering their own questions. Entries keep whatever shape they shipped with; the mode only governs what comes next.

## Current Track

**PostgreSQL Internals**: **Lesson 28 of 35** next · mode `lesson` · 27 shipped · [syllabus and
progress &rarr;](TRACK.md) · [run playbook &rarr;](tracks/postgresql-run-playbook.md)

The track was paused on 2026-10-30 after lesson 10 so that JanusGraph could be the active subject.
That track completed on 2026-11-26 and its capstone shipped on 2026-11-27, so PostgreSQL resumed at
lesson 11 on 2026-11-28 after a 29-day gap. **Lesson 12 closed Part II on 2026-11-29, lesson 13
opened Part III on 2026-11-30, and lessons 14 through 21 followed one per day on 2026-12-01 to
2026-12-08, with lesson 22 on 2026-12-09. Lesson 19, VACUUM itself, closed Part III, and lesson 20
was the whole of Part IV — Serializable Snapshot Isolation — in a single entry. Lesson 21 opened
Part V, WAL and recovery, on 2026-12-08 with the on-disk record format, lesson 22 took the writer
path on 2026-12-09 — the construction working area, the full-page-image decision and the eight WAL
insertion locks — and lesson 23 took commit on 2026-12-10: the two gates in
`RecordTransactionCommit`, `XLogFlush`'s `LWLockAcquireOrWait` queue, `commit_delay` and the
`MinimumActiveBackends` gate that can silently disable it, and the measured durability window of an
asynchronous commit. Lesson 24 took checkpoints on 2026-12-11 — the three triggers and the skip that
makes an idle cluster free, the REDO pointer chosen under all eight insertion locks, `BufferSync`'s
two passes and the completion-target controller, and the full-page-image cliff. Lesson 25 took crash
recovery on 2026-12-12 — the single `pg_control` field that decides recovery happens at all, the
eight-step apply loop, the `lsn <= PageGetLSN(page)` comparison that decides per block reference
whether redo restores a page wholesale, patches it, or skips it entirely, and what it costs to make
that comparison check itself. Lesson 26 took streaming replication on 2026-12-13 — the walsender and walreceiver
loops and their four-message protocol, the four LSNs and the three synchronous-replication queues
they feed, the physical slot as the one object that pins WAL on the primary, and the state machine
that decides where a standby's next page comes from. It built the second cluster that lessons 23, 24
and 25 had all deferred to it, and discharged all three of their inherited items. Lesson 27 closed
Part V on 2026-12-14 with logical decoding — the rmgr dispatch that discards every index record in
the stream, the reorder buffer's per-change accounting and its two eviction selectors, the binary
heap that merges a transaction's subtransactions back into LSN order, the historic snapshot that
reconstructs a tuple descriptor the live catalog has thrown away, and the 22-entry output plugin
callback table that turned into a security boundary in 16.15. Lesson 28 opens Part VI, access
methods, with nbtree: the Lehman-Yao variant, the high key, and right-links.**

The source is **pinned in `TRACK.md`'s front matter**. Lessons 07-20 read Ubuntu source package
`postgresql-16` 16.15-0ubuntu0.24.04.1, which was also the build the container's cluster runs.
**On 2026-12-08 that source package left the Ubuntu archive**, so lesson 21 re-pinned to
16.16-0ubuntu0.24.04.1 while the installed binary stayed 16.15, and verified every file it cited
against **both** upstream tags: eight of nine were byte-identical across the two minor releases, and
the one exception (`xlogreader.c`) is flagged in that entry with the two backpatched commits that
explain it. **Lesson 22 took that method one step further and turned the remaining uncertainty into
an exact offset**: for `xlog.c`, which also differs across the two releases, it used `list_commits`
at *both* tags to pin the difference to exactly two backpatched commits and then `get_commit` with
the full patch to locate their hunks, establishing that only a single deleted line sits above the
WAL-insertion code — so every `xlog.c` line number in that entry is stated as "add 1" for the
running binary rather than hedged. **Lesson 23 then replaced that method with a cheaper and exact
one, and in doing so narrowed lesson 22's rule**: fetch the file at the *older* tag, let the
oversized result persist to disk, verify its blob SHA against the tag's directory listing, and
`diff -u` it against the local tree. Three files, three calls, and a hunk list instead of an
argument — which showed that the `xlog.c` offset **accumulates** across ten hunks rather than being
a constant, running +1 in the WAL-insertion region, +3 at `XLogFlush`, and +8 by
`issue_xlog_fsync`. "Add 1" was right where lesson 22 applied it and wrong as a file-wide rule.
Each file is still re-fetched and checked per file. Lesson 12 introduced a stronger check than
reading the Debian patch series, and it is now the standard: **compute each local file's git blob
SHA and compare it against upstream's, which a GitHub directory listing returns for free.** Lesson
13 verified **eleven** files equal to upstream `REL_16_15` byte for byte across four directory
listings, lesson 14 **fourteen** across eight, lesson 15 **eleven** more across five, lesson 16
**twelve** across six, lesson 17 **eleven** across four, lesson 18 **thirteen** across seven,
lesson 19 **nine** across five, lesson 20 **eleven** across four, lesson 21 **nine** across
three, lesson 22 **eight** across five and lesson 23 **ten** across six, each against two tags — which is why those entries'
source links are permalinks to the exact bytes read rather than to a branch. **Lesson 20 also found
the second file this track has seen Debian patch**: `guc_tables.c`, local `2f6ac1f2` against
upstream `5b047b2d`, which is why its GUC defaults are cited as a local read and independently
confirmed from `pg_settings` rather than linked to an upstream line number. Lesson 19 also noted the
detail that makes the method pay twice: asking a directory listing for `html_url` alongside `name`
and `sha`, with `sha` set to the upstream commit, hands back the exact permalink to cite, so one
call both proves byte-equality and supplies the link.
Lesson 15 added the two refinements the method still needed: for a file Debian *does* patch
(`bufmgr.c`, 2 bytes apart), the cited line numbers are argued from the single patch hunk being
line-count preserving and sitting past the code in question; and for a file too large to argue about
(`numeric.c`, 302,599 bytes), the whole file is fetched from upstream and hashed, which proves
byte-equality outright and lets the cited line numbers be checked against the upstream text itself.
Lesson 17 added the cheap refinement in the other direction: the **listing** count, not the file
count, is what a run pays for, so grouping the files by directory before fetching got eleven files
verified in four listings rather than six. **Lesson 21 added the refinement the archive change
forced**: when the tree and the binary are different releases, compare each file against *both*
tags from one listing each, and for a file that differs, `list_commits` on its path between the tags
names the responsible commits in one call — far cheaper than diffing two large files.

**Lesson 25 corrected the line-mapping arithmetic itself**, which had been carried in this section
since lesson 23: the per-band offset is the absolute value `(old_start + old_len) - (new_start +
new_len)` for the last hunk that ends before the line, **assigned and not accumulated**. Accumulating
it double-counts each hunk's start offset, and it produced −13 for `xlogrecovery.c` where the truth is
−7, which three of eight line-for-line spot checks caught. Lesson 24's `xlog.c` table was already a
list of absolute per-band values and is unaffected.

**Next: lesson 26 — Streaming replication: walsender, walreceiver, and physical replication slots.**
It is the first lesson that cannot be done on one cluster, and three lessons have now deferred work
to it: lesson 23's `remote_write` / `on` / `remote_apply` levels and the whole of
`SyncRepWaitForLSN`'s wait queue, lesson 24's hot-standby freeze path, and lesson 25's
`minRecoveryPoint` — the field crash recovery leaves at `0/0` on every record, which makes
`CheckRecoveryConsistency` a no-op in a crash and the entire safety mechanism on a standby.

**Part V opened on 2026-12-08** with the on-disk record format.
**Part IV closed on 2026-12-07**, in one lesson, as the syllabus intended.
**Part III closed on 2026-12-06.** Seven lessons, 2026-11-30 to 2026-12-06: transaction ids,
snapshots, hint bits, subtransactions, multixacts, freezing and wraparound, and VACUUM itself.

The first seventeen lessons covered physical storage and the heap (the cluster on disk, the page,
`HeapTupleHeaderData`, attribute storage and TOAST, the FSM, the VM, HOT updates and pruning, `smgr`
and `md.c`), all of the locking layer (the buffer manager and clock sweep, pins versus content
locks and the LWLock implementation, the heavyweight lock manager — `LOCKTAG`, the eight-mode
conflict table, 16 hash partitions, the 16-slot fast path and `deadlock.c` — and row locks, which
turn out not to live in the lock manager at all: they are two bits in `t_infomask`, with a
short-lived heavyweight lock used only as a fairness ticket), and now the first four of MVCC: where a
transaction id comes from, that one is not allocated until the first write, and that a transaction's
entire durable outcome is **two bits** in `pg_xact` — where `00` means both "still running" and
"crashed", permanently and indistinguishably — then the second oracle that ambiguity forces you
to keep, the snapshot: three numbers and an array built in one pass under a shared `ProcArrayLock`,
which answers "was this transaction running when I looked" and refuses to say anything at all about
whether it committed — and finally the cache that stops the fallback from being paid twice, hint
bits, which is the reason a read-only `SELECT` is also a write, and, with checksums enabled, writes
WAL roughly equal to the size of the table it reads. Lesson 16 then followed the one fork those
three left open — subtransactions — down to the bytes: `pg_subtrans` is a flat array of 4-byte
*immediate*-parent pointers, 2,048 per page, and once any backend's 64-slot subxid cache overflows,
every reader pays exactly **nesting depth + 1** SLRU lookups per tuple examined, on every scan, for
as long as that transaction stays open. It is lock traffic rather than I/O — a transaction's xids
are consecutive, so the whole chain lands on one page — and hint bits erase it completely, but only
after the transaction commits. The same lesson covers combo CIDs, the array index smuggled into
`t_cid` so that one transaction tree can hold both a `cmin` and a `cmax` in a single 4-byte field.

Lesson 17 then took the other SLRU that subtransactions pointed at, and found the **inverse** cost
model. `pg_multixact` is the only SLRU *pair* in the tree, because a multixact is a variable-length
array of `(xid, status)` pairs and the length has to come from somewhere: the offsets file is a
prefix sum, and `nmembers` is a subtraction between consecutive entries. Each member costs five
bytes — a whole flag byte of which only six values are ever used, plus a 4-byte xid — interleaved
in 20-byte groups of four so the flag word stays an aligned `uint32`. The single bit
`HEAP_XMAX_LOCK_ONLY`, set once at creation time by `GetMultiXactIdHintBits`, is tested *before*
`HEAP_XMAX_IS_MULTI` on every visibility check, so **an ordinary reader never opens `pg_multixact`
at all**: four thousand visibility checks against live shared-locked rows cost zero SLRU lookups,
while lesson 16's subxid chains cost a reader 105,500. What multixacts pay instead is paid by
writers: "expanding" a multixact never mutates it, it copies, so **N transactions locking one row
cost exactly N−1 MultiXactIds and exactly N(N+1)/2 − 1 member slots** — measured to the slot at
N = 20. A 256-entry per-transaction LRU keeps that survivable (two transactions locking 2,000 rows
consume *one* MultiXactId), and it is a cliff rather than a slope: a cyclic working set of 200
distinct multixacts re-reads for free, 400 pays full price forever. And the read path takes **both**
SLRU locks exclusively, every time, backed by eight buffers — the only hot SLRU read in the tree
that does not try a shared lock first, which is why a production cluster can spend 80% of its wait
time on one lock. Operationally the lesson's sharpest result is a negative one: **one live shared
locker pins a table's `relminmxid` and `VACUUM (FREEZE)` cannot move it.**

Lesson 18 then built the xid half of freezing beside it, and the first thing it settles is what
"frozen" physically *is*: **two bits in `t_infomask`**, `HEAP_XMIN_COMMITTED | HEAP_XMIN_INVALID` =
`0x0300`, a combination honest hint-bit setting can never produce. `t_xmin` itself is never
rewritten — the same 743 reads out of the page before and after — which is why that one pair of bits
is the single commit-status write `buffer/README` rule 4 exempts from its shared-lock licence: every
other hint bit *caches* a `pg_xact` lookup, while `0x0300` *asserts that `pg_xact` need not exist*
for that xid, and after `TruncateCLOG` the bit is the only record left. There are then **two
cutoffs doing two different jobs**, and getting them backwards is the easy mistake: `OldestXmin` —
the number `VACUUM VERBOSE` prints as `removable cutoff` — decides what *can* be frozen, while
`FreezeLimit` only decides whether the page *must* be, and is always clamped to be no newer. The
visible consequence is that one unchanged `VACUUM` has three behaviours: at age 2 it prepares freeze
plans and **throws them away**, advancing `relfrozenxid` only to the oldest xmin physically on the
page; past `vacuum_freeze_min_age` it freezes every page it visits while still being free to skip
all-visible ones; and past `vacuum_freeze_table_age` it goes aggressive and may skip nothing. Both
of those GUCs are silently clamped to `autovacuum_freeze_max_age / 2` and `× 0.95`. The write is
exactly `53 + 12·nplans + 2·ntuples` bytes, verified at seven points — which identifies lesson 15's
unexplained 227-byte `FREEZE_PAGE` record as one plan and 81 offset numbers — **unless a checkpoint
happened recently, in which case the same record carries a full page image and costs ~8 KB**, and
that same FPI is what decides whether an opportunistic freeze happens at all. Above the table the
ladder is `relfrozenxid` → `datfrozenxid` → `oldestXid` → four shared-memory limits, with `pg_xact`
truncated a whole 1,048,576-xid segment at a time. And the result an operator most needs: **`autovacuum = off`
does not disable anti-wraparound vacuuming, and neither does `autovacuum_enabled = off` on a table
or `datallowconn = false` on a database** — 29,238 anti-wraparound autovacuums ran in 2m26s with the
GUC reading `off` the whole time, 444 of them on tables that had asked to be left alone and 540
inside `template0`.

Lesson 19 closed Part III with the other half of VACUUM — removal rather than freezing — and its
first result is that **the second heap pass is not about space.** A line pointer may not be set
`LP_UNUSED` while any index entry still points at it, because the next `INSERT` will reuse that slot
and the stale entry would then resolve to a different row. So pass 1 prunes the tuple's storage away
and leaves a 4-byte `LP_DEAD` tombstone, the index phase deletes every entry whose TID is in the
batch, and only then does pass 2 retire the tombstones — an ordering the WAL stream shows directly,
`Heap2/PRUNE` then `Btree/VACUUM` then `Heap2/VACUUM`, every time. One consequence is a `VERBOSE`
line that reads wrong until you know this: a VACUUM can report `tuples: 0 removed` while discharging
a hundred thousand dead item identifiers, because `tuples removed` counts pruning. The batch between
the passes is a flat array, `VacDeadItems`, eight bytes of header plus **six** per TID, sized once
from `maintenance_work_mem` and then clamped by `rel_pages × 291` — so `max_items` is a function of
the *table*, not just of the GUC, and `pg_stat_progress_vacuum.max_dead_tuples` reports it verbatim
(174,761 at 1 MB on a 6,173-page table; 29,100 on a 100-page one). When it fills, VACUUM runs an
extra round, and the cost of a round was measured exactly: **`ceil(ndead / max_items)` predicted
3, 2, 1, 1 index scans at 1, 2, 4 and 16 MB with no error, and each extra round cost 1,378 buffer
accesses against a 1,374-page index — one complete physical scan — while WAL volume stayed flat to
within 100 bytes of 4.3 MB.** Raising `maintenance_work_mem` buys fewer index *reads*, not fewer
index writes. The lesson also measured the three exits: the bypass fires at strictly under 2% of
pages carrying tombstones (19 pages of 1,000 bypassed, 20 did not), `INDEX_CLEANUP OFF` leaves the
tombstones on the heap forever and the pages out of the visibility map, and the failsafe can abandon
a round after bulk-deleting some indexes but not others. And the surprise: **`should_attempt_truncation`
computes its `rel_pages/16` heuristic from *scanned* pages only**, so when the visibility map lets
VACUUM skip the live part of a table the heuristic passes everything, and correctness comes from the
backwards re-scan under `AccessExclusiveLock` rather than from the filter.

Lesson 20 closed Part IV on its own with the layer that sits on top of all of that and changes
visibility by not one bit. Serializable Snapshot Isolation watches reads, watches writes, and aborts
somebody — and the thing to understand first is **why it is a local test**. An anomaly is a cycle in
the dependency graph, snapshot isolation already blocks every kind of cycle except one, and every
remaining cycle provably contains two adjacent rw-antidependency edges meeting at a pivot. So SSI
checks one hop in each direction whenever an edge is added, which costs nothing that grows with the
number of transactions and is **deliberately not necessary** — `README-SSI` names the price in the
same paragraph as the theorem. Experiment E3 pays it: a genuine three-transaction chain with no
cycle anywhere (the serial order T1, T2, T3 reproduces both results exactly) rolls back the pivot —
and the *same schedule* commits cleanly when T1 is declared **`READ ONLY`**, because a read-only
`Tin` cannot have the wr-dependency the closing edge would need. `READ ONLY` is a correctness
argument, not a hint. The other half of the lesson is granularity, and it turned out to be exact
arithmetic on a backend-local counter: promotion fires at the **3rd** tuple read on a page and the
**32nd** page in a relation, matching `max_pred_locks_per_page` = 2 and `64/2 − 1` = 31 to the lock,
with the finer locks *replaced* rather than supplemented. **And promotion cascades** — acquiring the
promoted page lock is itself an acquire, so it bumps the relation counter again, which is how five
reads on one page can produce a relation lock. The consequence is the lesson's sharpest measurement:
two runs touching provably disjoint rows, differing only in one extra `SELECT` that crosses the page
threshold, and the second one aborts. Also worth knowing before you write your next write-skew demo:
**a sequential scan takes a relation-level predicate lock before examining a single tuple**, so
every tiny-table demonstration of SSI is a demonstration of table-granularity detection and teaches
nothing about any of this.

Lesson 21 opened Part V by going down to the bytes of a single WAL record, and the result worth
carrying is that **the format has no terminator anywhere.** A record is 24 bytes of fixed header,
then a chain of self-describing fragment headers each introduced by one `id` byte, then an
undelimited payload whose boundaries are implied entirely by lengths already read — so the decoder's
loop is arithmetic, `while (remaining > datatotal)`, and a parser that keeps reading `id` bytes past
that point consumes payload as structure and produces *plausible* output rather than an error. Three
records were hand-parsed out of `pg_wal` with the arithmetic closing exactly: 100 bytes for a
no-FPI heap insert, **230 for the identical insert carrying a full-page image**, and 128 once
`wal_compression = pglz` shrank the image — a 2.3× swing on one statement decided by nothing but
checkpoint timing, via the single line `needs_backup = (page_lsn <= RedoRecPtr)`. Two details pay
for themselves: the full-page image's hole has a **two-mode length** — derived as `BLCKSZ − length`
when uncompressed, but explicitly stored in an extra 2-byte header once compressed, because the
subtraction stops working — and an image *suppresses* the per-block tuple data rather than
accompanying it, so the row is never logged twice. The dispatch side is a macro trick: the order of
lines in `rmgrlist.h` **is** the wire protocol, with the file included twice under a redefined
`PG_RMGR` to number an enum and to populate a 256-slot table of function pointers, which is why
`xl_rmid = 10` on disk and line 38 of that header are the same fact. The id space has a deliberate
hole at 22..127, and it buys a diagnostic distinction worth knowing at 3 a.m.: out of range means
corruption, in the custom range but unregistered means a missing extension. This was also the run on
which **the pinned source package left the Ubuntu archive**, so every citation is now verified
against two upstream tags rather than one.

Lesson 22 took the other side of the same record — the writer — and the thing worth carrying is that
**the backend assembling a WAL record is working from a cached value it is not allowed to trust.**
`RedoRecPtr`, the pointer the full-page-image decision turns on, is a *backend-local static* that
`GetFullPageWriteInfo` hands out without any lock at all; the real one lives in shared memory behind
the insertion locks. So assembly records, in `fpw_lsn`, the lowest LSN of any page it declined to
image, `XLogInsertRecord` rechecks that against the authoritative value once it holds a lock, and if
the guess was wrong it throws the whole assembled record away and returns `InvalidXLogRecPtr` into a
`do`-`while` that builds it again from scratch. Forcing exactly that — one session inserting, a
second issuing `CHECKPOINT` in between — turned the same `INSERT` statement from a **61-byte record
into a 222-byte one**, and the proof it came from the retry is that there are *zero bytes of WAL*
between the checkpoint record's end and the insert's start, so nothing could have refreshed the
cache. The other number to keep is a `#define`: **`NUM_XLOGINSERT_LOCKS` is 8**, not a GUC, not
scaled by core count or `max_connections`. Twelve concurrent inserters put nine of twelve backends
on `LWLock:WALInsert`, and that wait event cannot distinguish a backend queued for a lock from a
backend watching another's progress inside `WaitXLogInsertionsToFinish` — two problems with opposite
fixes and one name. The reservation itself is five assignments under a spinlock, made that short by
counting in "usable bytes" that exclude every WAL page header, which is directly visible in the
LSN arithmetic: of 5,421 records in one window, 5,363 spanned exactly `MAXALIGN(record_length)` and
58 spanned exactly 24 bytes more, one short page header each. And the one record type that takes all
eight locks exclusively, `XLOG_SWITCH`, costs ~0.48 ms per megabyte of segment it has to zero-fill —
invisible in the mean, 4.1× in the tail.

Lesson 23 followed that record to disk, and the thing worth carrying is that **group commit is not a
feature — it is the return value of one lock call.** `XLogFlush` has no queue structure, no leader
election and no configuration: it calls `LWLockAcquireOrWait(WALWriteLock)`, which acquires the lock
if it is free and otherwise *waits without acquiring it*, so the losers wake, re-read
`LogwrtResult` under a spinlock, find their commit LSN already below the flush frontier, and return
having issued no syscall at all. The winner deliberately flushes to `insertpos` — everything that
has finished inserting — rather than to its own LSN. The measurement is the whole argument: one
session committing 20,000 times costs exactly **20,000 `fsync`s**, and sixteen sessions committing
320,000 times cost **50,246** — sixteen times the work for two and a half times the syncs, with
`commit_delay` at its default of 0 throughout. Above that, the batch ceiling is the **number of
concurrent committers**, not the delay: at sixteen sessions the best any `commit_delay` achieved was
15.95 commits per flush, and buying the last two of those sixteen cost twenty times more delay than
the first fourteen. `commit_delay` also has a gate that fails silently — 1000 µs at
`commit_siblings = 100` measured *identically to no delay at all*, because
`MinimumActiveBackends(100)` can never pass with sixteen backends and nothing anywhere reports the
skip. Two further results are worth knowing before touching the setting: **four of the five
`synchronous_commit` levels take byte-identical local paths**, because the gate tests
`> SYNCHRONOUS_COMMIT_OFF` and the remote decision lives in a different function behind a different
condition; and **`off` does not mean "no flush"** — 300 `DROP TABLE`s that had asked for `off` still
took exactly 1.000 syncs per commit, because `nrels > 0` overrides it. The exposure of a genuinely
asynchronous commit was measured directly rather than quoted: **104 bytes of committed-but-unflushed
WAL, visible for roughly 50 ms**, closed early by the latch `XLogSetAsyncXactLSN` sets rather than at
the documented three-`wal_writer_delay` bound.

**Lesson 24, checkpoints (2026-12-11), is the other half of lesson 23's bargain**: durable WAL is a
durable set of instructions, not a durable database, and a checkpoint is the claim that everything
before one chosen LSN is already in the data files. Its single most useful result is that
`checkpoint_completion_target` is a literal controlling equation rather than a hint — the same
~11,350 dirty buffers took **`write = 54.001 s`** under a timed checkpoint at `0.9 × 60 s`, draining
a flat 211 buffers per second, and **`write = 0.028 s`** under a manual `CHECKPOINT`, which passes
`CHECKPOINT_IMMEDIATE` and so never consults the controller at all: identical work, **1,929× more
concentrated**. Three more findings are worth knowing before touching any checkpoint setting. **The
REDO pointer is never where the checkpoint record is** — the gap is other backends' work, measured at
56 bytes on an idle cluster and 25,395,776 bytes across 95,915 records under three writers, and it is
exactly what crash recovery must replay. **A checkpoint resets the full-page-image clock, and the
first touch of a page afterwards costs 31.8×** (4,193 bytes against 132), which `wal_compression`
reduces to roughly 5× — and on these half-empty pages `pglz` beat `lz4` by 8.3%, the opposite of the
usual advice. And **an idle cluster costs nothing because of a single flag bit**: `timed_checkpoints`
went 6 → 7 while the stored checkpoint LSN did not move, after a 100-second window in which WAL grew
by exactly one 50-byte `XLOG_MARK_UNIMPORTANT` record. Two things the entry is explicit about not
showing: the sync phase, because fsync on this container costs 25–35 µs and every `sync=` figure is
`0.001 s`; and the per-tablespace write-balancing heap, which a single-tablespace cluster never
exercises.

**Lesson 25, crash recovery (2026-12-12), is what lesson 24's REDO pointer was for.** Recovery is not
triggered by finding WAL: it is triggered by one enum, `ControlFile->state != DB_SHUTDOWNED`, and it
starts at `checkPointCopy.redo` rather than at the checkpoint record, backing up to re-read the record
sitting there. From then on it is a flat single-threaded loop — one startup process, eight fixed steps
per record — and the whole of it was measured closing to the byte: **986,485 records and 94,758,576
bytes replayed in 0.40 s**, which is 94,059,507 bytes of records plus 421,357 bytes of MAXALIGN
padding plus 277,712 bytes of page headers, **residual zero**, at 2.5M records/s with 0.38 s of CPU
inside 0.40 s of elapsed time. The mechanism that makes that loop safe to re-run is one comparison,
`lsn <= PageGetLSN(page)` with `lsn` being the LSN *after* the record, and the lesson's central
measurement is a designed experiment that forced all three outcomes at once: of **1,400 block
references, 400 were restored wholesale from a full-page image, 600 were skipped as already present
and 400 were applied** — and **400 of those 600 skips were decided by equality, not by strict
less-than**, because the page on disk had last been written by exactly that record. The `=` in `<=`
saved 29% of the block work in one small experiment. Three further results are worth knowing. **A
full-page image with `BKPIMAGE_APPLY` unset is a consistency check rather than a repair** — the same
bytes in the record, the opposite meaning in redo — and turning `wal_consistency_checking` on for
everything cost **45.9× the WAL and 7.7× the redo time** for identical statements, 2.5 µs per masked
8 KB comparison. **Crash recovery records no progress whatsoever**: `minRecoveryPoint` stays `0/0`, so
killing a recovery 0.5 s in made the next one restart at the byte-identical LSN and replay all 3.4M
records again. And **redo stops at the first record header it cannot validate, which is the real
durability boundary** — zeroing the WAL tail past a commit destroyed 20,000 committed rows while the
cluster logged `database system is ready to accept connections` and nothing else, and random garbage
there never even reached the CRC, failing on the 64-bit `xl_prev` back-link first.

## Paused Tracks

**None.** The PostgreSQL track was the only paused subject and it has been active again since
2026-11-27, with its first post-pause entry on 2026-11-28.

The `tracks/` folder therefore holds no paused syllabus at the moment. What it does hold is
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) — the active track's
operational knowledge: the pre-installed cluster, how source provenance is proved, how to recover a
file too large for one tool call, and fifty-three cumulative measurement traps — plus the JanusGraph
track's two frozen PR-candidate registers. None of those are tracks.

### Previous track: JanusGraph Codebase — complete

**28 lessons, 2026-10-30 to 2026-11-26, capstone 2026-11-27.** [Capstone document &rarr;](2026/11/2026-11-27-janusgraph-capstone/README.md) · PR candidates: [volume 1, frozen, 1–64](tracks/janusgraph-registers.md) and [volume 2, 65–83](tracks/janusgraph-registers-2.md)

A bottom-up read of the JanusGraph source at pinned commit `a59ae8d8`, climbing the translation it
performs: the storage contract (`KeyColumnValueStore`, `StoreFeatures`, the in-memory and BerkeleyJE
backends) &rarr; graph &harr; bytes (`IDManager`, `VertexIDAssigner`, `EdgeSerializer`,
`StandardSerializer`) &rarr; the write path (`StandardJanusGraphTx`, `commit`, `IndexSerializer`,
`ConsistentKeyLocker`) &rarr; the read path (vertex caches, the two query builders, `QueryProcessor`)
&rarr; Gremlin integration (the optimizer strategies, `JanusGraphStep`) &rarr; schema, mixed indexes
and the CQL backend. The pin never moved: `master` received no commit in the 30 days the track ran,
verified seven times by `list_commits` and by blob-SHA identity on every file cited by line number.

The capstone assembles all six parts into one system map, walks four traversals end to end (a
property-update commit, a vertex-centric read, a graph-centric read against a mixed index, and a
recovery), and performs the three reads the last lesson scheduled for it — which **closed PR
candidate 79 by disproving its premise** (`BackendTransaction.commitIndexes()` is declared with no
`throws` and catches `Throwable` per index, so it cannot signal failure by throwing), established
that `IndexTransaction.restore` is retried under `storage.write-time` while `IndexTransaction.commit`
is neither retried nor time-bounded, and settled that `mixed-index-batch-size` is a request-size knob
rather than a memory knob. Its one-sentence thesis: JanusGraph **borrows** the storage backend's
atomicity for a single write-ahead log entry and then uses that entry as evidence the storage write
landed — and on default CQL, where the log is a different store in a different partition written by
a different unlogged batch, the loan does not clear.

**The mode flipped on 2026-11-03, and the reason is worth keeping.** The track began as a
`contributor-reading` track: each entry a short reading guide — the files to open as pinned
permalinks, a minimum map, four to six questions deliberately left *unanswered*, one exercise in the
local clone, and real open upstream issues — with the reader writing the `## My Notes` half and the
next session answering his open questions from the code. Sessions 01, 02, 03 and 04 all shipped with
that half as the untouched template: 24 posed questions, zero answered. Session 04 stated the
problem plainly, named the two honest options, and recorded a decision rule for session 05 to
execute rather than ask a fifth time. From lesson 05 on the entries answer their own questions and
carry *Where This Breaks Down*, *Further Study*, *Next Steps* and *Takeaways*. **Sessions 01–04's
`## My Notes` sections remain the reader's to fill at any time and are never edited by a run.**

**The honest qualification, recorded here because the capstone records it too:** 28 lessons, 20
outstanding hands-on experiments, and **not one run ever executed JanusGraph**. Every finding is
read rather than reproduced.

The per-lesson narrative that stood in this section while JanusGraph was the active track — the
running notes on the mode switch, the six re-pin reviews, and the per-lesson findings — is preserved
in this file's git history, in the commit immediately preceding the 2026-11-27 capstone commit, and
the full session log and `Verified by lesson NN` fact blocks are in `TRACK.md`'s history at the same
point. It was removed here for the same reason the PostgreSQL narrative was removed on 2026-10-30:
the root README is an index, and the lesson documents in the table below are the real record.

### Previous track: SQLite Internals — complete

**33 lessons, 2026-09-16 to 2026-10-18, capstone 2026-10-19.** [Capstone document &rarr;](2026/10/2026-10-19-sqlite-capstone/README.md)

The capstone assembles the engine end to end: all ten modules `sqlite.org/arch.html` names mapped to the lessons that covered them, one system map, the four traversals (point read, write, commit, recovery), and the four tradeoffs above. It also makes three corrections that are only visible once the layers sit side by side — a page can live in three places and not just the page cache; `quick_check` is a *weaker* check at nearly the same I/O as `integrity_check` (19.8 ms vs 94.1 ms of CPU at an identical 2,254 reads) and is blind to index key order; and `VACUUM`'s row copy is fast because of `sqlite3BtreeTransferRow`'s `memcpy` one layer above the b-tree, not because of the b-tree. The hands-on is project-scale: build a read-only SQLite reader from the header bytes up in eight steps, each cross-checked against `dbstat`, `sqlite_dbpage` or a pragma.

The full 33-item syllabus with every lesson title as taught is preserved in git history and indexed in [`TRACK-ARCHIVE.md`](TRACK-ARCHIVE.md) under row "31 – 33"; the lesson documents themselves are in the index below, which is the real record.

## Format

Day folders live at `YYYY/MM/YYYY-MM-DD-<slug>/`:

- `README.md`: the track entry — a lesson, or, in a `contributor-reading` track, a reading session. If a lesson is genuinely large, `README.md` becomes a short overview linking numbered sub-documents (`01-<subtopic>.md`, `02-<subtopic>.md`, …) in the same folder; reading sessions are never split.
- `daily-diff.md`: that day's Daily Diff digest.

Every document starts with an `entry-meta` HTML comment (date, type, track, lesson, title, slug). The index below is generated from those blocks. `type` is `lesson`, `reading-session`, `daily-diff`, or `capstone`; a capstone carries `lesson: —` and shows `—` in the `#` column of the index.

A lesson contains, in order:

1. Title and a one-line `date · track · lesson N of T` header
2. **Where This Fits**: previous lesson, what this adds, what it sets up
3. A point-wise breakdown of the real mechanics (headed sections, tables, code; no prose walls)
4. At least one structural Mermaid diagram
5. **Hands-On**: something to run that makes the internals visible, with what to look for
6. **Where This Breaks Down**: limits, costs, and tradeoffs
7. **Further Study**, 8. **Next Steps**, 9. **Sources** (only links verified that day), 10. **Takeaways**

A reading session contains instead: the header line with the pinned short SHA; **From Your Last Notes** (answers to the previous session's open questions, skipped on session 01); **Where This Fits**; **Today's Reading** (the files to open as pinned permalinks, with line ranges and what to skip); **Map**; **Questions To Answer From The Code**; **Hands-On**; **Contribution Radar** (real open upstream issues); **My Notes** (the reader's half); **Sources**. It carries no *Where This Breaks Down*, *Further Study*, *Next Steps* or *Takeaways* — those would be the entry doing the reader's thinking for him.

Entries before 2026-09-16 predate the track model. They came from a five-slot topic rotation (Database Internals, System Design / Paper Analysis, Tech Blog Analysis, The Daily Diff Digest, Variety) and are kept in the index as history.

## Index

| Date | # | Entry | Track | Daily Diff |
|------|---|-------|-------|------------|
| 2026-08-30 | — | [ClickHouse MergeTree Internals — Storage, Indexing, and Replication](2026/08/2026-08-30-clickhouse-mergetree-internals/README.md) | pre-track · Database Internals | — |
| 2026-09-03 | — | [Spanner — How TrueTime Turns Clock Uncertainty Into External Consistency](2026/09/2026-09-03-spanner-truetime-external-consistency/README.md) | pre-track · System Design / Paper Analysis | — |
| 2026-09-04 | — | [How Discord Moved Trillions of Messages From Cassandra to ScyllaDB](2026/09/2026-09-04-discord-cassandra-scylladb-migration/README.md) | pre-track · Tech Blog Analysis | — |
| 2026-09-05 | — | — | pre-track · The Daily Diff Digest | [The Daily Diff — Agentic AI, a Kernel io_uring Gotcha, and Meta's ZGateway Proxy for ZippyDB](2026/09/2026-09-05-daily-diff-zgateway-proxy/README.md) |
| 2026-09-06 | — | [C²KV — Making KV-Cache Reuse Compression-Aware and Position-Free](2026/09/2026-09-06-c2kv-composable-kv-cache-reuse/README.md) | pre-track · Variety | — |
| 2026-09-07 | — | [PostgreSQL MVCC Internals — Tuple Versions, Hint Bits, HOT Chains, and VACUUM](2026/09/2026-09-07-postgres-mvcc-vacuum-internals/README.md) | pre-track · Database Internals | — |
| 2026-09-08 | — | [Amazon Aurora — The Log Is the Database, and How It Avoids Consensus](2026/09/2026-09-08-amazon-aurora-log-is-the-database/README.md) | pre-track · System Design / Paper Analysis | — |
| 2026-09-10 | — | [Notion's Postgres Sharding — From Monolith to 480 Shards, Then a Zero-Downtime 3x Re-shard](2026/09/2026-09-10-notion-postgres-sharding/README.md) | pre-track · Tech Blog Analysis | — |
| 2026-09-12 | — | — | pre-track · The Daily Diff Digest | [The Daily Diff — AI Agents Accused of Hacking, a Navier-Stokes Proof, and ClickHouse's WalShadow Physical-WAL Replication](2026/09/2026-09-12-daily-diff-walshadow-physical-wal-replication/README.md) |
| 2026-09-14 | — | [Kubernetes Prow & Tide — How OWNERS Trees and Batch-Tested Merge Queues Actually Work](2026/09/2026-09-14-kubernetes-prow-tide-merge-automation/README.md) | pre-track · Variety | — |
| 2026-09-15 | — | [SQLite WAL Internals — Frame Checksums, Checkpoints, and the 16-Year Reset Race That Broke Tailscale](2026/09/2026-09-15-sqlite-wal-internals-reset-bug/README.md) | pre-track · Database Internals | — |
| 2026-09-16 | 01 | [The Database File Header and How lockBtree() Bootstraps Page 1](2026/09/2026-09-16-sqlite-file-header-page1-bootstrap/README.md) | SQLite | [digest (edition 2026-09-13)](2026/09/2026-09-16-sqlite-file-header-page1-bootstrap/daily-diff.md) |
| 2026-09-17 | 02 | [Varints, Serial Types, and the Record Format](2026/09/2026-09-17-sqlite-varints-serial-types-record-format/README.md) | SQLite | [digest (edition 2026-09-15)](2026/09/2026-09-17-sqlite-varints-serial-types-record-format/daily-diff.md) |
| 2026-09-18 | 03 | [The B-tree Page Header, Cell Pointer Array, and the Four Cell Layouts](2026/09/2026-09-18-sqlite-btree-page-header-cell-layouts/README.md) | SQLite | [digest (no new edition; 2026-09-15 revisited)](2026/09/2026-09-18-sqlite-btree-page-header-cell-layouts/daily-diff.md) |
| 2026-09-19 | 04 | [In-Page Space Management — freeSpace(), pageFindSlot(), and defragmentPage()](2026/09/2026-09-19-sqlite-page-space-allocator-defragmentation/README.md) | SQLite | [digest (edition 2026-09-16)](2026/09/2026-09-19-sqlite-page-space-allocator-defragmentation/daily-diff.md) |
| 2026-09-20 | 05 | [Cell Payload Overflow — nLocal, the Sawtooth, and the Overflow Chain](2026/09/2026-09-20-sqlite-cell-payload-overflow/README.md) | SQLite | [digest (edition 2026-09-17)](2026/09/2026-09-20-sqlite-cell-payload-overflow/daily-diff.md) |
| 2026-09-21 | 06 | [The Database Freelist — Trunk Pages, Leaf Arrays, and Swap-With-Last Reuse](2026/09/2026-09-21-sqlite-freelist-trunk-leaf-pages/README.md) | SQLite | [digest (edition 2026-09-19)](2026/09/2026-09-21-sqlite-freelist-trunk-leaf-pages/daily-diff.md) |
| 2026-09-22 | 07 | [The Schema Table — Root Pages, sqlite3InitOne(), and the Cookie That Reparses Everything](2026/09/2026-09-22-sqlite-schema-table-rootpages-initone/README.md) | SQLite | [digest (edition 2026-09-20)](2026/09/2026-09-22-sqlite-schema-table-rootpages-initone/daily-diff.md) |
| 2026-09-23 | 08 | [Table B-trees — Rowids, INTEGER PRIMARY KEY Aliasing, and WITHOUT ROWID](2026/09/2026-09-23-sqlite-rowid-ipk-without-rowid/README.md) | SQLite | [digest (edition 2026-09-21)](2026/09/2026-09-23-sqlite-rowid-ipk-without-rowid/daily-diff.md) |
| 2026-09-24 | 09 | [Index B-trees — Key Records, Sort Order, and the Covering-Index Bargain](2026/09/2026-09-24-sqlite-index-btrees-sort-order-covering/README.md) | SQLite | [digest (edition 2026-09-22)](2026/09/2026-09-24-sqlite-index-btrees-sort-order-covering/daily-diff.md) |
| 2026-09-25 | 10 | [BtCursor Navigation — The Page Stack, the Two Movetos, and Save/Restore](2026/09/2026-09-25-sqlite-btcursor-navigation-seek-restore/README.md) | SQLite | [digest (no new edition; newest is 2026-09-22)](2026/09/2026-09-25-sqlite-btcursor-navigation-seek-restore/daily-diff.md) |
| 2026-09-26 | 11 | [Insertion and Page Splits — balance(), balance_quick(), balance_deeper() and balance_nonroot()](2026/09/2026-09-26-sqlite-balance-page-splits/README.md) | SQLite | [digest (no new edition; newest is 2026-09-22)](2026/09/2026-09-26-sqlite-balance-page-splits/daily-diff.md) |
| 2026-09-27 | 12 | [Deletion, Underflow, and Rebalancing — sqlite3BtreeDelete(), dropCell(), and the 2/3 Rule](2026/09/2026-09-27-sqlite-delete-underflow-rebalance/README.md) | SQLite | [digest (edition 2026-09-25)](2026/09/2026-09-27-sqlite-delete-underflow-rebalance/daily-diff.md) |
| 2026-09-28 | 13 | [Auto-Vacuum — Pointer-Map Pages, relocatePage(), and the Arithmetic of finalDbSize()](2026/09/2026-09-28-sqlite-autovacuum-ptrmap-page-relocation/README.md) | SQLite | [digest (edition 2026-09-27)](2026/09/2026-09-28-sqlite-autovacuum-ptrmap-page-relocation/daily-diff.md) |
| 2026-09-29 | 14 | [The Page Cache — PgHdr, pcache1's LRU, and Why the Dirty List Is Sorted Twice](2026/09/2026-09-29-sqlite-page-cache-pghdr-dirty-lists/README.md) | SQLite | [digest (edition 2026-09-28)](2026/09/2026-09-29-sqlite-page-cache-pghdr-dirty-lists/daily-diff.md) |
| 2026-09-30 | 15 | [The Pager State Machine — Seven States, Three Locks, and the PENDING Byte Nobody Records](2026/09/2026-09-30-sqlite-pager-state-machine-lock-states/README.md) | SQLite | [digest (edition 2026-09-29)](2026/09/2026-09-30-sqlite-pager-state-machine-lock-states/daily-diff.md) |
| 2026-10-01 | 16 | [The Rollback Journal — Why the Magic Number Is Written Last](2026/10/2026-10-01-sqlite-rollback-journal-atomic-commit/README.md) | SQLite | [digest (no new edition; newest is 2026-09-29)](2026/10/2026-10-01-sqlite-rollback-journal-atomic-commit/daily-diff.md) |
| 2026-10-02 | 17 | [Hot Journals and the Super-Journal — A 285-Byte File Decides Whether Three Databases Commit](2026/10/2026-10-02-sqlite-hot-journals-super-journal-recovery/README.md) | SQLite | [digest (edition 2026-10-01)](2026/10/2026-10-02-sqlite-hot-journals-super-journal-recovery/daily-diff.md) |
| 2026-10-03 | 18 | [The VFS — Two Dispatch Tables, Five Locking Styles, and the File Descriptor That Outlives Its Connection](2026/10/2026-10-03-sqlite-vfs-locking-styles-inode-emulation/README.md) | SQLite | [digest (edition 2026-09-30)](2026/10/2026-10-03-sqlite-vfs-locking-styles-inode-emulation/daily-diff.md) |
| 2026-10-04 | 19 | [The WAL and Its Index — Frame Append, a Hash That Is a Permutation, and Five Read Marks](2026/10/2026-10-04-sqlite-wal-frames-walindex-readmarks/README.md) | SQLite | [digest (edition 2026-10-02)](2026/10/2026-10-04-sqlite-wal-frames-walindex-readmarks/daily-diff.md) |
| 2026-10-05 | 20 | [The Checkpoint — mxSafeFrame, the WAL Iterator, and SQLITE_BUSY With All the Work Done](2026/10/2026-10-05-sqlite-wal-checkpoint-algorithm/README.md) | SQLite | [digest (edition 2026-10-03)](2026/10/2026-10-05-sqlite-wal-checkpoint-algorithm/daily-diff.md) |
| 2026-10-06 | 21 | [From SQL Text to Parse Tree — aiClass, a 666-Byte Keyword Table, and the Three Keywords %fallback Could Not Fix](2026/10/2026-10-06-sqlite-tokenizer-and-lemon-parser/README.md) | SQLite | [digest (edition 2026-10-05)](2026/10/2026-10-06-sqlite-tokenizer-and-lemon-parser/daily-diff.md) |
| 2026-10-07 | 22 | [Name Resolution — the Outward Walk, Seven Candidate Sources, and a NOT NULL Optimization That Returns a Wrong Answer on 3.45.1](2026/10/2026-10-07-sqlite-name-resolution-expr-select-trees/README.md) | SQLite | [digest (edition 2026-10-06)](2026/10/2026-10-07-sqlite-name-resolution-expr-select-trees/daily-diff.md) |
| 2026-10-08 | 23 | [The VDBE — One Allocation Holding the Program, the Registers and the Cursors, and a Mem Cell That Caches Two Types at Once](2026/10/2026-10-08-sqlite-vdbe-registers-and-mem-cells/README.md) | SQLite | [digest (edition 2026-10-07)](2026/10/2026-10-08-sqlite-vdbe-registers-and-mem-cells/daily-diff.md) |
| 2026-10-09 | 24 | [Type Affinity, Collating Sequences and Value Comparison — Seven ASCII Characters, a Rolling 4-Byte Hash, and a Conversion That Is Undone After Every Row](2026/10/2026-10-09-sqlite-affinity-collation-comparison/README.md) | SQLite | [digest (edition 2026-10-08)](2026/10/2026-10-09-sqlite-affinity-collation-comparison/daily-diff.md) |
| 2026-10-10 | 25 | [Code Generation for INSERT, UPDATE and DELETE — An Affinity String That Moves Between Two Opcodes, a Record Built Last on Purpose, and a Delete That Only Runs a Hook](2026/10/2026-10-10-sqlite-insert-update-delete-codegen/README.md) | SQLite | [digest (edition 2026-10-09)](2026/10/2026-10-10-sqlite-insert-update-delete-codegen/daily-diff.md) |
| 2026-10-11 | 26 | [The Query Planner — A Cost Model in 10·log2 Units, a Solver That Keeps Twelve Paths, and a Crossover Predictable to the Single Row](2026/10/2026-10-11-sqlite-query-planner-whereloop-path-solver/README.md) | SQLite | [digest (edition 2026-10-10)](2026/10/2026-10-11-sqlite-query-planner-whereloop-path-solver/daily-diff.md) |
| 2026-10-12 | 27 | [ANALYZE Statistics — One Integer Per Index Prefix, 24 Samples Chosen by an LCG, and a Two-Unit Discount Decided by a Column the Query Never Mentions](2026/10/2026-10-12-sqlite-analyze-stat1-stat4-estimators/README.md) | SQLite | [digest (edition 2026-10-11)](2026/10/2026-10-12-sqlite-analyze-stat1-stat4-estimators/daily-diff.md) |
| 2026-10-13 | 28 | [The VDBE sorter: PMAs, the merge tree, and the LIMIT that turns it off](2026/10/2026-10-13-sqlite-vdbe-sorter-external-merge/README.md) | SQLite | [digest (edition 2026-10-12)](2026/10/2026-10-13-sqlite-vdbe-sorter-external-merge/daily-diff.md) |
| 2026-10-14 | 29 | [Savepoints and Statement Journals — One Stack, Two Counters, and a 64 KB Threshold That Decides Whether Rollback Touches the Disk](2026/10/2026-10-14-sqlite-savepoints-statement-journals/README.md) | SQLite | [digest (edition 2026-10-13)](2026/10/2026-10-14-sqlite-savepoints-statement-journals/daily-diff.md) |
| 2026-10-15 | 30 | [Virtual Tables and xBestIndex — A Cost Channel Only 10 Bits Wide, a Planner That Asks the Same Question Up to K+4 Times, and One Integer Field That Explains Three Documented Limitations](2026/10/2026-10-15-sqlite-vtab-xbestindex-dbstat-dbpage/README.md) | SQLite | [digest (edition 2026-10-14)](2026/10/2026-10-15-sqlite-vtab-xbestindex-dbstat-dbpage/daily-diff.md) |
| 2026-10-16 | 31 | [Memory-Mapped I/O and the Allocator Stack — A Mapping That Is Always 256 Bytes Too Short, a Page Cache That Costs 4368 Bytes Per 4096-Byte Page, and a Lookaside Buffer That Hands Out 123 Slots When You Asked For 40](2026/10/2026-10-16-sqlite-mmap-memory-allocation-lookaside/README.md) | SQLite | [digest (edition 2026-10-15)](2026/10/2026-10-16-sqlite-mmap-memory-allocation-lookaside/daily-diff.md) |
| 2026-10-17 | 32 | [Verifying a Database — A 282-Byte Bitmap That Finds Orphaned Pages, a 4096-Byte Min-Heap That Proves Every Byte Is Used Exactly Once, and a quick_check That Quietly Still Counts Index Entries](2026/10/2026-10-17-sqlite-integrity-check-test-strategy/README.md) | SQLite | [digest (edition 2026-10-16)](2026/10/2026-10-17-sqlite-integrity-check-test-strategy/daily-diff.md) |
| 2026-10-18 | 33 | [VACUUM and VACUUM INTO — A Randomly-Named ATTACH, a 3× Write Amplification You Can Halve With One Pragma, and a Truncate That Happens After the Commit](2026/10/2026-10-18-sqlite-vacuum-into-backup-api/README.md) | SQLite | [digest (edition 2026-10-17)](2026/10/2026-10-18-sqlite-vacuum-into-backup-api/daily-diff.md) |
| 2026-10-19 | — | [SQLite Capstone — The Whole Engine, Ten Layers Deep, and the Four Tradeoffs It Is Built On](2026/10/2026-10-19-sqlite-capstone/README.md) | SQLite · capstone | [digest (edition 2026-10-18)](2026/10/2026-10-19-sqlite-capstone/daily-diff.md) |
| 2026-10-20 | 01 | [The Cluster on Disk — Nine sprintf Branches, Four Fork Names With No Underscore In Them, and a 32,767-Segment Ceiling](2026/10/2026-10-20-postgres-cluster-on-disk-forks-segments/README.md) | PostgreSQL | [digest (edition 2026-10-19)](2026/10/2026-10-20-postgres-cluster-on-disk-forks-segments/daily-diff.md) |
| 2026-10-21 | 02 | [The Page — Four Bytes at Offset 16 That Identify Every Heap Page, Two 15-Bit Fields That Cap BLCKSZ at 32 KB, and Why MaxHeapTupleSize Is 8160 and Not 8164](2026/10/2026-10-21-postgres-page-header-line-pointers/README.md) | PostgreSQL | [digest (edition 2026-10-20)](2026/10/2026-10-21-postgres-page-header-line-pointers/daily-diff.md) |
| 2026-10-22 | 03 | [The Heap Tuple Header — Twenty-Seven Documented Bytes That Occupy Twenty-Three, a Null Bitmap That Is Free Below Nine Columns, and Two Different Ways to Store a NULL](2026/10/2026-10-22-postgres-heap-tuple-header/README.md) | PostgreSQL | [digest (edition 2026-10-21)](2026/10/2026-10-22-postgres-heap-tuple-header/daily-diff.md) |
| 2026-10-23 | 04 | [Attribute Storage — A 126-Byte Boundary That Costs Six Bytes to Cross, One Byte That Decides Whether to Align, and 1,996-Byte Chunks Derived From a Quarter of a Page](2026/10/2026-10-23-postgres-attribute-storage-varlena-toast/README.md) | PostgreSQL | [digest (edition 2026-10-22)](2026/10/2026-10-23-postgres-attribute-storage-varlena-toast/daily-diff.md) |
| 2026-10-24 | 05 | [The Free Space Map — One Byte Per Page, 4,069 Slots Because 4,095 Is a Power of Two, and Eight Bytes of Rounding That Cost a Whole Page](2026/10/2026-10-24-postgres-free-space-map/README.md) | PostgreSQL | [digest (edition 2026-10-23)](2026/10/2026-10-24-postgres-free-space-map/daily-diff.md) |
| 2026-10-25 | 06 | [The Visibility Map — Two Bits Per Page in 8,168 Bytes, One Byte That Goes 0xFF to 0xF3 When You Update One Row, and 59 Heap Fetches for That One Row](2026/10/2026-10-25-postgres-visibility-map/README.md) | PostgreSQL | [digest (edition 2026-10-24)](2026/10/2026-10-25-postgres-visibility-map/daily-diff.md) |
| 2026-10-26 | 07 | [HOT Updates and Page Pruning — A Line Pointer Whose lp_off Is Not a Byte Offset, 888 Free Bytes That Survive Three Full Scans, and 2,000 Updates With Zero Bytes of Growth](2026/10/2026-10-26-postgres-hot-updates-page-pruning/README.md) | PostgreSQL | [digest (edition 2026-10-25)](2026/10/2026-10-26-postgres-hot-updates-page-pruning/daily-diff.md) |
| 2026-10-27 | 08 | [smgr and md.c — Two lseeks to Measure a Relation, 2,860 Writes Collapsed Into 48 fallocates, and 40,800 Dirty Blocks That Cost 21 fsyncs](2026/10/2026-10-27-postgres-smgr-md-segments-fsync-queue/README.md) | PostgreSQL | [digest (edition 2026-10-26)](2026/10/2026-10-27-postgres-smgr-md-segments-fsync-queue/daily-diff.md) |
| 2026-10-28 | 09 | [The Buffer Manager — a 64-Byte Descriptor, One Global Counter That Swept a Contiguous 2,000-Buffer Arc, and a 242 MB Scan That Evicted Nothing](2026/10/2026-10-28-postgres-buffer-manager-clock-sweep/README.md) | PostgreSQL | [digest (edition 2026-10-27)](2026/10/2026-10-28-postgres-buffer-manager-clock-sweep/daily-diff.md) |
| 2026-10-29 | 10 | [Pins vs Content Locks — a 16-Byte LWLock, 208 of Them in 26,624 Bytes, a VACUUM That Waited 22 Seconds, and One Cursor That Stalled Replay for Exactly 8,000 ms](2026/10/2026-10-29-postgres-pins-content-locks-lwlock/README.md) | PostgreSQL | [digest (no edition available)](2026/10/2026-10-29-postgres-pins-content-locks-lwlock/daily-diff.md) |
| 2026-10-30 | 01 | [Setup and the data model — a vertex is a row](2026/10/2026-10-30-janusgraph-setup-and-data-model/README.md) | JanusGraph | [digest (edition 2026-10-29)](2026/10/2026-10-30-janusgraph-setup-and-data-model/daily-diff.md) |
| 2026-10-31 | 02 | [The KeyColumnValueStore contract — a half-open interval over one row](2026/10/2026-10-31-janusgraph-kcv-store-contract/README.md) | JanusGraph | [digest (edition 2026-10-30)](2026/10/2026-10-31-janusgraph-kcv-store-contract/daily-diff.md) |
| 2026-11-01 | 03 | [StoreManager and StoreFeatures — 24 booleans a backend declares about itself](2026/11/2026-11-01-janusgraph-store-manager-features/README.md) | JanusGraph | [digest (edition 2026-10-31)](2026/11/2026-11-01-janusgraph-store-manager-features/daily-diff.md) |
| 2026-11-02 | 04 | [InMemoryKeyColumnValueStore — a skip-list of rows over one packed byte array per row](2026/11/2026-11-02-janusgraph-inmemory-slice-path/README.md) | JanusGraph | [digest (no edition available)](2026/11/2026-11-02-janusgraph-inmemory-slice-path/daily-diff.md) |
| 2026-11-03 | 05 | [OrderedKeyValueStoreAdapter — synthesizing a column dimension by concatenating the row key onto every column](2026/11/2026-11-03-janusgraph-okvs-adapter-berkeleyje/README.md) | JanusGraph | [digest (edition 2026-11-02)](2026/11/2026-11-03-janusgraph-okvs-adapter-berkeleyje/daily-diff.md) |
| 2026-11-04 | 06 | [The test harness — 222 inherited tests, one abstract hook, and four different ways a backend says "not me"](2026/11/2026-11-04-janusgraph-test-harness/README.md) | JanusGraph | [digest (edition 2026-11-03)](2026/11/2026-11-04-janusgraph-test-harness/daily-diff.md) |
| 2026-11-05 | 07 | [Backend and BackendTransaction — the stores that get opened and the wrappers around them](2026/11/2026-11-05-janusgraph-backend-store-wiring/README.md) | JanusGraph | [digest (edition 2026-11-04)](2026/11/2026-11-05-janusgraph-backend-store-wiring/daily-diff.md) |
| 2026-11-06 | 08 | [IDManager: the vertex id bit layout and the row key rotation](2026/11/2026-11-06-janusgraph-id-bit-layout/README.md) | JanusGraph | [digest (edition 2026-11-05)](2026/11/2026-11-06-janusgraph-id-bit-layout/daily-diff.md) |
| 2026-11-07 | 09 | [VertexIDAssigner and the ID authority — one claim per 10,000 vertices, and the four bits that discard fifteen sixteenths of the id space](2026/11/2026-11-07-janusgraph-id-authority-block-allocation/README.md) | JanusGraph | [digest (edition 2026-11-06)](2026/11/2026-11-07-janusgraph-id-authority-block-allocation/daily-diff.md) |
| 2026-11-08 | 10 | [EdgeSerializer.writeRelation — the column layout of an edge and a property](2026/11/2026-11-08-janusgraph-edge-serializer-column-layout/README.md) | JanusGraph | [digest (no 2026-11-07 or 2026-11-08 edition; one uncovered item from 2026-11-06)](2026/11/2026-11-08-janusgraph-edge-serializer-column-layout/daily-diff.md) |
| 2026-11-09 | 11 | [EdgeSerializer.parseRelation and RelationCache — reading the column backwards](2026/11/2026-11-09-janusgraph-parse-relation-relation-cache/README.md) | JanusGraph | [digest (edition 2026-11-08)](2026/11/2026-11-09-janusgraph-parse-relation-relation-cache/daily-diff.md) |
| 2026-11-10 | 12 | [StandardSerializer — the attribute bytes, and the one flag byte that keeps 0xff from meaning two things](2026/11/2026-11-10-janusgraph-standard-serializer-attribute-encodings/README.md) | JanusGraph | [digest (edition 2026-11-09)](2026/11/2026-11-10-janusgraph-standard-serializer-attribute-encodings/daily-diff.md) |
| 2026-11-11 | 13 | [System types and schema storage — the schema is a subgraph, and six property keys hold all of it](2026/11/2026-11-11-janusgraph-system-types-schema-storage/README.md) | JanusGraph | [digest (edition 2026-11-10)](2026/11/2026-11-11-janusgraph-system-types-schema-storage/daily-diff.md) |
| 2026-11-12 | 14 | [The open path — how a properties file, a row in system_properties, and five ConfigOption types become one Configuration](2026/11/2026-11-12-janusgraph-open-path-config-merge/README.md) | JanusGraph | [digest (edition 2026-11-11)](2026/11/2026-11-12-janusgraph-open-path-config-merge/daily-diff.md) |
| 2026-11-13 | 15 | [StandardJanusGraphTx — the write path, the two relation containers, and the vertex cache](2026/11/2026-11-13-janusgraph-tx-write-path-containers/README.md) | JanusGraph | [digest (edition 2026-11-12)](2026/11/2026-11-13-janusgraph-tx-write-path-containers/daily-diff.md) |
| 2026-11-14 | 16 | [StandardJanusGraph.commit and prepareCommit — deletes, additions, mutations, and the order they are emitted in](2026/11/2026-11-14-janusgraph-commit-prepare-commit-order/README.md) | JanusGraph | [digest (edition 2026-11-13)](2026/11/2026-11-14-janusgraph-commit-prepare-commit-order/daily-diff.md) |
| 2026-11-15 | 17 | [Composite indexes on write — the row key that cannot be scanned, and the column that is the uniqueness constraint](2026/11/2026-11-15-janusgraph-index-serializer-graphindex-writes/README.md) | JanusGraph | [digest (edition 2026-11-14)](2026/11/2026-11-15-janusgraph-index-serializer-graphindex-writes/daily-diff.md) |
| 2026-11-16 | 18 | [Locking — ExpectedValueCheckingStore and ConsistentKeyLocker](2026/11/2026-11-16-janusgraph-locking-consistent-key-locker/README.md) | JanusGraph | [digest (edition 2026-11-15)](2026/11/2026-11-16-janusgraph-locking-consistent-key-locker/daily-diff.md) |
| 2026-11-17 | 19 | [StandardVertex, CacheVertex, and the four cache tiers a read passes through](2026/11/2026-11-17-janusgraph-vertex-caches-lazy-adjacency/README.md) | JanusGraph | [digest (edition 2026-11-16)](2026/11/2026-11-17-janusgraph-vertex-caches-lazy-adjacency/daily-diff.md) |
| 2026-11-18 | 20 | [BasicVertexCentricQueryBuilder — v.edges(...) to SliceQuery, and how an index is chosen](2026/11/2026-11-18-janusgraph-vertex-centric-query-builder/README.md) | JanusGraph | [digest (edition 2026-11-17)](2026/11/2026-11-18-janusgraph-vertex-centric-query-builder/daily-diff.md) |
| 2026-11-19 | 21 | [GraphCentricQueryBuilder — index selection between composite, mixed, and full scan](2026/11/2026-11-19-janusgraph-graph-centric-query-builder/README.md) | JanusGraph | [digest (edition 2026-11-18)](2026/11/2026-11-19-janusgraph-graph-centric-query-builder/daily-diff.md) |
| 2026-11-20 | 22 | [QueryProcessor — the iterator stack, the doubling limit, and why the profile cannot see any of it](2026/11/2026-11-20-janusgraph-query-processor-iterator-stack/README.md) | JanusGraph | [digest (no edition; 2026-11-18 item)](2026/11/2026-11-20-janusgraph-query-processor-iterator-stack/daily-diff.md) |
| 2026-11-21 | 23 | [The strategy layer — twelve rewrites, one dependency graph, and a compile that happens before the profiler exists](2026/11/2026-11-21-janusgraph-optimizer-strategy-layer/README.md) | JanusGraph | [digest (edition 2026-11-19)](2026/11/2026-11-21-janusgraph-optimizer-strategy-layer/daily-diff.md) |
| 2026-11-22 | 24 | [JanusGraphStep and JanusGraphVertexStep — the fold is executed in one place, the batch is three queues, and the batch size is set twice](2026/11/2026-11-22-janusgraph-step-multiquery-batching/README.md) | JanusGraph | [digest (edition 2026-11-21)](2026/11/2026-11-22-janusgraph-step-multiquery-batching/daily-diff.md) |
| 2026-11-23 | 25 | [ManagementSystem and the index lifecycle — the state machine runs only when it must, and the transition that advances it runs on one JVM](2026/11/2026-11-23-janusgraph-management-index-lifecycle/README.md) | JanusGraph | [digest (edition 2026-11-22)](2026/11/2026-11-23-janusgraph-management-index-lifecycle/daily-diff.md) |
| 2026-11-24 | 26 | [Mixed indexes — the IndexProvider SPI, and the one write that had to become idempotent](2026/11/2026-11-24-janusgraph-index-provider-elasticsearch/README.md) | JanusGraph | [digest (no edition; 2026-11-20 item)](2026/11/2026-11-24-janusgraph-index-provider-elasticsearch/daily-diff.md) |
| 2026-11-25 | 27 | [The CQL backend — CQLKeyColumnValueStore against the in-memory store](2026/11/2026-11-25-janusgraph-cql-store-vs-inmemory/README.md) | JanusGraph | [digest (2026-11-24 edition)](2026/11/2026-11-25-janusgraph-cql-store-vs-inmemory/daily-diff.md) |
| 2026-11-26 | 28 | [The transaction log, and what repairs a stale mixed index](2026/11/2026-11-26-janusgraph-tx-log-stale-index-repair/README.md) | JanusGraph | [digest (2026-11-25 edition)](2026/11/2026-11-26-janusgraph-tx-log-stale-index-repair/daily-diff.md) |
| 2026-11-27 | — | [JanusGraph Capstone — A Property Graph Folded Onto Sorted Rows, and the One Guarantee It Borrows](2026/11/2026-11-27-janusgraph-capstone/README.md) | JanusGraph · capstone | [digest (2026-11-26 edition)](2026/11/2026-11-27-janusgraph-capstone/daily-diff.md) |
| 2026-11-28 | 11 | [The heavyweight lock manager — `LOCKTAG`, 16 partitions, 16 fast-path slots, and a detector that charges one second](2026/11/2026-11-28-postgres-heavyweight-lock-manager/README.md) | PostgreSQL | [digest (2026-11-23 edition, fallback pool)](2026/11/2026-11-28-postgres-heavyweight-lock-manager/daily-diff.md) |
| 2026-11-29 | 12 | [Tuple locks: four strengths in two infomask bits, and the two-level LockTuple protocol](2026/11/2026-11-29-postgres-tuple-locks-locktuple-protocol/README.md) | PostgreSQL | [digest (2026-11-27 edition)](2026/11/2026-11-29-postgres-tuple-locks-locktuple-protocol/daily-diff.md) |
| 2026-11-30 | 13 | [Transaction identifiers: xid assignment, `pg_xact`, and the two status bits per transaction](2026/11/2026-11-30-postgres-xid-assignment-pg-xact/README.md) | PostgreSQL | [digest (2026-11-29 edition)](2026/11/2026-11-30-postgres-xid-assignment-pg-xact/daily-diff.md) |
| 2026-12-01 | 14 | [Snapshots: `SnapshotData`'s `xmin`/`xmax`/`xip`, and `HeapTupleSatisfiesMVCC`'s decision order](2026/12/2026-12-01-postgres-snapshots-mvcc-visibility/README.md) | PostgreSQL | [digest (2026-11-28 edition)](2026/12/2026-12-01-postgres-snapshots-mvcc-visibility/daily-diff.md) |
| 2026-12-02 | 15 | [Hint bits: why the first read after a commit writes, and what that costs](2026/12/2026-12-02-postgres-hint-bits/README.md) | PostgreSQL | [digest (2026-12-01 edition)](2026/12/2026-12-02-postgres-hint-bits/daily-diff.md) |
| 2026-12-03 | 16 | [Subtransactions: `pg_subtrans`, the subxid cache, and combo CIDs](2026/12/2026-12-03-postgres-subtransactions-subxid-cache-combocid/README.md) | PostgreSQL | [digest (2026-12-02 edition)](2026/12/2026-12-03-postgres-subtransactions-subxid-cache-combocid/daily-diff.md) |
| 2026-12-04 | 17 | [MultiXacts: `pg_multixact`'s offsets and members, member flags, and multixact freezing](2026/12/2026-12-04-postgres-multixacts-members-freezing/README.md) | PostgreSQL | [digest (none published at fire time)](2026/12/2026-12-04-postgres-multixacts-members-freezing/daily-diff.md) |
| 2026-12-05 | 18 | [Freezing and wraparound: `relfrozenxid`, `datfrozenxid`, and the anti-wraparound VACUUM](2026/12/2026-12-05-postgres-freezing-wraparound/README.md) | PostgreSQL | [digest (2026-12-04 edition)](2026/12/2026-12-05-postgres-freezing-wraparound/daily-diff.md) |
| 2026-12-06 | 19 | [VACUUM: the two heap passes, the dead-TID store, and index bulk deletion](2026/12/2026-12-06-postgres-vacuum-two-passes/README.md) | PostgreSQL | [digest (2026-12-03 edition)](2026/12/2026-12-06-postgres-vacuum-two-passes/daily-diff.md) |
| 2026-12-07 | 20 | [Serializable Snapshot Isolation: SIREAD locks, the dangerous-structure test, and false positives](2026/12/2026-12-07-postgres-ssi-dangerous-structure/README.md) | PostgreSQL | [digest (2026-12-05 edition)](2026/12/2026-12-07-postgres-ssi-dangerous-structure/daily-diff.md) |
| 2026-12-08 | 21 | [The WAL record: `XLogRecord`, block references, and the resource manager table](2026/12/2026-12-08-postgres-wal-record/README.md) | PostgreSQL | [digest (2026-12-06 edition)](2026/12/2026-12-08-postgres-wal-record/daily-diff.md) |
| 2026-12-09 | 22 | [`XLogInsert`: the construction working area, the full-page-image decision, and the eight insertion locks](2026/12/2026-12-09-postgres-xloginsert/README.md) | PostgreSQL | [digest (2026-12-07 edition)](2026/12/2026-12-09-postgres-xloginsert/daily-diff.md) |
| 2026-12-10 | 23 | [Commit: `XLogFlush`, `synchronous_commit` levels, and group commit](2026/12/2026-12-10-postgres-commit-xlogflush-group-commit/README.md) | PostgreSQL | [digest (2026-12-08 edition)](2026/12/2026-12-10-postgres-commit-xlogflush-group-commit/daily-diff.md) |
| 2026-12-11 | 24 | [Checkpoints: the checkpointer's spread writes and the REDO pointer](2026/12/2026-12-11-postgres-checkpoints-redo-spread-writes/README.md) | PostgreSQL | [digest (2026-12-09 + 2026-12-10 editions)](2026/12/2026-12-11-postgres-checkpoints-redo-spread-writes/daily-diff.md) |
| 2026-12-12 | 25 | [Crash recovery, the redo loop, and the per-page LSN comparison](2026/12/2026-12-12-postgres-crash-recovery-redo-loop-page-lsn/README.md) | PostgreSQL | [digest (2026-12-11 edition)](2026/12/2026-12-12-postgres-crash-recovery-redo-loop-page-lsn/daily-diff.md) |
| 2026-12-13 | 26 | [Streaming replication: walsender, walreceiver, and physical replication slots](2026/12/2026-12-13-postgres-streaming-replication-walsender-walreceiver-slots/README.md) | PostgreSQL | [digest (no 2026-12-12 or 2026-12-13 edition; deep dive on an unspent 2026-12-09 item)](2026/12/2026-12-13-postgres-streaming-replication-walsender-walreceiver-slots/daily-diff.md) |
| 2026-12-14 | 27 | [Logical decoding: the reorder buffer and the output plugin callbacks](2026/12/2026-12-14-postgres-logical-decoding-reorder-buffer/README.md) | PostgreSQL | [digest (2026-12-12 + 2026-12-13 editions)](2026/12/2026-12-14-postgres-logical-decoding-reorder-buffer/daily-diff.md) |
