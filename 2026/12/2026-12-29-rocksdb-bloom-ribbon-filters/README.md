<!--
entry-meta
date: 2026-12-29
type: lesson
track: RocksDB
lesson: 06
category: Database Internals
title: Filters — Bloom, Ribbon, and the five bytes that decide which one you get
slug: rocksdb-bloom-ribbon-filters
-->

# Filters — Bloom, Ribbon, and the five bytes that decide which one you get

**2026-12-29 · RocksDB Track · Lesson 06 of 35**

## Where This Fits

- **Lesson 05** finished the index side of Part I: `index_builder.cc`'s four index types, the two-level partitioned index, and a fully working decoder for index-block values ([`2026-12-28-rocksdb-index-blocks`](../2026-12-28-rocksdb-index-blocks/README.md)). It also measured that `metadata_block_size` governs the index and the filter *together*, from the index's side — 9 index partitions became 12 when `partition_filters` was switched on.
- **This lesson** takes the filter's side of that same coupling, and everything else item 06 names: `filter_policy.cc`'s two live implementations, the 5-byte metadata trailer that tells a reader which one it is holding, `full_filter_block.cc`'s builder contract, `partitioned_filter_block.cc`, and `decouple_partitioned_filters` — which does not exist in 8.9.1 and is therefore a code read with the measurement explicitly missing.
- **It sets up item 07** (meta blocks, table properties, `unique_id.cc`): §4 below decodes the top-level filter index out of the metaindex and shows the metaindex key itself changing name when partitioning is on, which is the first schema-visible thing item 07 has to account for. **Item 08** (`Open()`, what is pinned, `cachable_entry.h`) inherits §5's finding that four of the filter trailer's five bytes fail open and one fails silent, and lesson 05's open question about what `prefetch_all` costs below L0.

---

## 0. Provenance

Two artefacts, as every entry in this track states explicitly.

| Role | Artefact | Used for |
|---|---|---|
| **Source of truth for code claims** | `facebook/rocksdb` at pinned commit [`3f56cbf4`](https://github.com/facebook/rocksdb/tree/3f56cbf410d680da46af16e6f19ab10da52be2f5) (v11.14.0) | every line number, field name and comment quoted below |
| **Instrument for measured claims** | Ubuntu noble/universe `librocksdb-dev` + `rocksdb-tools` **8.9.1-2** | every byte table, every counter, every FP rate |

**What bridges them for this lesson.** The 5-byte filter metadata trailer is schema. `Standard128RibbonRehasherTypesAndSettings` carries the comment *"These are schema-critical. Any change almost certainly changes underlying data"* ([`filter_policy.cc` L641-L657](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/filter_policy.cc#L641-L657)), and the public header states the compatibility contract directly: *"Ribbon filters are compatible with RocksDB >= 6.15.0. Earlier versions reading the data will behave as if no filter was used"* (`/usr/include/rocksdb/filter_policy.h` L193-L195). So 8.9.1 writes and reads the same filter schema the pin does. Every fixture below is `format_version = 6`, `kCRC32c`, `kNoCompression` (traps R5, R9, R3).

**Where the gap bites, and it bites once.** `decouple_partitioned_filters` does not exist in 8.9.1 — `grep decouple /usr/include/rocksdb/table.h` returns nothing. §4.3 is therefore a **code read of the decoupled path with no measurement**, stated as such, and the coupled path is measured to the byte.

---

## 1. A filter block is an opaque blob plus five bytes of dispatch

Everything else in a block-based SST is parsed by the table reader. The filter is not: the table reader hands the whole block to `BuiltinFilterPolicy::GetBuiltinFilterBitsReader(contents)` and gets back a `FilterBitsReader` with a `MayMatch(key)` method. There is no filter block *format* in the way there is a data block format — there are three unrelated byte layouts that share one 5-byte trailer convention.

### 1.1 The trailer and its three readings

```
static constexpr uint32_t kMetadataLen = 5;   // filter_policy.cc L50
```

The comment above it is the whole history of the thing:

> *Originally this was 1 byte for num_probes and 4 bytes for number of cache lines in the Bloom filter, but now the first trailer byte is usually an implementation marker and remaining 4 bytes have various meanings.* — `filter_policy.cc` L43-L49

The dispatch reads `data[len]` as a **signed** `int8_t` and branches on it being out of the legacy `num_probes` range ([`filter_policy.cc` L1683-L1706](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/filter_policy.cc#L1683-L1706)):

| `int8(data[len])` | meaning | bytes `len+1 … len+4` |
|---|---|---|
| `0` | zero probes → `AlwaysTrueFilter` | ignored |
| `-1` (`0xFF`) | newer Bloom | sub-impl, `block_and_probes`, reserved u16 |
| `-2` (`0xFE`) | Standard128 Ribbon | seed (u8), `num_blocks` (u24 LE) |
| `1 … 127` | legacy Bloom, value *is* `num_probes` | `num_lines` (u32 LE) |
| anything else `< 0` | reserved → `AlwaysTrueFilter` | ignored |

And one case that never reaches the marker at all:

```cpp
if (len_with_meta <= kMetadataLen) {
  // filter is empty or broken. Treat like zero keys added.
  return new AlwaysFalseFilter();
}
```

That is the asymmetry the rest of this lesson turns on. **A filter block of 5 bytes or fewer means "nothing is here", and a filter that answers "no" to everything is a correct filter only if the file really is empty.** `FinishAlwaysFalse` returns `Slice(nullptr, 0)` (`filter_policy.cc` L52-L55) and is what a builder emits when zero keys were added, so the encoding is deliberate — but it is the one reading of the trailer with no redundancy whatsoever behind it.

### 1.2 Measured: the markers in real files

Four `SstFileWriter` fixtures, 10,000 keys of the form `key%08d`, differing only in policy and `bits_per_key`. The metaindex is decoded by hand (lesson 02's footer, lesson 05's block parser), the filter handle followed, and the last five bytes of the payload read:

| fixture | filter block | payload `len` | bits/key | trailer hex | marker | decoded |
|---|---|---|---|---|---|---|
| `NewBloomFilterPolicy(10)` | 12,549 B | 12,544 | **10.035** | `ff 00 06 00 00` | `-1` | sub_impl 0, log2_block_bytes 6, **num_probes 6** |
| `NewRibbonFilterPolicy(10)` | 8,805 B | 8,800 | **7.040** | `fe ec 51 00 00` | `-2` | seed **236**, **num_blocks 81** → 10,368 slots |
| `NewBloomFilterPolicy(20)` | 25,029 B | 25,024 | **20.019** | `ff 00 0b 00 00` | `-1` | **num_probes 11** |
| `NewRibbonFilterPolicy(20)` | 16,357 B | 16,352 | **13.082** | `fe ec 51 00 00` | `-2` | seed **236**, **num_blocks 81** → 10,368 slots |

Three things are already visible and all three are the lesson:

1. **The Bloom trailer is almost all reserved.** Of five bytes, one is a marker, one is a sub-implementation selector with exactly one legal value, three top bits encode a block size with exactly one legal value, five bits are `num_probes`, and two whole bytes are `reserved, possibly for hash seed` and are required to be zero.
2. **Ribbon's `num_blocks` is identical at 10 and at 20 bits per key.** 81 blocks → 10,368 slots for 10,000 entries, both times. Ribbon's *geometry* is a function of the key count alone; its *accuracy* is a function of how many bits are stacked on each slot. Bloom cannot do that — in Bloom, bits per key and `num_probes` are the same dial.
3. **The seed is 236 in both Ribbon files.** `Finish` seeds the solver with `entropy & 255` where `entropy = Lower32of64(hash_entries_info_.entries.front())` (`filter_policy.cc` L723-L726, L760), and the two files have the same first key. Identical seeds mean the banding system solved on the **first attempt** in both cases. (Note the deliberate split: `CalculateSpaceAndSlots` draws its rounding entropy from `Upper32of64` of the same hash, L849-L852, so the size nudge and the seed search do not correlate.)

### 1.3 The builder contract, and the deduplication nobody mentions

`XXPH3FilterBitsBuilder::AddKey` does one thing before storing a hash ([`filter_policy.cc` L75-L86](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/filter_policy.cc#L75-L86)):

```cpp
void AddKey(const Slice& key) override {
  uint64_t hash = GetSliceHash64(key);
  // Especially with prefixes, it is common to have repetition,
  // though only adjacent repetition, which we want to immediately
  // recognize and collapse for estimating true filter space
  // requirements.
  if (hash_entries_info_.entries.empty() ||
      hash != hash_entries_info_.entries.back()) {
    AddHash(hash);
  }
}
```

**Adjacent duplicates only.** This is correct because the builder is fed in sorted internal-key order, so a prefix extractor emitting `prefix(k)` for a run of keys sharing a prefix produces a run of identical hashes — but it means the entry count is *exact* for prefix filters and only *adjacent-exact* in general. `AddKeyAndAlt` (L87-L125) extends this to the whole-key-plus-prefix case with four distinct comparisons (`alt != prev_alt`, `alt != key`, `alt != prev_key`, `key != prev_alt`), each with a comment naming the case it exists for; the last one exists for `key == prefix(key)` "at the end of a prefix grouping as in reverse byte-wise comparator".

The accumulated hashes live in a `std::deque<uint64_t>` (`hash_entries_info_.entries`), which is what the header's warning about Ribbon construction memory is really about — *"for 100 million keys in a single filter … 3GB of temporary, untracked memory is used, vs. 1GB for Bloom"*. Eight bytes per key is the 1 GB; the Ribbon banding system stacked on it is the other 2 GB.

```mermaid
flowchart TB
  subgraph BUILD["Build: FilterBitsBuilder (one per filter block)"]
    direction TB
    AK["AddKey(key)<br/>h = GetSliceHash64(key)"] --> DEDUP{"h == entries.back()?"}
    DEDUP -- yes --> DROP["dropped<br/>(adjacent repetition)"]
    DEDUP -- no --> DQ[("hash_entries_info_.entries<br/>std::deque&lt;uint64_t&gt;")]
    DQ --> FIN["Finish(&amp;buf, &amp;status)"]
    FIN --> CS["CalculateSpace(n)"]
    CS --> BL["FastLocalBloom<br/>len = roundup64(ceil(n*mbpk/8000))<br/>num_probes = ChooseNumProbes(mbpk)"]
    CS --> RB["Standard128Ribbon<br/>num_slots = roundup128(GetNumSlots(n))<br/>bytes = GetBytesForOneInFpRate(slots, 1/fp)"]
    RB --> SOLVE{"ResetAndFindSeedToSolve<br/>seed in [entropy&amp;255 .. +255]"}
    SOLVE -- "fails, or slots&lt;1024 and bloom smaller,<br/>or n&gt;950e6, or cache full" --> FALLBACK["bloom_fallback_.Finish()<br/>(marker becomes -1)"]
    SOLVE -- solved --> BSUB["soln.BackSubstFrom(banding)"]
  end

  subgraph WIRE["On disk: the filter block payload"]
    direction TB
    P["raw filter data<br/>[0, len)"]
    T0["len+0 marker"]
    T1["len+1"]
    T2["len+2"]
    T34["len+3, len+4"]
    P --- T0 --- T1 --- T2 --- T34
    BLW["Bloom: -1 | sub_impl=0 | block_and_probes | reserved u16 = 0"]
    RBW["Ribbon: -2 | seed (u8) | num_blocks (u24 LE)"]
    LGW["Legacy: num_probes in [1,127] | num_lines (u32 LE)"]
  end

  BL --> P
  BSUB --> P
  FALLBACK --> P

  subgraph READ["Read: BuiltinFilterPolicy::GetBuiltinFilterBitsReader(contents)"]
    direction TB
    SZ{"len_with_meta &lt;= 5?"}
    SZ -- yes --> AF["AlwaysFalseFilter<br/>every key reported ABSENT"]
    SZ -- no --> RNP{"raw_num_probes = int8(data[len])"}
    RNP -- "0" --> AT["AlwaysTrueFilter<br/>filter is a no-op"]
    RNP -- "-1" --> GBR["GetBloomBitsReader"]
    RNP -- "-2" --> GRR["GetRibbonBitsReader"]
    RNP -- "other &lt; 0" --> AT
    RNP -- "1..127" --> LEG["LegacyBloomBitsReader<br/>(num_lines*CLS == len check)"]
    GBR --> CHK{"num_probes in [1,30]<br/>AND reserved u16 == 0<br/>AND sub_impl == 0<br/>AND log2_block_bytes == 6"}
    CHK -- no --> AT
    CHK -- yes --> FLB["FastLocalBloomBitsReader"]
    GRR --> NB{"num_blocks &gt;= 2?"}
    NB -- no --> AT
    NB -- yes --> S128["Standard128RibbonBitsReader"]
  end

  T0 --> SZ
```

---

## 2. FastLocalBloom: the size is arithmetic and it is exact

### 2.1 `CalculateSpace` predicts the block length to the byte

```cpp
size_t raw_target_len = (uint64_t{num_entries} * millibits_per_key_ + 7999) / 8000;
if (raw_target_len >= size_t{0xffffffc0}) raw_target_len = size_t{0xffffffc0};
// Round up to nearest multiple of 64 (block size).
return ((raw_target_len + 63) & ~size_t{63}) + kMetadataLen;
```
— [`filter_policy.cc` L480-L494](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/filter_policy.cc#L480-L494)

The 64-byte rounding is not an allocation convenience. The comment says it is *"used for target FP rate only so that we don't receive complaints about lower FP rate vs. historic Bloom filter behavior"* — the filter is addressed in 512-bit cache lines, so a partial line at the end would be a line that no key can land in, which would be *worse* accuracy at the same byte count.

Checked against every fixture in this lesson, and it never missed:

| keys | millibits/key | `ceil(n·mbpk/8000)` | round up to 64 | `+5` | **measured block** |
|---|---|---|---|---|---|
| 10,000 | 10,000 | 12,500 | 12,544 | 12,549 | **12,549** ✔ |
| 10,000 | 20,000 | 25,000 | 25,024 | 25,029 | **25,029** ✔ |
| 4,000 | 10,000 | 5,000 | 5,056 | 5,061 | **5,061** ✔ |
| 581 | 10,000 | 727 | 768 | 773 | **773** ✔ |
| 519 | 10,000 | 649 | 704 | 709 | **709** ✔ |

(The last two are individual partitions from §4 and are the strongest form of the check, because nothing in the file states how many keys went into a given partition — the count comes from the partition keys and the byte count comes from the handle, and the formula ties them.)

### 2.2 `num_probes` is a lookup table, not `ln 2`

Textbook Bloom takes `k = (m/n)·ln 2`, which at 10 bits/key gives 6.93 → 7. RocksDB uses 6, from a hand-tuned ladder ([`bloom_impl.h` L156-L196](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/bloom_impl.h#L156-L196)):

```cpp
static inline int ChooseNumProbes(int millibits_per_key) {
  if (millibits_per_key <= 2080) return 1;
  else if (millibits_per_key <= 3580) return 2;
  ...
  else if (millibits_per_key <= 10070) return 6;    // 10 bits/key -> 6
  else if (millibits_per_key <= 11720) return 7;
  else if (millibits_per_key <= 14001) return 8;    // "sacrificing *slightly* for
                                                    //  more settings using <= 8 probes"
  ...
  else if (millibits_per_key <= 22001) return 11;   // 20 bits/key -> 11
  else if (millibits_per_key <= 25501) return 12;
  else if (millibits_per_key > 50000) return 24;    // three sets of 8
  else return (millibits_per_key - 1) / 2000 - 1;
}
```

Measured `num_probes`: **6** at 10 bits/key and **11** at 20 bits/key, which is exactly what the ladder says and is *below* the textbook optimum in both cases (6.93 and 13.86). The comment explains why: *"for higher bits/key, the best choice for cache-local Bloom can be notably smaller than standard bloom, e.g. 9 instead of 11 @ 16 b/k"* — crowding inside a 512-bit line changes the optimum, and the `<= 14001` boundary is explicitly bent so more settings land on a multiple of 8.

**Multiples of 8 matter because of the query loop.** Eight probes is one AVX2 iteration. `HashMayMatchPrepared` ([`bloom_impl.h` L231-L310](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/bloom_impl.h#L231-L310)) computes eight probe positions in one shot by exploiting associativity:

```cpp
const __m256i multipliers =
    _mm256_setr_epi32(0x00000001, 0x9e3779b9, 0xe35e67b1, 0x734297e9,
                      0x35fbe861, 0xdeb7c719, 0x448b211,  0x3459b749);
```

Those are `0x9e3779b9^0 … ^7 mod 2^32`, so `_mm256_mullo_epi32` produces in one instruction what the scalar loop produces in eight iterations of `h *= 0x9e3779b9`. Carrying on past eight probes multiplies by `0xab25f4c1`, which the comment identifies as *"golden ratio to the 8th power"*. **So `num_probes` 1 through 8 all cost one iteration**, and that is why the ladder is willing to give up a little accuracy to keep a setting at or below 8.

### 2.3 Where a key actually lands

Two 32-bit halves of one 64-bit hash, used for completely different jobs:

```cpp
static inline void AddHash(uint32_t h1, uint32_t h2, uint32_t len_bytes,
                           int num_probes, char* data) {
  uint32_t bytes_to_cache_line = FastRange32(h1, len_bytes >> 6) << 6;
  AddHashPrepared(h2, num_probes, data + bytes_to_cache_line);
}

static inline void AddHashPrepared(uint32_t h2, int num_probes,
                                   char* data_at_cache_line) {
  uint32_t h = h2;
  for (int i = 0; i < num_probes; ++i, h *= uint32_t{0x9e3779b9}) {
    int bitpos = h >> (32 - 9);            // 9-bit address within 512-bit line
    data_at_cache_line[bitpos >> 3] |= (uint8_t{1} << (bitpos & 7));
  }
}
```

- **`h1` picks the cache line**, via `FastRange32` — a multiply-and-take-high, not a modulo. `len_bytes >> 6` is the number of 64-byte lines, which is why §2.1's rounding to 64 is load-bearing: a trailing partial line would simply never be selected.
- **`h2` picks every bit within that line.** All `num_probes` bits are in one 64-byte line, so a query is **exactly one cache miss** regardless of `num_probes`. That is the whole point of the design and the reason the class is called *FastLocal*.
- The accuracy ceiling is documented honestly in the header comment: the 32-bit line selector means *"accuracy abruptly breaks down at 256GB (2^32 cache lines)"*, and a 32-bit input hash would start to dominate the FP rate *"about 40 million keys"* at 10 bits/key — which is why `GetSliceHash64` is used and both halves are kept.

---

## 3. Standard128Ribbon: slots are geometry, bits are accuracy

### 3.1 Two dials where Bloom has one

Ribbon's size comes out of two independent numbers (`filter_policy.cc` L1000-L1009, L841-L870):

```cpp
static uint32_t NumEntriesToNumSlots(uint32_t num_entries) {
  uint32_t num_slots1 = ConfigHelper::GetNumSlots(num_entries);   // kOneIn20
  return SolnType::RoundUpNumSlots(num_slots1);                   // -> multiple of 128
}

*num_slots = NumEntriesToNumSlots(num_entries);
*target_len_with_metadata =
    SolnType::GetBytesForOneInFpRate(*num_slots, desired_one_in_fp_rate_,
                                     /*rounding*/ entropy) + kMetadataLen;
```

- `num_slots` is set by **entry count only** — `ConfigHelper::BandingConfigHelper1TS<kOneIn20, TS>` sizes the banding system so that solving fails no more than about one time in twenty before re-seeding.
- `GetBytesForOneInFpRate` then stacks however many **result columns** are needed to hit the target FP rate on top of those slots.

Measured, and this is the cleanest confirmation of the split:

| fixture | entries | `num_blocks` | slots | slots/entry | filter payload | **bits per slot** | bits per key |
|---|---|---|---|---|---|---|---|
| Ribbon 10 b/k | 10,000 | 81 | 10,368 | 1.0368 | 8,800 B | **6.790** | 7.040 |
| Ribbon 20 b/k | 10,000 | 81 | 10,368 | 1.0368 | 16,352 B | **12.617** | 13.082 |
| Ribbon 10 b/k | 200,000 | 1,624 | 207,872 | 1.0394 | 176,176 B | **6.780** | 7.047 |
| Ribbon 20 b/k | 200,000 | 1,624 | 207,872 | 1.0394 | 327,424 B | **12.601** | 13.097 |

The slot count is byte-identical across the two accuracy settings at both scales. **Doubling the requested accuracy budget doubles the bits per slot and changes nothing structural.** `num_blocks` is what is stored (24 bits of it), and `num_slots = num_blocks × 128` — `Standard128` means 128-bit `CoeffRow` (`using CoeffRow = ROCKSDB_NAMESPACE::Unsigned128`), so a block is 128 slots.

### 3.2 The target FP rate is computed from the Bloom it replaces

This is the part that makes the comparison in §3.3 meaningful, and it is easy to miss:

```cpp
// For now configure Ribbon filter to match Bloom FP rate and save
// memory. (Ribbon bits per key will be ~30% less than Bloom bits per key
// for same FP rate.)
desired_one_in_fp_rate_ =
    1.0 / BloomMath::CacheLocalFpRate(
              bits_per_key,
              FastLocalBloomImpl::ChooseNumProbes(millibits_per_key_),
              /*cache_line_bits*/ 512);
```
— [`filter_policy.cc` L1455-L1462](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/filter_policy.cc#L1455-L1462)

`NewRibbonFilterPolicy(10)` does not mean "10 bits per key". It means **"whatever FP rate `CacheLocalFpRate` predicts for a 6-probe cache-local Bloom at 10 bits per key"**, and then Ribbon is sized to hit that number. `CacheLocalFpRate` is itself an estimate — the average of `StandardFpRate` one standard deviation above and below mean bucket occupancy (`bloom_impl.h` L36-L57), with the source noting it has *"only been validated to enough accuracy for producing reasonable warnings / user feedback, not for making functional decisions"*.

Transcribing that formula gives the target Ribbon is aiming at:

| bits/key | probes | `CacheLocalFpRate` | `desired_one_in_fp_rate_` |
|---|---|---|---|
| 10 | 6 | 0.95327 % | **104.90** |
| 20 | 11 | 0.01709 % | **5852.54** |

### 3.3 Measured: 1 million lookups against 200,000 keys

A real DB, `disable_auto_compactions`, flushed to one L0 file, 200,000 present keys written, then **1,000,000 absent keys** looked up with `BLOOM_FILTER_USEFUL` and `BLOOM_FILTER_FULL_POSITIVE` read off `CreateDBStatistics()`. Ribbon was forced with `bloom_before_level = -1` for the reasons in §3.5.

| policy | filter bytes | bits/key | FP rate | 1 in | vs the 104.90 / 5852.54 target |
|---|---|---|---|---|---|
| Bloom 10 b/k | 250,048 | 10.002 | 0.9759 % | 102.5 | **2.3 % worse** than the model of itself |
| **Ribbon 10 b/k** | **176,176** (**−29.5 %**) | **7.047** | **0.9567 %** | **104.5** | **0.4 % off target** |
| Bloom 20 b/k | 500,032 | 20.001 | 0.0179 % | 5,587 | 4.5 % worse than the model |
| **Ribbon 20 b/k** | **327,424** (**−34.5 %**) | **13.097** | **0.0158 %** | **6,329** | 8 % better than target |

The 10-bit row is the headline and it is tight: **Ribbon delivers a slightly better FP rate than Bloom while using 29.5 % fewer bytes**, and it lands within 0.4 % of the number the source predicts for it. The header's claim — *"if you pass in 10 for bloom_equivalent_bits_per_key, you'll get the same 0.95% FP rate as Bloom filter but only using about 7 bits per key"* — is measured here at 0.9567 % and 7.047 bits per key.

**The 20-bit row should not be read as precisely.** 179 and 158 false positives out of a million is a Poisson count with a standard error near ±13, so "8 % better than target" is inside the noise and only the direction is established. If a number at that FP rate is needed, the query count has to go up by an order of magnitude.

The honest reading of the pair: **Ribbon hits the model and Bloom slightly misses it.** The model was written to describe Bloom, so the interesting fact is that the implementation it describes is the one that deviates — crowding inside the cache line is real and `CacheLocalFpRate`'s one-standard-deviation average under-counts it a little.

### 3.4 Four ways to ask for Ribbon and get Bloom

`Standard128RibbonBitsBuilder` holds a `FastLocalBloomBitsBuilder bloom_fallback_` as a member and hands the accumulated hashes over with `SwapEntriesWith(&bloom_fallback_)` in four distinct places:

| # | condition | source | marker written |
|---|---|---|---|
| 1 | `entries.size() > kMaxRibbonEntries` (950,000,000) | L693-L700 | `-1` |
| 2 | `num_slots == 0`, i.e. `num_slots < 1024` **and** the Bloom would be smaller | L716-L721, L861-L869 | `-1` |
| 3 | banding failed for all 256 seeds | L760-L769 | `-1` |
| 4 | cache reservation for the banding system returned `MemoryLimit` | L735-L746 | `-1` |

Cases 1, 3 and 4 log a warning. **Case 2 does not log anything**, and it is the one that fires in practice.

**Measured: where case 2 stops firing.** Sweeping key count with `NewRibbonFilterPolicy(10)` and reading the marker byte out of each resulting file:

| keys | filter payload | bits/key | marker | implementation |
|---|---|---|---|---|
| 16 | 64 | 32.000 | `-1` | **Bloom**, 6 probes |
| 128 | 192 | 12.000 | `-1` | **Bloom** |
| 256 | 320 | 10.000 | `-1` | **Bloom** |
| **400** | **448** | **8.960** | **`-2`** | **Ribbon**, 4 blocks / 512 slots |
| 500 | 560 | 8.960 | `-2` | Ribbon, 5 blocks / 640 slots |
| 600 | 560 | 7.467 | `-2` | Ribbon, 5 blocks / 640 slots |
| 1,000 | 880 | 7.040 | `-2` | Ribbon, 8 blocks / 1,024 slots |
| 2,000 | 1,744 | 6.976 | `-2` | Ribbon, 16 blocks / 2,048 slots |

**The crossover is between 256 and 400 keys, not at the 1,024-slot mark.** Reading the code as "falls back below 1,024 slots" would put the boundary near 1,000 keys. It does not, because the guard is a *comparison*, not a threshold:

```cpp
// Consider possible Bloom fallback for small filters
if (*num_slots < 1024) {
  size_t bloom = bloom_fallback_.CalculateSpace(num_entries);
  if (bloom < *target_len_with_metadata) {
    *num_slots = 0;  // use Bloom
    *target_len_with_metadata = bloom;
    return;
  }
}
```

`num_slots < 1024` only makes Ribbon *eligible* to lose. It actually loses while Bloom is smaller, and Bloom stops being smaller once the 64-byte rounding stops dominating: at 256 keys Bloom costs 320 B while Ribbon's 128-slot quantum plus its own rounding costs more; at 400 keys Bloom costs 512 B and Ribbon costs 448 B. Between 1,024 slots and 950 million entries there is no fallback at all.

**Two consequences worth keeping.** Bits per key is **not monotonic** in key count for Ribbon — 8.960 at 400 keys, 7.467 at 600, 7.822 at 900, 7.040 at 1,000 — because slots quantize to 128 and bytes quantize on top of that. And in the fallback range a small SST's filter can be **32 bits per key** when 10 were asked for: 16 keys produce a 64-byte minimum Bloom. For a workload of many tiny files that is the dominant filter cost and no option controls it.

### 3.5 The one that will bite: `bloom_before_level` defaults to flushes-get-Bloom

The first run of §3.3 produced *identical* counters for Bloom and Ribbon — `USEFUL = 990241`, `FULL_POSITIVE = 9759`, to the digit, for both. That is not a coincidence, it is the answer:

```
db_bloom_10/000009.sst       filter len = 250048   marker = -1   num_probes = 6
db_ribbon_10/000009.sst      filter len = 250048   marker = -1   num_probes = 6
```

`NewRibbonFilterPolicy(double bloom_equivalent_bits_per_key, int bloom_before_level = 0)` and, per the header,

> *bloom_before_level=0 (default) -> Generate Bloom filters only for flushes under Level and Universal compaction styles. … For this option, memtable flushes are considered level -1 (so that flushes can be distinguished from intra-L0 compaction).*

So a freshly flushed L0 file built under the default Ribbon policy contains a **Bloom filter**, at full Bloom size, and **nothing in the file records that Ribbon was requested** — same marker, same length, same probes. The rationale is sound (newest data is hottest, Bloom queries are cheaper, and an L0 file is short-lived), but it means:

- A benchmark that writes, flushes and immediately measures is benchmarking Bloom whatever the policy says.
- `SstFileWriter` has no level context, so **external SST files do get Ribbon** — which is why the §1.2 fixtures showed marker `-2` and the DB fixtures did not.
- The space saving only appears after compaction has rewritten the filters, and `bloom_before_level` is mutable via `SetOptions`, so it can change under a running DB.

This is the single most practically important thing in item 06 and it is a default, not a bug.

---

## 4. Partitioned filters: the filter asks, the index decides

### 4.1 The metaindex key changes name

Three fixtures, 4,000 keys, `metadata_block_size = 512`, differing only in `partition_filters` and policy. Decoding the metaindex:

| fixture | metaindex entries |
|---|---|
| `p_off.sst` | `fullfilter.rocksdb.BuiltinBloomFilter` → (56232, 5061), `rocksdb.index`, `rocksdb.properties` |
| `p_on.sst` | **`partitionedfilter.`**`rocksdb.BuiltinBloomFilter` → (61614, **158**), `rocksdb.index`, `rocksdb.properties` |
| `p_rib.sst` | **`partitionedfilter.`**`rocksdb.BuiltinBloomFilter` → (60222, **158**), … |

The handle now points at a **158-byte top-level index over filter partitions**, not at filter data. A reader that did not know about partitioning would find `fullfilter.` absent and build no filter at all, which is the forward-compatibility mechanism: the name is the version field.

### 4.2 Measured: the full partition table, decoded and checksum-verified

The top-level filter index is an index-format block with **no `value_length` field** (`format_version >= 4`) and `index_block_restart_interval = 1`, so every entry is a restart and every value is a full `varint(offset) ‖ varint(size)` pair. Decoding it, then reading each partition's own 5-byte trailer, then recomputing each partition's block checksum as `mask(crc32c(payload ‖ compression_byte)) + (base_context_checksum ^ offset)`:

**`p_on.sst` — Bloom, 7 partitions**

| # | partition key | offset | size | marker | probes | CRC |
|---|---|---|---|---|---|---|
| 0 | `key00000580` | 56,232 | 773 | `-1` | 6 | ✔ |
| 1 | `key00001160` | 57,010 | 773 | `-1` | 6 | ✔ |
| 2 | `key00001740` | 57,788 | 773 | `-1` | 6 | ✔ |
| 3 | `key00002320` | 58,566 | 773 | `-1` | 6 | ✔ |
| 4 | `key00002900` | 59,344 | 773 | `-1` | 6 | ✔ |
| 5 | `key00003480` | 60,122 | 773 | `-1` | 6 | ✔ |
| 6 | `key00003999` | 60,900 | 709 | `-1` | 6 | ✔ |

**`p_rib.sst` — Ribbon, same 7 partitions, same boundaries**

| # | partition key | offset | size | marker | blocks | slots | CRC |
|---|---|---|---|---|---|---|---|
| 0–6 | identical keys | 56,232 … 59,652 | **565** each | `-2` | 5 | 640 | ✔ |

Three facts fall straight out:

1. **The partition key is a bare user key.** `key00000580` is 11 bytes with no 8-byte internal trailer, because the builder uses `index_on_filter_block_builder_without_seq_` (`is_user_key = true`, `partitioned_filter_block.cc` L44-L50) at `format_version >= 4`. A filter partition is selected by user key; it never needs a sequence number.
2. **Partition boundaries are byte-identical between Bloom and Ribbon.** Same seven keys, same seven offsets. The boundaries are not the filter's decision at all — see §4.3.
3. **Every partition's byte count is predicted exactly by §2.1.** Partition 0 holds keys 0…580 inclusive = 581 keys → `(581·10000+7999)/8000 = 727` → round to 768 → **773** ✔. Partition 1 holds 580 → 725 → 768 → **773** ✔. Partition 6 holds 3,481…3,999 = 519 keys → 649 → 704 → **709** ✔. Nothing in the file states a per-partition key count; it is recovered from the partition keys and confirmed by the handle sizes.

Ribbon's 565 B per partition against Bloom's 773 B is **−26.9 %**, holding up at partition scale (580 keys) and not only at 200,000.

### 4.3 Who cuts, and the 51 % the coupling costs

`keys_per_partition_` is computed in the constructor as `filter_bits_builder_->ApproximateNumEntries(partition_size)` (`partitioned_filter_block.cc` L54-L81). For Bloom at 10 bits/key and `partition_size = 512`:

```
RoundDownUsableSpace(512) = ((512 - 5) & ~63) + 5 = 453
bytes_no_meta             = 453 - 5 = 448
ApproximateNumEntries     = 8000 * 448 / 10000 = 358
```

So the filter wants to cut at **358 keys**. It was cut at **581**. The reason is `DecideCutAFilterBlock` ([`partitioned_filter_block.cc` L88-L105](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_filter_block.cc#L88-L105)):

```cpp
bool PartitionedFilterBlockBuilder::DecideCutAFilterBlock() {
  size_t added = filter_bits_builder_->EstimateEntriesAdded();
  if (decouple_from_index_partitions_) {
    return added >= keys_per_partition_;
  } else {
    if (added >= keys_per_partition_) {
      // Currently only index builder is in charge of cutting a partition. We
      // keep requesting until it is granted.
      partitioned_index_builder_->RequestPartitionCut();
    }
    return partitioned_index_builder_->ShouldCutFilterBlock();
  }
}
```

**The filter raises a hand and waits.** The index grants on its next `MaybeFlush`, which lands at 581 keys, so each Bloom partition is **773 B against its own 512 B budget — 51 % over**, and the whole-file filter cost goes from 5,056 B unpartitioned (10.11 bits/key) to 5,505 B of payload partitioned (11.01 bits/key), **+8.9 %**. Lesson 05 measured this coupling from the index's side (9 partitions → 12, top-level 172 B → 243 B). This is the same mechanism costed from the filter's side, and the overshoot is larger than the index's distortion was.

**The decoupled path, as a code read only.** `decouple_from_index_partitions_` is absent from 8.9.1, so the branch above cannot be exercised on this container. What the pin's code says it changes is two things, not one:

- the cut becomes `added >= keys_per_partition_`, with no request and no grant; and
- **the partition key changes shape.** Coupled, `ikey = partitioned_index_builder_->GetPartitionKey()` — borrowed from the index. Decoupled, the builder synthesises its own (`partitioned_filter_block.cc` L133-L144):

```cpp
if (decouple_from_index_partitions_) {
  if (ts_sz_ > 0) AppendKeyWithMinTimestamp(&ikey, prev_key, ts_sz_);
  else            ikey = prev_key.ToString();
  AppendInternalKeyFooter(&ikey, /*seqno*/ 0, ValueType::kTypeDeletion);
}
```

A sequence number of 0 and `kTypeDeletion` — the maximal footer under `InternalKeyComparator`'s descending sequence order from lesson 01, i.e. a boundary that sorts after every real version of `prev_key`. **This is testable on a pin build and is not testable here; it is not claimed as measured.**

### 4.4 The prefix repair nobody asks about

`CutAFilterBlock` carries a long comment about adding `prefix(next_key)` to the partition being closed, and `prefix(prev_key)` to the partition being opened (L106-L160). The reason is a real bug that `format_version = 3` shipped with: with a prefix extractor there can be a key `k` where `last_key < k < next_key`, `prefix(k) != prefix(last_key)`, and `prefix(k) == prefix(next_key)` — a prefix `Seek` to `k` lands in the *earlier* partition and must still be told that keys with that prefix exist. So the closing partition absorbs the next partition's first prefix, and the opening one absorbs the previous partition's last prefix, for `SeekForPrev`. **A prefix filter partition deliberately contains entries for keys that are not in its own key range**, and the dedup logic in §1.3 (`AddKeyAndAlt` with `*next_prefix` passed as both key and alt) exists to keep that from double-counting.

```mermaid
flowchart LR
  subgraph FILE["p_on.sst — partition_filters = true, metadata_block_size = 512, 4,000 keys"]
    direction TB
    subgraph FP["filter partitions (written first, as keys arrive)"]
      direction TB
      F0["@56232  773 B<br/>keys 0..580 (581)"]
      F1["@57010  773 B<br/>keys 581..1160"]
      F2["@57788  773 B"]
      F3["@58566  773 B"]
      F4["@59344  773 B"]
      F5["@60122  773 B"]
      F6["@60900  709 B<br/>keys 3481..3999 (519)"]
    end
    TOP["top-level filter index<br/>@61614, 158 B, 7 entries, 7 restarts<br/>key = LAST USER KEY of partition<br/>value = varint(off) || varint(size)"]
    MI["metaindex<br/>key = &quot;partitionedfilter.rocksdb.BuiltinBloomFilter&quot;<br/>(was &quot;fullfilter.&quot; when unpartitioned)"]
    FTR["footer (53 B, fv6)<br/>base_context_checksum = per-file random"]
    F0 -.-> TOP
    F6 -.-> TOP
    TOP --> MI --> FTR
  end

  subgraph CUT["Who decides a partition boundary (coupled mode, the default)"]
    direction TB
    ADD["PartitionedFilterBlockBuilder::Add(key)"] --> DEC["DecideCutAFilterBlock()"]
    DEC --> Q1{"decouple_from_index_partitions_?"}
    Q1 -- "true (pin only)" --> OWN["return added &gt;= keys_per_partition_<br/>partition key = prev_key + footer(seq 0, kTypeDeletion)"]
    Q1 -- "false (8.9.1 and default)" --> REQ["if added &gt;= keys_per_partition_ (358)<br/>partitioned_index_builder_-&gt;RequestPartitionCut()"]
    REQ --> GRANT["return partitioned_index_builder_-&gt;ShouldCutFilterBlock()<br/>granted at 581 keys, not 358<br/>partition key = index's GetPartitionKey()"]
    GRANT --> OVER["773 B per partition vs a 512 B budget: +51%"]
  end
```

---

## 5. The five bytes have no redundancy of their own

Lesson 03 established the technique: *corrupt what the reader does not validate, re-stamp the block checksum, and see what the reader does.* Lesson 05 sharpened it on reserved bits in the data-block footer. The filter trailer is the best target yet, because four of its five bytes are explicitly documented as reserved and "future safe".

**Method.** Take one L0 file from the 200,000-key Bloom DB, change **one byte** of the filter's 5-byte metadata trailer, re-stamp the block trailer with `mask(crc32c(payload ‖ compression_byte)) + (base_context_checksum ^ offset)` — the modifier identity was re-derived from scratch this run against three independent blocks and matched exactly — then open the DB read-only, run `VerifyChecksum()`, look up all 200,000 **present** keys, and then 100,000 **absent** keys with the tickers reset.

A control with an unmodified byte and a re-stamped checksum is run first, so the experiment tests the byte and not the re-stamping.

| forged byte | trailer | `Open` | `VerifyChecksum` | present keys found | absent FP rate |
|---|---|---|---|---|---|
| *control* (re-stamped only) | `ff 00 06 00 00` | OK | OK | **200,000 / 200,000** | 0.989 % |
| marker `0xff` → `0xfd` (`-3`, reserved) | `fd 00 06 00 00` | OK | OK | 200,000 / 200,000 | **100.000 %** |
| sub-impl `00` → `01` (reserved) | `ff 01 06 00 00` | OK | OK | 200,000 / 200,000 | **100.000 %** |
| reserved u16 `0000` → `0100` | `ff 00 06 01 00` | OK | OK | 200,000 / 200,000 | **100.000 %** |
| **`num_probes` `06` → `0c` (6 → 12)** | `ff 00 0c 00 00` | **OK** | **OK** | **2,064 / 200,000** | 0.011 % |

### 5.1 Three bytes fail open, exactly as documented

The three reserved-field forgeries all land on `return new AlwaysTrueFilter()` and the filter becomes a no-op: `BLOOM_FILTER_USEFUL` goes to **0** and `BLOOM_FILTER_FULL_POSITIVE` to **100,000 of 100,000**. Every point lookup now reads a data block it did not need to read. **Correctness is untouched** — all 200,000 present keys are still found — and performance silently falls off a cliff with no error anywhere. That is precisely the designed behaviour, and the guards are in the source as four separate checks (`num_probes` range, reserved u16 zero, `sub_impl == 0`, `log2_block_bytes == 6`), each with a `// Future safe` or `// Reserved` comment (`filter_policy.cc` L1810-L1830).

The same design is what the header promises across versions: a pre-6.15 reader meeting marker `-2` takes the `default:` branch and gets `AlwaysTrueFilter`, i.e. *"will behave as if no filter was used (degraded performance until compaction rebuilds filters)"*. **Verified by construction**, not merely read: forging an unknown marker is the same code path that an old reader takes on a Ribbon filter.

### 5.2 One byte fails silent, and it is the one with a range check

`num_probes` has a guard — `if (num_probes < 1 || num_probes > 30) return new AlwaysTrueFilter();` — and 12 passes it comfortably. The reader then probes twelve bit positions in the multiply sequence where the builder set six. The first six bits are set; probes 7 through 12 land on bits that were never written for this key and are set only by accident, so:

- **197,936 of 200,000 present keys are reported absent.** `Get` returns `NotFound` for data that is in the file.
- `DB::OpenForReadOnly` returns **OK**. `VerifyChecksum()` returns **OK**.
- `sst_dump --command=verify` prints **"The file is ok"**.
- `sst_dump --command=scan` emits **200,004 lines** — all 200,000 keys — because an iterator never consults the filter (trap R10).

The 2,064 survivors are the keys whose six extra probe bits happened all to be set by other keys. With 10 bits/key and 6 probes the expected set fraction in a line is about `1 − e^{−0.6} ≈ 0.451`, giving `0.451^6 ≈ 0.84 %` against the measured **1.03 %** — the right order, and higher than the uniform estimate because occupancy within a 512-bit line is uneven, which is the same crowding effect §3.3 saw from the other direction.

**This is not a contribution candidate and the register stays at three.** The block checksum does protect this byte against bit rot, and reaching the failure required re-stamping it deliberately. The finding is about what the checksum is *load-bearing* for: the filter trailer carries **no internal consistency at all**. `num_lines × CACHE_LINE_SIZE == len` is cross-checked for legacy Bloom (L1718-L1737) and `num_blocks >= 2` for Ribbon (L1763-L1771), but for the implementation everyone actually ships, `num_probes` is checked only against `[1, 30]` — a range that accepts every plausible wrong value. The byte that determines whether lookups are correct is the one byte of the five with nothing behind it but the CRC.

---

## Hands-On

Everything below runs on the Ubuntu packages (trap R1, under 30 s), with no source build.

**1. Set up and build the four §1.2 fixtures.**

```bash
apt-get update -qq && DEBIAN_FRONTEND=noninteractive \
  apt-get install -y -qq rocksdb-tools librocksdb-dev
pip install --break-system-packages -q xxhash        # trap R9, for non-CRC checksums
dpkg-query -W rocksdb-tools librocksdb-dev           # expect 8.9.1-2 twice
```

A fixture writer, deliberately using `SstFileWriter` (trap R10 — no DB, no snapshots, no compaction, and **no level context**, which is what gets you a real Ribbon filter):

```cpp
BlockBasedTableOptions t;
t.format_version = 6;              // trap R5 — never leave at the 8.9.1 default of 5
t.checksum = kCRC32c;              // easiest of the five to reproduce in Python
t.filter_policy.reset(NewRibbonFilterPolicy(10));   // or NewBloomFilterPolicy(10)
t.whole_key_filtering = true;
Options o; o.compression = kNoCompression;          // trap R3
o.table_factory.reset(NewBlockBasedTableFactory(t));
SstFileWriter w(EnvOptions(), o); w.Open(path);
for (int i = 0; i < 10000; i++) { char b[32]; snprintf(b,sizeof b,"key%08d",i); w.Put(b,"v"); }
ExternalSstFileInfo info; w.Finish(&info);
```

```bash
g++ -O0 -g mk.cc -o mk -lrocksdb
```

**What to look for:** the last five bytes of the filter block. Follow the footer at `file_size − 53` → byte 0 checksum type, bytes 1–4 extended magic `3e 00 7a 00`, bytes 9–12 `base_context_checksum`, bytes 13–16 metaindex size; the metaindex sits immediately before the footer. Decode it as a data block and read the `fullfilter.rocksdb.BuiltinBloomFilter` handle. Then:

```bash
f=f_ribbon10.sst; sz=$(stat -c%s $f)
od -A d -t x1z -v -j $((sz-53)) $f            # the footer, by hand (trap R6)
```

You are looking for `fe` as the marker byte and the three bytes after the seed decoding to 81. **`xxd` is not installed**; `od -A d -t x1z -v` is the tool.

**2. Find the Ribbon → Bloom crossover yourself.** Rebuild with `NewRibbonFilterPolicy(10)` at `n` = 128, 256, 300, 350, 400 and print `int8(trailer[0])`. The marker flips from `-1` to `-2` between 256 and 400. **What to look for:** that the flip is *not* at the 1,024-slot boundary the code's `if (*num_slots < 1024)` suggests, and that you can predict the exact crossover by evaluating `((ceil(n·10/8) + 63) & ~63) + 5` against the Ribbon size at the same `n`.

**3. The one that matters — prove your Ribbon policy produced a Bloom filter.**

```cpp
Options o; o.create_if_missing = true; o.disable_auto_compactions = true;
BlockBasedTableOptions t; t.format_version = 6;
t.filter_policy.reset(NewRibbonFilterPolicy(10));   // default bloom_before_level = 0
o.table_factory.reset(NewBlockBasedTableFactory(t));
// Put 200k keys, Flush(wait=true), then read the L0 file's filter trailer.
```

**What to look for:** marker `-1`, `num_probes = 6`, and a filter length byte-identical to the one a `NewBloomFilterPolicy(10)` DB produces. Then pass `NewRibbonFilterPolicy(10, -1)` and watch the length drop by 29.5 % and the marker become `-2`. If you only ever measure flushed files, this is the difference between measuring Ribbon and measuring nothing.

**4. Reproduce §5's forgeries.** The checksum identity, re-derived rather than trusted:

```python
stored == (mask(crc32c(payload + bytes([compression_byte]))) +
           (base_context_checksum ^ block_offset)) & 0xFFFFFFFF
```

Verify it on all three blocks of an unpartitioned fixture *before* forging anything — if it does not reproduce, you are testing your CRC, not the filter. Then copy a DB directory, change `trailer[2]` from 6 to 12, re-stamp, and run `OpenForReadOnly` + `VerifyChecksum` + 200,000 present-key `Get`s.

**What to look for:** `Open=OK`, `VerifyChecksum=OK`, `sst_dump --command=verify` → "The file is ok", `--command=scan` → every key, and `Get` → `NotFound` for 99 % of them. Run the control first.

**5. Cost the coupling.** Build the same 4,000 keys twice at `metadata_block_size = 512`, once with `partition_filters = false` and once with `true` plus `kTwoLevelIndexSearch`. **What to look for:** the metaindex key changing from `fullfilter.` to `partitionedfilter.`, seven partitions of 773 B against a 512 B budget, and your own arithmetic `(581·10000+7999)/8000 → 727 → 768 → 773` landing on the handle size exactly.

---

## Where This Breaks Down

- **The filter is advisory, and only in one direction.** A filter may say "maybe" when the key is absent; it must never say "no" when the key is present. Nothing in the file format enforces that asymmetry — §5.2 produced a file where 99 % of present keys are reported absent and every integrity tool in the box passes it. The guarantee lives entirely in the builder and reader agreeing on five bytes.
- **`bloom_before_level = 0` means a Ribbon policy is Bloom exactly where filters are hit hardest.** L0 files are the ones every `Get` touches. The space saving arrives only after compaction, is invisible in any flush-then-measure benchmark, and leaves no trace in the file.
- **Ribbon costs 3–4× the CPU to build and ~3× the temporary memory**, per the header. At 100 million keys in one filter that is 3 GB of untracked allocation. `detect_filter_construct_corruption` makes it worse by keeping the whole hash deque alive through `MaybePostVerify` instead of calling `ResetEntries()`.
- **Small files get terrible bits-per-key and nothing controls it.** 16 keys at a requested 10 bits/key produce a 64-byte filter — 32 bits per key — because 64 bytes is one cache line and the minimum. A workload of many small SSTs pays this on every file.
- **Ribbon's bits-per-key is not monotonic in key count** near the 128-slot quantum (8.960 at 400 keys, 7.467 at 600), so capacity planning from one measured point can be ~12 % out in either direction.
- **The coupled partition cut makes `metadata_block_size` mean two different things at once.** Set it for the index and the filter overshoots by 51 %; set it for the filter and the index fragments. `decouple_partitioned_filters` exists at the pin precisely because one number cannot serve both, and it cannot be measured on 8.9.1.
- **`CacheLocalFpRate` is the sizing model for Ribbon and the source says it is not validated for functional decisions.** Measured, it is 2.3 % optimistic about the Bloom filter it describes at 10 bits/key. Ribbon inherits that error as its target.
- **Prefix filters contain entries for keys outside their own partition** by design (§4.4). Any accounting that assumes partition key counts sum to the file's key count is off by up to two per boundary.
- **Everything measured here is `format_version = 6` on 8.9.1.** The pin replaced the decompression interfaces and added `decouple_partitioned_filters`; the filter *schema* is unchanged and the compatibility contract is in the header, but no number above was taken from a pin build.

## Further Study

- [`util/ribbon_alg.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/ribbon_alg.h) — the banding/back-substitution algorithm `BackSubstFrom` implements, and the `kOneIn20` configuration `BandingConfigHelper1TS` resolves. This lesson treated the solver as a black box that produces a seed and `num_blocks`; the overhead factor and the re-seed probability come from here.
- [`util/ribbon_impl.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/ribbon_impl.h) — `SerializableInterleavedSolution`, `GetBytesForOneInFpRate`, `RoundUpNumSlots`, and `InterleavedPrepareQuery`/`InterleavedFilterQuery`, which are the Ribbon equivalent of §2.4's pipelining.
- [`table/block_based/full_filter_block.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/full_filter_block.cc) — the unpartitioned builder/reader `PartitionedFilterBlockBuilder` derives from, and the `whole_key_filtering` + prefix interaction §4.4 only touched.
- [`include/rocksdb/filter_policy.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/filter_policy.h) — the public contract, including the `bloom_before_level` semantics and the "level −1 for flushes" convention.
- ["Attacking hash tables without knowing their hash function"](https://orlp.net/blog/black-box-hashdos/) — from the 2026-12-28 Daily Diff. Not about Bloom filters, but the adversarial-input framing is the missing half of every FP-rate number in §3.3: all of them assume keys are not chosen by someone who has seen the filter.

## Next Steps

1. **Construct the `AlwaysFalseFilter` case.** Truncate a filter block to ≤ 5 bytes, rewrite the metaindex handle's size varint, re-stamp both the filter block and the metaindex block, and confirm that `Get` returns `NotFound` for every key while `Open` and `VerifyChecksum` pass. The code says it is reachable from a single condition — `len_with_meta <= kMetadataLen`, the same encoding `FinishAlwaysFalse` emits for zero keys added — so only the block handle distinguishes "no filter" from "filter says no". It should be built.
2. **Measure the decoupled partition path on a pin build.** It is the only thing item 06 named that could not be measured. The two claims to check are the cut at exactly `keys_per_partition_` (358 for the §4 fixture) and the synthesised partition key `prev_key ‖ footer(seq 0, kTypeDeletion)`.
3. **Settle lesson 05's Q1 by construction while the filter builder is in hand.** An empty filter partition is a cleaner probe for the `while (!block_iter_.Valid())` spin than an empty index partition, because `FinishAlwaysFalse` is a legal, documented filter output.
4. **Carry the `BLOOM_FILTER_USEFUL` decomposition into item 08.** §5.1 showed the ticker pair cleanly separates "filter answered no" from "filter answered maybe"; item 08 should pair it with `BLOCK_CHECKSUM_COMPUTE_COUNT` below L0 to answer lesson 05's open question about `prefetch_all`.
5. **Take the §3.3 measurement to 10 million queries** if any 20-bits-per-key number is going to be quoted. At 179 positives the counting error is ±7 %.
6. **Read `ribbon_alg.h`'s overhead factor against the measured 1.0368 / 1.0394 slots per entry** — two scales is not enough to establish whether the ratio drifts with size or is a step function of `RoundUpNumSlots`.

## Sources

Read this run with `mcp__github__get_file_contents` at pinned commit `3f56cbf410d680da46af16e6f19ab10da52be2f5`:

- [`table/block_based/filter_policy.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/filter_policy.cc) — 2,093 lines; §§1, 2, 3, 5 above
- [`table/block_based/filter_policy_internal.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/filter_policy_internal.h) — the policy class hierarchy
- [`table/block_based/partitioned_filter_block.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/partitioned_filter_block.cc) — §4
- [`table/block_based/full_filter_block.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/full_filter_block.cc) — the base builder
- [`util/bloom_impl.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/bloom_impl.h) — §2.2, §2.3; `BloomMath`, `FastLocalBloomImpl`, and the two `DO NOT REUSE` legacy classes
- [`table/format.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc) — the `format_version >= 6` footer layout comment at L233-L269, used to locate the metaindex

Local to the 8.9.1 instrument (no URL — these are the installed package's own headers): `/usr/include/rocksdb/filter_policy.h`, `/usr/include/rocksdb/table.h`, `/usr/include/rocksdb/statistics.h`.

Also seen this run: [orlp.net — "Attacking hash tables without knowing their hash function"](https://orlp.net/blog/black-box-hashdos/), via the [2026-12-28 Daily Diff edition](https://tdd.cat/2026-12-28).

## Takeaways

- **A filter block is a sealed blob plus five bytes of dispatch.** The table reader never parses filter data; it reads one signed byte and picks a reader class. Three layouts share the convention and the marker byte is the only thing distinguishing them.
- **Ribbon's size and Ribbon's accuracy are separate dials.** `num_slots` is a function of entry count alone — byte-identical at 10 and 20 bits per key — and accuracy is columns stacked on those slots. Bloom has one dial, and `num_probes` comes from a hand-tuned ladder that stays at or below multiples of 8 because eight probes is one AVX2 iteration.
- **Measured: 29.5 % fewer bytes at a slightly *better* FP rate.** 176,176 B vs 250,048 B for 200,000 keys, 0.9567 % vs 0.9759 %, with Ribbon landing 0.4 % off the target the source computes for it — a target derived from a model of the Bloom filter it replaces, which that Bloom filter then misses by 2.3 %.
- **The default `bloom_before_level = 0` means a Ribbon policy writes Bloom filters on every flush**, at full Bloom size, with no record in the file that Ribbon was asked for. Measured as identical counters and identical byte lengths. Benchmarks that flush and measure are measuring Bloom.
- **In the default coupled mode the filter cannot cut its own partition.** It calls `RequestPartitionCut()` and waits: 358 keys requested, 581 granted, 773 B partitions against a 512 B budget — 51 % over, and +8.9 % on the file's whole filter cost.
- **Four of the five trailer bytes fail open and one fails silent.** Forging any reserved field turns the filter into `AlwaysTrueFilter` — 100 % false-positive rate, zero correctness impact, no error. Forging `num_probes` from 6 to 12 makes 197,936 of 200,000 present keys return `NotFound` while `Open`, `VerifyChecksum`, `sst_dump --command=verify` and a full scan all pass. The byte that decides whether lookups are correct is the one with no cross-check behind it.
- **Every filter byte count in this lesson was predicted before it was measured**, from `((ceil(n·millibits/8000) + 63) & ~63) + 5` — including individual partitions whose key counts are nowhere in the file and had to be recovered from the partition keys.
