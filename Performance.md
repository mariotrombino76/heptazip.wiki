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

## What makes Heptazip faster

- **Parallel block Deflate**, compressed by libdeflate, in a single standard stream.
- **Deflate decoder** rewritten with libdeflate's techniques (2.7-3 times 7-Zip).
- **`.7z` folders extracted and compressed in parallel**, with byte-for-byte identical archives.
- **brotli and zstd** in `.7z`, with frames compressed and decompressed in parallel.
- **FLOAT**: a method for AI model weights (Huffman on the exponents, context-based
  rANS for quantized GGUF files).
- CRC32 with PCLMULQDQ, optimized match finders, assembly enabled by default.
