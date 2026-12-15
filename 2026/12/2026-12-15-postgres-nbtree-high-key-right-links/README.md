<!--
entry-meta
date: 2026-12-15
type: lesson
track: PostgreSQL
lesson: 28
category: Database Internals
title: "nbtree: the Lehman-Yao variant, the high key, and right-links"
slug: postgres-nbtree-high-key-right-links
-->

# nbtree: the Lehman-Yao variant, the high key, and right-links

**2026-12-15 · PostgreSQL Track · Lesson 28 of 35**

## Where This Fits

- **Lesson 27** ([logical decoding](../2026-12-14-postgres-logical-decoding-reorder-buffer/README.md)) closed Part V on a negative result that is this lesson's opening. `rm_decode` is `NULL` for every index access method, so the reorder buffer throws away every btree record it sees — and lesson 27 measured how much that is: **65.5% of the record bytes** in an ordinary transaction, 188 `INSERT_LEAF` records totalling 99,066 bytes out of 151,323. This lesson is the half of the write path the logical reader cannot see.
- **This lesson** opens Part VI with the two structural additions that turn a classic B-tree into a *Lehman & Yao* B-tree: a **right-link** on every page and a **high key** on every page. Everything else in nbtree is downstream of those two fields. Three things get proved rather than asserted: the high key is a real line pointer slot with a countable cost, a parent's separator key is byte-identical to its child's high key, and a scan that remembers a stale right-link is *more* correct than one that re-reads the current link.
- **It sets up lesson 29** (page splits, deduplication, the half-dead page deletion dance) by establishing the split's WAL record to the byte and by handing it a cross-tag line map for `nbtpage.c`, the one file in `src/backend/access/nbtree` that differs between 16.15 and 16.16 — and it differs **entirely inside the page-deletion code that lesson 29 owns**.

## Provenance

**Source pin: upstream `REL_16_16` = `c0534eb02de050ac1035ad7b3ad7c3f02980f153`; running binary is 16.15** (`psql -V` → `16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`; `apt-cache policy postgresql-16` after `apt-get update` → Installed 16.15, Candidate 16.16-0ubuntu0.24.04.1). The local `apt-get source` tree is 16.16, and **all fourteen cited files hashed byte-equal to upstream 16.16**, so the local tree *is* upstream 16.16.

**Thirteen of the fourteen are byte-identical at `REL_16_15` as well**, so their 16.16 line numbers describe the running binary exactly:

| file | blob (both tags) | how cross-tag equality was proved |
|---|---|---|
| `nbtree/README` | `52e646c7` | listings at both tags |
| `nbtcompare.c` | `720733b7` | listings at both tags |
| `nbtdedup.c` | `d4db0b28` | listings at both tags |
| `nbtinsert.c` | `d33f814a` | listings at both tags |
| `nbtree.c` | `6c5b5c69` | listings at both tags |
| `nbtsearch.c` | `b4d28313` | listings at both tags |
| `nbtsort.c` | `c2665fce` | listings at both tags |
| `nbtsplitloc.c` | `43b67893` | listings at both tags |
| `nbtutils.c` | `f81afbf7` | listings at both tags |
| `nbtvalidate.c` | `de823ddf` | listings at both tags |
| `nbtxlog.c` | `c87e46ed` | listings at both tags |
| `nbtree.h` | `9020abeb` | `list_commits` on the path: newest commit `3fa81b62` at **both** tags |
| `nbtxlog.h` | `7dd9fd02` | `list_commits` on the path: newest commit `cd7cdc55` at **both** tags |

**One differs: `nbtpage.c`** — 16.16 `cd7895d8` / 103,526 bytes against 16.15 `6558aea4` / 103,285 bytes. `list_commits` on that path pins the difference to **exactly two commits** (`f58af9f4` is the newest at `REL_16_15`, `4bd8a961` the newest at `REL_16_16`), and both are small backpatches whose full patches give the band table directly — playbook method (52), five calls, no 103 KB file fetched:

| 16.16 line | 16.15 line | why |
|---|---|---|
| < 1892 | **same** | above both commits' hunks |
| 1892–1902 | same numbering, changed text | `b87cc7a3` hunk 1, line-count preserving (comment reflow) |
| 1903–1956 | **same** | between hunks |
| 1957–2392 | **+1** | after `b87cc7a3` hunk 2, which *deletes* one line (`Assert(leafblkno == scanblkno);`) |
| 2393–2407 | unmapped | `4bd8a961` hunk 1 adds 8 lines in 16.16 |
| 2408–3117 | **−7** | net of both commits |

**The drift is not monotonic** — it goes **+1 and then −7** — which is the same trap lesson 24 found in `xlog.c` and playbook trap (37) warns about. The net checks out: 16.16 is 3,117 lines, 16.15 is 3,110, and 3117 − 7 = 3110. Everything this lesson cites from `nbtpage.c` sits below line 1892, i.e. **in the zero-offset band**, so no line number here is hedged.

### The provenance check found a live bug again, for the third lesson running

`4bd8a961` (2026-10-26, **"Fix nbtree multi-level page deletion WAL record bug"**, backpatched through 14) is in 16.16 and **not** in the running 16.15 binary. The second phase of a multi-level page deletion releases its lock on the half-dead leaf, examines the target page, then relocks the leaf — and `_bt_unlink_halfdead_page` neglected to **re-read `btpo_prev` and `btpo_next` from the leaf after relocking**. A concurrent split of the half-dead page's *left sibling* updates the leaf's left link in that window. The record would not normally care, except the half-dead leaf's buffer is registered `REGBUF_WILL_INIT`, so the stale `leafleftsib` is what redo applies: **corrupted half-dead leaf pages on standbys, demonstrated to fail `wal_consistency_checking`**. The corruption usually lives only until the page is marked fully deleted, which is typically the very next action — which is why it took an oversight in `efada2b8e9` plus a race at exactly the wrong instant to surface.

The second commit, `b87cc7a3` (2026-10-08, "Remove faulty nbtree page deletion assertion"), means **16.15 still carries the faulty `Assert(leafblkno == scanblkno)`** in `_bt_pagedel`. It cannot fire on this cluster — the Debian build is a non-assert build — but it would fire on an assert build whenever `_bt_pagedel` is handed a half-dead leaf left behind by an interrupted VACUUM *and* that page's right sibling is also empty.

**Both are lesson 29's code, not this lesson's.** They are recorded here because the band table was built here and because both are about the sibling links this lesson is spending the day on.

### Part VI Debian patch boundary audit — discharged, and the instrument was rotten

Pending since lesson 21 closed the Part V audit. **Result: clean.** `debian/patches/series` still has **14 entries**, producing **24 `+++` path lines for 23 real files** (the 24th is the `pg_service.conf` patch's legacy `postgresql-9.2-9.2~beta1/` prefix). **None touches `src/backend/access/nbtree/*`, `src/include/access/nbtree.h` or `src/include/access/nbtxlog.h`.**

**But the playbook's own one-liner for this audit is broken, and it fails by passing.** It globs `debian/patches/*.patch`. Only **7 of the 14 series entries carry a `.patch` extension**; the other seven (`70-history`, `filter-debug-prefix-map`, `libpgport-pkglibdir`, `extension_destdir`, `autoconf2.69`, `focal-arm64-outline-atomics`, `jit-s390x`) have no extension and are **silently skipped**. Run as written it reports **12 path lines instead of 24** — and among the twelve it drops is `src/backend/utils/misc/guc_tables.c`, the one file the playbook itself warns never to cite upstream. The audit still returns "clean" for nbtree either way, which is exactly the failure mode the root README's taxonomy names: *an instrument rots by continuing to pass.* Fixed in the playbook as trap (54): glob `debian/patches/*` and skip `series`.

## 1. The page: two fields and one slot

`BTPageOpaqueData` lives in the page's special space, reached by `BTPageGetOpaque(page)` → `PageGetSpecialPointer(page)` (`nbtree.h` L62–73):

```c
typedef struct BTPageOpaqueData
{
    BlockNumber btpo_prev;      /* left sibling, or P_NONE if leftmost */
    BlockNumber btpo_next;      /* right sibling, or P_NONE if rightmost */
    uint32      btpo_level;     /* tree level --- zero for leaf pages */
    uint16      btpo_flags;     /* flag bits, see below */
    BTCycleId   btpo_cycleid;   /* vacuum cycle ID of latest split */
} BTPageOpaqueData;
```

16 bytes. `btpo_next` is **the right-link** — the entire Lehman & Yao addition on the pointer side. `btpo_prev` is *not* L&Y's; it is PostgreSQL's, and the README is explicit that it is maintained only as a best-effort hint for backward scans, which is why a backward scan has its own move-left algorithm instead of just following it.

The nine flag bits (`nbtree.h` L76–84) are worth reading as a set, because four of them describe *transient structural states* that only exist because the tree is modified without global locks:

| flag | value | meaning |
|---|---|---|
| `BTP_LEAF` | `1<<0` | leaf, i.e. not internal |
| `BTP_ROOT` | `1<<1` | root (has no parent) |
| `BTP_DELETED` | `1<<2` | deleted from the tree |
| `BTP_META` | `1<<3` | the metapage |
| `BTP_HALF_DEAD` | `1<<4` | **empty, but still in the tree** |
| `BTP_SPLIT_END` | `1<<5` | rightmost page of a split group |
| `BTP_HAS_GARBAGE` | `1<<6` | has `LP_DEAD` tuples (deprecated) |
| `BTP_INCOMPLETE_SPLIT` | `1<<7` | **right sibling's downlink is missing** |
| `BTP_HAS_FULLXID` | `1<<8` | contains `BTDeletedPageData` |

`P_IGNORE(opaque)` is `BTP_DELETED | BTP_HALF_DEAD` (L225) — a page a search must step over rather than read. `BTP_INCOMPLETE_SPLIT` is the one that makes the whole design work: a split is **two** atomic actions (split the page, then insert the downlink in the parent), and this bit is how the second one is known to be outstanding.

### The high key occupies a line pointer, and the cost is countable

The high key is not metadata in the page header. It is **item 1** (`nbtree.h` L367–369):

```c
#define P_HIKEY             ((OffsetNumber) 1)
#define P_FIRSTKEY          ((OffsetNumber) 2)
#define P_FIRSTDATAKEY(opaque)  (P_RIGHTMOST(opaque) ? P_HIKEY : P_FIRSTKEY)
```

So *every* page except the rightmost one on its level spends one line pointer and one tuple on a key that points at no data. On a 200,000-row single-column `int` index (547 leaves, 3 levels):

```text
sum(live_items) over leaf level  = 200,546
heap rows                        = 200,000
excess                           =     546
leaves with btpo_next = P_NONE   =       1
```

**546 = 547 leaves − 1 rightmost.** Exactly one high key per non-rightmost leaf, no more and no less, and `pageinspect`'s `live_items` counts it. The same accounting closes one level up: level 1 has two pages holding **548** items for **547** leaf downlinks — 547 downlinks plus the one high key on the one non-rightmost level-1 page.

### The metapage is block 0 and the planner is what reads it

```c
#define BTREE_METAPAGE  0       /* first page is meta */
#define BTREE_VERSION   4       /* current version number */
```

`BTMetaPageData` (`nbtree.h` L103) carries `btm_root`/`btm_level` and `btm_fastroot`/`btm_fastlevel` — the second pair being the lowest page that is still the effective root after the tree has lost height to page deletion. On the measured index both agree: `root 290 / level 2 / fastroot 290 / fastlevel 2`.

Who pays for reading block 0 is not obvious and is measurable. `_bt_getroot` (`nbtpage.c` L344) short-circuits on `rel->rd_amcache` (L361) and fills it at L526–528. But the *planner* gets there first: `plancat.c` L466 calls `_bt_getrootheight(indexRelation)`, which on a cold relcache entry reads the metapage, caches it (`nbtpage.c` L699–701) and returns **`metad->btm_fastlevel`**. So a point lookup's execution never touches block 0:

```text
Index Scan using pg28_idx on pg28_t  (actual rows=1 loops=1)
  Index Cond: (id = 123458)
  Buffers: shared hit=4
Planning:
  Buffers: shared hit=64
```

**4 = root + level-1 + leaf + the heap page.** Three index pages for `btm_fastlevel = 2`, i.e. exactly `fastlevel + 1`. The second lookup in the same session reports no planning buffers at all. A range scan over 1,001 keys reports `shared hit=16` — the extra pages are the extra leaves, reached by stepping right, plus the extra heap pages.

## 2. The descent: one comparison decides whether the link was stale

```mermaid
flowchart TD
    START(["_bt_search: key, access"]) --> META{"rel-&gt;rd_amcache != NULL?"}
    META -- "no" --> MB["read BTREE_METAPAGE (block 0)<br/>cache sizeof(BTMetaPageData)<br/>nbtpage.c L526"]
    META -- "yes, planner already paid" --> ROOT
    MB --> ROOT["buf = btm_fastroot"]
    ROOT --> MR

    subgraph MR ["_bt_moveright &mdash; nbtsearch.c L244"]
        direction TB
        M0["cmpval = key-&gt;nextkey ? 0 : 1<br/>L276"] --> M1{"P_RIGHTMOST(opaque)?"}
        M1 -- "yes" --> MOUT(["return buf"])
        M1 -- "no" --> M2{"forupdate &amp;&amp;<br/>P_INCOMPLETE_SPLIT?"}
        M2 -- "yes" --> M3["upgrade to BT_WRITE,<br/>_bt_finish_split L302,<br/>re-fetch, retry"]
        M3 --> M1
        M2 -- "no" --> M4{"P_IGNORE(opaque) ||<br/>_bt_compare(key, page, P_HIKEY) &ge; cmpval<br/>L311"}
        M4 -- "true: link was stale" --> M5["buf = _bt_relandgetbuf(btpo_next)"]
        M5 --> M1
        M4 -- "false" --> MOUT
    end

    MOUT --> LEAF{"P_ISLEAF(opaque)?"}
    LEAF -- "yes" --> DONE(["leaf reached; stack returned"])
    LEAF -- "no" --> BS["offnum = _bt_binsrch L349<br/>child = BTreeTupleGetDownLink L157"]
    BS --> PUSH["push (bts_blkno, bts_offset) onto BTStack"]
    PUSH --> LVL{"btpo_level == 1<br/>&amp;&amp; access == BT_WRITE?"}
    LVL -- "yes" --> W["page_access = BT_WRITE<br/>L175"]
    LVL -- "no" --> R["keep BT_READ"]
    W --> DESC["_bt_relandgetbuf(child)"]
    R --> DESC
    DESC --> MR
```

Three details in that loop carry the whole concurrency argument.

**(a) `cmpval` is the entire nextkey distinction.** One line (`nbtsearch.c` L276):

```c
cmpval = key->nextkey ? 0 : 1;
...
if (P_IGNORE(opaque) || _bt_compare(rel, key, page, P_HIKEY) >= cmpval)
```

With `nextkey = false` (the usual case, "first item ≥ key") the test is `_bt_compare(...) >= 1`, i.e. the scan key is **strictly greater** than the high key. With `nextkey = true` ("first item strictly > key") it is `>= 0`, i.e. greater *or equal*. Those are the only two behaviours, and they differ by the value of one local `int32`. Because the high key is a strict upper bound, key == high key means the key belongs to the **right sibling**, which is why `nextkey = true` must move right on equality and `nextkey = false` must not.

**(b) The lock is released before the next one is taken.** `_bt_relandgetbuf` drops the current buffer's lock and pin and acquires the right sibling's. The README is explicit that this is safe moving *right* or *up* and not moving *left* or *down*; the asymmetry is what keeps the deadlock graph acyclic. A search therefore holds exactly one page lock at a time during the entire descent.

**(c) A descent for an insert repairs incomplete splits it walks past.** `forupdate && P_INCOMPLETE_SPLIT(opaque)` upgrades the lock, calls `_bt_finish_split`, refetches and re-checks. Strictly only the target leaf needs this, but the comment in `_bt_search` says plainly that the descent is "a good opportunity" to finish upper-level splits too. The failure mode if nothing ever did this is the `elog(ERROR, "fell off the end of index \"%s\"")` at `nbtsearch.c` L322 — reached when `_bt_moveright` stops on a page that is still `P_IGNORE`.

### `_bt_compare`'s one hard-coded answer

```c
/*
 * Force result ">" if target item is first data item on an internal page
 */
if (!P_ISLEAF(opaque) && offnum == P_FIRSTDATAKEY(opaque))
    return 1;
```

`nbtsearch.c` L689. The first data key on an internal page is **never compared** — it is minus infinity by fiat. That is what licenses suffix truncation to strip it to nothing, which the next section catches on disk.

## 3. The invariant, byte by byte

The claim to test is the Lehman & Yao key-range rule as the README states it: a subtree `S` is described by `Ki < v <= Ki+1` where `Ki`, `Ki+1` are adjacent keys in the parent, with `Ki` **strictly** less than `v`. Concretely that predicts three things, all checkable with `pageinspect` on a plain `int` index.

**(1) A page's high key is the right sibling's *first* key, not its own last key.** Over 60 sampled non-rightmost leaves:

| check | result |
|---|---|
| pages checked | 60 |
| high key bytes == right sibling's first data key bytes | **60 / 60** |
| high key bytes == the page's own last data key bytes | **0 / 60** |

Leaf block 1, concretely (`data` is little-endian `int4`):

```text
block 1 (btpo_prev=0, btpo_next=2, live_items=367)
  itemoffset 1   ctid (3,1)    itemlen 16   data 6f 01 ...   <- HIGH KEY = 367
  itemoffset 2   ctid (0,1)    itemlen 16   data 01 00 ...   <- first data key = 1
  ...
  itemoffset 367 ctid (3,45)   itemlen 16   data 6e 01 ...   <- last data key = 366
block 2 (btpo_prev=1, btpo_next=4)
  itemoffset 1   ctid (6,1)    itemlen 16   data dd 02 ...   <- its own high key = 733
  itemoffset 2   ctid (3,46)   itemlen 16   data 6f 01 ...   <- first data key = 367
```

Block 1 holds 1…366 and advertises 367. **The high key is the smallest key that is *not* on the page.** It is a strict upper bound, and the `>= 1` in `_bt_moveright` is correct precisely because of that.

**(2) The high key is a physical copy of that key with the attribute count written over the TID's offset field.** The high key's `ctid` is `(3,1)`; the right sibling's copy of the same key is `(3,46)`. Over the same 60 pages:

| check | result |
|---|---|
| high key's `t_tid` **block** == right sibling's first key's `t_tid` block | **60 / 60** |
| high key's `t_tid` **offset** == 1 | **60 / 60** |

`BTreeTupleSetNAtts` (`nbtree.h` L595) writes the number of retained key attributes into the `t_tid` offset field and sets `INDEX_ALT_TID_MASK`. For a one-column index nothing is truncated, so the count is 1 — and **the block half of the TID is never overwritten**, so it still carries the heap block the key was copied from. A sample from a different index gives high key `(22,1)` where the sibling's key is `(22,29)`: same block, offset replaced. That is a copy, not a construction, and the vestigial block number is the receipt.

**(3) A parent's separator key for a child *is* that child's high key.** Root page 290 has exactly two items, and level-1 page 3 is the non-rightmost of the pair:

```text
page 290  (level 2, root, rightmost)
  itemoffset 1   ctid (3,0)     itemlen  8   data <empty>      <- minus infinity, downlink -> 3
  itemoffset 2   ctid (289,1)   itemlen 16   data 09 96 01 ..  <- separator 103433, downlink -> 289

page 3    (level 1, NOT rightmost, btpo_next=289, live_items=285)
  itemoffset 1   ctid (286,1)   itemlen 16   data 09 96 01 ..  <- HIGH KEY = 103433
  itemoffset 2   ctid (1,0)     itemlen  8   data <empty>      <- minus infinity, downlink -> 1
  itemoffset 3   ctid (2,1)     itemlen 16   data 6f 01 ..     <- separator 367, downlink -> 2
```

Three separate confirmations in nine lines. The root's separator for page 289 (`103433`) is **page 3's own high key**, byte for byte. Page 3's separator for leaf block 2 (`367`) is **leaf block 1's high key**, byte for byte. And `min(id) where id >= 103433` is 103433, so the separator is a key that actually exists and is the first key of the right subtree.

**(4) Minus infinity is eight bytes of nothing.** Both `(3,0)` on the root and `(1,0)` on page 3 are `itemlen 8` with empty `data` — an `IndexTupleData` header and no key attributes at all, `natts` = 0 in the TID offset. `_bt_compare` L689 guarantees that item is never compared, so there is nothing to store. On the rightmost level-1 page 289, where `P_FIRSTDATAKEY` collapses to `P_HIKEY` = 1, the *first* item is the 8-byte minus-infinity pivot and item 2 carries separator `103799`.

```mermaid
flowchart TB
    subgraph L2 ["level 2 &mdash; root, block 290, 2 items"]
        R1["#1 &nbsp;itemlen 8 &nbsp;&nbsp;-inf &rarr; blk 3"]
        R2["#2 &nbsp;itemlen 16 &nbsp;103433 &rarr; blk 289"]
    end
    subgraph L1 ["level 1 &mdash; 2 pages, 548 items = 547 downlinks + 1 high key"]
        P3["blk 3 &nbsp;(285 items)<br/>#1 HIKEY 103433<br/>#2 -inf &rarr; blk 1<br/>#3 367 &rarr; blk 2 &hellip;"]
        P289["blk 289 &nbsp;(263 items, RIGHTMOST)<br/>#1 -inf &rarr; leaf<br/>#2 103799 &rarr; leaf &hellip;"]
        P3 -. "btpo_next" .-> P289
    end
    subgraph L0 ["level 0 &mdash; 547 leaves, 200,546 items = 200,000 rows + 546 high keys"]
        B1["blk 1<br/>HIKEY 367<br/>keys 1&hellip;366"]
        B2["blk 2<br/>HIKEY 733<br/>keys 367&hellip;732"]
        B4["blk 4<br/>HIKEY &hellip;<br/>&hellip;"]
        BN["&hellip; 544 more &hellip;<br/>rightmost: NO high key"]
        B1 -. "btpo_next" .-> B2
        B2 -. "btpo_next" .-> B4
        B4 -. "btpo_next" .-> BN
    end
    R1 --> P3
    R2 --> P289
    P3 --> B1
    P3 --> B2
    P289 --> BN
    EQ1{{"blk 1 HIKEY 367 &equiv; blk 3 separator #3"}}
    EQ2{{"blk 3 HIKEY 103433 &equiv; root separator #2"}}
    B1 -.-> EQ1
    P3 -.-> EQ2
```

A right-link chain walk confirms the leaf level is a total order with no cycle and no omission: starting from the one leaf with `btpo_prev = P_NONE` and following `btpo_next` to `P_NONE` visits **547 blocks in 547 steps, 547 of them distinct**, against 547 leaves in the relation.

## 4. What a split writes, reconstructed to the byte

`xl_btree_split` is four fields and nothing else (`nbtxlog.h`):

```c
typedef struct xl_btree_split
{
    uint32       level;          /* tree level of page being split */
    OffsetNumber firstrightoff;  /* first origpage item on rightpage */
    OffsetNumber newitemoff;     /* new item's offset */
    uint16       postingoff;     /* offset inside orig posting tuple */
} xl_btree_split;
#define SizeOfBtreeSplit  (offsetof(xl_btree_split, postingoff) + sizeof(uint16))
```

4 + 2 + 2 + 2 = **10 bytes**, and `pg_get_wal_block_info` reports `main_data_length = 10` for every split record measured. The *pages* are carried as block references (`nbtinsert.c` L1982–1990):

| block_id | page | registered with | present when |
|---|---|---|---|
| 0 | `buf` — the original page, now the left half | `REGBUF_STANDARD` | always |
| 1 | `rbuf` — the brand-new right page | `REGBUF_WILL_INIT` | always |
| 2 | `sbuf` — **the original right sibling, whose `btpo_prev` has changed** | `REGBUF_STANDARD` | `if (!isrightmost)` |
| 3 | `cbuf` — the child whose `BTP_INCOMPLETE_SPLIT` is being cleared | `REGBUF_STANDARD` | `if (!isleaf)` |

Block 0 carries the left page's **new high key** (L2036) and, only when the incoming tuple landed on the left, the new item too (L2020). Block 1 carries the right page's tuples as a raw `pd_upper`…`pd_special` byte range (L2049–2051) — *tuples only, no line pointers*, because `_bt_restore_page` rebuilds the pointer array from insertion order. And:

```c
xlinfo = newitemonleft ? XLOG_BTREE_SPLIT_L : XLOG_BTREE_SPLIT_R;
```

L2053. **`SPLIT_L` and `SPLIT_R` name which side the incoming item went to, not which side the split favours.** That is the single most misread thing about these record types.

### Measured, and then reconstructed from first principles

100,000 rows inserted into an indexed `int` column, ascending versus uniform random, WAL inventoried with `pg_get_wal_records_info` over a pinned LSN range. Repeated as two independent runs with identical results for the ascending arm:

| | records | min | max | mean | total |
|---|---:|---:|---:|---:|---:|
| ascending, `SPLIT_R` | 273 | **752** | **752** | **752.00** | 205,296 |
| ascending, `SPLIT_L` | **0** | — | — | — | 0 |
| random, `SPLIT_L` | 150 | 768 | 3,384 | 3,349.12 | 502,368 |
| random, `SPLIT_R` | 149 | 752 | 3,368 | 3,350.44 | 499,216 |

Four distinct values appear — 752, 768, 3368, 3384 — and all four fall out of the layout above. A leaf of 16-byte tuples holds `(8192 − 24 − 16) / (16 + 4) = 407` items, and the block-level breakdown of one record of each kind is:

```text
SPLIT_R, ascending      record_length 752   main_data_length 10
  block 0  blk 1   block_data_length   16     <- new high key only
  block 1  blk 2   block_data_length  672     <- 42 tuples x 16
                                              (no block 2: page was rightmost)
SPLIT_L, ascending      record_length 768   main_data_length 10
  block 0  blk 1   block_data_length   32     <- high key + the new item
  block 1  blk 2   block_data_length  672
SPLIT_R, random         record_length 3368  main_data_length 10
  block 0  blk 7   block_data_length   16     <- new high key only
  block 1  blk 16  block_data_length 3280     <- 205 tuples x 16
  block 2  blk 4   block_data_length    0     <- RIGHT-LINK FIXUP, zero payload
```

Summing the format (lesson 21's `SizeOfXLogRecord` = 24, short data header = 2, first block ref 4 + 12 `RelFileLocator` + 4 `BlockNumber` = 20, each subsequent `BKPBLOCK_SAME_REL` ref 4 + 4 = 8):

```text
752  = 24 + 20 + 8          + 2 + 10 + 16 + 672
3368 = 24 + 20 + 8 + 8      + 2 + 10 + 16 + 3280
768  = 752  + 16   (new item logged on the left page)
3384 = 3368 + 16   (ditto)
```

Both land exactly. Three facts drop out of that arithmetic:

- **The right-link fixup costs exactly 8 bytes of WAL per split** — one extra block reference, `block_data_length = 0`, because redo rewrites `btpo_prev` from the main data and needs no payload. It is absent from every ascending split because the rightmost page has no right sibling to re-point. That is the cheapest structural field in the record and the one the whole algorithm rests on.
- **The 4.46× gap between a rightmost split (752) and a balanced one (3368) is `_bt_findsplitloc`, not luck.** `nbtsplitloc.c` L288–290: *"Rightmost leaf page — fillfactormult always used"*, with `fillfactormult = leaffillfactor / 100.0`. Default fillfactor 90 on 407 items gives 366.3, and the measured record says `firstrightoff: 367, newitemoff: 408` — 41 items move plus the appended new item = 42 tuples = 672 bytes. A balanced split moves 205 of 407 (50.4%) and logs 3,280. **`fillfactor` on a btree is a rightmost-split parameter only**; a random-insert workload never sees it.
- **Insertion order costs 12% of total index WAL and essentially all of it is split records.** Ascending: 6,607,620 bytes of `Btree` WAL over 100,274 records. Random: 7,404,220 over 100,302. The difference is 796,600 bytes; the difference in split bytes alone is (502,368 + 499,216) − 205,296 = **796,288, i.e. 99.96% of it**. The 28 extra records are `INSERT_UPPER` (318 vs 272) and three `DEDUP`. Everything else is identical.

The resulting shapes differ accordingly: ascending gives 274 leaves at 366.0 items and 829 bytes free; random gives 320 leaves at 313.5 items and 1,878 bytes free — the classic ~70% random-insert load factor, 17% more pages for the same rows.

```mermaid
flowchart LR
    subgraph BEFORE ["before"]
        A1["blk 7<br/>407 items<br/>HIKEY h"] -- "btpo_next" --> A2["blk 4<br/>btpo_prev = 7"]
    end
    subgraph AFTER ["after: three pages touched, one record"]
        B1["blk 7 &mdash; block_id 0<br/>items 1&hellip;204<br/>NEW HIKEY = old item 205<br/>REGBUF_STANDARD, 16 B"]
        B2["blk 16 &mdash; block_id 1<br/>items 205&hellip;407 + newitem<br/>HIKEY = h<br/>REGBUF_WILL_INIT, 3280 B"]
        B3["blk 4 &mdash; block_id 2<br/>btpo_prev: 7 &rarr; 16<br/>REGBUF_STANDARD, 0 B"]
        B1 -- "btpo_next" --> B2
        B2 -- "btpo_next" --> B3
        B3 -. "btpo_prev" .-> B2
    end
    BEFORE ==> AFTER
    AFTER --> FLAG["blk 7 gets BTP_INCOMPLETE_SPLIT<br/>until the downlink for blk 16<br/>reaches the parent"]
    FLAG --> UP["INSERT_UPPER &mdash; separator = blk 7's new high key<br/>(or NEWROOT, 2 of them in 100k rows)"]
```

## 5. The remembered right-link, tested against the alternative

The README's rule is precise and easy to read past:

> The scan must remember the page's right-link at the time it was scanned, since that is the page to move right to; if we move right to the current right-link then we'd re-scan any items moved by a page split.

This is falsifiable. Build an index with gaps so one leaf's key range can be refilled, park a scan exactly at the end of that leaf, split it from another session, and see which page the scan goes to.

Setup: `pg28_ly(id int)` with `id = g*10` for g in 1…5000, indexed. Leaf block 1 holds **366 data items** (ids 10…3660), `btpo_next = 2`, high key `56 0e` = **3670** — the first id on block 2. A PL/pgSQL cursor fetches exactly 366 rows, so block 1 is fully consumed and the scan is parked with right-link 2 remembered. Session B then inserts 3,290 keys into block 1's range.

| leaf block 1 | before | after |
|---|---|---|
| `btpo_next` | **2** | **17** |
| high key | `56 0e` = 3670 | `d5 00` = **213** |
| `live_items` | 367 | 204 |
| index pages | 16 | 32 |

Block 1 split repeatedly under the parked scan. Keys **213…3660 — which the scan had already returned — now live on pages to the right of block 1**, reachable only through the *new* right-link 17. The two hypotheses give different, visible answers: re-reading the current link returns 213 next and re-emits roughly 3,448 already-seen keys; using the remembered link returns 3670.

```text
A batch1 rows=366  last_id=3660
A batch2 rows=4634 grand_total=5000

rows_returned                     5000
distinct_ids                      5000
duplicates                           0
B's rows that leaked in               0
unexpected ids                        0
missing original rows                 0
first id after the park            3670
```

**3670, not 213.** One number decides it. The scan is correct not despite holding a stale pointer but *because* it does — and note what makes this safe in the first place, from the README: "items are never moved across pre-existing page boundaries". A split only ever moves items **rightward into a page that did not previously exist**, so a remembered right-link can never point into territory that was reorganised beneath it. That one-directional guarantee is the reason a snapshot of `btpo_next` stays valid indefinitely, and it is why nbtree needs no read locks on the index structure at all.

## Hands-On

Everything here runs against the container's pre-installed cluster (`pg_ctlcluster 16 main start`); `pageinspect` and `pg_walinspect` are both one `CREATE EXTENSION` away. **State the settings in any writeup: this run measured at `wal_level = replica`, `data_checksums = off`, `wal_log_hints = off`, all `source = default`** — lesson 27 reset `wal_level` deliberately so index measurements would not carry logical-level `NEW_CID` records, and this run did not re-enable checksums, so there are **no hint-bit FPIs** in any number above.

**1 — Make the invariant visible.** Build a 200,000-row index, then read the tree bottom-up:

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
SELECT * FROM bt_metap('pg28_idx');          -- root, level, fastroot, fastlevel

SELECT btpo_level, count(*) AS pages, round(avg(live_items),1) AS avg_items
FROM bt_multi_page_stats('pg28_idx', 1, (pg_relation_size('pg28_idx')/8192)::int - 1)
WHERE type <> 'e' GROUP BY 1 ORDER BY 1;

-- the high key and the right sibling's first key, side by side
SELECT itemoffset, ctid, itemlen, data FROM bt_page_items('pg28_idx', 1)
WHERE itemoffset <= 2 ORDER BY itemoffset;
SELECT itemoffset, ctid, itemlen, data FROM bt_page_items('pg28_idx',
  (SELECT btpo_next FROM bt_page_stats('pg28_idx',1))::int) WHERE itemoffset <= 2;
```

**What to look for:** item 1 on a non-rightmost page is the high key; its `data` must equal item 2's `data` on the right sibling and must *not* equal the page's own last item. Its `ctid` block must equal the sibling's and its `ctid` offset must be the retained attribute count. Then check the accounting: `sum(live_items)` at level 0 minus the row count must equal the number of non-rightmost leaves, exactly.

**2 — Find minus infinity.** Dump the root and a non-rightmost internal page. **What to look for:** an item of `itemlen 8` with empty `data` at `P_FIRSTDATAKEY` — offset 1 on a rightmost page, offset 2 otherwise. Confirm the parent's separator for each child equals that child's high key byte for byte; that single equality is the Lehman & Yao invariant.

**3 — Price a split.** Pin an LSN range around an insert and group the WAL:

```sql
SELECT pg_current_wal_lsn() AS a \gset
INSERT INTO pg28_seq SELECT g FROM generate_series(1,100000) g;
SELECT pg_current_wal_lsn() AS b \gset
SELECT resource_manager, record_type, count(*), sum(record_length), sum(fpi_length)
FROM pg_get_wal_records_info(:'a', :'b') GROUP BY 1,2 ORDER BY 4 DESC;
```

**What to look for:** zero `SPLIT_L` for ascending inserts, and `min(record_length) = max(record_length)` for `SPLIT_R`. Then take one record's block breakdown — note that `pg_get_wal_block_info(lsn, lsn)` returns **nothing**; join it laterally against `(start_lsn, end_lsn)` from `pg_get_wal_records_info`. Check that `main_data_length` is 10, that block 0's payload is 16 or 32 bytes, and that **a third block reference with `block_data_length = 0` appears exactly when the split page was not rightmost.** Re-run with `ALTER INDEX ... SET (fillfactor = 100)` and watch `firstrightoff` move to the last offset.

**4 — Split a page under a parked scan.** Build a gapped index, drive a cursor from a `DO` block (`FETCH` is not a sub-query; count rows by inserting them into a scratch table), fetch exactly the leftmost leaf's data-item count, `pg_sleep` while a second session refills that key range, then fetch the rest. Launch the background session with a plain `&`.

**What to look for:** the leaf's `btpo_next` must change, and the first id after the park must be the leaf's **original** high key. If it is instead the leaf's *new* high key, you have re-read the live right-link and will see duplicates. Audit for duplicates, omissions, and leakage of the second session's rows in one query — all three must be zero.

## Where This Breaks Down

1. **`btpo_prev` is a hint, and the backward scan pays for it.** L&Y define only a right-link. PostgreSQL maintains a left-link too, but the README is explicit that a backward scan must not simply trust it: it re-finds its position and re-checks, because a page may have been split or deleted since the link was read. Forward scans are a pointer chase; backward scans are an algorithm. Any benchmark that treats `ORDER BY ... DESC` as symmetric with `ASC` on an index is wrong for a structural reason, not a cost-model one.
2. **The high key is a tax on every page but one.** 546 slots on a 547-leaf index is 0.27% of the item budget — negligible here — but the tuple is a *copy of a real key*, so on a wide index the high key is as large as the widest prefix that survives truncation. Suffix truncation exists to bound exactly this, and lesson 29 owns it.
3. **`fillfactor` is a rightmost-page parameter and is widely believed otherwise.** Measured: ascending inserts produce 274 leaves at 366 items; random inserts produce 320 at 313.5 for the same rows. Setting `fillfactor = 70` to "leave room" does nothing for a random-insert workload, because `_bt_findsplitloc` only applies `fillfactormult` on the rightmost page of a level (`nbtsplitloc.c` L283–290).
4. **A split is two atomic actions and the gap is visible in the data.** Between the split record and the parent's `INSERT_UPPER`, the left page carries `BTP_INCOMPLETE_SPLIT` and the new right page has **no downlink at all** — reachable only by stepping right. Every descent that wants to write has to be prepared to repair that. **This run did not catch `BTP_INCOMPLETE_SPLIT` set on a page**, which would take killing a backend inside `_bt_insertonpg` between the two actions; the flag's existence is read from the source and from `_bt_moveright`'s handling of it, not observed. Stated as unverified.
5. **The running binary has a page-deletion WAL bug.** `4bd8a961` is in 16.16 and not in 16.15: a multi-level page deletion racing a split of the half-dead page's *left* sibling can WAL-log a stale `leafleftsib` under `REGBUF_WILL_INIT`, corrupting half-dead leaf pages on a standby. Reproducing it needs a standby, `wal_consistency_checking`, and a race window the commit message itself calls "very hard to hit" — **not attempted here, and not claimed.** It is a real defect in the binary every number in this entry was measured on; none of those numbers go through the page-deletion path.
6. **One measurement is explained rather than isolated.** The `shared hit=4` for a point lookup is decomposed as three index pages plus one heap page on the strength of `btm_fastlevel = 2` and the `rd_amcache` code path, with the planner's 64 buffers as corroboration. It was **not** confirmed by instrumenting the metapage read directly. A relcache invalidation between planning and execution would make it 5, and that case was not constructed.

## Further Study

- [`src/backend/access/nbtree/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/README) — 1,083 lines, the best design document in the tree. The sections after the ones used here (*VACUUM's linear scan, concurrent page splits*; *Page deletion and backwards scans*; *Placing deleted pages in the FSM*) are lesson 29's reading.
- [`nbtsplitloc.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtsplitloc.c) — the split-point policy on its own, including `_bt_afternewitemoff`'s "localized grouping" heuristic, which this entry touched only through its effect on `firstrightoff`.
- [`nbtxlog.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtxlog.c) — the redo side, and `_bt_restore_page`'s reconstruction of the line pointer array from tuple order, which is why block 1's payload is tuples only.

## Next Steps

1. **Lesson 29 inherits the `nbtpage.c` band table above and should not rebuild it** — and it lands squarely on the two commits that produced it, so it should say whether the 16.15 code it reads is the buggy or the fixed shape, per hunk.
2. **Catch `BTP_INCOMPLETE_SPLIT` in the act** (item 4 above). A backend killed between `_bt_split` and the parent insert should leave the flag set and the new page downlink-less; `bt_page_stats` reports the flag directly. One arm, and it closes the only structural claim in this entry that is source-read rather than observed.
3. **Re-run the split inventory at `fillfactor = 100` and at `wal_log_hints = on`.** The first should move `firstrightoff` to the last offset and shrink the ascending `SPLIT_R` toward its 752-byte floor; the second will add hint-bit FPIs and change every number in §4, which is exactly why this run left it off.
4. **Price the descent against tree height.** `_bt_getrootheight` returns `btm_fastlevel`, and `selfuncs.c` L6945 charges `(tree_height + 1) * DEFAULT_PAGE_CPU_MULTIPLIER * cpu_operator_cost`. Build indexes of 2, 3 and 4 levels and check the measured buffer counts against `fastlevel + 1` — and whether the planner's cost actually tracks it.

## Sources

Every link below was fetched, listed, or blob-verified during this run. Upstream permalinks are at the pinned 16.16 commit and each one's blob SHA was computed locally and matched before citing.

- [`src/backend/access/nbtree/README`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/README) — blob `52e646c7`, equal at both tags.
- [`src/backend/access/nbtree/nbtsearch.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtsearch.c#L100-L322) — `_bt_search` L100, `_bt_moveright` L244, `cmpval` L276, the high-key test L311, `_bt_compare` L667 and its forced `>` at L689. Blob `b4d28313`, equal at both tags.
- [`src/backend/access/nbtree/nbtinsert.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtinsert.c#L1966-L2060) — the split's XLOG block, L1982–2053. Blob `d33f814a`, equal at both tags.
- [`src/backend/access/nbtree/nbtsplitloc.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtsplitloc.c#L283-L303) — the rightmost-page fillfactor rule. Blob `43b67893`, equal at both tags.
- [`src/backend/access/nbtree/nbtpage.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtpage.c#L344-L716) — `_bt_getroot` L344, `rd_amcache` L361, cache fill L526, `_bt_getrootheight` L675. Blob `cd7895d8` at 16.16; **differs at 16.15 (`6558aea4`)**, band table above; every cited line is in the zero-offset band. The 16.15 listing was taken with `name`/`sha`/`size` only, so there is no 16.15 permalink to cite.
- [`src/include/access/nbtree.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/nbtree.h) — `BTPageOpaqueData` L62, flags L76–84, `BTMetaPageData` L103, `BTREE_METAPAGE` L148, `P_HIKEY`/`P_FIRSTDATAKEY` L367–369, `BTreeTupleGetDownLink` L556, `BTreeTupleSetNAtts` L595. Blob `9020abeb`, equal at both tags (`list_commits`: `3fa81b62` at each).
- [`src/include/access/nbtxlog.h`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/nbtxlog.h) — `xl_btree_split` and `SizeOfBtreeSplit`. Blob `7dd9fd02`, equal at both tags (`list_commits`: `cd7cdc55` at each).
- [commit `4bd8a961` — Fix nbtree multi-level page deletion WAL record bug](https://github.com/postgres/postgres/commit/4bd8a96136542c1c04a2d5c78b6fc53f49aa2d2d) — in 16.16, **not** in the running 16.15.
- [commit `b87cc7a3` — Remove faulty nbtree page deletion assertion](https://github.com/postgres/postgres/commit/b87cc7a3eeb0561eff8842189142dba5a90ad01c) — in 16.16, **not** in the running 16.15.
- [`src/backend/optimizer/util/plancat.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/optimizer/util/plancat.c#L466) and [`src/backend/utils/adt/selfuncs.c`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/utils/adt/selfuncs.c#L6945) — read in the local tree at the same commit; these two files were **not** blob-verified this run, and the line numbers are cited as local reads.
- Local measurements: PostgreSQL 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), 2 vCPU / 8 GB, `shared_buffers = 16384`, `pageinspect` and `pg_walinspect` installed this run. Harness scripts in `/var/tmp/pglab`.

## Takeaways

- **Two fields buy lock-free reads.** A right-link and a high key are the whole of Lehman & Yao's addition, and the payoff is that `_bt_search` holds exactly one page lock at a time and never holds a read lock on the index structure between pages. Everything else — the stack, the incomplete-split flag, the move-left algorithm — is bookkeeping around those two fields.
- **The high key is a strict upper bound and a real tuple.** 60 of 60 sampled leaves had a high key byte-identical to the right sibling's *first* key and never to their own last key, with the copied heap block still sitting in the vestigial half of a `t_tid` whose offset has been overwritten with the attribute count.
- **A parent's separator key is its child's high key, byte for byte.** Confirmed twice in one nine-line page dump, with minus infinity showing up as an 8-byte tuple carrying no key at all because `_bt_compare` L689 promises never to compare it.
- **A split's cost is set by where the split point lands, and `fillfactor` only moves it on the rightmost page.** 752 bytes for an ascending split, 3,368 for a balanced one, both reconstructible to the byte from the record format; the third block reference that re-points the right sibling costs exactly 8 bytes and appears only when there is a right sibling.
- **A stale right-link is the correct one.** The decisive measurement is one value: a scan parked at the end of a leaf that then split beneath it returned 3670 — the leaf's *original* high key — and not 213, the leaf's new one. 5,000 rows, 5,000 distinct, no duplicates, no omissions. Splits only ever move items rightward into pages that did not exist before, which is why a remembered pointer cannot go wrong.
- **Provenance paid for itself for the third lesson running.** Two commits separate 16.15 from 16.16 in `nbtpage.c`, and one of them fixes standby corruption in the page-deletion path on the exact binary these measurements ran against.
