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

**THE SOURCE PACKAGE MOVED ON 2026-12-08 — READ THIS BEFORE `apt-get source`.** The archive now
offers **only 16.16-0ubuntu0.24.04.1**; `apt-get source postgresql-16=16.15-0ubuntu0.24.04.1` fails
with `E: Can not find version`, and `apt-cache policy postgresql-16` shows `Installed: 16.15` /
`Candidate: 16.16`. **The cluster binary and the source tree are now different minor releases, and
they will drift further.** Check `apt-cache policy` and `psql -V` every run and state the pair in the
entry. **The fix that makes citations honest: blob-compare every cited file against BOTH upstream
tags** (`refs/tags/REL_16_15` and `refs/tags/REL_16_16`) from one directory listing each — a file
whose blob is equal at both tags has line numbers valid for the running binary, and one that differs
must be flagged. Lesson 21 did this for nine files: eight equal, `xlogreader.c` not, and
`mcp__github__list_commits` with `path=<the file>` and `sha=REL_16_16` named the two backpatched
commits responsible in one cheap call. **Use `list_commits` on a path rather than trying to diff two
large files** — it is the cheapest way to learn WHAT changed between tags.

**THE postgresql-16 CLUSTER IS PRE-INSTALLED IN THIS CONTAINER AND IS THE BIGGEST TIME SAVER
AVAILABLE.** Confirmed again 2026-12-08 (thirteenth run in a row), still the 16.15 build:
`pg_lsclusters` showed `16 main` present and **down**, `pg_ctlcluster 16 main start` (as ROOT)
brought it up in under two seconds, `psql -V` reported exactly
`16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`. CHECK `pg_lsclusters` FIRST, ALWAYS. `apt-get source
postgresql-16` is still needed separately for the source tree (33 MB, ~3 s) and still needs deb-src
enabled first. **The `postgres` user cannot read the scratchpad directory**, so write every harness
script to `/var/tmp/pglab` (`chmod 777`).

**THE deb-src STEP, STILL EXACTLY LINES 32 AND 40.** Confirmed again 2026-12-08. The usual
`sed 's/^Types: deb$/Types: deb deb-src/'` guarded by `grep -q deb-src` DOES NOTHING, because the
stanza comment in `/etc/apt/sources.list.d/ubuntu.sources` contains the string "deb-src" and the
guard passes. Edit lines **32** and **40** by number: `sed -i '32s/^Types: deb$/Types: deb deb-src/'`
and the same for 40.

**Source provenance: the blob-SHA method is proven twelve runs deep.** Compute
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
As of 2026-12-08 there are STILL **14 patches** in `debian/patches/series`, unchanged since
2026-11-28, touching 23 files. Extract the series file list with `^\+\+\+ ` and strip ANY
single-letter prefix — `^+++ b/` silently misses `pgstat-report-conflicts-immediately.patch`, which
uses `i/` and `w/` prefixes. Note the extraction yields **24 path lines for 23 real files**: the
`pg_service.conf` patch carries a legacy `postgresql-9.2-9.2~beta1/` prefix that no single-letter
strip removes, so do not read 24 as a change. **THE PART V BOUNDARY RE-VERIFICATION IS DONE —
lesson 21 closed it on 2026-12-08 and none of the 23 touched its files. THE NEXT ONE IS DUE AT
PART VI, LESSON 28.** TRUST BLOB SHAs, NOT REMEMBERED LINE COUNTS.

**THE PREFIX TRAP BIT ON 2026-12-08 — AND THERE IS NOW A RECOVERY PATH FOR A FILE YOU CANNOT
RE-FETCH.** Two additions to the paragraph below, both from lesson 21. (a) **Stripping the
`[Resource from github at ...] ` prefix is not optional and is easy to forget**: lesson 21's first
`TRACK.md` recovery was exactly **130 bytes too long** for that reason, blob `e553d66e` / 46,911
against the repo's `44b2c014` / 46,781. The SHA comparison caught it, as it is designed to. Do the
regex and re-hash, every time. (b) **When a file came back INLINE (under ~55 KB) and you need it on
disk**, do not retype it: `get_file_contents` embeds the full text as a `resource` object in the
session transcript at
`/root/.claude/projects/-home-claude/<session>.jsonl`. Walk the JSON for a `resource` whose `uri`
contains the path and write `resource['text']` out verbatim — lesson 21 recovered the 16,205-byte
playbook this way and it hashed to `c404ff20` exactly. This is the cheap path for the playbook
itself, which is always inline and always needs editing.

**THE BIG-FILE RECOVERY PATH — AND THE DOUBLING TRAP BIT AGAIN ON 2026-12-07.**
`get_file_contents` on anything over ~55 KB overflows the token limit and saves the raw JSON
locally. Recover with `json.load(f)`, take **element 0 ONLY**, strip the leading
`[Resource from github at ...] ` prefix with one regex, then `open(f,'w',newline='').write(t)` and
hash. **`''.join(x['text'] for x in d)` DOUBLES THE FILE and the result still looks plausible** —
lesson 20 got 99,264 bytes for a 49,238-byte `TRACK.md`, noticed only because the blob SHA did not
match, and had to redo it. **ALWAYS HASH AND COMPARE AGAINST THE BLOB SHA FROM THE DIRECTORY
LISTING BEFORE EDITING.** `TRACK.md`, the root `README.md` and `TRACK-ARCHIVE.md` all need this
path; on 2026-12-08 they came back as `44b2c014` / 46,781, `aa23e472` / 59,834 and `854df60f` /
45,374, all exactly the repo blobs once element 0 was taken alone and the prefix stripped.

**Entry size: LESSON 21 CAME IN AT 48 KB AND A 14.5 KB DIGEST — THE ENTRY RULE WORKED, THE DIGEST
RULE DID NOT.** 48 KB against 62 (20), 60.5 (19), 52.7 (18): the best figure since lesson 15, and
what produced it was exactly the rule lesson 20 wrote — **four sections, five experiments, and ONE
clause per file in the Sources table instead of a line-range inventory.** Keep all three. The digest
still overran (14.5 KB against a 9-10 KB target, ~2.3 KB of it the Mermaid diagram), and the honest
diagnosis is that **a 36-story edition plus a long deep dive does not fit in 10 KB if the deep dive
earns three sections.** The lever that actually worked was compressing the theme bullets from full
headlines to topic phrases, which saved ~1.5 KB in one pass; apply it BEFORE writing, not after.
Where the rule came from, kept because it is the evidence for it: lesson 20 ran 62 KB against
60.5 (19), 52.7 (18), 54.7 (17), 54.9 (16), 48.7 (15), held to four sections and five experiments,
**and still overran, because the overrun was not in the experiments — it was the Sources table's
"what was read" column**, 4 KB of line-range inventory on its own, plus a tenth of the entry in
reason-code and flag tables. That is the whole reason the ONE-clause rule exists, and lesson 21 is
the first run to show it works. **The real constraint on a run is output**: every file
pushed must be emitted in full as a tool argument, so edit large pre-existing files **in place on
local disk with small scripted replacements** — the root `README.md` index is one row per line,
**edit the row, do not rebuild the table.** Lessons 11-21 all did this and it works. Use
`assert t.count(old)==1` on every replacement; it has caught a bad anchor more than once —
**and note that a batch of replacements that asserts on its LAST one writes NOTHING, so the earlier
edits in that batch are silently lost. Re-check the byte count after every batch** (lesson 21 lost
three edits this way and only noticed because the file size had not moved).

**THERE IS A `WebFetch` TOOL HERE — DO NOT SPAWN SUB-AGENTS FOR FETCHING.** Confirmed again
2026-12-08: `ToolSearch select:WebFetch,WebSearch` loaded it directly. **It paginates** (`characters
N to 100000` plus an `offset`; pagination recovers the tail but NOT the middle). **One page per host
per turn** or one of them gets `RATE_LIMIT_EXCEEDED`; pair fetches across different hosts — lesson
21 ran four fetches across three hosts in three turns with no rate limiting. **WebFetch can serve a
STORED COPY and says so** in a trailing note. **Treat a `retrieved_at` older than today as evidence
of nothing**; probe the dated URL directly before concluding an edition does not exist. On
2026-12-08 the root `tdd.cat` fetch came back LIVE while three others were stored copies 12 to 21
hours old, and all four were usable — a stored copy is a problem for *existence* questions only.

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
with a conservative design-time model; 12-08 paired a lesson on the full-page image with a post
whose whole correctness argument depends on it, which is the strongest pairing the log has had.
**The best such pairing is one where the lesson explains WHY the post's trick works**, not one
where the two merely share a topic.

**Mermaid.** Render every diagram with `mmdc` before pushing, then inspect the SVG: grep for a
literal backslash-n (must be zero) and read the node labels back out. **Label extraction needs
inner-tag stripping** — `class="nodeLabel"[^>]*>(.*?)</(?:span|p)>` with `re.S`, then replace inner
tags with `|` and `html.unescape`. All three of 2026-12-08's diagrams passed first time, as did all
three of 2026-12-07's and 2026-12-06's. **NOTE: a successful `mmdc` run followed by `grep -c`
returning 0 exits NONZERO and looks like a failure — check the SVG exists and is >5 KB before
believing an error.**
Rules: quote every node label containing parentheses, commas, `->`, `|`, `|=` or angle brackets;
**never numeric HTML entities such as `&#40;`** (they render as literal `&(`); named entities
`&lt;` `&gt;` `&amp;` `&mdash;` `&rarr;` `&minus;` `&times;` `&middot;` all work; never escape a
quote inside a label, drop the inner quotes; a semicolon in a `sequenceDiagram` message is a
statement separator, use a comma; `<br/>` works in edge and node labels; `direction TB` inside a
`subgraph` works. **A node belongs to whichever subgraph it FIRST APPEARS in, so declare every
subgraph and its nodes before writing any inter-subgraph edge** — a forward reference in an edge
silently hoists the node out of its subgraph. A `{"..."}` decision node and a `-- "label" -->` edge
both work inside a subgraph (verified 12-07). **Reading the labels back is not a formality: on
12-08 it caught a factual error in a label** (a node claiming `RmgrIdIsValid` accepts any `uint8`,
when it rejects 22..127), which `mmdc` renders perfectly happily.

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
**(23) NEW 2026-12-08: to read a WAL record's RAW BYTES out of `pg_wal` you must skip the page
headers, and a record can straddle pages.** An LSN maps to a file position as segment =
`LSN / 16MB`, offset-in-segment = `LSN % 16MB`; but **each 8 kB WAL page begins with a header that is
not part of any record** — `SizeOfXLogShortPHD` = 24 bytes, or `SizeOfXLogLongPHD` = 40 on the FIRST
page of a segment. Read in per-page chunks, clamp the in-page offset up to the header size, and jump
to the next page's data area when bytes remain. `select pg_walfile_name('<lsn>')` gives the file.
Unpack the header with `struct.unpack_from('<IIQBB', b, 0)` plus `'<I'` at offset 20. **And the
fragment loop MUST be `while (tot - p) > datatotal`, accumulating `data_length` + `bimg_len` +
`main_data_len`** — the format has no terminator, so a loop that keeps reading id bytes consumes
payload as structure and produces *plausible* garbage rather than an error (lesson 21's first attempt
read a 51-byte payload's first byte as block id 51, then invented a block id 2 with `data_length`
2050). **(23b) to get a clean no-FPI record next to an FPI one, `CHECKPOINT` then do TWO DML
statements on the same page**: the first carries the image, the second does not. Lesson 21 got 230
bytes vs 100 for the same insert this way. **(23c) `wal_compression` is PGC_SUSET, so a plain
session-level `set wal_compression = pglz` is enough to make the `XLogRecordBlockCompressHeader`
appear — no `ALTER SYSTEM`, no reload, and it reverts when the session ends.** Confirm with
`select name, setting, source from pg_settings where name = 'wal_compression'` returning
`off / default`. **(23d) a WAL payload is not shaped like the tuple on the page**: `heap_insert`
registers from `SizeofHeapTupleHeader` = `offsetof(t_bits)` = **23**, not from `t_hoff` = 24, so
block data = `SizeOfHeapHeader` (5) + (`lp_len` − 23). Reasoning from `t_hoff` is off by one byte.
