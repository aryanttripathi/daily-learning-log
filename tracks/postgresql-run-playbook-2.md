# PostgreSQL Track — Run Playbook, Volume 2

**Continuation of [`postgresql-run-playbook.md`](postgresql-run-playbook.md), started 2026-12-15 by
the lesson 28 run. Numbering is continuous across the two volumes: volume 1 holds (1)-(53) and
everything about the container and the tools, volume 2 holds (54)-(68) and onward.** Read volume 1 first; it
is still the main file and nothing in it has been deleted. This volume exists for one practical
reason and one structural one.

**The practical reason.** Volume 1 is 56,528 bytes, and a single `create_or_update_file` /
`push_files` call carries its whole content inline. **This run established the ceiling empirically:
44.6 KB, 44.4 KB, 43.8 KB and 11.5 KB of content all pushed first try, and a 66 KB call was rejected
before it reached GitHub** (`InputValidationError: ... could not be parsed as JSON`, reporting the
byte count it received). Volume 1 at 56.5 KB sits in the untested gap between those two, so a run
that must add one trap would be gambling the whole update on it. **The rule that follows: keep any
file this log pushes under ~45 KB, and split it when it gets close.** `TRACK.md` (70.6 -> 43.8 KB)
and the root `README.md` (78.3 -> 44.4 KB) were both brought back under that line on the same day,
by rolling accumulated narrative into git history rather than by deleting anything.

**The structural reason.** This is the pattern the JanusGraph track already used for its
PR-candidate registers — [`janusgraph-registers.md`](janusgraph-registers.md) volume 1, frozen, and
[`janusgraph-registers-2.md`](janusgraph-registers-2.md) volume 2, numbering continuous. It worked
there and it costs a reader one extra file open.

**Contract, unchanged from volume 1:** read both volumes before the first measurement, and update
this one in the same push when you learn something new about the container, the tools, or a trap.
Never renumber a trap — the AS TAUGHT notes and the archived blobs cite them by number.

---

## (54) NEW 2026-12-15: **VOLUME 1's DEBIAN-PATCH AUDIT ONE-LINER IS WRONG AND IT FAILS BY PASSING. USE THIS ONE.**

Volume 1 gives the boundary audit as:

```bash
# WRONG -- do not use
grep -h '^+++ ' debian/patches/*.patch | sed 's/^+++ [a-z]\///;s/\t.*//' | sort -u | grep -E '<your files>'
```

**`debian/patches/series` has 14 entries and only SEVEN of them carry a `.patch` extension.** The
other seven have no extension at all, so `*.patch` silently skips half the series:

| skipped by `*.patch` | `+++` lines it contributes |
|---|---:|
| `70-history` | 1 |
| `autoconf2.69` | 1 |
| `extension_destdir` | 5 |
| `filter-debug-prefix-map` | 3 |
| `focal-arm64-outline-atomics` | 1 |
| `jit-s390x` | 1 |
| `libpgport-pkglibdir` | 4 |

Run as written it reports **12 unique path lines**; run correctly it reports **24 for 23 real
files**. Among the twelve it drops is **`src/backend/utils/misc/guc_tables.c`** — contributed by
`extension_destdir`, and the one file volume 1 itself warns never to cite with an upstream
permalink. **The audit still answers "clean" for whatever directory you are checking, which is why
nobody caught it for seven lessons.** This is the root README's instrument-rot category exactly: *an
instrument rots in a way a fact cannot, by continuing to pass.*

The correct form globs everything and excludes `series`:

```bash
cd /var/tmp/pgsrc/postgresql-16-16.16
grep -h '^+++' $(ls -d debian/patches/* | grep -v '/series$') \
  | sed 's/^+++ [a-z]\///;s/\t.*//' | sort -u > /var/tmp/pglab/patched_files.txt
wc -l /var/tmp/pglab/patched_files.txt          # expect 24
grep -E '<your files>' /var/tmp/pglab/patched_files.txt || echo "NONE -- clean"
```

Two sanity checks that make the result trustworthy rather than merely non-empty:

- **`wc -l debian/patches/series` must equal 14 and `wc -l patched_files.txt` must equal 24.** If
  either differs, the package changed and the whole audit needs re-reading, not re-running.
- **24 path lines for 23 real files is correct, not an error.** The `pg_service.conf` patch carries
  a legacy `postgresql-9.2-9.2~beta1/` prefix that no single-letter strip removes, so it appears as
  its own line. Volume 1 already says this; it is repeated here because the count is the check.

Also unchanged and still true: strip **any** single-letter prefix, not `b/` — `^+++ b/` silently
omits `pgstat-report-conflicts-immediately.patch`, which uses `i/` and `w/`.

**Boundary audit status: Part V closed by lesson 21, Part VI closed by lesson 28 (14 series entries,
24 path lines, 23 files, none touching `access/nbtree/*`, `nbtree.h` or `nbtxlog.h`). THE NEXT ONE
IS DUE AT PART VII, LESSON 31** (`optimizer`, `executor`) — and it is the first one that will run
with a working instrument.

## (55) NEW 2026-12-15: `pg_get_wal_block_info(lsn, lsn)` RETURNS ZERO ROWS. THE RANGE MUST BE NON-EMPTY.

Picking one interesting record out of `pg_get_wal_records_info` and then passing its `start_lsn` as
both bounds to `pg_get_wal_block_info` looks obviously right and returns an empty result with no
error and no warning — easy to misread as "this record has no block references", which is exactly
the wrong conclusion for a `Btree` split record whose block references are the whole point.

Join laterally against **both** LSN columns instead:

```sql
SELECT w.record_type, b.block_id, b.relblocknumber,
       b.block_data_length, b.main_data_length, b.record_length
FROM pg_get_wal_records_info(:'a', :'c') w
JOIN LATERAL pg_get_wal_block_info(w.start_lsn, w.end_lsn) b ON true
WHERE w.resource_manager = 'Btree' AND w.record_type LIKE 'SPLIT%'
ORDER BY w.start_lsn, b.block_id;
```

Column names, since they do not match `pg_get_wal_records_info`'s and the mismatch costs a round
trip: it is **`main_data_length`** and **`block_data_length`** here (not `main_data_len` /
`block_data_len`), **`relforknumber`** (not `forknum`), and `block_fpi_length` / `block_fpi_info`.
`SELECT unnest(proargnames) FROM pg_proc WHERE proname = '<fn>'` settles any of these in one query
and is faster than guessing — **do that before writing the first block-info query of a lesson.**

## (56) NEW 2026-12-15: `FETCH` IS NOT A SUB-QUERY, SO COUNT CURSOR ROWS FROM A `DO` BLOCK.

`SELECT count(*) FROM (FETCH 366 FROM c) s(id)` is a syntax error (`syntax error at or near
"fetch"`), and inside a `DECLARE`/`FETCH` script that error aborts the transaction, which kills the
cursor the experiment exists to test. There is no psql-side row counter either.

Drive the cursor from PL/pgSQL and land the rows in a scratch table, which also makes the duplicate
and omission audit a plain query afterwards:

```sql
DROP TABLE IF EXISTS pg28_got;
CREATE TABLE pg28_got(seq serial, id int);
DO $$
DECLARE c refcursor; v int; n1 int := 0; n2 int := 0;
BEGIN
  OPEN c FOR SELECT id FROM pg28_ly ORDER BY id;
  LOOP
    FETCH c INTO v; EXIT WHEN NOT FOUND;
    INSERT INTO pg28_got(id) VALUES (v); n1 := n1 + 1;
    EXIT WHEN n1 = 366;                      -- park exactly at the page boundary
  END LOOP;
  RAISE NOTICE 'batch1 rows=% last_id=%', n1, v;
  PERFORM pg_sleep(7);                       -- the other session splits the page here
  LOOP
    FETCH c INTO v; EXIT WHEN NOT FOUND;
    INSERT INTO pg28_got(id) VALUES (v); n2 := n2 + 1;
  END LOOP;
  RAISE NOTICE 'batch2 rows=% total=%', n2, n1 + n2;
  CLOSE c;
END $$;
```

Three things that make this rig work and are worth copying verbatim:

- **The whole `DO` block is one statement, so the cursor's snapshot is fixed for its entire life** —
  no explicit `BEGIN ISOLATION LEVEL REPEATABLE READ` needed, and the second session's inserts are
  correctly invisible.
- **`SET enable_seqscan = off; SET enable_bitmapscan = off;`** first, or the cursor plans a
  sequential scan and tests nothing about the index. Put them in the same script (volume 1 trap
  (32): a `SET` in its own `-c` is lost).
- **Launch the background session with a plain `&`** (volume 1 trap (24)) and `sleep 1` before
  starting the second one, so the cursor is definitely open before the split begins. Both sessions
  go through `su postgres -c` (volume 1 trap (45)).

## (57) NEW 2026-12-15: `ctid::text` DOES NOT CAST TO `point`, AND `pageinspect` HANDS YOU `tid`, NOT TWO COLUMNS.

`bt_page_items` returns `ctid` as a `tid`, and for a btree **pivot** tuple its two halves mean
different things — block = the downlink (internal pages) or a vestigial heap block (leaf high
keys), offset = the retained attribute count written by `BTreeTupleSetNAtts`. Comparing those halves
across two pages is the whole proof that a high key is a *copy*, so you need them separately.

`(ctid::text)::point` fails with `malformed array literal: "(3,1)"` — the text looks like a point and
is not one. Parse it as text:

```sql
split_part(ltrim(ctid::text, '('), ',', 1)      -- block number
rtrim(split_part(ctid::text, ',', 2), ')')      -- offset number
```

## (58) NEW 2026-12-16: `stateDiagram-v2` REJECTS `<br/>` AND NAMED HTML ENTITIES IN TRANSITION LABELS.

Everything the cumulative Mermaid set says about `<br/>`, `&rarr;`, `&ge;` and friends is true of
`flowchart`, `sequenceDiagram` and the rest — **and false of `stateDiagram-v2`.** A state machine
written as

```
A --> B: _bt_mark_page_halfdead<br/>downlink removed<br/>XLOG_BTREE_MARK_PAGE_HALFDEAD
```

fails with a parser error listing the tokens it expected (`sDef`, `style`, `class`, `direction_tb`,
...) and `got 'INVALID'`. A `note right of X ... end note` block in the same diagram is a second
candidate cause; neither was isolated, because the fix is not to isolate it.

**The fix: draw the state machine as a `flowchart TD`.** Nodes carry the state name and its
mechanics, edges carry the transition, and everything in the verified entity/`<br/>` set works again.
Stadium nodes `(["..."])` for entry and exit, a `{{"..."}}` hexagon as an inline annotation in place
of a `note`, and a **cycle** (`Recyclable --> Allocbuf --> Live`) all render. Lesson 29 did this and
all three of its diagrams rendered from the finished markdown on the first pass afterwards.

Corollary worth stating because it saves a cycle: **`mmdc` failing on one block does not tell you
the markdown is broken** — render each fenced block separately, and check `os.path.getsize(svg) > 5000`
rather than the exit code (volume 1 already warns that a successful render followed by `grep -c`
returning 0 exits nonzero).

## (59) NEW 2026-12-16: `index_form_tuple` COMPRESSES A WIDE VARLENA INDEX KEY, SO `repeat('x', N)` CANNOT BUILD A WIDE INDEX TUPLE.

To make an index whose tuples approach `BTMaxItemSize` (2,704 bytes on an 8 kB page) — which you want
whenever the experiment needs frequent splits or a large `INSERT_UPPER` record — the obvious move is a
`text` column holding `repeat('x', 2600)`. It does not work: index tuples over `TOAST_INDEX_TARGET`
are compression candidates, and a run of one character compresses to nothing. **The signature is an
index that is far too small: 75 pages for 20,000 rows, with `avg_item_size` around 40.**

Use incompressible bytes instead, and note the second limit in the same breath:

```sql
-- gen_random_bytes is capped at 1024 bytes per call: "ERROR: Length not in range"
CREATE TABLE t(k bytea);
CREATE INDEX t_i ON t(k);
INSERT INTO t SELECT gen_random_bytes(1000)||gen_random_bytes(1000)||gen_random_bytes(680)
              FROM generate_series(1,300) g;
```

That gives `avg_item_size = 2696` and `avg_live_items = 2.5` per leaf — 355 index pages for 300 rows.
Verify with `bt_multi_page_stats(..., type='l')` before building anything on top of it; a run of
`md5()` output is hex and still compresses usefully, so random bytes, not random text.

## (60) NEW 2026-12-16: A CRASH-TIMING CAMPAIGN NEEDS A NEVER-COMMITTING LOOP, NOT A BOUNDED `INSERT`.

To catch a transient on-disk state (`BTP_INCOMPLETE_SPLIT`, `BTP_HALF_DEAD`) you must `kill -9` the
postmaster **while the operation is in flight**. A bounded `INSERT ... FROM generate_series(1,6000)`
finishes in well under a second on this host, so ten attempts with sleeps from 0.8 s to 3.0 s all
killed an *idle* cluster: the row count rose by exactly 6,000 every time and the flag was never
caught. The signature is a clean per-attempt delta — if the work completed, you killed nothing.

```sql
DO $$ BEGIN LOOP
  INSERT INTO t SELECT gen_random_bytes(1000)||gen_random_bytes(1000)||gen_random_bytes(680)
                FROM generate_series(1,200) g;
END LOOP; END $$;
```

Launch it with a plain `&` (volume 1 trap (24)), sleep past the warm-up, `pkill -9 -u postgres
postgres`, then volume 1 trap (35)'s socket-lock cleanup before `pg_ctlcluster 16 main start`, and
**poll `psql -c 'select 1'` in a short loop instead of a fixed `sleep`** — a query issued while the
cluster is still in recovery fails and the attempt reports a false negative.

**The probability lever is the size of the record you want recovery to MISS.** Recovery stops at the
end of valid WAL; a record the cut lands inside is not replayed. So make that record large: ~6 kB
`UNLINK_PAGE` records caught a half-dead page on **attempt 1**, while `BTP_INCOMPLETE_SPLIT` needed
`INSERT_UPPER` to be ~2.7 kB (trap 59's wide keys) and still took **three** kills. Eleven `kill -9`
cycles in one run, all recovering cleanly, is a normal cost for this class of experiment.

## (61) NEW 2026-12-16: ANY `pg_walinspect` RANGE THAT SPANS A CHECKPOINT NEEDS `wal_keep_size` PINNED FIRST.

Volume 1 trap (36) records this for crash experiments. It is not specific to crashes: **the standard
measurement shape — `CHECKPOINT; SELECT pg_current_wal_lsn(); <workload>; CHECKPOINT; SELECT
pg_current_wal_lsn();` — recycles its own starting segment** as soon as the workload is large enough
to advance the checkpoint, and `pg_get_wal_records_info` then fails with
`requested WAL segment pg_wal/0000000100000000000000NN has already been removed`. Three of lesson
29's first four arms died this way, and the failure arrives *after* the workload has run, so the
measurement is lost rather than skipped.

```sql
ALTER SYSTEM SET wal_keep_size = '4GB';   -- PGC_SIGHUP
SELECT pg_reload_conf();                  -- then SHOW wal_keep_size, do not assume
```

`ALTER SYSTEM RESET wal_keep_size` at the end of the run and re-check `pg_settings.source = 'default'`.
Do this **before the first arm**, not after the first failure.

## (62) NEW 2026-12-16: `text || "char"` IS AMBIGUOUS, SO `bt_page_stats.type` NEEDS AN EXPLICIT CAST.

`bt_page_stats` and `bt_multi_page_stats` return `type` as `"char"` (one byte: `l`, `i`, `r`, `d`,
`D`, `e`), not `text`. Building a display string with `'... type='||type` fails with
`operator is not unique: text || "char"` and a hint about explicit casts — and inside a multi-`-c`
script the surrounding statements keep running, so the arm reports its other numbers and silently
drops the one you wanted. Write `type::text`. The page types worth knowing: **`d` = deleted leaf,
`D` = deleted internal, `e` = EMPTY, which is what a half-dead page reports** — not a type you would
guess, and the only way `bt_page_stats` distinguishes it is the `btpo_flags & 16` test.

Same run, same shape, already written down and still paid for: **trap (33)** bit again
(`'x '||rm||' n='||count(*)` with `group by 1` → `aggregate functions are not allowed in GROUP BY`).
Aggregate in a subquery, concatenate in the outer one.

## (63) NEW 2026-12-17: AN AUTOVACUUM SILENTLY ERASES THE LP_DEAD HINTS YOU JUST MEASURED, AND REPORTS A BARE `0`.

The `kill_prior_tuple` experiment has a window: an `amgettuple` scan sets LP_DEAD bits on index
tuples, and you then count them with `bt_page_items(...).dead`. **An autovacuum firing in that window
removes every one of them** — index vacuuming deletes dead index tuples outright — and the counting
query returns `dead_index_tuples = 0` with no error, no warning and no clue that anything ran. On the
first attempt this read as "the hints were never set", which is the opposite of what had happened.

```sql
-- load-bearing, not hygiene:
CREATE TABLE t(id int, g int) WITH (autovacuum_enabled=off);
```

**The tell, if you did not set it:** the total heap TID count across the index drops by exactly the
number of rows you deleted (198,176 against 200,000 for a 2,000-row delete, once the 177 high keys
are subtracted). A bare `0` plus an intact TID total means the hints were never set; a bare `0` plus
a *reduced* TID total means they were set and then vacuumed away. Check both before concluding.

Two companions in the same experiment class:

- **`enable_indexonlyscan = off` is also load-bearing.** An index-only scan never calls
  `index_fetch_heap`, which is the only place `kill_prior_tuple` is ever set (`indexam.c` L645), so
  it can never produce a hint. `count(*)` over an indexed column will happily plan one.
- **`REINDEX` after the `DELETE` destroys the experiment rather than resetting it.** A rebuilt index
  contains no entries for deleted rows at all, so the bitmap arm returns `actual rows=0` and 2
  buffers and looks like a spectacular win. Rebuild the whole fixture (table + index + delete) per
  arm instead; at 200,000 rows that is under a second.

## (64) NEW 2026-12-17: THE CONTAINER IS FRESH EVERY RUN — "PRE-INSTALLED" MEANS THE PACKAGE, NOT A RUNNING CLUSTER.

Volume 1 says the `postgresql-16` cluster is "pre-installed in this container and is the biggest time
saver available", which is true and still the right first move. It is also easy to read as *state
persists between runs*. It does not. On this run:

- `pg_lsclusters` showed `16 main` present and **down**; `pg_ctlcluster 16 main start` as root
  brought it up in ~2 s. (Volume 1 already says to check this first. Do.)
- **`pg_extension` contained only `plpgsql`** — `pageinspect`, `pg_walinspect` and `pgcrypto` all had
  to be `CREATE EXTENSION`-ed again despite three previous runs recording them as "left installed".
- **Not one `pg29_*` fixture existed**, despite lesson 29 deliberately leaving three of them.
- `/var/tmp/pgsrc` did not exist; `apt-get update` plus `apt-get source postgresql-16` took ~4 s
  (33.8 MB), and the deb-src edit on lines 32 and 40 was needed again.
- `/var/tmp/pglab` did not exist and needed `mkdir` + `chmod 777` (volume 1 trap: the `postgres` user
  cannot read the scratchpad directory).

**Treat every "objects left by lesson NN" line in `TRACK.md` as a courtesy to a run that happens to
land on a warm container, never as a precondition.** Budget ~10 s of setup at the top of every run
and build your own fixtures. The corollary for the entry: a lesson may not cite a measurement taken
against a fixture it did not build this run.

## (65) NEW 2026-12-17: A FILE WHOSE CONTENT LOOKS LIKE ENCODED DATA CANNOT BE PUSHED BY REFERENCE. WRITE IT OUT.

The GitHub write tools accept a large text argument as `sha256:<hex>:<absolute path>` instead of
inline text, which is how this log pushes 40-plus KB files without re-emitting them. **The root
`README.md` is refused by that path**: the call comes back with *"README.md contains what looks like
encoded data, so it can't be sent by reference and nothing was sent"*, and no commit is made. The
same refusal hit both `push_files` and `create_or_update_file`, so it is a property of the reference
mechanism, not of one tool.

**TWO DIFFERENT CONTENT SHAPES TRIGGER IT, AND THE FIRST GUESS WAS WRONG.** Splitting the README at
`## Index` and probing the halves showed the 31 KB index section is refused on its own — 104 rows of
`2026/12/2026-12-17-postgres-index-am-interface/README.md`-shaped tokens. On that evidence this trap
was first written as "it is the index table, not the prose". **Then `TRACK-ARCHIVE-2.md` was refused
too** — 11 KB of ordinary prose whose only unusual feature is a high density of 40-character hex
commit and blob SHAs. So the heuristic fires on **long alphanumeric runs of any kind**, link paths
and hex digests alike, and both of those are load-bearing content in this repository. There is
nothing to fix in the files.

**The fix is the one the error message gives: write the text out inline in the call.** That works,
has no size problem at ~47.6 KB (the inline limit is 64 KB a call), and cost one `Read` of the 104
index rows plus one write. Budget for it:

- **`TRACK.md` and the playbook volumes push by reference fine** (accepted this run at 47,152 and
  27,152 bytes). **The root `README.md` and `TRACK-ARCHIVE-2.md` both need the inline path**, and the
  README needs it on **every** run that touches the index. Assume any file you add dense SHAs to will
  join them.
- **Read the index rows before you start editing**, not after a refused push: you need the whole
  file's text in context to write it out, and discovering that at push time costs an extra round
  trip. `sed -n '<index start>,$p' README.md` is enough.
- The refusal happens **before** anything is sent, so a rejected reference is safe — nothing is
  half-written and no `sha` is consumed.

## (66) NEW 2026-12-18: A SAVED OVERSIZED RESULT NOW HOLDS THE CONTENT **TWICE** — CUT AT `{"content"`, DON'T "TAKE ELEMENT 0".

Volume 1's big-file recovery says to `json.load` the saved file and take element 0. **The harness no
longer saves JSON.** It saves a *plain text* file that is the content with a
`[Resource from github at ...] ` prefix, and then **appends the whole thing again as a JSON blob**.
So the naive strip-the-prefix-and-hash gives almost exactly double the right size — 271,953 bytes for
a 132,565-byte `pathnodes.h`, 166,829 for a 79,658-byte `relnode.c` — which is volume 1's doubling
trap wearing a new coat. The byte count being ~2x is the tell; the SHA check is what catches it.

The recovery that works, five files first try:

```python
raw  = open(saved_path, 'rb').read()
cut  = raw.find(b'{"content"')          # start of the appended JSON duplicate
body = raw[:cut] if cut > 0 else raw
body = re.sub(rb'^\[Resource from github at [^\]]*\] ', b'', body, count=1)
# then try body, body.rstrip(b'\n'), body[:expected_size] and hash each
```

**Both halves are usable and either hashes correctly** — `json.loads(raw[cut:])` and taking
`content[*]['resource']['text']` works too, and is the better path for a file that came back
*inline* (no `_save_result_to_file`), which is how `TRACK-ARCHIVE-2.md` was recovered this run.
**And always hash against the blob SHA from a listing of the file's OWN directory.** This run
declared a correctly-recovered file BAD against an expected SHA copied from the wrong row of a root
listing (`TRACK-ARCHIVE-2.md`'s, for `tracks/postgresql-run-playbook-2.md`) and spent two calls
chasing a non-existent corruption. The check works in both directions; trust it, then check what you
fed it.

## (67) NEW 2026-12-18: A GUC SWEEP MUST BE SEQUENTIAL `SET` STATEMENTS — `set_config()` IN A SELECT LIST IS NOT ORDERED.

Sweeping a cost GUC to differentiate `EXPLAIN`'s total is the cheapest planner instrument there is
(see (68)), but the compact form of it is wrong:

```sql
-- WRONG: evaluation order within a SELECT list is not guaranteed, and set_config(...,false)
-- persists, so a later column can read a GUC an earlier column set.
SELECT t,
  (SELECT cost(t) FROM (SELECT set_config('random_page_cost','4',false)) _) AS rpc4,
  (SELECT cost(t) FROM (SELECT set_config('random_page_cost','5',false)) _) AS rpc5
FROM unnest(ARRAY['a','b']) t;
```

This run produced a table in which **two columns came back byte-identical and a third carried a
stale `random_page_cost` from the previous column** — 16640.28 appearing twice where the two
settings must differ. It does not error. It looks like a finding: "seq_page_cost has no effect on
this plan" is a perfectly plausible sentence, and it is false.

Write the sweep as plain sequential statements, one `SET` per `EXPLAIN`, generated into a `.sql`
file by a loop in the shell rather than expressed inside one query. Costs recomputed that way
differed from the broken table on 6 of 9 cells.

## (68) NEW 2026-12-18: `EXPLAIN`'S COST IS LINEAR IN EACH PAGE-COST GUC, SO TWO `EXPLAIN`s RECOVER A PAGE COUNT THE PLANNER NEVER PRINTS.

The strongest instrument this track has found for a planner question, and it needs no debug build,
no GDB and no extension. `cost_index` and `cost_bitmap_heap_scan` build their I/O term as a sum of
`pages x page_cost`, so differentiating the single printed `total_cost` against a page-cost GUC
returns the page count:

```
index scan:  d(total)/d(random_page_cost) = numIndexPages + (1-c^2) x pages_fetched_ML + c^2
             d(total)/d(seq_page_cost)    = c^2 x (ceil(selectivity x pages) - 1)
bitmap scan: d(total)/d(random_page_cost) = numIndexPages + pages x (1 - sqrt(pages/T))
             d(total)/d(seq_page_cost)    =                 pages x sqrt(pages/T)
             -- the two bitmap derivatives SUM to pages + numIndexPages; the sqrt terms cancel.
```

Nine predictions closed with residual <= 0.003 against the hundredth `EXPLAIN` prints. Two practical
notes. **Isolate the index-side term with an index-only scan over an all-visible table**: with
`allvisfrac = 1` the heap term is `ceil(pages x (1 - allvisfrac)) = 0`, so the whole derivative is
`numIndexPages` (measured 9 / 10 / 9 on three tables this run) — do this FIRST, because otherwise it
is an unknown inside every other equation. And **`c^2` comes from `pg_stats.correlation` squared**,
so read it out of `pg_stats` rather than assuming 0 or 1; a sawtooth column reports ~0 and a
physically ordered one reports exactly 1.000000.

## Standing notes added 2026-12-15

**Mermaid, cumulative verified set.** Lesson 28 rendered three diagrams from the finished markdown
on the first pass and read the labels back out of the SVG. Confirmed to survive, on top of lesson
27's set (`&rarr;`, `&rArr;`, `&ge;`, `&lt;...&gt;`, stadium nodes, `{{hexagons}}`, semicolons in
labels): **`&equiv;`, `&hellip;`, `&nbsp;`, `&amp;&amp;`, a literal `#` inside a quoted label, a
`subgraph` carrying `direction TB` nested inside a `flowchart TD`, and an `==>` edge drawn between
two subgraph ids.** `mmdc` is pre-installed and needs no `-p`; rendering all three and grepping the
SVG for a few expected label strings costs one Bash call and is the only honest way to claim a
diagram renders.

**nbtree instruments, for lessons 29 and 30.** `pageinspect` and `pg_walinspect` are both installed
and left installed. `bt_metap`, `bt_page_stats`, `bt_page_items` and `bt_multi_page_stats` need no
setup. Two usage notes: `bt_multi_page_stats(rel, 1, (pg_relation_size(rel)/8192)::int - 1)` is the
whole-index form, and it needs `WHERE type <> 'e'` to drop empty pages before any `avg()`;
**`live_items` INCLUDES the high key**, which is how the per-level accounting closes exactly
(200,546 leaf items = 200,000 rows + 546 non-rightmost leaves). `bt_page_stats` exposes
`btpo_flags`, so `BTP_HALF_DEAD`, `BTP_DELETED` and `BTP_INCOMPLETE_SPLIT` are all directly
observable without a debugger.

## Standing notes added 2026-12-16

**THE PUSH CEILING IS HIGHER THAN ~45 KB, AND NOW HAS A BAND.** Volume 2 was created on the strength
of "44.6 KB pushed, 66 KB rejected". Lesson 29 pushed **`TRACK.md` at 46,762 bytes, the root
`README.md` at 46,213 and its own entry at 45,435, all first try**, and the `TRACK.md` the lesson 28
run itself wrote was 46,302. **Known-good is therefore ≤ ~46.8 KB; known-bad is still 66 KB; the gap
46.8-66 KB is untested.** (`TRACK-ARCHIVE-2.md`'s `PG 27` row quotes 46,357 for `TRACK.md` — that was
the draft size before a last edit; **this figure is the measured one**.) Keep ~45 KB as the planning target and split before you reach it, but **do not spend a
pass trimming a file from 46.3 KB to 44.9 KB** — that is the cheapest thing in this file to get wrong
in the expensive direction. Measure in BYTES: `len(t.encode())`, not `len(t)`, because em dashes and
arrows are multi-byte and a 46,095-character file is a 47,098-byte push.

**nbtree instruments, extended by lesson 29.** On top of volume 2's 2026-12-15 note: `bt_page_items`
returns `tids` as an array, so `coalesce(array_length(tids,1),0)` is `nposting` (NULL for a
non-posting tuple), and `itemlen` plus `nposting` together identify a posting list without any
decoding. The flag tests are `(btpo_flags & 16) <> 0` for half-dead, `& 4` for deleted, `& 128` for
incomplete split, and `& 256` for `BTP_HAS_FULLXID`; a deleted leaf reads **261**, a deleted internal
page **260**, an incomplete-split leaf **129**, and a half-dead leaf **17**. To count downlinks to a
block across the whole index, unnest `bt_page_items` over the internal and root pages and parse the
`ctid` with volume 2 trap (57)'s `split_part` idiom — `(ctid::text)::point` still does not work.

**Cluster state left by lesson 29.** `wal_level = replica`, `data_checksums = off`,
`wal_log_hints = off`, all `source = default`; `wal_keep_size` was set to `4GB` for the run and
`ALTER SYSTEM RESET` at the end, re-verified `default`. `pageinspect`, `pg_walinspect` and `pgcrypto`
are installed and left installed. Three PostgreSQL-29 fixtures were deliberately left in the
`postgres` database (`pg29_p`, `pg29_q`, `pg29_r` with their indexes, ~10 MB each) as ready-made
tombstone-chain and diverged-fast-root test subjects; drop them if unwanted.

**Cluster state left by lesson 28, unchanged from lesson 27's reset.** `wal_level = replica`,
`data_checksums = off`, `wal_log_hints = off`, all `source = default`; **nothing was
`ALTER SYSTEM`-ed this run.** Any lesson that turns on checksums or `wal_log_hints` changes every
FPI figure in lessons 27 and 28 and must say which it changed (volume 1 trap (46)).

## (69) NEW 2026-12-19: `OFFSET 0` IS FOLDED AWAY. `OFFSET (SELECT 0)` IS THE WAY TO ADD PASS-THROUGH PIPELINE NODES.

The cleanest executor instrument this track has found, and it is one keyword away from useless.

To measure anything per-plan-node — dispatch cost, instrumentation overhead, slot handling — you need
to vary the **number of nodes** a fixed number of tuples passes through, without varying the work
each node does. `OFFSET 0` looks like the classic optimisation barrier and **is not one here**: with
a constant offset the planner removes the `Limit` entirely, so

```sql
select count(*) from (select * from (select * from pg32_p offset 0) s0 offset 0) t;
```

plans as a bare `Aggregate -> Seq Scan` at **any** nesting depth. Six levels and two levels are the
same plan, so a timing sweep over depth measures nothing and looks perfectly linear in noise.

**`OFFSET (SELECT 0)` survives**, because the offset is no longer a `Const`:

```sql
select i, g from (select i, g from pg32_p offset (select 0)) s0
```

Each nesting level then yields **one `Limit` node that passes every tuple** plus a one-row
`InitPlan ... Result` that runs once and costs nothing measurable. Depth *d* gives *d* `Limit`s over
the same row count, so per-node cost is the **slope of a regression on depth** and the intercept
absorbs the scan and the aggregate. Lesson 32 used five depths (2, 4, 6, 8, 10) x 7 repetitions x
3 modes and got R² = 0.966 / 0.992 / 0.998 for plain / `TIMING OFF` / `TIMING ON`.

**Generate the queries from a script, and `EXPLAIN` the deepest one before timing anything.** The
failure mode is silent: both forms run, both return the right answer, and only the plan shape tells
you which one you got.

Numbers from that sweep, 1,000,000 rows, so 1 ms of slope is 1 ns per tuple per node: a pass-through
node costs **3.09 ns**, `EXPLAIN (ANALYZE, TIMING OFF)` **9.21 ns**, `TIMING ON` **64.39 ns**. Use
`TIMING OFF` for anything that needs counts rather than times: it is a seventh of the distortion and
the row and loop counts are identical.

## (70) NEW 2026-12-19: TWO COLUMNS BOTH DERIVED FROM `generate_series` ARE NOT INDEPENDENT, AND `g * k` OVERFLOWS `integer`.

Building a fixture for `BitmapAnd` needs two indexed columns whose predicates actually intersect.
The obvious construction fails twice over:

```sql
-- WRONG, twice
insert into t select g, g % 1000, (g * 7919) % 1000 from generate_series(1,1000000) g;
```

1. **`ERROR: integer out of range`** — `g * 7919` exceeds `int4` well before 1,000,000. Cast to
   `bigint` first: `(g::bigint * 7919 % 1000)::int`.
2. **Even cast, the column is useless.** For `k` coprime to the modulus, `g % m` and `k*g % m` are a
   **bijection**, so `x = 5` fixes `y` to exactly one value and `where x = 5 and y = 7` is
   identically empty for every pair but one. The first version of lesson 32's fixture produced
   `both = 0` and looked like a measurement result rather than a construction error. The same is
   true of any `g % m1` / `g % m2` pair where one modulus divides the other.

**Hash-derive the second column**: `(abs(hashint8(g)) % 1000)::int` gave 994 TIDs for `y = 260`
against 1,000 for `x = 5`, intersecting in 5 — and intersecting with a third, dependent column
(`z = g % 10`, 100,000 rows) in 126. **Always count the intersection in SQL before you plan a
measurement on it**, with `count(distinct (ctid::text::point)[0]::int)` for the block count
(trap (57) for why the cast has to look like that).

## (71) NEW 2026-12-19: TRAP (66)'s OWN RECIPE BROKE ON TRAP (66)'s OWN TEXT. ANCHOR ON THE FULL JSON PREFIX.

Trap (66) says to recover an oversized `get_file_contents` result by cutting the saved file at the
first occurrence of the literal `{"content"`. **This file is now the counter-example to its own
advice.** Recovering `postgresql-run-playbook-2.md` this run, the first `{"content"` in the saved
file is **inside trap (66)'s own heading**, 13 KB before the real JSON, so the cut returned a
21,097-byte truncation whose blob SHA matched nothing. Nothing errored; the hash check caught it.

The instrument-rot shape again: **a rule that fails by producing a plausible, wrong, shorter
answer.** Use a longer anchor and take the candidate that actually parses:

```python
import re, json, hashlib
raw = open(path, 'rb').read()
for i in [m.start() for m in re.finditer(rb'\{"content":\[\{"text"', raw)]:
    try: j = json.loads(raw[i:].decode('utf-8'))
    except Exception: continue
    b = j["content"][1]["resource"]["text"].encode('utf-8')
    for cand in (b, b.rstrip(b'\n') + b'\n'):
        if hashlib.sha1(b'blob %d\0' % len(cand) + cand).hexdigest() == expected_blob:
            open(out, 'wb').write(cand)
```

**And take `expected_blob` from a listing of the file's own directory**, which is already the rule
lesson 31 added. All four files recovered this run (`execnodes.h`, `execTuples.c`, `executor.h`,
`TRACK.md`, `TRACK-ARCHIVE-2.md`, `postgresql-run-playbook-2.md`) needed the **`rstrip + newline`**
variant, as has every file since lesson 23 — try that one second, never first.

## Standing notes added 2026-12-18

- **The container is still fresh every run, confirmed for the second run in a row.** Cluster `down`,
  all three extensions gone, none of lesson 30's fixtures present. `pg_ctlcluster 16 main start`
  ~2 s, three `CREATE EXTENSION`s, `apt-get update` + `apt-get source` ~4 s (33.8 MB in 3 s), and
  **three 1,000,000-row / 10,310-block fixtures with indexes and `VACUUM ANALYZE` rebuilt in ~3.3 s
  total.** Budget ~15 s of setup and treat every "objects left" line in `TRACK.md` as a courtesy.
- **The deb-src edit is still exactly lines 32 and 40**, and `apt-cache policy` still reports
  Installed 16.15 / Candidate 16.16 only *after* `apt-get update`.
- **Mermaid, newly confirmed on top of lessons 27-30's set:** `&sup2;` and `&rArr;` inside quoted
  labels; `&minus;` standing in for the arrow in a C member reference, so `rel&minus;>pathlist`
  renders and reads correctly where a literal `->` would be ambiguous; and a `[("...")]` cylinder
  carrying a colon. All four diagrams this run rendered first try from blocks extracted from the
  **finished** markdown, with labels read back.
- **A literal `-->` inside `TRACK.md`'s note-block comment silently closes it.** Lesson 30's note
  contained `` `-- "label" -->` `` as a Mermaid example, in backticks, which ended the HTML comment
  early and published the remainder of the private notes as visible page text — while the file still
  parsed, every tool still passed, and nothing flagged it. Fixed this run by rephrasing. **Never
  write `--` followed by `>` inside a handover note, even in backticks; grep for `-->` and expect
  exactly two before pushing `TRACK.md`.**
- **Push ceiling moved again: `TRACK.md` at 47,315 bytes and the root `README.md` at 48,358 both
  accepted first try.** Known-good is now ≤ ~48.4 KB; 66 KB is still the only known-bad point.
  Planning target stays ~45 KB, and the funding rule still holds — this run paid for a new front
  matter block, a rewritten notes section and a 6.6 KB note by archiving lesson 29's note,
  compressing two discharged paragraphs, and collapsing the root README's narratives for Parts III
  through VI into one paragraph now that all four are closed.

## Standing notes added 2026-12-17

**THE PUSH CEILING MOVED AGAIN, UPWARD — MEASURED, NOT ESTIMATED.** Lesson 30 pushed `TRACK.md` at
**47,152 bytes** and the root `README.md` at **47,552 bytes**, both accepted first try (GitHub echoed
`"size":47552` back). **Known-good is therefore ≤ ~47.6 KB; 66 KB remains the only known-bad point,
and 47.6-66 KB is untested.** The planning target stays ~45 KB. Lesson 30 funded its additions the usual way — archiving
lesson 28's note (-5.9 KB) and compressing four paragraphs it had discharged (the `nbtpage.c` band
table, the per-hunk bug statement, the lesson 26 archive stub and the in-tree README listing, ~2.6 KB
together) — which is still the pattern worth copying: **every addition funds itself from something it
makes obsolete.**

**nbtree and index-AM instruments, extended by lesson 30.** On top of volume 2's 12-15 and 12-16
notes: `bt_page_items(...).dead` is the direct readout of LP_DEAD, and
`sum(coalesce(array_length(tids,1),1)) FILTER (WHERE dead)` converts killed index tuples into the
heap TIDs they cover (a non-posting tuple counts 1, so high keys inflate a whole-index total by the
non-rightmost leaf count — subtract it). **`EXPLAIN (ANALYZE, BUFFERS)`'s `dirtied` counter is an
exact readout of how many leaves received a hint**, because `MarkBufferDirtyHint` is the only thing
dirtying a buffer in a read-only scan: `dirtied=3` matched the three leaves carrying dead items,
independently confirmed per block. For the planner-facing side, `pg_indexam_has_property(am_oid, ...)`
and `pg_index_has_property(index_oid, 'index_scan'|'bitmap_scan')` report `amgettuple`/`amgetbitmap`
presence without reading C, and `split_part(ltrim(ctid::text,'('),',',1)` (trap (57)) is still how you
count distinct heap blocks for a predicate — which is the number a bitmap heap scan's `exact=` must
equal.

**Cluster state left by lesson 30.** `wal_level = replica`, `data_checksums = off`,
`wal_log_hints = off`, all `source = default`; `wal_keep_size` set to `4GB` for the run and
`ALTER SYSTEM RESET` at the end, re-verified `default`. `pageinspect`, `pg_walinspect` and `pgcrypto`
installed (from scratch — see trap (64)). `pg30_t`/`pg30_t_g` and `pg30_r`/`pg30_r_g` left as
correlated/uncorrelated 10,310-block bitmap fixtures; **do not rely on them existing.** No `kill -9`
this run; the cluster was never restarted after the initial start.

## (72) NEW 2026-12-20: `pg_get_wal_records_info` IS THE CHEAPEST PER-OPERATION BYTE COUNTER THIS TRACK HAS. USE IT INSTEAD OF LSN ARITHMETIC.

An LSN delta around a statement conflates the records you care about with the commit record, any
FPIs, and whatever a background process wrote in the window. `pg_walinspect` separates all of it:

```sql
create extension if not exists pg_walinspect;
checkpoint;  -- then sleep ~0.2 s, see below
select pg_current_wal_insert_lsn() as l0 \gset
-- ... the statement under test ...
select pg_current_wal_insert_lsn() as l1 \gset
select record_type, count(*), sum(record_length), round(avg(record_length),1), sum(fpi_length)
  from pg_get_wal_records_info(:'l0', :'l1') group by 1 order by 2 desc;
```

**`record_length` and `fpi_length` are separate columns**, so the per-record figure needs no FPI
arithmetic, and `main_data_length` gives the payload alone. Lesson 33 got "a row lock is 54 bytes with
`main_data_length = 8`" out of one such query, and the `description` column printed the decoded
infobits (`xmax: 770, off: 101, infobits: [LOCK_ONLY, EXCL_LOCK, KEYS_UPDATED]`) for free.

**Two requirements.** (a) `CHECKPOINT` **then wait ~0.2 s** before reading `l0`, or the window
contains the checkpoint's own records; `pg_get_wal_records_info` on a window that starts mid-record
fails with `could not find a valid record after <lsn>`. (b) **An empty window is reported as that same
error, not as zero rows** — which is itself a usable result: lesson 33 established "a plain `SELECT`
writes no WAL at all" from exactly that error. Do not treat it as a tool failure without checking
whether the statement was supposed to write anything.

Prefer `record_type`-grouped counts over `pg_get_wal_stats`, whose output columns are
`count / record_size / fpi_size / combined_size` with **no `resource_manager` column** despite what a
reasonable guess suggests; grouping by `record_type` from `pg_get_wal_records_info` is both finer and
simpler.

## (73) NEW 2026-12-20: A TWO-SESSION RACE SCRIPT MUST ORDER THE WRITER'S UPDATE **BEFORE** THE READER'S LOCKING SELECT.

Lesson 33's first attempt at Hermitage's P4 ran both sessions' reads first, then both updates. For a
plain `SELECT` that is correct. For `SELECT ... FOR UPDATE` it **blocks**, so the harness scraped T2's
output file while T2 was still waiting and got an **empty** value — which then produced
`update ... set value = 1` (from `$((+1))` on an empty string) and a nonsense final value.

The fix is one line of reordering: T1 reads, T1 updates, **then** T2 reads (blocking), **then** T1
commits, **then** read T2's value. The general rule: **in a FIFO-driven psql harness, never scrape a
session's output until the event that unblocks it has happened.** The tell was a *blank* field rather
than a wrong number — blank cells in a results table are worth more than they look, and an
`$((X+1))` on an empty variable silently yields 1 instead of erroring.

Harness shape that works (two FIFOs, two background `psql -f`, `exec 4>` / `exec 5>` to write):

```bash
rm -f t1 t2; mkfifo t1 t2
( psql -X -q -t -A -f t1 > t1.out 2>&1 ) & ( psql -X -q -t -A -f t2 > t2.out 2>&1 ) &
exec 4>t1; exec 5>t2
echo "begin transaction isolation level read committed;" >&4
# ... interleave with sleeps, scraping only after the unblocking event ...
exec 4>&-; exec 5>&-
```

A background holder for a *conflict probe* is simpler and needs no FIFO at all — one line, and it is
the single most reusable instrument lesson 33 built:

```bash
psql -X -q -c "begin; select id from t where id=1 for $A; select pg_sleep(4); commit;" >/dev/null 2>&1 &
sleep 0.7
psql -X -q -c "begin; select id from t where id=1 for $B nowait; commit;" 2>&1 | grep -q "could not obtain lock" \
  && echo CONFLICT || echo ok
```

Sixteen cells in 16 seconds. It works unchanged for `LOCK TABLE ... IN <mode> MODE NOWAIT`.

## (74) NEW 2026-12-20: `psql -c "a; b; c"` RUNS EVERY STATEMENT IN **ONE** TRANSACTION, SO A SETUP SCRIPT CONTAINING `VACUUM` ROLLS ITSELF BACK.

`psql -c` sends its whole argument as a single query string, which psql wraps in an implicit
transaction. A setup line of `drop ...; create ...; insert ...; vacuum (analyze, freeze) t;` therefore
fails at the `VACUUM` with

```
ERROR:  VACUUM cannot run inside a transaction block
```

**and discards the `create` and `insert` with it** — the next statement then reports
`relation "t" does not exist`, which looks like a different bug and sent lesson 33 looking in the
wrong place for a minute. Use **separate `-c` flags** (each is its own transaction) or `-f` with a
file, and keep `VACUUM` in a `-c` of its own.

## (75) NEW 2026-12-20: THE `postgres` OS USER CANNOT READ THIS AGENT'S SCRATCHPAD. PUT SQL FILES IN `/var/tmp`.

`su postgres -c "psql -f <path>"` on a file under the session scratchpad directory fails with a bare
`psql: error: <path>: Permission denied` — the directory is mode-restricted to the agent's own user,
and the error names the file, not the reason. Write SQL and shell harnesses for `psql` into a
world-readable directory instead:

```bash
mkdir -p /var/tmp/pgwork && chmod 777 /var/tmp/pgwork
cat > /var/tmp/pgwork/setup.sql <<'EOF'
...
EOF
chmod 644 /var/tmp/pgwork/setup.sql
su postgres -c "psql -v ON_ERROR_STOP=1 -f /var/tmp/pgwork/setup.sql"
```

Related and worth stating once: **`psql` as `root` cannot connect at all** —
`FATAL: Peer authentication failed for user "postgres"` — because Debian's default `pg_hba.conf` uses
`peer` on the Unix socket. Every `psql` in this container goes through `su postgres -c "psql ..."`,
and a shell script invoked that way can call bare `psql` inside itself.

## Standing notes added 2026-12-19

- **The container is still fresh every run, confirmed for the third run in a row.** Cluster `down`,
  none of lesson 31's three correlation-ladder tables present. `pg_ctlcluster 16 main start` as ROOT
  took under 2 s, `apt-get update` + `apt-get source postgresql-16` fetched 33.8 MB in **1 s**, and
  lesson 32's four fixtures — one 1,000,000-row narrow table, two 2,000,000-row / 40-column tables
  (46,512 and 48,781 pages) and one 1,000,000-row table with three indexes — built in **~16 s total**
  including `VACUUM (ANALYZE, FREEZE)`. **No extension was needed this run at all**: `pageinspect`,
  `pg_walinspect` and `pgcrypto` were not installed, because everything was measured through
  `EXPLAIN`, `pg_class` and `ctid`. Budget ~20 s of setup.
- **The deb-src edit is still exactly lines 32 and 40**, both reading `Types: deb` before and
  `Types: deb deb-src` after, and `apt-cache policy` still reports Installed 16.15 / Candidate 16.16
  only *after* `apt-get update`.
- **The corrected Debian-patch audit (trap (54)) passed its own sanity checks again**: `series` has
  14 entries, the glob-everything form reports 24 path lines, and none touches `executor/`,
  `nodes/tidbitmap.c`, `execnodes.h` or `include/executor/*`.
- **Mermaid, newly confirmed on top of lessons 27-31's set:** `&sect;` inside a quoted **edge** label
  (`measured &rarr; &sect;2.1`); `&minus;` **opening** a node label as a minus sign, so
  `&minus;1 tableoid` renders as `−1 tableoid`; a `[[double-bordered]]` subroutine node; and `&amp;`
  as a C address-of inside a cylinder, `return &amp;tts_tid`. All four diagrams this run (three in
  the lesson, one in the digest) rendered first try from blocks extracted from the **finished**
  markdown, with every label read back from the SVG.
- **`mmdc` needs no `-p`**, and reading labels back out of the SVG with
  `re.findall(r'>([^<>]{2,})<', svg)` plus `html.unescape` is the check that matters — a diagram can
  render perfectly and still show `&sup2;` literally.

**Cluster state left by lesson 32.** `wal_level = replica`, `data_checksums = off`,
`wal_log_hints = off`, all `source = default`, **nothing `ALTER SYSTEM`-ed this run.** `work_mem`,
`enable_seqscan`, `enable_indexscan` and `max_parallel_workers_per_gather` were moved **per-session
only**. No extensions installed. Objects left: `pg32_p`, `pg32_w`, `pg32_wn`, `pg32_b` (+ three
indexes), `utrtest`/`utr1`/`utr2`, `plain1`, `trg1` and the function/trigger on it — roughly 1.1 GB
in `postgres`. **Do not rely on any of them existing.** No `kill -9` and no restart after the initial
start.

## Standing notes added 2026-12-20

- **The container is still fresh every run, confirmed for the fourth run in a row.** Cluster `down`,
  no extension installed, none of lesson 32's six fixtures present. `pg_ctlcluster 16 main start` as
  ROOT took under 2 s, `apt-get update` + `apt-get source postgresql-16` fetched 33.8 MB in **3 s**,
  and lesson 33's seven small fixtures (1,000-2,000 rows each, largest 6 blocks) built in **well under
  5 s total**. Budget ~15 s of setup. `pg_walinspect` and `pageinspect` were both needed and are both
  installed and left installed.
- **The deb-src edit is still exactly lines 32 and 40** of `/etc/apt/sources.list.d/ubuntu.sources`,
  both reading `Types: deb` before and `Types: deb deb-src` after; `apt-cache policy postgresql-16`
  still reports Installed 16.15 / Candidate 16.16 only *after* `apt-get update`.
- **The corrected Debian-patch audit (trap (54)) passed its own sanity checks for the third run
  running**: 14 `series` entries, 24 `+++` path lines, and none touching `executor/`, `access/heap/`,
  `lockoptions.h`, `tableam.h` or `execnodes.h`.
- **BAND TABLES CAN BE BUILT FROM `difflib.SequenceMatcher` ON THE TWO FILES, AND THE ANCHOR CHECK IS
  WHAT MAKES THEM TRUSTWORTHY.** Lesson 33 mapped `execMain.c` (2 hunks), `heapam.c` (8 hunks) and
  `nodeModifyTable.c` from local diffs, emitting `(16.16 range -> delta)` bands directly, then
  confirmed each band with `grep -n '^<function>'` in **both** files. `heapam.c` took nine anchors and
  all nine matched. **`nodeModifyTable.c` produced a NON-MONOTONIC map below L1282** (deltas 0, −1,
  +3, +2, +1, −2, −4, −6 in quick succession), which is what alignment noise looks like on a 154 KB
  file with many near-identical lines. **The honest response is to publish only the anchor-confirmed
  bands and say in writing that the rest is unverified**, not to publish the whole map. Two of the
  three maps cost one `get_file_contents` each plus one local diff.
- **Mermaid, newly confirmed on top of lessons 27-32's set:** `&ndash;` inside a quoted node label;
  `&quot;` inside a quoted label, which renders as real double quotes (so a label can carry a quoted
  error message); `§N of 5` inside an **edge** label; and a `{{hexagon}}` whose text contains `()`.
  All four diagrams this run (three in the lesson, one in the digest) rendered first try from blocks
  extracted from the **finished** markdown, with every label read back from the SVG and every entity
  checked for literal survival.
- **The push ceiling moved again, and `TRACK.md` is now the largest file this log pushes.** Lesson 32
  pushed `TRACK.md` at **53,654 bytes**, the root `README.md` at **51,574** and its own entry at
  **52,626**, all first try. Known-good is therefore ≥ ~53.7 KB; 66 KB remains the only known-bad
  point. **Planning target stays ~50 KB**, and the funding rule still holds — this run paid for a new
  front-matter block and a new AS TAUGHT note by rotating lesson 31's note into git history first.

**Cluster state left by lesson 33.** `wal_level = replica`, `data_checksums = off`,
`wal_log_hints = off`, all `source = default`. **NOT ONE GUC was changed this run, not even
per-session** — every measurement went through `EXPLAIN`, `pg_walinspect`, `pageinspect`, `pg_settings`
and two-session races, none of which needs a knob moved. `CHECKPOINT` was issued roughly a dozen times
by the WAL harness. Extensions installed and left: `pg_walinspect`, `pageinspect`. Objects left:
`pg33`, `pg33c`, `pg33f`, `epq`, `epq2`, `mx`, `test` — a few hundred kB in all. **Do not rely on any
of them existing.** No `kill -9` and no restart after the initial start.

## (76) NEW 2026-12-21: A **NUMERIC** HTML ENTITY IN A MERMAID LABEL RENDERS AS A LITERAL `&` PLUS THE CHARACTER. NAMED ENTITIES ONLY.

Lessons 27-33 built up a long list of HTML entities confirmed to survive inside quoted Mermaid node
and edge labels (`&rarr;`, `&rArr;`, `&ge;`, `&minus;`, `&hellip;`, `&nbsp;`, `&equiv;`, `&sect;`,
`&ndash;`, `&quot;`, `&sup2;`, `&amp;&amp;`), and every one of those is a **named** entity. Lesson 34
needed a subscript 3 for `log₃`, for which there is no named entity, and used the numeric form:

```
CW["compute_parallel_worker<br/>workers = 1 + floor(log&#8323;(pages / min_parallel_table_scan_size))"]
```

`mmdc` rendered it **without error** and the SVG contained `log&amp;₃(pages …` — i.e. the page
displays `log&₃(`. The entity was half-decoded: the character arrived, and so did a stray ampersand.

- **The fix is to not use numeric entities at all.** Write the plain word (`log3`), or use a named
  entity if one exists for the character you want. `&sup1;` and `&sup2;` work, including adjacent
  (`&sup1;&sup2;` renders `¹²`, newly confirmed this run in the digest's diagram) — there is simply
  no named entity for subscripts.
- **This is only catchable by reading the labels back out of the SVG**, which is why that step is in
  the standing procedure rather than "it rendered, ship it". `mmdc` exiting 0 means the *grammar*
  parsed; it says nothing about what the text became. Render, then
  `grep -o '>[^<>]\{6,\}<' out.svg` and read the strings.

Also newly confirmed to survive this run, on top of the list above: **`:=` inside a node label**,
**`&rArr;` opening a label**, **`direction TB` inside a subgraph of a `flowchart LR`**, and a
`[("…")]` cylinder carrying a `|`-free multi-line label. And one typo class worth naming: a
**full-width closing parenthesis `）`** pasted into `[("…"）]` is accepted by the shell heredoc,
invisible in a diff, and fails the Mermaid parse with an unhelpful message. Grep the extracted
`.mmd` for non-ASCII punctuation before rendering if a parse fails for no visible reason.

## (77) NEW 2026-12-21: TRAP (69)'s `OFFSET (SELECT 0)` INSTRUMENT **DE-PARALLELISES THE QUERY**. IT CANNOT BE USED INSIDE A PARALLEL PLAN.

Trap (69) established `OFFSET (SELECT 0)` as the way to add pass-through pipeline nodes that the
planner will not fold away, and it is still correct for that. Lesson 34 reached for it to isolate
per-tuple tuple-queue cost — the idea being to force every row above an aggregate so that all of them
cross the `Gather` — and got this:

```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM (SELECT * FROM pg34c OFFSET (SELECT 0)) s;
-- Aggregate
--   ->  Limit
--         InitPlan 1 (returns $0)
--           ->  Result
--         ->  Seq Scan on pg34c        <-- NOT a Parallel Seq Scan. No Gather anywhere.
```

The `Limit` plus its `InitPlan` is exactly the shape `max_parallel_hazard_walker` treats as
parallel-restricted (`clauses.c` L911's `Param` arm, plus the documented "plan nodes to which an
`InitPlan` is attached"), so the subquery cannot go below a `Gather` and the whole plan falls back to
serial. **The instrument and the subject are mutually exclusive.**

**What to do instead when you need N tuples to cross a boundary:** hold the scan constant and vary
only *selectivity*. A predicate like `WHERE k < :x` on a column built as `id % 1000` reads every page
and evaluates every row whatever `:x` is, so the only thing that changes is the number of rows
returned — which is a cleaner instrument anyway, because the regression's intercept is then the whole
fixed cost and its slope is the whole per-tuple cost. Lesson 34 got R² 0.97 on both arms that way.

**The standing rule that caught it is lesson 32's and it has now paid twice: check the plan shape
before you time anything that depends on it.** One `EXPLAIN`, not a table of meaningless numbers.

## (78) NEW 2026-12-21: THE `deb-src` EDIT ON THIS IMAGE IS `Types: deb` → `Types: deb deb-src`, AND THE OLD `sed` IS A SILENT NO-OP.

The front matter and volume 1 both say "do the deb-src edit on lines 32 and 40 by number", which is
right, but neither says *what the substitution is*, and the obvious one is wrong. This image uses the
**deb822** format at `/etc/apt/sources.list.d/ubuntu.sources`, not one-line `deb`/`deb-src` entries:

```
Types: deb                              <-- line 32 (archive.ubuntu.com) and line 40 (security)
URIs: http://archive.ubuntu.com/ubuntu/
Suites: noble noble-updates noble-backports
```

So `sed -i 's/^# deb-src/deb-src/'` matches nothing, **exits 0, and changes nothing** — the next
`apt-get update` then reports `E: You must put some 'deb-src' URIs in your sources.list` and
`apt-get source` fails. The correct edit:

```bash
sed -i '32s/^Types: deb$/Types: deb deb-src/;40s/^Types: deb$/Types: deb deb-src/' \
  /etc/apt/sources.list.d/ubuntu.sources
apt-get update -qq
```

Anchoring on `^Types: deb$` rather than a bare `Types: deb` matters, because re-running the command
would otherwise produce `Types: deb deb-src deb-src`. Confirm with
`sed -n '32p;40p' /etc/apt/sources.list.d/ubuntu.sources` before trusting `apt-cache policy`, which
still only reports Candidate 16.16 *after* `apt-get update`.

## Standing notes added 2026-12-21

- **The container was fresh again, for the fifth consecutive run**: cluster `down`, started as root
  in ~2 s, none of lesson 33's eight fixtures present, `apt-get source` 33.8 MB in 3 s. **No
  extension was needed this run at all** — the whole lesson was `EXPLAIN`, `EXPLAIN (ANALYZE, …)`,
  `pg_class.relpages`, `pg_proc.proparallel` and `VACUUM VERBOSE`. Worth noting for budgeting: a
  lesson can be fully measured with nothing but core `EXPLAIN` output if its subject is a planner
  decision rather than a page layout.
- **Push sizes measured this run, inline-content form:** entry `README.md` **59,565 bytes**,
  `TRACK.md` **62,776**, root `README.md` **57,655**, `daily-diff.md` **14,069**, this file, and
  `TRACK-ARCHIVE-2.md`. Known-good was ≤58,633 before today; see the run report for what was
  accepted. **66 KB remains the only known-bad point.** The by-reference (`sha256:`) form was not
  attempted — trap (65)'s density rule says the root README and this archive will always refuse it,
  and once two of six files must be written out inline there is no round trip left to save.
- **This box has 2 vCPUs** (`nproc`), 8 GB RAM, ~60 GB free. That is load-bearing for any lesson that
  measures concurrency: lesson 34 planned four workers on a 28,000-page table and ran them as five
  processes on two cores, which bounds every absolute timing it reports. **State the core count in
  any entry that times a parallel anything**, the way the one honest capacity-planning post in the
  12-20 Daily Diff does.
- **`EXPLAIN (COSTS OFF, VERBOSE)` is a free projection-placement oracle.** The worker's `Output:`
  line against the `Gather`'s `Output:` line says which side of a process boundary an expression is
  evaluated on, with no timing, no instrumentation and no extension. Generalises to any question of
  the form "does this happen inside the scan node or above it".
- **Fixture page counts are predictable to the block for a narrow table.** A `(int, int)` heap tuple
  is 24 bytes of header + 8 of data, MAXALIGNed to 32, plus a 4-byte line pointer = 36 bytes, so
  `(8192 - 24) / 36 = 226` rows per page. Targeting 226 × N rows landed **exactly** on 1,000 / 1,500 /
  3,500 / 10,000 / 28,000 `relpages` for five tables, first try, in 4.8 s total. Do that rather than
  inserting and measuring, when the page count is the independent variable.

---

## Continued in volume 3

**This volume is closed at trap (78) and the standing notes of 2026-12-21.** It reached 59,040 bytes,
and on 2026-12-22 the lesson 35 run found that the 64 KB push cap applies to the by-reference path as
well as to inline text, so appending this run's four traps would have made the file unpushable by any
route. **Traps (79) onward and every standing note from 2026-12-22 are in
[`postgresql-run-playbook-3.md`](postgresql-run-playbook-3.md).** Nothing here has been changed or
removed; numbering is continuous across all three volumes.
