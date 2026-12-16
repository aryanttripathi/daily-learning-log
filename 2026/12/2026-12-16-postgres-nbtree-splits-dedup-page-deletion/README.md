<!--
entry-meta
date: 2026-12-16
type: lesson
track: PostgreSQL
lesson: 29
category: Database Internals
title: nbtree page splits, deduplication, and the half-dead page deletion dance
slug: postgres-nbtree-splits-dedup-page-deletion
-->

# nbtree page splits, deduplication, and the half-dead page deletion dance

**2026-12-16 · PostgreSQL Track · Lesson 29 of 35**

## Where This Fits

- **Lesson 28** established the two fields that make a Lehman-Yao nbtree work — the high key as item 1 and `btpo_next` as the right-link — and proved them on disk: 200,546 leaf items = 200,000 rows + exactly 546 high keys, the high key byte-identical to the right sibling's first data key in 60 of 60 pages, and a scan parked at a leaf boundary returning its *original* high key after the page split beneath it. It reconstructed the `SPLIT_R` record field by field (`752 = 24+20+8+2+10+16+672`) and showed `fillfactor` to be a rightmost-page-only parameter.
- **This lesson** takes the three things lesson 28 deliberately left alone: *where* the split point comes from (`nbtsplitloc.c`, which lesson 28 read only at the fillfactor rule), how duplicates are folded into posting lists instead of splitting (`nbtdedup.c`, not read at all), and how a page leaves the tree (`nbtpage.c`'s half-dead → deleted → recyclable dance). It also pays lesson 28's one open structural debt: **`BTP_INCOMPLETE_SPLIT` has now been caught on disk**, not just read in the source.
- **The through-line** is that nbtree never computes a structural decision; it *materializes a candidate list and scores it*. A split point is the lowest-penalty entry in a bounded interval of legal candidates; a posting list is the largest merge that fits a derived byte ceiling; a page deletion is a two-phase state machine whose intermediate states are built to survive a crash.
- **It sets up lesson 30** (`amgettuple`, `amgetbitmap`, the bitmap heap scan), which has to cope with posting-list tuples at the scan interface and with the tombstone pages this lesson leaves behind.

**Settings, unchanged from lessons 27-28 and stated because they move the numbers:** `wal_level = replica`, `data_checksums = off`, `wal_log_hints = off`, all `source = default`. **No `ALTER SYSTEM` persists from this run except `wal_keep_size`, which was set to `4GB` to stop the end-of-recovery checkpoint recycling the WAL this lesson had to read back, and reset at the end.** There are therefore no hint-bit FPIs in any figure below. Running binary: `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`, source tree `16.16-0ubuntu0.24.04.1`; see Provenance.

---

## 1 — The split point is chosen from a list, not computed

`_bt_findsplitloc` (`nbtsplitloc.c` L129) does not evaluate a formula. It walks the page once, records **every legal split point** into a `palloc`'d array, sorts that array by a fillfactor-weighted free-space delta, narrows it to a *split interval*, and then picks the entry with the lowest *penalty* inside that interval.

**The four stages, with the functions that own them:**

| Stage | Function | What it produces |
|---|---|---|
| Enumerate | `_bt_recsplitloc` L449 | one `SplitPoint` per legal point between two tuples, with `leftfree`/`rightfree` |
| Rank | `_bt_deltasortsplits` L566 | `curdelta` per candidate, then `qsort` on it |
| Narrow | `_bt_defaultinterval` L881 | `state.interval` — how many of the sorted candidates are "balanced enough" |
| Choose | `_bt_bestsplitloc` L793 | the lowest-`_bt_split_penalty` candidate in that interval |

**What makes a candidate *legal*.** `_bt_recsplitloc` charges the firstright tuple to **both** sides, since it becomes the left page's new high key as well as the right page's first item (L503-L526), and on a leaf additionally reserves `MAXALIGN(sizeof(ItemPointerData))` = 8 bytes against the left, pessimistically assuming suffix truncation must append a heap TID. Only if `leftfree >= 0 && rightfree >= 0` is the candidate recorded at all (L543) — the whole explanation of the `fillfactor = 100` result below.

**The ranking weight.** `_bt_deltasortsplits` L578-L585:

```c
if (usemult)
    delta = fillfactormult * split->leftfree -
        (1.0 - fillfactormult) * split->rightfree;
else
    delta = split->leftfree - split->rightfree;
```

`usemult` is true only on a rightmost page (any level), on a *non*-rightmost leaf that passes `_bt_afternewitemoff`, or under single-value strategy — `_bt_findsplitloc` L278-L325. Everything else is a 50:50 split with `fillfactormult` set to `0.50` purely for tidiness and never used.

**The split interval** is `LEAF_SPLIT_DISTANCE = 0.050` of `olddataitemstotal` (`0.075` for internal pages) as a tolerance band around the most-balanced candidate's `leftfree`/`rightfree`; `_bt_defaultinterval` returns the index of the first candidate outside that band, making the interval "about 10% of nsplits in the common case where all non-pivot tuples from a leaf page are uniformly sized" (its own comment, L925-L929).

**The penalty** (`_bt_split_penalty` L1136) is two different things depending on level, and this is the part worth remembering:

- **Leaf:** `_bt_keep_natts_fast(rel, lastleft, firstright)` — *the attribute number that distinguishes the two sides*. Lower is better because fewer attributes survive suffix truncation into the new high key. It can exceed the number of key attributes, which is the signal that a heap TID must be appended.
- **Internal:** simply `MAXALIGN(ItemIdGetLength(itemid)) + sizeof(ItemIdData)` — the *byte size* of the tuple that will become the high key. Internal pages do not care about truncation depth; they care about fan-out.

```mermaid
flowchart TD
    A["_bt_findsplitloc: one pass over the page"] --> B["_bt_recsplitloc per point<br/>charge firstright to BOTH sides<br/>+8 bytes leaf heap-TID reserve<br/>drop if leftfree &lt; 0 or rightfree &lt; 0"]
    B --> C{"which fillfactormult?"}
    C -- "rightmost page (any level)" --> D["usemult = true<br/>leaf: fillfactor/100<br/>internal: 70/100"]
    C -- "non-rightmost leaf,<br/>_bt_afternewitemoff true" --> E["usemult per interp &gt; ff,<br/>else EXACT split at newitemoff"]
    C -- "anything else" --> F["usemult = false &rarr; 50:50"]
    D --> G["_bt_deltasortsplits: curdelta, qsort"]
    E --> G
    F --> G
    G --> H["_bt_defaultinterval:<br/>tolerance = 5% of olddataitemstotal"]
    H --> I["_bt_strategy: DEFAULT / MANY_DUPLICATES / SINGLE_VALUE"]
    I --> J["_bt_bestsplitloc: lowest penalty in interval<br/>leaf penalty &equiv; distinguishing attnum<br/>internal penalty &equiv; firstright byte size"]
    J --> K(["firstrightoff + newitemonleft"])
```

### E1 — `record_length` alone tells you where the split point landed

Ascending `generate_series` inserts of 100,000 rows into `int` indexes differing only in `fillfactor`, WAL read with `pg_walinspect`, index geometry with `bt_multi_page_stats`. Every leaf is 407 data items wide and `newitemoff` is always 408.

| `fillfactor` | `firstrightoff` | items moved right | `SPLIT_R` records | `record_length` (min = max) | leaves | mean leaf `free_size` |
|---:|---:|---:|---:|---:|---:|---:|
| 90 | 367 | 42 | 273 | **752** | 274 | 828.7 |
| 100 | 407 | 2 | 246 | **112** | 247 | **30.8** |
| 50 | 204 | 205 | 492 | **3360** | 492 | 4063.0 |

The `fillfactor = 90` row reproduces lesson 28's figure exactly — 273 records, min = max = mean = 752.00 — for the third independent time.

**The record decomposes additively and exactly.** `pg_get_wal_block_info` gives `block_data_length` 16 on block 0 (the new high key) and 672 / 32 / 3280 on block 1 (the tuples that move), `main_data_length` 10 throughout. With lesson 28's field accounting:

```
record_length = 24 (XLogRecord) + 20 (blk 0 ref, full RelFileLocator)
              +  8 (blk 1 ref, BKPBLOCK_SAME_REL) + 2 (main-data id+len)
              + 10 (SizeOfBtreeSplit) + block_data_length(0) + block_data_length(1)
            = 64 + block_data_length(0) + block_data_length(1)
```

64 + 16 + 672 = **752**. 64 + 16 + 32 = **112**. 64 + 16 + 3280 = **3360**. 64 + 24 + 288 = **376** (a later, wider case from §3). **Four for four, no padding term.** Since leaf items here are 16 bytes, `block_data_length(1) / 16` *is* the number of items on the new right page.

**Why `fillfactor = 100` stops at 407 and not 408.** `407 × 1.00 = 407`, so the delta-optimal candidate ought to be "all 407 old items stay left, the new item goes alone to the right" — `firstrightoff = 408`. It is never recorded, because it is illegal. Items are `MAXALIGN(12) + 4 = 20` bytes, `leftspace = 8192 - 24 - MAXALIGN(16) = 8152`, and `407 × 20 = 8140`:

```
firstrightoff 408:  leftfree = 8152 - 8140 = 12
                    leftfree -= newitemsz(20) + MAXALIGN(sizeof(ItemPointerData))(8)  =  -16   ILLEGAL
firstrightoff 407:  leftfree = 8152 - 8120 = 32
                    leftfree -= 20 + 8                                                =    4   legal
```

So the split moves exactly one existing item plus the new one, and the 8-byte heap-TID reserve — a byte count nbtree spends on a tuple it has not yet built — is what decides it. Measured mean leaf `free_size` of **30.8** at `fillfactor = 100` is the visible consequence.

---

## 2 — The three strategies, and the split-after-new-item bet

`_bt_strategy` (L939) runs *after* the interval is set and may replace it:

| Strategy | Trigger | Effect |
|---|---|---|
| `SPLIT_DEFAULT` | the initial interval contains a split that avoids appending a heap TID | keep the interval |
| `SPLIT_MANY_DUPLICATES` | no split in the interval avoids a heap TID, but the *whole page* has one that does | `state.interval = state.nsplits` — consider every legal candidate; perfect penalty forced to `indnkeyatts` so the chosen point is immediately left or right of the duplicate group |
| `SPLIT_SINGLE_VALUE` | not even a whole-page split avoids a heap TID (page is all one value) | `usemult = true`, `fillfactormult = BTREE_SINGLEVAL_FILLFACTOR / 100 = 0.96`, re-sort, `interval = 1` |

Two guards. Single-value strategy is taken only when the page looks like the *rightmost* page for that value (`state->is_rightmost`, or the high key compares equal to the new item, L1019-L1034), since otherwise ever-decreasing insertions would strand free space repeatedly. And `_bt_bestsplitloc` L820-L846 refuses a many-duplicates split when the new item sits within 9 offsets to the right of the chosen point, falling back to `state->splits[0]` to avoid the NULLS-FIRST pathology its comment describes.

**`_bt_afternewitemoff` (L635)** is the fourth case, and it is a *bet*: that a non-rightmost leaf receiving a monotonically increasing insert at the right edge of a local grouping will receive more of that grouping soon. It is gated hard:

- `if (nkeyatts == 1) return false;` — **L648-L650. Single-column indexes are categorically excluded.**
- `newitemoff == P_FIRSTKEY` → false; tuples must be equisized (`newitemsz == minfirstrightsz` **and** `newitemsz * (maxoff - 1) == olddataitemstotal`) and no wider than `MAXALIGN(sizeof(IndexTupleData) + sizeof(int64) * 2) + sizeof(ItemIdData)` = 28 bytes;
- the item to its left must share the first attribute (`_bt_keep_natts_fast > 1`) and, unless the new item is past `maxoff`, have an **adjacent heap TID** (`_bt_adjacenthtid` L754: same heap block, or one block up at `FirstOffsetNumber`).

When it fires with `usemult = false`, `_bt_findsplitloc` L789-L797 short-circuits the entire machinery and returns `newitemoff` with `*newitemonleft = true` — **the new item becomes the last item on the left page, exactly.**

### E2 — the `nkeyatts == 1` guard, observed as a binary outcome

One table, two indexes, identical logical key order and identical insertion sequence: `pg29_g2` on `(a, b)` (two `bigint` key attributes, eligible) and `pg29_g1` on `(c)` where `c = a*1000000 + b` (one key attribute, excluded at L648). 200 groups seeded with 10 rows each, then phase 2 inserts `b` 11→60 group by group — localized, monotonically increasing, into the middle of the index. Splits attributed per index by joining `pg_get_wal_block_info` on `relfilenode`.

| index | key attrs | `SPLIT_L` | `SPLIT_R` | records with `firstrightoff == newitemoff` |
|---|---:|---:|---:|---:|
| `pg29_g2` `(a,b)` | 2 | 74 | 8 | **73 of 82** |
| `pg29_g1` `(c)` | 1 | 6 | 39 | **0 of 45** |

73 of the two-attribute index's 82 splits put the split point exactly at the new item. The single-attribute index, given the same keys in the same order, does it **zero times**. That is `if (nkeyatts == 1) return false;` measured from the outside, with no debugger.

**And the bet did not pay here, which is the honest half.** After a phase 3 that inserted `b` 61→110 into every group:

| index | leaves | mean `live_items` | items at page capacity | density |
|---|---:|---:|---:|---:|
| `pg29_g2` `(a,b)` | 139 | 159.3 | 291 | **54.7%** |
| `pg29_g1` `(c)` | 64 | 344.8 | 407 | **84.7%** |

The index *denied* the optimization converged half again as dense. Each split-after-new-item leaves a nearly-empty right page; the following inserts for that group do land in it, but they trigger the optimization again rather than filling the page. This is precisely the self-limiting risk the function's own comment names ("We may leave extra free space remaining on the rightmost page of a 'most significant column' grouping ... if that grouping never ends up having future insertions that use the free space"), and here the limiting did not kick in within 110 rows per group. **Caveat stated plainly: the two indexes have different tuple widths (28 vs 20 bytes per item), so the capacity column is the normalisation and the raw leaf counts are not comparable.** The binary `firstrightoff == newitemoff` result does not depend on width at all.

---

## 3 — Deduplication: posting lists and a byte ceiling you can derive

Before splitting a full leaf, `_bt_findinsertloc` calls `_bt_delete_or_dedup_one_page` (`nbtinsert.c` L2683) — "three operations ... simple index deletion, bottom-up index deletion, and deduplication", tried in that order, each returning early if it freed `insertstate->itemsz`:

1. **Simple deletion** — scan the line pointer array for `ItemIdIsDead` and run `_bt_simpledel_pass`. Unconditional; the `BTP_HAS_GARBAGE` flag is *maintained but no longer consulted* (L2669-L2680).
2. **Bottom-up deletion** — only when `indexUnchanged || uniquedup`, i.e. the executor hinted the incoming tuple is logically unchanged, or a unique index already has physical duplicates.
3. **Deduplication** — only when `BTGetDeduplicateItems(rel) && itup_key->allequalimage`.

`_bt_dedup_pass` (`nbtdedup.c` L58) builds the new page in a temp copy, walking offsets from `P_FIRSTDATAKEY` and merging any run where `_bt_keep_natts_fast(rel, state->base, itup) > nkeyatts` — equality *past* the key attributes, which is why `allequalimage` is required: the opclass must guarantee equal datums are byte-interchangeable.

**The ceiling.** `state->maxpostingsize = Min(BTMaxItemSize(page) / 2, INDEX_SIZE_MASK)` (L87) — "a good idea to limit the size of posting lists to one sixth of a page". For an 8 kB page, from `nbtree.h` L164-L168:

```
BTMaxItemSize = MAXALIGN_DOWN((8192 - MAXALIGN(24 + 3*4) - MAXALIGN(16)) / 3) - MAXALIGN(6)
              = MAXALIGN_DOWN(8136 / 3) - 8  =  2712 - 8  =  2704
maxpostingsize = 2704 / 2 = 1352
```

`_bt_dedup_save_htid` L512 refuses a merge when `MAXALIGN(basetupsize + (nhtids + n) * sizeof(ItemPointerData)) > maxpostingsize`, and `_bt_form_posting` L880 sizes the tuple the same way. For a single `int4` key the base tuple is 16 bytes on the page, so:

```
MAXALIGN(16 + 6n) <= 1352   =>   16 + 6n <= 1352   =>   n <= 222.67   =>   n = 222
tuple size = MAXALIGN(16 + 222*6) = MAXALIGN(1348) = 1352
```

**Single-value strategy's extra step.** When `_bt_do_singleval` (L781) finds the new item equal to both the first and last item on the page, `_bt_dedup_pass` counts maxpostingsize-capped tuples; at the fifth it calls `_bt_singleval_fillfactor` (L823) to shrink the ceiling for the sixth, and at the sixth it stops merging entirely:

```
leftfree  = 8192 - 24 - MAXALIGN(16) - newitemsz(20) - MAXALIGN(6)(8) = 8124
reduction = 8124 * ((100 - 96) / 100.0) = 324
maxpostingsize = 1352 - 324 = 1028   =>   MAXALIGN(16 + 6n) <= 1028   =>   n = 168, tuple 1024
```

### E3 — 222, 168, and 1,278 TIDs per leaf, all measured

200,000 rows, single `int` key. Arm A and B have 1,000 duplicates per value; arm C has two values of 100,000 each, so one value spans many pages and single-value strategy actually binds.

| arm | `deduplicate_items` | index pages | leaves | mean `live_items` | min `free_size` | `DEDUP` records | `SPLIT_R` bytes |
|---|---|---:|---:|---:|---:|---:|---:|
| A — 1,000 dups | off | 605 | 600 | 334.3 | **300** | — | 769,248 |
| B — 1,000 dups | on | **202** | 200 | **6.0** | 1,976 | 3,586 | 420,288 |
| C — 100,000 dups | on | **160** | 158 | 8.9 | **292** | 1,419 | 64,928 |

**Arm A's `min free_size = 300`** is the single-value fillfactor on a plain index: 4% of 8,152 is 326, and the page stops there instead of at 50%.

**Arm B's `live_items = 6.0`, dead flat across 200 leaves,** is the single-value deduplication design read off the page: five maxpostingsize-capped posting lists plus one smaller sixth, and then `state->deduplicate = false`.

**Arm C closes the arithmetic to the TID.** The item-length histogram over all 158 leaves:

| `itemlen` | `nposting` | count | what it is |
|---:|---:|---:|---|
| 1352 | **222** | 781 | the predicted ceiling, `MAXALIGN(16 + 222*6)` |
| 1024 | **168** | 156 | the predicted `_bt_singleval_fillfactor` sixth, `MAXALIGN(16 + 168*6)` |
| 24 | — | 312 | pivot high keys with an appended heap TID |
| 16 | — | 319 | plain non-pivot tuples |

781 ≈ 5 × 156 and there are exactly 156 of the reduced sixth — one per page. Leaf block 5 carries **7 items holding 1,278 heap TIDs**: `5 × 222 + 168 = 1278`. That is **6.4 bytes of index per indexed row**, against the 20 bytes (16 + line pointer) a plain index spends.

```mermaid
flowchart LR
  subgraph PLAIN["deduplicate_items = off — 8152 usable bytes"]
    direction TB
    P1["407 x (MAXALIGN(12) + ItemIdData)<br/>= 407 x 20 bytes"]
    P2["&equiv; 407 heap TIDs per leaf"]
    P1 --> P2
  end
  subgraph DEDUP["deduplicate_items = on, single-value strategy"]
    direction TB
    D1["5 x 1352-byte posting list<br/>MAXALIGN(16 keysize + 222 x 6)"]
    D2["1 x 1024-byte posting list<br/>ceiling cut by 324 = 8124 x 0.04"]
    D3["&equiv; 1278 heap TIDs per leaf"]
    D1 --> D3
    D2 --> D3
  end
  PLAIN ==> |"3.14x more TIDs per page"| DEDUP
```

**What it costs in WAL.** Arm B emitted 3,586 `DEDUP` records (52-60 bytes, 190,468 bytes total) to save 348,960 bytes of split records — a net WAL saving of 158,492 bytes *and* two thirds of the index. A `DEDUP` record is tiny because the intervals array is registered with `XLogRegisterBufData` against a `REGBUF_STANDARD` block — "The intervals array is not in the buffer, but pretend that it is" (`nbtdedup.c` L256-L261) — so a record carrying a full-page image need not store the array at all. 3,586 records over 200 leaves is ~18 passes per page, the "several single value strategy deduplication passes" the design predicts, each cheap because it skips the large tuples the previous pass left.

---

## 4 — Page deletion: live → half-dead → deleted → recyclable

Only VACUUM deletes pages, and only empty non-rightmost non-root leaf pages. `_bt_pagedel` (`nbtpage.c` L1807) is a loop around two stages, each of which is one atomic WAL record.

**Stage 1 — `_bt_mark_page_halfdead` (L2083).** Establish how tall the to-be-deleted subtree is (`_bt_lock_subtree_parent` L2816 walks up while the page is the rightmost child of a single-downlink parent), then in one critical section: overwrite the subtree parent's downlink-to-topparent with the *next* downlink and `PageIndexTupleDelete` that next pivot (L2213-L2218), set `BTP_HALF_DEAD` on the leaf, and overwrite the leaf's high key with an 8-byte `IndexTupleData` whose `t_tid` block half carries the top-parent link — `InvalidBlockNumber` when the leaf is its own top parent (L2229-L2235).

> The key space moves **right**, not left. "Lanin and Shasha make the key space move left when deleting a page, whereas the key space moves right here" (L2205-L2208) — which is why the downlink to the target cannot simply be deleted; it must be overwritten with its right neighbour's.

**Stage 2 — `_bt_unlink_halfdead_page` (L2309),** called repeatedly until the leaf itself is deleted. One page per call, top-down: re-link the target's left and right siblings around it, then `BTPageSetDeleted(page, safexid)` where `safexid = ReadNextFullTransactionId()` (L2649-L2650). `BTPageSetDeleted` (`nbtree.h` L239-L254) clears `BTP_HALF_DEAD`, sets `BTP_DELETED | BTP_HAS_FULLXID`, and rewrites `pd_lower` so the page's entire contents are one 8-byte `BTDeletedPageData`.

**Stage 3 — recycling, deferred.** `_bt_pendingfsm_add` (L3065) queues `(target, safexid)` in safexid order; `_bt_pendingfsm_finalize` (L2998) forces a horizon recomputation via `GetOldestNonRemovableTransactionId` and then `RecordFreeIndexPage`s the prefix for which `GlobalVisCheckRemovableFullXid(heaprel, safexid)` is true, breaking at the first that is not. `BTPageIsRecyclable` (`nbtree.h` L291-L318) is the same test applied to a page read off disk.

```mermaid
flowchart TD
    L(["Live: empty, non-rightmost, non-root leaf"]) --> H
    H["HALF-DEAD &nbsp;btpo_flags &amp; 16<br/>_bt_mark_page_halfdead<br/>downlink removed from the subtree parent<br/>high key overwritten: 8-byte topparent link<br/>XLOG_BTREE_MARK_PAGE_HALFDEAD, 74 bytes"]
    H -- "crash or cancel lands here" --> H2["survives recovery as-is;<br/>next VACUUM resumes at stage 2"]
    H2 --> H
    H --> D["DELETED &nbsp;btpo_flags &amp; 260<br/>_bt_unlink_halfdead_page, once per subtree page<br/>siblings re-linked around it<br/>BTPageSetDeleted(ReadNextFullTransactionId)<br/>XLOG_BTREE_UNLINK_PAGE, 98 bytes + FPI"]
    D --> T{{"still reachable by btpo_next &mdash; that is the point:<br/>a scan holding a stale link walks right through it"}}
    T --> R["RECYCLABLE<br/>GlobalVisCheckRemovableFullXid(safexid)<br/>_bt_pendingfsm_finalize &rarr; RecordFreeIndexPage<br/>reported as 'reusable', never by the same VACUUM"]
    R --> A(["_bt_allocbuf hands the block out again"])
    A --> L
```

### E4 — 818 + 820, and 0 reusable then 820 reusable

400,000 rows, `autovacuum_enabled = off`, then `DELETE` of a contiguous 300,001-key range and one VACUUM. Index: 1,099 pages, 1,093 leaves, 3-level tree.

```
index "pg29_pi": pages: 1099 in total, 820 newly deleted, 820 currently deleted, 0 reusable
```

| record type | n | min | max | total bytes | FPIs |
|---|---:|---:|---:|---:|---:|
| `MARK_PAGE_HALFDEAD` | 818 | **74** | 5,791 | 72,063 | 3 of 1,475 (repeat run) |
| `UNLINK_PAGE` | 820 | 4,963 | 7,483 | 6,131,900 | 1,479 of 1,480 (repeat run) |
| `VACUUM` | 821 | 115 | 4,575 | 643,957 | 3 of 1,478 (repeat run) |
| `META_CLEANUP` | 1 | 72 | 72 | 72 | 0 |

**818 half-dead markings against 820 unlinks.** One stage-1 record per *leaf* deleted; one stage-2 record per *page* in the subtree. The difference is exactly the number of internal pages that came out with their children — and `bt_multi_page_stats` agrees to the page:

| `btpo_flags` | decode | pageinspect `type` | count |
|---:|---|---|---:|
| 1 | `BTP_LEAF` | `l` | 275 |
| 2 | `BTP_ROOT` | `r` | 1 |
| 0 | internal | `i` | 2 |
| **260** | `BTP_HAS_FULLXID \| BTP_DELETED` | `D` | **2** |
| **261** | `BTP_HAS_FULLXID \| BTP_DELETED \| BTP_LEAF` | `d` | **818** |

`820 − 818 = 2 = ` the two deleted internal pages. The accounting closes with nothing left over.

**The minimum record sizes decompose exactly**, the same way the split record did:

```
MARK_PAGE_HALFDEAD = 24 + 20 + 8 + 2 + 20 (SizeOfBtreeMarkPageHalfDead) =  74   measured min 74
UNLINK_PAGE        = 24 + 20 + 8 + 8 + 2 + 36 (SizeOfBtreeUnlinkPage)   =  98   measured min 98
```

`SizeOfBtreeUnlinkPage` is 36 and not 32 because `FullTransactionId safexid` forces 4 bytes of padding after `level`. The three block references are target / left sibling / right sibling (`nbtxlog.h` L303-L307).

**The price of reclaiming a page is roughly a page.** 6,131,900 bytes of `UNLINK_PAGE` for 820 pages = **7,478 bytes of WAL per 8,192-byte page reclaimed**, and a separate run attributed 6,099,380 of 1,480 records' bytes to full-page images — 1,479 of 1,480 records carried one, because the two surviving siblings are `REGBUF_STANDARD` and are being touched for the first time since the checkpoint. Deletion is cheap in CPU and expensive in WAL.

**Deferred recycling, observed.** The first VACUUM reports `0 reusable`; a second VACUUM over the same unchanged index reports `0 newly deleted, 820 currently deleted, 820 reusable`. Nothing changed between them except that `safexid` became removable. And a deleted page keeps its sibling links: blocks 139, 140 and 141 all report `btpo_prev = 138` with `btpo_next` 140, 141, 142 — the right-link chain still walks *through* the tombstones, while every one of them points back at the last surviving page on the left.

### E5 — `btm_fastroot` finally diverges from `btm_root`

This has been open since lesson 28 and the reason it never fired is a direction. `_bt_unlink_halfdead_page` L2567 only considers moving the fast root when `leftsib == P_NONE && rightsib_is_rightmost` *and* the right sibling is itself rightmost — the deleted page must be the **leftmost** on its level, with one page left over. Deleting from the right end of the key space can never satisfy that.

| experiment | surviving keys | `btm_root` / `btm_level` | `btm_fastroot` / `btm_fastlevel` | point lookup |
|---|---|---|---|---|
| delete `id > 300` (keep the left) | lowest 300 | 290 / 2 | 290 / 2 — **unchanged** | `shared hit=4` |
| delete `id <= 399700` (keep the right) | highest 300 | 290 / 2 | **1098 / 0** | **`shared hit=2`** |

With 1,092 of 1,093 leaves deleted from the left, the metapage's fast root is a **leaf page two levels below the real root**, and `EXPLAIN (ANALYZE, BUFFERS)` charges an equality lookup 2 buffers instead of 4. The real root and the one surviving internal page are still there, still linked, and are simply never visited. Planning still reads 59-62 buffers because `plancat.c` calls `_bt_getrootheight`, which is lesson 28's finding holding unchanged.

---

## 5 — The two interrupted states, caught on disk

Both of nbtree's transient flags are reachable only by killing a backend inside a very small window. Both were caught by `kill -9`-ing the postmaster and letting crash recovery stop part-way through a multi-record operation. The trick that makes this cheap is choosing a workload where the record you want recovery to *miss* is large, so the end of valid WAL is likely to land inside it.

### E6 — `BTP_HALF_DEAD`, caught on attempt 1

A `VACUUM` over the E4 index was killed 0.15 s in. `UNLINK_PAGE` records are ~6 kB, so the odds of recovery stopping between a stage-1 and a stage-2 record are high.

```
blk=855 flags=17 level=0 prev=285 next=856 live_items=1 dead=0 free=8136 type=e
off=1 len=8 ctid=(4294967295,0) data=
downlinks_to_855 = 0
```

Every clause of the source is in those three lines. `flags = 17` is `BTP_LEAF | BTP_HALF_DEAD`. The page has exactly **one item, 8 bytes long, with no key data at all** — `trunctuple.t_info = sizeof(IndexTupleData)`, written over `P_HIKEY`. Its `t_tid` block half is `4294967295` = `InvalidBlockNumber`, which is `BTreeTupleSetTopParent(&trunctuple, InvalidBlockNumber)` saying *the leaf is its own top parent*, the degenerate one-page subtree. **No internal page anywhere in the index holds a downlink to block 855** — stage 1 finished — while `btpo_prev`/`btpo_next` still stitch it into the leaf chain. That is the definition of "empty, but still in tree", on disk.

It is also harmless. A full range scan across it returned **99,999 rows, 99,999 distinct**, and the next VACUUM simply resumed — `107 newly deleted`, after which block 855 reads `flags=261 type=d prev=285 next=856`: same sibling links, now a tombstone, zero half-dead pages left. Note that `bt_page_stats` reports a half-dead page as `type='e'` (empty), which is not a type you would guess.

### E7 — `BTP_INCOMPLETE_SPLIT`, which lesson 28 could only read about

`_bt_split` sets `BTP_INCOMPLETE_SPLIT` on the left page (`nbtinsert.c` L1557) and `_bt_insert_parent` clears it (L1307 / L1962 / L2550); recovery has to stop between those two records, so the `INSERT_UPPER` record wants to be large. Wide `text` keys failed, because **`index_form_tuple` compresses a varlena index key over `TOAST_INDEX_TARGET`: `repeat('x',2600)` became ~40 bytes and the index was 75 pages for 20,000 rows.** `bytea` from `gen_random_bytes` is incompressible (and capped at 1,024 bytes per call, so three concatenated) and gave 2,696-byte items at 2.5 per leaf. The insert must also be *in flight* at kill time, so the workload became a never-committing `DO $$ LOOP INSERT ... END LOOP $$`.

Caught on the third kill:

```
blk=32221 flags=129 level=0 prev=24975 next=35038 live=2 free=2748
blk=35038 flags=1   level=0 prev=32221 next=11399 live=3
downlinks_to_32221 = 1     downlinks_to_35038 = 0
INCOMPLETE_SPLIT pages in the whole 35,337-page index = 1
```

`flags = 129` is `BTP_LEAF | BTP_INCOMPLETE_SPLIT`. The split itself completed — the right page 35038 exists, holds items, and the sibling links are mutual — but **the parent has a downlink to the left half and none to the right half.** That is exactly what the flag name says: "right sibling's downlink is missing". Inserting 3,000 further rows into that key space cleared it: `_bt_moveright`'s `forupdate && P_INCOMPLETE_SPLIT` branch (lesson 28's §2, `nbtsearch.c` L302) called `_bt_finish_split`, and the page now reads `flags=65` (`BTP_LEAF | BTP_HAS_GARBAGE`) with zero `BTP_INCOMPLETE_SPLIT` pages left in the index.

**Honest limits on E7.** The transaction never committed, so `count(*)` on the table is 0 — the index pages are physically present and logically empty of visible rows. The flag and the downlink asymmetry are structural facts about the page and are unaffected by that; the *scan correctness* claim is only made for E6, where the rows were committed.

### Provenance — and a bug in the binary every number above was measured on

The running cluster is the **16.15** build; the only source package in the Ubuntu archive is **16.16-0ubuntu0.24.04.1**. All seven `src/backend/access/nbtree/*` files and both headers in the local tree hash to the upstream `REL_16_16` blobs exactly, so citations are honest for 16.16; the question is whether they describe 16.15.

| file | blob at REL_16_16 | equal at REL_16_15? |
|---|---|---|
| `nbtsplitloc.c` | `43b67893` / 43,147 B | yes — line numbers valid for the running binary |
| `nbtdedup.c` | `d4db0b28` / 38,048 B | yes |
| `nbtinsert.c` | `d33f814a` / 106,369 B | yes |
| `nbtree.h` | `9020abeb` / 50,774 B | yes |
| `nbtxlog.h` | `7dd9fd02` / 14,956 B | yes |
| `nbtpage.c` | `cd7895d8` / 103,526 B | **no** — `6558aea4` / 103,285 B at 16.15 |

`nbtpage.c` was recovered at `REL_16_15` and hashed to `6558aea4` / 103,285 bytes exactly, then diffed locally rather than mapped from commits. **Four hunks, and the inherited band table from lesson 28 is confirmed:** offset 0 below 16.16 line 1957, `+1` for 1957-2392, unmapped for 2393-2407, `−7` from 2408 on; 3,117 − 7 = 3,110 lines. Per hunk, which shape the running binary has:

- `@@ -1892,11 +1892,11 @@` — comment reflow in `_bt_pagedel`, line-count preserving. No code difference.
- `@@ -1951,7 +1951,6 @@` — **16.15 L1954 still carries `Assert(leafblkno == scanblkno);`**, removed by `b87cc7a3`. Faulty, and unreachable on this non-assert Debian build.
- `@@ -2394,7 +2393,15 @@` — **the real one.** 16.16 L2395-L2404 re-reads `leafleftsib`/`leafrightsib` from the page after re-locking `leafbuf`; **16.15 L2396-L2397 is the bare `if (target != leafblkno) _bt_lockbuf(...)` with no re-read.** Commit `4bd8a961` (2026-10-26, backpatched through 14). Because the leaf buffer is registered `REGBUF_WILL_INIT`, redo rebuilds the page from the record, so a stale `leafleftsib` becomes **corrupted half-dead leaf pages on standbys**. Everything §4 and §5 read in `_bt_unlink_halfdead_page` *above* line 1957 is identical in both; the multi-level path at L2395 is the buggy shape here. The trigger needs a multi-level page deletion racing a split of the half-dead page's left sibling — **not attempted this run, and not claimed.**
- `@@ -2614,9 +2621,9 @@` — comment only, following the `−7` offset.

Everything cited from `nbtpage.c` in §4 and §5 is either below 1892 (offset zero) or in `_bt_pendingfsm_*` at 2957+ (offset −7, content unchanged); mapped lines were spot-checked against the recovered 16.15 file, not only against the line-count total. **The Part VI Debian-patch boundary audit was discharged by lesson 28** (14 series entries, 24 path lines, 23 files, none touching `access/nbtree/*`, `nbtree.h` or `nbtxlog.h`), so it was not re-run; the next is due at Part VII, lesson 31.

---

## Hands-On

Everything below runs against the pre-installed `postgresql-16` cluster with `pageinspect` and `pg_walinspect`. Run every `psql` through `su postgres -c`.

**1. Read the split point out of `record_length` alone.**

```sql
CREATE TABLE sp(id int);
CREATE INDEX sp_i ON sp(id) WITH (fillfactor=100);   -- then repeat with 90 and 50
CHECKPOINT;
SELECT pg_current_wal_lsn() AS a \gset
INSERT INTO sp SELECT g FROM generate_series(1,20000) g;
INSERT INTO sp VALUES (2000000); CHECKPOINT;
SELECT pg_current_wal_lsn() AS c \gset
SELECT record_length, description
FROM pg_get_wal_records_info(:'a', :'c')
WHERE resource_manager='Btree' AND record_type LIKE 'SPLIT%' LIMIT 3;
```

**What to look for:** `firstrightoff` should be `407` at fillfactor 100, `367` at 90, `204` at 50, with `record_length` 112 / 752 / 3360 and `min = max` across every record. Then confirm the additive model by joining `pg_get_wal_block_info(w.start_lsn, w.end_lsn)` laterally — it needs a **non-empty** LSN range, so both columns, not `start_lsn` twice — and checking that `64 + block_data_length(0) + block_data_length(1)` equals `record_length`.

**2. Watch a posting list hit its ceiling.**

```sql
CREATE TABLE dd(k int);
CREATE INDEX dd_i ON dd(k) WITH (deduplicate_items=on);
INSERT INTO dd SELECT (g-1)/100000 FROM generate_series(1,200000) g;
SELECT itemoffset, itemlen, coalesce(array_length(tids,1),0) AS nposting
FROM bt_page_items('dd_i', 5) ORDER BY itemoffset;
```

**What to look for:** five items of `itemlen = 1352` with `nposting = 222`, then one of `itemlen = 1024` with `nposting = 168`, summing to 1,278 TIDs on one 8 kB page. Re-create the index with `deduplicate_items=off` and compare `pg_relation_size` — 160 pages against 605.

**3. Catch a half-dead page.** Make a large contiguous hole, start a VACUUM, kill the cluster inside it, and look:

```bash
su postgres -c "psql -At -c 'vacuum pg29_hd'" & sleep 0.15
pkill -9 -u postgres postgres; sleep 1
rm -f /var/run/postgresql/.s.PGSQL.5432.lock /var/run/postgresql/.s.PGSQL.5432 \
      /var/lib/postgresql/16/main/postmaster.pid        # the lock file is NOT removed for you
pg_ctlcluster 16 main start
```

```sql
SELECT blkno, btpo_flags, btpo_prev, btpo_next, live_items, type
FROM bt_multi_page_stats('pg29_hdi', 1, (pg_relation_size('pg29_hdi')/8192)::int - 1)
WHERE (btpo_flags & 16) <> 0;
```

**What to look for:** `btpo_flags = 17`, `live_items = 1`, `type = 'e'`, and a single 8-byte item at offset 1 whose `ctid` block half is `4294967295`. Then count downlinks to it across every internal page — it should be **zero** — and run one more VACUUM to watch it become `flags = 261`.

**4. Make the fast root diverge.** This is the arm that only works in one direction:

```sql
DELETE FROM pg29_q WHERE id <= 399700;   -- delete from the LEFT, keep the right
VACUUM pg29_q;
SELECT root, level, fastroot, fastlevel FROM bt_metap('pg29_qi');
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF) SELECT count(*) FROM pg29_q WHERE id = 399800;
```

**What to look for:** `fastroot` on a leaf page with `fastlevel = 0` while `root`/`level` stay at the three-level tree, and the lookup's `shared hit` dropping from 4 to 2. Repeat with `DELETE ... WHERE id > 300` and nothing moves.

---

## Where This Breaks Down

1. **The split-after-new-item optimization is a prediction, and a wrong prediction costs space permanently.** E2's two-attribute index converged at 54.7% leaf density where the index denied the optimization reached 84.7%, for the same keys in the same order. The function's comment calls the effect self-limiting; within 110 rows per group it did not limit. A composite index whose leading column groups tightly but whose groups *stop growing* is the shape that pays for this, and nothing in `EXPLAIN` will tell you.
2. **Single-value strategy leaves 4% of every page empty and that is the good case.** Arm A's plain index at `min free_size = 300` is the strategy working as designed. The bad case is the guard: a page full of one value that is *not* the rightmost page for that value falls back to the default strategy, so a bulk load of duplicates in descending order gets a very different index from the same load ascending.
3. **Deduplication requires `allequalimage`, which excludes `numeric`, `text` under a nondeterministic collation, and anything with an opclass whose equal datums are not byte-interchangeable.** It is also off for the posting-list *split* path (`newitem` can never be a posting tuple — `Assert(!BTreeTupleIsPosting(newitem))` at `nbtsplitloc.c` L187), so a posting list that must absorb one more TID in the middle is split first and merged later.
4. **Reclaiming an index page costs about a page of WAL** — 7,478 bytes of `UNLINK_PAGE` per 8,192-byte page, with 1,479 of 1,480 records carrying a full-page image of the surviving siblings. The cure for bloat generates WAL at roughly the rate the bloat occupies disk.
5. **Deleted pages are not free space.** They are tombstones until `safexid` is removable, and a long-running transaction holds that horizon back exactly as it holds back the heap's. E4 needed two VACUUMs to get from `0 reusable` to `820 reusable` on an otherwise idle cluster; with one open repeatable-read transaction it would have needed as many as that transaction lasts.
6. **The fast root only moves in one direction.** Keys deleted from the right of the key space never trigger it, so a time-series index that is pruned from the old end gets the benefit and one pruned from the new end does not. The real root is never reclaimed either way — E5's index kept a root and an internal page nothing will ever read.
7. **The multi-level unlink path on this binary is the pre-`4bd8a961` shape.** `_bt_unlink_halfdead_page` at 16.15 L2396-L2397 does not re-read `leafleftsib` after re-locking the leaf, and `REGBUF_WILL_INIT` means redo trusts the record. Standbys of a 16.15 primary can get corrupted half-dead leaf pages from a multi-level deletion racing a left-sibling split. **Not reproduced here, and the entry does not claim it was.**

## Further Study

- `src/backend/access/nbtree/README`, the "Deleting index tuples during VACUUM" and "Page deletion" sections, which are the design document stage 1 and stage 2 implement.
- The "Prefix B-Trees" paper `_bt_defaultinterval` cites for the split-interval idea (sigma-l, sigma-b), referenced in its own comment.
- PostgreSQL's btree documentation on the `deduplicate_items` and `fillfactor` storage parameters.

## Next Steps

1. **Lesson 30** has to meet posting lists at the scan interface: `amgettuple` must return one heap TID at a time out of a tuple that holds 222 of them, and `amgetbitmap` must not. `_bt_readpage` and `_bt_binsrch_posting` — both named but not read by lesson 28 — are its material.
2. **Reproduce `4bd8a961`'s failure**, not just its preconditions. It needs a multi-level deletion racing a split of the half-dead page's left sibling, two sessions and probably GDB, plus `wal_consistency_checking` and a standby. Lesson 34's crash/recovery territory is the natural home; it is listed as open, not done.
3. **Measure bottom-up index deletion.** This lesson read `_bt_bottomupdel_pass`'s contract and never triggered it; that needs `indexUnchanged`, i.e. an `UPDATE` not touching the indexed column. Version-churn territory, so lesson 33's row locking.
4. **Price `_bt_afternewitemoff` on a workload where the bet is right.** E2 showed the cost when groups stop growing; the symmetric arm is an index whose groups grow indefinitely, where the optimization should beat 50:50 splits. Two arms, one table.

## Sources

- [`src/backend/access/nbtree/nbtsplitloc.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtsplitloc.c) — split-point enumeration, ranking, interval and penalty; read whole.
- [`src/backend/access/nbtree/nbtdedup.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtdedup.c) — `_bt_dedup_pass`, `_bt_dedup_save_htid`, `_bt_form_posting`, `_bt_do_singleval`, `_bt_singleval_fillfactor`.
- [`src/backend/access/nbtree/nbtpage.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtpage.c) — `_bt_pagedel`, both stages, `_bt_pendingfsm_*`; the only cited file differing across the minor releases.
- [`src/backend/access/nbtree/nbtinsert.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtinsert.c) — `_bt_delete_or_dedup_one_page`'s ordering and the `BTP_INCOMPLETE_SPLIT` set/clear sites.
- [`src/include/access/nbtree.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/nbtree.h) — `BTMaxItemSize`, the fillfactor constants, `BTDedupStateData`, `BTPageSetDeleted`, `BTPageIsRecyclable`.
- [`src/include/access/nbtxlog.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/nbtxlog.h) — `xl_btree_dedup`, `xl_btree_mark_page_halfdead`, `xl_btree_unlink_page` and their `SizeOf` macros.
- [`src/backend/access/nbtree/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/README) — the page-deletion design and the key-space-moves-right rationale.
- [`src/backend/access/nbtree/nbtxlog.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtxlog.c) — redo side, for `REGBUF_WILL_INIT` handling of the half-dead page.
- [`src/backend/access/nbtree/nbtree.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtree.c) — `btvacuumscan`'s call into `_bt_pagedel`, for the `pages_newly_deleted` / `pages_free` accounting.

## Takeaways

- **nbtree makes structural decisions by scoring a materialized candidate list, never by arithmetic.** `_bt_findsplitloc` records every legal split point, weights it by fillfactor, narrows to a 5%-tolerance interval, and picks the lowest penalty — where penalty on a leaf is *which attribute distinguishes the two halves* and on an internal page is *how many bytes the new high key will cost*.
- **The 8-byte heap-TID reserve that `_bt_recsplitloc` charges to the left page is a real, decisive quantity.** It is why `fillfactor = 100` splits at offset 407 rather than 408, leaving 30.8 bytes free per leaf instead of 12.
- **`record_length = 64 + block_data_length(0) + block_data_length(1)`** for a rightmost leaf split, four for four — so a split's WAL record size is a free, exact readout of where the split point landed, with no instrumentation at all. `MARK_PAGE_HALFDEAD = 74` and `UNLINK_PAGE = 98` decompose the same way.
- **A single `if (nkeyatts == 1) return false;` is visible from outside the server**: 73 of 82 splits in a two-attribute index land exactly at `newitemoff`; 0 of 45 do in a single-attribute index given identical keys. And the optimization it guards is a bet that cost 30 points of leaf density when the groups stopped growing.
- **Deduplication's ceiling is derivable and it binds exactly.** `BTMaxItemSize(8192)/2 = 1352` ⇒ 222 TIDs per posting list for an `int4` key, and `_bt_singleval_fillfactor`'s `8124 × 0.04 = 324` reduction ⇒ 168 for the sixth. Measured: 781 tuples at 222, 156 at 168, **1,278 heap TIDs on one leaf page — 6.4 bytes of index per row against 20.**
- **Page deletion is a crash-tolerant state machine and both transient states are observable with `pageinspect` alone.** A half-dead page is an 8-byte tombstone high key with zero downlinks and intact sibling links; an incomplete split is a left page whose right sibling has no downlink. Both were caught with `kill -9` and repaired by the normal path.
- **Reclaiming an index page costs ~7.5 kB of WAL and two VACUUMs,** and the second VACUUM exists only because `safexid` must age out. Deletion is not reclamation; it is the start of a wait.
