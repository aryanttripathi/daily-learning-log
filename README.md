# Daily Learning Log

A daily technical learning log that goes deep. Each entry targets the actual mechanics of a system (storage layouts, wire protocols, scheduler behaviour, failure modes) rather than a feature tour or a summary of marketing pages.

Every lesson is written to be *runnable*: it carries a hands-on exercise you can execute against a real system, at least one structural diagram of the mechanism under discussion, and a source list containing only links that were actually read while writing it.

## How This Works

- **One subject at a time.** The log follows a multi-week *track*: a sequential deep dive into a single database or systems subject. The track's syllabus and progress live in [`TRACK.md`](TRACK.md), which is the single source of truth for what has been taught and what comes next. For a long track, the append-only registers — PR candidates found along the way, and the ledger of open questions with the lesson that owns each — live beside it under [`tracks/`](tracks/); the JanusGraph track's PR candidates are in [`tracks/janusgraph-registers.md`](tracks/janusgraph-registers.md) (volume 1, candidates 1–64, frozen on 2026-11-22) and [`tracks/janusgraph-registers-2.md`](tracks/janusgraph-registers-2.md) (volume 2, candidates 65 on), with numbering continuous across the two.
- **One lesson per day, each building on the last.** Every day takes the first unchecked lesson from the syllabus. Lessons assume everything earlier in the track is known and open with a *Where This Fits* section linking the previous lesson. Missed days are never backfilled; the track simply continues.
- **Scope is handed forward explicitly.** A comment block in `TRACK.md` records, per lesson, what it took, what it deliberately left for a later lesson, which source commit it read, which measurements reproduced, and which did not. That is what keeps a long sequence from re-teaching itself or quietly contradicting an earlier day. `TRACK.md` keeps the notes for the three most recent lessons; older ones roll off into git history, and [`TRACK-ARCHIVE.md`](TRACK-ARCHIVE.md) records the exact commit and blob to read for each lesson range. Nothing is deleted and nothing is duplicated — the lesson documents themselves are the real record.

  A note records what that run *believed*, which is why the corrections are worth keeping a list of. On 2026-10-24 lesson 05 found that lesson 04's handover had confidently asserted an identifier that exists in no branch of PostgreSQL, so a specific claim is worth one fetch to check before building on it. On 2026-10-26 the correction ran the other way, against a *measurement* — lesson 06's "59 heap fetches" turned out to be `rows-on-the-dirtied-block + 1` and reproduced as 58. On 2026-11-04 a third kind: lesson 05's handover had described the in-memory backend as "unordered", and `InMemoryStoreManager` declares **both** scan shapes, so a loose adjective in a note is worth one re-read too. On 2026-11-07 a fourth: lesson 08's handover said `count == 0` is unreachable because `addPadding` forbids it, which is true but is the *second* line of defence — `BASE_ID = 1` means the id authority never offers a zero count at all. A correct claim can still be the wrong reason. On 2026-11-08 a fifth, and the most useful kind: two lessons had *accounted* for `TYPE_LEN_RESERVE` and `MAX_PADDING_BITWIDTH` without spending them, and a note that says "owed to lesson N" is what made the third lesson go looking. On 2026-11-09 a sixth, against an *explanation* rather than a fact: two lessons had recorded that the tail ids of a column are written backward *so that a parse can walk in from the end*, which is true and is not the reason — the backward encoding is the only order-preserving one in the package, and the tail is written that way so it can be used as a sort key. On 2026-11-11 a seventh, which closed a debt rather than correcting one: three separate lessons had written down *obligations* for lesson 13, and all three were discharged in one reading. On 2026-11-12 an eighth, the plainest kind: lesson 13's note had listed `attributes.custom.*` as a `FIXED` option, and it is `GLOBAL_OFFLINE`. On 2026-11-14 a ninth, and it is about a mechanism's *layer* rather than its content: lesson 15 had recorded that a property write's `upsert` flag "promises the commit path that a later delete must read the database", and lesson 16 found that the commit path never reads the flag at all — its single consumer is `StandardVertexProperty.remove()`, one layer up. On 2026-11-15 a tenth, and the mildest: lesson 16's "phases 1-4 touch storage only to take locks" is true of three of those four phases and false of the third, which issues slice queries from a parallel stream — a *refinement*, logged as one rather than dressed up as a correction. On 2026-11-16 an eleventh, and the first that corrected a *method* rather than a fact: lesson 17 had handed lesson 18 a falsifiable conjecture **and** a reproduction recipe, and the conjecture turned out to be right while the recipe could not have worked — it named BerkeleyJE, which advertises `locking(true)` and therefore never runs the locking code the conjecture is about. A note can be correct about *what* to check and wrong about *where*, and the second error is the expensive one, because it fails silently as a passing exercise. A handover note is not only a correction channel; it is what makes a lesson arrive with questions instead of a blank page. On 2026-11-29 a twelfth, and the most valuable shape so far — a superseded *method* rather than a fact: lesson 09 had concluded from the missing debug symbols that any lesson needing to read a C-level table must find another way, and lesson 12 found that a static table feeding a `LOCKMODE` is readable straight out of `pg_locks`, while lesson 08's per-file patch check was replaced by comparing git blob SHAs against upstream's. A note that records *how* a run got its evidence outlives one that records only what the evidence was. On 2026-11-30 a thirteenth, and it closed a *premise* rather than a claim: lesson 12 handed lesson 13 the update-chain WAL multiplier as "the cheapest high-value experiment available (one hour, no rebuild)", and lesson 13 established that it is not reachable with a two-session rig at all — a repeatable-read session that can see an old version gets a serialization failure, and a read-committed one is walked forward to the latest version before the lock is taken. The item was reassigned to lesson 33 rather than carried as cheap. **An estimate in a handover is a claim too.** On 2026-12-01 a fourteenth, and it is about a note's *instrument* rather than its content: lesson 13's handover named the `sed` one-liner that re-enables `deb-src`, and on the eighth run the usual `grep -q deb-src` guard in front of it reported success without the edit ever happening, because the stanza *comment* in `ubuntu.sources` contains the string. A recorded command can rot in a way a recorded fact cannot — by still running and silently doing nothing. On 2026-12-02 a fifteenth, of exactly that instrument kind and found the same way: lesson 14's note listed the Debian patch series' file set correctly, but the `grep '^+++ b/'` that produces it silently omits one patch, because `pgstat-report-conflicts-immediately.patch` uses `i/` and `w/` prefixes rather than `a/`/`b/`. The recorded *list* was right and the recorded *command* could not have produced it. On 2026-12-04 a sixteenth, and it is the same instrument kind one layer down: the big-file recovery path that `TRACK-ARCHIVE.md` documents works, but `jq -r` and `json.load`-then-`write` both append a trailing newline the original file does not have, so the recovered copy is one byte long and its blob SHA does not match. A recorded *verification step* can fail for a reason that has nothing to do with the thing being verified.
- **A separate Daily Diff digest every day.** Alongside the lesson, each day folder has a `daily-diff.md` covering an edition of [The Daily Diff](https://tdd.cat/): a point-wise summary plus a deep dive on the single most significant item, with its source link followed and the underlying thing read. A digest covers the newest edition not yet covered, says which one it is, and records how it was found. When no new edition has published, the digest says so explicitly rather than inventing items.

  **tdd.cat's endpoints are independently cached and disagree with each other, and thirty consecutive runs produced thirty different lead/lag patterns.** The front page, [`/md`](https://tdd.cat/md), the dated `https://tdd.cat/{YYYY-MM-DD}.md` permalink, the dated `https://tdd.cat/{YYYY-MM-DD}/` page, [`/archive/`](https://tdd.cat/archive/), [RSS](https://tdd.cat/rss.xml) and the per-edition PDF have each been observed leading, lagging, failing or disagreeing while the others worked. **The procedure, as it stands after the 2026-11-16 amendment:**

  1. Fetch the front page and [`/archive/`](https://tdd.cat/archive/) and take the **maximum** date either names. A *larger* archive maximum is a reason to probe that date; a *smaller* one is no reason to doubt the front page (2026-11-05).
  2. **Then probe `https://tdd.cat/{today}/` and `https://tdd.cat/{yesterday}/` directly**, because a published edition can be absent from *both* indexes while they agree with each other (2026-11-13, and again 2026-11-15). Try the no-slash form too — the trailing slash is part of the cache key and the two forms have disagreed in one run (2026-10-28).
  3. **Check the `TRACK.md` session log in both directions** before concluding anything: a floor, so a run does not re-digest the edition the previous entry covered (2026-11-07), and a ceiling, so it does not skip an uncovered one by invoking the fallback mechanically (2026-11-09).
  4. **Fallback, last resort only:** if the newest available edition is one a previous entry already digested and no newer edition exists, state the gap with timestamps and endpoints checked, then go deep on **one item from that edition the previous digest did not cover**, saying in the document that that is what is happening (2026-11-08).
  5. Identify editions by **date**, never by the archive's edition number, which has been observed moving backwards. Take the item count from the endpoint you took the items from and say which one that was — the HTML and PDF renderings of one edition have disagreed 43 against 33 (2026-10-24). Edition size carries no information about completeness (2026-11-10). A large edition's page can exceed the ~100 KB one WebFetch returns, so its tail needs a second call with an offset (2026-11-11, used for real on 2026-11-13, and again on 2026-11-29, 2026-11-30, 2026-12-01 and 2026-12-02).
  6. **If the best item in an edition cannot be verified, pick another and say why** (2026-11-15). XRAID was the most on-topic item in the 2026-11-14 edition and both of its primary sources — the mailing-list archive and the author's slides — are robots-disallowed, with the secondary report stating outright that it does not describe the mechanism. A digest says that and deep-dives something it could actually read, rather than filling the gap with plausible generalities. **2026-11-30 is the cheap version of the same check:** the front page's most on-topic item (a "PostgreSQL lock inspector (WASM)" tool) turned out, once its repository README was actually fetched, to be a Docker-based Rust CLI that starts a `15-alpine` container — no WASM anywhere in the documentation. One fetch before committing to an item is worth more than a paragraph written around its title. **2026-12-01 produced the third variant and the cheapest of the three:** the same Locksmith tool led the 11-28 edition, and its own page returned **110 bytes of head markup with no body at all** — a client-rendered app. The digest said so in one line and deep-dived S3-FIFO instead, where the ACM DOI also refused but the authors' reference implementation was readable on GitHub. **When a paper will not fetch, read its code.** **2026-12-02 added a fourth variant, and it is the one to watch for, because the page loads fine:** the edition's biggest *news* was AWS putting DuckDB under Athena, and the announcement fetched perfectly — roughly 400 words of product copy with two performance figures, a region list, no engine version, no execution detail and no compatibility notes. **A page that loads and says nothing is as dead an end as one that will not load**; the digest said so explicitly and deep-dived a PostgreSQL `numeric` fast-path item instead, whose mechanism was verifiable against `numeric.c` at the track's own pinned commit. **2026-12-04 added a fifth, and it is the subtlest, because the page is substantive and the *headline* is the problem:** circleback.ai's "moving meeting search off Postgres and pgvector" turns out, in its own words, to be "we had 1.7 TB of those and **no vector index**", which makes it a sharding-and-permissions story rather than an engine story. **Quote the post's own disclosing sentence and let it do the work** — do not repeat the headline, and do not editorialise past what the text supports.

  **2026-11-30: the archive's `Latest >` link was fetchable, and that changed the answer.** `/2026-11-30/` returned `client_error`; the **front page served 2026-11-28** at 36 stories; `/archive/` named **2026-11-29** as *"Latest"* across 154 editions — and unlike the previous run, **`/2026-11-29/` returned HTTP 200 with the full 42-story edition.** The maximum *fetchable* edition was therefore the one the archive advertised, not the one the front page served. **The addition to the 2026-11-29 rule is narrow but real: the front page's own edition date is preferred over the archive's `Latest >` link only when the archive's link cannot be fetched. Try it before preferring the front page.** The tail rule ran three times out of three in one run, recovering 36 of 36 and 42 of 42 items verbatim at offsets 39975 and 39964. The 11-28 edition went into the fallback pool: fetchable, read in full, uncovered.

  **2026-12-01: the fallback pool paid out, and nothing broke.** `/2026-12-01/` and `/2026-11-30/` both returned `client_error`; the front page served **2026-11-29** at 42 stories and `/archive/` **agreed**, naming 2026-11-29 as *"Latest"* across 154 editions — the same edition the 2026-11-30 run had already digested. So the maximum *fetchable* edition was a covered one, and the **2026-11-22 sub-rule fired exactly as written**: digest the whole uncovered edition in the pool (2026-11-28, 36 stories) before falling back to a single spent item. Recovered 36 of 36 verbatim, items 1-22 then 23-36 at offset 39964, terminating on the page's own *"End of Edition"* line. No rule changed, so there is no new table row below. (Editions covered to date: 2026-11-08 through 2026-11-29 inclusive. The pool is empty of whole editions again; four unspent single items remain, two from 2026-11-06 and two from 2026-11-18. **2026-11-30 and 2026-12-01 are uncovered and 11-30 should be retried first.**)

  **2026-12-02: a seventh shape, and it inverts the framing rather than adding to it.** Both dated
  pages failed — `/2026-12-02/` and `/2026-12-01/` returned `client_error` — while **the front page
  served the 2026-12-01 edition at 61 stories**, a full edition *newer* than the newest dated URL
  that would answer. Every earlier rule treats the front page as the laggard to be probed past
  ("a floor, never a ceiling", 2026-11-27); here it was the only endpoint that had the newest
  edition at all. The honest generalisation is not another ordering but the absence of one:
  **the dated URL is unreliable in both directions, so fetch the front page every run and take
  whichever edition is newest and uncovered, wherever it came from.** The maximum-fetchable rule
  already produces the right answer; what changes is that the front page can be the thing it
  maximises over. Recovered 61 of 61 items verbatim — 1-60, then the tail at offset 99000 —
  matching the page's own stated count and terminating on its *"End of Edition — Tuesday,
  December 1, 2026"* line. (Editions covered to date: **2026-11-08 through 2026-12-01 inclusive**;
  11-30 and 12-01 were both closed, 11-30 by the previous run's pool entry and 12-01 by this one.
  **2026-12-02 onward are uncovered and 12-02 should be retried first.** Four unspent single items
  remain, two from 2026-11-06 and two from 2026-11-18.)

  **2026-12-03 is the 2026-12-02 shape again with the roles swapped, and `/archive/` settled it in
  one fetch.** `/2026-12-03/` returned `client_error` (not yet published at 09:04 IST); the front
  page served **2026-12-01** at 61 stories, an edition the previous run had already digested; and
  `https://tdd.cat/2026-12-02/` — a dated URL that had failed the day before — returned **HTTP 200
  with 65 stories**. So within two runs the front page was a day *ahead* of every dated URL and then
  a day *behind* one, which is the strongest evidence yet that **there is no ordering to learn**.
  The practical addition is about cost rather than rules: **`/archive/` lists the newest editions
  with their story counts, so one fetch of it tells you what exists before any probing**, and it
  confirmed 12-02/65 as the newest edition in existence and named no 12-03. The maximum-fetchable
  rule needed no amendment. The tail recovery behaved differently and it is worth recording: the
  12-02 page was 107,545 characters and the offset re-fetch at 99,000 returned only the final four
  headlines plus the *"End of Edition — Wednesday, December 2, 2026"* line, so **pagination recovers
  the tail but not the middle** — cross-check the recovered count against the masthead rather than
  assuming completeness. (Editions covered to date: **2026-11-08 through 2026-12-02 inclusive**.
  **2026-12-03 onward are uncovered and 12-03 should be retried first.** Four unspent single items
  remain, two from 2026-11-06 and two from 2026-11-18.)

  **2026-12-04: nothing published for two consecutive days, and all four endpoints agreed about
  it.** `/2026-12-04/` and `/2026-12-03/` both returned `client_error`; the front page served
  **2026-12-02** at 65 stories; and `/archive/` named **2026-12-02** as its newest across 157
  editions. The 12-02 edition was digested by the previous run, so the maximum *fetchable* edition
  was a covered one and **no uncovered edition existed anywhere** — the first time all four
  endpoints have agreed on a state that leaves nothing to cover. The digest tabulates the four
  attempts, says plainly that there is no 2026-12-04 edition, and then spends an unspent item from
  the newest available edition under an explicit *"not today's edition"* heading, which is the
  2026-11-08 fallback rule applied one step further out. No rule changed. (Editions covered to
  date: **2026-11-08 through 2026-12-02 inclusive**. **2026-12-03 and 2026-12-04 are both
  uncovered because neither published; retry 12-03 first.** Unspent single items: two from
  2026-11-06, two from 2026-11-18, and six named at the end of the 2026-12-04 digest from the
  12-02 edition.)

  **2026-12-05 corrects the 2026-12-04 entry above, and the correction is the useful part.** That
  run concluded that no 2026-12-03 or 2026-12-04 edition existed, because all four endpoints agreed
  and `/archive/` named 2026-12-02 as its newest across 157 editions. On 2026-12-05 `/archive/`
  lists **159 editions including 2026-12-03 (58 stories) and 2026-12-04 (68)**. They had not
  published *at 09:00 IST*; they published later the same day. **So "nothing published" is a claim
  no run is in a position to make at fire time, and no run should record it.** Record "not yet
  published at fire time" and leave the edition uncovered — a later run will find it. This run took
  the maximum fetchable *uncovered* edition, which was 2026-12-04, exactly as the standing rule
  says; `/2026-12-05/` returned `client_error` as usual, and one fetch of `/archive/` settled what
  existed before any further probing. **The cheap procedure is now: `/archive/` first, every run.**
  (Editions covered to date: **2026-11-08 through 2026-12-02 inclusive, plus 2026-12-04**.
  **2026-12-03 — 58 stories, fetchable — is uncovered and is the only gap in the range.** Unspent
  single items: two from 2026-11-06, two from 2026-11-18, five from 12-02, and five named at the
  end of the 2026-12-05 digest from the 12-04 edition.) **One new operational fact, and it is about
  the tool rather than the site:** two `WebFetch` calls to the *same host* in one turn get one of
  them `RATE_LIMIT_EXCEEDED`. Fetch one page per host per turn, or pair fetches across hosts.

  **2026-11-29: a sixth disagreement shape, and the front page carried the edition itself.** All
  three dated pages — `/2026-11-29/`, `/2026-11-28/`, `/2026-11-27/` — returned `client_error`, yet
  the **front page served the 2026-11-27 edition** at 41 stories while `/archive/` still named
  2026-11-26 as *"Latest"* across 151 editions. The maximum *fetchable* edition was therefore the
  front page's own, it was uncovered, and no fallback was needed. **The rule that handled it is
  already written (2026-11-27: the front page is a floor, take the maximum fetchable edition), and
  the addition is narrower: prefer the front page's own stated edition date over the archive's
  `Latest >` link when they disagree, because the 2-day settling window makes the archive the
  laggard more often than the leader.** The run also solved the large-edition tail problem for good:
  the page returned 39,975 of 69,309 characters verbatim (items 1–23), and **a second request asking
  only for positions 24–41, re-fetched at an offset, returned all 18 remaining items verbatim** —
  41 of 41, matching the page's own stated count. Ask for an offset re-fetch; never accept a
  summarised tail.

  **2026-11-28 broke nothing and is recorded here for that reason.** Both `/2026-11-28/` and
  `/2026-11-27/` returned `client_error`; the front page named 2026-11-26 at 46 stories and
  `/archive/` **agreed**, marking 11-26 as *"Latest"* across 151 editions. The maximum fetchable
  edition was therefore one the previous run had already digested, and the **fallback-pool rule
  added on 2026-11-22 fired exactly as written** — digest a whole uncovered edition before falling
  back to a single spent item — closing the 2026-11-23 edition (54 stories). A rule that works on
  its first real test is worth one sentence, not a table row.

  **There is no leader endpoint and no usable negative signal.** Every rule of the form "poll X first" has been killed on its first or second test, and a `client_error` on a dated page is a statement about one minute, not about whether the edition exists or will. The first-party explanation, found 2026-10-24, predicts the whole pattern: the front page states that *"Editions are published with a 2-day settling window so the highest-signal discussions and insights surface"* — so the front page and archive surface the *settled* view while RSS and the dated permalinks can expose an edition before it has settled.

  The full 28-row per-run observation log that produced these rules is preserved in this file's **git history**; the last commit carrying it in full is the one immediately preceding the 2026-11-14 entry. It was rolled off here under the same convention `TRACK.md` uses, because its own last five rows recorded nothing new and said future rows were worth writing only when something broke. The twelve runs that actually changed a rule:

  | Run | What it broke | The rule that replaced it |
  |---|---|---|
  | 2026-10-19 | `/archive/`, the front page **and** RSS agreed on one edition and were all wrong; the dated `.md` served a 22-item edition none of them knew existed | **Agreement among the cheap endpoints is not evidence of currency.** Probe forward |
  | 2026-10-24 | RSS was the only one of five endpoints that knew the edition existed; the HTML and PDF for one date printed 43 items and 33 | Item counts are **not** a cross-endpoint correctness test; the trailing-slash dated page is not dead; an unlinked archive date proves nothing. Found the 2-day settling window |
  | 2026-10-27 | `/archive/` did not mention a date at all while that date's complete 42-story edition was serving | Archive **silence proves nothing**, and the maximum-date procedure alone would have missed it — probe one and two days *forward* |
  | 2026-10-28 | The trailing-slash form denied a 38-story edition that the identical path **without** the slash served minutes later | **The trailing slash is part of the cache key**; both forms are separate endpoints. The last usable negative signal dies |
  | 2026-10-30 | Both dated-page forms denied an edition RSS was publishing; the dated `.md`, retired six runs earlier, served it complete | A false-negative history is no reason to distrust an endpoint's *answers*. The `.md` permalink returns as a **last** resort |
  | 2026-10-31 | A date recorded as non-existent the previous day existed with 47 stories | A `client_error` is a timestamped observation, **never a fact about the date** |
  | 2026-11-02 | RSS named an edition, with pubDate and story count, whose own permalink 404'd; "poll the archive first" failed on its first test | **RSS's presence is the only positive signal that has never been wrong.** Nothing's absence or error means anything |
  | 2026-11-03 | The front page's apparent fixed one-day offset, and RSS-as-leader, both died in one run | **Stop deriving an ordering.** Nineteen runs, nineteen patterns. Fetch, state the edition, cross-check |
  | 2026-11-05 | The archive reported an older maximum than the front page was serving | The cross-check is **one-way**: only the archive's *excess* carries information |
  | 2026-11-09 | Two dates reported missing the previous day had both published, and a mechanical fallback would have re-read a spent edition | The session-log **floor and ceiling** pair |
  | 2026-11-13 | The front page and `/archive/` **agreed** and were both a day behind a complete 66-story edition neither indexed | **After taking the maximum, probe the dated URL for today and yesterday directly.** Used in anger on 2026-11-14 and again on 2026-11-15 |
  | 2026-11-16 | `/archive/` named a 49-story edition as *"Latest"* while the front page served the previous one, and the dated page for the edition the archive named returned a `client_error` — then served it complete on a retry 13 minutes later | **A dated-URL `client_error` is not evidence of non-existence when `/archive/` lists that date with a story count — retry it later in the same run before invoking the fallback.** The two indexes can disagree, and the archive can be the one that is right |
  | 2026-11-17 | The two indexes disagreed a second consecutive time, with the **front page ahead** both times (front page serving 2026-11-16 / 37 stories, `/archive/` still naming 2026-11-15 as *"Latest"* and unchanged at 140 editions) | **The negative signal has one narrow valid form: `/archive/` not listing the date *at all* while the front page serves an earlier edition means the edition has genuinely not published.** A `client_error` alone still means nothing; a disagreement alone still means take the maximum |
  | 2026-11-19 | The two indexes **agreed** and were both correct, ending the three-run streak of the front page running ahead: front page 2026-11-18 / 61 stories, `/archive/` naming 2026-11-18 as newest and listing 11-01 through 11-18, and the dated URL for *today* a `client_error` | **Agreement is not itself evidence of either state** — 2026-11-13 recorded agreement that was wrong, this run records agreement that was right. The max-of-both-plus-probe procedure handles both without needing to know which; keep it |
  | 2026-11-21 | A **third** disagreement shape, and a new one: `/archive/` advertised a complete edition the site would not serve — its `Latest >` link and a calendar cell both pointed at `/2026-11-20/` with the title *"50 stories"*, while the front page served 2026-11-19 / 61 stories and `/2026-11-20/` returned `client_error`. The uncovered 11-19 edition was readable, so no fallback was needed | **Take the maximum *fetchable* edition, not the maximum advertised one.** The archive's excess still carries information (2026-11-05) and a `client_error` still is not proof of non-existence (2026-11-16), but when an uncovered edition is readable *now*, digest that and carry the disagreement forward rather than retrying or falling back |
  | 2026-11-22 | A **fourth** disagreement shape, and the inverse of the third two runs later: `/archive/` ran **ahead of the front page and was right**. The front page served 2026-11-20 / 50 stories while `/archive/` reported 146 editions with its `Latest >` link on `/2026-11-21/`, listed 11-21 as *"47 stories"*, and `/2026-11-21/` returned **HTTP 200** and served it | **The existing rule already covers it: take the maximum *fetchable* edition.** Four shapes are now on record — archive silent, archive behind, archive advertising an edition the site won't serve, archive ahead and correct — and the max-of-both-plus-probe procedure handles all four without needing to know which. **New sub-rule:** when taking the maximum skips an edition that was readable *now* (2026-11-20 here), record it in the **fallback pool**; a later run with no new edition should digest that whole uncovered edition before falling back to a single spent item |
  | 2026-11-27 | A **fifth** shape, and the first in which the **front page was simply wrong**: it named 2026-11-25 / 53 stories, while `/archive/` listed 2026-11-26 as *"Latest"* at 46 stories **and** `https://tdd.cat/2026-11-26/` served that edition with HTTP 200. The front page was a full edition behind a page that was loading fine | **The front page is a FLOOR, never a ceiling — this supersedes the 2026-11-25 rule that made it the currency signal.** Procedure: try today's slash form, then fetch *both* the front page and `/archive/`, take the maximum *fetchable* edition across all three, and probe the slash form for any date either index advertises. No single endpoint is authoritative; the probe is |
  | 2026-11-29 | A **sixth** shape: all three dated pages `client_error` while the **front page served the uncovered 2026-11-27 edition itself** at 41 stories and `/archive/` still named 2026-11-26 as *"Latest"* | **Prefer the front page's own stated edition date over the archive's `Latest >` link when they disagree** — the settling window makes the archive the laggard more often than the leader. And the tail rule became routine: a second request for named item positions, re-fetched at an offset, recovered 41 of 41 items verbatim |
  | 2026-11-30 | The 2026-11-29 rule, one run after it was written: the front page served 2026-11-28 / 36 stories, `/archive/` named 2026-11-29 as *"Latest"* across 154 editions, and **`/2026-11-29/` served all 42 stories with HTTP 200** | **Try the archive's `Latest >` link before preferring the front page's own date.** The front-page preference applies only when the archive's advertised edition cannot be fetched; the maximum *fetchable* edition remains the rule, and the skipped-but-readable 2026-11-28 edition goes into the fallback pool (2026-11-22's sub-rule) |
  | 2026-12-02 | The direction of every front-page rule: `/2026-12-02/` **and** `/2026-12-01/` both returned `client_error` while the front page served **2026-12-01 / 61 stories** — newer than any dated URL would answer | **The front page is not a laggard either; the dated URL is unreliable in both directions.** Stop ranking endpoints: fetch the front page every run and take whichever edition is newest *and* uncovered, from whichever endpoint has it. The maximum-fetchable rule is unchanged — the front page is simply one of the things it maximises over, and can be the winner |
  | 2026-12-04 | Nothing — and that is the entry. All four endpoints **agreed** that 2026-12-02 was the newest edition in existence, and it was already covered, so for the first time there was no uncovered edition anywhere | **No rule changed.** The 2026-11-08 fallback was applied one step further out: state the gap with every endpoint and timestamp, then spend one item from the newest available edition under a heading that says it is not today's news. A run with nothing to cover should say so in a table, not reach for an older edition silently |
  | 2026-12-05 | The 2026-12-04 entry's own conclusion: `/archive/` now lists 2026-12-03 (58 stories) and 2026-12-04 (68), both of which that run recorded as never published. They published *after* 09:00 IST | **A run cannot observe non-publication, only non-publication-yet.** Never write "no edition published"; write "not yet published at fire time" and leave it uncovered for a later run to pick up. And since `/archive/` is the one endpoint that lists dates *with* story counts, fetch it **first** every run — it costs one call and tells you what exists before any dated-URL probing. Separately: two `WebFetch` calls to one host in a single turn get one `RATE_LIMIT_EXCEEDED` |
- **Tracks end with a capstone.** When every lesson is checked, that day's document is a capstone assembling the whole system end to end. The subject moves to *Completed Subjects* in `TRACK.md`, and a new track begins.
- **Some tracks are reading sessions, not lessons.** A track whose `mode` is `contributor-reading` targets a codebase the reader intends to contribute to. Those entries do not explain the code; they point at the exact files to open at a pinned commit, give the minimum map needed to read them efficiently, pose questions whose answers are in the code, and list live upstream issues the reading touches. The other half of each entry is a **`## My Notes`** section written by the reader, and the next session opens by answering the open questions left there. An entry whose `My Notes` stays empty did not count, and the next run says so. **A track can change mode mid-flight**, and the JanusGraph track did on 2026-11-03: a reading-session track whose `My Notes` stays empty for several consecutive sessions is generating guides nobody reads, so the mode flips to `lesson` and the entries start answering their own questions. Entries keep whatever shape they shipped with; the mode only governs what comes next.

## Current Track

**PostgreSQL Internals**: **Lesson 20 of 35** next · mode `lesson` · 19 shipped · [syllabus and
progress &rarr;](TRACK.md) · [run playbook &rarr;](tracks/postgresql-run-playbook.md)

The track was paused on 2026-10-30 after lesson 10 so that JanusGraph could be the active subject.
That track completed on 2026-11-26 and its capstone shipped on 2026-11-27, so PostgreSQL resumed at
lesson 11 on 2026-11-28 after a 29-day gap. **Lesson 12 closed Part II on 2026-11-29, lesson 13
opened Part III on 2026-11-30, and lessons 14 through 19 followed one per day on 2026-12-01 to
2026-12-06. Lesson 19, VACUUM itself, closed Part III; lesson 20 is Part IV — Serializable Snapshot
Isolation — on its own.**

The source is **pinned in `TRACK.md`'s front matter**: Ubuntu source package `postgresql-16`
16.15-0ubuntu0.24.04.1, re-fetched and checked per file. Lesson 12 introduced a stronger check than
reading the Debian patch series, and it is now the standard: **compute each local file's git blob
SHA and compare it against upstream's, which a GitHub directory listing returns for free.** Lesson
13 verified **eleven** files equal to upstream `REL_16_15` byte for byte across four directory
listings, lesson 14 **fourteen** across eight, lesson 15 **eleven** more across five, lesson 16
**twelve** across six, lesson 17 **eleven** across four, lesson 18 **thirteen** across seven, and
lesson 19 **nine** across five — which is why those entries' source links are permalinks to the
exact bytes read rather than to a branch. Lesson 19 also noted the detail that makes the method pay
twice: asking a directory listing for `html_url` alongside `name` and `sha`, with `sha` set to the
upstream commit, hands back the exact permalink to cite, so one call both proves byte-equality and
supplies the link.
Lesson 15 added the two refinements the method still needed: for a file Debian *does* patch
(`bufmgr.c`, 2 bytes apart), the cited line numbers are argued from the single patch hunk being
line-count preserving and sitting past the code in question; and for a file too large to argue about
(`numeric.c`, 302,599 bytes), the whole file is fetched from upstream and hashed, which proves
byte-equality outright and lets the cited line numbers be checked against the upstream text itself.
Lesson 17 added the cheap refinement in the other direction: the **listing** count, not the file
count, is what a run pays for, so grouping the files by directory before fetching got eleven files
verified in four listings rather than six.

**Next: lesson 20 — Serializable Snapshot Isolation: SIREAD locks, the dangerous-structure test,
and false positives.** It is the whole of **Part IV** on its own and a clean break: it reads
`storage/lmgr/README-SSI` and `predicate.c`, neither of which this track has opened. It arrives with
one thing already established — lesson 19's TID-recycling interlock, which bounds what VACUUM may
recycle and therefore interacts with the granularity at which `SIREAD` locks are held.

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

## Paused Tracks

**None.** The PostgreSQL track was the only paused subject and it has been active again since
2026-11-27, with its first post-pause entry on 2026-11-28.

The `tracks/` folder therefore holds no paused syllabus at the moment. What it does hold is
[`tracks/postgresql-run-playbook.md`](tracks/postgresql-run-playbook.md) — the active track's
operational knowledge: the pre-installed cluster, how source provenance is proved, how to recover a
file too large for one tool call, and twenty cumulative measurement traps — plus the JanusGraph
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
