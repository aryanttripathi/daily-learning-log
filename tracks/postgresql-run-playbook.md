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
`Candidate: 16.16`. **NEW 2026-12-09 — RUN `apt-get update` BEFORE YOU BELIEVE `apt-cache policy`.**
On a fresh container the only package source is `/var/lib/dpkg/status` at priority 100, so
`apt-cache policy postgresql-16` reports `Candidate: 16.15-0ubuntu0.24.04.1` and looks like the pin
never moved. After `apt-get update` the same command reports Candidate 16.16 at priority 500. Do the
deb-src edit and the update FIRST, then read the policy, then state the pair in the entry. **The cluster binary and the source tree are now different minor releases, and
they will drift further.** Check `apt-cache policy` and `psql -V` every run and state the pair in the
entry. **The fix that makes citations honest: blob-compare every cited file against BOTH upstream
tags** (`refs/tags/REL_16_15` and `refs/tags/REL_16_16`) from one directory listing each — a file
whose blob is equal at both tags has line numbers valid for the running binary, and one that differs
must be flagged. Lesson 21 did this for nine files: eight equal, `xlogreader.c` not, and
`mcp__github__list_commits` with `path=<the file>` and `sha=REL_16_16` named the two backpatched
commits responsible in one cheap call. **Use `list_commits` on a path rather than trying to diff two
large files** — it is the cheapest way to learn WHAT changed between tags.
**SUPERSEDED 2026-12-10 — READ THIS FIRST, THEN THE OLDER METHOD BELOW AS A FALLBACK.** The
cheapest and most exact way to compare a large file across two refs is to **fetch it at the OLDER
ref and diff it locally**. `get_file_contents` on anything over ~55 KB refuses to return inline and
**saves the raw JSON to a local path that the error message names** — that is not a failure, it is
the fast path. Then: `json.load`, take **element 0 only**, strip the leading
`[Resource from github at ...] ` prefix with one regex, `.encode()`, **hash it as
`sha1(b'blob %d\0' % len + bytes)` and compare against the blob SHA from the tag's directory
listing**, write it out, and `diff -u` against the local tree. Lesson 23 did this for three files in
three calls — `xact.c` recovered to exactly `91dbfcc0` / 183,191 bytes, `xlog.c` to `d9a2ce5e` /
298,002, `procarray.c` to `c81c32d0` / 167,030 — and got a hunk list instead of an argument.
**Build the line map from the diff rather than by hand**: walk the `@@ -o,ol +n,nl @@` headers,
accumulate `(o+ol) - (n+nl)` for every hunk that ends before your line, and return `None` if the
line is inside a changed hunk. Nine lines of Python, reusable, and **it falsified a rule this
playbook was carrying**: lesson 22's "add exactly 1 to every `xlog.c` line" is true only in the WAL
insertion region, because the offset ACCUMULATES across ten hunks (+1 from 16.16 line 634, +3 by
`XLogFlush` at 2514, +8 by `issue_xlog_fsync` at 8273). **Never apply a single-number drift rule
across a 300 KB file again.** The commit-reading method below is still useful when you want to know
*why* a file changed, or when the older ref's file is small enough that a diff is overkill.

**THE OLDER METHOD, ADDED 2026-12-09, now the fallback: `list_commits` on the SAME path at the
OLDER tag, `perPage: 1`, `fields: ["sha"]`, tells you exactly where the older tag stops**, so the
set of commits between the tags is pinned rather than guessed from release dates (`2a04624d` at
REL_16_15 vs `889df21e` at REL_16_16 for xlog.c = exactly two commits). **Then
`mcp__github__get_commit` with `detail: "full_patch"` on each one gives the hunk line numbers, and a
small backpatch commit is cheap to fetch whole** (`889df21e` was 20 changed lines across 5 files).
That converts "line numbers may be off by a few" into **"add exactly 1"**: lesson 22 found that of
`889df21e`'s nine deletions in xlog.c only ONE (old line 631, the
`static TimeLineID LocalMinRecoveryPointTLI;` declaration) sits above `XLogInsertRecord`, and both
of `f0089b76`'s hunks (old lines 5410, 7426) sit below it. **Always run `detail: "stats"` first to
see the per-file +/- counts before asking for the full patch.**

**THE postgresql-16 CLUSTER IS PRE-INSTALLED IN THIS CONTAINER AND IS THE BIGGEST TIME SAVER
AVAILABLE.** Confirmed again 2026-12-11 (sixteenth run in a row), still the 16.15 build; the host is
**2 vCPU / 8 GB**, `shared_buffers = 16384` buffers (128 MB), and `apt-get source` fetched 33.8 MB in
1 s. Confirmed again 2026-12-10, still the 16.15 build:
`pg_lsclusters` showed `16 main` present and **down**, `pg_ctlcluster 16 main start` (as ROOT)
brought it up in under two seconds, `psql -V` reported exactly
`16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`. CHECK `pg_lsclusters` FIRST, ALWAYS. `apt-get source
postgresql-16` is still needed separately for the source tree (33 MB, ~3 s) and still needs deb-src
enabled first. **The `postgres` user cannot read the scratchpad directory**, so write every harness
script to `/var/tmp/pglab` (`chmod 777`).

**THE deb-src STEP, STILL EXACTLY LINES 32 AND 40.** Confirmed again 2026-12-09 — both lines read
exactly `Types: deb` before the edit and `Types: deb deb-src` after, and `apt-get source` then
fetched 33.8 MB in 3 s. The usual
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
**Lesson 23 took `src/include/access` WITH `html_url` and it cost ~18 KB of context but removed the
caveat entirely** — worth it when you will cite two headers from that directory.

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
As of 2026-12-10 there are STILL **14 patches** in `debian/patches/series`, unchanged since
2026-11-28, touching 23 files. **Lesson 23 re-checked and NONE of them touches `xlog.c`, `xact.c`,
`syncrep.c`, `walwriter.c`, `procarray.c`, `lwlock.c`, `xact.h` or `xlog.h`** — the one-liner that
answers this in a second is
`grep -h '^+++ ' debian/patches/*.patch | sed 's/^+++ [a-z]\///;s/\t.*//' | sort -u | grep -E '<your files>'`. Extract the series file list with `^\+\+\+ ` and strip ANY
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
itself, which is always inline and always needs editing. **NEW 2026-12-10: an inline result that
the harness decided was "too large" also gets written to a `tool-results/<id>.json` file whose path
is printed in the preview** — that is the same recovery path with one fewer step, and lesson 23
used it for `TRACK.md`, the playbook, `TRACK-ARCHIVE.md` and the root `README.md`, all four hashing
to the repo blobs on the first try.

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
**AND THE OTHER HALF OF THE LOOP, NAMED 2026-12-10: AFTER PUSHING A LARGE FILE, RE-LIST THE
DIRECTORY AND COMPARE THE PUSHED BLOB SHA AGAINST YOUR LOCAL ONE.** Emitting 50 KB verbatim as a
tool argument is the one step with no automatic check, and one listing call turns a silent
transcription error into a detectable one. Lesson 23 pushed `TRACK.md` at `5887b755` / 47,514 and
the repo listing returned exactly that.

**NEW 2026-12-11 — THE STRONGEST SIZE LEVER FOUND SO FAR, AND IT IS MECHANICAL: DO NOT PUT
PERMALINKS INLINE.** Cite bare `checkpointer.c L699-L754` in the body, put one permalink per file in
the Sources table, and say so in one line under Provenance. A permalink at the pinned commit is ~110
characters; lesson 24 had 31 of them inline and stripping them saved **4.1 KB** and read better.
**CONFIRMED 2026-12-12 AND IT IS THE STRONGEST SINGLE LEVER IN THIS FILE:** lesson 25 applied it
from the first draft and came in at **38.9 KB with five experiments, three diagrams and SEVEN cited
files** — 11 KB under lesson 24 for the same structure, and within 1.5 KB of lesson 23's 37.4 KB
record which had six fewer citations. **Do it from the first draft** — lesson 24 wrote them in and
took them out, and still landed at 49.8 KB against lesson 23's 37.4, because the other 8 KB of overrun was genuine content (five
experiments, THREE diagrams, eight cited files, a 10-hunk provenance diff) and could only have been
cut by dropping a result. **Decide the diagram count and the experiment count BEFORE drafting:
three diagrams and five experiments is a ~45 KB entry no matter how tight the prose is.** **2026-12-13 EXTENDS THE SCALE WITH A THIRD POINT: SEVEN
measurement arms, three diagrams and sixteen cited sources is ~51 KB**, and lesson 26 got there with
the bare-citation lever applied from the first draft, so there was nothing left to squeeze. The
arithmetic is roughly 5 KB per experiment arm plus ~2 KB per diagram plus a fixed ~12 KB of frame.
**A lesson that inherits debts from three earlier lessons will need two extra arms; plan the split
in advance rather than discovering the overrun at the end.** Also new:
a two-edition digest is cheaper per edition than a one-edition digest (13.2 KB for 12-09 + 12-10 =
~6.6 KB each, against the 9.9 KB single-edition record), because the framing paragraph amortises.

**Entry size: LESSON 23 CAME IN AT 37.4 KB AND A 9.9 KB DIGEST — BOTH ARE TRACK RECORDS, AND
NOTHING NEW WAS INVENTED TO GET THERE.** 37.4 KB against 52.9 (22), 48 (21), 62 (20); 9.9 KB
against 12.4 (22), 14.5 (21), 15 (20). The levers were all already written down here and lesson 23
simply applied every one of them at once, from the first draft rather than by trimming afterwards:
four numbered sections, **five** experiments (not six), ONE clause per file in the Sources table,
and topic-phrase theme bullets in the digest. Two additions worth keeping: **make the provenance
section a TABLE, not prose** — ten files, four columns, ~1 KB where lesson 22 spent ~2.5 KB on the
same material; and **for a 60+ story edition, group the digest into ~7 THEMES and write each theme
as one dense paragraph of topic phrases**, never a per-story list. A 68-story edition fitted in
9.9 KB that way. **The standing rule is unchanged and now has its best evidence.** The older
evidence is kept below because it is why the rules exist.

**Previously: LESSON 22 CAME IN AT 52.9 KB AND A 12.4 KB DIGEST — THE DIGEST RULE FINALLY WORKED,
THE ENTRY DRIFTED BACK UP.** 52.9 KB against 48 (21), 62 (20), 60.5 (19): still the second-best
figure of the track, and the drift is fully accounted for — **six experiments instead of five, plus
a ~2.5 KB provenance section** (the version-pair table and the two-commit xlog.c audit), which
earned its space because it turned an apology into "add exactly 1". **The digest came in at 12.4 KB
against 14.5 (21) and 15 (20), and the lever was the one this file already named: compress the theme
bullets from full headlines to topic phrases BEFORE writing, not after.** A 55-story edition fitted
in 12.4 KB that way. **So the standing rule is now: four numbered sections, five experiments (a
sixth costs ~4 KB — spend it only if it proves something the other five cannot), ONE clause per file
in the Sources table, and topic-phrase theme bullets in the digest.** The older evidence, kept
because it is why the rules exist: 48 KB against 62 (20), 60.5 (19), 52.7 (18): the best figure since lesson 15, and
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
**edit the row, do not rebuild the table.** Lessons 11-23 all did this and it works. Use
`assert t.count(old)==1` on every replacement; it has caught a bad anchor more than once —
**and note that a batch of replacements that asserts on its LAST one writes NOTHING, so the earlier
edits in that batch are silently lost. Re-check the byte count after every batch** (lesson 21 lost
three edits this way and only noticed because the file size had not moved).
**IT BIT AGAIN ON 2026-12-09 — twice, and both times harmlessly, because the byte count was
printed.** The two failures are worth naming: (a) **a deliberate no-op replacement** (`old == new`,
written only to "document" a line) still asserts if the anchor's line wrapping differs, and it took
the whole batch down with it — never include a no-op in a batch; (b) **an anchor that begins
mid-sentence will not match if the preceding word is on the previous line.** Anchor on a line START
or `grep -n` the exact text and `cat -A` it first. **The standing fix: print `n0 -> len(t)` at the
end of every batch and compare it against what the batch should have added.**
**NEW 2026-12-10: SPLIT A LARGE REPLACEMENT'S SEAM CHECK FROM THE REPLACEMENT.** Lesson 23 replaced
a 14-line block in the middle of the `source-pin` paragraph and the assert passed, but the sentence
AFTER the replacement began "`list_commits` on that path gives..." and its antecedent had just been
deleted. The assert cannot catch that. **After any replacement that removes a paragraph's opening,
print the ~6 lines following the new text and read them.**

**THERE IS A `WebFetch` TOOL HERE — DO NOT SPAWN SUB-AGENTS FOR FETCHING.** Confirmed again
2026-12-08: `ToolSearch select:WebFetch,WebSearch` loaded it directly. **It paginates** (`characters
N to 100000` plus an `offset`; pagination recovers the tail but NOT the middle). **One page per host
per turn** or one of them gets `RATE_LIMIT_EXCEEDED`; pair fetches across different hosts — lesson
21 ran four fetches across three hosts in three turns with no rate limiting. **WebFetch can serve a
STORED COPY and says so** in a trailing note. **Treat a `retrieved_at` older than today as evidence
of nothing**; probe the dated URL directly before concluding an edition does not exist. On
2026-12-08 the root `tdd.cat` fetch came back LIVE while three others were stored copies 12 to 21
hours old, and all four were usable — a stored copy is a problem for *existence* questions only.
**Confirmed again 2026-12-09: `https://tdd.cat/2026-12-07/` came back as a stored copy from
2026-12-08 07:51 UTC and was completely usable, because a dated edition's content is fixed.** Say so
in the digest in one clause and move on; do not re-fetch and do not treat it as a failure.
**CONFIRMED A THIRD TIME 2026-12-10** (the 12-08 edition, stored copy from 2026-12-09 08:03 UTC) —
stop treating this as news. **NEW 2026-12-10: AN EDITION OVER ~60 STORIES NEEDS TWO FETCHES.** The
68-story 12-08 edition is 113,049 characters; the first fetch covers 0-100,000 and stops mid-way
through story 60, and the trailing note gives you the exact `offset: 100000` for the second call.
**The two calls are to the SAME host, so put them in different turns** (one page per host per
turn). A digest that silently covers only the first 60 of 68 stories looks complete, so check the
story count the page itself claims against what you actually listed.
**AND THE HONESTY RULE THAT ALMOST BROKE ON 2026-12-10: DO NOT WRITE "the next edition had not
published" UNLESS YOU PROBED IT.** Lesson 23's digest draft said exactly that about 12-09 on the
strength of `TRACK.md`'s ledger; one probe showed it had published, with 54 stories. The draft was
corrected before the push, but the near-miss is the lesson: **a claim about what exists needs a
fetch this run, the same way a Sources link does.**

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
where the two merely share a topic. **2026-12-10 found a second shape that is just as good and
easier to spot: a post that NAMES a lever but never quantifies it.** Karavel says "one disk sync per
batch" and never measures what a per-write sync costs; the lesson had the number. **Scan the
candidate for the sentence it declines to put a figure on.**

**Mermaid.** Render every diagram with `mmdc` before pushing, then inspect the SVG: grep for a
literal backslash-n (must be zero) and read the node labels back out. **Label extraction needs
inner-tag stripping** — `class="nodeLabel"[^>]*>(.*?)</(?:span|p)>` with `re.S`, then replace inner
tags with `|` and `html.unescape`. All FOUR of 2026-12-10's diagrams passed first time, as did all
four of 2026-12-09's and all three of 2026-12-08's, 2026-12-07's and
2026-12-06's — the rules below are stable now, so treat a failure as a new rule to add here. **NOTE: a successful `mmdc` run followed by `grep -c`
returning 0 exits NONZERO and looks like a failure — check the SVG exists and is >5 KB before
believing an error.** **And render the blocks EXTRACTED FROM THE FINISHED MARKDOWN, not just the
`.mmd` files you drafted** — a regex for ```` ```mermaid\n(.*?)``` ```` over the final document
proves what will actually be published; lesson 23 did this as the last check before pushing.
Rules: quote every node label containing parentheses, commas, `->`, `|`, `|=` or angle brackets;
**never numeric HTML entities such as `&#40;`** (they render as literal `&(`); named entities
`&lt;` `&gt;` `&amp;` `&mdash;` `&rarr;` `&minus;` `&times;` `&middot;` `&le;` `&ge;` all work;
never escape a
quote inside a label, drop the inner quotes; a semicolon in a `sequenceDiagram` message is a
statement separator, use a comma; `<br/>` works in edge and node labels; `direction TB` inside a
`subgraph` works. **A node belongs to whichever subgraph it FIRST APPEARS in, so declare every
subgraph and its nodes before writing any inter-subgraph edge** — a forward reference in an edge
silently hoists the node out of its subgraph. A `{"..."}` decision node and a `-- "label" -->` edge
both work inside a subgraph (verified 12-07). A `(["..."])` stadium node, a `[("...")]` cylinder and
a `{{"..."}}` hexagon all work (verified 12-10). **Reading the labels back is not a formality: on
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
**(24) NEW 2026-12-09: LAUNCH BACKGROUND SESSIONS WITH A PLAIN `&`, NEVER `( cmd & )`.** The
double-fork form appears to work — the writers really do run and the WAL really does grow — but they
do not get scheduled until the foreground command returns, so **an observer running in the
foreground sees an empty system and prints nothing at all.** Two experiment attempts were lost to
this before the plain-`&` form (the one trap (1b) already prescribes) fixed it on the first try.
A sampler loop that prints NOTHING, rather than printing zero rows, is the signature.
**(25) NEW 2026-12-09: SIZE THE STATEMENT, NOT THE SESSION COUNT, IN A CONCURRENCY EXPERIMENT.**
Twelve sessions each inserting 40,000 rows all finished inside ~1 s on 2 vCPU, so every
`pg_stat_activity` sample landed after they were gone; 250,000 rows each made the same experiment
trivially samplable (12 × 250,000 = 3,000,014 WAL records, 420 MB, ~4 s). **Compute the expected
runtime before you write the sampler**: at ~1.5 µs per single-row WAL insert, a session needs
~10^5 rows per second of wall clock you want to observe. **2026-12-10 corollary: when you only need
AGGREGATE counters rather than samples, a short run is fine** — lesson 23's whole group-commit curve
is 20,000 commits per session at ~1.2-5.3 s per point, read from `pg_stat_wal` deltas with no
sampler at all.
**(26) NEW 2026-12-09: `pg_backend_memory_contexts` IS AN EXACT INSTRUMENT FOR PER-BACKEND
STRUCTURES, AND IT NEEDS NO FLUSH.** `select name, total_bytes, used_bytes, free_bytes from
pg_backend_memory_contexts where name = '<context name>'` reads the live context, in the same
session, with no `PGSTAT_MIN_INTERVAL` problem (trap 3). It is how lesson 22 weighed the WAL
construction area (50,200/43,824 fresh; 83,368/68,328 after one `XLogEnsureRecordSpace`) and
derived `sizeof(registered_buffer)` = 8,392 bytes without compiling anything. **Any named
`AllocSetContextCreate` call in the source is a measurable object** — grep the tree for the context
name string and you have an experiment. Read it from the SAME session that did the work; a new
connection resets it.
**(27) NEW 2026-12-09: `round(double precision, integer)` DOES NOT EXIST.** A PL/pgSQL timing loop
that accumulates `extract(epoch from ...)` into a `double precision` and then calls `round(x, 2)`
fails with `function round(double precision, integer) does not exist`. Declare the accumulators as
`numeric` and cast at the point of assignment. Also: **`(ctid::text::point)[0]` needs the
parentheses** — `ctid::text::point[0]` parses as a cast to `point[]` and fails with
`No operator matches the given name and argument types` while the surrounding `-c` statements keep
running, so the experiment silently measures nothing.
**(28) NEW 2026-12-10: psql's `:var` SUBSTITUTION DOES NOT HAPPEN INSIDE A DOLLAR-QUOTED BLOCK.**
`psql -v sid=3 -f w.sql` where `w.sql` contains `do $$ ... insert into t values(i, :sid); ... $$;`
leaves the literal `:sid` in the function body, psql reports a syntax error, and **if the harness
redirects stderr to /dev/null the session exits instantly and the experiment reports plausible
nonsense** — lesson 23's first E2 attempt showed 4,000 commits in 0.024 s with `wal_records = 0`.
Two fixes, both cheap: **generate one file per session with `printf` and the value baked in** (which
is what trap (1b) already prescribes for the holder scripts), and **always redirect each background
session to its OWN log file and `grep ERROR` it before trusting the numbers.** A zero in a `pg_stat_*`
delta next to a sub-second wall time is the signature.
**(29) NEW 2026-12-10: `pg_stat_wal.wal_sync` IS CLUSTER-WIDE AND ATTRIBUTES THE SYNC TO WHOEVER
ISSUED IT, BUT `wal_sync_time` ONLY ACCUMULATES FOR BACKENDS WITH `track_wal_io_timing = on`.**
That GUC is PGC_SUSET, so `set track_wal_io_timing = on` covers your own session but NOT the
walwriter, which means an asynchronous-commit run shows a nonzero `wal_sync` delta with
`wal_sync_time` of exactly 0 — the syncs were the walwriter's. That is informative, not a bug, but
say which it is in the entry. Also: `wal_sync` is the ONLY instrument for group commit, and it
cannot separate "I issued this fsync" from "someone else's covered me"; the ratio you actually want
is `commits / delta(wal_sync)`, computed by the harness. (This is missing counter #15.)

**(30) NEW 2026-12-11: `pg_stat_checkpointer` DOES NOT EXIST BEFORE PostgreSQL 17.** It was split out
of `pg_stat_bgwriter` in 17, so on this 16.15 cluster `select buffers_written from
pg_stat_checkpointer` fails with `relation "pg_stat_checkpointer" does not exist`. In 16 the columns
are `pg_stat_bgwriter.{checkpoints_timed, checkpoints_req, checkpoint_write_time,
checkpoint_sync_time, buffers_checkpoint, buffers_clean, buffers_backend}`. The cost of this one was
a whole 24-sample, two-minute sampler loop that printed nothing but 24 identical errors — **put the
sampler's query through `psql -c` ONCE before wrapping it in a loop.**

**(31) NEW 2026-12-11: A `ctid` TARGET SET IS SINGLE-USE — AFTER ONE ROUND OF HOT UPDATES IT MATCHES
NOTHING.** Trap (20)'s `where ctid in (select ('('||b||',1)')::tid from generate_series(0,k-1) b)` is
exact the first time and silently matches **zero rows** the second time, because the HOT update put
the new tuple at a new line pointer on the same page. The signature is a round that reports a
plausible-looking ~176-byte LSN advance and then `pg_get_wal_records_info` failing with
`could not find a valid record after <lsn>`. **For a repeatable per-page target set, target by `id`
instead**: with N rows over P pages the rows are laid down in id order, so `where id % (N/P) = 1 and
id <= k*(N/P)` hits exactly k distinct pages, and **HOT guarantees the row never leaves its page**,
so the same predicate works for every round. Verify once with
`count(distinct (ctid::text::point)[0])`.

**(32) NEW 2026-12-11: A `SET` IN ITS OWN `-c` IS LOST — this is trap (21) biting from the other
side.** Repeated `-c` flags are separate transactions, which is what trap (21) *wants* for
`ALTER SYSTEM`; it is exactly wrong for a session GUC. `psql -c "set wal_compression=pglz" -c
"update ..."` runs the update with compression **off** and reports nothing. Put the `SET` and the DML
in **one** `-c`, semicolon-separated: `psql -c "set wal_compression=pglz; update ..."`. The
signature is a compression experiment whose `fpi_length` is identical across codecs.

**(33) NEW 2026-12-11: `group by 1` FAILS WHEN THE SELECT-LIST EXPRESSION CONTAINS AGGREGATES.**
Building a display string like `'x '||resource_manager||' n='||count(*)` and then writing `group by 1`
gives `ERROR: aggregate functions are not allowed in GROUP BY`, because position 1 *is* that
expression. Aggregate and group in a subquery, concatenate in the outer one:
`select 'x '||rm||' n='||n from (select resource_manager rm, count(*) n from ... group by 1) s`.

**(34) NEW 2026-12-11: THE CHECKPOINT LOG LINE IS AN INSTRUMENT, AND IT IS FREE — `log_checkpoints`
IS ON BY DEFAULT IN PG 16.** `checkpoint complete:` carries `wrote N buffers (P%)`, `write=/sync=/
total=`, `sync files=/longest=/average=`, and **`distance=` / `estimate=`, which are exactly
`PrevCheckPointDistance` and `CheckPointDistanceEstimate` in kB** — so the 0.90/0.10 decay in
`UpdateCheckPointDistanceEstimate` is verifiable from two consecutive lines with no instrumentation
at all. `checkpoint starting:` names the cause (`time` / `wal` / `immediate force wait`), which is
the only way to tell a `CAUSE_TIME` checkpoint from a `CAUSE_XLOG` one. Mark the log with
`wc -l` before an experiment and `tail -n +$((MARK+1))` after; grepping the whole file picks up every
previous run. Caveat: the printed values are `(int)(bytes / 1024.0)`, so a kB-arithmetic prediction
can differ from the printed one by one.

**(35) NEW 2026-12-12: `kill -9` LEAVES ZOMBIES THAT BLOCK THE RESTART, AND THE ERROR BLAMES A LIVE
POSTMASTER.** After `pkill -9 -u postgres postgres` the children become `<defunct>` (nobody reaps
them in this container), so their PIDs still "exist" and the postmaster refuses to start with
`FATAL: lock file "/var/run/postgresql/.s.PGSQL.5432.lock" already exists` /
`HINT: Is another postmaster (PID 573) using socket file ...`. **The fix before every restart:**
`rm -f /var/run/postgresql/.s.PGSQL.5432.lock /var/run/postgresql/.s.PGSQL.5432
/var/lib/postgresql/16/main/postmaster.pid`. `pg_ctlcluster` removes `postmaster.pid` itself
("Removed stale pid file") but NOT the socket lock; a bare `pg_ctl` removes neither, which matters
because `pg_ctl ... -W start` is the only way to start without waiting (needed to kill a recovery
mid-flight). Cost of learning this: one wasted crash cycle.

**(36) NEW 2026-12-12: THE END-OF-RECOVERY CHECKPOINT RECYCLES THE WAL YOU JUST REPLAYED — PIN IT
BEFORE YOU CRASH.** `pg_get_wal_records_info` over the replayed range fails after recovery with
`requested WAL segment pg_wal/0000000100000000000000NN has already been removed`, because
`RequestCheckpoint(CHECKPOINT_END_OF_RECOVERY|...)` runs immediately and its `checkpoint complete`
line says `6 recycled`. **`alter system set wal_keep_size='4GB'` + `pg_reload_conf()` (it is
PGC_SIGHUP) before the crash keeps everything** — the same line then reports `0 recycled` — and
`alter system reset wal_keep_size` afterwards. The alternative, capturing the whole inventory before
the `kill -9`, costs a long `pg_walinspect` scan inside the measured window and leaves a gap between
the capture and the kill; pinning is strictly better. **Corollary: `pg_stat_wal` is RESET by crash
recovery**, so a before/after delta across a crash is really "after the crash to now".

**(37) NEW 2026-12-12: THE CROSS-TAG BAND OFFSET IS AN ASSIGNMENT, NOT AN ACCUMULATION.** The offset
for lines past hunk *k* is `(o_k + ol_k) - (n_k + nl_k)` **assigned**, because `o_k - n_k` is already
the cumulative offset before that hunk. Writing `off += (o+ol)-(n+nl)` double-counts it and the error
grows with every hunk: it produced -13 for `xlogrecovery.c` past L2137 where the truth is -7, and
three of eight spot checks failed. **This is why the playbook says to spot-check the mapped lines
against the recovered file — do all of them, not the first two**, since the first hunk is correct
under either formula. Lesson 24's xlog.c table was built as absolute per-band values and is unaffected.

**(38) NEW 2026-12-12: TO EVICT A DIRTY BUFFER WITHOUT A CHECKPOINT, PREWARM A RELATION LARGER THAN
`shared_buffers` FOUR TIMES — AND EXPECT THE BGWRITER, NOT A BACKEND, TO DO THE WRITING.** One pass
of `pg_prewarm('big','buffer')` over a 16,471-page table with `shared_buffers = 16384` evicted
**nothing**: the target pages had `usagecount = 5` and the prewarm's own freshly-read pages
(usagecount 1) were the cheaper victims. `pg_buffercache` shows the countdown — 5, 3, 1, gone on the
fourth pass. **And `buffers_backend` did not move at all** (34,273 throughout) while `buffers_clean`
rose by 574: the bgwriter cleaned every dirty victim before the sweep reached it. So
`pg_buffercache` (`relfilenode`, `relblocknumber`, `isdirty`, `usagecount`) is the instrument for
"is this page on disk yet", and `pg_stat_bgwriter` tells you who put it there.

**(39) NEW 2026-12-12: AN IDLE CLUSTER NEVER CLEANS A DIRTY PAGE.** 400 dirty buffers, 20 seconds of
complete idleness, `buffers_clean` delta = **0**. `BgBufferSync` is driven by the clock sweep's
recent *allocation* rate; with no allocations there is no work and a dirty page sits in memory
indefinitely. Any experiment that needs a page on disk must either CHECKPOINT (which moves the redo
point and is usually fatal to the experiment) or create real buffer pressure per trap (38). **Do not
"wait for the bgwriter".**

**(40) NEW 2026-12-12: THE LOG TIMESTAMPS ARE A MILLISECOND STOPWATCH; THE `system usage` FIELD IS
NOT.** `redo done at ... system usage: CPU: user: 0.00 s, system: 0.00 s, elapsed: 0.00 s` prints
0.00 for anything under 10 ms, which is most small recoveries. The gap between the `redo starts at`
and `redo done at` **log line timestamps** is millisecond-resolution and free: 15 ms vs 116 ms for
the two arms of lesson 25's `wal_consistency_checking` experiment, where both `elapsed:` fields were
useless. Use the timestamps for the duration and the `user:`/`system:` split only for the CPU
breakdown (0.32 + 0.04 inside 0.40 s elapsed = CPU-bound, which IS worth quoting).

**(41) NEW 2026-12-13: `pg_replication_slots` HAS NO `invalidation_reason` COLUMN BEFORE PostgreSQL
17.** `select ... , invalidation_reason from pg_replication_slots` fails with
`column "invalidation_reason" does not exist`; in 16 the only invalidation signal in the view is
`wal_status = 'lost'` plus `restart_lsn` going NULL, and `conflicting` (logical slots only). The
cause is in the **primary's log**, not in the view: `LOG: invalidating obsolete replication slot
"<name>"` with a `DETAIL:` that names the overshoot in bytes. **Mark the log with `wc -l` before the
CHECKPOINT and `tail -n +$((MARK+1))` after** (trap 34's method). This is trap (30)'s shape again:
check a replication/stats column exists with one `psql -c` before you build a script around it.

**(42) NEW 2026-12-13: THE TWO-CLUSTER RECIPE, AND THE DEBIAN TRAP THAT MAKES A `pg_basebackup`
STANDBY REFUSE TO START.** The whole thing takes ~10 s on a 39 MB cluster. In order:
`select * from pg_create_physical_replication_slot('standby1', true, false)` (the `true` is
`immediately_reserve`, and the returned `restart_lsn` is the checkpoint REDO pointer, BEHIND the
current LSN, which is correct); then as **postgres**,
`pg_basebackup -h /var/run/postgresql -p 5432 -D /var/lib/postgresql/16/standby -S standby1 -X stream -R -P`
(0.1 s, 23 MB; `-R` writes `postgresql.auto.conf` with `primary_conninfo` and `primary_slot_name`,
and `standby.signal`). **THE TRAP: Debian keeps `postgresql.conf`, `pg_hba.conf` and `pg_ident.conf`
in `/etc/postgresql/16/main/`, and `pg_basebackup` copies only the DATA directory**, so the new data
directory has no configuration at all and `pg_ctl start` fails. Write a minimal
`$D/postgresql.conf` (`port = 5433`, `unix_socket_directories = '/var/run/postgresql'`,
`shared_buffers`, `hot_standby = on`, `cluster_name`, `logging_collector = off`,
`log_line_prefix = '%m [%p] '`, `log_checkpoints = on`, `dynamic_shared_memory_type = posix`), `cp`
`pg_hba.conf` and `pg_ident.conf` beside it, `chown postgres:` all three and `chmod 600` the conf,
then `su postgres -c "/usr/lib/postgresql/16/bin/pg_ctl -D $D -l /var/tmp/pglab/standby.log start"`.
Do NOT register it as a Debian cluster -- a bare `pg_ctl` with its own `-l` logfile is simpler and
the logfile is the instrument. `pg_lsclusters` will not show it; `ps -eo cmd | grep walreceiver`
will. **The standby's log is the primary instrument for lesson-26-type work**: `redo starts at`,
`consistent recovery state reached at`, `invalid record length at`,
`started streaming WAL from primary at` and the DEBUG2 `switched WAL source from X to Y` all land
there with millisecond timestamps. Set `log_min_messages = debug2` for one restart to get the source
switches, then put it back -- debug2 on a streaming standby is noisy.

**(43) NEW 2026-12-13: `percentile_cont` RETURNS double precision, SO `round(x, 1)` ON IT FAILS.**
This is trap (27) from the other side: `round(avg(us),1)` is fine because `avg(numeric)` is numeric,
but `round(percentile_cont(0.5) within group (order by us), 1)` gives
`function round(double precision, integer) does not exist` even when the ordered column IS numeric.
Cast the whole aggregate: `round((percentile_cont(0.5) within group (order by us))::numeric, 1)`.
The cost is one failed summary query at the end of a long experiment, which is the worst time for it.

**(44) NEW 2026-12-13: `/usr/bin/time` IS NOT INSTALLED IN THIS CONTAINER.** `/usr/bin/time -f "%e"`
fails with `No such file or directory` and, inside a `for` loop, does so once per iteration while the
loop keeps going -- so the measurements never run and the output looks like a tooling complaint
rather than a lost experiment. Use bash: `t0=$(date +%s.%N); ...; python3 -c "print(round($(date +%s.%N)-$t0,3))"`.
Shell's `time` keyword also works but writes to stderr in a format that is awkward to capture per
iteration.

**(45) NEW 2026-12-13: RUN EVERY `psql` THROUGH `su postgres -c`, INCLUDING INSIDE HARNESS SCRIPTS.**
As root, `psql -h /var/run/postgresql` fails with `FATAL: role "root" does not exist` (the default
`pg_hba.conf` is `local all all peer`). The failure mode that wastes time is a harness script whose
first line is `set -e`: it dies on the first query and reports nothing. Write the script to
`/var/tmp/pglab` (chmod 777 -- the postgres user cannot read the scratchpad, see above) and invoke
the whole script with `su postgres -c "bash /var/tmp/pglab/<script>.sh"`, not individual commands.

**(46) NEW 2026-12-13: `data_checksums` CAN BE TURNED ON IN SECONDS, AND LESSON 26 DID.**
`pg_ctlcluster 16 main stop` then
`su postgres -c "/usr/lib/postgresql/16/bin/pg_checksums --enable -D /var/lib/postgresql/16/main"`
converted the whole cluster in a few seconds: **948 files scanned, 2,820 blocks scanned, 780 files
written, 2,820 blocks written**, followed by `Checksums enabled in cluster`, and
`pg_settings` then reports `data_checksums = on / default`. This closes lesson 22's
`XLogSaveBufferForHint` item for free -- with checksums on, `MarkBufferDirtyHint` WAL-logs a
full-page image -- and it is also why lesson 26's idle cluster generated ~16 MB of WAL in its first
minute. **A fresh container is back to checksums OFF**, so any lesson that depends on WAL-logged
hint bits must re-run the conversion (or set `wal_log_hints = on`, which needs a restart and no
conversion). State which one you did in the entry, because it changes the FPI numbers.

**(47) NEW 2026-12-14: `pg_recvlogical -f <file>` APPENDS, AND A STALE FILE SILENTLY DOUBLES YOUR
BYTE COUNT.** The first `pgoutput` measurement of lesson 27 came back at 136,884 bytes for a stream
that is 68,442 -- exactly 2x, because an earlier aborted run had already written the identical
workload to the same path. The signature is a byte count that is a clean integer multiple of the
plausible one. `rm -f` the output file before every run, and sanity-check the total against a
message-by-message parse rather than trusting `stat`.

**(48) NEW 2026-12-14: `order by 3 desc` FAILS WHEN THE ORDER BY IS IN THE OUTER SELECT OF A
CONCATENATING QUERY.** `select a||b||c from (select x, count(*) n, sum(y) b from ... group by 1) s
order by 3 desc` gives `ERROR: ORDER BY position 3 is not in select list`, because the outer select
list has one column. This is trap (33)'s shape from the other side: **put the ORDER BY inside the
subquery**, where the columns still exist. Costs one query at the end of a long experiment.

**(49) NEW 2026-12-14: `pg_get_wal_records_info` NAMES ITS LSN COLUMN `start_lsn`, NOT `lsn`.**
`select lsn, record_type from pg_get_wal_records_info(...)` fails with
`column "lsn" does not exist`. The columns are `start_lsn`, `end_lsn`, `prev_lsn`, `xid`,
`resource_manager`, `record_type`, `record_length`, `main_data_length`, `fpi_length`,
`description`, `block_ref`. (`pg_logical_slot_get_changes` DOES have an `lsn` column, which is where
the confusion comes from -- the two are easy to mix up in the same script.)

**(50) NEW 2026-12-14: `max_replication_slots` IS 10 BY DEFAULT AND AN EXPERIMENT THAT MAKES ONE
SLOT PER ARM WILL HIT THE WALL MID-SCRIPT.** `ERROR: all replication slots are in use` arrives
partway through, after several arms have already run, so the output looks like a single failed
query rather than a lost experiment -- and the failing statement may be the `create` for the arm you
most wanted. **Drop each slot as soon as its arm finishes**, and start every logical-decoding
harness with
`select pg_drop_replication_slot(slot_name) from pg_replication_slots`. Slots survive a restart, so
a leftover from a previous run counts against the limit.

**(51) NEW 2026-12-14: `logical_decoding_work_mem` IS PGC_USERSET, AND `peek_changes` DOES NOT
ADVANCE THE SLOT -- TOGETHER THOSE MAKE A GUC SWEEP FREE.** Put the `SET` and the
`pg_logical_slot_peek_changes` call in **one** `-c` (trap 32), and the same transaction can be
re-decoded at a dozen work_mem values without rebuilding it. That is how lesson 27 bisected the
eviction threshold to 1 kB. Two companions: **`pg_stat_reset_replication_slot('<slot>')` between
arms**, or the counters accumulate across them and `spill_txns` silently reads 2; and **sleep ~1.2 s
before reading `pg_stat_replication_slots`**, because slot stats go through the same
`PGSTAT_MIN_INTERVAL` as everything else (trap 3).

**(52) NEW 2026-12-14: BUILD A CROSS-TAG BAND TABLE FROM THE COMMITS, NOT FROM THE FILES -- IT IS
FIVE CALLS FOR SIX FILES AND FETCHES NOTHING LARGE.** `list_commits` with `path=<file>` and
`sha=refs/tags/REL_16_16`, then the same with `REL_16_15` and `perPage: 1` to learn where the older
tag stops, pins the exact commit set. Then `get_commit` with `detail: "full_patch"` **and a small
`perPage` plus the right `page`** pages straight to the source files and skips the test fixtures --
`ff5ba5f1` is 402 changed lines of which ~250 are contrib specs, and `perPage: 2, page: 4` returned
`decode.c` and `reorderbuffer.c` alone. The `@@` headers are the band table. Lesson 27 mapped
reorderbuffer.c, decode.c, logical.c, snapbuild.c, reorderbuffer.h and pgoutput.c this way without
fetching one byte of the 164 KB file, where lesson 23's fetch-and-diff method needed one large
fetch per file. **Check each band table's total against the two line counts** -- that is the only
free verification -- and say in the entry whether you spot-checked mapped lines against a recovered
file, because the totals check alone is weaker than trap (37) wants. **And a single
line-count-preserving hunk means the line numbers are IDENTICAL at both tags**; say so and move on
(snapbuild.c, @@ -862,7 +862,7 @@).

**(53) NEW 2026-12-14: `wal_level = logical` IS A RESTART AND SHOULD BE RESET WHEN THE LESSON ENDS.**
`alter system set wal_level='logical'` + `pg_ctlcluster 16 main restart` takes ~3 s, and
`pg_settings` then reports `logical / configuration file`. **Reset it afterwards**
(`alter system reset wal_level`, restart, re-verify `replica / default`): at logical level every
catalog write also emits `XLOG_HEAP2_NEW_CID` records (60 bytes each) plus extra invalidations, which
inflates the WAL profile of any later lesson that counts records -- lesson 27 measured 4,176 bytes
over 51 records of logical-only overhead in one ordinary transaction. A fresh container is `replica`.
