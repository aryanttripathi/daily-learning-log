# PostgreSQL Track — Run Playbook

Operational knowledge for running a lesson of the **PostgreSQL Internals** track in this container:
the pre-installed cluster, how source provenance is proved, how to recover a file too large for one
tool call, how `WebFetch` behaves, the Mermaid rules that have been verified, and the cumulative
list of measurement traps.

**Created 2026-12-06 by the lesson 19 run**, lifted verbatim out of `TRACK.md`'s "Notes For The Next
Run" section, which had reached 214 lines because it was carrying all of this. None of it is
syllabus state. [`TRACK.md`](../TRACK.md) keeps what the next lesson needs to know about the
*subject*; this file keeps what it needs to know about the *machine*.

**Contract for every run:** read this file before the first measurement, and **update it in the same
push** when you learn something new about the container, the tools, or a trap. A trap that bites
twice is a bug in this file. Numbering is append-only — never renumber a trap, because the AS TAUGHT
notes and the archived blobs cite them by number.

**THE postgresql-16 CLUSTER IS PRE-INSTALLED IN THIS CONTAINER AND IS THE BIGGEST TIME SAVER
AVAILABLE.** Confirmed again 2026-12-06 (eleventh run in a row): `pg_lsclusters` showed `16 main`
present and **down**, `pg_ctlcluster 16 main start` (as ROOT) brought it up in under two seconds,
`psql -V` reported exactly `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)` — the source pin's build. CHECK
`pg_lsclusters` FIRST, ALWAYS. `apt-get source postgresql-16` is still needed separately for the
source tree (33 MB, ~3 s) and still needs deb-src enabled first. **The `postgres` user cannot read
the scratchpad directory**, so write every harness script to `/var/tmp/pglab` (`chmod 777`).

**Source provenance: the blob-SHA method is proven ten runs deep.** Compute
`sha1("blob <len>NUL" + bytes)` locally and compare against upstream's, read out of
`mcp__github__get_file_contents` DIRECTORY listings with `fields:["name","sha","html_url"]` — no
upstream file content enters the context, **and `html_url` on a listing taken with `sha=<commit>`
hands you the exact permalink to cite, which satisfies the "seen this run" source rule for free.**
Lesson 19 verified NINE files across FIVE listings, all first try. **Request `html_url` unless the
directory is huge**: `src/include/access` is ~90 entries, so lesson 19 took that one with
`name`+`sha` only and said so in the Sources table rather than inventing a URL.

**THE BIG-FILE RECOVERY PATH.** `get_file_contents` on anything over ~55 KB overflows the token
limit and saves the raw JSON locally. Recover with `json.load(f)`, take **element 0 ONLY**, strip
the leading `[Resource from github at ...] ` prefix with one regex, then
`open(f,'w',newline='').write(t)` and hash. **Joining both elements doubles the file.** Lesson 19
got `ea19a226` / 68,296 bytes on TRACK.md and `343a49d5` / 39,822 on TRACK-ARCHIVE.md, both exactly
the repo blobs. `TRACK.md`, the root `README.md` and `TRACK-ARCHIVE.md` all need this path.

**Entry size: LESSON 19 CAME IN AT 60.5 KB, WITH A 13.8 KB DIGEST, AND BOTH OVERRAN.** Against 52.7
(18), 54.7 (17), 54.9 (16), 48.7 (15). Four sections and four Hands-On were decided before writing
and were NOT enough, because **seven experiments were** — each measurement costs 1.5-2 KB of table
and commentary. **The honest rule: four sections AND at most five experiments for a 50-54 KB entry.
Six or more experiments means cutting a section.** The digest overran because the 2026-12-03 edition
had 58 stories; 9-10 KB is still the target and grouping the link dump by theme is what gets there.
**The real constraint on a run is output**: every file pushed must be emitted in full as a tool
argument, so edit large pre-existing files **in place on local disk with small scripted
replacements** — the root `README.md` index is one row per line, **edit the row, do not rebuild the
table.** Lessons 11-19 all did this and it works.

**THERE IS A `WebFetch` TOOL HERE — DO NOT SPAWN SUB-AGENTS FOR FETCHING.** Confirmed again
2026-12-06: `ToolSearch select:WebFetch,WebSearch` loaded it directly. **It paginates** (`characters
N to 100000` plus an `offset`; pagination recovers the tail but NOT the middle). **One page per host
per turn** or one of them gets `RATE_LIMIT_EXCEEDED`; pair fetches across different hosts.
**NEW 2026-12-06: WebFetch can serve a STORED COPY and says so** — the archive fetch came back
`retrieved_at: 2026-12-05 03:44 UTC`, a day stale, which is exactly why it did not list the
2026-12-05 edition. **Treat a `retrieved_at` older than today as evidence of nothing**; probe the
dated URL directly before concluding an edition does not exist.

**A thin page is as dead an end as a JS-only one — pick a different deep-dive item.** Six failure
modes on record: a client-rendered page (11-28), a paywalled DOI (same), a content-free product
announcement (12-02), a post whose headline misattributes its own result (12-04), a second page of
the same host refused by the rate limiter (12-05), and a stale stored copy mistaken for live
(12-06). The rule that keeps working: **quote the post's own disclosing sentence and let it do the
work.** When a vendor post's numbers are the point, **say plainly that they are the vendor's own
benchmark and name the specific reason each multiplier is soft** — lesson 19's digest did that for
ParadeDB and it is the strongest paragraph in it. **And when the deep-dive item rhymes with the
day's lesson, close with that pairing**: 12-06 paired ParadeDB's one-index-for-text-and-vectors with
the lesson's per-index VACUUM cost, and that is the most useful part of the digest.

**Mermaid.** Render every diagram with `mmdc` before pushing, then inspect the SVG: grep for a
literal backslash-n (must be zero) and read the node labels back out. **Label extraction needs
inner-tag stripping** — `class="nodeLabel"[^>]*>(.*?)</(?:span|p)>` with `re.S`, then replace inner
tags with `|` and `html.unescape`. All three of 2026-12-06's diagrams passed first time. **NOTE: a
successful `mmdc` run followed by `grep -c` returning 0 exits NONZERO and looks like a failure —
check the SVG exists and is >5 KB before believing an error.** Rules: quote every node label
containing parentheses, commas, `->`, `|`, `|=` or angle brackets; **never numeric HTML entities
such as `&#40;`** (they render as literal `&(`); named entities `&lt;` `&gt;` `&amp;` `&mdash;`
`&rarr;` `&minus;` `&times;` `&middot;` all work (verified 12-06); never escape a quote inside a
label, drop the inner quotes; a semicolon in a `sequenceDiagram` message is a statement separator,
use a comma; `<br/>` works in edge and node labels; `direction TB` inside a `subgraph` works.
**NEW AND IT COSTS A RE-RENDER IF MISSED: a node belongs to whichever subgraph it FIRST APPEARS in,
so declare every subgraph and its nodes before writing any inter-subgraph edge** — a forward
reference in an edge silently hoists the node out of its subgraph. Lesson 19 wrote all three
diagrams that way and all three were right first time.

**MEASURING: THE TRAPS, CUMULATIVE.** (1) In a multi-session `psql` harness the end-of-result marker
MUST be `\echo <marker>`, never `select '<marker>'` — a SELECT marker deadlocks the first time any
statement errors inside a transaction block. **(1b) DO NOT BUILD A FIFO HARNESS AT ALL.** Put each
holding session's script in a file ending `select pg_sleep(N); rollback;`, run it with
`psql -f ... &`, `sleep` past the stagger, then run the measuring session in the foreground and
`wait`; give holder *i* a leading `select pg_sleep((i-1)*0.5)` for a deterministic lock order
(proven to TWENTY holders). (2) A killed harness leaves `psql` children holding open transactions and
the next run's `DROP TABLE` blocks forever on AccessExclusiveLock; always start with
`pkill -f "psql -At"` plus `select pg_terminate_backend(pid) from pg_stat_activity where
backend_type='client backend' and pid <> pg_backend_pid()`. (3) `pg_stat_*` deltas around a single
statement read as ZERO unless you wait — `pgstat_report_stat` bails out below `PGSTAT_MIN_INTERVAL`
= 1000 ms (pgstat.c:121); use `sleep ~2` + `stats_fetch_consistency = none`. **(3b) a backend INSIDE
a transaction never idles long enough to flush its pending stats**, so run each configuration as its
own transaction and read the counter after COMMIT. **(3c) NEW 2026-12-06: VACUUM's own index reads do
NOT show up in `pg_statio_all_indexes` on any usable timescale — read `buffer usage` out of
`VACUUM VERBOSE` instead, which is exact and needs no flush.** (4) Read
`pg_stat_activity.backend_xmin`/`backend_xid` for a session FROM A DIFFERENT SESSION. (5) Prefer
`EXPLAIN (ANALYZE, BUFFERS)` where it will do — **but NOT for SLRU work: `pgBufferUsage` does not
cover SLRU at all**, and not for VACUUM, which EXPLAIN cannot take. (6) `dirtied` in
`EXPLAIN (BUFFERS)` UNDERCOUNTS hint-bit activity; read the bytes, not the counter.
(7) `pg_walinspect` needs a FLUSHED LSN range and a FRESH table per measurement. **The cheapest
flush is `insert into <dummy> values(1); checkpoint;` after the statement you measured**; without it
`pg_get_wal_records_info` fails with `could not find a valid record after <lsn>`. **(7b) NEW: to get
FPI-FREE records, `CHECKPOINT` BEFORE the DML that dirties the page** — the DML then carries the FPI
and the VACUUM records come out clean. Reverse the order and every record is 4-8 KB. (8)
`latestCompletedXid` will eat your experiment: anything depending on a reader examining another
backend's in-progress xid needs an unrelated third-session commit ("the bump"). (9) To read an
uncommitted xid from ANOTHER session use `pageinspect`. (10) A row's `xmin` system column IS the
subxid that inserted it. (11) `pg_visible_in_snapshot` IS WRONG FOR SUBXIDS BY DESIGN
(`xid8funcs.c` L60-L75); use `pg_xact_status`. (12) `mxid_age(0)` returns `INT_MAX`, not an error
(`xid.c` L124-L125). (13) `EXECUTE 'savepoint s1'` inside PL/pgSQL fails — generate the SAVEPOINT
statements into a `.sql` file with a shell loop. (14) Re-locking a row at an EQUAL-OR-WEAKER
strength from a sibling subtransaction creates NO multixact and consumes NO xid (heapam.c
L4466-L4530); every lock must be a genuine UPGRADE. (15) `count(distinct t_xmax)` fails with `could
not identify an ordering operator for type xid`; cast to text. (16)
`pg_control_checkpoint().next_xid` is the value from the LAST CHECKPOINT, not the live counter; use
`pg_snapshot_xmax(pg_current_snapshot())`. (17) `oldest_xid` from `pg_control_checkpoint()` is of
type `xid`, which has no `+ integer` operator — cast `::text::bigint`. (18) Once
`autovacuum_freeze_max_age` is low, anti-wraparound workers re-vacuum your experiment tables behind
you, `autovacuum_enabled=off` notwithstanding; read the numbers DURING the run. **(19) NEW
2026-12-06: a VACUUM of a small table finishes faster than you can poll `pg_stat_progress_vacuum`.
`SET vacuum_cost_delay=100; SET vacuum_cost_limit=1` makes it ~100 ms per page, which is slow enough
to sample from a second session and is PGC_USERSET.** **(20) NEW: to put a dead tuple on an exact
set of pages, delete by ctid — `where ctid in (select ('('||b||',1)')::tid from
generate_series(0,k-1) b)`; for a tail range, `where (ctid::text::point)[0] >= N`. Both are exact
and neither needs an extra column.**
