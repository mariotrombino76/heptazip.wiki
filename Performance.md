# Performance

The full measurements, reproducible with `tools/bench/market-bench.py`, are in
[`docs/benchmark-mercato.md`](https://github.com/mariotrombino76/heptazip/blob/develop/docs/benchmark-mercato.md).
Machine: i7-12700H (20 threads), files on `/dev/shm`.

## gzip (silesia, 212 MB)

| | Ratio | Compression | Decompression (1 thread) |
|---|---|---|---|
| **Heptazip `-mx1`** | 32.78% | **1036 MB/s** | 796 MB/s |
| **Heptazip `-mx3`** | 31.85% | **820 MB/s** | 810 MB/s |
| **Heptazip `-mx5`** | **30.61%** | 104 MB/s | 804 MB/s |
| 7-Zip 26.05 `-mx5` | 30.96% | 12 MB/s | 300 MB/s |
| pigz -6 (20 threads) | 32.20% | 332 MB/s | 323 MB/s |
| pigz -9 (20 threads) | 31.92% | 152 MB/s | 318 MB/s |
| libdeflate -6 (1 thread) | 31.85% | 139 MB/s | 806 MB/s |
| gzip -6 | 32.19% | 38 MB/s | 245 MB/s |

## LZMA2 (silesia, 212 MB, 20 threads)

| | Ratio | Compression | Decompression |
|---|---|---|---|
| **Heptazip `-mx1`** | 27.88% | **197 MB/s** | **933 MB/s** |
| 7-Zip 26.05 `-mx1` | 27.88% | 189 MB/s | 604 MB/s |
| xz -1 -T0 | 27.74% | 112 MB/s | 894 MB/s |
| **Heptazip `-mx5`** | **23.22%** | **15.5 MB/s** | 560 MB/s |
| 7-Zip 26.05 `-mx5` | 23.40% | 9.2 MB/s | 159 MB/s |
| xz -6 -T0 | 23.35% | 13.3 MB/s | **595 MB/s** |
| **Heptazip `-mx9`** | **22.97%** | **8.1 MB/s** | 148 MB/s |
| 7-Zip 26.05 `-mx9` | 22.97% | 4.5 MB/s | 104 MB/s |
| xz -9 -T0 | 23.01% | 2.9 MB/s | **156 MB/s** |

Heptazip's and 7-Zip's `.7z` archives at `-mx1` and `-mx9` are byte-for-byte identical;
at `-mx5` Heptazip uses word size 64, 32 MiB blocks and a 16 MiB dictionary (half the
compression memory), and the archive still opens with any 7-Zip.
With a single block in flight (medium files, `-mx9`, plain LZMA) the match finder runs on
several threads with identical archives: `-mx9` from 5.0 to 8.1 MB/s.

## Zip extraction (files in parallel)

The files of a zip are independent streams: Heptazip decodes them on several threads and
replays, in order, the same per-file results as the single-thread extraction
(`-mpfd=off` disables it). Times of `7zz t` with 1 and 8 threads:

| Archive (`-tzip -mx5`) | 1 thread | 8 threads |
|---|---|---|
| silesia (12 files, 203 MB) | 0.25 s | **0.13 s** |
| 1285 files with AES-256 (110 MB) | 0.45 s | **0.13 s** |
| 1200 source files (27 MB) | 0.021 s | **0.010 s** |

With ZipCrypto the biggest file stays the limit (a serial byte cipher, ~156 MB/s).

## What makes Heptazip faster

- **Parallel block Deflate**, compressed by libdeflate, in a single standard stream.
- **Deflate decoder** rewritten with libdeflate's techniques (2.7-3 times 7-Zip).
- **`.7z` folders extracted and compressed in parallel**, with byte-for-byte identical archives;
  **zip files extracted in parallel** with the same per-file results.
- **brotli and zstd** in `.7z`, with frames compressed and decompressed in parallel.
- **BWT** (`-m0=bwt`, libbsc): on text it beats LZMA2 `-mx9` by half a point at 9 times the
  speed (silesia 22.41% at 72 MB/s); for binaries LZMA2 stays better.
- **FLOAT**: a method for AI model weights (Huffman on the exponents, context-based
  rANS for quantized GGUF files).
- **LZMA2**: assembly decoder enabled by default, from level 5 blocks equal to the
  dictionary of the level (more threads in decompression) and word size 64; at `-mx5` a
  16 MiB dictionary in the 32 MiB blocks.
- CRC32 with PCLMULQDQ, optimized match finders.
