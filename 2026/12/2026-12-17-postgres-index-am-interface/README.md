<!--
entry-meta
date: 2026-12-17
type: lesson
track: PostgreSQL
lesson: 30
category: Database Internals
title: The index AM interface: amgettuple, amgetbitmap, and the bitmap heap scan
slug: postgres-index-am-interface
-->

# The index AM interface: `amgettuple`, `amgetbitmap`, and the bitmap heap scan

**2026-12-17 · PostgreSQL Track · Lesson 30 of 35**

## Where This Fits

- **Lesson 28** established nbtree's page shape and the descent that reads it: `BTPageOpaqueData`, the high key as item 1, `_bt_search`/`_bt_moveright`, and the right-link a parked scan remembers. **Lesson 29** took the write side — `_bt_findsplitloc`'s scored candidate list, deduplication's posting lists (**222 TIDs max for an `int4` key, 1,278 TIDs on one leaf page**), and the half-dead/unlink page-deletion dance. See [lesson 28](../2026-12-15-postgres-nbtree-high-key-right-links/README.md) and [lesson 29](../2026-12-16-postgres-nbtree-splits-dedup-page-deletion/README.md).
- **This lesson** leaves nbtree's interior and reads the *boundary*: `IndexAmRoutine`, the two mutually-exclusive scan entry points `amgettuple` and `amgetbitmap`, the `TIDBitmap` that only the second one can fill, and the one feedback channel — `kill_prior_tuple` — that only the first one has. Lesson 29 handed over fully-characterised posting lists; this lesson shows what each entry point *does* with them, and proves the two are not interchangeable.
- **It sets up lesson 31** (the planner), which has to put a *cost* on the choice measured here, and lesson 32 (the executor), which owns the `PlanState` machinery these two paths hang off. Everything below stops at the AM boundary: the executor nodes appear only where they call into `indexam.c` or read a `TBMIterateResult`.

**Dropped in writing, as lesson 29 required.** Open item (2) — pricing `_bt_afternewitemoff` on the arm where its bet is *right* — is an insertion-path question and has no home in a lesson about scanning. **Abandoned, not deferred.** Open item (3) (`4bd8a961`'s actual failure) stays with lesson 34 as recorded.

---

## 1. `IndexAmRoutine`: what an access method promises

Everything an index AM is, to the rest of the server, is one struct of 19 booleans, 5 scalars and 22 function pointers, built by the AM's handler function and cached on the relcache entry as `rd_indam`.

`amapi.h` L210-289 is the whole contract. The part that matters today is which pointers are allowed to be `NULL`:

| slot | nullable | nbtree (`bthandler`, `nbtree.c` L100-140) |
|---|---|---|
| `ambuild`, `aminsert`, `ambulkdelete`, `amvacuumcleanup` | no | always set |
| `amgettuple` **L279** | **yes** | `btgettuple` (L214) |
| `amgetbitmap` **L280** | **yes** | `btgetbitmap` (L288) |
| `amcanreturn` L270 | yes | `btcanreturn` — so index-only scans work |
| `ammarkpos` / `amrestrpos` L282-283 | yes | `btmarkpos` / `btrestrpos` |
| `amestimateparallelscan` + 2 L286-288 | yes | set; `amcanparallel = true` L114 |

**An AM must supply at least one of `amgettuple` and `amgetbitmap`, and may supply both.** That single sentence is the lesson. btree supplies both, which is why the same `pg30_t_g` index can be driven two structurally different ways; GIN supplies only `amgetbitmap`, which is why a GIN index can never produce an ordered `Index Scan`. The property API reports this per index rather than per AM:

```
 clusterable | has_amgettuple | has_amgetbitmap | backward
-------------+----------------+-----------------+----------
 t           | t              | t               | t
```

and across the six built-in index AMs the fixed properties fall out as:

| amname | handler | can_order | can_unique | can_multi_col | can_exclude | can_include |
|---|---|:-:|:-:|:-:|:-:|:-:|
| brin | `brinhandler` | f | f | t | f | f |
| **btree** | `bthandler` | **t** | **t** | t | t | t |
| gin | `ginhandler` | f | f | t | f | f |
| gist | `gisthandler` | f | f | t | t | t |
| hash | `hashhandler` | f | f | f | t | f |
| spgist | `spghandler` | f | f | f | t | t |

btree is the only AM with `can_order` — the only one whose `amgettuple` returns TIDs in a *useful* order rather than merely some order. That is the asymmetry the rest of this lesson prices.

---

## 2. The boundary itself: `indexam.c`

Four functions in `src/backend/access/index/indexam.c` are the entire executor-facing surface of an index scan. They are small, and reading them in order is the cheapest way to understand why the two paths behave differently.

**`index_getnext_tid` L567** — one TID per call, nothing else:

```c
found = scan->indexRelation->rd_indam->amgettuple(scan, direction);

/* Reset kill flag immediately for safety */
scan->kill_prior_tuple = false;          /* L586 */
scan->xs_heap_continue = false;
...
pgstat_count_index_tuples(scan->indexRelation, 1);
return &scan->xs_heaptid;
```

**`index_fetch_heap` L625** — the heap visit, and the only place the feedback flag is ever *set*:

```c
found = table_index_fetch_tuple(scan->xs_heapfetch, &scan->xs_heaptid, ...,
                                &scan->xs_heap_continue, &all_dead);
...
if (!scan->xactStartedInRecovery)
    scan->kill_prior_tuple = all_dead;   /* L645 */
```

**`index_getnext_slot` L666** — the loop that makes the pair usable, and nothing more:

```c
for (;;)
{
    if (!scan->xs_heap_continue)
    {
        tid = index_getnext_tid(scan, direction);
        if (tid == NULL) break;
    }
    if (index_fetch_heap(scan, slot))
        return true;
}
```

**`index_getbitmap` L711** — one call, the whole scan, and the flag nailed shut:

```c
/* just make sure this is false... */
scan->kill_prior_tuple = false;          /* L719 */
ntids = scan->indexRelation->rd_indam->amgetbitmap(scan, bitmap);
pgstat_count_index_tuples(scan->indexRelation, ntids);
return ntids;
```

Three structural facts follow directly, and none of them is about cost:

1. **`amgettuple` is re-entrant and `amgetbitmap` is not.** `index_getnext_tid` returns a pointer into `scan->xs_heaptid` and leaves `so->currPos` holding a *pinned buffer*; `index_getbitmap` returns an `int64` count and the scan is over. This is why the `Bitmap Index Scan` node reports `actual rows=2000` with no meaningful `loops` semantics: that number is literally one function's return value.
2. **`kill_prior_tuple` is written in exactly one place and read in exactly one place.** Set at `index_fetch_heap` L645, consumed at `btgettuple` L~240 (`if (scan->kill_prior_tuple) so->killedItems[so->numKilled++] = so->currPos.itemIndex;`). `index_getbitmap` does not merely fail to set it — **L719 forces it false before dispatching.** There is no bitmap path that could ever deliver a hint.
3. **The snapshot interlock differs.** `index_getbitmap`'s own comment says the bitmap "is only safe to use with MVCC-based snapshots: the heap item slot could have been replaced by a newer tuple by the time we get to it", which is why `btgettuple` sets `scan->xs_recheck = false` ("btree indexes are never lossy") while a bitmap heap scan rechecks whenever the *bitmap* is lossy — a different lossiness, from a different layer.

```mermaid
flowchart TD
  subgraph EXEC["executor node"]
    direction TB
    ISN["IndexNext&nbsp;&mdash;&nbsp;nodeIndexscan.c"]
    BIS["MultiExecBitmapIndexScan&nbsp;&mdash;&nbsp;nodeBitmapIndexscan.c"]
    BHN["BitmapHeapNext&nbsp;&mdash;&nbsp;nodeBitmapHeapscan.c"]
  end
  subgraph AMLAYER["access/index/indexam.c &mdash; the AM boundary"]
    direction TB
    GNS["index_getnext_slot L666<br/>for(;;) loop"]
    GNT["index_getnext_tid L567<br/>one TID per call"]
    IFH["index_fetch_heap L625<br/>sets kill_prior_tuple = all_dead L645"]
    GBM["index_getbitmap L711<br/>kill_prior_tuple = false L719<br/>ONE call, returns int64 ntids"]
  end
  subgraph AM["nbtree &mdash; IndexAmRoutine slots"]
    direction TB
    GT["btgettuple L214<br/>reads so-&gt;killedItems, then _bt_next"]
    GB["btgetbitmap L288<br/>drains currPos.items, tbm_add_tuples(...,1,false)"]
    RP["_bt_readpage nbtsearch.c L1544<br/>fills currPos.items[1358]"]
    KI["_bt_killitems nbtutils.c L1740<br/>ItemIdMarkDead L1892 + MarkBufferDirtyHint L1910"]
  end
  TBM[("TIDBitmap&nbsp;&mdash;&nbsp;tidbitmap.c<br/>48-byte PagetableEntry per heap page")]
  HEAP["heapam_scan_bitmap_next_block L2119<br/>ntuples &ge; 0 ? offsets[] : whole page"]

  ISN --> GNS --> GNT --> GT
  GNS --> IFH
  IFH -. "kill_prior_tuple" .-> GT
  GT --> RP
  GT -. "on _bt_steppage L1906" .-> KI
  BIS --> GBM --> GB --> RP
  GB ==> TBM
  TBM ==> BHN
  BHN --> HEAP
  KI -. "LP_DEAD read back by<br/>ignore_killed_tuples L1623" .-> RP
```

### 2.1 Both paths read the same flattened array

`btgetbitmap` (L288) does **not** have a bulk path into the leaf. It calls `_bt_first`, then spins:

```c
if (++so->currPos.itemIndex > so->currPos.lastItem)
{
    if (!_bt_next(scan, ForwardScanDirection))  break;
}
heapTid = &so->currPos.items[so->currPos.itemIndex].heapTid;
tbm_add_tuples(tbm, heapTid, 1, false);
ntids++;
```

`ntids=1`, one TID at a time, `recheck=false`. The *only* difference from `_bt_next`'s own fast path (`nbtsearch.c` L1498-1500) is that the loop lives inside the AM instead of outside it. Both entry points therefore sit on top of the identical `_bt_readpage` → `so->currPos.items[]` machinery, and **the index-side buffer count is identical between them** — measured below, 11 buffers against 11, and 3 against 3.

That array is where lesson 29's posting lists get undone. `_bt_readpage`'s forward branch (L1637-1660):

```c
if (!BTreeTupleIsPosting(itup))
{   _bt_saveitem(so, itemIndex, offnum, itup); itemIndex++;  }
else
{
    tupleOffset = _bt_setuppostingitems(so, itemIndex, offnum,
                                        BTreeTupleGetPostingN(itup, 0), itup);
    itemIndex++;
    for (int i = 1; i < BTreeTupleGetNPosting(itup); i++)
    {   _bt_savepostingitem(so, itemIndex, offnum,
                            BTreeTupleGetPostingN(itup, i), tupleOffset);
        itemIndex++;  }
}
```

One index tuple becomes `nposting` slots, each carrying the same `indexOffset` and (for index-only scans) the same `tupleOffset` into the base-tuple workspace — which is exactly why `_bt_setuppostingitems` truncates the posting list off the saved copy (`base->t_info &= ~INDEX_SIZE_MASK;`) and every TID from one posting list returns the same key.

The workspace is fixed-size and the bound is arithmetic, not a guess (`nbtree.h` L185, L990):

```
MaxTIDsPerBTreePage = (BLCKSZ - SizeOfPageHeaderData - sizeof(BTPageOpaqueData)) / sizeof(ItemPointerData)
                    = (8192 - 24 - 16) / 6 = 1358
sizeof(BTScanPosItem) = heapTid 6 + indexOffset 2 + tupleOffset 2 = 10 bytes
items[]  = 1358 x 10 = 13,580 bytes per scan
killedItems = palloc(1358 x sizeof(int)) = 5,432 bytes, allocated lazily on first kill
```

**Lesson 29's measured worst case — 1,278 heap TIDs on one leaf — fits under 1,358 with 80 slots to spare**, which is the same inequality the comment at L179-183 claims without numbers.

```mermaid
flowchart TD
  LEAF["one nbtree leaf page, 8192 B"]
  subgraph ITEMS["three index tuples as stored"]
    direction TB
    T1["offnum 2 : plain tuple<br/>BTreeTupleIsPosting = false<br/>t_tid = one heap TID"]
    T2["offnum 3 : POSTING LIST<br/>BTreeTupleGetNPosting = 132<br/>key stored ONCE + 132 &times; 6 B TIDs"]
    T3["offnum 4 : POSTING LIST<br/>BTreeTupleGetNPosting = 113"]
  end
  subgraph WS["so-&gt;currPos.items[MaxTIDsPerBTreePage] &mdash; nbtree.h L990"]
    direction TB
    W0["BTScanPosItem = heapTid 6 B + indexOffset 2 B + tupleOffset 2 B = 10 B"]
    W1["bound: (8192 - 24 - 16) / 6 = 1358 slots = 13,580 B per scan"]
    W0 --> W1
  end
  LEAF --> ITEMS
  T1 -- "_bt_saveitem L1800<br/>1 slot" --> WS
  T2 -- "_bt_setuppostingitems L1830 (TID 0)<br/>+ 131 &times; _bt_savepostingitem L1868" --> WS
  T3 -- "1 + 112 slots" --> WS
  WS --> OUT1["btgettuple: itemIndex++ per call<br/>246 calls for these three tuples"]
  WS --> OUT2["btgetbitmap: one call drains<br/>firstItem..lastItem into tbm_add_tuples"]
  OUT1 --> K{{"both read the SAME flattened array:<br/>the index-side buffer count is identical"}}
  OUT2 --> K
```

---

## 3. What the choice actually costs

Fixture: `pg30_t(id int, g int, pad text)`, 1,000,000 rows, `g = i % 2000`, `btree(g)`. **10,310 heap blocks, 896 index blocks, 96.99 rows per heap block, correlation −0.00033** (so the index order is unrelated to the heap order). Tree: `btm_level = 2`, `btm_root = btm_fastroot = 225`.

### Arm A — 500 rows, each on its own heap page

`g = 7` matches 500 rows at a stride of 2,000 rows ≈ 20.6 heap blocks, so no heap page holds two matches.

| path | total buffers | heap | index |
|---|---:|---:|---:|
| `Index Scan` (`amgettuple`) | 503 | 500 | 3 |
| `Bitmap Heap Scan` (`amgetbitmap`) | 503 | 500 (`exact=500`) | 3 |
| `Index Only Scan` (`amgettuple` + `amcanreturn`) | 4 | 0 (`Heap Fetches: 0`) | 4 |

**Identical, to the buffer.** This is worth stating plainly because the folk model says bitmap scans are cheaper: when the matched set has one tuple per page, the bitmap buys *nothing* — `tbm_begin_iterate`'s sort is sorting 500 singletons, and the index scan was never going to revisit a page. The index-only scan is the real outlier at 4 buffers, and it is an `amgettuple` scan.

### Arm B — 10,000 rows, 16.7 per heap page

`g < 20` matches 10,000 rows. Independently counted from `ctid`, they live on **598 distinct heap blocks** — 16.72 matches per block, because the 20 consecutive `g` values occupy one 97-row page and the next run is 2,000 rows away.

| path | total | heap | index | heap accesses per returned row |
|---|---:|---:|---:|---:|
| `Index Scan` | **10,011** | 10,000 | 11 | **1.000** |
| `Bitmap Heap Scan` | **609** | 598 (`exact=598`) | 11 | **0.060** |

Three exact identities:

- **Index-scan heap buffer accesses = 10,000 = rows returned, exactly.** One `table_index_fetch_tuple` per TID, no deduplication, no memory of the page it just released. `ReleaseAndReadBuffer` finds it in `shared_buffers` (9,951 of 10,011 were hits) but a pin/unpin cycle is still charged.
- **Bitmap heap buffer accesses = 598 = distinct blocks, exactly**, independently confirmed by `count(distinct ...ctid...)`.
- **Index-side cost is 11 buffers either way** — the proof from §2.1 that both entry points walk the same leaves through the same `_bt_readpage`.

**16.4× on total buffers, and the entire difference is heap revisits.** The planner's job in lesson 31 is to predict 598 from `correlation` and `n_distinct` without running the scan; the AM's job is only to offer the two shapes.

---

## 4. The `TIDBitmap`, and the exact kilobyte where it degrades

`tbm_add_tuples` (L376) is the AM's only way to write to the bitmap, and the structure it writes into is bounded by `work_mem` through one division.

```c
/* tbm_calculate_entries, tidbitmap.c L1545 */
nbuckets = maxbytes / (sizeof(PagetableEntry) + sizeof(Pointer) + sizeof(Pointer));
```

Every term is computable on this machine (`BLCKSZ = 8192`, LP64, `BITS_PER_BITMAPWORD = 64`), and I compiled the struct standalone rather than trusting the arithmetic:

```
MaxHeapTuplesPerPage  = (8192 - 24) / (MAXALIGN(23) + 4) = 8168 / 28 = 291
MAX_TUPLES_PER_PAGE   = 291                  (L56)
PAGES_PER_CHUNK       = 8192 / 32 = 256      (L73)
WORDS_PER_PAGE        = (291 - 1) / 64 + 1 = 5   (L81)
WORDS_PER_CHUNK       = (256 - 1) / 64 + 1 = 4   (L83)
sizeof(PagetableEntry) = 4 + 1 + 1 + 1 + 1pad + 5*8 = 48
per-entry budget       = 48 + 8 + 8 = 64 bytes exactly
maxentries             = work_mem_bytes / 64
```

**`maxentries = work_mem_bytes / 64`, with no slack and no rounding term.** The same 40-byte `words[]` array is read two ways depending on `ischunk`, which is why `PAGES_PER_CHUNK` was chosen near `MAX_TUPLES_PER_PAGE`:

```mermaid
flowchart LR
  subgraph BUDGET["tbm_calculate_entries L1545"]
    direction TB
    B1["maxentries = work_mem_bytes /<br/>(sizeof(PagetableEntry) + 2 &times; sizeof(Pointer))"]
    B2["= work_mem_bytes / (48 + 8 + 8)<br/>= work_mem_bytes / 64"]
    B1 --> B2
  end
  subgraph ENTRY["PagetableEntry &mdash; 48 bytes, tidbitmap.c L99"]
    direction TB
    E0["blockno : BlockNumber&nbsp;&mdash;&nbsp;4 B"]
    E1["status : char&nbsp;&mdash;&nbsp;1 B"]
    E2["ischunk : bool&nbsp;&mdash;&nbsp;1 B"]
    E3["recheck : bool&nbsp;&mdash;&nbsp;1 B"]
    E4["(1 B pad to 8-byte bitmapword alignment)"]
    E5["words[Max(WORDS_PER_PAGE 5, WORDS_PER_CHUNK 4)]<br/>= 5 &times; 8 B = 40 B"]
    E0 --> E1 --> E2 --> E3 --> E4 --> E5
  end
  subgraph MEANING["the same 40 bytes, two readings"]
    direction TB
    M1["ischunk = false &rarr; EXACT<br/>bit k = heap offset k+1<br/>291 bits used of 320 (MAX_TUPLES_PER_PAGE L56)"]
    M2["ischunk = true &rarr; LOSSY CHUNK<br/>bit k = heap page blockno+k<br/>256 bits used (PAGES_PER_CHUNK = BLCKSZ/32 L73)"]
  end
  B2 ==> ENTRY
  E5 ==> M1
  E5 ==> M2
  M1 -. "tbm_lossify L1354 when nentries &gt; maxentries;<br/>target nentries &le; maxentries/2" .-> M2
  M1 --> R1["tbmres-&gt;ntuples &ge; 0<br/>exact_pages++ L211<br/>no recheck"]
  M2 --> R2["tbmres-&gt;ntuples = -1<br/>lossy_pages++ L213<br/>recheck EVERY tuple on the page L318"]
```

### Arm C — predicting the threshold before measuring it

A full-table bitmap on `pg30_t` enters **10,310** pages. Lossification fires when `nentries > maxentries` (L426), so the boundary is:

> **Prediction, written before the measurement: exact storage survives iff `work_mem_bytes / 64 >= 10310`, i.e. `work_mem >= 659,840 bytes = 644.375 kB`. So 645 kB is exact and 644 kB is lossy.**

| `work_mem` | `maxentries` | predicted | `Heap Blocks` measured |
|---|---:|---|---|
| 646 kB | 10,336 | exact | `exact=10310` |
| **645 kB** | **10,320** | **exact** | **`exact=10310`** |
| **644 kB** | **10,304** | **FIRST LOSSY** | **`exact=5116 lossy=5194`** |
| 643 kB | 10,288 | lossy | `exact=5124 lossy=5186` |

**The boundary landed on the predicted kilobyte.** Two further closures: `exact + lossy = 10,310` exactly in both lossy rows — every heap page is accounted for once — and the collapse is not gradual. `tbm_lossify`'s comment (L1364-1366) says it "shoot[s] for maxentries/2" rather than lossifying one page, and at 644 kB `maxentries/2 = 5152` against `exact_pages = 5116`, leaving 36 entries for chunk headers. **That reading is consistent rather than proven** — `nchunks` is not exposed by any view, and the 643 kB row (5,124 exact, 5,186 lossy) cannot be reconciled with 20 chunks at 256 pages each, so at least one further `tbm_lossify` pass and possibly the `maxentries` doubling escape at L1415-1416 ran. **I did not verify the chunk count and am not claiming it.**

### Arm D — what lossiness actually costs

Fixture `pg30_r`: same shape, `g` random. `g < 200` matches **99,825 rows** spread over **all 10,310 blocks** — 9.68 matches per block out of 96.99 rows per block.

| `work_mem` | `Heap Blocks` | buffers | `Rows Removed by Index Recheck` |
|---|---|---:|---:|
| 256 MB | `exact=10310` | **10,400** | 0 |
| 64 kB (`maxentries = 1024`) | `exact=485 lossy=9825` | **10,400** | **856,725** |

**Lossification costs exactly zero extra buffers.** Both runs touch 10,310 heap + 90 index pages; `exact + lossy = 485 + 9825 = 10,310` again. The entire cost is CPU on the executor side of the boundary:

- **956,550 tuples examined** (99,825 returned + 856,725 discarded) against 1,000,000 in the table — **95.66% of every row in the relation, visited one line pointer at a time.**
- **8.58 rows discarded per row returned.**
- The discards happen at `nodeBitmapHeapscan.c` L318-325 — `if (tbmres->recheck) { if (!ExecQualAndReset(node->bitmapqualorig, econtext)) { InstrCountFiltered2(node, 1); ... } }` — and the reason there is a whole page to recheck is `heapam_scan_bitmap_next_block` L2169 branching on `tbmres->ntuples >= 0`: exact pages walk `tbmres->offsets[]`, lossy pages walk `FirstOffsetNumber..maxoff`.

This is the sharp operational point: **a lossy bitmap scan is not a cheap scan that got slightly worse. It is a sequential scan of the matched pages with a per-tuple qual, wearing an index scan's plan node** — and because the I/O is unchanged, no buffer counter will tell you it happened. `Heap Blocks: ... lossy=` and `Rows Removed by Index Recheck` are the only signals, and both require `EXPLAIN ANALYZE`.

---

## 5. `kill_prior_tuple`: the channel `amgetbitmap` does not have

This is the one place where the choice of entry point changes the *index on disk* rather than the cost of reading it.

Fixture `pg30_n(id int, g int) with (autovacuum_enabled=off)`, 200,000 rows, `g = i % 100`, `btree(g)`, then `DELETE FROM pg30_n WHERE g = 5` (2,000 rows) and **no VACUUM**. Because of lesson 29's deduplication the index is tiny: **1,777 index tuples on 178 leaves, 1,600 of them posting lists, max 132 TIDs each**, `btm_level = 1`. `dead_items = 0` before any scan.

### Arm E — three bitmap scans change nothing

| pass | `Bitmap Index Scan actual rows` | buffers | `dead_items` after |
|---|---:|---:|---:|
| 1 | 2,000 | 889 (885 exact heap + 4 index) | 0 |
| 2 | 2,000 | 889 | 0 |
| 3 | 2,000 | 889 | 0 |

`amgetbitmap` returns 2,000 TIDs, the heap scan returns **0 rows** because every one is dead, and the *next* scan pays the identical 889 buffers. **Three passes, 6,000 wasted TIDs, zero learning** — exactly what `index_getbitmap` L719 guarantees.

### Arm F — one index scan, and the index changes

| step | buffers | `dirtied` | `dead_items` |
|---|---:|---:|---:|
| `Index Scan` pass 1 | **892** | **3** | 0 → **16** |
| `Index Scan` pass 2 | **4** | 0 | 16 |

**892 → 4 buffers, a 223× reduction, from one pass.** And the 16 hints decompose exactly:

| leaf block | dead index tuples | heap TIDs they cover |
|---:|---:|---:|
| 10 | 1 | 132 |
| 11 | 9 | 1,188 |
| 12 | 6 | 680 |
| **total** | **16** | **2,000** |

**132 + 1,188 + 680 = 2,000 — every deleted row, and `dirtied=3` is exactly the three leaves that received a hint.** The buffer-dirty counter is a free readout of where `MarkBufferDirtyHint` (`nbtutils.c` L1910) fired. Reproduced identically on a second, independently built table (`pg30_o`): 16 tuples, 2,000 TIDs, `dirtied=3`, 892 → 4.

### Arm G — the bitmap scan is a free rider

Re-run the bitmap scan on the index an `amgettuple` scan has just hinted:

| | `Bitmap Index Scan actual rows` | buffers |
|---|---:|---:|
| before any index scan | 2,000 | 889 |
| after one index scan | **0** | **4** |

`amgetbitmap` cannot set an LP_DEAD bit, but it *reads* them: the skip is in `_bt_readpage` L1623, `if (scan->ignore_killed_tuples && ItemIdIsDead(iid)) continue;`, and `ignore_killed_tuples` is set for every scan in `RelationGetIndexScan` (`genam.c` L120, `= !scan->xactStartedInRecovery`). **The bitmap scan gets the whole 223× benefit and contributes nothing to it.** A workload that only ever does bitmap scans never generates the hints it would benefit from, and depends entirely on VACUUM.

### Arm H — the hint is all-or-nothing per index tuple

`_bt_killitems` L1814-1878 cannot kill *part* of a posting list:

```c
for (j = 0; j < nposting; j++) {
    ItemPointer item = BTreeTupleGetPostingN(ituple, j);
    if (!ItemPointerEquals(item, &kitem->heapTid))
        break;                 /* out of posting list loop */
    ...
    if (pi < numKilled) kitem = &so->currPos.items[so->killedItems[pi++]];
}
if (j == nposting) killtuple = true;      /* L1876 */
```

So: `pg30_p`, same 200,000 rows, but delete **every other** `g = 5` row (`(id-5)/100 % 2 = 0`), leaving 1,000 live TIDs interleaved through the same posting lists.

| | dead heap TIDs | `dead_items` set | pass 1 buffers | pass 2 buffers |
|---|---:|---:|---:|---:|
| 2,000 of 2,000 dead (contiguous) | 2,000 | **16** | 892 | **4** |
| 1,000 of 2,000 dead (interleaved) | 1,000 | **0** | 892 | **892** |
| 0 of 2,000 dead (control) | 0 | 0 | 889 | 889 |

**1,000 tuples reported dead through `kill_prior_tuple`, and not one hint written.** Every posting list still contained a live TID, `j == nposting` never held, and the second scan paid full price. The optimisation that made lesson 29's indexes six times smaller is the same optimisation that makes this feedback channel fire or not fire, and the dependency is invisible from outside: the two rows above differ by **223×** on the second scan with no difference in plan, statistics, or index size.

---

## Hands-On

Everything below is reproducible on a stock cluster; `pageinspect` is the only extension required.

**1. Watch the two entry points diverge, and confirm the index side does not.**

```sql
CREATE TABLE t(id int, g int, pad text);
INSERT INTO t SELECT i, i % 2000, repeat('x',40) FROM generate_series(1,1000000) i;
CREATE INDEX t_g ON t(g);  VACUUM ANALYZE t;
SET max_parallel_workers_per_gather = 0;
SET enable_seqscan = off;  SET enable_indexonlyscan = off;

SET enable_bitmapscan = off; SET enable_indexscan = on;
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF) SELECT id,pad FROM t WHERE g < 20;
SET enable_bitmapscan = on;  SET enable_indexscan = off;
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF) SELECT id,pad FROM t WHERE g < 20;

-- the ground truth the bitmap is collapsing to:
SELECT count(*) rows,
       count(DISTINCT split_part(ltrim(ctid::text,'('),',',1)) blocks
FROM t WHERE g < 20;
```

**What to look for:** the index scan's total buffers should equal `rows + index_pages`, the bitmap's should equal `blocks + index_pages`, and **the two `index_pages` figures must be equal**. If they are not, you have an index-only scan or a parallel plan, not the comparison you wanted.

**2. Predict your own lossify threshold, then hit it.**

```sql
-- step 1: how many pages does the bitmap enter?
SET work_mem = '256MB';  SET enable_seqscan = off; SET enable_indexscan = off;
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF) SELECT count(*) FROM t WHERE g >= 0;
--        -> Heap Blocks: exact=N

-- step 2: the threshold is N*64 bytes. Compute it, then straddle it by 1 kB.
SELECT ceil(N*64/1024.0) AS kb_needed;   -- substitute N
SET work_mem = '<kb_needed>kB';     EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF) SELECT count(*) FROM t WHERE g >= 0;
SET work_mem = '<kb_needed - 1>kB'; EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF) SELECT count(*) FROM t WHERE g >= 0;
```

**What to look for:** `lossy=0` on one side of the boundary and roughly half the pages lossy on the other, with `exact + lossy = N` on both. If the boundary is off by more than a kilobyte your `BLCKSZ`, pointer width or `BITS_PER_BITMAPWORD` differs — recompute `sizeof(PagetableEntry)` before blaming the formula.

**3. Make the hint channel fire, then make it refuse to.**

```sql
CREATE TABLE k(id int, g int) WITH (autovacuum_enabled=off);
INSERT INTO k SELECT i, i % 100 FROM generate_series(1,200000) i;
CREATE INDEX k_g ON k(g);  VACUUM ANALYZE k;

DELETE FROM k WHERE g = 5;                       -- all 2000: contiguous in every posting list
-- DELETE FROM k WHERE g = 5 AND ((id-5)/100) % 2 = 0;   -- swap this in for the interleaved arm

SET enable_seqscan=off; SET enable_indexonlyscan=off; SET enable_bitmapscan=off;
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF) SELECT count(id) FROM k WHERE g = 5;  -- pass 1
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF) SELECT count(id) FROM k WHERE g = 5;  -- pass 2

WITH pages AS (SELECT blkno FROM bt_multi_page_stats('k_g',1,(pg_relation_size('k_g')/8192)::int-1)
               WHERE type='l' AND dead_items>0)
SELECT p.blkno,
       count(*) FILTER (WHERE i.dead) AS dead_tuples,
       sum(coalesce(array_length(i.tids,1),1)) FILTER (WHERE i.dead) AS dead_heap_tids
FROM pages p, bt_page_items('k_g', p.blkno) i
GROUP BY p.blkno ORDER BY p.blkno;
```

**What to look for:** with the full delete, `dirtied` on pass 1 equals the number of rows this query returns, the `dead_heap_tids` sum equals the rows deleted, and pass 2 collapses to a handful of buffers. With the interleaved delete, **everything above is zero and pass 2 costs what pass 1 did.** Two cautions: `autovacuum_enabled=off` is load-bearing (an autovacuum between the scan and the query silently removes the hints — it happened to me on the first attempt, and `total_heap_tids` dropping by exactly the deleted count is the tell), and `enable_indexonlyscan=off` is load-bearing too, since an index-only scan never calls `index_fetch_heap` and so never sets the flag.

---

## Where This Breaks Down

- **`maxentries` is a bound on *entries*, not on bytes, and it lies under pressure.** `tbm_lossify` L1415-1416 does `tbm->maxentries = Min(tbm->nentries, (INT_MAX-1)/2) * 2` when it cannot get under the limit — the comment calls this "admitting inability to fit within `work_mem`". A bitmap scan can therefore exceed `work_mem` and will not tell you. The 48-byte figure is also only the *estimate* `tbm_calculate_entries` uses; the real `simplehash` table has load-factor slack the formula charges as `2 * sizeof(Pointer)`.
- **`tbm_lossify`'s victim selection is explicitly bad.** Its own comment: "Really stupid implementation: this just lossifies pages in essentially random order. We should be paying some attention to the number of bits set in each page, instead." A page holding one matching tuple costs the same to lossify as one holding ninety, and the recheck cost of the two differs by 90×. Nothing in the loop looks at `words[]`.
- **The `kill_prior_tuple` channel is advisory, lossy, and racy.** `ItemIdMarkDead` runs under a *shared* buffer lock (`nbtutils.c` L1882-1888 says so), so two backends can set the same bit and, with `wal_log_hints` or checksums on, emit two full-page images. The hint is never WAL-logged on its own, so **a crash or a standby loses every bit of it** — and `so->numKilled` is capped at `MaxTIDsPerBTreePage`, with excess kills silently forgotten if the scan reverses direction.
- **Nothing here applies to recovery.** `genam.c` L120 sets `ignore_killed_tuples = !xactStartedInRecovery` and `index_fetch_heap` L644 guards the flag the same way, so **on a hot standby neither the setting nor the reading of LP_DEAD happens at all.** Every number in §5 is a primary-only number.
- **`amgetbitmap`'s result is explicitly approximate.** `index_getbitmap`'s comment: the returned count "might be only approximate, so it should only be used for statistical purposes" — and `heapam_scan_bitmap_next_block` L2140 silently drops blocks past `rs_nblocks` unless the isolation level is SERIALIZABLE. `Bitmap Index Scan actual rows` is therefore not a row count you can reason about the way `Index Scan actual rows` is.
- **Measured on one shape of index.** Every number above is a single-column `int4` btree on an 8 kB page with LP64 and 64-bit bitmap words, `wal_level = replica`, `data_checksums = off`, `wal_log_hints = off`, all at `source = default`. **Turning on checksums or `wal_log_hints` adds full-page images to every LP_DEAD hint in §5 and would change `dirtied=3` into WAL volume.**

---

## Further Study

- [`src/backend/access/index/indexam.c` at REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/index/indexam.c) — read L560-740 end to end; it is under 200 lines and it is the whole boundary.
- [`src/backend/nodes/tidbitmap.c` at REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/nodes/tidbitmap.c) — L45-130 for the constants, then `tbm_union`/`tbm_intersect` (L455-580), which are what `BitmapAnd` and `BitmapOr` nodes call and which this lesson did not touch.
- [`src/include/access/amapi.h` at REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/amapi.h) — the `IndexAMProperty` enum at the top is the other half of the property API used in §1.
- [Chapter 63, Index Access Method Interface Definition](https://www.postgresql.org/docs/16/indexam.html) — the prose version of `amapi.h`, including the rules an `amgettuple` implementation must obey about pins and marks.
- [`src/backend/executor/nodeBitmapHeapscan.c` at REL_16_16](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeBitmapHeapscan.c) — the prefetch machinery at L357-560 is the part of the bitmap path this lesson deliberately skipped.

---

## Next Steps

1. **Price `tbm_lossify`'s "really stupid implementation" claim.** Build two bitmaps with the same page count but wildly different per-page bit counts, lossify both at the same `work_mem`, and measure `Rows Removed by Index Recheck` against the number of bits that were discarded. The comment asserts the policy is bad; nothing here measures how bad.
2. **Find the `work_mem` where a lossy bitmap scan loses to a plain sequential scan** on the same predicate, and check whether the planner's cost model knows about that crossover at all. Natural hand-off to lesson 31.
3. **Count the chunks.** §4's `maxentries/2` reading is unproven because `nchunks` is not exposed. A `gdb` breakpoint on `tbm_lossify` return, or a bitmap built on a relation small enough to enumerate chunk-header blocks by hand, would close it.
4. **Drive `amgetbitmap` from a `BitmapAnd`.** Two indexes on `pg30_t`, a two-column predicate, and `tbm_intersect` — the only path by which one bitmap's lossiness infects another.
5. **Repeat §5 on a hot standby** to confirm the prediction that `dead_items` stays 0 for *both* entry points there.

---

## Sources

All blob SHAs below were computed locally with `sha1("blob <len>\0" + bytes)` against the extracted Ubuntu source package and compared against upstream directory listings taken at **both** `REL_16_16` (`c0534eb02de050ac1035ad7b3ad7c3f02980f153`) and `REL_16_15` (`7d3e000c5961a544302072058a1184e9a588837b`) this run.

| file | blob | bytes | equal at both tags? |
|---|---|---:|:-:|
| [`access/index/indexam.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/index/indexam.c) | `715e91e2` | 29,900 | **yes** |
| [`access/index/genam.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/index/genam.c) | `67246406` | 27,358 | **yes** |
| [`nodes/tidbitmap.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/nodes/tidbitmap.c) | `29a18584` | 44,297 | **yes** |
| [`executor/nodeBitmapHeapscan.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeBitmapHeapscan.c) | `143bb290` | 27,484 | **yes** |
| [`executor/nodeBitmapIndexscan.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeBitmapIndexscan.c) | `83ec9ede` | 9,595 | **yes** |
| [`executor/nodeIndexscan.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/executor/nodeIndexscan.c) | `4540c778` | 52,053 | **yes** |
| [`access/heap/heapam_handler.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/heap/heapam_handler.c) | `5a17112c` | 76,500 | **yes** |
| [`access/nbtree/nbtree.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtree.c) | `6c5b5c69` | 43,615 | **yes** |
| [`access/nbtree/nbtsearch.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtsearch.c) | `b4d28313` | 77,883 | **yes** |
| [`access/nbtree/nbtutils.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtutils.c) | `f81afbf7` | 86,607 | **yes** |
| [`include/access/amapi.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/amapi.h) | `2d70c567` | 10,281 | **yes** |
| [`include/access/relscan.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/relscan.h) | `d03360ea` | 6,829 | **yes** |
| [`include/access/genam.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/genam.h) | `7188d428` | 9,630 | **yes** |
| `include/access/nbtree.h` | `9020abeb` | 50,774 | **yes** |
| `include/nodes/tidbitmap.h` | `b64e3643` | 2,732 | **yes** |

**Every file cited in this lesson is byte-identical at `REL_16_15` and `REL_16_16`, so all line numbers above describe the running `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)` binary exactly.** `src/include/access/tableam.h` differs across the tags (`6c5b0f17` / 77,968 vs `3893c24a` / 77,710) and is deliberately cited by name only, never with a line number.

Other sources read this run:

- [PostgreSQL 16 documentation, Chapter 63 — Index Access Method Interface Definition](https://www.postgresql.org/docs/16/indexam.html)
- Measurements: `EXPLAIN (ANALYZE, BUFFERS)`, `pageinspect` (`bt_metap`, `bt_page_items`, `bt_multi_page_stats`), `pg_indexam_has_property` / `pg_index_has_property`, and a standalone C program replicating `PagetableEntry` and `BTScanPosItem` for the `sizeof` figures.

---

## Takeaways

- **`amgettuple` and `amgetbitmap` are alternatives, not variants.** `amapi.h` L279-280 marks both nullable; an AM supplies one or both, and an AM with only `amgetbitmap` can never produce an ordered scan. That single nullability decision is why btree is the only built-in AM with `can_order`.
- **They share everything below the boundary and differ only in who holds the loop.** Both walk the same leaves through the same `_bt_readpage` into the same `items[1358]` array — **11 index buffers against 11, 3 against 3**. The divergence is entirely on the heap side: **10,000 heap accesses against 598**, because one of them remembers which pages it already visited and the other cannot.
- **The bitmap's memory bound is one division: `maxentries = work_mem_bytes / 64`.** Derived from `sizeof(PagetableEntry) = 48` plus two pointers, predicted to the kilobyte, and confirmed — **645 kB exact, 644 kB lossy, for a 10,310-page bitmap.**
- **Lossiness costs zero I/O and 8.58 wasted tuple-visits per returned row.** `exact + lossy` stays equal to the page count and the buffer count does not move; a lossy bitmap scan is a sequential scan of the matched pages wearing an index scan's plan node, and only `EXPLAIN ANALYZE` will say so.
- **`kill_prior_tuple` is the asymmetry that outlives the query.** One `amgettuple` pass turned 2,000 dead TIDs into 16 LP_DEAD bits on 3 leaves and cut the next scan from 892 buffers to 4; three `amgetbitmap` passes set nothing and each paid 889. The bitmap path then free-rides on hints it cannot create.
- **And the channel is all-or-nothing per index tuple.** Leave one live TID in each posting list and 1,000 reported-dead tuples produce **zero** hints — the same 223× difference in second-scan cost, with no visible difference in plan, statistics or index size. Deduplication and LP_DEAD hinting are coupled, and nothing in `EXPLAIN` shows the coupling.
