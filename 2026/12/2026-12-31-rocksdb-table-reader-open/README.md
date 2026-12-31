<!--
entry-meta
date: 2026-12-31
type: lesson
track: RocksDB
lesson: 08
category: Database Internals
title: block_based_table_reader.cc's Open() — the eager read set, the pinning tiers, and cachable_entry.h's ownership protocol
slug: rocksdb-table-reader-open
-->

# `block_based_table_reader.cc`'s `Open()` — the eager read set, the pinning tiers, and `cachable_entry.h`'s ownership protocol

**2026-12-31 · RocksDB Track · Lesson 08 of 35**

## Where This Fits

- **Lesson 07** established that at `format_version >= 6` the footer answers exactly one question and the
  metaindex answers all the rest: the index handle is a metaindex entry keyed `rocksdb.index`, not a footer
  field, and `FindOptionalMetaBlock` (null is OK) versus `FindMetaBlock` (null is `Corruption`) is the whole
  optional-feature mechanism. See
  [`2026-12-30-rocksdb-meta-blocks-properties-identity/README.md`](../2026-12-30-rocksdb-meta-blocks-properties-identity/README.md).
- **This lesson** is the function that consumes all of Part I at once. `BlockBasedTable::Open()` is the only
  place that reads a footer, a metaindex, a properties block, an index and a filter in one call, and it is
  where the engine decides — from five options and the file's **level** — which of those blocks stay in
  memory, who owns them, and which cache they are charged to. `cachable_entry.h` is the 250-line header that
  encodes "who owns this block" as three fields and four states.
- **It sets up Part III.** Item 17 (`table_cache.cc` keyed by file number against the block cache keyed by
  offset) is the layer above this one; item 16's `SuperVersion` is what keeps a `BlockBasedTable` alive long
  enough for a pin to mean anything. The pin is a `Cache::Handle` held by a `CachableEntry` inside the table
  reader, so **"pinned" means "this table reader is alive"** and nothing else.

Part I is now finished except for this function, and the measurements below pay a debt lesson 05 left open:
*"To measure the lazy path you need a real DB with files below L0."* This run built one.

---

## 0 — Provenance

Two artefacts, as every lesson of this track since 01. Nothing is claimed of one from the other.

| | Artefact | Used for |
|---|---|---|
| **Source pin** | `facebook/rocksdb` @ `3f56cbf4` (v11.14.0) | every code claim, every line number, every permalink |
| **Binary** | Ubuntu noble/universe `librocksdb-dev` / `rocksdb-tools` **8.9.1-2** | every measured number below |
| **Also read** | `facebook/rocksdb` @ `refs/tags/v8.9.1` → `66594754` | three files, only where §5.4 compares the two |

**What bridges them.** The decision variables (`prefetch_all`, `preload_all`, `use_cache`, the three pinning
tiers) and `cachable_entry.h` are structurally identical across the two; the pin adds
`avoid_shared_metadata_cache` as a fourth gate on every one of them and the user-defined-index block to the
read order. Both differences are **additive**, so an 8.9.1 measurement of "what does `Open()` read and pin" is
a lower bound on the pin and exact for the paths they share. §5.4 is the one place they genuinely differ.

**Fixture, used for everything in §4 and §5** — `SstFileWriter` is not usable here, because the whole subject
is what the *level* of a file does to its open, and only a DB has levels (trap R10's rule has an exception
and this is it):

```cpp
BlockBasedTableOptions t;
t.format_version = 6;                 // trap R5: never leave this at 8.9.1's default of 5
t.checksum       = kCRC32c;
t.filter_policy.reset(NewBloomFilterPolicy(10, false));
t.block_cache    = NewLRUCache(64 << 20);
t.cache_index_and_filter_blocks         = <varied>;
t.pin_l0_filter_and_index_blocks_in_cache = <varied>;
t.pin_top_level_index_and_filter          = <varied>;   // NOTE: defaults to TRUE
// partitioned variants only:
t.index_type = BlockBasedTableOptions::kTwoLevelIndexSearch;
t.partition_filters = true;  t.metadata_block_size = 512;

Options o;
o.compression = kNoCompression;       // trap R3
o.disable_auto_compactions = true;    // trap R2
o.write_buffer_size = 64 << 20;       // so MaxFileSizeForL0MetaPin is comfortably above the file
o.statistics = CreateDBStatistics();  o.statistics->set_stats_level(StatsLevel::kAll);
```

4,000 keys `key%08d` → 96-byte values, one `Flush()`, optionally one `CompactRange(nullptr, nullptr)` to move
the single file from L0 to L6. Resulting SST: **1 file, ~500 KB, 110 data blocks**; flat variants have a
2,496-byte index and a 5,120-byte filter; partitioned variants have **11 index partitions and 11 filter
partitions** plus one top-level block each.

`o.write_buffer_size` is load-bearing and the first thing to get wrong. `MaxFileSizeForL0MetaPin` is
`write_buffer_size / 2 * 3` — 1.5× the write buffer, reason in the comment beside it
([`options/cf_options.cc` L1213-L1222](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/options/cf_options.cc#L1213-L1222)):
*"We do not want to pin meta-blocks that almost certainly came from intra-L0 or a former larger
`write_buffer_size` value."* A small write buffer silently puts the fixture outside the threshold and every
pinning measurement comes back zero, with no error.

---

## 1 — The read order, and what each step costs

`Open()` is [L717-L1014](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L717-L1014),
and it documents its own plan in a comment at
[L778-L785](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L778-L785):

```
//    1. Footer
//    2. [metaindex block]
//    3. [meta block: properties]
//    4. [meta block: range deletion tombstone]
//    5. [meta block: compression dictionary]
//    6. [meta block: index]
//    7. [meta block: filter]
```

Six of those seven are *conditional*, and the order is forced rather than chosen. The dependency chain:

| # | Step | Why it cannot move |
|---|---|---|
| 0 | `PrefetchTail` | reads before anything is parsed, so the size is a guess: `prefetch_all \|\| preload_all ? 512*1024 : 4*1024` ([L1045](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L1045)) — a 128× spread decided before the footer is read, with the source's own TODO conceding that *"we need to issue readahead before we read the properties, at which point we don't yet know the index type"* |
| 1 | `ReadFooterFromFile` | fixed 53-byte suffix; the only self-locating structure in the file |
| 2 | `ReadMetaIndexBlock` | the footer gives its *size* only at fv ≥ 6 (lesson 07); everything else is keyed off it |
| 3 | `ReadPropertiesBlock` | populates `index_type`, `global_seqno`, the restart intervals and `index_key_includes_seq` — **the index cannot be parsed before this** |
| 3a | `SetupBaseCacheKey` | needs `db_session_id` + `orig_file_number` from the properties, so **no block can be cached before step 3** |
| 4 | `ReadRangeDelBlock` | optional; fragments tombstones eagerly into `rep_->fragmented_range_dels` |
| 6 | `CreateIndexReader` | needs `index_type` (step 3) and the `rocksdb.index` handle (step 2) |
| 7 | `CreateFilterBlockReader` | needs the filter policy's `CompatibilityName()` to find its metaindex key |

The ordering constraint at 3a is the one worth memorising and is stated in the source at
[L816-L818](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L816-L818):
*"For fully portable/stable cache keys, we need to read the properties block before setting up cache keys."*
Lesson 07 showed the unique ID is a pure function of three property strings; this is the consequence.
**The metaindex and the properties block are therefore the only two blocks in the file that can never be
served from the block cache by this reader** — they are read before the reader knows how to name a cache
entry. That is a structural fact, not a policy, and it is why the counters in §5 start at 2 and not 0.

### 1.2 Only `Open()` reads the metaindex, and it reads it onto the stack

`ReadMetaIndexBlock`
([L2096-L2122](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L2096-L2122))
calls `ReadAndParseBlockFromFile` directly — not `RetrieveBlock`, not `MaybeReadBlockAndLoadToCache` — into a
`std::unique_ptr<Block_kMetaIndex>` that is a **local variable of `Open()`**. The iterator over it is passed
down to `ReadPropertiesBlock`, `ReadRangeDelBlock` and `PrefetchIndexAndFilterBlocks` as a bare
`InternalIterator*`, and both die when `Open()` returns.

Three consequences, all load-bearing later:

- **The metaindex is never in the block cache**, so it is re-read in full on every table open, including every
  re-open after a table-cache eviction.
- **Every optional-feature probe in `Open()` is a seek on an in-memory block, not an I/O.** `FindMetaBlock` and
  `FindOptionalMetaBlock` are called at least five times (filter ×3, compression dict, index, plus the
  user-defined index at the pin) and all five are free.
- **`rep_->index_handle` is resolved here or nowhere.** `CreateIndexReader`
  ([L3344-L3351](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L3344-L3351))
  branches on `FormatVersionUsesIndexHandleInFooter(format_version)` — lesson 07's predicate — and at fv ≥ 6
  takes it from the metaindex. A later re-read of the index block uses `rep_->index_handle` as a cached
  field; nothing goes back to the metaindex for it.

---

## 2 — Four booleans and three tiers decide everything

Every "is this block read, cached, or pinned" question in `Open()` resolves to a small set of locals computed
in two places. They are worth writing out exactly, because none of them is the option the operator set.

### 2.1 The two computed in `Open()`

[L759-L761](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L759-L761):

```cpp
const bool prefetch_all = prefetch_index_and_filter_in_cache ||
                          (level == 0 && !avoid_shared_metadata_cache);
const bool preload_all  = !table_options.cache_index_and_filter_blocks;
```

- **`prefetch_all` is the L0 fast path**, and `level == 0` is an argument to `Open()`, not an option. An L0
  file gets its index, its filter and *every partition of both* read at open whatever the caller asked for;
  the same file one compaction later does not. **This is the largest behavioural difference in the function
  and it is invisible from the options.**
- **`preload_all` is just `!cache_index_and_filter_blocks`**, and its only use is buying `PrefetchTail`'s
  512 KB readahead. The real consequence of that option is `use_cache`, below.

`prefetch_index_and_filter_in_cache` is a `TableFactory::NewTableReader` argument, not a
`BlockBasedTableOptions` field (trap R10). `TableCache` passes `!open_options.avoid_shared_metadata_cache`
for it ([`db/table_cache.cc` L256-L259](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/table_cache.cc#L256-L259)),
so the L0 clause is cleanly observable only on 8.9.1, which has no such flag. §5.1 is that observation.

### 2.2 The one computed in `PrefetchIndexAndFilterBlocks`

[L1741-L1742](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L1741-L1742):

```cpp
const bool use_cache = table_options.cache_index_and_filter_blocks &&
                       !avoid_shared_metadata_cache;
```

`use_cache` is threaded into `CreateIndexReader`, `CreateFilterBlockReader` and
`UncompressionDictReader::Create`, and it is what `RetrieveBlock` branches on
([`block_based_table_reader_sync_and_async.h` L249-L264](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader_sync_and_async.h#L249-L264)).
**`use_cache == false` is not "don't use the cache for this read" — it is "this reader owns this block
forever".** That path skips `MaybeReadBlockAndLoadToCache` entirely and ends on
`out_parsed_block->SetOwnedValue(std::move(block))`
([L314](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader_sync_and_async.h#L314)).

### 2.3 The pinning tiers, and the asymmetry inside them

The three pinning decisions are computed through a recursive lambda
([L1751-L1791](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L1751-L1791))
over four `PinningTier` values — `kFallback` recurses once into a caller-supplied fallback, `kNone` is false,
`kAll` is true, and `kFlushedAndSimilar` returns

```cpp
const bool maybe_flushed = !avoid_shared_metadata_cache && level == 0 &&
                           file_size <= max_file_size_for_l0_meta_pin;
```

— and then, the part that is easy to read past,



| local | `metadata_cache_options` field | **fallback when that field is `kFallback`** |
|---|---|---|
| `pin_top_level_index` | `top_level_index_pinning` | `pin_top_level_index_and_filter ? kAll : kNone` |
| `pin_partition` | `partition_pinning` | `pin_l0_filter_and_index_blocks_in_cache ? kFlushedAndSimilar : kNone` |
| `pin_unpartitioned` | `unpartitioned_pinning` | `pin_l0_filter_and_index_blocks_in_cache ? kFlushedAndSimilar : kNone` |

All three `PinningTier` fields default to `kFallback`, so on a default configuration all three resolve
through the legacy booleans — and those two booleans do **not** map onto the same tier:

> **`pin_top_level_index_and_filter` defaults to `true` and falls back to `kAll`, so the top-level index and
> top-level filter of a partitioned file are pinned at every level. `pin_l0_filter_and_index_blocks_in_cache`
> defaults to `false` and falls back to `kFlushedAndSimilar`, so even when it is turned on it pins nothing
> below L0.**

That asymmetry is §5.2's measurement and it is the practical headline of this lesson. An operator who sets
`pin_l0_filter_and_index_blocks_in_cache = true` for a database whose working set is in L2 has changed
nothing at all, and the counter that would show it (`GetPinnedUsage`) is not in any default log line.

The two derived pairs, [L1793-L1801](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L1793-L1801)
and [L2008-L2016](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L2008-L2016):

```cpp
const bool pin_index      = (index_type == kTwoLevelIndexSearch) ? pin_top_level_index : pin_unpartitioned;
const bool prefetch_index = prefetch_all || pin_index;
const bool pin_filter     = (filter_type == kPartitionedFilter)  ? pin_top_level_index : pin_unpartitioned;
const bool prefetch_filter= prefetch_all || pin_filter;
```

`prefetch = prefetch_all || pin` is why a non-L0 partitioned file still reads its two top-level blocks at
open: `pin_index` is true by default, so `prefetch_index` is true even when `prefetch_all` is false. Both
sites carry the same comment — *"WART: this might be redundant (unnecessary cache hit) if !pin_index,
depending on `prepopulate_block_cache`"* — and `PartitionIndexReader::Create` is where that redundancy is
paid, [`partitioned_index_reader.cc` L28-L39](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_reader.cc#L28-L39):

```cpp
if (prefetch || !use_cache) {
  ReadIndexBlock(table, prefetch_buffer, ro, use_cache, nullptr, lookup_context, &index_block);
  if (use_cache && !pin) {
    index_block.Reset();          // read it, cached it, now drop our handle
  }
}
```

**Read, insert, release.** When `prefetch_all` is true and `pin_index` is false, the top-level index is read
and put in the cache and the reader keeps no handle to it — exactly the "unnecessary cache hit" the WART
names, now a measurable one (§5.2, the `idx(hit=1)` on the first `Get`).

### 2.4 Partitions are cached whether you asked for a cache or not

[L1996-L2003](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L1996-L2003):

```cpp
// The partitions of partitioned index are always stored in cache. They
// are hence follow the configuration for pin and prefetch regardless of
// the value of cache_index_and_filter_blocks
if (s.ok() && !avoid_shared_metadata_cache && (prefetch_all || pin_partition)) {
  s = rep_->index_reader->CacheDependencies(ro, pin_partition, prefetch_buffer);
}
```

and the same for the filter at [L2025-L2030](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L2025-L2030).
`PartitionIndexReader::CacheDependencies`
([L113-L222](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_reader.cc#L113-L222))
prefetches the whole partition range in one I/O — `last_off - prefetch_off`, relying on the partitions being
contiguous — then loads them one at a time, keeping each `CachableEntry` in a `map_in_progress` that is
`std::swap`ped into `partition_map_` **only if `map_in_progress.size() == partition_count`** (L218-L220).
All-or-nothing, because `partition_map_.empty()` at the top of the function is the idempotence check and a
half-filled map would make a retry believe the work was done. Entries not swapped in are destroyed, releasing
their handles — the blocks stay in the cache, unpinned. §4.2 measures this by role name.

```mermaid
flowchart TB
  subgraph OPEN["BlockBasedTable::Open()  L717-L1014"]
    direction TB
    PT["PrefetchTail<br/>512 KB if prefetch_all or preload_all, else 4 KB<br/>(size chosen before index_type is known)"]
    FT["ReadFooterFromFile<br/>53 bytes, fixed suffix"]
    MI["ReadMetaIndexBlock<br/>stack-local unique_ptr&lt;Block&gt;<br/>NEVER cached, NEVER pinned"]
    PB["ReadPropertiesBlock<br/>sets index_type, global_seqno,<br/>restart intervals"]
    CK["SetupBaseCacheKey<br/>db_session_id + orig_file_number"]
    RD["ReadRangeDelBlock<br/>optional, fragmented eagerly"]
    PIF["PrefetchIndexAndFilterBlocks"]
    PT --> FT --> MI --> PB --> CK --> RD --> PIF
  end

  subgraph DEC["Decision variables"]
    direction TB
    D1["prefetch_all = prefetch_index_and_filter_in_cache OR level == 0"]
    D2["preload_all = NOT cache_index_and_filter_blocks"]
    D3["use_cache = cache_index_and_filter_blocks"]
    D4["maybe_flushed = level == 0 AND file_size &lt;= 1.5 x write_buffer_size"]
  end

  subgraph TIER["is_pinned(tier, fallback)  L1751-L1791"]
    direction TB
    T1["pin_top_level_index<br/>fallback kAll  (default TRUE)"]
    T2["pin_partition<br/>fallback kFlushedAndSimilar"]
    T3["pin_unpartitioned<br/>fallback kFlushedAndSimilar"]
    D4 -.-> T2
    D4 -.-> T3
  end

  PIF --> IDX["CreateIndexReader<br/>prefetch_index = prefetch_all OR pin_index"]
  PIF --> FLT["CreateFilterBlockReader<br/>prefetch_filter = prefetch_all OR pin_filter"]
  IDX --> CD1["IndexReader::CacheDependencies<br/>only if prefetch_all OR pin_partition"]
  FLT --> CD2["FilterReader::CacheDependencies<br/>only if prefetch_all OR pin_partition"]
  CD1 --> MAP["partition_map_ swapped in<br/>ONLY if every partition succeeded"]
  CD2 --> MAP

  D1 -.-> PT
  D2 -.-> PT
  D3 -.-> IDX
  D3 -.-> FLT
  T1 -.-> IDX
  T1 -.-> FLT
  T2 -.-> CD1
  T2 -.-> CD2
  T3 -.-> IDX
  T3 -.-> FLT
```

---

## 3 — `cachable_entry.h`: three fields, four states, four invariants

250 lines, no `.cc` file, and it is the type every block in the engine is held by. Its header comment
([L21-L41](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h#L21-L41))
enumerates four states, and the rest of the file is their enforcement: **cached** (`cache_` and
`cache_handle_` non-null — *"the cache handle has to be released when the `CachableEntry` is destroyed (the
lifecycle of the cached object, on the other hand, is managed by the cache itself)"*); **owned**
(`own_value_` — *"the object has to be destroyed when the `CachableEntry` is destroyed"*); **unowned** (a bare
pointer — *"no action is needed"*); and **transferred** (*"management ... is transferred to some other object
... used for instance with iterators"*, via `Cleanable`).

Three fields and one bool carry all four
([L243-L246](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h#L243-L246)):

```cpp
T*             value_        = nullptr;
Cache*         cache_        = nullptr;
Cache::Handle* cache_handle_ = nullptr;
bool           own_value_    = false;
```

### 3.1 The invariants, repeated at every mutation point

The same three assertions appear in the constructor, the move constructor and the move assignment
([L54-L57](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h#L54-L57),
[L68-L71](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h#L68-L71),
[L88-L91](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h#L88-L91)):

```cpp
assert(value_ != nullptr || (cache_ == nullptr && cache_handle_ == nullptr && !own_value_));
assert(!!cache_ == !!cache_handle_);
assert(!cache_handle_ || !own_value_);
```

In order: **no state without a value**; **a cache and a handle arrive together or not at all**; and the
important one — **cached and owned are mutually exclusive**. There is no "I own a copy that is also in the
cache"; `PutDataBlockToCache` either inserts and takes a handle, or keeps the block and owns it, never both
([L2229-L2249](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L2229-L2249)).

`CachableEntry` is **move-only** — deleted copy constructor and copy assignment
([L60-L61](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h#L60-L61)),
*"Because of #1 and #2 above, copying a `CachableEntry` is not safe"*. That is the whole lifetime discipline:
a move transfers the obligation and empties the source (`ResetFields`, L217-L222), and `ReleaseResource`
(L208-L215) discharges whatever is left — `cache_->Release(cache_handle_, erase_if_last_ref)` under a
`LIKELY`, `delete value_` under the `own_value_` else. The `LIKELY` is itself documentation: the engine
expects most blocks to be cache-backed and `own_value_` to be the exception.

### 3.2 The four mutators, and which caller reaches each

| Mutator | Resulting state | Reached from |
|---|---|---|
| `SetOwnedValue(unique_ptr&&)` ([L139](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h#L139-L151)) | owned | `RetrieveBlock` with `use_cache == false`; `PutDataBlockToCache`'s else-branch (no cache, or insert declined) |
| `SetCachedValue(v, cache, handle)` ([L167](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h#L167-L182)) | cached | `GetDataBlockFromCache` on a hit; `PutDataBlockToCache` on a successful insert; `LookupAndPinBlocksInCache` |
| `SetUnownedValue(T*)` ([L153](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h#L153-L165)) | unowned | **`GetOrReadIndexBlock` when the reader already holds the block** |
| `TransferTo(Cleanable*)` ([L126](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h#L126-L137)) | empty, obligation moved | every block-backed iterator |

All three `Set*` begin with an idempotence short-circuit and then `Reset()`, so re-setting an entry releases
the old handle first and cannot leak one.

**`SetUnownedValue` is the one that makes pinning worth anything**, and the three lines that use it are the
pay-off of the whole header
([`index_reader_common.cc` L37-L48](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_reader_common.cc#L37-L48)):

```cpp
Status BlockBasedTable::IndexReaderCommon::GetOrReadIndexBlock(...) const {
  if (!index_block_.IsEmpty()) {
    index_block->SetUnownedValue(index_block_.GetValue());   // no lookup, no refcount, no statistics
    return Status::OK();
  }
  return ReadIndexBlock(table_, nullptr, ro, cache_index_blocks(), get_context, lookup_context, index_block);
}
```

A pinned index block costs the reader **a pointer copy**. An unpinned one costs a `LookupFull` on a sharded
LRU — a hash, a shard mutex, a refcount increment — on every iterator creation and every `Get`. That is the
mechanism behind §5.3's measured 2.00-versus-1.00 block reads per lookup, and it is also why the pinned path
is invisible to the block-cache tickers: `SetUnownedValue` touches neither the cache nor `Statistics`.

### 3.3 `TransferTo` is the iterator's half of the contract

`TransferTo(Cleanable*)` registers `ReleaseCacheHandle` when `cache_handle_` is set, `DeleteValue` when
`own_value_` is, and — note the asymmetry with `ReleaseResource` — **nothing at all for the unowned state**,
then `ResetFields()`. So an iterator built over a *pinned* block registers no cleanup, correctly, since the
reader owns that handle; an iterator over a *cached* block holds a reference for exactly as long as the
iterator lives. §4.3 measures it: a live iterator raises `GetPinnedUsage()` from 88 to 6,920 bytes and
deleting it puts it back.

### 3.4 Ownership decides what `ApproximateMemoryUsage` is allowed to count

This is the detail that makes §4.1 reconcile to the byte, and it is two predicates in two files.

[`index_reader_common.h` L89-L94](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_reader_common.h#L89-L94):

```cpp
size_t ApproximateIndexBlockMemoryUsage() const {
  assert(!index_block_.GetOwnValue() || index_block_.GetValue() != nullptr);
  return index_block_.GetOwnValue() ? index_block_.GetValue()->ApproximateMemoryUsage() : 0;
}
```

and the same test on the user-defined index block at
[`block_based_table_reader.cc` L2084-L2089](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L2084-L2089),
with the rule spelled out: *"Cached block memory is charged to the block cache. Count the retained raw
custom-index block here only when the table reader owns it directly."*

> **A pinned index block contributes 0 to `rocksdb.estimate-table-readers-mem` and its full charge to
> `rocksdb.block-cache-usage`. An owned one does the opposite. Neither is double-counted and neither is
> lost — but no single counter is the answer to "how much memory does this table reader need".**

```mermaid
stateDiagram-v2
  [*] --> Empty: CachableEntry()
  Empty --> Owned: SetOwnedValue(unique_ptr)
  Empty --> Cached: SetCachedValue(v, cache, handle)
  Empty --> Unowned: SetUnownedValue(T*)

  state Owned {
    [*] --> own
    own: own_value_ = true
    own2: cache_ = nullptr, cache_handle_ = nullptr
    own3: counted by ApproximateMemoryUsage
  }
  state Cached {
    [*] --> cac
    cac: cache_handle_ != nullptr
    cac2: own_value_ = false  (assert enforces exclusivity)
    cac3: counted by GetUsage; by GetPinnedUsage while the handle is held
  }
  state Unowned {
    [*] --> unw
    unw: value_ only
    unw2: the pinned-block fast path (GetOrReadIndexBlock)
    unw3: counted by NOBODY through this entry
  }

  Owned --> Empty: ~CachableEntry -> delete value_
  Cached --> Empty: ~CachableEntry -> cache_->Release(handle, false)
  Cached --> Empty: ResetEraseIfLastRef -> Release(handle, TRUE)
  Unowned --> Empty: ~CachableEntry -> no action
  Owned --> Transferred: TransferTo(cleanable) -> RegisterCleanup(DeleteValue)
  Cached --> Transferred: TransferTo(cleanable) -> RegisterCleanup(ReleaseCacheHandle)
  Unowned --> Empty: TransferTo(cleanable) -> registers NOTHING
  Transferred --> [*]: Cleanable destroyed
  Empty --> [*]
```

---

## 4 — Measured: three ownership states, three counters, and an accounting identity

All rows: the flat 4,000-key fixture of §0, one L0 SST, re-opened read-only with a fresh 64 MB `LRUCache` and
fresh `Statistics`, counters sampled immediately after `DB::OpenForReadOnly` returns. `cksum` is
`BLOCK_CHECKSUM_COMPUTE_COUNT`; `trm` is `rocksdb.estimate-table-readers-mem`; `use`/`pin` are
`Cache::GetUsage()` / `Cache::GetPinnedUsage()`.

### 4.1 The three states, one per row

| `cache_index_and_filter_blocks` | `pin_l0_...` | `cksum` | idx add (B) | flt add (B) | `use` | `pin` | **`trm`** |
|---|---|---|---|---|---|---|---|
| **false** (owned) | – | 3 | 0 (0) | 0 (0) | 88 | 88 | **9,569** |
| **true** (cached) | false | 3 | 1 (2,496) | 1 (5,120) | **7,880** | 88 | **1,953** |
| **true** (cached) | **true** | 3 | 1 (2,496) | 1 (5,120) | 7,880 | **7,880** | **1,953** |

Read it as the §3 taxonomy, one state per row. Row 1 is **owned**: both blocks are `SetOwnedValue`d into the
reader, the cache holds nothing but the 88-byte floor of §4.2, and `ApproximateIndexBlockMemoryUsage` returns
the real size. Row 2 is **cached, not pinned**: both blocks inserted (2 adds, 7,616 bytes) and both handles
released by `Create`'s `index_block.Reset()`, so `pin` stays at the floor and `trm` drops because
`GetOwnValue()` is now false. Row 3 is **cached and pinned**: byte-identical cache contents to row 2, the
reader simply kept both handles, so `GetPinnedUsage() == GetUsage()`.

**The identity that closes it:**

```
trm(owned) − trm(cached)  =  9,569 − 1,953  =  7,616
BLOCK_CACHE_INDEX_BYTES_INSERT + BLOCK_CACHE_FILTER_BYTES_INSERT  =  2,496 + 5,120  =  7,616
```

The same bytes, accounted once, on whichever side of the ownership boundary the options put them. It holds
for the partitioned fixture too, against that fixture's own baseline: `trm` is **2,769** with
`cache_index_and_filter_blocks = false` and **2,049** with it true, and the difference, **720**, is exactly
the top-level index (368) plus the top-level filter (352) — the two blocks whose ownership changes. The 22
partitions are in the cache either way (§2.4) and cancel.

### 4.2 `GetUsage()` is not the sum of the charges, and the excess is exactly 88 bytes per entry

The 88-byte floor in row 1 is a real cache entry. `rocksdb.block-cache-entry-stats` names it:

```
Block cache LRUCache@0x...#13024 capacity: 64.00 MB ... occupancy: 1 collections: 1
Block cache entry stats(count,size,portion): Misc(1,0.00 KB,0%)
```

One `Misc`-role entry of **zero charge**, present and pinned the instant `DB::OpenForReadOnly` returns and
before any `GetProperty` call (checked by sampling `GetUsage()` before the first property read: 88 either
way). So an LRU handle costs 88 bytes of accounted metadata on this build, and:

> **`Cache::GetUsage() = Σ charges + 88 × occupancy`**

Verified on four configurations, with `occupancy` taken from `rocksdb.block-cache-entry-stats` rather than
derived:

| fixture | roles reported | occupancy | Σ charges | +88×occ | measured `use` |
|---|---|---|---|---|---|
| flat, cached | `FilterBlock(1)` `IndexBlock(1)` `Misc(1)` | 3 | 7,616 | 264 | **7,880** ✔ |
| partitioned L0, `cache_i_f = true` | `FilterBlock(11)` `FilterMetaBlock(1)` `IndexBlock(12)` `Misc(1)` | 25 | 10,608 | 2,200 | **12,808** ✔ |
| partitioned L0, `cache_i_f = false` | `FilterBlock(11)` `IndexBlock(11)` `Misc(1)` | 23 | 9,888 | 2,024 | **11,912** ✔ |
| partitioned L6, `cache_i_f = true` | `FilterMetaBlock(1)` `IndexBlock(1)` `Misc(1)` | 3 | 720 | 264 | **984** ✔ |

`GetPinnedUsage()` obeys the same formula over the pinned subset, which is what makes it readable as a set
rather than a number: 984 on the partitioned L6 row means *the two top-level blocks and the `Misc` entry*,
and nothing else, is pinned.

Three things fall out of the role column and are worth more than the arithmetic. **The top-level filter has
its own role, `FilterMetaBlock`; the top-level index does not** — row 2 reports `IndexBlock(12)`, eleven
partitions and the top-level block in one bucket, so role-grouped accounting can separate the filter's two
levels and not the index's. **Row 3 is §2.4 made visible:** with `cache_index_and_filter_blocks = false` the
cache holds every partition and **no `FilterMetaBlock` at all**, because the two top-level blocks are owned by
the reader — the option does not mean "keep metadata out of the cache". **Row 4 is the lazy path by role
name:** two blocks at open, zero partitions.

### 4.3 A live iterator is a pin, measured

Same flat fixture, `cache_index_and_filter_blocks = true`, `pin_l0_filter_and_index_blocks_in_cache = false`,
after 573 point lookups have warmed the cache to 467,456 bytes:

| phase | `pin` | delta | what is pinned |
|---|---|---|---|
| after `Get`s | 88 | — | nothing but `Misc` |
| iterator created, 50 × `Next()` | **6,920** | +6,832 | index block (2,496+88) **+** current data block (4,160+88) |
| `delete it` | **88** | −6,832 | nothing |

6,832 = (2,496 + 88) + (4,160 + 88) exactly — **two** entries, not three: the iterator pins the index block it
is positioned with and the one data block it is reading, releasing the previous data block as it moves on.
That is `TransferTo(Cleanable*)` registering `ReleaseCacheHandle` for each and the `Cleanable` chain
discharging them at `delete`. A long scan therefore pins *two* entries at a time, not the scanned range — and
the index block is why a forgotten iterator pins more than it looks like it should.

---

## 5 — Measured: the eager read set, the lazy path, the cost of not pinning, and a blackout

### 5.1 What `Open()` actually reads

`cksum` counts `BlockFetcher`'s checksum computations; trap R16 established that it misses the properties
block, **so every number below is one short of the real block count and the corrected figure is given beside
it.**

| fixture | level | `cksum` | real reads | decomposition |
|---|---|---|---|---|
| flat, Bloom | **0** | 3 | **4** | metaindex, *properties*, index, filter |
| flat, Bloom | **6** | **1** | **2** | metaindex, *properties* |
| partitioned (11+11) | **0** | 25 | **26** | metaindex, *properties*, top index, 11 index partitions, top filter, 11 filter partitions |
| partitioned (11+11) | **6** | 3 | **4** | metaindex, *properties*, top index, top filter |

Each row is one of §2's booleans made arithmetic:

- **L0 flat → 4, L6 flat → 2.** With `prefetch_all` false and `pin_unpartitioned` false (fallback
  `kFlushedAndSimilar` → `maybe_flushed` → needs `level == 0`), both `prefetch_index` and `prefetch_filter`
  are false. **The index and filter of a non-L0 file are not read at open at all.** The first `Get` costs
  `cksum` 1 → 4: index, filter, data block.
- **L6 partitioned → 4, not 2 and not 26.** This is §2.3's asymmetry and the measurement of the lesson.
  `pin_index = pin_top_level_index`, fallback `kAll`, so the two top-level blocks are read and pinned at
  **every** level; `pin_partition` falls back to `kFlushedAndSimilar`, false at L6, so `CacheDependencies` is
  skipped and the 22 partitions are never touched. The first `Get` costs `cksum` 3 → 6: one index partition,
  one filter partition, one data block.
- **`pin_l0_filter_and_index_blocks_in_cache = true` changed none of the L6 numbers** — identical `cksum` 3,
  identical `pin` of 984, identical role breakdown. A no-op below L0 by construction, and `GetPinnedUsage()`
  is the only counter that shows it.

**This pays lesson 05's open debt.** That note recorded 59 checksum computes at open on a 57-partition file
and concluded *"to measure the lazy path you need a real DB with files below L0."* It does, and the lazy path
is: **top-level blocks yes, partitions no.**

### 5.2 What pinning buys, under pressure

Same flat L0 fixture, `cache_index_and_filter_blocks = true`, but the block cache cut to **8 KB** — smaller
than the index (2,496) plus the filter (5,120) plus one data block (4,160). 573 point lookups of present keys:

| `pin_l0_filter_and_index_blocks_in_cache` | `cksum` after open | after 573 `Get`s | **per `Get`** | `GetUsage` at the end | `GetPinnedUsage` |
|---|---|---|---|---|---|
| **false** | 3 | **1,148** | **2.00** | 3,320 | 88 |
| **true** | 3 | **576** | **1.00** | 7,880 | **7,880** |

Exactly 2.00 and exactly 1.00, to the block, over 572 lookups. Unpinned, the index is evicted between
lookups and re-read on each one — the `GetUsage` of 3,320 at the end says what survived, and it is not the
index. Pinned, the index and filter cannot be evicted, `GetOrReadIndexBlock` takes the `SetUnownedValue` fast
path of §3.2, and the only block read per lookup is the data block.

**And the hazard is in the same two columns.** `GetPinnedUsage` is 7,880 of an 8,388-byte capacity: **94 % of
the cache is pinned metadata that cannot be evicted**, and the data blocks are admitted over capacity only
because `strict_capacity_limit` is false by default. Pinning is not free memory — it is a reservation taken
out of the block cache and charged to it, and with `strict_capacity_limit = true` the same configuration is a
cache that can hold nothing else.

### 5.3 One cell of the matrix reports nothing

While building §5.2 the counters stopped making sense, and localising it took a 2×2. Identical DB directory,
identical options object, identical 572 point lookups of present keys; only the open call and the API differ.
"Inserted" is `ΔGetUsage` over the lookups — what demonstrably went into the cache.

| open | read API | inserted | `CACHE_ADD` | `DATA_ADD` | `INDEX_HIT` | `FILTER_HIT` | `BYTES_WRITE` | `MEMTABLE_MISS` | `KEYS_READ` |
|---|---|---|---|---|---|---|---|---|---|
| `DB::Open` | `Get` | 459,592 | 111 | 109 | 572 | 572 | 457,584 | 572 | 572 |
| `DB::Open` | batched `MultiGet` | 459,544 | 111 | 109 | **18** | **18** | 457,552 | 572 | 0 |
| `OpenForReadOnly` | batched `MultiGet` | 459,464 | 111 | 109 | **18** | **18** | 457,456 | 572 | 0 |
| **`OpenForReadOnly`** | **`Get`** | **459,432** | **2** | **0** | **0** | **0** | **7,616** | **0** | **0** |

**Exactly one cell is blind, and it is the most-used API on the most common read-only deployment.** 459 KB of
data blocks went into the cache and `BLOCK_CACHE_BYTES_WRITE` reported **7,616** — the open-time inserts and
nothing else. The statistics object is not the problem: `DB::GetDBOptions().statistics.get()` compares equal
to the pointer passed in, in every row. The legacy `MultiGet(ro, keys, values)` overload is blind too; only
the batched `MultiGet(ro, cf, n, ...)` reports.

**Two free cross-checks fall out of the same table and both hold.** `INDEX_HIT` is 572 for `Get` and **18** for
batched `MultiGet` — because `MultiGet` looks the index and filter up **once per batch**, and
`ceil(572 / 32) = 18` with `MultiGetContext::MAX_BATCH_SIZE` being exactly 32
([`table/multiget_context.h` L102-L106](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/multiget_context.h#L102-L106),
*"Benchmarks show that there is negligible benefit for batches exceeding this"*). And `DATA_ADD` is **109** on
every reporting row against 110 data blocks in the file, for every API — the same blocks, counted the same
way, whatever path reached them.

**The control that bounds the damage.** The same 572 lookups against **absent** keys, read-only versus
read-write:

| | `BLOOM_FILTER_USEFUL` | `BLOOM_FILTER_FULL_POSITIVE` | `BLOCK_CACHE_FILTER_HIT` | `BLOCK_CACHE_INDEX_HIT` |
|---|---|---|---|---|
| `DB::Open` + `Get` | **565** | **7** | 572 | 7 |
| `OpenForReadOnly` + `Get` | **565** | **7** | **0** | **0** |

Identical to the digit where it matters. The line is exactly where the `RecordTick` lives:

- **Recorded inside the table reader through `rep_->ioptions.stats` — survives.** `BLOOM_FILTER_USEFUL`,
  `BLOOM_FILTER_FULL_POSITIVE`, `BLOCK_CHECKSUM_COMPUTE_COUNT`, and the open-time `BLOCK_CACHE_*` ticks, which
  are taken on the `get_context == nullptr` branch of `UpdateCacheInsertionMetrics`
  ([L443-L533](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L443-L533)).
- **Accumulated into `GetContext::get_context_stats_` and flushed later, or recorded by the DB layer — does
  not survive.** Every `BLOCK_CACHE_*` tick taken on a `Get`, plus `MEMTABLE_MISS`, `NUMBER_KEYS_READ`,
  `BYTES_READ`, `GET_HIT_L0`.

**So this is a measurement-method finding first.** Lesson 06's FP-rate numbers came through
`DB::OpenForReadOnly` with `BLOOM_FILTER_USEFUL` / `FULL_POSITIVE` and are unaffected — and `565 + 7 = 572` is
itself proof that the filter path was fully instrumented, with the 7 full positives being exactly the 7 index
hits the read-write run reports. But §4 of this entry nearly published zeros as facts.

### 5.4 What the source says, and what it does not

The mechanism is **not settled**, and is published that way rather than smoothed over, per trap R7's rule.
Verified:

- **`GetContext` never flushes itself.** `~GetContext() = default`
  ([`table/get_context.h` L141](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/get_context.h#L141));
  `ReportCounters()` is defined at [`table/get_context.cc` L265](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/get_context.cc#L265)
  and a code search for the symbol across the pin returns **four files** — those two plus
  `table/sst_file_reader_sync_and_async.h` and `db/version_set_sync_and_async.h`. It must be called by hand,
  and `db/version_set.cc` is not one of the four.
- **At the pin, `Version::Get` does call it**, on all exit paths
  ([`db/version_set_sync_and_async.h` L89-L110](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/version_set_sync_and_async.h#L89-L110),
  plus L189), and **the pin's `db/db_impl/db_impl_readonly.cc` declares no `Get` or `GetImpl` override at
  all** — only `MultiGet*` — so a read-only point lookup falls through to `DBImpl`.
- **At 8.9.1 both overrides exist.** `DBImplReadOnly::GetImpl` is
  [L32-L130](https://github.com/facebook/rocksdb/blob/6659475422306eaa455b08501ef349ca45bed1b5/db/db_impl/db_impl_readonly.cc#L32-L130)
  with its own `RecordTick(stats_, MEMTABLE_MISS)` at
  [L116](https://github.com/facebook/rocksdb/blob/6659475422306eaa455b08501ef349ca45bed1b5/db/db_impl/db_impl_readonly.cc#L116),
  and `Version::Get` is `db/version_set.cc` L2354 with `ReportCounters()` at L2435, L2444 and L2517, each
  guarded by `db_statistics_ != nullptr`, itself initialised from `cfd_->ioptions()->stats` (L2188).

So on 8.9.1 the ticks are in the source, the statistics object round-trips through the open, the batched
`MultiGet` on the *same handle* reports in full — and the point-lookup ticks do not appear. **Either
`DBImplReadOnly::GetImpl` is not on the path this `Get` takes, or `Version::db_statistics_` is null while
`ImmutableOptions::stats` is not.** Distinguishing the two needs a source build, which nothing else in this
lesson needed. The pin's deletion of the whole override is *consistent with* a fix; that was not measured and
is not claimed.

One smaller version gap found on the way, with exactly trap R16's shape: **8.9.1's `RetrieveMultipleBlocks`
verifies every block with a bare `VerifyBlockChecksum` and ticks nothing**
([v8.9.1 L225](https://github.com/facebook/rocksdb/blob/6659475422306eaa455b08501ef349ca45bed1b5/table/block_based/block_based_table_reader_sync_and_async.h#L225)) —
measured at `cksum` **3** after a batched `MultiGet` that demonstrably read 109 data blocks, against **112**
for the same work through `Get`. The pin closed it, `RecordTick(ioptions.stats, BLOCK_CHECKSUM_COMPUTE_COUNT)`
beside the verify at
[L936-L941](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader_sync_and_async.h#L936-L941).
**The two holes are inverted, and that is the thing to carry:** on 8.9.1 the checksum ticker sees `Get` and
the iterator but not batched `MultiGet`; the block-cache tickers see the iterator and batched `MultiGet` but
not a read-only `Get`. **The iterator is the only read path both oracles see** — uncomfortable for a track
that has spent four lessons measuring with one oracle at a time.

---

## Hands-On

Setup is trap R1's thirty seconds, then four experiments of under a minute each. All were run as written.

```bash
apt-get update -qq
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq rocksdb-tools librocksdb-dev   # ~30 s, 8.9.1-2
g++ -O0 -g probe.cc -o probe -lrocksdb
```

`<rocksdb/cache.h>` only **forward-declares** `Cache` (`class Cache;  // defined in advanced_cache.h`, L25), so
`GetUsage()` through a `shared_ptr<Cache>` fails to compile with *"invalid use of incomplete type"*. Include
`<rocksdb/advanced_cache.h>`.

**1 — The three ownership states (§4.1).** One fixture, three reopens varying
`cache_index_and_filter_blocks` and `pin_l0_filter_and_index_blocks_in_cache`; after `DB::OpenForReadOnly`
returns and **before any read**, print `rocksdb.estimate-table-readers-mem`, `cache->GetUsage()`,
`cache->GetPinnedUsage()`, `BLOCK_CACHE_INDEX_BYTES_INSERT` and `BLOCK_CACHE_FILTER_BYTES_INSERT`.
**Look for:** `trm` falling by exactly `idxB + fltB` when the cache is turned on, and `pin` rising to equal
`use` when pinning is turned on with `trm` unchanged. If `trm` does not move, `write_buffer_size` is too small
and the file is outside `MaxFileSizeForL0MetaPin` (§0) — the failure is silent.

**2 — Eager versus lazy (§5.1).** Build the fixture twice, the second with one
`db->CompactRange(CompactRangeOptions(), nullptr, nullptr)` after the flush; confirm with
`rocksdb.num-files-at-level0` / `...-level6`; read `BLOCK_CHECKSUM_COMPUTE_COUNT` after open and after the
first `Get`.
**Look for:** flat 3 → 1, partitioned 25 → 3, then add one each for the properties block (R16). The L6
partitioned file reading **4** blocks rather than 2 is §2.3 in one number; getting 2 means
`pin_top_level_index_and_filter` is off.

**3 — Name every cache entry by role.** One property call, and the most informative line in this lesson:

```cpp
std::string es; db->GetProperty("rocksdb.block-cache-entry-stats", &es); puts(es.c_str());
// ... occupancy: 25 ...
// FilterBlock(11,6.06 KB,..) FilterMetaBlock(1,0.34 KB,..) IndexBlock(12,3.97 KB,..) Misc(1,0.00 KB,0%)
```

**Look for:** `occupancy` against `GetUsage()` (§4.2's identity), and the `FilterMetaBlock` row — its presence
or absence says whether the top-level filter is cached or owned. Turn `cache_index_and_filter_blocks` off on a
partitioned file and watch it vanish while `FilterBlock(11)` stays.

**4 — The blackout (§5.3). Run this before trusting any cache counter.** Copy one DB directory twice, open one
with `DB::Open` and one with `DB::OpenForReadOnly`, do identical lookups, diff every ticker.
**Look for:** `BLOCK_CACHE_BYTES_WRITE` of 7,616 against a `ΔGetUsage` of 459,432 on the read-only handle.
Then repeat through the batched `MultiGet(ro, cf, n, keys, values, statuses)` on the *same* handle and watch
all of it come back. This is the control to run first in any future lesson that reads a cache ticker, exactly
as R14 says to verify the trailer equation before forging anything.

---

## Where This Breaks Down

- **"Pinned" is a block-cache reservation, not separate memory.** §5.2 holds 7,880 bytes of an 8,388-byte
  cache — 94 % — and only works because `strict_capacity_limit` is false by default and data blocks are
  admitted over capacity. Set it true and the same options give a cache that can serve nothing. On a database
  with many L0 files the total is bounded only by `MaxFileSizeForL0MetaPin` × the L0 file count.
- **No single counter answers "how much memory does this table reader need".** A pinned block contributes 0 to
  `estimate-table-readers-mem` and its charge to `block-cache-usage`; an owned block does the opposite (§3.4);
  and `GetUsage()` carries 88 bytes per entry belonging to neither (§4.2).
- **The metaindex is never cached** (§1.2), so every table-cache eviction pays to re-read it — a read per open
  that no block cache absorbs. **A reader with the wrong filter policy matches none of the three
  metaindex filter keys and silently proceeds with no filter**, and **a partitioned filter with a flat index
  is an `assert`, not a `Status`**
  ([L1705-L1730](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L1705-L1730)).
- **The two pinning booleans mean different things and neither name says so.**
  `pin_top_level_index_and_filter` defaults to **true** and pins at every level;
  `pin_l0_filter_and_index_blocks_in_cache` defaults to false and pins nothing below L0 even when set (§5.1).
  `GetPinnedUsage()` is the only counter that distinguishes them.
- **The read-only point-lookup blackout** (§5.3) zeroes every block-cache ticker on the handle `ldb`,
  read-replicas and most offline tooling use. Measured on 8.9.1; mechanism unresolved, pin untested.
- **`BLOCK_CHECKSUM_COMPUTE_COUNT` is still one short at every open** (R16 / register C4) and on 8.9.1 is also
  blind to batched `MultiGet` (§5.4). Every `cksum` figure above carries the correction for that reason.

---

## Further Study

- [`table/block_based/cachable_entry.h` at the pin](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h) —
  250 lines, read end to end in ten minutes, and the clearest piece of lifetime design in the codebase.
- [`options/cf_options.cc` L1213-L1222](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/options/cf_options.cc#L1213-L1222) —
  `MaxFileSizeForL0MetaPin` and the one-paragraph rationale for the 1.5× factor.
- Two open upstream issues on the other end of this lesson's instruments:
  [#16000](https://github.com/meta/rocksdb/issues/16000) (compaction reads with `fill_cache=false` still
  promote hit blocks in the LRU — `GetPinnedUsage` is what would show it) and
  [#16001](https://github.com/meta/rocksdb/issues/16001) (a strict block cache refuses the write buffer
  manager's charge and the error is dropped — the other half of "the block cache is a shared budget",
  which item 13 owns).

---

## Next Steps

1. **Settle §5.4 with a source build** — the first this track has needed. Breakpoint
   `GetContext::ReportCounters` and `DBImplReadOnly::GetImpl` and answer in one session whether the read-only
   blackout is a dead override or a null `db_statistics_`, and whether the pin still has it.
2. **Enter the blackout in the register as C5** with the 2×2 of §5.3 as its evidence and the unresolved
   mechanism stated, pending step 1. The upstream search (`repo:meta/rocksdb`, trap 92) returned 0 results for
   two phrasings.
3. **Measure the pin threshold directly.** Four fixtures straddling `write_buffer_size / 2 * 3`, showing
   `GetPinnedUsage()` fall off a cliff at the boundary — the §0 harness with one option varied, and the
   cheapest possible confirmation of an option whose failure mode is silent.
4. **Carry §4.3's iterator-pin instrument to item 17**, where `uncache_aggressiveness` and
   `EraseFromCacheBeforeDestruction` — read but not exercised here
   ([`index_reader_common.cc` L52-L59](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_reader_common.cc#L52-L59)) —
   are the subject. Item 09 starts Part II and owes nothing to this lesson.

---

## Sources

Code, all read this run at pin `3f56cbf410d680da46af16e6f19ab10da52be2f5`:
[`block_based_table_reader.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc) ·
[`.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.h) ·
[`cachable_entry.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/cachable_entry.h) ·
[`index_reader_common.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_reader_common.h) ·
[`.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/index_reader_common.cc) ·
[`partitioned_index_reader.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_index_reader.cc) ·
[`block_based_table_reader_sync_and_async.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader_sync_and_async.h) ·
[`get_context.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/get_context.h) ·
[`get_context.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/get_context.cc) ·
[`multiget_context.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/multiget_context.h) ·
[`db/table_cache.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/table_cache.cc) ·
[`db/version_set.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/version_set.cc) ·
[`db/version_set_sync_and_async.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/version_set_sync_and_async.h) ·
[`db/db_impl/db_impl_readonly.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/db/db_impl/db_impl_readonly.cc) ·
[`options/cf_options.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/options/cf_options.cc).

At **v8.9.1** (`6659475422306eaa455b08501ef349ca45bed1b5`):
[`block_based_table_reader_sync_and_async.h`](https://github.com/facebook/rocksdb/blob/6659475422306eaa455b08501ef349ca45bed1b5/table/block_based/block_based_table_reader_sync_and_async.h) ·
[`db/version_set.cc`](https://github.com/facebook/rocksdb/blob/6659475422306eaa455b08501ef349ca45bed1b5/db/version_set.cc) ·
[`db/db_impl/db_impl_readonly.cc`](https://github.com/facebook/rocksdb/blob/6659475422306eaa455b08501ef349ca45bed1b5/db/db_impl/db_impl_readonly.cc).

Issues seen this run: [meta/rocksdb#16000](https://github.com/meta/rocksdb/issues/16000),
[meta/rocksdb#16001](https://github.com/meta/rocksdb/issues/16001).

Local artefacts: Ubuntu noble/universe `librocksdb-dev` and `rocksdb-tools` **8.9.1-2**, and
`/usr/include/rocksdb/{cache.h,table.h,advanced_cache.h}` from the same package.

---

## Takeaways

- **`Open()` reads between two and twenty-six blocks for the same file, and the deciding input is the file's
  level, not any option.** Flat at L0: 4. Flat at L6: 2. Partitioned (11+11) at L0: 26. At L6: 4.
- **The metaindex and the properties block are the only two blocks a reader can never cache**, because the
  cache key is derived from the properties — so every counter here starts at 2, not 0.
- **`cachable_entry.h` has one invariant that matters: cached and owned are mutually exclusive.**
  `use_cache == false` does not mean "skip the cache for this read" — it means "this reader owns this block
  for its lifetime", and that is the only case `ApproximateMemoryUsage` counts.
- **A pin is a pointer, and also a block-cache reservation charged to the cache and un-evictable.**
  `SetUnownedValue` against a sharded-LRU `LookupFull` was 1.00 versus 2.00 block reads per point lookup under
  an 8 KB cache, exactly — and cost 94 % of that cache. The pinning options are memory-allocation decisions
  wearing the names of latency ones.
- **`pin_top_level_index_and_filter` defaults to true and pins at every level;
  `pin_l0_filter_and_index_blocks_in_cache` defaults to false and pins nothing below L0 even when set.** Two
  booleans, two different `PinningTier` fallbacks, one counter that can tell them apart.
- **Partitions are always cached regardless of `cache_index_and_filter_blocks`**, and
  `rocksdb.block-cache-entry-stats` proves it by role name: 11 `IndexBlock` + 11 `FilterBlock` and **no**
  `FilterMetaBlock`. `GetUsage() = Σ charges + 88 × occupancy` on this build, verified four ways.
- **Verify the instrument on the handle you are about to use it on.** One cell of a 2×2 — read-only × point
  lookup — reports no block-cache statistics at all on 8.9.1, and nothing about that failure is visible from
  inside it.
