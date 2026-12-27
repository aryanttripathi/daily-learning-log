<!--
entry-meta
date: 2026-12-27
type: lesson
track: RocksDB
lesson: 04
category: Database Internals
title: The block trailer and block_fetcher.cc
slug: rocksdb-block-trailer-block-fetcher
-->

# The block trailer and `block_fetcher.cc`

**2026-12-27 · RocksDB Track · Lesson 04 of 35**

## Where This Fits

- **Lesson 03** ([`2026-12-26-rocksdb-data-block`](../2026-12-26-rocksdb-data-block/README.md)) decoded the *payload*: shared-prefix entries, the restart array, `Block::Block`'s binary search. It also left behind a working **re-stamp recipe** — mutate a byte, recompute `Mask(CRC32C(payload ‖ compression_byte)) + (base ^ offset)`, and the reader accepts the file. Lesson 02 ([`2026-12-25-rocksdb-sst-footer`](../2026-12-25-rocksdb-sst-footer/README.md)) established the 53-byte fv6 footer, `base_context_checksum`, and the `next = offset + size + 5` chain.
- **This lesson** is about the five bytes that recipe writes into, and the machinery that reads them: who writes the compression byte, what the four checksum algorithms actually compute (they are not four spellings of one idea), what the context modifier buys, and the six places a block's bytes can physically live between `pread` and `BlockContents`. It then follows the decompression hand-off into `Decompressor` and the dictionary reader.
- **It sets up** item 05 (index blocks — which are fetched through exactly this path with `maybe_compressed` and `do_uncompress` set differently), item 06 (filters — where this lesson has already found that `VerifyChecksum()` does not verify filter partitions), and item 08 (`Open()` — which, as measured below, is where partition integrity is *actually* established).

## 0 — Provenance

| | Artefact | Used for |
|---|---|---|
| **Source** | `facebook/rocksdb` @ **`3f56cbf410d680da46af16e6f19ab10da52be2f5`** (v11.14.0, 2026-12-02) | Every code claim, every line number, every permalink |
| **Measured** | Ubuntu noble `rocksdb-tools` / `librocksdb-dev` **8.9.1-2** | Every byte table, every number, every error string |

**The bridge, and it is narrower here than for the footer.** Per trap (R5) an 8.9.1 `format_version = 6` artefact stands in for a pinned fv7 one across Part I, and every fixture below sets `t.format_version = 6` explicitly. For *this* lesson the bridge is stronger than fv6-vs-fv7: the trailer is **not versioned at all**. `Footer::GetBlockTrailerSize()` returns a value inferred from the **magic number**, not from `format_version` — `BlockTrailerSizeForMagicNumber` ([`format.cc` L220-L226](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L220-L226)) returns `BlockBasedTable::kBlockTrailerSize` (**5**, [`block_based_table_reader.h` L133](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.h#L133)) for the block-based magic and **0** for everything else. So the five bytes are identical from format_version 2 to 8. What fv ≥ 6 adds is only the *context modifier* term, gated by `FormatVersionUsesContextChecksum` ([`format.h` L243-L246](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L243-L246)).

**One version gap that does matter and is labelled throughout.** The pin has replaced the old `UncompressionInfo` / `UncompressionDict` pair with a `Decompressor` interface (`include/rocksdb/advanced_compression.h`), and `uncompression_dict_reader.cc` now hands out `CachableEntry<DecompressorDict>` rather than `CachableEntry<UncompressionDict>`. 8.9.1 predates that refactor. **§5 and §6 are a code read at the pin and are marked as such; §1-§4 and §7 are measured.**

## 1 — The serialized block: payload, then five bytes

A *serialized block* (RocksDB's own term, defined in the `BlockContents` comment at [`format.h` L483-L520](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L483-L520)) is the payload plus a five-byte trailer. A `BlockHandle`'s `size()` covers the **payload only**; the trailer is implied.

```
 offset                                     offset+size
   |<-------------- size bytes ------------->|
   +------------------------------------------+------+-------------------+
   |              payload (maybe compressed)  | cmp  |  checksum (fixed32)|
   +------------------------------------------+------+-------------------+
                                              ^ 1 B  ^ 4 B, little-endian
                                              |
                                  BlockBasedTable::kBlockTrailerSize = 5
```

Three consequences fall straight out of that picture:

- **`BlockSizeWithTrailer(handle) = handle.size() + 5`** ([`block_based_table_reader.h` L455-L459](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.h#L455-L459)) is the number of bytes actually read from the file, and `BlockFetcher` stores it once in `block_size_with_trailer_` at construction ([`block_fetcher.h` L66-L67](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.h#L66-L67)). It is why lesson 02's chain arithmetic is `+ 5` and not `+ 0`.
- **The compression byte is inside the checksummed region but outside the payload.** It is at `data[block_size]` — one past the end of the handle's extent. `GetBlockCompressionType` is literally a cast of that byte ([`block_based_table_reader.h` L464-L467](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.h#L464-L467)):

  ```cpp
  static inline CompressionType GetBlockCompressionType(const char* block_data,
                                                        size_t block_size) {
    return static_cast<CompressionType>(block_data[block_size]);
  }
  ```

  There is no validation. Any of the 256 byte values is accepted here and only rejected later, by the decompressor lookup.
- **`has_trailer` exists only in debug builds.** `BlockContents::has_trailer` is inside `#ifndef NDEBUG` ([`format.h` L516-L520](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L516-L520)) and the second `GetBlockCompressionType` overload asserts on it ([L468-L472](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.h#L468-L472)). In a release build, reading the compression byte of a block that has no trailer is an unchecked one-byte overread. The comment above the function says so in as many words: *"It is the caller's responsibility to make sure that this is called with block-based table serialized block contents."*

### 1.1 Measured: the trailer of a real block, byte for byte

Fixture: `SstFileWriter`, `format_version = 6`, `kNoCompression`, `block_size = 512`, `block_restart_interval = 4`, 64 keys. Thirteen data blocks, twelve of 481 bytes and one of 379.

```
$ od -A d -t x1z -v -j 476 -N 16 f_crc32c.sst
0000476   b4 1f 00 00 03 00 00 00  00 5a 20 fb 78  00 0e 4b
          |<-- restarts[2] ->|<-num_restarts->|^^ ^^^^^^^^^^^
                                               |      |
                     payload ends at 481 ------+      +-- checksum
                     compression byte = 0x00 (kNoCompression)
```

Block 0 therefore occupies file bytes `[0, 486)`: payload `[0, 481)`, compression byte at 481, checksum at `[482, 486)`. The next block starts at 486 — `0 + 481 + 5`, exactly lesson 02's chain rule.

## 2 — The compression byte, measured three ways

`CompressionType` values (`rocksdb/compression_type.h` L20-L34 in the installed 8.9.1 headers, unchanged at the pin): `kNoCompression = 0x0`, `kSnappyCompression = 0x1`, `kZlibCompression = 0x2`, `kBZip2Compression = 0x3`, `kLZ4Compression = 0x4`, `kLZ4HCCompression = 0x5`, `kXpressCompression = 0x6`, `kZSTD = 0x7`.

Three fixtures, identical 64-key input, `block_size = 4096`, only `Options::compression` varied:

| Fixture | file size | block 0 | cmp byte | first 12 payload bytes |
|---|---|---|---|---|
| `c_none.sst` | 7,278 | `(0, 4040)` | `0x00` | `00 10 4f 6b 65 79 30 30 30 30 30 01` |
| `c_snappy.sst` | 2,051 | `(0, 511)` | `0x01` | `c8 1f 18 00 10 4f 6b 65 79 30 01 01` |
| `c_zstd.sst` | 1,735 | `(0, 279)` | `0x07` | `c8 1f 28 b5 2f fd 60 c8 0e 5d 08 00` |

**The compression byte is per block, not per file.** The properties line `SST file compression algo:` reports the *configured* algorithm (trap R3); the byte reports what this block actually got. A block the compressor could not shrink is stored raw with `0x00` even in a Snappy file.

### 2.1 The two leading bytes that look identical and are not

Both compressed fixtures begin `c8 1f`, which is varint **4040** — the uncompressed size. They arrive there by different routes, and that difference is the whole reason `ExtractUncompressedSize` has a `switch`:

- **ZSTD:** RocksDB wrote those two bytes. After them comes the ZSTD frame magic `28 b5 2f fd`. This is `compress_format_version = 2`, implemented as the *default* `Decompressor::ExtractUncompressedSize` ([`compression.cc` L402-L420](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/compression.cc#L402-L420)), which `GetVarint64`s the size off the front and leaves `compressed_data` pointing past it.
- **Snappy:** RocksDB wrote *nothing*. `c8 1f` is Snappy's own stream header. `BuiltinDecompressorV2::ExtractUncompressedSize` calls `snappy::GetUncompressedLength` and leaves `compressed_data` **unmodified** — the comment calls it the *"1st exception to encoding of uncompressed size"* ([`compression.cc` L1505-L1539](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/compression.cc#L1505-L1539); the 2nd is XPRESS).

If the default path ran on a Snappy block it would strip the varint and hand a headerless stream to Snappy, which would then look for its own length prefix in the compressed data. The special case is not an optimisation; it is the difference between working and not.

**Verified end to end.** Stripping the two-byte varint from `c_zstd.sst` block 0 and feeding the remainder to a stock ZSTD decoder yields **4040 bytes**, exactly the declared size, and the result is **byte-identical to `c_none.sst` block 0**. The whole layer is accounted for: `payload = varint64(uncompressed_size) ‖ frame`, `trailer = 0x07 ‖ checksum(payload ‖ 0x07)`.

## 3 — The checksum: four algorithms, and one of them does not hash the compression byte

`VerifyBlockChecksum` ([`reader_common.cc` L26-L64](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/reader_common.cc#L26-L64)) is thirty-nine lines and contains the entire contract:

```cpp
assert(footer.GetBlockTrailerSize() == 5);
ChecksumType type = footer.checksum_type();
size_t len = block_size + 1;                      // payload + compression byte
uint32_t stored   = DecodeFixed32(data + len);
uint32_t computed = ComputeBuiltinChecksum(type, data, len);
uint32_t modifier = ChecksumModifierForContext(footer.base_context_checksum(), offset);
stored -= modifier;                               // un-apply, don't re-apply
if (stored == computed) return Status::OK();
```

Two design notes worth reading carefully. First, the context is **subtracted from `stored`** rather than added to `computed`, deliberately, *"for people who might look for reference crc value in error message"* — the error string then prints a number you can reproduce with an off-the-shelf CRC tool. Second, the message interpolates `"(context removed)"` only when `modifier != 0`, so the error string itself tells you whether the file is fv ≥ 6.

`ComputeBuiltinChecksum` ([`format.cc` L718-L742](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L718-L742)) dispatches five ways, and the five are genuinely different functions:

| `ChecksumType` | computed as | masked? | compression byte |
|---|---|---|---|
| `kNoChecksum = 0x0` | **`0`** | — | not read |
| `kCRC32c = 0x1` | `crc32c::Mask(crc32c::Value(data, len))` | yes | hashed |
| `kxxHash = 0x2` | `XXH32(data, len, 0)` | no | hashed |
| `kxxHash64 = 0x3` | `Lower32of64(XXH64(data, len, 0))` | no | hashed |
| `kXXH3 = 0x4` | `ModifyChecksumForLastByte(Lower32of64(XXH3_64bits(data, len-1)), data[len-1])` | no | **not hashed** |

**`kXXH3` is the default** — `BlockBasedTableOptions::checksum = kXXH3` at the pin ([`include/rocksdb/table.h` L376](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/table.h#L376)) and at 8.9.1 (`/usr/include/rocksdb/table.h` L257). So the common case is the one that does not hash the compression byte. Instead it xors in an arithmetic transform of it ([`format.cc` L705-L715](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L705-L715)):

```cpp
inline uint32_t ModifyChecksumForLastByte(uint32_t checksum, char last_byte) {
  const uint32_t kRandomPrime = 0x6b9083d9;
  return checksum ^ lossless_cast<uint8_t>(last_byte) * kRandomPrime;
}
```

The stated reason is that XXH3's streaming API would require a large state object on the read path, and the trick is *"its own inverse because it uses xor"*. Note what that buys: for a `kXXH3` block, changing **only** the compression byte changes the checksum by a *constant* that depends on nothing but the two byte values. The sibling `ComputeBuiltinChecksumWithLastByte` ([`format.cc` L744-L785](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L744-L785)) exists precisely so the *write* side can checksum a payload it holds and a compression byte it does not yet have appended; for CRC32c it calls `crc32c::Extend`, for xxHash it allocates a streaming state, and for XXH3 it reuses the same xor.

### 3.1 Measured: all four reproduced to the bit, on real 8.9.1 output

Four fixtures, identical input, `format_version = 6`, `kNoCompression`, only `t.checksum` varied. All four files are 7,655 bytes with identical block layout. A ~40-line Python reimplementation (CRC32C from a generated table, `xxhash` 4.1.0 for the rest), self-tested with `crc32c(b"123456789") == 0xE3069283` first per trap (R7):

| Fixture | `checksum_type` | footer checksum | reproduced | all 17 block trailers |
|---|---|---|---|---|
| `f_crc32c.sst` | `kCRC32c` | `0xb977d928` | `0xb977d928` ✔ | 17 / 17 ✔ |
| `f_xxhash.sst` | `kxxHash` | `0xee7a0272` | `0xee7a0272` ✔ | 17 / 17 ✔ |
| `f_xxh64.sst` | `kxxHash64` | `0xd12613da` | `0xd12613da` ✔ | 17 / 17 ✔ |
| `f_xxh3.sst` | `kXXH3` | `0x1cd1f474` | `0x1cd1f474` ✔ | 17 / 17 ✔ |

Both formulas hold exactly, for all four algorithms:

- **footer (fv ≥ 6):** `builtin(type, 53 bytes with +5..+8 zeroed) + modifier(base, footer_offset)`
- **any block:** `builtin(type, payload ‖ cmp_byte) + modifier(base, block_offset)`

The `kXXH3` row is the interesting one: it only reproduces if you hash `payload ‖ cmp_byte` **minus its last byte** and then xor `cmp_byte * 0x6b9083d9`. Hashing the full buffer gives a plausible wrong number and no error — which is the trap (R7) failure mode in a new disguise.

### 3.2 Measured: the trailer is enough to recover block boundaries with no index at all

If `stored == builtin(type, d[off:off+s] ‖ d[off+s]) + modifier(base, off)` identifies the correct `s`, then the checksum is a *self-delimiting* length marker. Testing that: start at offset 0, try **every** candidate payload length up to the first metadata block, and keep the ones that validate.

```
f_crc32c.sst   kCRC32c    13 data blocks recovered, 0 ambiguous, ends exactly at 6216
f_xxhash.sst   kxxHash    13 data blocks recovered, 0 ambiguous, ends exactly at 6216
f_xxh64.sst    kxxHash64  13 data blocks recovered, 0 ambiguous, ends exactly at 6216
f_xxh3.sst     kXXH3      13 data blocks recovered, 0 ambiguous, ends exactly at 6216
chain: (0,481) (486,481) (972,481) (1458,481) ... (5346,481) (5832,379)
```

**6216 is the offset the metaindex independently gives for the filter block** (`fullfilter.rocksdb.BuiltinBloomFilter -> (6216, 133)`). Zero false positives across roughly 6,000 candidate lengths per block × 13 blocks × 4 algorithms — about 300,000 trials, no collisions. The same walk on the 65,420-byte partitioned fixture recovered **235 blocks** with zero ambiguity, terminating exactly on the metaindex. The index block is not needed to parse an SST; the trailers alone are a parse.

### 3.3 Measured: `kNoChecksum` at fv6 still catches a misplaced block

`ComputeBuiltinChecksum` returns `0` for `kNoChecksum`, so the four stored bytes reduce to `modifier(base, offset)` alone. A fifth fixture, `t.checksum = kNoChecksum`, `format_version = 6`:

```
n_none.sst  ck=0 (kNoChecksum)  fv=6  base=0x0cf2f2ec
  block at 0 (size 481)                 stored 0x0cf2f2ec == modifier(base, 0)     ✔
  fullfilter...BuiltinBloomFilter  6216  stored 0x0cf2eaa4 == modifier(base, 6216)  ✔
  rocksdb.index                    6354  stored 0x0cf2ea3e == modifier(base, 6354)  ✔
  rocksdb.properties               6590  stored 0x0cf2eb52 == modifier(base, 6590)  ✔
```

Every trailer equals the context modifier exactly. So the four bytes encode **where the block belongs and nothing about what it contains** — and that is testable in both directions:

| Damage to `n_none.sst` | `VerifyChecksum()` | `Seek("key00000")` |
|---|---|---|
| flip one payload byte (file offset 60) | **OK** | **OK** — returns `...value-`**`2`**`0000-AAA...` where `-00000-` was written |
| leave bytes alone, re-stamp block 0's trailer as `modifier(base, 486)` | **Corruption** | **Corruption** |

The second row's error is `stored(context removed) = 30, computed = 0, type = 0`. Both numbers are exactly what the arithmetic predicts: `computed = 0` because `kNoChecksum` computes zero, and `30` because `modifier(base, 486) - modifier(base, 0) = (base ^ 486) - base = 0x0cf2f30a - 0x0cf2f2ec = 30`. **`kNoChecksum` at format_version ≥ 6 is not "no checking" — it is position checking with no content checking.** A block read from the wrong offset, a torn write that duplicates a block, or a file assembled from two others is caught; a flipped bit is not. That is a materially different guarantee from `kNoChecksum` at fv ≤ 5, where the four bytes really are zero.

### 3.4 Measured: what the four algorithms cost

Four 105.9 MiB SSTs (700,000 keys, `block_size = 4096`, `kNoCompression`), page cache warmed, `sst_dump --command=verify` (which reads and verifies every data block — confirmed by flipping a byte at file offset 50,000,000 and seeing it reported at `offset 49999467 size 3936`). Three runs each; `--command=identify` costs 0.005-0.006 s and is the startup floor.

| `checksum` | wall (3 runs, s) | minus startup | throughput |
|---|---|---|---|
| `kCRC32c` | 0.1039 / 0.1043 / 0.1038 | ≈ 0.098 s | ≈ **1.1 GiB/s** |
| `kxxHash` | 0.0378 / 0.0379 / 0.0384 | ≈ 0.032 s | ≈ **3.3 GiB/s** |
| `kxxHash64` | 0.0317 / 0.0310 / 0.0303 | ≈ 0.025 s | ≈ **4.2 GiB/s** |
| `kXXH3` | 0.0288 / 0.0288 / 0.0283 | ≈ 0.023 s | ≈ **4.6 GiB/s** |

Intel Xeon @ 2.30 GHz, 2 vCPU, with `sse4_2`, `pclmulqdq`, `avx2` and `avx512f` present. **CRC32c is ~4× the cost of the default `kXXH3`** on this machine, which is the entire argument for the default having changed. One caution stated rather than papered over: whether this build's `crc32c::IsFastCrc32Supported()` path actually engaged was **not** established — the symbol is present in `librocksdb.so.8.9.1` but was not called from the harness, so 1.1 GiB/s should be read as "what this package does here," not as CRC32C's ceiling.

## 4 — `BlockFetcher`: one read, six possible homes for the bytes

`BlockFetcher` is a single-use object constructed per block read ([`block_fetcher.h` L41-L84](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.h#L41-L84)). Two of its thirteen constructor arguments carry the whole policy:

- **`do_uncompress`** — "if the block is compressed, decompress it before returning".
- **`maybe_compressed`** — "this block *could* be compressed", which is a hint about allocation, not a fact about the bytes.

The body is generated twice from one source, `table/block_fetcher_sync_and_async.h`, included once with `WITHOUT_COROUTINES` and once with `WITH_COROUTINES` ([`block_fetcher.cc` L301-L308](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.cc#L301-L308)) — the same `_sync_and_async.h` trick item 23 will meet again in `MultiGet`.

```mermaid
flowchart TD
    START(["ReadBlockContents()<br/>block_fetcher_sync_and_async.h L162"]) --> PC1{"TryGetUncompressBlockFrom<br/>PersistentCache()"}
    PC1 -->|hit| DONE1["compression_type = kNoCompression<br/>CO_RETURN OK"]
    PC1 -->|miss| PB{"TryGetFromPrefetchBuffer()"}
    PB -->|hit| TRAIL
    PB -->|miss| PC2{"TryGetSerializedBlockFrom<br/>PersistentCache()"}
    PC2 -->|hit| TRAIL
    PC2 -->|miss| RB["ReadBlock(retry=false)<br/>L20-L160"]

    RB --> BUF{"PrepareBufferForBlockFromFile()<br/>block_fetcher.cc L154-L198"}
    BUF -->|"provider and NOT maybe_compressed"| B1["read-scoped lease"]
    BUF -->|"(do_uncompress or mmap)<br/>and size+5 &lt; 5000"| B2["stack_buf_ (5000 B)"]
    BUF -->|"maybe_compressed and<br/>NOT do_uncompress"| B3["compressed_buf_"]
    BUF -->|otherwise| B4["heap_buf_"]
    RB -.->|"direct I/O"| B5["direct_io_buffer_<br/>(aligned)"]
    RB -.->|"kFSBuffer support"| B6["FSReadRequest.fs_scratch"]

    B1 --> LEN; B2 --> LEN; B3 --> LEN; B4 --> LEN; B5 --> LEN; B6 --> LEN
    LEN{"slice_.size() ==<br/>block_size_with_trailer_?"} -->|no| TRUNC["IOStatus::Corruption<br/>'truncated block read from...'"]
    LEN -->|yes| TRAIL["ProcessTrailerIfPresent()<br/>block_fetcher.cc L61-L80"]

    TRAIL --> VC{"read_options.verify_checksums?"}
    VC -->|yes| VBC["VerifyBlockChecksum()<br/>reader_common.cc L26<br/>+BLOCK_CHECKSUM_COMPUTE_COUNT"]
    VC -->|no| CMP
    VBC -->|corrupt| RETRY{"retry_corrupt_read_<br/>(kVerifyAndReconstructRead)?"}
    RETRY -->|yes| RB2["ReadBlock(retry=true)<br/>opts.verify_and_reconstruct_read"]
    RETRY -->|no| FAIL["CO_RETURN Corruption"]
    RB2 --> CMP
    VBC -->|ok| CMP["compression_type() =<br/>GetBlockCompressionType(data, block_size)"]

    CMP --> DEC{"do_uncompress_ and<br/>compression_type != kNoCompression?"}
    DEC -->|yes| DS["slice_.size_ = block_size_<br/>DecompressSerializedBlock(...)<br/>format.cc L885-L896"]
    DEC -->|no| GBC["GetBlockContents()<br/>block_fetcher.cc L253-L297"]
    DS --> INS["InsertUncompressedBlockTo<br/>PersistentCacheIfNeeded()"]
    GBC --> INS
    INS --> OUT(["BlockContents *contents_"])
```

Five things that diagram makes explicit and that reading the code linearly does not:

1. **The trailer is processed on every path that produces bytes**, including both persistent-cache paths and the prefetch-buffer path — `ProcessTrailerIfPresent()` is called from four distinct sites ([L113](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.cc#L113), [L142](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.cc#L142), [`_sync_and_async.h` L141](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher_sync_and_async.h#L141), [`block_fetcher.cc` L341](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.cc#L341)). The *uncompressed* persistent-cache path is the one exception: it skips the trailer entirely and force-sets `kNoCompression`, because what it stored was already parsed.
2. **The length check precedes the checksum.** A short read is reported as `truncated block read from <file> offset N, expected M bytes, got K` ([`_sync_and_async.h` L131-L137](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher_sync_and_async.h#L131-L137)) and never as a checksum mismatch. Distinguishing the two in a log is diagnostic: truncation is the file system, mismatch is the bytes.
3. **A checksum failure can trigger exactly one silent re-read.** If the `FileSystem` advertises `FSSupportedOps::kVerifyAndReconstructRead`, the constructor sets `retry_corrupt_read_` ([`block_fetcher.h` L77-L81](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.h#L77-L81)) and a corruption is retried with `opts.verify_and_reconstruct_read = true`, incrementing `FILE_READ_CORRUPTION_RETRY_COUNT` and, on success, `FILE_READ_CORRUPTION_RETRY_SUCCESS_COUNT`. On the default POSIX file system neither is advertised, so neither ticker ever moves — **this is the leading candidate for lesson 02's unexplained `sst_dump` checksum pair**, and it remains a hypothesis, not a finding.
4. **The 5,000-byte stack buffer is a bet, and the code says so.** `kDefaultStackBufferSize = 5000`; the comment at [L167-L188](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.cc#L167-L188) concedes the guess can be wrong and that the cost of being wrong is *"one extra memcpy"* in `GetBlockContents()`. With the default 4 KiB `block_size`, a data block plus trailer fits — so the common path for an uncompressed block is a read into stack memory followed by one copy to the heap, and the debug counters `num_stack_buf_memcpy_` / `num_heap_buf_memcpy_` / `num_compressed_buf_memcpy_` exist to let the tests assert exactly which.
5. **`GetBlockContents()` is where ownership is decided, and it has five cases** ([L253-L297](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.cc#L253-L297)): take the read-scoped lease; copy into provider storage; alias a slice the fetcher does not own; or, when `slice_.data() == used_buf_`, decide between `CopyBufferToHeapBuf()`, `std::move(compressed_buf_)` and `CopyBufferToCompressedBuf()` depending on which of the six buffers the bytes landed in. `contents_->AssertSingleOwner()` ([`format.h` L522-L524](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h#L522-L524)) enforces that `allocation` and `cleanup` are never both set. This is item 08's `cachable_entry.h` ownership protocol seen one layer down.

## 5 — Decompression (code read at the pin)

`DecompressSerializedBlock` is a thin wrapper whose only content is two assertions ([`format.cc` L885-L896](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L885-L896)):

```cpp
assert(args.compressed_data.data()[args.compressed_data.size()] != kNoCompression);
assert(args.compressed_data.data()[args.compressed_data.size()] ==
       static_cast<char>(args.compression_type));
```

It reads **one byte past** `compressed_data` — the compression byte — and cross-checks it against the `CompressionType` the caller already extracted. That is the "serialized" in the name: the function's precondition is that the trailer is still there. `DecompressBlockData` is the same call without that precondition. Both funnel into one implementation ([`format.cc` L787-L847](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L787-L847)), which is a strict two-step:

```cpp
Status s = decompressor.ExtractUncompressedSize(args);   // size first
...
CacheAllocationPtr ubuf = AllocateBlock(args.uncompressed_size, allocator);
s = decompressor.DecompressBlock(args, ubuf.get());      // then decompress
```

The split is deliberate and documented at [`advanced_compression.h` L315-L320](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/advanced_compression.h#L315-L320): knowing the size *before* allocating lets a caller place the uncompressed block inside a larger allocation that also holds the parsed in-memory object, *"to reduce fragmentation and other overheads of separate objects."* `Decompressor::Args` is four fields — `compression_type`, `compressed_data`, `uncompressed_size`, `working_area` ([L399-L404](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/advanced_compression.h#L399-L404)) — and `ExtractUncompressedSize` is allowed to *mutate* `compressed_data` by stripping the size prefix, which is exactly the Snappy/ZSTD difference measured in §2.1.

Three details that matter operationally:

- **`BlockFetcher` shrinks the slice before handing it over.** `slice_.size_ = block_size_` ([`_sync_and_async.h` L195](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher_sync_and_async.h#L195)) drops the trailer from the *length* while leaving the bytes addressable — which is what makes the `data[size]` assertions above legal.
- **Four tickers and one perf counter per decompression:** `BYTES_DECOMPRESSED_FROM`, `BYTES_DECOMPRESSED_TO`, `NUMBER_BLOCK_DECOMPRESSED`, the `DECOMPRESSION_TIMES_NANOS` histogram (only when `ShouldReportDetailedTime`), and `PERF_COUNTER_ADD(block_decompress_count, 1)`. The from/to pair is a *measured* compression ratio per CF, not an estimate.
- **Two sync points sit in the success path**, `DecompressBlockData:TamperWithReturnValue` and `...:TamperWithDecompressionOutput` ([L841-L844](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc#L841-L844)) — the test suite injects decompression corruption here, which is how the "bad decompression is caught downstream" claims are exercised.

## 6 — The dictionary (code read at the pin)

A compression dictionary is just another block, named `kCompressionDictBlockName` in the metaindex, and `UncompressionDictReader` is a 118-line file that does nothing but decide *when* to read it ([`uncompression_dict_reader.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/uncompression_dict_reader.cc)):

- `Create` reads it eagerly iff `prefetch || !use_cache`, then **drops its own reference** when `use_cache && !pin` ([L27-L38](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/uncompression_dict_reader.cc#L27-L38)) — so "prefetch but don't pin" means *warm the block cache and forget it*, and a later read may find it evicted. `assert(!pin || prefetch)` makes pinning without prefetching impossible.
- `ReadUncompressionDictionary` is one `table->RetrieveBlock(...)` call that passes **`/* decomp */ nullptr`** ([L61-L65](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/uncompression_dict_reader.cc#L61-L65)). The dictionary block is read through the same `BlockFetcher` as everything else, with no decompressor — **a dictionary cannot itself be dictionary-compressed**, and the bootstrap terminates in one step.
- `GetOrReadUncompressionDictionary` returns an **unowned** pointer when pinned (`SetUnownedValue`) and otherwise re-reads through the cache, with `cache_dictionary_blocks()` reading straight off `table_options.cache_index_and_filter_blocks` ([L110-L115](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/uncompression_dict_reader.cc#L110-L115)). So one option controls index blocks, filter blocks *and* dictionaries together — there is no separate knob.

The type it hands out is `CachableEntry<DecompressorDict>`, not `CachableEntry<UncompressionDict>`: at the pin the dictionary is carried *inside* a specialised `Decompressor` rather than alongside a generic one, and `Decompressor::GetSerializedDict()` returns an empty slice by default ([`compression.cc` L422-L425](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/compression.cc#L422-L425)). **8.9.1 does not have this shape and no dictionary claim here was measured.**

## 7 — Measured: what `VerifyChecksum()` actually verifies

The code read turns up two comments in `VerifyChecksumInMetaBlocks` that are worth testing ([`block_based_table_reader.cc` L3226-L3270](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L3226-L3270)):

```cpp
} else if (rep_->verify_checksum_set_on_open &&
           meta_block_name == kIndexBlockName) {
  // WART: For now, to maintain similar I/O behavior as before
  // format_version=6, we skip verifying index block checksum--but only
  // if it was checked on open.
} else {
  // FIXME? Need to verify checksums of index and filter partitions?
  s = BlockFetcher(..., false /* decompress */, false /*maybe_compressed*/, ...)
```

Two fixtures, 600 keys, `block_size = 256`, written by a real DB and flushed:

- **flat** — one index block, one filter block, 200 data blocks.
- **partitioned** — `kTwoLevelIndexSearch` + `partition_filters`, `metadata_block_size = 256`: 200 data blocks, **16 filter partitions**, top-level filter, **16 index partitions**, top-level index. Block boundaries recovered by the §3.2 walk and cross-checked against `sst_dump --show_properties` (`data block size: 58644`, `# index partitions: 16`, `filter block size: 1394` = 290 top-level + 16 × 69).

`BLOCK_CHECKSUM_COMPUTE_COUNT`, read off `Options::statistics`:

| | open only | open + `VerifyChecksum()` | **VerifyChecksum alone** |
|---|---|---|---|
| flat | **3** | 208 | **205** |
| partitioned (32 partitions) | **35** | 240 | **205** |

**`VerifyChecksum()` costs exactly 205 checksum computations on both files.** Thirty-two extra blocks, zero extra verification: 200 data blocks plus five metadata reads, identical either way. The `FIXME?` is answered — partitions are not verification targets — and the measurement says so without needing to trust the comment.

What *does* cover them is **open**: 3 computes flat against 35 partitioned (16 + 16 + top-level filter + top-level index + properties = 35 exactly), because the partitions are prefetched and parsed while the table is opened. The consequence is measurable and blunt:

| One-bit flip in `dbp/000009.sst` | `OpenForReadOnly` | `VerifyChecksum()` | `Get` |
|---|---|---|---|
| filter partition #8 payload (offset 59250, a 69-byte block) | **Corruption** at `offset 59236 size 69`, *"the file MANIFEST-000005 may be corrupted"* | not reached | not reached |
| index partition #0 payload (offset 60200) | **Corruption** at `offset 60123 size 236` | not reached | not reached |
| data block payload (offset 1000, block `(879, 289)`) | **OK** | **Corruption** at `offset 879 size 289` | see below |

So the gap the `FIXME?` names is real in the verification path and currently masked by the open path. It also means **a single flipped bit inside a Bloom filter partition — a structure that is pure redundancy and contributes nothing to correctness — makes the entire database fail to open**, with an error that points at the MANIFEST. Setting `cache_index_and_filter_blocks = true` does not change it; `prefetch_index_and_filter_in_cache` is a `TableFactory::NewTableReader` argument (`/usr/include/rocksdb/table.h` L877), not a `BlockBasedTableOptions` field, so there is no supported way to open such a table and reach `VerifyChecksum()` with the partition unread. That was tried and is stated as a limit, not worked around.

### 7.1 Measured: the blast radius of one bit, and what `verify_checksums = false` buys

Block `(879, 289)` decodes to three entries — `key00009`, `key00010`, `key00011`, `num_restarts = 1` — and the flipped byte sits 121 bytes into the payload, inside `key00010`'s value.

```
ro.verify_checksums = 1
  Get(key00008) : OK
  Get(key00009) : Corruption: block checksum mismatch: stored(context removed) = 3836591682,
                  computed = 2028774451, type = 1  in .../000009.sst offset 879 size 289
  Get(key00010) : Corruption  (same)
  Get(key00011) : Corruption  (same)
  Get(key00012) : OK
```

Exactly the block's three keys fail and their neighbours do not: the unit of damage is the block, not the entry and not the file. Then the same file with `ReadOptions::verify_checksums = false`:

```
ro.verify_checksums = 0
  Get(key00009) : OK  value=valuevaluevaluevaluevaluevaluevaluevalue-00009-AAAA...
  Get(key00010) : OK  value=valuevalue**w**aluevaluevaluevaluevaluevalue-00010-AAAA...
```

`Get` returns `Status::OK` and a value with a `w` where a `v` was written. **This is the whole case for the five bytes in one line of output.** The checksum is not defence in depth behind some other check; below it there is nothing at all, and `verify_checksums = false` is a switch from "detected" to "served".

The counter decomposition confirms where the cost sits: open costs 3, each subsequent data-block read costs exactly **1** (3 → 36 for one `Get`, 37 for two), and `verify_checksums = false` suppresses the per-read computes but **not** the three at open, because the open path uses its own `ReadOptions`.

## Hands-On

Everything below runs in this container in well under a minute. `apt-get update -qq && apt-get install -y -qq rocksdb-tools librocksdb-dev` (trap R1); `pip install --break-system-packages xxhash` for the non-CRC algorithms.

**1 — Reproduce a real trailer by hand.** Write the fixture (`format_version = 6`, `kNoCompression`, `block_size = 512`, 64 keys), then:

```bash
f=f_crc32c.sst; sz=$(stat -c%s $f)
od -A d -t x1z -v -j $((sz-53)) -N 53 $f     # footer: +0 ck type, +9 base_context_checksum
od -A d -t x1z -v -j 476 -N 16 $f            # end of block 0: restarts, cmp byte, checksum
```

*What to look for:* byte 481 is `00`; bytes 482-485 are the checksum little-endian. Then in Python, with the CRC32C self-test from trap (R7) **run first**:

```python
stored   = struct.unpack_from("<I", d, 482)[0]
computed = (mask(crc32c(d[0:481] + d[481:482])) + modifier(base, 0)) & 0xFFFFFFFF
assert stored == computed
```

If it is off by a rotate-and-add you forgot `mask`; if it is off by exactly `base ^ offset` you forgot the modifier.

**2 — Do the same for `kXXH3`, and get it wrong first.** Rebuild with `t.checksum = kXXH3` and compute `xxh3_64(payload ‖ cmp_byte)`. It will not match. Now compute `Lower32(xxh3_64(payload)) ^ (cmp_byte * 0x6b9083d9)`. *What to look for:* the second form matches and the first does not, which is the measurable proof that `ComputeBuiltinChecksum`'s `kXXH3` case hashes `data_size - 1` bytes and folds the last byte in arithmetically.

**3 — Parse an SST with no index.** Starting at offset 0, try every candidate payload length and keep the ones whose trailer validates; advance by `size + 5`. *What to look for:* exactly one hit per block, and the walk terminating precisely on the metaindex offset the footer gives. Then corrupt one data byte and re-run: that block becomes **unparseable** (zero hits) while every later block still resolves, because the chain restarts from a known offset.

**4 — Make `kNoChecksum` catch something.** Build with `t.checksum = kNoChecksum`, `format_version = 6`. Verify every trailer equals `modifier(base, offset)`. Then make two copies: flip a payload byte in one; in the other leave the payload alone and overwrite block 0's four trailer bytes with `struct.pack("<I", modifier(base, 486))`. Run both through `SstFileReader::Open` + `VerifyChecksum()` + `Seek`. *What to look for:* the flipped file reads clean and returns wrong data; the re-stamped file reports `stored(context removed) = 30, computed = 0, type = 0`, and 30 is `(base ^ 486) - base`.

**5 — Count the checksums.** Set `o.statistics = CreateDBStatistics()`, open read-only, print `getTickerCount(BLOCK_CHECKSUM_COMPUTE_COUNT)` after open, after `VerifyChecksum()`, and after N `Get`s, with `partition_filters` on and off. *What to look for:* 3 versus 35 at open, **205 either way** for `VerifyChecksum()`, and exactly +1 per data-block read. Then set `ro.verify_checksums = false` and watch the per-read increment vanish while the open-time count does not.

**6 — Serve corruption.** Flip a byte inside a value in a known data block, then `Get` that key with `verify_checksums` true and false. *What to look for:* `Corruption` with the block's offset and size in the message, versus `OK` and a wrong value. Do this once; it is the thing to remember when someone proposes turning checksums off for throughput.

## Where This Breaks Down

- **The trailer protects a block, not a file.** Nothing in the five bytes says which SST the block belongs to. `base_context_checksum` is a per-file random value, so a block transplanted between two files is caught — but only because the *bases* differ, which is luck of 32 bits, not a file identity check. Whole-file integrity is a separate mechanism (`FileChecksumGenFactory`), off by default.
- **Partitions are verified by accident.** §7 shows `VerifyChecksum()` does 205 computes whether or not 32 partition blocks exist. Their coverage comes from open-time prefetch, which no `BlockBasedTableOptions` field disables — so today the gap is masked, and `sst_dump --command=verify` reports "not corrupted" for a file whose index partitions it never checksummed in that pass. The upstream `FIXME?` has been there long enough to be load-bearing.
- **The index block is skipped on purpose.** `verify_checksum_set_on_open` exists so that `VerifyChecksum()` does *"similar I/O behavior as before format_version=6"*. A verification pass that deliberately omits a block because an earlier pass looked at it is a pass whose coverage depends on history.
- **A corrupt Bloom filter is fatal.** A filter is a probabilistic hint whose worst-case wrong answer is a wasted block read. One flipped bit in a 69-byte partition prevents the database from opening at all, and reports the MANIFEST as the suspect. There is no "ignore the filter and carry on" path.
- **`maybe_compressed` is a lie the allocator believes.** It does not describe the bytes; it steers `PrepareBufferForBlockFromFile`. `VerifyChecksumInBlocks` passes `false` for both it and `do_uncompress` ([L3160-L3164](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc#L3160-L3164)), so every block in a verification pass takes the final `else` and gets a fresh heap allocation — the 5,000-byte stack buffer is unreachable from there, because reaching it requires `do_uncompress_ || allow_mmap_reads`.
- **Checksums are not free and the default admits it.** 1.1 GiB/s for `kCRC32c` against 4.6 GiB/s for `kXXH3` on this machine. On a cached read-mostly workload the checksum can be a visible fraction of the read path, which is why `verify_checksums = false` exists — and §7.1 is what it costs.
- **The retry path is invisible on POSIX.** `retry_corrupt_read_` requires `FSSupportedOps::kVerifyAndReconstructRead`, which the default file system does not advertise. Every reference in the code to a corruption retry is dead on an ordinary Linux box, and the two tickers that would prove otherwise stay at zero.

## Further Study

- [`table/block_fetcher_sync_and_async.h` at `3f56cbf4`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher_sync_and_async.h) — 216 lines that are the whole read path, compiled twice. Worth reading before item 23.
- [`include/rocksdb/advanced_compression.h` L325-L435](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/advanced_compression.h#L325-L435) — the `Decompressor` interface, including the `WorkingArea` / `ManagedWorkingArea` protocol this lesson did not use.
- [`util/compression.cc` L1501-L1600](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/compression.cc#L1501-L1600) — `BuiltinDecompressorV2`, where the two exceptions to the size encoding live.
- **The 12-23 Daily Diff's `xeno-codec` item** ([`2026-12-23` digest](../2026-12-23-postgres-capstone/daily-diff.md)) — zero-decompression AVX2 columnar queries, carried three editions specifically as the counterpoint to §5. RocksDB's hard split is *decompress the whole block, then parse*; that work queries the compressed representation directly. The reason RocksDB cannot is §1: the parse unit and the compression unit are the same block, and the checksum covers the compressed bytes.

## Next Steps

1. **Settle the lesson 02 anomaly.** The `verify_and_reconstruct_read` retry is now the named hypothesis with a line number. Check whether `sst_dump` prints its pair before or after a retry, and whether its legacy `block-based(old version)` fallback re-reads the block. Item 08 is the right place.
2. **Measure whether the partition gap is reachable.** Write a tiny program that calls `TableFactory::NewTableReader` directly with `prefetch_index_and_filter_in_cache = false` and then `VerifyChecksum()`. If a corrupt partition passes, the `FIXME?` is a live bug and not merely untidy. Item 05 or 06.
3. **Carry the §3.2 walk into item 05.** The index block could not be decoded this run because its values are delta-encoded (`use_value_delta_escape`); the trailer walk recovered its boundaries anyway. Item 05 should decode the index and confirm it agrees with the walk block for block.
4. **Quantify the filter-partition fatality.** Item 06 should check whether `ignore_unknown_options` / `paranoid_checks` or any repair path lets a DB open with a damaged filter partition, and what `repair.cc` does with one.

## Sources

Read this run with `get_file_contents` at the pinned commit `3f56cbf410d680da46af16e6f19ab10da52be2f5`:

- [`table/block_fetcher.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.h)
- [`table/block_fetcher.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher.cc)
- [`table/block_fetcher_sync_and_async.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_fetcher_sync_and_async.h)
- [`table/block_based/reader_common.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/reader_common.cc)
- [`table/format.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.h)
- [`table/format.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/format.cc)
- [`table/block_based/block_based_table_reader.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.h)
- [`table/block_based/block_based_table_reader.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/block_based_table_reader.cc)
- [`table/block_based/uncompression_dict_reader.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/table/block_based/uncompression_dict_reader.cc)
- [`include/rocksdb/advanced_compression.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/advanced_compression.h)
- [`include/rocksdb/table.h`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/include/rocksdb/table.h)
- [`util/compression.cc`](https://github.com/facebook/rocksdb/blob/3f56cbf410d680da46af16e6f19ab10da52be2f5/util/compression.cc)

Local artefacts (not links): `/usr/include/rocksdb/table.h` and `/usr/include/rocksdb/compression_type.h` from `librocksdb-dev` 8.9.1-2, and `sst_dump` / `librocksdb.so.8.9.1` from the same packages.

## Takeaways

- **Five bytes, two jobs, and the second one is not a checksum.** One byte says how the payload is encoded; four say what it is *and where it belongs*. At `format_version ≥ 6` the position term is additive and separable, which is why `kNoChecksum` still catches a misplaced block and why the error string can print a reproducible reference value.
- **The four checksum algorithms are four different functions, not four spellings.** Only `kCRC32c` is masked; only `kXXH3` — the default — leaves the compression byte out of the hash and xors in `byte * 0x6b9083d9` instead. A decoder that assumes one shape silently produces a plausible wrong number for the other, which is the §3.1 trap in miniature.
- **The trailer is a parse, not just a check.** Thirteen data blocks in four files and 235 blocks in a fifth were recovered from the checksum alone, with zero ambiguity over ~300,000 candidate lengths. Integrity and framing are the same four bytes.
- **`BlockFetcher` is a buffer-placement machine with a checksum in the middle.** Six possible homes for the bytes, a 5,000-byte stack bet the code admits may be wrong, and an ownership decision deferred to `GetBlockContents()`. The verification path deliberately takes the slowest of the six.
- **Verification coverage is narrower than the API name suggests, and the measurement proves it.** 205 computes with 32 partitions and 205 without. Partitions are covered by open-time prefetch, not by `VerifyChecksum()` — and one flipped bit in a Bloom filter partition, which carries no data at all, stops the database from opening.
- **`verify_checksums = false` is not a tuning knob; it is a choice between detected and served.** The same corrupt file returns `Corruption` with the exact offset and size, or `OK` with a `w` where a `v` was written. There is nothing underneath.
