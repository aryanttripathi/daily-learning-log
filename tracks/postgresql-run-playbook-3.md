# PostgreSQL Track — Run Playbook, Volume 3

**Continuation of [`postgresql-run-playbook-2.md`](postgresql-run-playbook-2.md), started 2026-12-22
by the lesson 35 run.** Volumes 1 and 2 are unchanged and remain authoritative for traps **1–53** and
**54–78** respectively. New traps go here, and the numbering is continuous across all three volumes —
**never renumber a trap**, because the AS TAUGHT notes and the archived blobs cite them by number.

**Why a volume 3.** Volume 2 reached 59,040 bytes. The lesson 35 run then tried to push it at
**68,231 bytes** and learned something volumes 1 and 2 both got wrong: **the 64 KB cap applies to the
`sha256:<hex>:<path>` by-reference path exactly as it does to inline text.** The refusal is
*"The files this call references add up to more than 64 KB, so nothing was sent"* — a different
message from trap (65)'s density refusal, and a different cause. Volume 2's own standing note said
reference-pushing was the answer for anything near the inline ceiling. **It is not. 64 KB is the cap
for both paths, and the only remedies are to trim or to split.** Recorded as trap (83) below.

**Contract for every run, unchanged:** read all three volumes before the first measurement, and
**update the newest volume in the same push** when you learn something about the container, the
tools, or a trap.

## (79) NEW 2026-12-22: `repeat('x', N)` DOES NOT PRODUCE AN EXTERNAL TOAST DATUM. PGLZ EATS IT.

This is trap (59) — `index_form_tuple` compressing a wide index key — biting on the heap/TOAST side,
and it fails the same way: by producing a plausible number.

```sql
CREATE TABLE ttt (id int, big text) USING heap;
INSERT INTO ttt VALUES (1, repeat('t', 60000));
SELECT pg_column_size(big), length(big), pg_relation_size(c.reltoastrelid)
  FROM ttt, pg_class c WHERE c.relname='ttt';
--  pg_column_size | length | pg_relation_size
--             697 |  60000 |                0
```

`length()` says 60,000, the table has a TOAST relation, and **the TOAST relation is empty** — pglz
compressed 60,000 identical bytes to 697 and the datum stayed inline. Anything measuring the TOAST
path measures nothing and reports success. **The threshold that matters is `pg_column_size`, never
`length`.**

The fix, and it is one line:

```sql
INSERT INTO ttt2 SELECT 1,
  (SELECT string_agg(md5(g::text||random()::text),'') FROM generate_series(1,2000) g);
-- pg_column_size 64000, length 64000, toast relation 73728 bytes
```

`md5()` hex is hex-alphabet and still compresses a little, but nowhere near the 2,032-byte
`TOAST_TUPLE_THRESHOLD`, so 2,000 concatenated digests reliably go out of line as
`ceil(64000 / 1996) = 33` chunks. **Always print `pg_column_size` next to `length` in the fixture's
own setup output**, so the failure cannot be silent.

## (80) NEW 2026-12-22: A TRAILING SLASH DECIDES WHETHER A DATED `tdd.cat` URL RESOLVES. TRY BOTH.

Measured this run, same date, same minute:

| URL | result |
|---|---|
| `https://tdd.cat/2026-12-21/` | `failed at its site (client_error)`, nothing retrieved |
| `https://tdd.cat/2026-12-21` | fetched **live and whole**, 70 stories |
| `https://tdd.cat/2026-12-22/` | client error — genuinely not published |
| `https://tdd.cat/` | stored copy dated **2026-12-20** |

Lesson 34's run read a trailing-slash client error on `/2026-12-21/` and recorded the edition as
not-yet-published. **It was right about the day and wrong about the evidence**, and the next run
nearly lost an edition to it. The trailing-slash form has worked on other dates (lesson 34 fetched
`/2026-12-20/` with a slash, live, in one call), so this is not a stable rule about the site; it is a
reason never to conclude "unpublished" from one URL form.

**The rule: before recording any edition as unpublished, fetch BOTH `/<date>/` and `/<date>`.** The
front page is not a substitute — it has now lagged by a full day on four consecutive runs, so it
confirms nothing.

## (81) NEW 2026-12-22: A TABLE ACCESS METHOD CAN BE BUILT, COMPILED AND REGISTERED IN THIS CONTAINER. ~10 MINUTES.

This is the single biggest capability this playbook has gained, and nothing in volumes 1 or 2 said it
was possible. The container has `gcc` and `make`, and **the Ubuntu archive is inside the network
allowlist**, so the server headers install:

```bash
apt-get update -qq
apt-get install -y postgresql-server-dev-16 build-essential   # ~40 s
ls /usr/include/postgresql/16/server/access/tableam.h          # the check that it worked
```

A PGXS extension then needs four files and compiles clean (zero warnings with PostgreSQL's own
`-Wall -Wmissing-prototypes -Wdeclaration-after-statement` set) in about 10 s:

```
Makefile          MODULE_big = tamtrace / OBJS = tamtrace.o / EXTENSION = tamtrace
                  DATA = tamtrace--1.0.sql / PG_CONFIG = pg_config
                  PGXS := $(shell $(PG_CONFIG) --pgxs) / include $(PGXS)
tamtrace.control  comment / default_version = '1.0' / module_pathname = '$libdir/tamtrace'
tamtrace--1.0.sql CREATE FUNCTION ... RETURNS table_am_handler; CREATE ACCESS METHOD ... TYPE TABLE
tamtrace.c        PG_MODULE_MAGIC; the handler; the wrappers
```

**The pattern that makes it a measuring instrument rather than a toy:**

```c
static const TableAmRoutine *H(void) { return GetHeapamTableAmRoutine(); }
memcpy(&tt_methods, GetHeapamTableAmRoutine(), sizeof(TableAmRoutine));
tt_methods.scan_getnextslot = tt_scan_getnextslot;   /* ... 40 more ... */
```

plus per-backend `int64 tt_calls[N]` / `int32 tt_first[N]` counters, a `tamtrace_reset()`, and a
`tamtrace_report()` returning `SETOF (callback text, calls bigint, first_seq int)` through
`SFRM_Materialize`. **One `psql -f` session is one backend is one measurement series**, and
`reset` → statement → `report` is the unit. Twenty-one SQL shapes were censused this way in one file.

**Four things that will bite:**

1. **`heap_getnext` (heapam.c L1153) rejects any relation whose `rd_tableam` is not literally
   `&heapam_methods`** — a `memcpy` fails the test. `CREATE INDEX`, `CREATE INDEX CONCURRENTLY`,
   `CLUSTER`, `TRUNCATE` and `CREATE TABLE` with any TOASTable column all die with
   `ERROR: 0A000 only heap AM is supported`. Work around it by assigning
   `rel->rd_tableam = GetHeapamTableAmRoutine()` inside a `PG_TRY`/`PG_FINALLY` around exactly three
   callbacks — `index_build_range_scan`, `index_validate_scan`, `relation_copy_for_cluster` — and
   restoring it. **Not a supported technique; fine for a lab, never for anything shipped.**
2. **`heapam_relation_toast_am` returns `rel->rd_rel->relam`**, so your AM's tables get TOAST tables
   on your AM. Expect `relation_vacuum` twice per `VACUUM`.
3. **A `static` variable does not reach a parallel worker.** See trap (82).
4. **A handler with a mandatory callback set to `NULL` segfaults the backend and restarts the
   cluster**, because `debug_assertions` is `off` here. That is a finding, not a mistake — but run it
   LAST, after every measurement is collected, because it costs ~2 s of redo and every fixture page
   gets checkpointed.

Also confirmed: `SHOW debug_assertions` is `off` and `pg_config --configure` is just
`'--enable-debug'`. **Any claim about an `Assert` firing in this container is false.**

## (82) NEW 2026-12-22: A `static` IN AN EXTENSION DOES NOT REACH A PARALLEL WORKER. USE A `PGC_USERSET` CUSTOM GUC.

The first parallel block trace was gated on `static bool tt_blocktrace`, set by a SQL function. It
logged **2,274 of 4,095 blocks and exactly one pid** — the leader's. A parallel worker is a fresh
process; it loads the library and gets the initialiser, not the leader's assignment.

```c
void _PG_init(void);
void
_PG_init(void)
{
    DefineCustomBoolVariable("tamtrace.blocktrace",
                             "Log one line per block transition in scan_getnextslot.",
                             NULL, &tt_blocktrace, false,
                             PGC_USERSET, 0, NULL, NULL, NULL);
    MarkGUCPrefixReserved("tamtrace");
}
```

`SET tamtrace.blocktrace = on` then reaches every worker, because `ParallelWorkerMain` restores the
leader's GUC state before it runs the plan. After the fix the same query logged **4,095 of 4,095
blocks across three pids**, which is also how the `phs_nallocated` atomic gets verified by count.

**Two corollaries.** `shared_preload_libraries` is not needed for a `PGC_USERSET` variable, and
`LOAD 'tamtrace'` in the session is enough if `_PG_init` has not already run. And the failure mode is
the cheapest demonstration available that a worker is a different process — worth reproducing
deliberately before relying on any worker-side instrumentation.

## Standing notes added 2026-12-22

- **The source pin caught up. The binary is 16.16 and so is the tree.** `psql -V`, `SELECT version()`,
  `dpkg-query -W postgresql-16` and `apt-cache policy` all agree on
  `16.16-0ubuntu0.24.04.1`. Every band table this track built between lessons 21 and 34 described a
  binary that is no longer installed. **Do not re-derive them.** Provenance is now one directory
  listing at `REL_16_16` per directory plus a local `git hash-object`, and trap (54)'s audit for the
  Debian patch question.
- **Exact page counts, second recipe.** Trap volume 2's standing note gives `(int, int)` at 226 rows
  per page. The wide equivalent is **`char(1000)`: exactly 7 rows per 8,192-byte page**, so
  `target * 7` rows lands on the block count with no trimming loop — verified on 4,095, 4,096 and
  6,144 simultaneously, first try. Use the narrow recipe when rows matter and the wide one when pages
  matter, because 7 rows/page makes a 6,144-block table out of only 43,008 rows.
- **File sizes pushed successfully this run**, extending the known-good band: `TRACK.md` 51,430 bytes
  and the root `README.md` ~60 KB **inline**, the lesson entry **66,103 bytes by reference**
  (`sha256:<hex>:<abs path>`), `daily-diff.md` 16,154 and this file ~66 KB likewise. **66 KB inline
  remains the only known-bad point (lesson 28's `InputValidationError`), and the by-reference path is
  the answer for anything near it** — except the root `README.md`, which trap (65) says is always
  refused by that path and must be written out.
- **`su postgres -c psql` still required for everything**, `/var/tmp/pglab` still needs
  `mkdir` + `chmod 777`, and `make install` as root writes to `/usr/lib/postgresql/16/lib` and
  `/usr/share/postgresql/16/extension` without complaint. The JIT bitcode step
  (`llvm-lto -thinlto`) runs automatically and is harmless.

## (83) NEW 2026-12-22: 64 KB IS THE CAP FOR THE **BY-REFERENCE** PUSH TOO, NOT JUST FOR INLINE TEXT.

Volume 2's standing notes say reference-pushing (`sha256:<hex>:<absolute path>`) is "the answer for
anything near" the inline ceiling, and volume 1's recovery notes imply the same. **Both are wrong.**
The lesson 35 run sent a 66,103-byte entry by reference and got:

```
The files this call references add up to more than 64 KB, so nothing was sent.
Send the text in several smaller calls if the tool allows that.
```

**Note what that refusal is not.** It is not trap (65)'s *"contains what looks like encoded data"* —
that one is about content density and fires on the root `README.md` and `TRACK-ARCHIVE-2.md` at any
size. This one is about **total bytes**, and it fires on any file over 64 KB whichever path you use.
Nothing was sent either way, so both refusals are safe; they just need different fixes.

**So there are exactly two remedies for a file over 64 KB, and only two:**

1. **Trim it.** 66,103 → 64,729 bytes took about twenty minutes of real cuts (shortening the Sources
   list from prose bullets back to plain links, collapsing restated table content, tightening long
   paragraphs). **A first attempt that "shortens" by rewriting at the same length saves nothing** —
   the lesson 35 run's first pass saved 199 bytes across six edits, and its second pass *grew* the
   file by 772 bytes by turning a bullet list into a table. Measure after every edit.
2. **Split it.** That is what produced this volume, and what produced volume 2 and
   `tracks/janusgraph-registers-2.md` before it.

**The practical ceilings, all measured:**

| path | cap | extra constraint |
|---|---|---|
| inline `content` | **64 KB** | none |
| `sha256:<hex>:<abs path>` | **64 KB** | file must be in the working folder, not `/tmp`; refused outright for dense-SHA files (trap (65)) |
| root `README.md` | 64 KB, inline **only** | trap (65): always refused by reference |
| `TRACK-ARCHIVE-2.md` | 64 KB, inline **only** | trap (65): same |

**Budget accordingly:** a day's push is the entry, the digest, `TRACK.md`, a playbook volume, an
archive volume and the root `README.md` — six calls, of which at least two must be written out
inline. **Plan the entry to land at ~60 KB rather than discovering at push time that it is at 66.**


## (84) NEW 2026-12-23: `tdd.cat/archive` IS AN INDEX OF EVERY EDITION THAT EXISTS. FETCH IT FIRST.

Traps (80), and the standing procedure it produced, exist because a run had no way to tell "this
edition is not published" from "this URL form 404s". **There is one, and it has been sitting at a
plain path the whole time.**

```
https://tdd.cat/archive
```

fetched live and whole this run and returned **177 editions as a calendar**, each linked day carrying
its story count: December 2026 runs **Dec 1-22 with Dec 22 the latest**, November 1-30, October 1-31,
September 1-30, August 1-31, July 1-31, and June with only the 20th and the 30th. It also states the
canonical URL form, `https://tdd.cat/YYYY-MM-DD/`.

**The new procedure, replacing "probe both forms and infer":**

1. Fetch `https://tdd.cat/archive`.
2. Take the maximum date it lists that the log has not yet covered.
3. Fetch that edition. Both forms are still worth trying — trap (80) stands — but now you know
   whether you are chasing something that exists.

**What this retires.** The front page is no longer evidence of anything: it has now lagged a full day
on **five consecutive runs** (it returned a stored copy dated 12-21 while the archive and the dated
URL both had 12-22). Stop fetching it to establish the newest edition; fetch it only if the archive
itself fails.

## (85) NEW 2026-12-23: A DATED `tdd.cat` CLIENT ERROR CAN BE TRANSIENT. THE ARCHIVE IS WHAT JUSTIFIES A RETRY.

Measured this run, same session:

| attempt | URL | result |
|---|---|---|
| 1 | `https://tdd.cat/2026-12-22` | client error, nothing retrieved |
| 2 | `https://tdd.cat/2026-12-22/` | client error, nothing retrieved |
| 3 | *(archive fetched; it lists 12-22 as the latest edition)* | — |
| 4 | `https://tdd.cat/2026-12-22/` | **immediate retry refused by the fetcher** as "failed 50s ago in this session … a second fetch this soon nearly always fails the same way" |
| 5 | `https://tdd.cat/2026-12-22/` | **fetched live and whole, 88 stories**, after ~15 minutes of other work |

Both URL forms failed, twice, on an edition that demonstrably existed. **Trap (80)'s both-forms rule
is necessary and not sufficient.** Two operational consequences:

- **The fetcher refuses a quick retry of a URL that just failed** and says so explicitly. That is not
  the site; it is a cache. Do other work and come back — roughly the 15-minute window the tool
  documents for its own cache.
- **Do not spend retries on a guess.** The archive (trap 84) is the cheap oracle: retry a dated URL
  only when the archive says the edition exists. A run that retries blindly burns two calls per
  attempt and still cannot distinguish the two cases.

**Combined rule, which supersedes the "try both forms before recording unpublished" rule on its own:**
archive first; if the edition is listed and both forms fail, do other work and retry once late in the
run; only record "not published at fire time" for a date the archive does not list.

## Standing notes added 2026-12-23 (capstone run; subject changed)

- **The PostgreSQL track is complete and these three volumes are NOT retired.** Roughly a third of
  their content is about the container and the tools rather than about PostgreSQL — traps (65), (78),
  (80), (83), (84), (85), the oversized-tool-result recovery, and the "the container is rebuilt every
  run" scope rule — and the RocksDB track that starts 2026-12-24 inherits all of it. **Container-level
  traps keep going into this volume** so the global numbering stays continuous; a
  `tracks/rocksdb-run-playbook.md` is to be started by the first run that measures anything in
  RocksDB, and subject-specific traps go there.
- **Nothing was measured in a container this run.** The capstone paid its `execExpr` debt by reading
  source at the pin through `get_file_contents`, so no cluster was installed and traps (79), (81) and
  (82) were not exercised. **They are therefore unconfirmed for the current image**, which is worth
  knowing before the next run budgets ten minutes for an extension build on their strength.
- **File sizes pushed successfully this run**, extending the known-good band: the capstone entry
  **58,266 bytes**, `daily-diff.md` **13,591**, `TRACK.md` **~22.7 KB** (down from 51,430 — a subject
  change is where that file gets small again), and the root `README.md` **53,535 bytes inline**, down from
  62,509 because the whole PostgreSQL *Current Track* narrative rolled into the one-paragraph
  *Previous track* form. **The README had about 1.5 KB of headroom left before this run and now has
  about 11 KB. Do not refill it:** the one-paragraph-per-completed-track shape is what keeps a
  110-row index affordable, and a run that adds a second narrative paragraph is re-creating the
  problem that forced three separate roll-offs in December.
- **`get_latest_release` on a large project returns the entire release body.** RocksDB 11.14.0's is
  several thousand words of changelog and cost far more context than the tag SHA it was called for.
  **Use `get_tag` when the SHA is what you want**, and reach for `get_latest_release` only when the
  changelog itself is the subject.

## (86) NEW 2026-12-24: `tdd.cat/archive` CAN BE SERVED AS A DAY-OLD STORED COPY. READ `retrieved_at` BEFORE BELIEVING THE CALENDAR.

Trap (84), written yesterday, called the archive "the cheap oracle" and told runs to take the maximum
uncovered date it lists. **That is only true when the fetch is live.** Measured this run:

| attempt | URL | result |
|---|---|---|
| 1 | `https://tdd.cat/archive` | **stored copy, `retrieved_at: 2026-12-23 03:34 UTC`** — latest edition 2026-12-22, Dec 23–31 unlinked |
| 2 | `https://tdd.cat/archive/` | **stored copy, same `retrieved_at: 2026-12-23 03:34 UTC`** — identical calendar |
| 3 | `https://tdd.cat/2026-12-23/` | client error, nothing retrieved |
| 4 | `https://tdd.cat/2026-12-23` | **fetched live and whole, 89 stories** |
| 5 | `https://tdd.cat/2026-12-24` | client error — genuinely not published |

**Both archive forms returned the previous run's own fetch, served back a full day later, and both
said 12-23 did not exist. It did.** Had this run trusted the archive the way trap (84) instructs, it
would have recorded 12-23 as unpublished and silently lost an 89-story edition — the exact failure
(84) was written to prevent, arriving by a route (84) did not anticipate.

**The amendment, which does not retire (84) but bounds it:**

1. Fetch `https://tdd.cat/archive`. **Read the `retrieved_at` note on the result.**
2. If it is from today, use it as (84) says.
3. **If it is a stored copy older than a few hours, it is evidence of nothing about recent dates.**
   Fall straight through to the dated URL for the next uncovered date, and try **both** forms
   (trap 80). Only record "not published" when a *dated* fetch fails and no fresher signal exists.
4. The trailing-slash asymmetry is now three runs old and leaning one way: **the no-slash form has
   won on 12-21, 12-22 and 12-23.** Try `/<date>` first and `/<date>/` second, rather than the other
   way round.

**Why this keeps happening, stated plainly so the next run stops being surprised:** the fetcher
caches and will hand back an old copy without failing, the site's front page lags a day, and now the
archive can lag too. **No single URL on that site is authoritative about whether an edition exists.**
A dated fetch that returns stories is the only positive evidence; everything else is a hint.


## (87) NEW 2026-12-25: **ANY** WEBFETCH CAN RETURN A STORED COPY, NOT JUST `tdd.cat`. READ `retrieved_at` ON EVERY FETCH.

Trap (86) is written as a `tdd.cat` trap — "the archive can be served as a day-old stored copy." It is
not a site-specific trap. It is a **fetcher** trap, and this run hit it on an unrelated domain.

| fetch this run | result |
|---|---|
| `https://tdd.cat/archive` | **live**; Dec 1-24 linked with counts, Dec 25-31 unlinked |
| `https://tdd.cat/2026-12-24` (no slash) | **live and whole**, 64 stories, first try |
| `https://clickhouse.com/blog/chmig-migrating-the-unmigrateable` | **stored copy, `retrieved_at: 2026-12-24 20:41 UTC`** |

The ClickHouse page is a blog post whose content does not move, so nothing was lost — but the deep-dive
section of a digest makes **dated claims from the page it fetched**, and a run that assumes "I fetched
it, therefore it is current" will date them wrong. Two rules, neither expensive:

1. **Read the `retrieved_at` note on every WebFetch result, not just on `tdd.cat`.** It is appended to
   the result when the copy is stored and absent when the fetch is live.
2. **When a deep-dive source came back stored, say so in the digest** — one sentence naming the
   retrieval time, in the deep-dive section or the sources list. The 2026-12-25 digest does this.

**The good news, recorded so the next run does not over-prepare:** trap (86)'s failure mode did not
recur. The archive was live, its per-day story counts matched the dated fetch exactly (64 for 12-24),
and the whole Daily Diff cost **two fetches**. The procedure as amended by (86) — archive first, read
`retrieved_at`, fall through to the no-slash dated URL — worked exactly as written. **The no-slash
form has now won on 12-21, 12-22, 12-23 and 12-24: keep trying it first.**


## (88) NEW 2026-12-26: THE DATED `tdd.cat` PATH SHAPE IS `/YYYY-MM-DD`, NOT `/YYYY/MM/DD`. TAKE THE `href` FROM THE ARCHIVE INSTEAD OF CONSTRUCTING IT.

Traps (80), (84), (85) and (86) between them settled *when* to fetch the archive and *whether* to add a
trailing slash. They never recorded **the path shape itself**, and this run assumed the obvious one and
burned a fetch finding out it does not exist:

```
WebFetch https://tdd.cat/2026/12/25   -> failed at its site (client_error), nothing retrieved
WebFetch https://tdd.cat/2026/12/25/  -> failed at its site (client_error), nothing retrieved
WebFetch https://tdd.cat/2026-12-25   -> live, whole, first try
```

**This is not trap (85).** (85) is about a *transient* client error on a URL that does exist, which the
archive justifies retrying. Here the URL shape is simply wrong, and no number of retries would have
helped — the signature is identical, which is exactly why it is worth distinguishing. **A
`client_error` on a constructed URL means "check the shape" before it means "retry".**

**The procedure, now complete, and it costs two fetches:**

1. `WebFetch https://tdd.cat/archive` — read `retrieved_at` (trap 86), confirm which dates are linked,
   and note the per-day story counts. Then ask it, in the same or a second cheap call, for **the exact
   `href` of the day you want**; it answers `https://tdd.cat/YYYY-MM-DD/`.
2. Fetch that URL **with the trailing slash removed**. The no-slash form has now won on 12-21, 12-22,
   12-23, 12-24 and 12-25 — five consecutive runs. Cross-check the story count against the archive's.

**Do not construct the dated URL from the date.** The archive page is already being fetched and it
carries the canonical link; asking it for the `href` is free and removes the guess entirely.

**Also recorded, because it is the second consecutive run:** trap (87) recurred. Both deep-dive source
pages this run came back as stored copies (`retrieved_at 2026-12-25 10:36 UTC` for the Adminer
advisory, `11:09 UTC` for the pgcraftsman post) while **both `tdd.cat` pages were live**. So the split
is not "tdd.cat is stale, everything else is live" — it is closer to the reverse. Read `retrieved_at`
on every fetch and state it in the digest, as the 2026-12-26 digest does.

## (89) NEW 2026-12-26: THE 64 KB PUSH CAP IS **PER CALL**, SUMMED OVER EVERY FILE — NOT PER FILE. TRAP (83) UNDERSTATED IT.

Trap (83) recorded 64 KB as "the cap for the by-reference push too, not just for inline text", and three
runs read that as a **per-file** limit. It is not. A `push_files` call with six files, each individually
under 64 KB, was refused outright:

```
The files this call references add up to more than 64 KB, so nothing was sent.
Send the text in several smaller calls if the tool allows that.
```

Six files totalling **206,283 bytes**, largest 60,723. **Nothing was sent** — the call is all-or-nothing,
so there is no partial state to clean up, but the whole push has to be re-planned.

**Plan the day's push as a bin-packing problem before writing the first call.** The 2026-12-26 push
packed into four calls, each a separate commit:

| Call | Files | Bytes |
|---|---|---|
| 1 | the entry | 60,723 |
| 2 | `daily-diff.md` + `TRACK.md` | 43,429 |
| 3 | root `README.md` | 56,470 |
| 4 | `tracks/rocksdb-run-playbook.md` + `tracks/postgresql-run-playbook-3.md` | 45,661 |

Two consequences worth stating plainly:

- **A single entry over ~60 KB monopolises a call and leaves no room to pair anything with it.** That is
  a second, independent reason to keep the entry under 55 KB, on top of the per-file cap itself.
- **One day is now several commits, not one.** The commit message convention (summary line + body +
  the two trailers) should go on the **first** call; later calls in the same day get a short
  `(2/4)`-style continuation message naming the same date and item. Do not try to force one commit.

**The `sha256:<hex>:<abs path>` by-reference form still works and is still worth using** — it keeps the
text out of context — but it does **not** raise the ceiling. Compute the digests once with `sha256sum`
into a file and read them from there; and keep the staged copies **outside** `/tmp` (this run used
`/home/claude/push/`), because the reference form is rejected for `/tmp` paths.


## (90) NEW 2026-12-27: `_save_result_to_file` APPENDS A JSON DUPLICATE OF THE WHOLE FILE. TRIM **BEFORE** ANY `sed`/`tail` THAT CAN REACH THE END.

The lesson 01 and 02 runs both noted that `get_file_contents` appends a JSON duplicate after the last content
line. **This run proved the note was not strong enough by paying for it.** The duplicate is not a footer you
can ignore — it is the entire file again, base64-free, as one enormous JSON line. A
`sed -n '250,356p' <persisted-file>` on a 356-line playbook therefore printed **the whole file twice** into
context: once as the lines asked for, once as the duplicate.

**The rule is: trim first, read second. Always, with no exceptions for "it's a small file".**

```bash
trim() {   # $1 = persisted tool-result path, $2 = clean destination
  n=$(grep -n '^{"content":' "$1" | head -1 | cut -d: -f1)
  if [ -n "$n" ]; then head -n $((n-1)) "$1" > "$2"; else cp "$1" "$2"; fi
  sed -i '1s/^\[Resource from github at [^]]*\] //' "$2"
}
```

Two further points, both measured this run:

- **The clean file's line numbers match the real file's**, because the `[Resource from github …]` prefix is
  prepended to line 1 rather than occupying a line. So `grep -n '' clean.cc | sed -n 'A,Bp'` gives permalink
  line numbers directly, which is how every `#L` anchor in lesson 04 was produced.
- **Calling `get_file_contents` WITHOUT `_save_result_to_file` prints the duplicate inline too.** Reading the
  64-line `table/block_based/reader_common.cc` cost roughly twice its size. For anything above ~20 lines,
  **always pass `_save_result_to_file: true` and trim**, even when the file is small enough to read directly.

**Ten source files were read this run** (`block_fetcher.{h,cc}`, `block_fetcher_sync_and_async.h`,
`reader_common.cc`, `format.{h,cc}`, `block_based_table_reader.{h,cc}` — the last at **3,953 lines /
323,926 characters** — `uncompression_dict_reader.cc`, `advanced_compression.h`, `include/rocksdb/table.h`,
`util/compression.cc` at **2,013 lines**). With the trim in place, the two largest cost a `grep` each and
never entered context at all. **`grep -n '<symbol>' clean.cc` then a narrow `sed` range is the whole
technique**; a 324 KB file is not a reason to avoid a lesson.

## (91) NEW 2026-12-27: `/usr/bin/time` IS NOT INSTALLED. TIME WITH `date +%s.%N` AND `bc`, AND ALWAYS SUBTRACT THE STARTUP FLOOR.

`/usr/bin/time -f "%e" cmd` fails with `No such file or directory`, and the shell builtin `time` does not
accept `-f`. Four timing runs were wasted discovering this.

```bash
s=$(date +%s.%N); cmd >/dev/null 2>&1; e=$(date +%s.%N); echo "$e - $s" | bc
```

`bc` **is** installed. Three things that make the numbers mean something:

- **Warm the page cache first** (`cat file > /dev/null`) or the first run measures the filesystem.
- **Measure the startup floor separately** and subtract it. `sst_dump --command=identify` costs
  0.005-0.006 s here, which is 20% of the fastest measurement taken this run — reporting raw wall time would
  have compressed a 4× difference into 3.6×.
- **Three runs minimum, and print all three.** This run's spreads were under 2% on every configuration, which
  is what justifies quoting a ratio at all. A single number from a 2-vCPU shared container is not evidence.

Also confirmed this run and worth keeping together with the above: **`pip install --break-system-packages`
reaches PyPI** (`xxhash` 4.1.0, `zstandard`, seconds each), and the Ubuntu archive reaches `universe`
(trap 81, trap R1) — so a missing *library* is almost never a reason to narrow an experiment, while a
missing *binary* like `/usr/bin/time` has no package-free workaround and must be designed around.

## Standing notes added 2026-12-27 (lesson 04 run)

- **The archive-then-no-slash `tdd.cat` procedure (traps 84, 86, 88) is now confirmed for a SIXTH
  consecutive run** and cost two fetches with nothing wasted. The archive's story count matched the dated
  fetch exactly again (41 for 12-26). **A date with no `href` and no count on the archive calendar means the
  edition does not exist yet** — that is how 2026-12-27 was ruled out at 03:32 UTC, without a speculative
  fetch.
- **Trap (87) has now recurred on three consecutive runs and the pattern is stable enough to predict: both
  `tdd.cat` pages live, the linked deep-dive source a stored copy.** This run's source page carried
  `retrieved_at 2026-12-26 20:50 UTC`. Read it on every fetch, state it in the digest, and stop being
  surprised by it.
- **An artefact that is pure redundancy can still be fatal.** Measured on RocksDB, but it is a general
  container-and-tooling lesson for how to design a corruption experiment: a one-bit flip in a 69-byte Bloom
  filter partition — a structure whose worst wrong answer is a wasted read — makes the whole database refuse
  to open and blames the MANIFEST in the error string. **When testing "what does damage to X cost", test
  `Open` separately from the operation you care about**, because the eager path may have already decided the
  answer.
- **`BLOCK_CHECKSUM_COMPUTE_COUNT`-style ticker decomposition is the cheapest way to answer "what did this
  call actually touch".** Run the same call on two fixtures that differ only in the structure under test and
  diff the counter. This run got "205 either way" out of two four-line programs, which is a stronger claim
  than any amount of code reading.


## (92) FILE READS AND ISSUE SEARCH DISAGREE ABOUT WHICH OWNER A RENAMED REPO HAS. `facebook/rocksdb` READS; ONLY `meta/rocksdb` SEARCHES.

Added 2026-12-28 by the lesson 05 run, the first run of this track to need `search_issues`.

`mcp__github__get_file_contents` has worked against **`facebook/rocksdb`** on every call of this track
(traps R1's standing note already recorded that, and this run read fourteen files that way). The search
endpoints do **not**:

```
mcp__github__search_issues  q="repo:facebook/rocksdb is:open ..."
-> 422 Validation Failed
   "The listed users and repositories cannot be searched either because the resources
    do not exist or you do not have permission to view them."
```

The same query with **`repo:meta/rocksdb`** returns `200` and a well-formed (here empty) result set. So the
redirect that `get_file_contents` follows transparently is **not** followed by the search index, and the
422's wording — "do not exist or you do not have permission" — invites exactly the wrong conclusion, which
is that the connector lacks scope. **It does not. Change the owner.**

Two rules that follow:

- **For a renamed or transferred repo, use the canonical owner for `search_*` and whichever owner works for
  `get_file_contents`.** Do not "fix" a 422 by re-authenticating, by reducing the query, or by reporting a
  connector problem.
- **A 422 from a search endpoint is about the query, not the session.** A 403 is about the session. Lesson 05
  wasted one round trip on that distinction; nobody else should.

**And record the null result.** Both searches this run returned `total_count: 0`. That is worth writing down
next to the thing it was searched for — an empty semantic search is weak evidence of novelty, and a future
run that does not know the search already happened will run it again.

## (93) NEW 2026-12-29: `tdd.cat`'s ARCHIVE **AND** FRONT PAGE CAN BOTH BE A DAY BEHIND THE EDITION. FETCH THE DATED PATH FIRST.

**This demotes the procedure that traps (80), (84) and (85) built up over seven consecutive runs.** That procedure
was: fetch `https://tdd.cat/archive` live, take the day's own `href`, drop the trailing slash. It worked every time
until it did not.

What the lesson 06 run saw, in order, all three on the same morning (2026-12-29, fire time 03:32 UTC):

| fetch | `retrieved_at` | what it claimed |
|---|---|---|
| `https://tdd.cat/archive` | **2026-12-28 03:49 UTC** (stored copy) | latest linked edition **2026-12-27**; 12-28 through 12-31 on the December calendar as plain numbers **with no `href`** |
| `https://tdd.cat/` | **2026-12-29 01:04 UTC** (stored copy) | edition dated **Sunday, December 27, 2026**, 39 stories |
| `https://tdd.cat/2026-12-28` | *(no note \u2014 live)* | **a published 77-story edition dated Monday, December 28, 2026** |

So the archive copy was a **full day stale**, and the front page \u2014 fetched twenty-three hours later than the
archive copy \u2014 was **still behind the edition that existed**. Reading either one as authoritative would have
concluded "no edition for 12-28", exactly as the lesson 05 run concluded for 12-28 from the same evidence, and the
edition was there the whole time.

**New procedure, in this order:**

1. **Fetch the dated path directly first**: `https://tdd.cat/YYYY-MM-DD`, no trailing slash, for the day you
   actually want. If it returns an edition, you are done in **one** fetch.
2. Only if that is a 404 or empty, fetch `https://tdd.cat/` to see what the newest published edition is.
3. Use `https://tdd.cat/archive` **for discovery only** \u2014 finding which days exist across a month \u2014 and never as
   proof that a day does *not* exist.
4. **A missing `href` in the archive is no evidence at all.** Neither is a front page showing an older date.

**And trap (87) has now recurred for a fifth consecutive run and should simply be assumed**: `tdd.cat` pages come
back as stored copies with a `retrieved_at` that can be hours or days old, while the deep-dive source behind a
story usually comes back live. **Read `retrieved_at` on every single fetch and state it in the digest.** The lesson
06 digest states all four, which is what let a reader see that the edition index was behind the edition.

**The general shape, which is worth more than the site-specific recipe:** an index of a resource and the resource
itself are two caches with two ages. When they disagree, the one you can address directly is the one to believe,
and an index's *silence* about something is never evidence of its absence.



## (94) NEW 2026-12-30: TRAP (93)'s DATED-PATH-FIRST PROCEDURE WORKS. IT IS NOW THE DEFAULT, AND (87) IS UNIVERSAL.

Trap (93) was written after one bad morning and demoted a seven-run procedure on a single observation. It has
now had its first outing and it is correct, so this entry promotes it from "new procedure" to **the** procedure
and closes the question.

**What the lesson 07 run did, in order:**

| fetch | `retrieved_at` | result |
|---|---|---|
| `https://tdd.cat/2026-12-29` | *(none — live)* | **a published 55-story edition dated Tuesday, December 29, 2026** |
| `https://tdd.cat/2026-12-30` | — | `client_error`: today's edition is not published at 03:32 UTC / 09:02 IST |

**One fetch found the edition.** Neither `https://tdd.cat/` nor `https://tdd.cat/archive` was touched — the
first run in eight that did not need them. The second fetch was only to confirm that no *newer* edition
existed, which is the one remaining reason to make a second request, and it is cheaper than the front page
because its answer is unambiguous: a `client_error` on a dated path for *today* means "not published yet", not
"gone".

**Standing procedure, final form:**

1. Fetch `https://tdd.cat/YYYY-MM-DD` for the most recent day you have not covered. No trailing slash.
2. If it returns an edition, **you are done.** Record whether the result carried a `retrieved_at` note and say
   so in the digest.
3. Only if it 404s or returns `client_error`, fetch the next day back, then `https://tdd.cat/` to see what the
   newest published edition is.
4. `https://tdd.cat/archive` is for **discovery across a month** and for nothing else. A missing `href` there
   is not evidence that a day does not exist, and neither is an older date on the front page.
5. A `client_error` on *today's* dated path before ~06:00 UTC is the normal "not published yet" signal. Do not
   retry it and do not read it as trap (85)'s transient.

**And (87) should now be stated without the tdd.cat qualifier, because this run saw it on a source.** The
GenDB-V repository page came back as a stored copy dated **2026-11-04 10:43 UTC** — nearly two months stale —
while the ConfusedTCP explainer fetched minutes later carried `retrieved_at 2026-12-29 19:25 UTC`. That is the
**sixth consecutive run** in which some fetch was served from a store. **Assume every WebFetch may be stale,
read `retrieved_at` on every result, and print it next to any number you take from that page.** A stale copy is
still good evidence for what a project *claims* and bad evidence for its current state; say which you are using
it for. One more datum worth recording: a page that returns `SERVER_ERROR` once can succeed on a retry minutes
later with no change in the URL (the power-cut-replay post did exactly that this run), so a single server error
is worth exactly one retry before the item is dropped — unlike a dated-path `client_error`, which is
information rather than a failure.


## (95) NEW 2026-12-31: `search_code` HAS TRAP (92)'s OWNER PROBLEM TOO, AND IT FAILS **SILENTLY**. ALSO: `github.com` IS RATE-LIMITED FOR `WebFetch`.

Two unrelated tool facts from the lesson 08 run, both of which cost a wrong conclusion before they cost time.

**(a) `mcp__github__search_code` needs `repo:meta/rocksdb`, and the wrong owner looks like a real negative.**
Trap (92) recorded that `search_issues` and `search_pull_requests` return **HTTP 422** for `facebook/rocksdb`
while `get_file_contents` works there. `search_code` has the same owner problem **and a different, worse
signature**:

```
search_code  q="repo:facebook/rocksdb MaxFileSizeForL0MetaPin"
-> {"incomplete_results": true, "items": [], "total_count": 0}        # looks like "not in the codebase"

search_code  q="MaxFileSizeForL0MetaPin repo:meta/rocksdb"
-> {"incomplete_results": false, "items": [ ...8 files... ], "total_count": 8}
```

**A 422 announces itself; a `total_count: 0` does not.** This run read a 173 KB file (`db/column_family.cc`)
looking for a symbol that was never in it, because the first search had already "established" the symbol did
not exist anywhere. The tell is in the response: **`"incomplete_results": true` on an empty result set means
the query did not run properly, not that nothing matched.** Read that field before believing a zero.

Two rules, both extensions of (92): **use the canonical owner for every `search_*` endpoint, `search_code`
included**, and **never record "0 results" as evidence without checking `incomplete_results`**. An honest
null search is a useful fact (the register depends on it); a mis-owned one is a fabricated fact.

**(b) `github.com` returns `RATE_LIMIT_EXCEEDED` to `WebFetch`, and the limit is the fetch service's, shared
across users, not the site's.** Two attempts on `https://github.com/RsyncProject/rsync/issues/1217`, the
second after other work in between as the error itself advises, both refused:

```
{"error_type":"RATE_LIMIT_EXCEEDED","source":"target",
 "message":"Fetches of this site are limited for now, so this page was not read.
            The site did not refuse it ..."}
```

**This is not trap (85)'s transient and not trap (87)'s stale copy.** It is a cap, and the error text says so
and tells you what to do: one other step, then one retry, then stop. Three consequences for the Daily Diff:

- **A GitHub-hosted story cannot be deep-dived reliably.** Many tdd.cat items are repo links. Pick a deep dive
  whose source is a blog, a paper or a project site, and treat a GitHub item as summarisable-from-the-edition
  only.
- **For a GitHub *repository's own content*, use `mcp__github__get_file_contents` instead** — it is a different
  transport and is not rate-limited this way. It cannot read issue pages, which is exactly what was wanted
  here, but `search_issues` with the right owner (see (a)) can.
- **Say which page was not read**, and that the limit is the fetcher's rather than the site's. The 2026-12-31
  digest does this in both the item's paragraph and the Sources list.

## Standing notes added 2026-12-31 (lesson 08 run)

- **Trap (94)'s dated-path-first `tdd.cat` procedure worked for a second consecutive run and should now be
  treated as settled.** `https://tdd.cat/2026-12-30`, no trailing slash, came back **live, whole, 51 stories,
  first try, no `retrieved_at` note**; neither the archive nor the front page was touched. Two runs, two clean
  one-fetch outings. Nothing here needs revisiting.
- **Trap (87) recurred for a seventh consecutive run, and the age of the stored copy is now the interesting
  part.** The deep-dive source (`byroot.github.io`) came back dated **2026-12-31 01:00 UTC** — hours, not the
  two months the GenDB-V page was stale on 12-30. So "stored" spans everything from minutes to months, and the
  only safe reading is the one this playbook already prescribes: **print `retrieved_at` next to any number
  taken from the page**, and say whether you are using it as evidence of what a project *claims* or of its
  current state.
- **The 64 KB per-call cap (trap 89) finally forced a RocksDB playbook split, and the trim-versus-split rule
  of trap (83) was confirmed the expensive way.** Volume 1 plus the lesson 08 notes came to **63,268 bytes**,
  2.2 KB inside the cap. A deliberate "write it tighter" pass over the new material saved **603 bytes** —
  almost exactly the futility trap (83) describes — so the run split instead, creating
  `tracks/rocksdb-run-playbook-2.md` and leaving volume 1 **byte-for-byte untouched**. Leaving volume 1 alone
  is also what kept the day inside five push calls. **When a playbook volume passes ~55 KB, plan the split
  before writing the notes, not after.**
- **The root `README.md` can be grown and trimmed in the same edit, and that is now the only sustainable way
  to add an index row.** This run added 441 bytes (counter, index row, playbook-volume sentence, register
  count) and removed ~400 from one over-long paragraph in *How This Works* whose content had fully migrated to
  the playbooks, ending **59 bytes larger** at 61,671 inline. At ~440 bytes a run and 64 KB hard, the file has
  about eight runs of headroom if nothing is trimmed and indefinite headroom if each run pays for its own row.
- **Sizes pushed successfully this run:** entry **57,301 bytes**, `daily-diff.md` **14,883**, `TRACK.md`
  **36,157**, `tracks/rocksdb-run-playbook-2.md` **10,118**, `tracks/rocksdb-registers.md` **17,189**, this
  file **~43 KB**, root `README.md` **61,813 inline**. **Seven files in five calls**: entry alone / root README
  alone / digest + `TRACK.md` / playbook-2 + registers / this file alone.

## (96) NEW 2027-01-01: THE DATED `tdd.cat` `client_error` BEFORE ~06:00 UTC IS NOW A THREE-RUN PATTERN. GO STRAIGHT TO YESTERDAY.

Trap (94) promoted the dated-path-first procedure and said a `client_error` on *today's* path before
~06:00 UTC is the normal "not published yet" signal. **That has now happened on three consecutive runs**
(12-30, 12-31, 01-01), every one of them firing at 03:32 UTC / 09:02 IST, and in all three the previous
day's dated path returned a complete edition on the first try.

So the procedure is stable but the first step is usually wasted. **Refinement, not a replacement:**

1. The task fires at **03:32 UTC**. Today's edition has never once been published by then in eight runs.
2. **Fetch `https://tdd.cat/YYYY-MM-DD` for yesterday first** — the most recent day not covered by the
   previous run's digest, which for a daily cadence is always yesterday. One fetch, done.
3. Fetch today's dated path **only if** you want the negative on the record. It is one line in the digest
   and costs one call; the 01-01 run did it first and got the expected `client_error`.
4. Neither the front page nor `/archive` has been needed for **three** runs running. Leave them alone.

**Say in the digest which edition it is and why**, in one sentence — the digest is dated today and covers
yesterday's edition, and a reader who does not see that stated will think the run fetched the wrong thing.

**Also logged: the `retrieved_at` tally is now at eight consecutive runs.** This run: `tdd.cat/2026-12-31`
came back with **no** `retrieved_at` (treated as live); the Pgfork deep-dive source
(`timidan.xyz`) came back as a **stored copy with no timestamp at all**; and the Stripe post came back as a
**stored copy dated 2026-12-31 12:39 UTC**. **Three fetches, three different provenance states in one run** —
so trap (87)'s rule is not "check the tdd.cat fetch", it is **check every fetch separately and print what
each one said**. The 01-01 digest does this in the Sources list, one provenance note per link, which is the
form to copy.

## Standing notes added 2027-01-01 (lesson 09 run)

- **The 64 KB per-call cap (trap 89) was comfortable for the first time in five runs**, because the entry
  came in at 39,139 bytes rather than 57,301. With room to spare the push packed into **four** calls instead
  of five: entry + digest / `TRACK.md` + registers / both playbooks / root `README.md` alone. **The root
  README still has to go alone and inline** (trap 65 refuses it by reference, trap 83 caps it at 64 KB), and
  at ~62 KB it is the binding constraint on the day, not the entry.
- **The root `README.md` was again grown and trimmed in the same edit**, per the 12-31 note. This run added
  an index row plus a 2027 year heading and trimmed a stale sentence from *How This Works* to pay for them.
  **That practice is now two runs old and should be treated as mandatory**: at ~440 bytes a run against a
  hard 64 KB, a run that does not pay for its own row is borrowing from a future run that will have to make
  a much larger cut.
- **A new year folder is cheap and nothing needed changing for it.** `2027/01/` was created by the push
  itself; the index's ascending-by-date sort puts it after `2026/12/` with no special handling. The only
  thing worth remembering is that **the index is the full history across subjects and years** and must not
  be truncated when a year rolls over.
- **`mcp__github__search_code` was used three times this run with `repo:meta/rocksdb` and
  `"incomplete_results": false` every time**, so trap (95)(a) is now routine rather than a hazard. It was
  also the cheapest way to answer "is this symbol used anywhere else" — `HandleMemTableInsertFailure`
  returned three hits including an in-repo doc file that turned out to contain the claim the lesson's
  register candidate contradicts. **Search the repo's own `docs/` directory, not just its code:** the pin
  carries `docs/components/write_flow/*.md`, and they are citable primary sources that can be checked
  against measurement.

## (97) NEW 2027-01-02: RECONSTRUCT A `_save_result_to_file` FILE EXACTLY WITH THREE STEPS, AND PROVE IT WITH THE BLOB SHA *BEFORE* YOU EDIT IT.

Trap (90) says to trim the JSON duplicate before any `sed`/`tail`. That is necessary and not sufficient. To get
a file back **byte-for-byte** — which is what you need before editing the root `README.md` or `TRACK.md` locally
and pushing the result — there are **three** transformations, and the third is the one that bites:

1. Strip the `[Resource from github …]` **prefix on line 1** (it is tool framing, not file content).
2. Cut at the `{"content":[{"text":` JSON duplicate (trap 90).
3. **Drop exactly one trailing newline.** The tool output appends one. `d[:-1]` is the file.

Then prove it instead of hoping, using R21(b)'s recipe *in reverse* — you are verifying the **download**, not the
upload:

```python
import hashlib
def blob(b): return hashlib.sha1(b'blob %d\x00' % len(b) + b).hexdigest()
# compare against the sha that get_file_contents reported for that path
```

Measured this run on five files. The two playbooks reconstructed correctly with steps 1-2 alone and their blob
SHAs matched the `successfully downloaded text file (SHA: …)` note **exactly** — that note **is** the git blob
SHA, which is worth knowing on its own. `README.md` and `TRACK.md` needed step 3 as well: a `rstrip('\n')+'\n'`
normalisation left them 1 and 4 bytes short respectively and produced two confident non-matches. With `d[:-1]`
both matched to the digit (61,984 and 38,006 bytes).

**Why this is worth a trap number: it removes the single most expensive operation in a run.** R21(d) budgets
"one `Read` of ~18k tokens plus one write of the same" to retype the 62 KB root README. That is only needed to get
the text **into context**. If the goal is to *edit* the file, you do not need it in context at all: reconstruct it
on disk, verify the blob SHA against what the repo reported, apply the edit with a Python `str.replace`, and only
then read it out for the inline push. **The edit itself becomes exact and reviewable instead of a transcription.**
R21(b)'s post-push SHA check still applies to the push; this is the pre-edit half nobody had written down.

**One caution.** `len()` in Python counts characters, `wc -c` counts bytes, and these files are full of em dashes
and `→`. Size claims in the AS TAUGHT notes are **byte** counts — use `wc -c` or `len(s.encode())`, never `len(s)`,
or your reported sizes drift low by a few hundred bytes on a 60 KB file.

## (98) NEW 2027-01-02: THE `tdd.cat` PROCEDURE IS NOW FOUR-FOR-FOUR AND THE PROVENANCE TALLY IS AT NINE RUNS.

Trap (96) refined (94) to "fetch yesterday's dated path first, skip today's". **This run did exactly that and it
worked on the first call**: `https://tdd.cat/2027-01-01` returned live and whole, 52 stories, **no `retrieved_at`
note**. Today's path was not tried at all, neither the front page nor `/archive` was touched, and nothing was lost
by skipping them. **Four consecutive runs, four clean first-try fetches. Treat (96) as settled procedure and stop
spending a call on today's negative** — it has never once been published by 03:32 UTC in nine runs.

**Trap (87) recurs for a NINTH consecutive run, and this time the staleness is extreme.** The deep-dive source
(`github.com/facebookincubator/nimble`) came back as a **stored copy dated 2026-10-27 18:04 UTC — over two months
old**, against `tdd.cat`'s live fetch in the same run. Previous runs saw hours-to-days; this is the widest gap yet
recorded. **Print `retrieved_at` per fetch, and say in the digest which claims rest on which fetch** — the 01-02
digest used the stored README only for quoted project goals and took every mechanism claim from source files read
through the GitHub API instead.

**The move that saved the deep dive, and it generalises.** The stored README was also *thin* — it named features
and deferred internals to a video. Rather than write a shallow item, the run read the project's actual format
definitions (`Postscript.h`, `Footer.fbs`) with `mcp__github__get_file_contents` and wrote the dive from those.
**When a Daily Diff deep-dive target is a GitHub project, the repository is a better primary source than its
README, it is not subject to trap (87) at all, and it is not rate-limited the way `WebFetch` on `github.com` is
(trap 95).** This is now the default for any code-project deep dive.
