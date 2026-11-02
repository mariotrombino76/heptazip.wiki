# Which method to use

Measured on silesia (212 MB, text and binaries), i7-12700H, 20 threads for
compression. Decompression figures come from the market benchmark (LZMA2 and zstd) or
from a single thread (brotli, Deflate): an order of magnitude, not a
megabyte-by-megabyte comparison.

| Method | Command | Ratio | Compression | Decompression | When |
|---|---|---|---|---|---|
| LZMA2 | `-mx5` (default) | 23.40% | 10 MB/s | ~170 MB/s | archives to keep, compatible with any 7-Zip |
| LZMA2 | `-mx9` | 22.97% | 5 MB/s | ~110 MB/s | the maximum ratio |
| brotli | `-m0=brotli -mx11` | 23.66% | 2.7 MB/s | 445 MB/s (1.2 GB/s with 20 threads) | compress once, extract many times |
| brotli | `-m0=brotli -mx5` | 28.28% | 221 MB/s | 518 MB/s | balanced |
| zstd | `-m0=zstd -mx19` | 24.93% | 10 MB/s | ~1300 MB/s | very fast extraction |
| zstd | `-m0=zstd -mx3` | 31.24% | 1100 MB/s | ~1200 MB/s | fast backups |
| Deflate (gzip/zip) | `-tgzip -mx3` | 31.85% | 820 MB/s | ~800 MB/s | maximum compatibility (gzip, unzip) |
| FLOAT | automatic | BF16 ~66% | ~1 GB/s | ~1.6 GB/s | AI model weights |

- **Compatibility**: LZMA2, Deflate and the other standard methods open with any
  7-Zip; zstd and brotli with Heptazip and 7-Zip-zstd; FLOAT only with Heptazip.
- **Levels**: `-mx0`..`-mx9` (zstd up to 22, brotli up to 11).
