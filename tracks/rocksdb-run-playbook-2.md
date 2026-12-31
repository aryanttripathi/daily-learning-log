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
