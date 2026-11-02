# Prestazioni

Le misure complete, ripetibili con `tools/bench/market-bench.py`, sono in
[`docs/benchmark-mercato.md`](https://github.com/mariotrombino76/heptazip/blob/develop/docs/benchmark-mercato.md).
Macchina: i7-12700H (20 thread), file su `/dev/shm`.

## gzip (silesia, 212 MB)

| | Rapporto | Compressione | Decompressione (1 thread) |
|---|---|---|---|
| **Heptazip `-mx1`** | 32,78% | **1036 MB/s** | 796 MB/s |
| **Heptazip `-mx3`** | 31,85% | **820 MB/s** | 810 MB/s |
| **Heptazip `-mx5`** | **30,61%** | 104 MB/s | 804 MB/s |
| 7-Zip 26.05 `-mx5` | 30,96% | 12 MB/s | 300 MB/s |
| pigz -6 (20 thread) | 32,20% | 332 MB/s | 323 MB/s |
| pigz -9 (20 thread) | 31,92% | 152 MB/s | 318 MB/s |
| libdeflate -6 (1 thread) | 31,85% | 139 MB/s | 806 MB/s |
| gzip -6 | 32,19% | 38 MB/s | 245 MB/s |

## Cosa rende Heptazip più veloce

- **Deflate a blocchi in parallelo**, compressi da libdeflate, in un solo stream standard.
- **Decoder Deflate** riscritto con le tecniche di libdeflate (2,7-3 volte 7-Zip).
- **Folder `.7z` estratti e compressi in parallelo**, con archivi identici byte per byte.
- **brotli e zstd** nei `.7z`, con frame compressi e decompressi in parallelo.
- **FLOAT**: un metodo per i pesi dei modelli AI (Huffman sugli esponenti, rANS a
  contesti per i GGUF quantizzati).
- CRC32 con PCLMULQDQ, match finder ottimizzati, assembly attivo di default.
