<!--
entry-meta
date: 2026-12-22
type: lesson
track: PostgreSQL
lesson: 35
category: Database Internals
title: The table AM interface: 45 slots, a contract that compiles to nothing, and the guard heap keeps for itself
slug: postgres-table-am-interface
-->

# The table AM interface: 45 slots, a contract that compiles to nothing, and the guard `heap` keeps for itself

**2026-12-22 · PostgreSQL Track · Lesson 35 of 35**

## Where This Fits

- **Lesson 34** ([parallel query](../2026-12-21-postgres-parallel-query-gather-tuple-queues/README.md)) closed on two named debts: the three parallel-scan callbacks a table AM must supply, which it listed but did not read, and the single `IndexAmRoutine.amparallelvacuumoptions` byte by which an *index* AM declares vacuum eligibility. It also left `heap_parallelscan_nextpage` and `ParallelBlockTableScanDesc` wholly unread, so "how any of the thirteen DSM-aware nodes divides work" was still unanswered.
- **This lesson** is the interface itself, from the other side: what the 45 slots of `TableAmRoutine` are, which of them are contractually required and by what mechanism, what each SQL shape actually calls and in what order, and — the part no amount of reading settles — which of `heap`'s assumptions have leaked out of the vtable into code that calls `heap` directly. It pays both of lesson 34's debts and the inherited `tts_tid` item.
- **It is the last lesson of the track.** The run after this one writes the capstone; §Next Steps hands it the four holes this lesson could not close.

The method is different from every earlier lesson in this track. This one **builds a second table access method**, compiles it against the running server's headers, registers it with `CREATE ACCESS METHOD`, and makes `heap` answer questions by being wrapped. Every count in §3, §4 and §5 is a callback counter inside that AM, not an inference from a plan.

---

## §0 — Provenance: the pin moved, and the band tables are retired

**The running binary is now `PostgreSQL 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)`.** Every run from lesson 21 to lesson 34 ran a 16.15 binary against a 16.16 source tree and paid for it with cross-tag band tables. That gap is closed:

| check | value |
|---|---|
| `psql -V` | `psql (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` |
| `SELECT version()` | `PostgreSQL 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1) on x86_64-pc-linux-gnu, compiled by gcc 13.3.0, 64-bit` |
| `dpkg-query -W postgresql-16` | `16.16-0ubuntu0.24.04.1` |
| `apt-cache policy postgresql-16` (after `apt-get update`) | `Installed: 16.16-0ubuntu0.24.04.1` / `Candidate: 16.16-0ubuntu0.24.04.1` |
| `apt-get source postgresql-16` | `postgresql-16-16.16`, 33.8 MB in 3 s |

**Installed equals Candidate equals the source tree.** A file whose local blob matches upstream `REL_16_16` = `c0534eb02de050ac1035ad7b3ad7c3f02980f153` now has line numbers that are exact for the running binary with no offset at all, and **no band table is owed to the capstone.**

**Debian patch audit**, in the corrected glob-everything form (volume 2 trap (54)): `debian/patches/series` has **14 entries** and the audit yields **24 path lines**. Both sanity counts matched. **None** of the 24 touches `access/table/`, `access/tableam.h`, `heapam_handler.c`, `heap/heapam.c`, `heaptoast.c`, `access/index/` or `relscan.h`.

**Byte-equal at `REL_16_16` — cite freely.** Local blob hash against two directory listings taken this run (`src/include/access`, `src/backend/access/heap`, `src/backend/access/table`):

| file | blob | bytes |
|---|---|---:|
| `include/access/tableam.h` | `6c5b0f17` | 77,968 |
| `include/access/relscan.h` | `d03360ea` | 6,829 |
| `include/access/heaptoast.h` | `5c0a796f` | 4,899 |
| `include/access/heapam.h` | `edf8ec69` | 14,115 |
| `include/access/amapi.h` | `2d70c567` | 10,281 |
| `backend/access/table/tableam.c` | `771438c8` | 24,899 |
| `backend/access/table/tableamapi.c` | `d7798b6a` | 4,773 |
| `backend/access/heap/heapam_handler.c` | `5a17112c` | 76,500 |
| `backend/access/heap/heapam.c` | `52999bd0` | 342,774 |
| `backend/access/heap/heaptoast.c` | `5bf0ff4a` | 23,942 |
| `backend/access/index/indexam.c` | `715e91e2` | 29,900 |

`tableam.h` is the one file lesson 33 had to reason about as a one-hunk diff. That reasoning is moot at 16.16: it is the binary's own header, and **every line number in this entry, including those above L1922, is exact.**

GUC baseline, unchanged and deliberately so: `shared_buffers` 128 MB, `work_mem` 4 MB, `wal_level` `replica`, `data_checksums` off, `wal_log_hints` off. Nothing was `ALTER SYSTEM`-ed. One setting matters enough to put in a row of its own:

| `SHOW debug_assertions` | **`off`** |
|---|---|
| `pg_config --configure` | `'--enable-debug'`, and **no** `--enable-cassert` |

Hold on to that. §1.3 is about what it costs.

---

## §1 — The vtable: 45 slots, eleven groups, and a contract that compiles to nothing

### §1.1 The struct

`TableAmRoutine` is declared at `tableam.h` **L288–L875**. Strip the comments — two thirds of those 588 lines, and the real specification — and it is 45 function pointers plus a `NodeTag`:

```c
typedef struct TableAmRoutine
{
	/* this must be set to T_TableAmRoutine */
	NodeTag		type;
	...
} TableAmRoutine;                       /* tableam.h L288, L875 */
```

The groups, with the first slot of each at its exact line:

| # | group | slots | first slot | line |
|---:|---|---:|---|---:|
| 1 | slot type | 1 | `slot_callbacks` | L302 |
| 2 | sequential scan | 4 | `scan_begin` | L326 |
| 3 | TID-range scan | 2 | `scan_set_tidrange` | L370 |
| 4 | parallel scan | 3 | `parallelscan_estimate` | L391 |
| 5 | index fetch | 4 | `index_fetch_begin` | L422 |
| 6 | non-modifying single-tuple | 5 | `tuple_fetch_row_version` | L472 |
| 7 | modification | 8 | `tuple_insert` | L509 |
| 8 | DDL / bulk operations | 9 | `relation_set_new_filelocator` | L600 |
| 9 | size and planner | 4 | `relation_size` | L725 |
| 10 | bitmap scan | 2 | `scan_bitmap_next_block` | L812 |
| 11 | sample scan | 2 | `scan_sample_next_block` | L855 |
| | | **45** | | |

`heap` fills **44 of the 45**. The one it leaves `NULL` is `finish_bulk_insert` (L576), and `table_finish_bulk_insert` (`tableam.h` L1598) is written to expect that:

```c
static inline void
table_finish_bulk_insert(Relation rel, int options)
{
	/* optional callback */
	if (rel->rd_tableam && rel->rd_tableam->finish_bulk_insert)
		rel->rd_tableam->finish_bulk_insert(rel, options);
}
```

The whole of `heap`'s declaration is 58 lines of designated initialisers at `heapam_handler.c` **L2545–L2602**, and `heap_tableam_handler` (L2611) does nothing but `PG_RETURN_POINTER(&heapam_methods)`.

### §1.2 `GetTableAmRoutine` is the contract, and it is 39 `Assert`s

`tableamapi.c` is 159 lines, and 56 of them are the entire enforcement of "required callbacks":

```c
const TableAmRoutine *
GetTableAmRoutine(Oid amhandler)                      /* tableamapi.c L34 */
{
	datum = OidFunctionCall0(amhandler);
	routine = (TableAmRoutine *) DatumGetPointer(datum);

	if (routine == NULL || !IsA(routine, TableAmRoutine))
		elog(ERROR, "table access method handler %u did not return a TableAmRoutine struct",
			 amhandler);                              /* L43-L45 */

	Assert(routine->scan_begin != NULL);              /* L52  -- first of 39 */
	...
	Assert(routine->scan_sample_next_tuple != NULL);  /* L105 -- last of 39 */

	return routine;
}
```

39 names appear in those asserts. Two of them — `scan_bitmap_next_block` and `scan_bitmap_next_tuple` — appear only in a **pair-consistency** assert at L102–L103, which requires that they are both set or both `NULL`:

```c
	/* optional, but one callback implies presence of the other */
	Assert((routine->scan_bitmap_next_block == NULL) ==
		   (routine->scan_bitmap_next_tuple == NULL));
```

So the arithmetic is **45 = 37 mandatory + 2 optional-but-paired + 6 freely optional**, and the six are exactly the set that no assert mentions:

| freely optional slot | line | what happens if `NULL` |
|---|---:|---|
| `slot_callbacks` | L302 | nothing guards it; `table_slot_callbacks` dereferences it unconditionally |
| `scan_set_tidrange` | L370 | no TID-range scan; the planner's `TidRangeScan` path is simply not generated |
| `scan_getnextslot_tidrange` | L377 | as above, same pair |
| `finish_bulk_insert` | L576 | guarded by the `if` at L1600; `heap` itself leaves it `NULL` |
| `relation_toast_am` | L741 | guarded; no out-of-line storage |
| `relation_fetch_toast_slice` | L749 | guarded; no out-of-line storage |

Note the first row. `slot_callbacks` is the only slot that is neither asserted nor guarded, and §3 shows it is called on **every tuple** of a `COPY`.

One comment in that file is the design rather than the implementation:

```c
	/*
	 * Could be made optional, but would require throwing error during
	 * parse-analysis.
	 */
	Assert(routine->tuple_insert_speculative != NULL);   /* L74-L79 */
	Assert(routine->tuple_complete_speculative != NULL);
```

`INSERT ... ON CONFLICT` is mandatory for a table AM because making it optional would mean teaching the *parser* about access methods.

### §1.3 Measured: `debug_assertions = off`, so the contract is a comment

`Assert()` on a build configured without `--enable-cassert` expands to `((void)true)`. This image is built with `--enable-debug` and nothing else, and `SHOW debug_assertions` reports `off`. The 39 asserts in `GetTableAmRoutine` therefore compile to nothing at all on the binary every PostgreSQL user on Ubuntu is running.

What that is worth, measured. A second handler in the same extension, `tamnull_handler`, copies `*GetHeapamTableAmRoutine()` and sets exactly one mandatory slot to `NULL`:

```c
memcpy(&tt_null_methods, GetHeapamTableAmRoutine(), sizeof(TableAmRoutine));
tt_null_methods.scan_getnextslot = NULL;
```

```sql
CREATE TABLE ttnull (id int) USING tamnull;
-- CREATE TABLE
INSERT INTO ttnull SELECT g FROM generate_series(1,10) g;
-- INSERT 0 10
SELECT count(*) FROM ttnull;
-- server closed the connection unexpectedly
```

The server log:

```
LOG:  server process (PID 1971) was terminated by signal 11: Segmentation fault
DETAIL:  Failed process was running: SELECT count(*) FROM ttnull;
LOG:  terminating any other active server processes
LOG:  all server processes terminated; reinitializing
LOG:  database system was not properly shut down; automatic recovery in progress
LOG:  redo starts at 0/1540218
LOG:  redo done at 0/1D2DA420 system usage: CPU: user: 1.61 s, system: 0.23 s, elapsed: 1.86 s
LOG:  checkpoint complete: wrote 16385 buffers (100.0%); ... distance=456296 kB
```

Three things in that transcript matter.

1. **`CREATE TABLE` and `INSERT` both succeeded.** `tuple_insert` was present, so the AM was usable right up to the first sequential scan. A missing mandatory callback is not a load-time, catalog or DDL error; it is a latent `NULL` that fires the first time a query shape reaches that slot.
2. **The failure is `SIGSEGV`, not `ERROR`.** A `NULL` pointer called through `rel->rd_tableam->scan_getnextslot(...)` is an indirect jump to address 0, with no `ereport` in the path.
3. **The blast radius is the whole cluster** — every other backend terminated, 1.86 s of redo and a 456 MB end-of-recovery checkpoint on a 1 GB database.

So the honest statement of the contract on a production build is: *there is no contract.* `GetTableAmRoutine` validates the `NodeTag` and nothing else. The 39 asserts are a development aid for whoever ports an AM to a new major version — which is exactly what the comment above them says, and it is worth reading twice:

```c
	/*
	 * Assert that all required callbacks are present. That makes it a bit
	 * easier to keep AMs up to date, e.g. when forward porting them to a new
	 * major version.
	 */
```

"A bit easier." Nobody claimed more.

### §1.4 The shape of the whole interface

```mermaid
flowchart TB
    subgraph CALLERS["Callers (none of them know which AM)"]
        direction TB
        EX["executor nodes&nbsp;&mdash; nodeSeqscan, nodeIndexscan,<br/>nodeBitmapHeapscan, nodeSamplescan, nodeTidrangescan"]
        MT["nodeModifyTable, nodeLockRows"]
        DDL["commands&nbsp;&mdash; cluster.c, vacuum.c, analyze.c,<br/>indexcmds.c, tablecmds.c"]
        PL["planner&nbsp;&mdash; plancat.c estimate_rel_size"]
        TO["detoast.c&nbsp;&mdash; toast_fetch_datum"]
    end

    VT{{"TableAmRoutine&nbsp;&mdash; 45 slots<br/>tableam.h L288-L875"}}

    subgraph GROUPS["Eleven groups"]
        direction TB
        G1["1. slot_callbacks (1) &mdash; OPTIONAL, unguarded"]
        G2["2. seq scan (4) &mdash; all mandatory"]
        G3["3. tidrange (2) &mdash; optional pair"]
        G4["4. parallel scan (3) &mdash; all mandatory"]
        G5["5. index fetch (4) &mdash; all mandatory"]
        G6["6. single tuple (5) &mdash; all mandatory"]
        G7["7. modification (8) &mdash; 7 mandatory, finish_bulk_insert optional"]
        G8["8. DDL and bulk (9) &mdash; 7 mandatory, 2 toast slots optional"]
        G9["9. size and planner (4) &mdash; 3 mandatory"]
        G10["10. bitmap (2) &mdash; optional, paired"]
        G11["11. sample (2) &mdash; mandatory"]
    end

    HEAP["heapam_methods&nbsp;&mdash; 44 of 45 filled<br/>heapam_handler.c L2545-L2602"]
    GUARD["heap_getnext&nbsp;&mdash; heapam.c L1153<br/>rd_tableam must BE &amp;heapam_methods"]

    CALLERS --> VT
    VT --> GROUPS
    GROUPS --> HEAP
    HEAP -. "three DDL slots re-enter heap<br/>OUTSIDE the vtable" .-> GUARD
    GUARD == "any other pointer" ==> ERR["ERROR 0A000<br/>only heap AM is supported"]
```

That dotted edge is §2.

---

## §2 — The guard `heap` keeps for itself, and the three slots that trip it

### §2.1 `heap_getnext` tests pointer identity, not behaviour

`heap_getnext` is the pre-tableam entry point, and `heapam.c` **L1142–L1157** says plainly that it never went away:

```c
HeapTuple
heap_getnext(TableScanDesc sscan, ScanDirection direction)
{
	HeapScanDesc scan = (HeapScanDesc) sscan;

	/*
	 * This is still widely used directly, without going through table AM, so
	 * add a safety check.  It's possible we should, at a later point,
	 * downgrade this to an assert. The reason for checking the AM routine,
	 * rather than the AM oid, is that this allows to write regression tests
	 * that create another AM reusing the heap handler.
	 */
	if (unlikely(sscan->rs_rd->rd_tableam != GetHeapamTableAmRoutine()))
		ereport(ERROR,
				(errcode(ERRCODE_FEATURE_NOT_SUPPORTED),
				 errmsg_internal("only heap AM is supported")));
```

Read what that test is. It is not "is this relation's `relam` the `heap` OID". It is **"is this relation's routine pointer the same address as `&heapam_methods`"**. An AM whose handler returns `&heapam_methods` itself passes. An AM that `memcpy`s the identical 45 pointers into its own struct — a byte-for-byte copy with identical behaviour — fails.

`heap_getnext` has **34 direct callers** outside `heapam.c` — `pg_publication.c`, `aclchk.c`, `autovacuum.c`, `dbcommands.c`, `tablespace.c`, `tablecmds.c`, `indexcmds.c`, `cluster.c`, `vacuum.c`, `bootstrap.c` and more. Almost all scan catalogs, which are always `heap`, so the guard never fires for them. **Two are inside `heapam_handler.c` itself, and those are the ones that matter:**

| site | function | what calls it |
|---|---|---|
| `heapam_handler.c` L1329 | `heapam_index_build_range_scan` | `index_build` → `table_index_build_scan` → the AM's own `index_build_range_scan` slot |
| `heapam_handler.c` L1810 | `heapam_index_validate_scan` | `validate_index` → the AM's own `index_validate_scan` slot |

So `heap`'s implementation of two of its own vtable slots re-enters `heap` **through the non-vtable door**, and the door checks the caller's badge.

### §2.2 Measured: a byte-identical copy of `heap` cannot build an index or a TOAST table

An extension, `tamtrace`, whose handler is:

```c
memcpy(&tt_methods, GetHeapamTableAmRoutine(), sizeof(TableAmRoutine));
/* then replace 41 slots with wrappers that call H()->same_slot(...) */
```

registered with `CREATE ACCESS METHOD tamtrace TYPE TABLE HANDLER tamtrace_handler;`. Before the workaround in §2.3 was added, three statements failed and the rest worked:

```
postgres=# CREATE TABLE ttx (id int) USING tamtrace;
CREATE TABLE
postgres=# INSERT INTO ttx SELECT g FROM generate_series(1,100) g;
INSERT 0 100
postgres=# SELECT count(*) FROM ttx;
 count
-------
   100
postgres=# CREATE INDEX ttx_i ON ttx(id);
ERROR:  only heap AM is supported
postgres=# CREATE TABLE ttz (id int, pad text) USING tamtrace;
ERROR:  only heap AM is supported
postgres=# VACUUM ttx;
VACUUM
```

With `log_error_verbosity = verbose` the log pins it exactly:

```
ERROR:  0A000: only heap AM is supported
LOCATION:  heap_getnext, heapam.c:1154
STATEMENT:  CREATE TABLE ttz2 (id int, pad text) USING tamtrace;
```

`CREATE INDEX` is obvious once §2.1 is read. **`CREATE TABLE` with a `text` column is not**, and the reason is a three-line function:

```c
static Oid
heapam_relation_toast_am(Relation rel)          /* heapam_handler.c L2085 */
{
	return rel->rd_rel->relam;
}
```

`heap`'s answer to "what access method should this table's TOAST table use" is **"mine, whatever mine happens to be"** — it reads the *relation's* `relam`, not `HEAP_TABLE_AM_OID`. So a table on a custom AM gets a TOAST table on that same custom AM, and building the TOAST table's index walks straight into the guard. Confirmed on the working build:

```sql
SELECT t.relname AS toastrel, a.amname AS toast_am
  FROM pg_class c JOIN pg_class t ON t.oid = c.reltoastrelid
                  JOIN pg_am a ON a.oid = t.relam
 WHERE c.relname = 'tt1';
```
```
    toastrel    | toast_am
----------------+----------
 pg_toast_16422 | tamtrace
```

That is a load-bearing detail for anyone writing a columnar AM: **your AM will be asked to store your own TOAST chunks** unless `relation_toast_am` returns something else. It is also why `VACUUM` on one such table calls `relation_vacuum` **twice** (§3, arm K) — once for the table, once for the TOAST table that shares its AM.

### §2.3 The one-line workaround, and what it proves

The fix is to lend `heap` its own identity for the duration of the call:

```c
static double
tt_ibrs(Relation t, Relation i, struct IndexInfo *ii, bool a, bool v, bool p,
        BlockNumber sb, BlockNumber nb, IndexBuildCallback cb, void *st,
        TableScanDesc scan)
{
    const TableAmRoutine *save = t->rd_tableam;
    double  res;
    tick(C_IBRS);
    t->rd_tableam = GetHeapamTableAmRoutine();
    PG_TRY();
    { res = H()->index_build_range_scan(t,i,ii,a,v,p,sb,nb,cb,st,scan); }
    PG_FINALLY();
    { t->rd_tableam = save; }
    PG_END_TRY();
    return res;
}
```

Three slots need it — `index_build_range_scan`, `index_validate_scan`, `relation_copy_for_cluster` — after which `CREATE INDEX`, `CREATE INDEX CONCURRENTLY`, `CLUSTER`, `TRUNCATE` and `CREATE TABLE ... text` all work and the 100,000-row fixture builds in one statement.

What it proves is worth carrying: **the guard is not a capability check.** It does not ask whether the AM stores tuples in 8 kB blocks with 6-byte `ItemPointer`s; it asks whether the AM *is* `heap`. A real non-heap AM cannot borrow the identity — borrowing it means `heap_getnext` then reads the relation as a heap — so it must write its own `index_build_range_scan` from scratch, which is why that callback and `index_validate_scan` are two of the longest in the interface (`heapam_index_build_range_scan` runs L1562–L1753) and why every third-party table AM reimplements them.

---

## §3 — What each SQL shape actually calls

41 of the 45 slots in `tamtrace` are wrappers that increment a per-backend counter, record the order of first call, and delegate. `tamtrace_reset()` zeroes them; `tamtrace_report()` returns `(callback, calls, first_seq)` for every slot with a non-zero count. One psql session is one backend, so each arm below is `reset` → one statement → `report`.

Fixture: `tt1 (id int, k int, pad text) USING tamtrace`, 100,000 rows, **1,031 blocks**, one btree on `k`, `VACUUM ANALYZE`-d. `max_parallel_workers_per_gather = 0` unless stated.

### §3.1 The read paths

| arm | statement | callbacks, in first-call order |
|---|---|---|
| **A** | `SELECT count(*)` on an all-visible table | `relation_estimate_size` 1 → `relation_size` 1 → `slot_callbacks` 1 → `index_fetch_begin` 1 → `index_fetch_reset` 2 → `index_fetch_end` 1 |
| **A2** | `SELECT count(*)`, true `Seq Scan` | `relation_estimate_size` 1 → `relation_size` 2 → `slot_callbacks` 1 → `scan_begin` 1 → **`scan_getnextslot` 101,001** → `scan_end` 1 |
| **B** | `SELECT count(id) WHERE k = 7`, `Index Scan` | … → `index_fetch_begin` 1 → `index_fetch_reset` 2 → **`index_fetch_tuple` 100** → `index_fetch_end` 1 |
| **C** | `SELECT count(id) WHERE k < 20`, `Bitmap Heap Scan` | … → `scan_begin` 1 → **`scan_bitmap_next_block` 120** → **`scan_bitmap_next_tuple` 2,120** → `scan_end` 1 |
| **D** | `TABLESAMPLE SYSTEM (1)` | … → `scan_begin` 1 → **`scan_sample_next_block` 12** → **`scan_sample_next_tuple` 1,078** → `scan_end` 1 |
| **N** | `WHERE ctid >= '(0,1)' AND ctid < '(5,1)'` | … → `scan_begin` 1 → **`scan_set_tidrange` 1** → **`scan_getnextslot_tidrange` 486** → `scan_end` 1 |
| **M** | `EXPLAIN` (no `ANALYZE`) | `relation_estimate_size` 1 → `relation_size` 2 → `slot_callbacks` 1 → **`scan_begin` 1 → `scan_end` 1** |

Five readings.

**Arm A is the visibility map, priced.** `count(*)` on the freshly vacuumed table took an `Index Only Scan`, and the table AM was **opened and closed without ever being asked for a tuple**: `index_fetch_begin` 1, `index_fetch_reset` 2, `index_fetch_end` 1, `index_fetch_tuple` **zero**. Every one of the 100,000 index entries was satisfied from `_bt_` tuples plus an all-visible VM bit. Arm **O** is the same query shape after 1,000 more rows had dirtied the VM: `index_fetch_tuple` **101,000** — one heap fetch per index entry. Same plan node, same callback set, and the difference between zero table-AM tuple fetches and one per row is a bit in a fork the AM does not even own.

**Arm M: `EXPLAIN` without `ANALYZE` still calls `scan_begin` and `scan_end`.** `ExecutorStart` runs `ExecInitNode` for the whole plan tree even when `EXEC_FLAG_EXPLAIN_ONLY` is set, and `ExecInitBitmapHeapScan` calls `table_beginscan_bm` in the init phase. So a plain `EXPLAIN` constructs and destroys a scan descriptor in your AM. For `heap` that is a `palloc` and a `pfree`. For an AM whose `scan_begin` opens a remote file or allocates a column cache, a bare `EXPLAIN` is not free, and nothing in the plan output says so.

**Arms C and D are the optional pairs doing real work**, and the counts are the shape of the pair: `next_block` per *page* (120 pages for 2,000 matching rows; 12 for the 1 % sample), `next_tuple` per *tuple plus one terminating call per block* (2,120 = 2,000 + 120; 1,078 = 1,067 + 12 minus one sampled page that yielded nothing). That +1-per-block is how the executor learns a block is exhausted.

**`relation_size` is called twice for most scans and once for index-only ones**, because `table_block_relation_estimate_size` calls it in the planner and `initscan` calls it again at execution start to set `rs_nblocks`. The AM is asked how big the table is at plan time and again at run time, and nothing promises the two answers agree.

### §3.2 The write paths

| arm | statement | callbacks, in first-call order |
|---|---|---|
| **E** | single-row `INSERT` | `slot_callbacks` 1 → **`tuple_insert` 1** |
| **F** | `COPY` 1,000 rows in | **`slot_callbacks` 1,000** → **`multi_insert` 1** |
| **G** | `UPDATE` 1 row (seq scan to find it) | … `scan_getnextslot` 101,002 → **`tuple_fetch_row_version` 1** → **`tuple_update` 1** → `scan_end` 1 |
| **H** | `DELETE` 1 row | … `scan_getnextslot` 101,002 → **`tuple_delete` 1** → `scan_end` 1 |
| **I** | `SELECT … FOR UPDATE` 1 row | … `index_fetch_tuple` 1 → **`tuple_lock` 1** → `index_fetch_end` 1 |
| **P** | `INSERT … ON CONFLICT DO NOTHING`, **no** conflict | `slot_callbacks` 2 → `index_fetch_begin` 1 → `index_fetch_reset` 2 → `index_fetch_end` 1 → **`tuple_insert_speculative` 1** → `relation_size` 1 → **`tuple_complete_speculative` 1** |
| **Q** | the same statement, **conflicting** | `slot_callbacks` 3 → `index_fetch_begin` 1 → `index_fetch_reset` 1 → **`index_fetch_tuple` 1** → `index_fetch_end` 1 — **and nothing else** |
| **Q2** | `ON CONFLICT DO UPDATE`, conflicting | … `index_fetch_tuple` 1 → **`tuple_lock` 1** → **`tuple_update` 1** |

Three readings.

**`COPY` calls `slot_callbacks` once per row and `multi_insert` once per batch.** 1,000 : 1. `slot_callbacks` is the slot with no assert and no `NULL` guard, and it is the hottest slot in the bulk-load path. An AM whose `slot_callbacks` does anything but `return &TTSOpsSomething` pays for it a thousand times per `COPY` batch.

**`INSERT … ON CONFLICT` reaches the speculative slots only when there is no conflict.** Arm P calls `tuple_insert_speculative` and `tuple_complete_speculative` and never calls `tuple_insert`; arm Q — the same statement, now conflicting — calls **neither**, because the arbiter-index pre-check found the row and the executor returned before attempting an insert at all. So the two slots §1.2 calls mandatory-because-of-the-parser are, in the common conflicting case, not called at all. The happy path is the expensive one.

**`UPDATE` calls `tuple_fetch_row_version` and `DELETE` does not.** Both arms scanned the same 101,002 tuples to find one row. `tuple_update` needs the old version's full tuple to build the new one and to decide HOT-eligibility; `tuple_delete` needs only the TID. One extra mandatory slot, used by exactly one statement type.

### §3.3 The DDL and maintenance paths

| arm | statement | callbacks, in first-call order |
|---|---|---|
| **J** | `ANALYZE tt1` | `relation_size` 3 → `scan_begin` 1 → `slot_callbacks` 1 → **`scan_analyze_next_block` 1,037** → **`scan_analyze_next_tuple` 102,037** → `scan_end` 1 |
| **K** | `VACUUM tt1` | **`relation_vacuum` 2** → `relation_size` 2 |
| **S** | `CREATE INDEX tt1_id2` | `relation_estimate_size` 1 → `relation_size` 3 → **`parallelscan_estimate` 1 → `parallelscan_initialize` 1** → `scan_begin` 1 → **`index_build_range_scan` 1** |
| **T** | `CREATE INDEX CONCURRENTLY` | as S, plus **`index_validate_scan` 1** |
| **L** | `CLUSTER tt1 USING tt1_k` | **`relation_set_new_filelocator` 2** → `relation_needs_toast_table` 1 → **`relation_toast_am` 1** → `relation_estimate_size` 3 → `relation_size` 6 → **`index_build_range_scan` 2** → **`relation_copy_for_cluster` 1** → `parallelscan_estimate` 1 → `parallelscan_initialize` 1 → `scan_begin` 1 |
| **U** | `TRUNCATE ttc` | **`relation_set_new_filelocator` 1** → `relation_estimate_size` 1 → `relation_size` 1 → **`index_build_range_scan` 1** |

**Arm K is §2.2's TOAST inheritance showing up as a count.** `VACUUM tt1` calls `relation_vacuum` **twice** — once for `tt1`, once for `pg_toast_16422`, which is on the same AM because `heapam_relation_toast_am` said so.

**Arm J's 102,037 : 1,037 is the sampler's contract.** `ANALYZE` asks for a block, then asks repeatedly for tuples in it until the AM says no. The ratio is (rows + one terminating call per block), same shape as the bitmap and sample arms.

**Arms S and T call the parallel-scan slots even with `max_parallel_workers_per_gather = 0`.** That GUC governs `Gather`, not index builds; `max_parallel_maintenance_workers` is 2 and `plan_create_index_workers` found the 1,031-block table eligible. The slots lesson 34 handed over are reached by `CREATE INDEX` before any `SELECT` reaches them.

**Arm U: `TRUNCATE` rebuilds every index.** `relation_set_new_filelocator` once for the new empty file, then `index_build_range_scan` once — on an empty relation, to rebuild the primary key. The AM is asked to scan zero rows, and it must answer correctly.

**`relation_nontransactional_truncate` was never called in any arm.** It is mandatory, and `TRUNCATE` does not use it: `TRUNCATE` creates a new relfilelocator instead. The slot exists for `heap_truncate_one_rel`'s non-transactional path and for recovery.

---

## §4 — The parallel-scan slots, and the chunk ladder made visible

This section pays lesson 34's first debt. Lesson 34 named `parallelscan_estimate`, `parallelscan_initialize` and `parallelscan_reinitialize` and read none of them, and left `heap_parallelscan_nextpage` / `ParallelBlockTableScanDesc` entirely unread.

### §4.1 The three slots are 20 lines of `heap` and 40 bytes of DSM

`heap` does not implement them at all. It points all three at generic helpers in `tableam.c`:

```c
	.parallelscan_estimate = table_block_parallelscan_estimate,      /* heapam_handler.c L2558 */
	.parallelscan_initialize = table_block_parallelscan_initialize,
	.parallelscan_reinitialize = table_block_parallelscan_reinitialize,
```

| helper | line | body |
|---|---:|---|
| `table_block_parallelscan_estimate` | `tableam.c` L392 | `return sizeof(ParallelBlockTableScanDescData);` |
| `table_block_parallelscan_initialize` | L398 | set `phs_relid`, `phs_nblocks` from `RelationGetNumberOfBlocks`, `SpinLockInit(&phs_mutex)`, `phs_startblock = InvalidBlockNumber`, `pg_atomic_init_u64(&phs_nallocated, 0)` |
| `table_block_parallelscan_reinitialize` | L416 | `pg_atomic_write_u64(&pbscan->phs_nallocated, 0)` — four lines, and it is the whole of rescan support |

Logged from inside the AM:

```
tamtrace parallelscan_estimate    pid=1529 rel=ttp1 bytes=40
tamtrace parallelscan_initialize  pid=1529 nblocks=4095 bytes=40
tamtrace parallelscan_estimate    pid=1529 rel=ttp2 bytes=40
tamtrace parallelscan_initialize  pid=1529 nblocks=4096 bytes=40
tamtrace parallelscan_estimate    pid=1529 rel=ttp3 bytes=40
tamtrace parallelscan_initialize  pid=1529 nblocks=6144 bytes=40
```

**40 bytes.** Sixteen for `ParallelTableScanDescData` (`relscan.h` L63–L69: `Oid phs_relid`, two `bool`s, `Size phs_snapshot_off`), twenty-four for the block layer (`relscan.h` L75–L84: `BlockNumber phs_nblocks`, `slock_t phs_mutex`, `BlockNumber phs_startblock`, `pg_atomic_uint64 phs_nallocated`). That 40 bytes, plus a serialised snapshot, is the entire shared state of a parallel sequential scan over any size of table. Lesson 34 measured the tuple queue at 65,536 bytes per worker; the *scan* costs 40 bytes total.

Note which `pid` emitted every line: the **leader**. The three slots are called once each, in the leader, during `ExecInitParallelPlan`. Workers never call them; they attach to the 40 bytes the leader initialised.

### §4.2 The chunk formula

The anti-skew mechanism is not in the vtable. It is `table_block_parallelscan_nextpage` (`tableam.c` L501), which `heap_getnextslot` reaches by a **direct C call**, not through `rd_tableam`. Its comment is 40 lines and the operative part is this:

```c
	pbscanwork->phsw_chunk_size = pg_nextpower2_32(Max(pbscan->phs_nblocks /
													   PARALLEL_SEQSCAN_NCHUNKS, 1));
	pbscanwork->phsw_chunk_size = Min(pbscanwork->phsw_chunk_size,
									  PARALLEL_SEQSCAN_MAX_CHUNK_SIZE);
```
*(`table_block_parallelscan_startblock_init`, `tableam.c` L431–L460)*

with three constants at `tableam.c` L41/L43/L45:

| constant | value | role |
|---|---:|---|
| `PARALLEL_SEQSCAN_NCHUNKS` | 2048 | target number of chunks for the whole relation |
| `PARALLEL_SEQSCAN_RAMPDOWN_CHUNKS` | 64 | chunks left when the halving starts |
| `PARALLEL_SEQSCAN_MAX_CHUNK_SIZE` | 8192 | cap, 64 MB of blocks |

So **`chunk = min(nextpow2(max(⌊nblocks / 2048⌋, 1)), 8192)`**, a closed-form function of one catalog number, exactly the shape lesson 34's "two-way ladder sweep" gift described. Computed before measuring:

| `nblocks` ≥ | chunk size | relation size at the boundary |
|---:|---:|---:|
| 1 | 1 | — |
| 4,096 | 2 | 32 MB |
| 6,144 | 4 | 48 MB |
| 10,240 | 8 | 80 MB |
| 18,432 | 16 | 144 MB |
| 34,816 | 32 | 272 MB |
| 67,584 | 64 | 528 MB |
| 133,120 | 128 | 1,040 MB |

And the allocation itself (`tableam.c` L554–L592):

```c
	if (pbscanwork->phsw_chunk_remaining > 0)
	{
		nallocated = ++pbscanwork->phsw_nallocated;
		pbscanwork->phsw_chunk_remaining--;
	}
	else
	{
		if (pbscanwork->phsw_chunk_size > 1 &&
			pbscanwork->phsw_nallocated > pbscan->phs_nblocks -
			(pbscanwork->phsw_chunk_size * PARALLEL_SEQSCAN_RAMPDOWN_CHUNKS))
			pbscanwork->phsw_chunk_size >>= 1;

		nallocated = pbscanwork->phsw_nallocated =
			pg_atomic_fetch_add_u64(&pbscan->phs_nallocated,
									pbscanwork->phsw_chunk_size);

		pbscanwork->phsw_chunk_remaining = pbscanwork->phsw_chunk_size - 1;
	}

	if (nallocated >= pbscan->phs_nblocks)
		page = InvalidBlockNumber;
	else
		page = (nallocated + pbscan->phs_startblock) % pbscan->phs_nblocks;
```

One `pg_atomic_fetch_add_u64` **per chunk**, not per block. That is the whole reason the chunk exists: at chunk 128 the shared cacheline is touched once for every 128 blocks read.

```mermaid
flowchart LR
    subgraph SHARED["DSM&nbsp;&mdash; 40 bytes, relscan.h L75-L84"]
        direction TB
        NB["phs_nblocks&nbsp;&mdash; BlockNumber"]
        MU["phs_mutex&nbsp;&mdash; slock_t, startblock only"]
        SB["phs_startblock&nbsp;&mdash; BlockNumber"]
        NA{{"phs_nallocated&nbsp;&mdash; pg_atomic_uint64<br/>64-bit because it OVERSHOOTS nblocks"}}
    end

    subgraph W0["leader&nbsp;&mdash; private ParallelBlockTableScanWorkerData"]
        direction TB
        A0["phsw_chunk_size&nbsp;&mdash; set once at startblock_init"]
        B0["phsw_chunk_remaining"]
        C0["phsw_nallocated"]
    end
    subgraph W1["worker 1&nbsp;&mdash; same three fields"]
        direction TB
        A1["phsw_chunk_size"]
    end
    subgraph W2["worker 2&nbsp;&mdash; same three fields"]
        direction TB
        A2["phsw_chunk_size"]
    end

    W0 -- "fetch_add(chunk_size) ONLY when remaining hits 0" --> NA
    W1 -- "fetch_add(chunk_size)" --> NA
    W2 -- "fetch_add(chunk_size)" --> NA
    NA -- "page = (nallocated + startblock) mod nblocks" --> OUT["BlockNumber, or InvalidBlockNumber<br/>when nallocated &ge; nblocks"]
    NB -. "chunk = min(nextpow2(max(nblocks div 2048, 1)), 8192)" .-> A0
```

### §4.3 Measured: the ladder, the rampdown, and the leader's head start

A `static bool` in the extension does not reach a parallel worker — a worker is a fresh process — so the block trace is driven by a `PGC_USERSET` custom GUC, which does reach it, because `ParallelWorkerMain` restores the leader's GUC state before running the plan (lesson 34 §3). The AM's `scan_getnextslot` wrapper logs one line per block transition, tagged with `MyProcPid`:

```c
BlockNumber b = ItemPointerGetBlockNumberNoCheck(&slot->tts_tid);
if (b != tt_lastblk) { elog(LOG, "tamtrace blk pid=%d blk=%u", MyProcPid, b); tt_lastblk = b; }
```

Three fixtures, each built to an **exact** page count with a `char(1000)` column (7 rows per 8,192-byte page, exact on the first attempt): `ttp1` 4,095 blocks, `ttp2` 4,096 blocks, `ttp3` 6,144 blocks. `max_parallel_workers_per_gather = 2`, `parallel_setup_cost = 0`, `parallel_tuple_cost = 0`, `min_parallel_table_scan_size = 1MB`. Run-lengths are computed per process over its own sorted block list.

| fixture | blocks | predicted chunk | processes | blocks seen, total | per-process split |
|---|---:|---:|---:|---:|---|
| `ttp1` | 4,095 | **1** | 3 | **4,095** | 1,395 / 2,265 / 435 |
| `ttp2` | 4,096 | **2** | 3 | **4,096** | 2,842 / 869 / 385 |
| `ttp3` | 6,144 | **4** | 3 | **6,144** | 1,691 / 3,000 / 1,453 |

**Every block appears exactly once.** 4,095, 4,096 and 6,144 lines for 4,095, 4,096 and 6,144 blocks — the `phs_nallocated` atomic hands out each block to exactly one process, verified by count rather than by argument.

The run-length histograms:

| fixture | predicted chunk | 1 | 2 | 3 | 4 | 5 | 6 | 8 | 10 | 12 | 14 | long runs |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `ttp1` (4,095) | **1** | **1,984** | 318 | 20 | 8 | 2 | 2 | 1 | | | | 26, 618, 709 |
| `ttp2` (4,096) | **2** | 101 | **836** | 1 | 91 | | 9 | 8 | 2 | 1 | 1 | 58, 268, 468, 998 |
| `ttp3` (6,144) | **4** | 96 | 58 | 3 | **1,221** | 1 | 1 | 41 | | | 1 | 236, 452 |

Read the three bold cells. **One block of difference in relation size — 4,095 against 4,096 — flips the dominant run length from 1 to 2.** That is `⌊nblocks/2048⌋` going from 1 to 2 and `pg_nextpower2_32` rounding it to 2, and it is the two-point probe that closes the formula. `ttp3` at 6,144 blocks is the next rung, dominant run **4**, with **zero** runs of length 2 or 1 in the body of the scan.

The secondary peaks are the rampdown, predicted before they were counted:

| fixture | chunk | first halving when `nallocated >` | blocks affected | predicted small runs | measured |
|---|---:|---:|---:|---|---|
| `ttp1` | 1 | — (`chunk_size > 1` fails) | 0 | none | none to find |
| `ttp2` | 2 | 4,096 − 2·64 = **3,968** | last **128** | ~128 blocks at chunk 1 | **101 runs of 1** |
| `ttp3` | 4 | 6,144 − 4·64 = **5,888** | last **256** | ~128 at chunk 2, then ~128 at chunk 1 | **58 runs of 2, 96 runs of 1** |

The 4 → 2 → 1 halving is visible in `ttp3`'s histogram as two separate small-run populations, in the proportions `>>= 1` predicts. The runs of 4 in `ttp2` and 8 in `ttp3` are two adjacent chunks landing consecutively for the same process — expected, and bounded by the chunk count.

**The long runs are the worker launch latency, and they are at the front of the scan:**

| fixture | first block seen by leader | by worker 1 | by worker 2 | leader's solo prefix |
|---|---:|---:|---:|---:|
| `ttp1` | 0 | 618 | 1,789 | **618 blocks** |
| `ttp2` | 0 | 998 | 3,324 | **998 blocks** |
| `ttp3` | 0 | 452 | 688 | **452 blocks** |

The leader begins scanning the moment `ExecGather` has launched the workers and does not wait for them. On `ttp2` it had read **998 of 4,096 blocks — 24 % of the table — before the first worker touched a page**, and worker 2 did not arrive until block 3,324, by which point 81 % of the scan was gone. That is `ExecGather`'s `gather_getnext` preferring a worker tuple but falling back to its own `ExecProcNode` (lesson 34 §5.1) made visible as block addresses. On a 2-vCPU box it is also most of the reason lesson 34's measured speedups fell so far short of the worker count.

---

## §5 — TOAST crosses the table AM twice, and the second crossing has a factor of two

### §5.1 The two hops

A TOAST read does not go through the vtable once. It goes through it on the **main** relation to start the fetch, and then through it on the **TOAST** relation, once per chunk, because `heap_fetch_toast_slice` reads chunks with an ordinary index scan:

```c
	init_toast_snapshot(&SnapshotToast);          /* heaptoast.c L701 */
	...
	while ((ttup = systable_getnext_ordered(toastscan, ForwardScanDirection)) != NULL)
	{                                             /* heaptoast.c L711 */
```

```mermaid
flowchart LR
    Q["SELECT md5(big) FROM ttt2"] --> SS["Seq Scan on ttt2<br/>scan_getnextslot"]
    SS --> DT["detoast.c toast_fetch_datum"]
    DT -- "hop 1&nbsp;&mdash; ONE call per value" --> FS["ttt2 AM<br/>relation_fetch_toast_slice"]
    FS --> HT["heap_fetch_toast_slice<br/>heaptoast.c L701-L711"]
    HT --> TSC["systable_getnext_ordered<br/>over pg_toast index"]
    TSC -- "hop 2&nbsp;&mdash; TWO calls per 1996-byte chunk" --> IFT["pg_toast AM<br/>index_fetch_tuple"]
    IFT --> HIF{{"heapam_index_fetch_tuple<br/>heapam_handler.c L111-L170"}}
    HIF -- "L159: call_again = NOT IsMVCCSnapshot(snapshot)" --> CA["SnapshotToast is SNAPSHOT_TOAST,<br/>so call_again is TRUE&nbsp;&rArr; one extra call"]
```

### §5.2 Measured: `index_fetch_tuple = 2 × ⌈len / 1996⌉`, exactly

`TOAST_MAX_CHUNK_SIZE` is 1,996 bytes on a stock 8 kB-block build (`heaptoast.h` L80–L84, `EXTERN_TUPLES_PER_PAGE` 4). Four values of incompressible text in a `tamtrace` table, each read in full with `md5(big)`:

| logical length | stored size | predicted chunks | `relation_fetch_toast_slice` | `index_fetch_tuple` | ratio |
|---:|---:|---:|---:|---:|---:|
| 3,200 | 3,200 | 2 | **1** | **4** | 2.0 |
| 6,400 | 6,400 | 4 | **1** | **8** | 2.0 |
| 16,000 | 16,000 | 9 | **1** | **18** | 2.0 |
| 64,000 | 64,000 | 33 | **1** | **66** | 2.0 |

And a slice read of the same 64,000-byte value — `substr(big, 1, 10)` — needs one chunk and produces **`index_fetch_tuple` 2**, which is the law at its smallest. So `relation_fetch_toast_slice` is called once per value regardless of size, and `index_fetch_tuple` is called exactly twice per chunk.

**Why twice.** `index_getnext_slot` (`indexam.c` L670–L692) calls `index_fetch_heap` once per TID returned by `index_getnext_tid`, which predicts *one*. The extra call comes from this line in `heap`'s own index-fetch callback:

```c
	if (got_heap_tuple)
	{
		/*
		 * Only in a non-MVCC snapshot can more than one member of the HOT
		 * chain be visible.
		 */
		*call_again = !IsMVCCSnapshot(snapshot);       /* heapam_handler.c L159 */
```

and `index_getnext_slot`'s loop re-enters `index_fetch_heap` without a new TID whenever `xs_heap_continue` is set. **TOAST chunks are read under `SnapshotToast`, which is `SNAPSHOT_TOAST` and therefore not an MVCC snapshot**, so `call_again` is set `true` for every single chunk, the loop calls back in, `heap_hot_search_buffer` finds no further HOT-chain member, and the second call returns `false`. One wasted buffer lookup per TOAST chunk, 66 of them for a 64 kB value, on a snapshot type that can never have a HOT chain in the first place because TOAST chunks are never updated.

### §5.3 A trap that cost the first attempt

The first TOAST fixture used `repeat('t', 60000)`. The table had a TOAST relation, `length(big)` returned 60,000 — and `relation_fetch_toast_slice` was never called:

```
 stored_size | logical_len | toastbytes
-------------+-------------+------------
         697 |       60000 |          0
```

**pglz compressed 60,000 identical bytes to 697 and the datum stayed inline.** The threshold that matters is `pg_column_size`, not `length`. This is volume 2 trap (59) — `index_form_tuple` compressing a wide index key — biting on the heap/TOAST side instead, and the fix is the same: build the value from `string_agg(md5(...))` so it does not compress. Recorded as trap (79).

---

## §6 — What a different table AM must supply, and what it cannot change

### §6.1 The block assumption is in the helpers, not the interface

Three of `heap`'s 44 slots point at generic helpers whose names begin `table_block_`:

| slot | helper | line | assumption it bakes in |
|---|---|---:|---|
| `relation_size` | `table_block_relation_size` | `tableam.h` L2097 | storage is `smgr` forks of 8 kB blocks |
| `relation_estimate_size` | `table_block_relation_estimate_size` | L2098 | pages × tuples-per-page is the cost model's input |
| `parallelscan_*` | `table_block_parallelscan_*` | L2079–L2087 | work divides into contiguous `BlockNumber` ranges |

A columnar or remote AM may legitimately implement all three itself, and the interface permits it. What the interface does **not** permit is changing the address of a row. `ItemPointerData` is six bytes — a 4-byte `BlockIdData` and a 2-byte `OffsetNumber` — and it is the type of `IndexTupleData.t_tid`, of `TupleTableSlot.tts_tid`, of the `ctid` system column, and of every argument in the index-fetch and single-tuple groups. `table_block_parallelscan_startblock_init` even asserts the width statically:

```c
	StaticAssertStmt(MaxBlockNumber <= 0xFFFFFFFE,
					 "pg_nextpower2_32 may be too small for non-standard BlockNumber width");
```

So an AM may invent its own meaning for those 48 bits, and `tuple_tid_valid` exists precisely so it can police them — but it gets 48 bits, every index in the system stores them verbatim, and `heap` reads them as `(block, offset)`.

### §6.2 The inherited `tts_tid` item: taken, and closed

The item carried since lesson 32 was whether `tts_tid` is maintained by the slot layer or by the AM. Arms E through H answer it from the comment that governs `tuple_insert` (`tableam.h` L1396–L1401):

```
 * On return the slot's tts_tid and tts_tableOid are updated to reflect the
 * insertion. But note that any toasting of fields within the slot is NOT
 * reflected in the slots contents.
```

**`tts_tid` is the AM's output parameter, not the slot layer's field.** The slot layer owns the *representation* — which `TupleTableSlotOps` to use, which is what `slot_callbacks` answers — and the AM owns the *value*. §4.3's block trace is the proof in the other direction: reading `slot->tts_tid` after `scan_getnextslot` returned gave a correct block number for 14,335 blocks across three processes, so the AM had written it on every single call. **Item closed; nothing is handed to the capstone.**

### §6.3 Lesson 34's second debt: the one byte an index AM declares

`IndexAmRoutine.amparallelvacuumoptions` is a `uint8` at `amapi.h` **L254**, and `vacuum.h` L41–L65 defines its four legal states:

| flag | value | meaning |
|---|---:|---|
| `VACUUM_OPTION_NO_PARALLEL` | 0 | never participate |
| `VACUUM_OPTION_PARALLEL_BULKDEL` | 1 | `ambulkdelete` may run in a worker |
| `VACUUM_OPTION_PARALLEL_COND_CLEANUP` | 2 | `amvacuumcleanup` may, if there was no bulkdelete |
| `VACUUM_OPTION_PARALLEL_CLEANUP` | 4 | `amvacuumcleanup` may, always |
| `VACUUM_OPTION_MAX_VALID_VALUE` | 7 | `(1 << 3) - 1` |

Every in-tree index AM, with the line that sets it:

| AM | file:line | value | byte |
|---|---|---|---:|
| btree | `nbtree.c` L118 | `BULKDEL \| COND_CLEANUP` | **3** |
| gist | `gist.c` L82 | `BULKDEL \| COND_CLEANUP` | **3** |
| spgist | `spgutils.c` L66 | `BULKDEL \| COND_CLEANUP` | **3** |
| gin | `ginutil.c` L60 | `BULKDEL \| CLEANUP` | **5** |
| hash | `hash.c` L79 | `BULKDEL` | **1** |
| brin | `brin.c` L113 | `CLEANUP` | **4** |

`vacuumparallel.c` reads it at three sites — L334, L538 and L917 — and the assert next to the first of them is the rule the table above obeys:

```c
		Assert(((vacoptions & VACUUM_OPTION_PARALLEL_CLEANUP) == 0) ||
			   ((vacoptions & VACUUM_OPTION_PARALLEL_COND_CLEANUP) == 0));
```

`CLEANUP` and `COND_CLEANUP` are mutually exclusive, and the split across the six AMs is exactly the structural difference lesson 34 measured from the outside: **brin declares `CLEANUP` only and no `BULKDEL`**, because a brin summary is rebuilt rather than scanned for dead TIDs — which is why lesson 34's two-block partial index failed to *count* toward the worker total. The byte explains that measurement, and this is the last of lesson 34's debts.

---

## Hands-On

Everything in §3 to §5 comes from one 300-line extension. Build it; it takes about four minutes and it is the only way to see a table AM from the caller's side.

**1. Install the server headers and a compiler** (the package is not in the image):

```bash
pg_ctlcluster 16 main start
apt-get update -qq
apt-get install -y postgresql-server-dev-16 build-essential
psql -V && su postgres -c "psql -tAc 'show debug_assertions'"   # expect 16.16 and off
```

**2. The extension.** Four files in one directory. The core is a handler that copies `heap`'s routine and replaces slots with counting wrappers:

```c
static const TableAmRoutine *H(void) { return GetHeapamTableAmRoutine(); }

static bool tt_scan_getnextslot(TableScanDesc s, ScanDirection d, TupleTableSlot *slot)
{
    bool ok;
    tick(C_GETNEXTSLOT);
    ok = H()->scan_getnextslot(s, d, slot);
    if (ok && tt_blocktrace)
    {
        BlockNumber b = ItemPointerGetBlockNumberNoCheck(&slot->tts_tid);
        if (b != tt_lastblk) { elog(LOG, "tamtrace blk pid=%d blk=%u", MyProcPid, b); tt_lastblk = b; }
    }
    return ok;
}

static void tt_init(void)
{
    memcpy(&tt_methods, GetHeapamTableAmRoutine(), sizeof(TableAmRoutine));
    tt_methods.scan_getnextslot = tt_scan_getnextslot;   /* ... 40 more ... */
}

PG_FUNCTION_INFO_V1(tamtrace_handler);
Datum tamtrace_handler(PG_FUNCTION_ARGS) { tt_init(); PG_RETURN_POINTER(&tt_methods); }
```

with `tamtrace--1.0.sql`:

```sql
CREATE FUNCTION tamtrace_handler(internal) RETURNS table_am_handler
  AS 'MODULE_PATHNAME' LANGUAGE C STRICT;
CREATE ACCESS METHOD tamtrace TYPE TABLE HANDLER tamtrace_handler;
CREATE FUNCTION tamtrace_report(OUT callback text, OUT calls bigint, OUT first_seq int)
  RETURNS SETOF record AS 'MODULE_PATHNAME' LANGUAGE C;
```

and a PGXS `Makefile` (`MODULE_big = tamtrace`, `OBJS = tamtrace.o`, `EXTENSION = tamtrace`, `DATA = tamtrace--1.0.sql`). Then `make && make install && psql -c 'CREATE EXTENSION tamtrace'`.

**What to look for:** `SELECT amname, amtype, amhandler FROM pg_am` must now list `tamtrace | t | tamtrace_handler` beside `heap | t | heap_tableam_handler`.

**3. Hit the guard before you work around it.** Leave `index_build_range_scan` delegating plainly and run:

```sql
CREATE TABLE ttx (id int) USING tamtrace;
INSERT INTO ttx SELECT g FROM generate_series(1,100) g;
SELECT count(*) FROM ttx;        -- works
CREATE INDEX ttx_i ON ttx(id);   -- ERROR:  only heap AM is supported
CREATE TABLE ttz (id int, pad text) USING tamtrace;  -- same error
```

**What to look for:** `SET log_error_verbosity = verbose` and read the server log — the `LOCATION:` line must say `heap_getnext, heapam.c:1154`. Then confirm the TOAST half with
`SELECT a.amname FROM pg_class c JOIN pg_class t ON t.oid = c.reltoastrelid JOIN pg_am a ON a.oid = t.relam WHERE c.relname = 'tt1';`
— the answer is your AM, not `heap`, and that is `heapam_relation_toast_am` returning `rel->rd_rel->relam`.

**4. The callback census.** With the `rd_tableam`-swap workaround in place, build the fixture and run each statement between a `tamtrace_reset()` and a `tamtrace_report()` in **one** psql session (the counters are per-backend statics):

```sql
CREATE TABLE tt1 (id int, k int, pad text) USING tamtrace;
INSERT INTO tt1 SELECT g, g % 1000, repeat('x', 40) FROM generate_series(1,100000) g;
CREATE INDEX tt1_k ON tt1 (k);
VACUUM ANALYZE tt1;

SELECT tamtrace_reset();
SELECT count(*) FROM tt1;
SELECT callback, calls, first_seq FROM tamtrace_report() ORDER BY first_seq;
```

**What to look for:** run that `count(*)` **twice** — once immediately after `VACUUM ANALYZE` and once after inserting a thousand more rows. The first gives `index_fetch_tuple` **0** and the second gives one per row. Also run a bare `EXPLAIN` through the same harness and watch `scan_begin` and `scan_end` fire for a query that never executes.

**5. The chunk ladder.** Build tables at exactly 4,095, 4,096 and 6,144 blocks — a `char(1000)` column gives exactly 7 rows per page, so `target * 7` rows lands on the number:

```sql
CREATE TABLE ttp2 (id int, pad char(1000)) USING tamtrace WITH (autovacuum_enabled=off);
INSERT INTO ttp2 SELECT g, 'x' FROM generate_series(1, 4096*7) g;
SELECT pg_relation_size('ttp2')/8192;    -- 4096
```

then, with `tamtrace.blocktrace` defined as a `PGC_USERSET` custom GUC so it reaches the workers:

```sql
SET tamtrace.blocktrace = on;
SET max_parallel_workers_per_gather = 2;
SET parallel_setup_cost = 0; SET parallel_tuple_cost = 0;
SET min_parallel_table_scan_size = '1MB';
SELECT count(*) FROM ttp2;
```

and run-length the log:

```bash
grep -o 'tamtrace blk pid=[0-9]* blk=[0-9]*' $LOG | sed 's/tamtrace blk pid=//; s/ blk=/ /' > blk.txt
# then: group by pid, sort blocks, histogram the consecutive runs
```

**What to look for, in this order:** (a) the **total** line count must equal the block count exactly — that is the `phs_nallocated` atomic; (b) the dominant run length must be 1 at 4,095 blocks and 2 at 4,096 — one block of table size moves it; (c) the first block each pid sees — the leader's is 0 and the workers' are hundreds of blocks in, which is the launch latency; (d) the small-run population at the end, which is the `>>= 1` rampdown. Use a plain `static bool` first and watch only the leader's lines appear — that failure is the cheapest demonstration there is that a worker is a different process.

**6. The crash.** Last, because it restarts the cluster. Add a second handler that copies `heap` and NULLs one mandatory slot, then `CREATE TABLE ttnull (id int) USING tamnull; INSERT ...; SELECT count(*) FROM ttnull;`.

**What to look for:** `CREATE TABLE` and `INSERT` succeed. The `SELECT` gives `server closed the connection unexpectedly`, and the log gives `terminated by signal 11: Segmentation fault` followed by `all server processes terminated; reinitializing` and a redo. Temporary logging and this handler must not be committed anywhere.

---

## Where This Breaks Down

- **The "required callbacks" contract does not exist on a production build.** 37 mandatory slots, 39 `Assert`s, `debug_assertions = off`. The failure mode is `SIGSEGV` in one backend and crash recovery for the whole cluster, and it fires at the first query shape that reaches the missing slot — which may be weeks after the AM was installed and used. Anyone shipping a table AM must test against a `--enable-cassert` build, because the production build will not tell them.
- **`heap_getnext`'s guard makes wrapping impossible and reimplementation mandatory.** A decorator AM — the cheapest way to add compression, auditing or tracing to `heap` — cannot build an index or a TOAST table without poking `rd_tableam`, which is not a supported thing to do. The comment at `heapam.c` L1147–L1152 calls the guard a "safety check" that might one day be downgraded to an assert; until then the interface permits exactly two kinds of table AM: `heap`, and an AM that shares no code with it.
- **Three of `heap`'s slots are generic block helpers, so "implement the table AM interface" is not the same as "implement a table AM."** An AM that fills all 45 slots but computes `relation_size` from something other than `smgr` forks will still be costed by a planner whose only inputs are `pages` and `tuples`, and lesson 31's cost model will keep quoting `seq_page_cost` at it.
- **`relation_toast_am` defaults to the relation's own AM, which is almost never what a new AM wants.** It is one of the six freely optional slots, so the failure is silent: your AM quietly becomes its own TOAST store.
- **The per-tuple cost of the vtable was not measurable on this box and the entry claims no number.** Two 2,000,000-row, 10,811-block tables — one `heap`, one `tamtrace` with an extra indirect call plus a counter increment per tuple — over seven interleaved `count(*)` pairs on a warm cache gave medians of **116.0 ms** for `heap` and **106.2 ms** for the wrapped AM, i.e. the wrapped one measured *faster*, inside a ±30 % noise band on 2 vCPUs. The honest conclusion is that one extra indirect call per tuple is not where a table AM's cost lives, not that it is free.
- **The factor of two in §5.2 is a wasted buffer lookup per TOAST chunk and nobody is charged for it.** `pg_stat_statements` does not separate it, `EXPLAIN (BUFFERS)` folds it into the TOAST relation's hits, and the only reason it exists is that `SnapshotToast` is not an MVCC snapshot while the code that tests for that is written for user tables.
- **Everything here is single-backend, primary-only, uncontended beyond the three processes a parallel scan uses, working set inside 128 MB of `shared_buffers`, `work_mem` at its 4 MB default.** No GUC was changed outside a session; `wal_level`, `data_checksums` and `wal_log_hints` are at their defaults — the debt lessons 27–34 carried and this one does not pay either.

## Further Study

- [Chapter 63. Table Access Method Interface Definition](https://www.postgresql.org/docs/16/tableam.html) — nine paragraphs for 45 callbacks, and it says outright that the source is the specification.
- [`tableamapi.c` at `REL_16_16`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/table/tableamapi.c) — 159 lines, worth reading whole, because §1.2 is almost all of it.
- [`tableam.h` at `REL_16_16`, lines 288–875](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/tableam.h#L288-L875) — the struct, and the per-slot comments that are the only written statement of each callback's semantics.
- [`tableam.c` at `REL_16_16`, lines 425–600](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/table/tableam.c#L425-L600) — `startblock_init` and `nextpage`: the chunk formula and the rampdown.
- [Table Access Method Interface, docs for 19](https://www.postgresql.org/docs/19/tableam.html) — diff it against the 16 page to see what the interface has grown since.

## Next Steps

1. **The capstone must take or formally abandon `execExpr.c` / `execExprInterp.c`.** Four consecutive lessons have named it unread and it is the largest remaining hole in Part VII. §3's `slot_callbacks`-per-`COPY`-row count is the nearest this lesson got to the expression layer, and it is not close.
2. **Measure what a real non-heap AM costs, not a wrapper.** The null result above says the vtable indirection is below noise; it does not say what `scan_getnextslot` costs when it is not `heap_getnextslot`. The shape: an AM whose `scan_begin` builds a columnar image once and whose `scan_getnextslot` materialises from it, against `heap` on the same rows.
3. **Observe the 2× TOAST `index_fetch_tuple` from outside the AM.** The mechanism is closed (`heapam_handler.c` L159 plus `heaptoast.c` L701), but the only instrument that counted it was a callback counter inside a custom AM. `EXPLAIN (ANALYZE, BUFFERS)` on a TOAST-heavy query ought to show it as doubled hits on the TOAST relation; if it does not, that is contribution candidate twenty-four.
4. **`ParallelBlockTableScanWorkerData.phsw_chunk_size` is still not readable from SQL at all.** §4.3 recovered it from block addresses, which works only because `ItemPointer` exposes the block. On an AM whose TIDs are not block addresses the same measurement is impossible, and there is no view that reports chunk size, blocks allocated, or how unevenly a parallel scan divided.
5. **Run the whole census against an out-of-tree columnar AM**, so the rows in §3 that are `heap`-specific separate from the rows that are the interface. Half the counts in §3.1 are almost certainly `heap` behaviour the comments do not require.

## Sources

Read this run: source tree `postgresql-16-16.16` from `apt-get source postgresql-16`, blob-verified against the permalinks below; the running cluster's own behaviour; and the GitHub directory listings for `src/include/access`, `src/backend/access/heap` and `src/backend/access/table` at `c0534eb0`.

All of these are `REL_16_16` permalinks for files blob-verified against the tag this run:

- [`tableam.h` L288–L875 — `TableAmRoutine`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/tableam.h#L288-L875)
- [`tableam.h` L1596–L1602 — `table_finish_bulk_insert`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/tableam.h#L1596-L1602)
- [`tableamapi.c` L34–L108 — `GetTableAmRoutine` and its 39 asserts](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/table/tableamapi.c#L34-L108)
- [`tableam.c` L41–L45 — the three chunk constants](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/table/tableam.c#L41-L45)
- [`tableam.c` L431–L460 — `table_block_parallelscan_startblock_init`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/table/tableam.c#L431-L460)
- [`tableam.c` L501–L600 — `table_block_parallelscan_nextpage`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/table/tableam.c#L501-L600)
- [`heapam.c` L1142–L1157 — `heap_getnext`'s identity guard](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/heap/heapam.c#L1142-L1157)
- [`heapam_handler.c` L111–L170 — `heapam_index_fetch_tuple`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/heap/heapam_handler.c#L111-L170)
- [`heapam_handler.c` L1320–L1335 — the `heap_getnext` in `index_build_range_scan`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/heap/heapam_handler.c#L1320-L1335)
- [`heapam_handler.c` L2084–L2088 — `heapam_relation_toast_am`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/heap/heapam_handler.c#L2084-L2088)
- [`heapam_handler.c` L2545–L2615 — `heapam_methods`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/heap/heapam_handler.c#L2545-L2615)
- [`heaptoast.c` L695–L715 — `heap_fetch_toast_slice`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/heap/heaptoast.c#L695-L715)
- [`indexam.c` L660–L695 — `index_getnext_slot`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/index/indexam.c#L660-L695)
- [`relscan.h` L63–L97 — the two parallel scan structs](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/relscan.h#L63-L97)
- [`heaptoast.h` L70–L90 — `TOAST_MAX_CHUNK_SIZE`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/heaptoast.h#L70-L90)
- [`amapi.h` L250–L258 — `amparallelvacuumoptions`](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/access/amapi.h#L250-L258)
- [`vacuum.h` L29–L65 — the four flags](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/include/commands/vacuum.h#L29-L65)
- [`vacuumparallel.c` L330–L345 — the eligibility read](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/commands/vacuumparallel.c#L330-L345)
- [`nbtree.c` L115–L120 — btree's byte](https://github.com/postgres/postgres/blob/c0534eb02de050ac1035ad7b3ad7c3f02980f153/src/backend/access/nbtree/nbtree.c#L115-L120)

- [PostgreSQL 16 docs, Chapter 63 Table Access Method Interface Definition](https://www.postgresql.org/docs/16/tableam.html)
- [PostgreSQL 19 docs, Table Access Method Interface Definition](https://www.postgresql.org/docs/19/tableam.html)

## Takeaways

- **The table AM interface is 45 function pointers and no enforcement.** 37 are mandatory by `Assert`, and on every stock Ubuntu build those asserts compile to nothing. A missing mandatory callback is a `SIGSEGV` at first use and a cluster-wide crash recovery, not an error message.
- **`heap` keeps a private door and checks pointer identity at it.** `heap_getnext` rejects any relation whose `rd_tableam` is not literally `&heapam_methods`, and two of `heap`'s own vtable slots go through that door — so a byte-identical copy of `heap` cannot build an index or create a TOAST table.
- **`heap`'s answer to "which AM stores my TOAST" is "mine".** `heapam_relation_toast_am` returns `rel->rd_rel->relam`, so a custom AM silently becomes its own TOAST store, and `VACUUM` on one such table calls `relation_vacuum` twice.
- **The visibility map is worth 100,000 table-AM calls on one query.** The same `Index Only Scan` plan node calls `index_fetch_tuple` zero times on an all-visible table and once per row after a thousand inserts.
- **A bare `EXPLAIN` opens and closes a scan in your AM.** `ExecInitNode` runs under `EXEC_FLAG_EXPLAIN_ONLY`, so `scan_begin` and `scan_end` fire for a plan that never executes.
- **Parallel sequential scan costs 40 bytes of shared memory and divides work in chunks, not blocks.** `chunk = min(nextpow2(max(⌊nblocks/2048⌋, 1)), 8192)` — a dominant run length of 1 at 4,095 blocks and 2 at 4,096, with the 64-chunk rampdown as a second small-run population and the leader's 452-to-998-block solo prefix as worker launch latency.
- **Reading one 64 kB TOAST value costs 66 `index_fetch_tuple` calls, not 33**, because `SnapshotToast` is not an MVCC snapshot and `heapam_index_fetch_tuple` sets `call_again` for every chunk of a chain that can never have a second member.
