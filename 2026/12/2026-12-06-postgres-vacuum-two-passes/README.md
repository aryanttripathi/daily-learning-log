<!--
entry-meta
date: 2026-12-06
type: lesson
track: PostgreSQL
lesson: 19
category: Database Internals
title: VACUUM: the two heap passes, the dead-TID store, and index bulk deletion
slug: postgres-vacuum-two-passes
-->

# VACUUM: the two heap passes, the dead-TID store, and index bulk deletion

**2026-12-06 · PostgreSQL Track · Lesson 19 of 35**

## Where This Fits

- **Lesson 18** ([`2026-12-05-postgres-freezing-wraparound`](../2026-12-05-postgres-freezing-wraparound/README.md)) took the *freezing* half of `vacuumlazy.c`: the two cutoffs, the four page trackers, `XLOG_HEAP2_FREEZE_PAGE`, and the `relfrozenxid → datfrozenxid → oldestXid` ladder. It also reached the wraparound failsafe from the outside and watched it switch six things off. Four of those six — `do_index_vacuuming`, `do_index_cleanup`, `do_rel_truncate`, and the `BAS_VACUUM` ring — are the subject of **this** lesson.
- **This lesson** takes the *removal* half. Freezing rewrites tuples in place; removal has to delete them from the indexes first, and that ordering constraint is the entire reason VACUUM visits the heap twice. The three units: the pass-1/index/pass-2 state machine, the flat `VacDeadItems` array that carries TIDs between them, and `ambulkdelete` as seen from the caller's side.
- **What this lesson does not re-teach:** `heap_page_prune` itself (lesson 07), the visibility map's bit semantics (lesson 06), the FSM tree (lesson 05), `OldestXmin` and the freeze cutoffs (lesson 18). Those are inputs here.
- **What it sets up:** lesson 20 (SSI) needs the TID-recycling interlock established below; lessons 28–30 take the nbtree side of `btvacuumscan` — this lesson reads it strictly from `index_bulk_delete`'s perspective, as the contract a table AM imposes on an index AM.

**Everything below is measured on the pinned build** unless a line says otherwise: PostgreSQL 16.15 (Ubuntu `16.15-0ubuntu0.24.04.1`), x86_64, Linux 6.18, ext4, 2 vCPU / 8 GB, `block_size` 8192, `shared_buffers` 128 MB, `maintenance_work_mem` 64 MB, `data_checksums off`, `wal_log_hints off`, stock `autovacuum_freeze_max_age` (200 M) and stock `vacuum_failsafe_age` (1.6 B) — so **no restart and no failsafe was needed this run**, which is a change from lesson 18. Source read at upstream `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b`; every file byte-verified (see **Sources**). Seven experiments, `pg19_*` tables, extensions `pageinspect`, `pg_walinspect`, `pg_visibility`.

---

## 1. Two passes over the heap, one state machine

### 1.1 The ordering constraint, stated once

An index entry is a `(key, TID)` pair with no visibility information of its own. A heap line pointer is reachable from an index entry and from nothing else. So the moment a line pointer is set to `LP_UNUSED`, its slot is available for a future `INSERT`, and any index entry still pointing at it now points at a *different row*. That is TID recycling, and it is a wrong-answer bug, not a space leak.

Therefore the order is forced:

1. make the tuple's storage go away but keep the line pointer, marked `LP_DEAD`, as a tombstone that nothing may reuse;
2. remove every index entry whose TID is in the set of tombstones — **all** indexes, completely;
3. only then turn the tombstones into `LP_UNUSED`.

`vacuumlazy.c`'s own comment above `lazy_vacuum_heap_rel` states it in one sentence ([L2401–L2404](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/vacuumlazy.c)):

> *Note: the reason for doing this as a second pass is we cannot remove the tuples until we've removed their index entries, and we want to process index entry removal in batches as large as possible.*

Two clauses, two different motivations. The first clause is correctness and admits no alternative. The second is purely an optimisation: the batch exists so that one physical scan of each index can discharge many heap pages' worth of tombstones. Section 2 is about what happens when the batch does not fit.

### 1.2 Who calls whom

| Step | Function | File:line | What it leaves behind |
|---|---|---|---|
| Pass 1, per page | `lazy_scan_prune` | `vacuumlazy.c` L1529 | `LP_DEAD` line pointers on the page; their TIDs appended to `dead_items` at L1905 |
| Pass 1, per page, no cleanup lock | `lazy_scan_noprune` | `vacuumlazy.c` L1954 | **collects pre-existing `LP_DEAD` items only** (appended at L2145); prunes nothing |
| Gate | `lazy_vacuum` | `vacuumlazy.c` L2188 | decides bypass / failsafe / proceed, then zeroes `num_items` at L2301 on every path |
| Index phase | `lazy_vacuum_all_indexes` | `vacuumlazy.c` L2313 | one `ambulkdelete` per index; `num_index_scans++` |
| Pass 2 | `lazy_vacuum_heap_rel` | `vacuumlazy.c` L2409 | `LP_UNUSED` line pointers, VM bits, FSM entries |
| Pass 2, per page | `lazy_vacuum_heap_page` | `vacuumlazy.c` L2497 | the `XLOG_HEAP2_VACUUM` record |

`lazy_vacuum` is called from exactly two places: from inside the pass-1 loop when the store is nearly full (L911, covered in §2.3), and once after the loop ends. Both call sites go through the same gate, which is why the bypass optimisation is explicitly disabled at the first one (`consider_bypass_optimization = false`, L926) — a VACUUM that has already needed a forced round is by definition not a "close to zero dead tuples" VACUUM.

### 1.3 What pass 2 actually does to a page

`lazy_vacuum_heap_page` is 80 lines and does five things, in this order:

1. **`START_CRIT_SECTION()`**, then walk forward through `dead_items` while the block number still matches, calling `ItemIdSetUnused(itemid)` (L2532) and recording the offset in a local `unused[MaxHeapTuplesPerPage]` array. It asserts `ItemIdIsDead(itemid) && !ItemIdHasStorage(itemid)` first — pass 2 refuses to touch a line pointer that is not already a storage-free tombstone.
2. **`PageTruncateLinePointerArray(page)`** (L2539). If the newly-unused pointers form a contiguous run at the *end* of the array, `pd_lower` moves back and those 4-byte slots become free space. A tombstone in the middle of the array stays as a 4-byte `LP_UNUSED` slot.
3. **`MarkBufferDirty`**, then the WAL record: `xl_heap_vacuum` carries a single `uint16 nunused` as main data (`SizeOfHeapVacuum` = 2 bytes, `heapam_xlog.h` L261–L267) and the offset array as *block* data on block reference 0 (L2549–L2561). The offsets are block data, not main data, so they are omitted from the record entirely when the block is being full-page-imaged.
4. **`END_CRIT_SECTION()`** — deliberately, before the visibility test, because `heap_page_is_all_visible` can do I/O and allocate. The comment at L2565–L2569 accepts the consequence: *"If we crash now the page (including the corresponding vm bit) might not be marked all visible, but that's fine. A later vacuum will fix that."*
5. **Re-test all-visible** (L2580) and set the VM bits. This is the *second* visibility verdict on the page in one VACUUM; pass 1 reached one too, and L1866–L1886 keeps an assertion that the two agree whenever the page had no `LP_DEAD` items. The page could not be marked all-visible in pass 1 precisely because the tombstones were there.

Back in `lazy_vacuum_heap_rel`, the per-page loop (L2429–L2461) takes a plain `BUFFER_LOCK_EXCLUSIVE`, **not** a cleanup lock — the comment at L2446 says so explicitly. Pass 1 needs a cleanup lock because it defragments the page and moves tuples; pass 2 only flips flag bits in the line pointer array and never moves anything a concurrent pin could be looking at. That asymmetry is why pass 2 is cheap to *schedule* even on a busy table.

And the loop only visits blocks that appear in `dead_items`. Pages that never had a tombstone recorded are not read at all:

```
-- 1,000-page table, 20 pages carrying one LP_DEAD item each
DEBUG:  table "pg19_byp20": removed 20 dead item identifiers in 20 pages
INFO:  index scan needed: 20 pages from table (2.00% of total) had 20 dead item identifiers removed
```

Twenty pages out of a thousand. The `DEBUG2` line is emitted at `vacuumlazy.c` L2477 and is **the only report of pass 2 anywhere** — `VACUUM VERBOSE` does not print it, and no counter in `pg_stat_*` separates pass-2 page visits from pass-1 ones.

### 1.4 The invariant, and the one assertion worth memorising

L2469–L2472:

```c
/*
 * We set all LP_DEAD items from the first heap pass to LP_UNUSED during
 * the second heap pass.  No more, no less.
 */
Assert(index > 0);
Assert(vacrel->num_index_scans > 1 ||
       (index == vacrel->lpdead_items &&
        vacuumed_pages == vacrel->lpdead_item_pages));
```

"No more, no less" is the contract. The `num_index_scans > 1` escape hatch is there because once a forced round has happened, `lpdead_items` is a running total across rounds while `index` only counts this round's.

### 1.5 The whole machine

```mermaid
flowchart TB
  subgraph P1["Pass 1 &mdash; lazy_scan_heap, page at a time"]
    direction TB
    A["read page, ConditionalLockBufferForCleanup"]
    B["lazy_scan_prune L1529: heap_page_prune, then freeze"]
    C["dead tuple's line pointer becomes LP_DEAD, lp_len 0"]
    D["append blkno+offnum to dead_items, L1905"]
    E{"max_items &minus; num_items &lt; 291 ?  L911"}
    A --> B --> C --> D --> E
    E -->|"no, keep scanning"| A
  end
  subgraph LV0["lazy_vacuum L2188 &mdash; the gate"]
    direction TB
    LV{"do_index_vacuuming ?"}
    DROP["num_items = 0 and return, L2195&minus;L2200<br/>LP_DEAD items stay on the heap forever"]
    BYP{"lpdead_item_pages &lt; 2% of rel_pages<br/>AND lpdead_items &lt; MAXDEADITEMS of 32MB ?  L2255"}
    BYPASS["bypass: do_index_vacuuming = false, L2271<br/>index CLEANUP still runs"]
    LV -->|"no"| DROP
    LV -->|"yes"| BYP
    BYP -->|"yes"| BYPASS
  end
  subgraph IDXP["Index phase &mdash; lazy_vacuum_all_indexes L2313"]
    direction TB
    PRE{"failsafe precheck, L2321"}
    IDX["for each index: vac_bulkdel_one_index, vacuum.c L2530"]
    IBD["index_bulk_delete &rarr; ambulkdelete &rarr; btvacuumscan L907<br/>FULL physical scan of every index page"]
    CB["vac_tid_reaped per index tuple: bound test then bsearch"]
    POST{"failsafe after each index ?"}
    PRE -->|"not triggered"| IDX --> IBD --> CB --> POST
  end
  subgraph P2P["Pass 2 &mdash; lazy_vacuum_heap_rel L2409"]
    direction TB
    P2["walk dead_items in TID order, one buffer per block"]
    P2A["ItemIdSetUnused for each listed offset, L2532"]
    P2B["PageTruncateLinePointerArray, L2539"]
    P2C["XLOG_HEAP2_VACUUM, 48 + 2N bytes, L2549"]
    P2D["re-test heap_page_is_all_visible, set VM bits, L2580"]
    P2 --> P2A --> P2B --> P2C --> P2D
  end
  RESET["dead_items&rarr;num_items = 0, L2301"]
  ABORT["return false: this VACUUM does no further<br/>index or heap vacuuming, and no truncation"]
  SCANEND["scan reaches rel_pages"]
  E -->|"yes, store nearly full"| LV
  SCANEND --> LV
  POST -->|"no"| P2
  POST -->|"yes"| ABORT
  PRE -->|"triggered"| ABORT
  BYP -->|"no"| PRE
  P2D --> RESET
  BYPASS --> RESET
  DROP --> RESET
  RESET -.->|"forced round: resume pass 1 at the same page"| A
```

### 1.6 The transition is visible on one page, three readings

`pg19_e1`: 400 rows of `(int, char(60))` = 89-byte tuples, 81 per page, 5 pages, a primary key. Every fourth row deleted, so 20 tombstones on page 0.

| Reading | `lp_flags` 1 (`LP_NORMAL`) | `lp_flags` 3 (`LP_DEAD`) | `lp_flags` 0 (`LP_UNUSED`) | VM all-visible | `VACUUM VERBOSE` says |
|---|---|---|---|---|---|
| after `DELETE`, before any VACUUM | 81 | 0 | 0 | f | — |
| after `VACUUM (INDEX_CLEANUP OFF)` | 61 | **20** (all with `lp_len = 0`) | 0 | f | `index scans: 0` / `index scan bypassed: 5 pages … have 100 dead item identifiers` |
| after plain `VACUUM` | 61 | 0 | **20** | t | `index scans: 1` / `index scan needed: 5 pages … had 100 dead item identifiers removed` |

Three details in that table repay a second look.

- **`lp_len = 0` on all 20 dead pointers.** The storage went away in pass 1. A tombstone is 4 bytes of line pointer and nothing else — which is why pass 1 already recovers nearly all of the space, and why `VACUUM`'s own `tuples: N removed` line is a pass-1 number.
- **The second VACUUM reported `tuples: 0 removed`.** It removed 100 dead item identifiers and reported zero tuples removed, because the tuples had already been pruned by the first VACUUM. `tuples: N removed` counts pruning; `had N dead item identifiers removed` counts pass 2. Reading the first as "VACUUM freed 0 rows" is a standard misreading of `VERBOSE` output.
- **The VM bit flipped only after pass 2.** `PD_ALL_VISIBLE` cannot be set while a tombstone is on the page, so a table vacuumed with `INDEX_CLEANUP OFF` keeps its pages out of the visibility map and therefore out of index-only scans — a cost that does not appear anywhere in that VACUUM's output.

### 1.7 The WAL stream proves the ordering

The three records, taken with `pg_walinspect` over one `VACUUM` of a one-page-deep working set, in LSN order (experiment E5, §Hands-On 3):

| LSN order | Resource manager / type | `main_data_length` | `record_length` at N=1 | at N=81 |
|---|---|---|---|---|
| 1 | `Heap2` / `PRUNE` (pass 1) | 9 (`SizeOfHeapPrune`) | 57 | 217 |
| 2 | `Btree` / `VACUUM` (index bulk delete) | 4 | 4,935 (with FPI) | 3,395 (with FPI) |
| 3 | `Heap2` / `VACUUM` (pass 2) | 2 (`SizeOfHeapVacuum`) | 50 | 210 |

Both heap records are exactly linear in the number of offsets, with the same 2 bytes per `OffsetNumber`:

```
PRUNE  record_length = 55 + 2N      (N = 1, 10, 50, 81  ->  57, 75, 155, 217)
VACUUM record_length = 48 + 2N      (N = 1, 10, 50, 81  ->  50, 68, 148, 210)
```

The 7-byte difference between them is `xl_heap_prune`'s larger main data (9 vs 2). **The entire second heap pass for a page costs 210 bytes when it frees 81 line pointers.** The expensive record in that stream is the *index* one, and it is expensive for the reason lesson 18 established: a full-page image, because that leaf page had not been imaged since the last checkpoint. 4,935 bytes to delete one index entry; 50 bytes to free the line pointer it pointed at.

---

## 2. The dead-TID store: one flat array, sized once

### 2.1 The structure

`VacDeadItems`, `include/commands/vacuum.h` L286–L293:

```c
typedef struct VacDeadItems
{
    int         max_items;      /* # slots allocated in array */
    int         num_items;      /* current # of entries */

    /* Sorted array of TIDs to delete from indexes */
    ItemPointerData items[FLEXIBLE_ARRAY_MEMBER];
} VacDeadItems;

#define MAXDEADITEMS(avail_mem) \
    (((avail_mem) - offsetof(VacDeadItems, items)) / sizeof(ItemPointerData))
```

Eight bytes of header, then six bytes per TID (`ItemPointerData` is a 4-byte `BlockIdData` plus a 2-byte `OffsetNumber`; it is **not** 8 — there is no padding inside it). `MAXDEADITEMS(avail)` is therefore `(avail - 8) / 6`, and the three numbers that matter follow immediately:

| `avail_mem` | `MAXDEADITEMS` | What it is |
|---|---|---|
| 1 MB (`maintenance_work_mem` minimum) | **174,761** | the smallest batch VACUUM will ever work with on an indexed table |
| 32 MB | 5,592,404 | the second precautionary test in the bypass check (L2256) |
| `MaxAllocSize` = 1,073,741,823 | **178,956,969** | the hard ceiling — one `palloc`, so one 1 GB chunk |
| 64 MB (this cluster's default) | 11,184,809 | enough for 11.1 M dead tuples in one round |

The array is **sorted by construction, not by sorting**. Pass 1 visits blocks in ascending physical order and `lazy_scan_prune` appends each page's offsets in ascending offset order (L1900–L1905: set the block number once, then loop over `deadoffsets[]`). No `qsort` is ever called on it. §2.4 is what that sortedness buys.

### 2.2 Sizing: three clamps and a floor

`dead_items_max_items`, `vacuumlazy.c` L3112–L3140. Walking it in order:

```c
int vac_work_mem = IsAutoVacuumWorkerProcess() &&
    autovacuum_work_mem != -1 ? autovacuum_work_mem : maintenance_work_mem;

if (vacrel->nindexes > 0)
{
    max_items = MAXDEADITEMS(vac_work_mem * 1024L);
    max_items = Min(max_items, INT_MAX);
    max_items = Min(max_items, MAXDEADITEMS(MaxAllocSize));

    /* curious coding here to ensure the multiplication can't overflow */
    if ((BlockNumber) (max_items / MaxHeapTuplesPerPage) > rel_pages)
        max_items = rel_pages * MaxHeapTuplesPerPage;

    /* stay sane if small maintenance_work_mem */
    max_items = Max(max_items, MaxHeapTuplesPerPage);
}
else
{
    /* One-pass case only stores a single heap page's TIDs at a time */
    max_items = MaxHeapTuplesPerPage;
}
```

Four things worth naming:

- **`MaxHeapTuplesPerPage` = 291** on this build: `(8192 − 24) / (MAXALIGN(23) + 4)` = `8168 / 28`. It is the unit of every clamp here, and it is a *theoretical* maximum — a page of 89-byte tuples holds 81, not 291.
- **The small-table clamp** (`rel_pages * 291`) is the interesting one, because it is what makes `max_items` a function of the *table*, not just of the GUC. A 100-page table gets 29,100 slots regardless of a 64 MB `maintenance_work_mem`: 174 KB instead of 64 MB. The TID store is sized for the worst conceivable case for *this* relation.
- **`rel_pages` is read once**, before the scan starts. A table that is extended while VACUUM runs does not get a larger store; its new pages are beyond `rel_pages` and are not scanned at all.
- **The no-index branch is radically different**: 291 slots, one page's worth. With no indexes there is nothing to batch for, so VACUUM runs the one-pass strategy — the pass-1 loop calls `lazy_vacuum_heap_page` inline at L1042 and zeroes `num_items` immediately afterwards at L1045 — the comment at L1034–L1036 calls this *"the one-pass equivalent of a call to lazy_vacuum()"*. `lazy_vacuum`, `lazy_vacuum_all_indexes` and `lazy_vacuum_heap_rel` are never called at all. **"VACUUM makes two passes over the heap" is false for a table with no indexes.**

```mermaid
flowchart LR
  subgraph IN["Inputs, fixed once per VACUUM"]
    direction TB
    MWM["vac_work_mem = autovacuum_work_mem in a worker<br/>when not &minus;1, else maintenance_work_mem"]
    RP["rel_pages, read before the scan starts"]
    NI["nindexes"]
  end
  subgraph CALC["dead_items_max_items, vacuumlazy.c L3112"]
    direction TB
    Z{"nindexes &gt; 0 ?"}
    ONE["max_items = MaxHeapTuplesPerPage = 291<br/>one-pass strategy: one page's TIDs at a time"]
    C1["max_items = vac_work_mem&times;1024 &minus; 8, divided by 6<br/>MAXDEADITEMS, vacuum.h L295"]
    C2["Min with INT_MAX"]
    C3["Min with MAXDEADITEMS of MaxAllocSize<br/>= 178,956,969 TIDs = the 1 GB ceiling"]
    C4{"max_items / 291 &gt; rel_pages ?"}
    C5["max_items = rel_pages &times; 291<br/>small-table clamp: never over-allocate"]
    C6["unchanged"]
    C7["Max with 291: stay sane at 1 MB"]
    Z -->|"no"| ONE
    Z -->|"yes"| C1 --> C2 --> C3 --> C4
    C4 -->|"yes"| C5
    C4 -->|"no"| C6
    C5 --> C7
    C6 --> C7
  end
  subgraph OUT["One flat allocation, L3151"]
    direction TB
    AL["palloc of 8 + 6 &times; max_items bytes<br/>vac_max_items_to_alloc_size, vacuum.c L2576"]
    LAY["int32 max_items &middot; int32 num_items &middot; ItemPointerData items[ ]<br/>6 bytes per TID: 4-byte block id + 2-byte offset"]
    OBS["pg_stat_progress_vacuum.max_dead_tuples<br/>reports max_items verbatim"]
    RND["rounds = ceil of ndead / max_items<br/>every extra round is one more FULL scan of every index"]
    AL --> LAY --> OBS --> RND
  end
  MWM --> Z
  NI --> Z
  RP --> C4
  C7 --> AL
  ONE --> AL
```

**`max_items` is directly observable** — `pg_stat_progress_vacuum.max_dead_tuples` is set from `dead_items->max_items` at `lazy_scan_heap` L843 and never changes afterwards. Both branches of the clamp, measured by sampling the view from a second session while a cost-delayed VACUUM ran (experiment E3):

| Table | `relpages` | `maintenance_work_mem` | predicted `max_items` | `max_dead_tuples` observed |
|---|---|---|---|---|
| `pg19_big` | 6,173 | 1 MB | `MAXDEADITEMS(1MB)` = 174,761 (`174761/291 = 600 < 6173`, clamp does not fire) | **174,761** |
| `pg19_small2` | 100 | 1 MB | `100 × 291` = 29,100 (`600 > 100`, clamp fires) | **29,100** |

### 2.3 The forced round

The store cannot be allowed to overflow, so pass 1 checks *before* processing each page whether a whole page's worth of worst-case TIDs would still fit (L908–L911):

```c
Assert(dead_items->max_items >= MaxHeapTuplesPerPage);
if (dead_items->max_items - dead_items->num_items < MaxHeapTuplesPerPage)
```

Note what is compared: not the number of tuples actually on the page, which is not known yet because the page has not been read. 291 slots of headroom are demanded unconditionally. On a table of 81-tuple pages that wastes up to 210 slots per round — 1.3 KB out of 1 MB, immaterial, and it is why the assertion above it (`max_items >= 291`) has to hold and why the `Max(max_items, 291)` floor exists.

When the check fires, three things happen before the page is read: the VM buffer pin is released (explicitly *not* for correctness — L915–L919 says so), `consider_bypass_optimization` is set false, and `lazy_vacuum` runs the full index-plus-pass-2 cycle. Then `FreeSpaceMapVacuumRange(rel, next_fsm_block_to_vacuum, blkno)` publishes the freed space up the FSM tree, and the scan resumes **at the same block it was about to read**.

So the round count is arithmetic:

```
rounds = ceil( total_dead_tuples / max_items )      (approximately; the 291-slot
                                                     headroom shaves each round)
```

Experiment E2 — one table, 500,000 rows of `(int, char(60))`, 6,173 pages, 1,374-page primary key, all rows deleted, `TRUNCATE OFF`, `PARALLEL 0`, vacuumed at four different `maintenance_work_mem` values:

| `maintenance_work_mem` | `MAXDEADITEMS` | predicted rounds | `index scans:` reported | `buffer usage` hits |
|---|---|---|---|---|
| 1 MB | 174,761 | ⌈500000/174761⌉ = **3** | **3** | 30,881 |
| 2 MB | 349,525 | ⌈500000/349525⌉ = **2** | **2** | 29,503 |
| 4 MB | 699,050 | **1** | **1** | 28,125 |
| 16 MB | 2,796,202 | **1** | **1** | 28,125 |

Three independent things fall out of that table:

1. **The prediction is exact at every point.** Nothing probabilistic here: `max_items` is deterministic, the dead tuple count is deterministic, the round count follows.
2. **The marginal cost of a round is 1,378 buffer accesses**, twice: 30,881 − 29,503 = 1,378 and 29,503 − 28,125 = 1,378. The index has 1,374 pages. **An extra round costs exactly one extra full physical scan of the index**, plus four — the metapage and a handful of `_bt_pendingfsm` touches. No part of the heap is re-read: pass 1 does not rewind, and pass 2's total page visits across all rounds is the same set of blocks either way.
3. **WAL volume is unchanged.** 1 MB: 22,627 records / 4,293,481 bytes. 4 MB: 22,625 records / 4,293,381 bytes. A difference of 2 records and 100 bytes across a 4.3 MB WAL stream. **Extra rounds are pure read amplification against the indexes, not write amplification** — each index leaf page still gets exactly one `_bt_delitems_vacuum` record, because a given index entry is deleted in whichever round its heap TID lands in, and only in that one.

That third point is the one worth carrying: the usual advice "raise `maintenance_work_mem` so VACUUM does fewer index passes" is advice about **reads**, and specifically about reads of the indexes. On a table whose indexes fit in `shared_buffers` — as here, 11 MB of index — the three-round VACUUM cost 9.8% more buffer accesses and 0.002% more WAL. On a table whose indexes do not fit, those 1,378 accesses per round per index become real I/O, and the factor is the number of indexes.

### 2.4 `vac_tid_reaped`: the callback that runs once per index tuple

Every index entry in every index gets handed to `vac_tid_reaped` (`vacuum.c` L2589), which answers "is this TID in the store?" The function is 25 lines and does two things (L2599–L2618):

```c
litem = itemptr_encode(&dead_items->items[0]);
ritem = itemptr_encode(&dead_items->items[dead_items->num_items - 1]);
item  = itemptr_encode(itemptr);

/* Doing a simple bound check before bsearch() is useful to avoid the
 * extra cost of bsearch(), especially if dead items on the heap are
 * concentrated in a certain range.  Since this function is called for
 * every index tuple, it pays to be really fast. */
if (item < litem || item > ritem)
    return false;

res = (ItemPointer) bsearch(itemptr, dead_items->items,
                            dead_items->num_items,
                            sizeof(ItemPointerData), vac_cmp_itemptr);
```

- `itemptr_encode` (declared in `catalog/index.h` L176–L186) packs a TID into an `int64` so the bound test is two integer comparisons rather than two `vac_cmp_itemptr` calls.
- The bound test is a **range** test, not a Bloom filter: it only helps when the dead TIDs occupy a sub-range of the heap. On a table where deletions are spread uniformly, `litem` is near block 0 and `ritem` near the last block, and effectively every index tuple pays for the `bsearch`.
- `vac_cmp_itemptr` (L2624) compares block first, then offset — the same order the array is built in, which is what makes the array sorted for free.
- The `bsearch` is a libc call through a function pointer, per index tuple, over an array of up to 174,761 (or 11 M) six-byte elements. `log2(500000) ≈ 19` cache-missing probes per index tuple is the cost model that PostgreSQL 17 was written to escape; see **Where This Breaks Down**.

---

## 3. Index bulk deletion, from the caller's side

### 3.1 Four frames, one dispatch

```
lazy_vacuum_all_indexes            vacuumlazy.c L2313   loops over vacrel->indrels
  lazy_vacuum_one_index            vacuumlazy.c L2705   fills in IndexVacuumInfo
    vac_bulkdel_one_index          vacuum.c     L2530   logs, returns derived stats
      index_bulk_delete            indexam.c    L741    RELATION_CHECKS; CHECK_REL_PROCEDURE(ambulkdelete)
        rd_indam->ambulkdelete     e.g. btbulkdelete, nbtree.c L789
```

`index_bulk_delete` is eleven lines and contains no logic beyond the two macro checks and the indirect call. That is the whole table-AM-to-index-AM contract for removal: *here is a callback that answers yes/no for a TID; delete every entry for which it answers yes; return a struct of counters.* The index AM is told nothing about transactions, snapshots, or why the TIDs are dead.

What the heap passes down, `IndexVacuumInfo` (`genam.h` L44–L54):

| Field | What `lazy_vacuum_one_index` sets it to | Why the index AM cares |
|---|---|---|
| `index`, `heaprel` | the index and its table | `heaprel` is needed for WAL/`RelationNeedsWAL` decisions |
| `analyze_only` | `false` | `true` only from `do_analyze_rel` |
| `report_progress` | `false` at **both** call sites (L2714, L2763) | an index AM that honours it drives `PROGRESS_SCAN_BLOCKS_*`; from VACUUM it never fires |
| `estimated_count` | `true` | tells the AM its returned `num_index_tuples` may be an estimate |
| `message_level` | `DEBUG2`, unconditionally, at **both** call sites (L2716, L2765) | "scanned index … to remove N row versions" and "index … now contains N row versions" are **DEBUG2 only** and never appear under `VERBOSE` |
| `num_heap_tuples` | `rel->rd_rel->reltuples` **read before the round** | the AM uses it for its own statistics |
| `strategy` | `vacrel->bstrategy`, the `BAS_VACUUM` ring | keeps the index scan from evicting the buffer pool |

And what comes back, `IndexBulkDeleteResult` (`genam.h` L75–L84) — seven fields, and the split between them is the thing to internalise:

```c
BlockNumber num_pages;              /* pages remaining in index */
bool        estimated_count;        /* num_index_tuples is an estimate */
double      num_index_tuples;       /* tuples remaining */
double      tuples_removed;         /* # removed during vacuum operation */
BlockNumber pages_newly_deleted;    /* # pages marked deleted by us  */
BlockNumber pages_deleted;          /* # pages marked deleted (could be by us) */
BlockNumber pages_free;             /* # pages available for reuse */
```

`btvacuumscan` (L907, L917–L935) resets `num_pages`, `num_index_tuples`, `pages_deleted` and `pages_free` at the top of **every** call, and deliberately does *not* reset `tuples_removed` and `pages_newly_deleted`, with the comment: *"since they track information about the VACUUM command, and so must last across each call to btvacuumscan()."* So in a three-round VACUUM, four of the seven fields describe the index as of the last round and two accumulate over the whole command. The same `istat` pointer is threaded through every round — `vacrel->indstats[idx]` is both input and output at L2340 — which is how that accumulation works without any extra state.

The `VERBOSE` line that reports this struct is **not** either `ereport` in `vacuum.c`; those are `DEBUG2`. It is assembled by `heap_vacuum_rel`'s final summary at `vacuumlazy.c` L733, straight out of `vacrel->indstats[]`:

```
index "pg19_e2d_pkey": pages: 1374 in total, 1370 newly deleted, 1370 currently deleted, 0 reusable
```

1,370 of 1,374 pages marked deleted when all 500,000 rows went away, and **0 reusable** — because recycle safety needs a later VACUUM (`nbtree/README`'s page-recycling rules, lessons 29–30).

### 3.2 What `btbulkdelete` has to do, and why it is a full scan

`btbulkdelete` (L789–L810) is also short: allocate `stats` if this is the first round, take a vacuum cycle ID, call `btvacuumscan`, release the cycle ID. All the work is in `btvacuumscan`, and its shape is forced by two requirements in `nbtree/README`.

**Requirement one — every leaf page, cleanup-locked, deletable entries or not.** From `nbtree/README` L166–L202:

> *Since only VACUUM can ever mark pointed-to items LP_UNUSED in the heap, and since this only ever happens _after_ btbulkdelete returns, having index scans hold on to the pin (used when reading from the leaf page) until _after_ they're done visiting the heap (for TIDs from pinned leaf page) prevents concurrent TID recycling.*

and then, decisively:

> *To ensure that VACUUM can't prematurely make TIDs recyclable in this scenario, we require btbulkdelete to obtain a cleanup lock on every leaf page in the index, even pages that don't contain any deletable tuples. Note that this requirement does not say that btbulkdelete must visit the pages in any particular order.*

Read that against §1.1. The reason pass 2 may not run until `btbulkdelete` has *returned* is not just "the entries must be gone"; it is that an index scan may be sitting on a pinned leaf page holding TIDs it has not yet visited in the heap. The cleanup lock on every leaf page is the barrier that drains those scans. **The two-pass heap structure and nbtree's whole-index cleanup-lock requirement are the same interlock seen from two sides.**

**Requirement two — correctness under concurrent page splits.** The scan is in physical block order (`scanblkno = BTREE_METAPAGE + 1` upward, L984, re-reading `RelationGetNumberOfBlocks` every iteration because the index can grow during the scan). A split can move tuples from an unvisited high page to an already-visited low page. The cycle ID solves it (`nbtree/README` L204–L231): each page records the cycle ID of the `btbulkdelete` that last split it, and at `nbtree.c` L1188–L1193 the scan backtracks when it sees

```c
if (vstate->cycleid != 0 &&
    opaque->btpo_cycleid == vstate->cycleid &&
    !(opaque->btpo_flags & BTP_SPLIT_END) &&
    !P_RIGHTMOST(opaque) &&
    opaque->btpo_next < scanblkno)
    backtrack_to = opaque->btpo_next;
```

a page split during *this* cycle whose right-link points backwards. The README notes the test is allowed false positives but never false negatives — *"It may be that some tuples are visited twice, but that has no worse effect than an inaccurate index tuple count"* — which is exactly why `estimated_count` is `true`.

The per-page deletable loop (L1200–L1270) calls the callback once per non-pivot tuple, splits posting-list tuples into delete-vs-update via `btreevacuumposting`, and then issues **one** `_bt_delitems_vacuum` per page (L1278) — the comment at L1272–L1274: *"We issue just one `_bt_delitems_vacuum()` call per page, so as to minimize WAL traffic."* That is the single `Btree/VACUUM` record seen in §1.7, and it is why the round count does not multiply WAL volume.

### 3.3 Bulk delete versus cleanup — two different `amvacuum` entry points

`lazy_cleanup_all_indexes` (L2658) runs **after** the last round, unconditionally if `do_index_cleanup`, and calls `index_vacuum_cleanup` → `amvacuumcleanup`. For nbtree (L819–L875) the branch is:

- **if `btbulkdelete` ran this command**, `btvacuumcleanup` does nothing but maintain `num_delpages` in the metapage. The statistics are already correct.
- **if it did not** — the bypass case, or `VACUUM (INDEX_CLEANUP OFF)` turning only bulk delete off — then `_bt_vacuum_needs_cleanup(info->index)` (L841) decides whether to run a `btvacuumscan` with a **NULL callback**: a full index scan that deletes no entries but recycles deleted pages and refreshes the tuple count.

So "index cleanup" and "index vacuuming" are separate switches, and the bypass optimisation turns off exactly one of them (§4.1). A VACUUM that bypasses index vacuuming can still pay for a full index scan in cleanup — just not one that deletes anything.

---

## 4. The four ways pass 2 does not happen, and the truncation that follows it

### 4.1 Bypass: strictly fewer than 2% of pages

`lazy_vacuum` L2222–L2257. Two conditions, both of which must hold:

```c
threshold = (double) vacrel->rel_pages * BYPASS_THRESHOLD_PAGES;   /* 0.02 */
bypass = (vacrel->lpdead_item_pages < threshold &&
          vacrel->lpdead_items < MAXDEADITEMS(32L * 1024L * 1024L));
```

The first is a count of *pages carrying at least one tombstone*, not of tombstones — the comment at L2240–L2246 says why: it is *"a proxy for the number of heap pages whose visibility map bits cannot be set on account of bypassing index and heap vacuuming."* The cost of bypassing is measured in VM coverage lost, not in bytes retained. The second (32 MB ≈ 5.59 M TIDs) exists so that repeated bypasses cannot leave a store so large that the eventual real VACUUM's `bsearch` working set falls out of CPU cache — L2247–L2250 states precisely that.

Measured, on an 81,000-row / 1,000-page table with one row deleted on each of exactly *k* pages (experiment E4; `threshold = 1000 × 0.02 = 20`):

| *k* | % of total | `index scans:` | `VERBOSE` line |
|---|---|---|---|
| **19** | 1.90% | **0** | `index scan bypassed: 19 pages from table (1.90% of total) have 19 dead item identifiers` |
| **20** | 2.00% | **1** | `index scan needed: 20 pages from table (2.00% of total) had 20 dead item identifiers removed` |

The comparison is strict `<`, so 2.00% exactly does *not* bypass. Note the tense in the two messages — `have` versus `had … removed`. That is the only textual signal in `VERBOSE` output that distinguishes "the tombstones are still there" from "the tombstones are gone", and it is worth knowing by eye.

Also note `consider_bypass_optimization` itself: set at L396/L409 from `params->index_cleanup == VACOPTVALUE_AUTO`, and cleared at L926 by the first forced round. `VACUUM (INDEX_CLEANUP ON)` therefore *disables* the bypass — it is not a no-op.

### 4.2 `INDEX_CLEANUP OFF`: the tombstones stay forever

`do_index_vacuuming` and `do_index_cleanup` are both set false at L403–L404, and `lazy_vacuum`'s first statement (L2195–L2200) returns after zeroing `num_items`. Nothing marks those line pointers `LP_UNUSED`, nothing sets the VM bit, and **no future VACUUM has any extra information** — the tombstones are re-collected from scratch by the next pass 1 and discharged then. The §1.6 table shows the cost: the page stays out of the visibility map until a VACUUM actually completes a round.

### 4.3 The failsafe: it can stop mid-round

Lesson 18 measured the failsafe from outside. From inside `lazy_vacuum_all_indexes` there are two checks, and the distinction matters:

- **Precheck** at L2321–L2326, *before* any index scan starts: `return false` and `lazy_vacuum_heap_rel` is never entered. The `WARNING` reports `after 0 index scans` (lesson 18's E8).
- **Per-index check** at L2331–L2336, inside the loop: a VACUUM can bulk-delete indexes 1 and 2 of three, then abandon. `allindexes = false`, pass 2 is skipped, and `num_index_scans` is **still incremented** (L2383, with the comment *"We deliberately include the case where we started a round of bulk deletes that we weren't able to finish"*).

The second case is the one to hold on to: the heap keeps tombstones whose index entries have *already* been deleted from some indexes. That is harmless — a missing index entry for an unreachable line pointer costs nothing — but it is one-directional: index entries may be deleted without the heap being updated, never the reverse.

Parallel VACUUM only gets the precheck and a single postcheck (L2354–L2368), because `parallel_vacuum_bulkdel_all_indexes` is opaque to the leader.

### 4.4 Truncation: the threshold is right, and the visibility map makes it meaningless

Truncation is a *third* pass, after pass 2, over the tail of the relation. `should_attempt_truncation` (L2817–L2832):

```c
if (!vacrel->do_rel_truncate || VacuumFailsafeActive || old_snapshot_threshold >= 0)
    return false;

possibly_freeable = vacrel->rel_pages - vacrel->nonempty_pages;
if (possibly_freeable > 0 &&
    (possibly_freeable >= REL_TRUNCATE_MINIMUM ||            /* 1000 */
     possibly_freeable >= vacrel->rel_pages / REL_TRUNCATE_FRACTION))   /* /16 */
    return true;
```

Experiment E6, a 160-page table (`160/16 = 10`) with exactly the last *k* pages emptied, vacuumed with `DISABLE_PAGE_SKIPPING ON` so that every page is scanned:

| *k* emptied tail pages | `possibly_freeable` | predicted | observed |
|---|---|---|---|
| 9 | 9 | 9 ≥ 10 false, 9 ≥ 1000 false → no truncation | `relpages` stayed **160** |
| 10 | 10 | 10 ≥ 10 true → truncate | `truncated 160 to 150 pages`, `relpages` **150** |

Exact. Now the same experiment **without** `DISABLE_PAGE_SKIPPING`:

```
### emptied tail pages = 9  (rel_pages 160, rel_pages/16 = 10)
INFO:  table "pg19_tr9": truncated 160 to 151 pages
pages: 9 removed, 151 remain, 9 scanned (5.62% of total)
```

It truncated anyway. The reason is in the skip path of the pass-1 loop, L870–L880:

```c
else
{
    /* Last page always scanned (may need to set nonempty_pages) */
    Assert(blkno < rel_pages - 1);

    if (skipping_current_range)
        continue;
    ...
}
```

That `continue` is the only exit, and `nonempty_pages` is assigned in exactly two places (L986 and L1026), both reached only for a page that was actually scanned. **`nonempty_pages` is "the last *scanned* nonempty page + 1", not "the last nonempty page + 1"**, despite the field comment at L196 saying the latter. In the run above, the 151 live pages were all-visible and skipped; the 9 pages that *were* scanned were empty; so `nonempty_pages` stayed at its initial 0 (L423), `possibly_freeable` came out as 160 − 0 = 160, and the heuristic waved it through.

What saves correctness is `count_nondeletable_pages` (L2969), which re-scans the tail backwards under `AccessExclusiveLock` and returns the real boundary — 151 here, hence `truncated 160 to 151`. So on any table where the visibility map is doing its job, the `REL_TRUNCATE_FRACTION` heuristic is not a filter at all, and VACUUM pays for an `AccessExclusiveLock` acquisition plus a backwards scan on essentially every run that found a trailing empty page. The lock is taken with `ConditionalLockRelation` at L2869 and released on a conflict (`VACUUM_TRUNCATE_LOCK_TIMEOUT` 5,000 ms at L88, retried every `VACUUM_TRUNCATE_LOCK_WAIT_INTERVAL` 50 ms), and `count_nondeletable_pages` itself re-checks `LockHasWaitersRelation` at L3015 and bails out — so the exposure is bounded, not absent.

---

## Hands-On

Everything below runs against the pre-installed cluster. Scripts must live somewhere the `postgres` user can read — `/var/tmp/pglab`, not a home or scratch directory:

```bash
pg_lsclusters                      # expect: 16  main  5432  down
pg_ctlcluster 16 main start        # as root; up in under two seconds
su postgres -c "psql -V"           # psql (PostgreSQL) 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)
mkdir -p /var/tmp/pglab && chmod 777 /var/tmp/pglab
su postgres -c "psql -c 'create extension if not exists pageinspect;
                         create extension if not exists pg_walinspect;
                         create extension if not exists pg_visibility;'"
```

No configuration change and no restart is needed for any of the four exercises — a deliberate difference from lesson 18.

### 1. Watch one page go `LP_NORMAL → LP_DEAD → LP_UNUSED`

```sql
drop table if exists pg19_e1;
create table pg19_e1 (id int primary key, pad char(60))
  with (autovacuum_enabled=off, fillfactor=100);
insert into pg19_e1 select g, 'x' from generate_series(1,400) g;

delete from pg19_e1 where id % 4 = 0;

-- reading A: nothing has happened yet
select count(*) filter (where lp_flags=1) as lp_normal,
       count(*) filter (where lp_flags=3) as lp_dead,
       count(*) filter (where lp_flags=0) as lp_unused,
       count(*) filter (where lp_flags=3 and lp_len=0) as dead_zero_len
from heap_page_items(get_raw_page('pg19_e1',0));

-- reading B: pass 1 only
vacuum (verbose, index_cleanup off) pg19_e1;
-- ... same query, plus:
select * from pg_visibility_map('pg19_e1',0);

-- reading C: both passes
vacuum (verbose) pg19_e1;
-- ... same query and VM read again
```

**What to look for.** (a) `lp_flags` goes `81 / 0 / 0` → `61 / 20 / 0` → `61 / 0 / 20`, and all 20 dead pointers have `lp_len = 0` at reading B: the storage is gone, only the 4-byte tombstone remains. (b) `pg_visibility_map` stays `f,f` at B and flips to `t,t` at C — a page with tombstones can never be all-visible. (c) In C's `VERBOSE`, `tuples: 0 removed` alongside `had 100 dead item identifiers removed`. If you read `tuples: N removed` as "rows VACUUM freed", this is the counter-example. (d) Compare the two bypass messages word for word: `have 100 dead item identifiers` at B versus `had 100 dead item identifiers removed` at C.

### 2. Make `max_items` visible, then force extra rounds

Both clamps, read live from a second session. Slow the VACUUM right down so there is time to sample it:

```sql
-- session 1 (background):
set maintenance_work_mem='1MB';
set vacuum_cost_delay=100; set vacuum_cost_limit=1;   -- ~100 ms per page
vacuum (parallel 0, truncate off) pg19_small2;        -- 100-page table, all rows deleted

-- session 2:
select relid::regclass, phase, heap_blks_total, max_dead_tuples, num_dead_tuples
from pg_stat_progress_vacuum;
```

**What to look for.** On a 100-page table: `max_dead_tuples = 29100` = `100 × 291`, *not* 174,761 — the small-table clamp. On a 6,173-page table with the same 1 MB: `174761` exactly = `(1048576 − 8) / 6`. Those two readings are the two branches of L3128–L3131.

Then the round count. One 500,000-row table (6,173 heap pages, 1,374 index pages), all rows deleted, vacuumed at four memory settings:

```bash
for m in 1MB 2MB 4MB 16MB; do
  su postgres -c "psql -X -c \"
    set maintenance_work_mem='$m';
    vacuum (verbose, parallel 0, truncate off) pg19_e2;\"" 2>&1 \
    | grep -E 'index scans:|buffer usage'
done
```

(Rebuild and re-delete the table between runs — a vacuumed table has no dead tuples left.)

**What to look for.** `index scans:` should be 3, 2, 1, 1 — compare against `ceil(500000 / ((m*1024*1024 − 8)/6))` computed by hand first; it is exact, not approximate. Then subtract consecutive `buffer usage` hits: **1,378 and 1,378**, against a 1,374-page index. That number is the whole cost of an extra round. Finally compare `WAL usage` across the four runs: it does not move. If you expected extra rounds to multiply WAL, this is where that intuition dies.

### 3. Measure the second pass's WAL record, and prove the three-phase order

`pg_walinspect` needs a flushed LSN range, so plant a dummy write and a `CHECKPOINT` after the statement you measured. Do a `CHECKPOINT` *before* the `DELETE` as well, so the heap page is already full-page-imaged by the delete and the prune and vacuum records come out FPI-free:

```sql
create table pg19_flush(i int);
create table pg19_wal (id int primary key, pad char(60))
  with (autovacuum_enabled=off, fillfactor=100);
insert into pg19_wal select g, 'x' from generate_series(1,243) g;
vacuum (analyze) pg19_wal;

checkpoint;
delete from pg19_wal where ctid in (select ('(0,'||o||')')::tid
                                    from generate_series(1,50) o);
select pg_current_wal_insert_lsn() as l0 \gset
vacuum (parallel 0, truncate off) pg19_wal;
insert into pg19_flush values (1); checkpoint;

select record_type, record_length, main_data_length, block_ref
from pg_get_wal_records_info(:'l0', pg_current_wal_insert_lsn())
where resource_manager in ('Heap2','Btree')
order by start_lsn;
```

**What to look for.** Three records in this LSN order: `Heap2/PRUNE`, then `Btree/VACUUM`, then `Heap2/VACUUM`. That order *is* the correctness argument of §1.1, written into the WAL stream. Then vary the offset count (1, 10, 50, 81) and fit the two heap records: `PRUNE = 55 + 2N`, `VACUUM = 48 + 2N`, with `main_data_length` pinned at 9 and 2. Note which record is expensive — the btree one, at 4,935 bytes for a single deleted entry, because of its full-page image.

### 4. Find the bypass cliff, and catch the truncation heuristic lying

```sql
-- 81,000 rows => exactly 1000 pages; threshold = 1000 * 0.02 = 20 pages
create table pg19_byp (id int primary key, pad char(60))
  with (autovacuum_enabled=off, fillfactor=100);
insert into pg19_byp select g, 'x' from generate_series(1,81000) g;
vacuum (analyze) pg19_byp;

-- put ONE dead tuple on each of the first k pages
delete from pg19_byp where ctid in (select ('('||b||',1)')::tid
                                    from generate_series(0, 19-1) b);   -- k = 19
vacuum (verbose, parallel 0, truncate off) pg19_byp;
```

**What to look for.** At `k = 19` (1.90%): `index scans: 0`, `index scan bypassed`. At `k = 20` (2.00%): `index scans: 1`, `index scan needed`. The comparison is strict `<`, so landing exactly on 2% does not bypass.

Then truncation, where the interesting result is the *disagreement* between two runs of the same experiment:

```sql
-- 12,960 rows => 160 pages; rel_pages/16 = 10
create table pg19_tr (id int primary key, pad char(60))
  with (autovacuum_enabled=off, fillfactor=100);
insert into pg19_tr select g, 'x' from generate_series(1,12960) g;
vacuum (analyze) pg19_tr;
delete from pg19_tr where (ctid::text::point)[0] >= 160-9;      -- empty the last 9 pages

vacuum (verbose, parallel 0) pg19_tr;                           -- run A
vacuum (verbose, parallel 0, disable_page_skipping on) pg19_tr; -- run B, on a fresh copy
```

**What to look for.** Run B (whole heap scanned) does **not** truncate: 9 < 160/16. Run A does — `truncated 160 to 151 pages` — and its `VERBOSE` tells you why: `9 scanned (5.62% of total)`. Only nine pages were scanned, so `nonempty_pages` never advanced past 0 and `possibly_freeable` was computed as 160. Repeat run B with the last 10 pages emptied and it truncates to 150. That pair is the cleanest demonstration that `should_attempt_truncation` is a heuristic over *scanned* pages, and that `count_nondeletable_pages` under `AccessExclusiveLock` is what actually gets the answer right.

---

## Where This Breaks Down

**1. The flat array is the design's own documented failure, and upstream replaced it.** The commit that removed it from PostgreSQL 17 ([pgsql-committers, `Use TidStore for dead tuple TIDs storage during lazy vacuum`](https://www.postgresql.org/message-id/E1rrSlH-0003wa-I6@gemulon.postgresql.org)) names three problems in exactly the terms of §2:

> *The array used a single allocation and so was limited to 1GB. The allocation was pessimistically sized according to table size. Lookup with binary search was slow because of poor CPU cache and branch prediction behavior.*

All three are visible in the PG16 code read above: `MAXDEADITEMS(MaxAllocSize)` = 178,956,969 is the 1 GB ceiling; `rel_pages * MaxHeapTuplesPerPage` is the pessimistic sizing (a 100-page table of 81-tuple pages gets 29,100 slots for at most 8,100 possible TIDs — 3.6× over-allocation, and the ratio grows with tuple width); and `vac_tid_reaped`'s `bsearch` is the cache-hostile lookup. The replacement is a radix tree, and the commit's own claim is that the change *"should make multiple rounds of heap scanning and index cleanup an extremely rare event"* and that memory use is *"often smaller by an order of magnitude or more, depending on the distribution of blocks and offsets"*. **So §2.3's round arithmetic — exact, predictable, and the basis for every "raise `maintenance_work_mem`" recommendation — stops being computable in 17**, which is why `max_dead_tuples` was renamed to `max_dead_tuple_bytes` in `pg_stat_progress_vacuum`. If you are reading this against a 17+ cluster, the shape of §1 and §3 is unchanged and all of §2 is history.

**2. The 2% bypass is a pages-with-tombstones heuristic and nothing adapts it.** `BYPASS_THRESHOLD_PAGES` is a compile-time `0.02` with no GUC. On a 10 TB table that is 26 GB of pages permitted to carry tombstones and stay out of the visibility map. The comment's justification is about avoiding discontinuities for HOT-mostly workloads, which is a real and good reason; it is not a reason for the constant being 2% rather than 0.2%.

**3. Everything about pass 2 is invisible.** There is no counter anywhere for pass-2 page visits, pass-2 WAL bytes, or tombstones discharged — only the `DEBUG2` line at L2477, which no production cluster has enabled. `VERBOSE`'s `index scan needed: N pages … had M dead item identifiers removed` is the closest thing, and it is a pass-1 count reported after pass 2 succeeded. You cannot answer "how much of my VACUUM time is the second heap pass" from any view.

**4. The one-pass/two-pass split is an all-or-nothing function of `nindexes > 0`.** Add one index to a table that had none and VACUUM's memory behaviour changes from 291 TIDs to potentially 11 M, and its heap access pattern from one pass to two. There is no intermediate strategy, and no way to ask for the one-pass behaviour on an indexed table other than `INDEX_CLEANUP OFF`, which does not set anything `LP_UNUSED` at all.

**5. Truncation takes an `AccessExclusiveLock` on a schedule nobody chose.** §4.4 showed the gating heuristic degenerating in the presence of an effective visibility map — which is the normal case. The backward scan and the lock acquisition are then attempted on essentially every VACUUM that found a trailing empty page. The timeouts bound the damage to 5 seconds of retrying, but a table with a hot tail and frequent autovacuum is paying for this repeatedly, and `TRUNCATE OFF` is a per-command option, not a per-table default (there is a `vacuum_truncate` reloption, but the heuristic is not what it controls).


**6. Not verified this run.** The parallel path (`vacuumparallel.c`, `parallel_vacuum_bulkdel_all_indexes`) was read only at its call sites, never exercised — every measurement above used `PARALLEL 0`. The `MAXDEADITEMS(MaxAllocSize)` clamp and the `INT_MAX` clamp were computed, not reached: doing so needs a table large enough that `maintenance_work_mem` above 1 GB would matter. And no non-nbtree index AM was exercised at all, so "the index AM contract" above is nbtree's instance of it, not a survey.

## Further Study

- [`src/backend/access/nbtree/README`, "Deleting index tuples during VACUUM" and "VACUUM's linear scan, concurrent page splits"](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/nbtree/README) — L166–L231. The cleanup-lock interlock and the cycle ID, in the project's own words. Read before lessons 28–30.
- [pgsql-committers: "Add TIDStore, to store sets of TIDs (ItemPointerData) efficiently"](https://www.postgresql.org/message-id/E1rn6wv-004rNm-9m@gemulon.postgresql.org) — the structure that replaced `VacDeadItems`.
- [Masahiko Sawada, "PostgreSQL meets ART — using adaptive radix tree to speed up vacuuming"](https://speakerdeck.com/masahiko/postgresql-meets-art-using-adaptive-radix-tree-to-speed-up-vacuuming) and [pganalyze, "Waiting for Postgres 17: Faster VACUUM with Adaptive Radix Trees"](https://pganalyze.com/blog/5mins-postgres-17-faster-vacuum-adaptive-radix-trees) — the measurements behind the change, from the author and from a third party.
- [Routine Vacuuming (PostgreSQL 16 docs, Chapter 25.1)](https://www.postgresql.org/docs/16/routine-vacuuming.html) — worth reading mainly to notice what it does *not* say: it never mentions `maintenance_work_mem` or the number of index passes. It points instead at [cost-based vacuum delay settings](https://www.postgresql.org/docs/16/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-VACUUM-COST), which is the knob operators actually reach for.

## Next Steps

1. **Lesson 20 — Serializable Snapshot Isolation** (`storage/lmgr/README-SSI`), the start of Part IV. Carry forward from here: the TID-recycling interlock, because SSI's predicate locks are held against *pages and tuples*, and what VACUUM is allowed to recycle interacts with `SIREAD` lock granularity promotion.
2. **Re-verify the Debian patch series at the Part V boundary (lesson 21).** Lesson 18 did the Part IV boundary; lesson 21 owns the next one. Extract the file list with `'^\+\+\+ '` and strip *any* single-letter prefix — one patch in the series uses `i/` and `w/` rather than `a/` and `b/`.
3. **Write the missing-counter contribution before lesson 21.** This lesson adds the eleventh instance and the strongest operational one yet: there is no counter for pass-2 page visits or pass-2 WAL bytes, so "how much of this VACUUM was the second heap pass" is unanswerable from `pg_stat_*`. See the TRACK.md note.
4. **Measure a parallel VACUUM** (`PARALLEL 2` on a table with two or more indexes) and check whether `max_dead_tuples` in the progress view still reports the leader's `max_items` when `dead_items` lives in DSM. One hour, and it closes §"Where This Breaks Down" item 7.
5. **Lesson 24 (checkpoints)** inherits the sharpened FPI question: §1.7 showed a 4,935-byte btree record and a 50-byte heap record for the same page's worth of work, the difference being entirely the checkpoint position. "What fraction of a busy cluster's FPI volume is VACUUM's index bulk deletion" is now well-posed.

## Sources

Every file below was read **locally** from Ubuntu source package `postgresql-16` version `16.15-0ubuntu0.24.04.1` (`apt-get source postgresql-16`, the same build the pre-installed cluster runs), and each was **byte-verified equal to upstream** `REL_16_15` = `7d3e000c5961a544302072058a1184e9a588837b` by computing `sha1("blob <len>\0" + bytes)` locally and comparing against the blob SHA read out of a GitHub directory listing this run. The Debian series is still 14 patches and touches **none** of these files (it touches `bufmgr.c`, `postgres.c`, `guc_tables.c`, `extension.c`, `llvmjit.c`, `procsignal.c`, `pgstat_database.c`, `dfmgr.c` and twelve non-backend files).

| File | blob | lines | ranges read this run | permalink |
|---|---|---|---|---|
| `src/backend/access/heap/vacuumlazy.c` | `9fa88960` | 3,473 | 1–120, 823–990, 1035–1050, 1855–1915, 2150–2620, 2817–2975, 3100–3215 | [link](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/heap/vacuumlazy.c) |
| `src/backend/commands/vacuum.c` | `3185062b` | 2,649 | 2520–2649 | [link](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/commands/vacuum.c) |
| `src/include/commands/vacuum.h` | `39fbd5f1` | 386 | 270–300 | [link](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/include/commands/vacuum.h) |
| `src/backend/access/nbtree/nbtree.c` | `6c5b5c69` | 1,428 | 770–1000, 1180–1280 | [link](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/nbtree/nbtree.c) |
| `src/backend/access/nbtree/README` | `52e646c7` | 1,083 | 166–232 | [link](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/nbtree/README) |
| `src/backend/access/index/indexam.c` | `715e91e2` | 1,032 | 731–775 | [link](https://github.com/postgres/postgres/blob/7d3e000c5961a544302072058a1184e9a588837b/src/backend/access/index/indexam.c) |
| `src/include/access/genam.h` | `7188d428` | 243 | 44–84 | blob-verified from the `src/include/access` listing; that listing was fetched with `name`+`sha` only, so no permalink was seen this run |
| `src/include/access/heapam_xlog.h` | `db65621c` | 420 | 253–270 | as above |
| `src/include/access/htup_details.h` | `e01f4f35` | 811 | 575–580 | as above |
| `src/include/catalog/index.h` | — | — | 176–186 (`itemptr_encode`) | read locally, **not** blob-verified this run — `src/include/catalog` was not listed |

Non-source material: the links in **Further Study** above were all seen this run (one WebFetch of the TidStore commit page and the PostgreSQL 16 `routine-vacuuming` chapter, plus a WebSearch that returned the rest). No URL in this document was written from memory.

## Takeaways

- **The second heap pass exists for one reason and it is not space.** A line pointer may not become `LP_UNUSED` while any index entry still points at it, because that slot will be reused by the next `INSERT` and the stale entry would then resolve to a different row. Pass 1 makes tombstones, the index phase removes the pointers, pass 2 retires the tombstones. The WAL stream shows the three in that order every time.
- **Pass 1 already recovers nearly all the space.** A tombstone is 4 bytes; the tuple's storage went away during pruning. That is why `VACUUM VERBOSE`'s `tuples: N removed` is a pass-1 number and can read `0` on a VACUUM that discharges a hundred thousand tombstones.
- **`max_items` is a function of the table, not just of the GUC.** `MAXDEADITEMS(maintenance_work_mem)` is clamped by `rel_pages × 291`, so a small table allocates a small store however generous the setting; `pg_stat_progress_vacuum.max_dead_tuples` reports the result verbatim.
- **Extra rounds are read amplification against the indexes, exactly one full physical index scan each.** Measured: 1,378 buffer accesses per extra round against a 1,374-page index, three times in a row, with WAL volume flat to within 100 bytes out of 4.3 MB. The round count is `ceil(ndead / max_items)` and the prediction was exact at every one of four memory settings.
- **nbtree's "cleanup lock on every leaf page, deletable entries or not" and the heap's two-pass structure are the same interlock.** `btbulkdelete` must drain index scans that hold a leaf pin and have not yet visited the heap; that is why pass 2 may not start until `btbulkdelete` has returned, not merely until the entries are gone.
- **There are four ways pass 2 does not happen**, and they are not interchangeable: the 2% bypass (strict `<`, measured at 19 vs 20 pages of 1,000), `INDEX_CLEANUP OFF` (tombstones stay forever and the page stays out of the visibility map), the failsafe precheck (no index scan at all), and the failsafe mid-round (some indexes bulk-deleted, heap untouched).
- **`should_attempt_truncation` computes its heuristic from scanned pages, and the visibility map makes that number wrong.** `nonempty_pages` only advances for pages the scan actually read, so when the live part of the table is skipped as all-visible, `possibly_freeable` is overstated and the `rel_pages/16` filter passes everything. Correctness comes from the backwards re-scan under `AccessExclusiveLock`, not from the heuristic.
- **The whole of §2 is a PostgreSQL 16 fact.** Upstream replaced the flat array with a radix tree in 17 for the three reasons the array's own code makes visible, and renamed the progress column to bytes because the TID count stopped predicting memory. The pass structure of §1 and the AM contract of §3 carry forward unchanged.
