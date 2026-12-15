# PostgreSQL Track — Run Playbook, Volume 2

**Continuation of [`postgresql-run-playbook.md`](postgresql-run-playbook.md), started 2026-12-15 by
the lesson 28 run. Numbering is continuous across the two volumes: volume 1 holds (1)-(53) and
everything about the container and the tools, volume 2 holds (54) onward.** Read volume 1 first; it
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

**Cluster state left by lesson 28, unchanged from lesson 27's reset.** `wal_level = replica`,
`data_checksums = off`, `wal_log_hints = off`, all `source = default`; **nothing was
`ALTER SYSTEM`-ed this run.** Any lesson that turns on checksums or `wal_log_hints` changes every
FPI figure in lessons 27 and 28 and must say which it changed (volume 1 trap (46)).
