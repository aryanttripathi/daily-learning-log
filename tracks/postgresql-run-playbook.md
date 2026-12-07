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
AVAILABLE.** Confirmed again 2026-12-07 (twelfth run in a row): `pg_lsclusters` showed `16 main`
present and **down**, `pg_ctlcluster 16 main start` (as ROOT) brought it up in under two seconds,
`psql -V` reported exactly `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)` — the source pin's build. CHECK
`pg_lsclusters` FIRST, ALWAYS. `apt-get source postgresql-16` is still needed separately for the
source tree (33 MB, ~3 s) and still needs deb-src enabled first. **The `postgres` user cannot read
the scratchpad directory**, so write every harness script to `/var/tmp/pglab` (`chmod 777`).

**THE deb-src STEP, STILL EXACTLY LINES 32 AND 40.** Confirmed again 2026-12-07. The usual
`sed 's/^Types: deb$/Types: deb deb-src/'` guarded by `grep -q deb-src` DOES NOTHING, because the
stanza comment in `/etc/apt/sources.list.d/ubuntu.sources` contains the string "deb-src" and the
guard passes. Edit lines **32** and **40** by number: `sed -i '32s/^Types: deb$/Types: deb deb-src/'`
and the same for 40.

**Source provenance: the blob-SHA method is proven eleven runs deep.** Compute
`sha1("blob <len>NUL" + bytes)` locally and compare against upstream's, read out of
`mcp__github__get_file_contents` DIRECTORY listings with `fields:["name","sha","html_url"]` — no
upstream file content enters the context, **and `html_url` on a listing taken with `sha=<commit>`
hands you the exact permalink to cite, which satisfies the "seen this run" source rule for free.**
Lesson 20 verified ELEVEN files across FOUR listings, all first try. **Request `html_url` unless the
directory is huge**: `src/include/access` is ~90 entries, so lesson 19 took that one with
`name`+`sha` only and said so in the Sources table rather than inventing a URL. `src/include/storage`
is 58 entries and takes `html_url` fine — but ask for it in the FIRST call, because a listing taken
with `name`+`sha` only has to be re-requested to get the permalinks, which lesson 20 paid for.

**FILES DEBIAN PATCHES — THE LIST IS NOW TWO AND YOU MUST CHECK, NOT ASSUME.** Always compare every
file you intend to cite, including headers and GUC tables.
- `src/backend/storage/buffer/bufmgr.c`: local `3a8e7f56` / 168,391 bytes vs upstream `9c8ff00f` /
  168,389. Line numbers are argued from its single hunk `@@ -4923,8 +4923,8 @@` being line-count
  preserving and 166 lines past `MarkBufferDirtyHint`.
- **`src/backend/utils/misc/guc_tables.c` — NEW 2026-12-07:** local `2f6ac1f2` / 132,434 bytes vs
  upstream `5b047b2def7d225b06c4f5abb30209a134521b3e`. `50-per-version-dirs.patch` touches it. So
  **never cite an upstream permalink with line numbers for a GUC definition.** Cite the local tree
  and say so — and better, confirm the default *values* from the running server with
  `select name, setting, source from pg_settings where name like '...'`, where `source = 'default'`
  is stronger evidence than the C anyway.
As of 2026-12-07 there are STILL **14 patches** in `debian/patches/series`, unchanged since
2026-11-28, touching 23 files. Extract the series file list with `^\+\+\+ ` and strip ANY
single-letter prefix — `^+++ b/` silently misses `pgstat-report-conflicts-immediately.patch`, which
uses `i/` and `w/` prefixes. **THE PART V BOUNDARY RE-VERIFICATION IS DUE AT LESSON 21 AND IS STILL
OUTSTANDING.** TRUST BLOB SHAs, NOT REMEMBERED LINE COUNTS.

**THE BIG-FILE RECOVERY PATH — AND THE DOUBLING TRAP BIT AGAIN ON 2026-12-07.**
`get_file_contents` on anything over ~55 KB overflows the token limit and saves the raw JSON
locally. Recover with `json.load(f)`, take **element 0 ONLY**, strip the leading
`[Resource from github at ...] ` prefix with one regex, then `open(f,'w',newline='').write(t)` and
hash. **`''.join(x['text'] for x in d)` DOUBLES THE FILE and the result still looks plausible** —
lesson 20 got 99,264 bytes for a 49,238-byte `TRACK.md`, noticed only because the blob SHA did not
match, and had to redo it. **ALWAYS HASH AND COMPARE AGAINST THE BLOB SHA FROM THE DIRECTORY
LISTING BEFORE EDITING.** `TRACK.md`, the root `README.md` and `TRACK-ARCHIVE.md` all need this
path; on 2026-12-07 they came back as `3d942371` / 49,238, `12b1b731` / 82,407 and `b320c211` /
41,286, all exactly the repo blobs once element 0 was taken alone.

**Entry size: LESSON 20 CAME IN AT 62 KB AND A 15 KB DIGEST. BOTH OVERRAN, AGAIN, AND THE CAUSE IS
NOW IDENTIFIED.** Against 60.5 (19), 52.7 (18), 54.7 (17), 54.9 (16), 48.7 (15). Lesson 20 held to
four sections and five experiments — the rule lesson 19 wrote — **and still overran, because the
overrun was not in the experiments. It was in the Sources table's "what was read" column**, which
listed every line range per file and ran to 4 KB on its own, plus a tenth of the entry in reason-code
and flag tables. **The rule for the next run: four sections, at most five experiments, AND the
Sources "what was read" column gets ONE clause per file, not a line-range inventory.** The digest
overran because the edition had 43 stories; 9-10 KB is still the target and the thing that gets
there is grouping the link dump by theme AND compressing each "also in the edition" entry to a
topic phrase rather than its full headline. **The real constraint on a run is output**: every file
pushed must be emitted in full as a tool argument, so edit large pre-existing files **in place on
local disk with small scripted replacements** — the root `README.md` index is one row per line,
**edit the row, do not rebuild the table.** Lessons 11-20 all did this and it works. Use
`assert t.count(old)==1` on every replacement; it has caught a bad anchor more than once.

**THERE IS A `WebFetch` TOOL HERE — DO NOT SPAWN SUB-AGENTS FOR FETCHING.** Confirmed again
2026-12-07: `ToolSearch select:WebFetch,WebSearch` loaded it directly. **It paginates** (`characters
N to 100000` plus an `offset`; pagination recovers the tail but NOT the middle). **One page per host
per turn** or one of them gets `RATE_LIMIT_EXCEEDED`; pair fetches across different hosts — lesson
20 ran four fetches across four hosts in two turns with no rate limiting. **WebFetch can serve a
STORED COPY and says so** in a trailing note. **Treat a `retrieved_at` older than today as evidence
of nothing**; probe the dated URL directly before concluding an edition does not exist. On
2026-12-07 every one of the four fetches was a stored copy, 12 to 21 hours old, and all four were
still usable — a stored copy is a problem for *existence* questions only.

**A thin page is as dead an end as a JS-only one — pick a different deep-dive item.** Six failure
modes on record: a client-rendered page (11-28), a paywalled DOI (same), a content-free product
announcement (12-02), a post whose headline misattributes its own result (12-04), a second page of
the same host refused by the rate limiter (12-05), and a stale stored copy mistaken for live
(12-06). The rule that keeps working: **quote the post's own disclosing sentence and let it do the
work.** When a vendor post's numbers are the point, **say plainly that they are the vendor's own
benchmark and name the specific reason each multiplier is soft** — and when the post is a
*competitor's teardown* of the thing it benchmarks (12-07, LadybugDB on DuckPGQ), take the mechanism
and the bug class, discount every multiplier, and look for the aggregate the post buried: a 1.65×
geometric mean sat on top of a 79.24 ms vs 84.35 ms total. **And when the deep-dive item rhymes with
the day's lesson, close with that pairing**: 12-07 paired a sound-but-incomplete runtime test (SSI)
with a conservative design-time model, and the pairing is where the digest earns its place.

**Mermaid.** Render every diagram with `mmdc` before pushing, then inspect the SVG: grep for a
literal backslash-n (must be zero) and read the node labels back out. **Label extraction needs
inner-tag stripping** — `class="nodeLabel"[^>]*>(.*?)</(?:span|p)>` with `re.S`, then replace inner
tags with `|` and `html.unescape`. All three of 2026-12-07's diagrams passed first time, as did all
three of 2026-12-06's. **NOTE: a successful `mmdc` run followed by `grep -c` returning 0 exits
NONZERO and looks like a failure — check the SVG exists and is >5 KB before believing an error.**
Rules: quote every node label containing parentheses, commas, `->`, `|`, `|=` or angle brackets;
**never numeric HTML entities such as `&#40;`** (they render as literal `&(`); named entities
`&lt;` `&gt;` `&amp;` `&mdash;` `&rarr;` `&minus;` `&times;` `&middot;` all work; never escape a
quote inside a label, drop the inner quotes; a semicolon in a `sequenceDiagram` message is a
statement separator, use a comma; `<br/>` works in edge and node labels; `direction TB` inside a
`subgraph` works. **A node belongs to whichever subgraph it FIRST APPEARS in, so declare every
subgraph and its nodes before writing any inter-subgraph edge** — a forward reference in an edge
silently hoists the node out of its subgraph. A `{"..."}` decision node and a `-- "label" -->` edge
both work inside a subgraph (verified 12-07).

**MEASURING: THE TRAPS, CUMULATIVE.** (1) In a multi-session `psql` harness the end-of-result marker
MUST be `\echo <marker>`, never `select '<marker>'` — a SELECT marker deadlocks the first time any
statement errors inside a transaction block. **(1b) DO NOT BUILD A FIFO HARNESS AT ALL.** Put each
holding session's script in a file ending `select pg_sleep(N); rollback;`, run it with
`psql -f ... &`, `sleep` past the stagger, then run the measuring session in the foreground and
`wait`; give holder *i* a leading `select pg_sleep((i-1)*0.5)` for a deterministic lock order
(proven to TWENTY holders). **(1c) NEW 2026-12-07: for a THREE-session interleaving where the
ORDER of statements is the experiment, give every session an absolute timeline instead of a
stagger** — each script is a sequence of `pg_sleep(d)` gaps chosen so that statement *k* of session
*j* lands at a known wall-clock offset, all three launched with `&` in one loop, then `wait`. Keep
the gaps at 0.5 s or more; three sessions at 0.5 s granularity reproduced the same interleaving on
every run of lesson 20's E3 and E4. (2) A killed harness leaves `psql` children holding open
transactions and the next run's `DROP TABLE` blocks forever on AccessExclusiveLock; always start with
`pkill -f "psql -At"` plus `select pg_terminate_backend(pid) from pg_stat_activity where
backend_type='client backend' and pid <> pg_backend_pid()`. (3) `pg_stat_*` deltas around a single
statement read as ZERO unless you wait — `pgstat_report_stat` bails out below `PGSTAT_MIN_INTERVAL`
= 1000 ms (pgstat.c:121); use `sleep ~2` + `stats_fetch_consistency = none`. **(3b) a backend INSIDE
a transaction never idles long enough to flush its pending stats**, so run each configuration as its
own transaction and read the counter after COMMIT. **(3c) VACUUM's own index reads do NOT show up in
`pg_statio_all_indexes` on any usable timescale — read `buffer usage` out of `VACUUM VERBOSE`
instead, which is exact and needs no flush.** (4) Read
`pg_stat_activity.backend_xmin`/`backend_xid` for a session FROM A DIFFERENT SESSION. (5) Prefer
`EXPLAIN (ANALYZE, BUFFERS)` where it will do — **but NOT for SLRU work: `pgBufferUsage` does not
cover SLRU at all**, and not for VACUUM, which EXPLAIN cannot take. (6) `dirtied` in
`EXPLAIN (BUFFERS)` UNDERCOUNTS hint-bit activity; read the bytes, not the counter.
(7) `pg_walinspect` needs a FLUSHED LSN range and a FRESH table per measurement. **The cheapest
flush is `insert into <dummy> values(1); checkpoint;` after the statement you measured**; without it
`pg_get_wal_records_info` fails with `could not find a valid record after <lsn>`. **(7b) to get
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
you, `autovacuum_enabled=off` notwithstanding; read the numbers DURING the run. (19) A VACUUM of a
small table finishes faster than you can poll `pg_stat_progress_vacuum`.
`SET vacuum_cost_delay=100; SET vacuum_cost_limit=1` makes it ~100 ms per page, which is slow enough
to sample from a second session and is PGC_USERSET. (20) To put a dead tuple on an exact set of
pages, delete by ctid — `where ctid in (select ('('||b||',1)')::tid from generate_series(0,k-1) b)`;
for a tail range, `where (ctid::text::point)[0] >= N`. Both are exact and neither needs an extra
column. **(21) NEW 2026-12-07: `ALTER SYSTEM` CANNOT RUN IN A TRANSACTION BLOCK, AND
`psql -c 'a; b; c'` WRAPS MULTIPLE STATEMENTS IN ONE** — so `psql -At -c "alter system set x=1;
select pg_reload_conf();"` fails with `ALTER SYSTEM cannot run inside a transaction block` and the
run silently continues on the OLD value. Use a SEPARATE `-c` per statement (`psql -c 'alter system
set a=1' -c 'alter system set b=2'` is fine — repeated `-c` flags are separate transactions) and
then **verify with `show`, not with hope**. `max_pred_locks_per_relation` and
`max_pred_locks_per_page` are PGC_SIGHUP so `pg_reload_conf()` is enough; always
`alter system reset` them at the end of the run and re-check `pg_settings.source = 'default'`.
**(22) NEW: to see what predicate locks a transaction holds, you need a THIRD session** — a
holder parked in `select pg_sleep(N)` inside its transaction, and an observer reading
`pg_locks where mode='SIReadLock'`. Join to `pg_stat_activity` and count PER PID, because a global
`count(*)` silently includes the writer session's own locks; and sample while the holder is
demonstrably still inside its transaction, since `pg_locks` goes empty the instant it commits.
`pg_safe_snapshot_blocking_pids(pid)` is the only SSI wait that names its blocker.
