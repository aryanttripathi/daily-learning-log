# RocksDB Track — Run Playbook, Volume 2

**Continuation of [`rocksdb-run-playbook.md`](rocksdb-run-playbook.md), started 2026-12-31 by the lesson 08
run.** Volume 1 is **CLOSED** and remains authoritative for traps **R1–R17**; it is unchanged and is **still
read every run**. New RocksDB traps go here.

**Why a volume 2.** Volume 1 reached 53,791 bytes. Adding this run's two traps and its standing notes took it
to **63,268**, inside trap (83)'s 64 KB cap by 2.2 KB — one more run's worth of notes and a push would be
refused outright, and trimming volume 1 to make room would destroy content the AS TAUGHT notes cite by number.
**Numbering is continuous and `R`-prefixed across both volumes and is never renumbered.** Container,
push-ceiling, GitHub-tool and Daily Diff traps still go into
[`postgresql-run-playbook-3.md`](postgresql-run-playbook-3.md) on the global numbering, as before.

**Contract for every run, unchanged:** read both RocksDB volumes and all three PostgreSQL volumes before the
first measurement, and update the newest volume in the same push when you learn something.

## (R18) ON 8.9.1, A READ-ONLY HANDLE REPORTS **NO** BLOCK-CACHE OR DB-LAYER STATISTICS FOR A POINT LOOKUP. RUN THE 2×2 BEFORE QUOTING ANY CACHE COUNTER.

Added 2026-12-31 by the lesson 08 run, and it is the most important entry in this file: four lessons of this
track were one option away from publishing zeros as facts.

Identical DB directory, identical `Options` (same `statistics` shared_ptr, `set_stats_level(kAll)`), identical
572 point lookups of present keys. Only the open call and the read API differ; "inserted" is
`ΔCache::GetUsage()`, what demonstrably entered the cache.

| open | read API | inserted | `CACHE_ADD` | `DATA_ADD` | `INDEX_HIT` | `BYTES_WRITE` | `MEMTABLE_MISS` | `KEYS_READ` |
|---|---|---|---|---|---|---|---|---|
| `DB::Open` | `Get` | 459,592 | 111 | 109 | 572 | 457,584 | 572 | 572 |
| `DB::Open` | batched `MultiGet` | 459,544 | 111 | 109 | 18 | 457,552 | 572 | 0 |
| `OpenForReadOnly` | batched `MultiGet` | 459,464 | 111 | 109 | 18 | 457,456 | 572 | 0 |
| **`OpenForReadOnly`** | **`Get`** | **459,432** | **2** | **0** | **0** | **7,616** | **0** | **0** |

**Exactly one cell is blind**, and the legacy `MultiGet(ro, keys, values)` overload is blind with it; only the
batched `MultiGet(ro, cf, n, ...)` reports. `DB::GetDBOptions().statistics.get()` compares **equal** to the
pointer passed in, in every row — the statistics object is not the problem, so do not go looking there.

**The control, which must be run first.** Same 572 lookups against **absent** keys: `BLOOM_FILTER_USEFUL` 565
and `BLOOM_FILTER_FULL_POSITIVE` 7 in **both** modes, identical to the digit, while `BLOCK_CACHE_FILTER_HIT`
is 572 read-write and **0** read-only.

> **THE RULE. Tickers recorded inside the table reader through `rep_->ioptions.stats` survive a read-only
> open — `BLOOM_FILTER_*`, `BLOCK_CHECKSUM_COMPUTE_COUNT`, and the open-time `BLOCK_CACHE_*` ticks taken on
> `UpdateCacheInsertionMetrics`'s `get_context == nullptr` branch. Everything routed through
> `GetContext::get_context_stats_` or recorded by the DB layer does not: every `BLOCK_CACHE_*` tick taken on
> a `Get`, plus `MEMTABLE_MISS`, `NUMBER_KEYS_READ`, `BYTES_READ`, `GET_HIT_L0`.**

So **lesson 06's FP work stands** (filter tickers), and `565 + 7 = 572` is itself proof that path was fully
instrumented. Anything reaching for a cache counter must open read-write or use the batched `MultiGet`.

**Mechanism unresolved and recorded as such** (register C5). `~GetContext() = default` (`get_context.h` L141);
`ReportCounters()` appears in four files at the pin, not including `db/version_set.cc`. 8.9.1 *does* call it
from `Version::Get` (`version_set.cc` L2435/L2444/L2517, guarded by `db_statistics_ != nullptr`, itself from
`cfd_->ioptions()->stats` at L2188) and *does* have `DBImplReadOnly::GetImpl` with its own
`RecordTick(stats_, MEMTABLE_MISS)` (L116). **The pin deletes the whole override.** Either the 8.9.1 override
is off the path or `Version::db_statistics_` is null while `ImmutableOptions::stats` is not — settling it
needs this track's first source build. **Do not claim the pin is fixed; it was not measured.**

**The inverted twin.** 8.9.1's `RetrieveMultipleBlocks` verifies with a bare `VerifyBlockChecksum` and ticks
nothing (v8.9.1 `block_based_table_reader_sync_and_async.h` L225), so `BLOCK_CHECKSUM_COMPUTE_COUNT` is blind
to batched `MultiGet` there — **3** after a batched `MultiGet` that read 109 data blocks, against **112** for
the same work through `Get`. The pin closed it (L936-L941). **The two oracles are blind to opposite paths and
the iterator is the only read path both can see.** When in doubt, measure with an iterator.

## (R19) THE OWNERSHIP INSTRUMENTS: THREE COUNTERS, ONE IDENTITY, AND ONE OPTION THAT SILENTLY ZEROES A PINNING EXPERIMENT.

Added 2026-12-31 by the lesson 08 run. The harness to reuse for items 16, 17 and 24.

**1. Three states, three counters**, for the same file and the same two blocks: *owned*
(`cache_index_and_filter_blocks = false`) → `estimate-table-readers-mem` **9,569**, cache at its floor;
*cached* → `trm` **1,953**, `GetUsage` **7,880**, `GetPinnedUsage` at the floor; *cached + pinned* → identical
cache contents, `GetPinnedUsage` **7,880**. And `9,569 − 1,953 = 7,616 = BLOCK_CACHE_INDEX_BYTES_INSERT
(2,496) + BLOCK_CACHE_FILTER_BYTES_INSERT (5,120)`. The predicate is
`index_block_.GetOwnValue() ? ApproximateMemoryUsage() : 0` (`index_reader_common.h` L89-L94). **No single
counter answers "how much memory does this reader need"; add the two.**

**2. `Cache::GetUsage() = Σ charges + 88 × occupancy`** on this build, verified four ways against the
`occupancy` that `rocksdb.block-cache-entry-stats` prints: 3 → 7,880; 25 → 12,808; 23 → 11,912; 3 → 984. An
empty cache reports 0, but **one zero-charge `Misc` entry is resident and pinned from the moment the DB
opens**, so an idle cache reads as 88. Not a leak; do not subtract it twice.

**3. `rocksdb.block-cache-entry-stats` names every entry by role, and one name matters.** The top-level filter
has its own role **`FilterMetaBlock`**; the top-level index does not (it is counted in `IndexBlock` with the
partitions). **The presence or absence of a `FilterMetaBlock` row is therefore the cheapest test of whether
the top-level filter is cached or owned** — measured, partitioned with
`cache_index_and_filter_blocks = false`: `FilterBlock(11) IndexBlock(11) Misc(1)` and **no `FilterMetaBlock`**,
the direct confirmation that *partitions are always cached regardless of that option* while the top-level
blocks are not.

**4. THE OPTION THAT WILL COST YOU AN AFTERNOON.** `MaxFileSizeForL0MetaPin` is `write_buffer_size / 2 * 3`
(`options/cf_options.cc` L1213-L1222). A fixture on the default write buffer can land **outside** the
threshold, `maybe_flushed` goes false, `PinningTier::kFlushedAndSimilar` resolves to false, and **every
pinning measurement returns zero with no error and no log line.** Set `o.write_buffer_size = 64 << 20` in any
pinning fixture and say so.

Two more, both needed by this lesson:

- **`<rocksdb/cache.h>` only forward-declares `Cache`** (`class Cache;  // defined in advanced_cache.h`, L25),
  so `GetUsage()` through a `shared_ptr<Cache>` fails with *"invalid use of incomplete type"*. **Include
  `<rocksdb/advanced_cache.h>`.**
- **`SstFileWriter` cannot be used for anything level-dependent** — the exception to R10, because only a DB
  has levels. `DB::Open` + `Put` + `Flush`, then `db->CompactRange(CompactRangeOptions(), nullptr, nullptr)`,
  and confirm with `rocksdb.num-files-at-level0` / `...-level6` **before** measuring. R2's warning about
  `CompactRange` zeroing sequence numbers is irrelevant when the subject is which blocks get read.

## Standing notes added 2026-12-31 (lesson 08 run)

- **The L0 fast path is the largest behavioural difference in `Open()` and is invisible from the options.**
  `prefetch_all = prefetch_index_and_filter_in_cache || level == 0` (`block_based_table_reader.cc`
  L759-L761), and `level` is an argument. Real block reads at open (`cksum` + 1 for the properties block,
  R16): **flat L0 = 4, flat L6 = 2, partitioned (11+11) L0 = 26, partitioned L6 = 4.** Any future "what did
  this open cost" claim must name the level.
- **`pin_top_level_index_and_filter` defaults to `true` and falls back to `PinningTier::kAll`;
  `pin_l0_filter_and_index_blocks_in_cache` defaults to `false` and falls back to `kFlushedAndSimilar`**
  (L1774-L1791), so the second **pins nothing below L0 even when set** — an L6 fixture with it on gave an
  identical `cksum`, an identical `GetPinnedUsage` of 984 and an identical role breakdown.
- **A pin is worth exactly one block read per point lookup.** 8 KB cache, 572 lookups: **2.00 reads per `Get`
  unpinned, 1.00 pinned**, exactly, with 7,880 of an 8,388-byte capacity pinned (94 %, admitted only because
  `strict_capacity_limit` is false). The fast path is `GetOrReadIndexBlock`'s `SetUnownedValue`
  (`index_reader_common.cc` L37-L48) — a pointer copy against a sharded-LRU `LookupFull`.
- **A live iterator pins exactly two cache entries**, the index block and the current data block
  (6,832 = (2,496+88) + (4,160+88)), releasing the previous data block as it moves and both at `delete`.
  `CachableEntry::TransferTo(Cleanable*)` in one measurement; carry it to item 17.
- **Sizes pushed successfully this run:** entry **57,301 bytes** (over plan — see `TRACK.md`),
  `daily-diff.md` **14,883**, `TRACK.md` **36,157**, this file **~60 KB**, `tracks/rocksdb-registers.md`
  **17,189**, `postgresql-run-playbook-3.md` **45,082**, root `README.md` **61,813 inline** — the root README
  was *trimmed* by ~400 bytes in the same edit that added 441, ending the run ~200 bytes larger than it started,
  which is the only way to add an index row without creeping. **Six files in FIVE calls**, the lesson 07 shape:
  entry alone / root README alone / digest + `TRACK.md` / this file alone / registers +
  `postgresql-run-playbook-3.md`.

## (R20) THE 8.9.1 WRITE-PATH HARNESS: THREE HEADER GAPS THAT COST A COMPILE EACH, AND THE FORGED-COUNT FIXTURE TO REUSE.

Added 2027-01-01 by the lesson 09 run. Everything here is reusable for items 10–14, which all live in the
write path.

**1. `MergeOperators::CreateStringAppendOperator()` does not exist in the distro package.** R4 prescribes
`#include <rocksdb/utilities/options_util.h>` and that helper, but `utilities/merge_operators.h` is **not
installed** by `librocksdb-dev` 8.9.1-2 — `ls /usr/include/rocksdb/utilities/` confirms it, and the compile
fails with `'MergeOperators' has not been declared`. **R4's snippet cannot be used as written.** The working
route is the object registry:

```cpp
#include <rocksdb/convenience.h>
std::shared_ptr<MergeOperator> mo;
ConfigOptions co;
Status ms = MergeOperator::CreateFromString(co, "stringappend", &mo);   // returns OK
o.merge_operator = mo;
```

Measured: `Merge("k4","m1")` then landed in the SST as `'k4' seq:5, type:2 => m1`. **Use this form in any
fixture that needs a merge operator**; the same registry takes `"stringappend2"`, `"put"`, `"uint64add"`.

**2. `WriteBatch::Data()` returns `const std::string&`, not a `Slice`** — at 8.9.1 **and at the pin**
(`include/rocksdb/write_batch.h` L380, `const std::string& Data() const { return rep_; }`). So
`b.Data().ToString()` does not compile; write `std::string r = b.Data();` and take a `Slice` of that if you
need one. A `Slice` taken directly from `Data()` is borrowed from a buffer the next `Put` may reallocate.

**3. `GetProperty("rocksdb.background-errors")` returns `0` while the DB is refusing every write.** Measured
through the whole of the forged-count experiment below. **Do not use it as a health oracle in this track.**
The write's own returned `Status` is the only reliable signal, which also means **a fixture that ignores the
`Status` of `Put` will silently measure nothing** — the same shape as R4's rejected-`Merge` trap, one layer
up. Print every `Status`.

**4. THE FORGED-COUNT FIXTURE. It bricks the database directory permanently; give it a throwaway path.**

```cpp
static void setcount(std::string& r, unsigned n) {          // rep_[8..11] is fixed32 LE
  r[8]=(char)(n&0xff); r[9]=(char)((n>>8)&0xff);
  r[10]=(char)((n>>16)&0xff); r[11]=(char)((n>>24)&0xff);
}
WriteBatch g; g.Put("k0","A"); g.Put("k1","B"); g.Put("k2","C");
std::string r = g.Data(); setcount(r, 1);                   // claims 1, supplies 3
WriteBatch b(r);                                            // PUBLIC string constructor
db->Write(WriteOptions(), &b);                              // Corruption: WriteBatch has wrong count
```

**After this the directory cannot be opened again by any `wal_recovery_mode`, with `paranoid_checks` either
way — eight configurations measured, eight identical failures.** `RepairDB(dir, Options())` recovers it
completely. **One DB directory per scenario, always**, because the first Corruption poisons the handle and
every later probe in the same process then returns that same error — the lesson 09 run initially concluded
that an empty `WriteBatch` cannot be written, which was an artefact of probing a DB two corruptions deep. On
a clean handle, an empty batch, a 12-byte string batch and a LogData-only batch **all write OK**.

**5. The C++ gotcha that nearly produced a false finding, and is not RocksDB's fault.**

```cpp
printf("base=%s k0=%s", db->Get(ro,"base",&v).ok()?v.c_str():"-",      // WRONG
                        db->Get(ro,"k0",&v).ok()?v.c_str():"-");
```

**Argument evaluation order is unspecified and all four `Get`s share one `v`**, so every `%s` prints
whatever the last-evaluated call left behind. This printed `base=v` for a key whose value was `"0"` and
briefly looked like `RepairDB` corrupting data. **Dump contents with an `Iterator`, or one `Get` per
`printf`.** Re-run with an iterator gave the correct `base=ZERO k0=AAA k1=BBB k2=CCC keep=KEEP`.

**6. Oracles that did work, for reuse.** `GetLatestSequenceNumber()` before and after a write is the
cheapest write-path instrument in the track so far and is **not** subject to R18's read-only blackout (it is
a `VersionSet` value, not a ticker). The identity to assert is **`Δ GetLatestSequenceNumber() == Count()`**,
not the number of API calls made. Pair it with a flush and `sst_dump --command=scan`, which prints
`seq:` and `type:` per entry and is the only view that shows the per-record fan-out.

## Standing notes added 2027-01-01 (lesson 09 run)

- **Planning five sections instead of six worked, and it worked by planning rather than by cutting.** The
  entry landed at **39,139 bytes** — 10.9 KB under the 50 KB plan, **18.2 KB below lesson 08**, the largest
  single-run drop this track has had — and **nothing was deleted after drafting**. The code-read half
  (sections 1–2) measured **13 KB against lesson 08's 25 KB cap**. This is the direct confirmation of trap
  (83)'s thesis from the other side: rewording to shorten saves nothing, but *deciding the section count
  before writing* saves kilobytes for free. **Keep five sections for item 10.**
- **No source build was needed again, nine lessons in**, but item 09 is the second lesson (after 08) whose
  headline result is explicitly fenced as *measured on 8.9.1, read at the pin*. **Two register entries (C5,
  C6) are now blocked on the same missing source build.** When a run does build from source, it should plan
  to clear both in one go rather than treating either as its own job.
- **A whole lesson was carried on the distro package with zero version hedging needed on the format itself**,
  because `WriteBatch`'s grammar has no `format_version`, no magic and no negotiation — the first structure
  in this track of which that is true. Part I needed an fv hedge in every experiment (R5); Part II so far
  needs none. Expect that to end at item 10, where the WAL's record framing may well be version-sensitive.
- **Sizes pushed successfully this run:** entry **39,139 bytes**, `daily-diff.md` **12,756**, `TRACK.md`
  **37,953**, this file **~16 KB**, `tracks/rocksdb-registers.md` **23,231**,
  `postgresql-run-playbook-3.md` **~48 KB**, root `README.md` **~62 KB inline**.

## (R21) THE ROOT README MUST GO INLINE, TRAP (65) IS CONFIRMED, AND THERE IS NOW A ZERO-RISK WAY TO VERIFY A 62 KB INLINE PUSH.

Added 2027-01-01 by the lesson 09 run. **Container-level, but recorded here because it was learned on a
RocksDB run and volume 3 had already been pushed.** Carry it to the global numbering at the next opportunity.

**(a) Trap (65) holds, and the refusal is specific and safe.** This run deliberately spent one call testing
the by-reference form on the root `README.md` alone — no other file in the call, so a refusal could discard
nothing. It was refused:

```
README.md contains what looks like encoded data, so it can't be sent by reference and nothing was sent.
To send any other references, make the call again without this file. If the user wants it sent, write the
text out in the call.
```

**That closes the question: the root README is inline-only, permanently.** The one call was worth spending
*because it was spent alone* — the 2026-12-21 correction was about bundling it, not about testing it. **Do
not test it again**, and never bundle it with anything.

**(b) The real cost is transcription risk, and it is fully removable.** Writing 61,985 bytes out by hand into
a tool argument is the single highest-risk operation in a run. **Compute the git blob SHA locally first and
compare it against the one the push returns:**

```python
import hashlib
d = open('README.md','rb').read()
print(hashlib.sha1(b'blob %d\x00' % len(d) + d).hexdigest())
```

`create_or_update_file` returns `content.sha` and `content.size`, and those are the **git blob SHA** of what
actually landed. This run: local `c9bc9dac…` / 61,985 against returned `c0329560…` / 61,984. **A mismatch is
not automatically a transcription error** — recompute the local SHA over `d[:-1]` before panicking, because:

**(c) The inline path strips exactly one trailing newline.** `blob(d[:-1])` matched the returned SHA
**exactly**, proving the 61,984 delivered bytes were byte-for-byte identical to the local file and that the
only change was one trailing newline at EOF. Harmless, but it means **the file on GitHub and the file on disk
will never have the same blob SHA if the local one ends in a blank line** — normalise your local copy or
expect the off-by-one. **Check `d` first, then `d[:-1]`; only a mismatch on both is a real transcription
error, and then you retry rather than guess.**

**(d) Read the file with the `Read` tool, not `cat`, when you need it in context to retype it.** A `cat` of a
62 KB file is written to a result file and truncated to a 2 KB preview, which is useless for transcription.
`Read` with `offset` returns the real lines. Budget one `Read` of ~18k tokens plus one write of the same.

## (R22) THE WAL HARNESS, AND THE FACT THAT CHANGES HOW THIS TRACK TALKS ABOUT 8.9.1

Added 2027-01-02 by the lesson 10 run. Reusable for items 11-14 and, above all, item 18.

**1. THREE OPTIONS OR YOU MEASURE AN EMPTY FILE.** A WAL normally does not survive the close, and two
different mechanisms delete it. Set all three in every WAL fixture:

```cpp
o.avoid_flush_during_shutdown = true;   // else delete db flushes, the WAL goes obsolete, file is GONE
o.write_buffer_size = 256 << 20;        // else a mid-run flush retires it (R19.4's option, other reason)
o.compression = kNoCompression;         // R3, or the payload is unreadable to od
WriteOptions wo; wo.sync = true;        // get the bytes on disk at a known point
```

Without the first one the directory after `delete db` contains an SST and **no** `.log` file at all, and
the failure looks like "the WAL was never written". Checked: with it, `000004.log` is exactly
`7 + WriteBatch::GetDataSize()` bytes for a single batch.

**2. THE FIXTURE ARITHMETIC THAT MAKES BLOCK-BOUNDARY WORK EASY.** A single-`Put` batch with a 5-byte key
and a 4-byte value is `rep_` = **24 bytes**, so a WAL record is **31** bytes. `1057 x 31 = 32767`, one byte
short of `kBlockSize`. So **1057 records fill block 0 exactly to within one byte**, and record 1058 is the
one that writes the trailer. Use that fixture for anything about block boundaries; it removes all the
arithmetic from the experiment. `n` records of 31 bytes spanning two blocks is `n*31 + 1` bytes total
(the single trailer byte).

**3. THE CRC IS REPRODUCIBLE AND HAS NO OFFSET MODIFIER.** Unlike the SST block trailer (R7, R14), the WAL
stores plain `mask(crc32c(type_byte || payload))`. One line, and it matched at four different offsets:

```python
assert mask(crc32c(d[off+6 : off+7+ln])) == struct.unpack_from('<I', d, off)[0]
```

**Do not apply `modifier(base, offset)` here** — it is an SST-only construction and adding it breaks every
record. The practical value is that a WAL record is position-independent, so you can relocate one byte-for-byte
in a test fixture without re-stamping.

**4. ONE DB DIRECTORY PER SCENARIO, AND THE REASON IS NOW DOUBLE.** R20.4 said it because a Corruption poisons
the handle. A second reason: **opening a DB recovers and consumes the WAL**, writing an SST and a fresh log, so
the second open of the same directory measures a different file. `cp -r` a pristine fixture per (scenario, mode)
cell. A 7x4 matrix is 28 copies and costs under a second.

**5. THE CORRUPTION MENU, ALL OF IT CHEAP.** Target a record at a known offset; re-stamp the CRC only where
you want the corruption to reach structural code rather than fail at the CRC gate (the R8 pattern, one layer up):

| Want | Do | Reader says |
|---|---|---|
| checksum failure | flip any payload byte | `checksum mismatch` |
| same, via framing | forge `length` **down** (bytes 4-5) | `checksum mismatch` (indistinguishable) |
| length overrun | forge `length` **up** past EOF | `truncated record body` |
| torn write | truncate file mid-payload | `truncated record body` (indistinguishable) |
| torn header | truncate file mid-header | `truncated header` |
| unknown type | set byte 6, **re-stamp over `d[off+6 : off+7+ln]`** | `unknown record type N` |

**6. `ldb dump_wal --walfile=<path>` IS THE FREE SECOND ORACLE AND IT KEEPS GOING PAST A CORRUPTION.** It prints
`Sequence,Count,ByteSize,Physical Offset,Key(s)` per record, then `Corruption detected in log file ...`, then
**resumes at the next 32 KB boundary**. That makes it an independent confirmation of the block-scoped blast
radius without writing any C++. Use it before reaching for a harness.

**7. `wal_recovery_mode` DEFAULTS TO `kPointInTimeRecovery`, NOT TO MODE 0.** `include/rocksdb/options.h` L1531
at the pin and identically at 8.9.1. Mode 0 is the enum's *first* value and is labelled "Original levelDB
recovery", which invites the wrong assumption; it is also the **stricter** of the two for a mid-file checksum
error. Any sentence in an entry of the form "by default RocksDB tolerates X" must name the mode.

**8. THE ONE THAT MATTERS MOST: `8.9.1-2` IS NOT BEHAVIOURALLY IDENTICAL TO UPSTREAM `v8.9.1`.** This track has
used the distro package as "the old reader the pin describes" five times (R12, and lessons 05, 06, 07, 10).
This run found a band where it does **not** match the upstream source read at `49ce8a10`: forged WAL record
types **12-16 are consumed silently** (no corruption, nothing in LOG) and type **17** reports
`checksum mismatch` with `dropping 0 bytes`, where upstream's `default:` branch should report
`unknown record type` for all of them. Types **>= 18 match upstream exactly**. Re-stamping for an 11-byte
header makes every type mismatch, so the header size is 7 throughout and that is not the explanation.
**Cause not established; published as unexplained (R7's standard).**

> **The standing instruction this produces.** "8.9.1 is the old reader" is still the right instrument and five
> lessons of results stand. But it is a *Debian/Ubuntu build of* 8.9.1, and from now on a claim of the form
> "the old reader does X" must say whether X was (a) verified against upstream v8.9.1 source as well as measured,
> or (b) only measured. Lesson 10 did (a) and scoped its register candidate to the band where both agree.

## Standing notes added 2027-01-02 (lesson 10 run)

- **Five planned sections for the second run running, and it held again.** Entry **41,856 bytes** against the
  50 KB plan - 8.1 KB under, and 2.7 KB above lesson 09's 39,139. Sections 0-4, with the code-read half
  (§1-§3) at **~15 KB against lesson 08's 25 KB cap**. Nothing was deleted after drafting for the second run
  running. **Keep five sections for item 11.** Two consecutive runs now confirm: deciding the section count
  before drafting is what saves the kilobytes, not rewording afterwards.
- **The measured half did the work this run, and the ratio is worth copying:** §4 is seven results in ~17 KB,
  and the one that carries the entry (one bit flip costs `1057 - r` records, block 1 always intact) took
  three `cp -r`s and one XOR. **Cheap experiments with an exactly predicted number beat elaborate ones.**
- **No source build for the tenth consecutive lesson**, but the debt is now three-deep and the entries block
  each other: C5 (read-only ticker blackout), C6 (WriteBatch count doc gaps) and the R22.8 band above all
  need the same build. **The next run that builds should plan to clear all three in one pass.**
- **Sizes pushed successfully this run:** entry **41,856 bytes**, `daily-diff.md` **15,306**, `TRACK.md`
  **~40 KB**, this file **~26 KB**, `tracks/rocksdb-registers.md` **26,630**,
  `postgresql-run-playbook-3.md` **~52 KB**, root `README.md` **~62 KB inline and alone**.
