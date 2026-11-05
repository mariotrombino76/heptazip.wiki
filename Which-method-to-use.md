# Which method to use

Measured on silesia (212 MB, text and binaries), i7-12700H, 20 threads for
compression and decompression (Deflate on one thread), market benchmark of
2026-11-05: an order of magnitude, not a megabyte-by-megabyte comparison.

| Method | Command | Ratio | Compression | Decompression | When |
|---|---|---|---|---|---|
| LZMA2 | `-mx5` (default) | 23.22% | 16.4 MB/s | 580 MB/s | archives to keep, compatible with any 7-Zip |
| LZMA2 | `-mx9` | 22.97% | 7.8 MB/s | ~145 MB/s | the maximum ratio compatible with 7-Zip |
| BWT | `-m0=bwt` | **22.41%** | 72 MB/s | 114 MB/s | text, sources, structured data (Heptazip only; webster 16% vs 20% for LZMA2) |
| BWT | `-m0=bwt -mx3` | 22.85% | 102 MB/s | 237 MB/s | text, faster |
| brotli | `-m0=brotli -mx11` | 23.66% | 2.8 MB/s | 1.3 GB/s (20 threads) | compress once, extract many times |
| brotli | `-m0=brotli -mx5` | 28.28% | 234 MB/s | ~1.9 GB/s (20 threads) | balanced |
| zstd | `-m0=zstd -mx19` | 24.93% | 10 MB/s | ~1200 MB/s | very fast extraction |
| zstd | `-m0=zstd -mx3` | 31.24% | 1040 MB/s | ~1180 MB/s | fast backups |
| Deflate (gzip/zip) | `-tgzip -mx3` | 31.85% | 790 MB/s | ~780 MB/s | maximum compatibility (gzip, unzip) |
| FLOAT | automatic | BF16 ~66% | ~1 GB/s | ~1.6 GB/s | AI model weights |

- **Compatibility**: LZMA2, Deflate and the other standard methods open with any
  7-Zip; zstd and brotli with Heptazip and 7-Zip-zstd; FLOAT only with Heptazip.
- **Levels**: `-mx0`..`-mx9` (zstd up to 22, brotli up to 11).
- **LZMA2 from level 5**: word size 64 (like xz) and blocks as large as the dictionary
  of the level (32 MiB at `-mx5`, with a 16 MiB dictionary to save memory), so
  decompression uses more threads: `-mx5` compresses better and faster than xz -6
  and decompresses at 91% of its speed; the archives stay standard.
