# Quale metodo usare

Misure su silesia (212 MB, testi e binari), i7-12700H, 20 thread in compressione. La
decompressione è quella del benchmark di mercato (LZMA2 e zstd) o su un thread (brotli,
Deflate): un ordine di grandezza, non un confronto al megabyte.

| Metodo | Comando | Rapporto | Compressione | Decompressione | Quando |
|---|---|---|---|---|---|
| LZMA2 | `-mx5` (default) | 23,40% | 10 MB/s | ~170 MB/s | archivi da conservare, compatibili con ogni 7-Zip |
| LZMA2 | `-mx9` | 22,97% | 5 MB/s | ~110 MB/s | il rapporto massimo |
| brotli | `-m0=brotli -mx11` | 23,66% | 2,7 MB/s | 445 MB/s (1,2 GB/s con 20 thread) | si comprime una volta, si estrae molte volte |
| brotli | `-m0=brotli -mx5` | 28,28% | 221 MB/s | 518 MB/s | equilibrato |
| zstd | `-m0=zstd -mx19` | 24,93% | 10 MB/s | ~1300 MB/s | estrazione velocissima |
| zstd | `-m0=zstd -mx3` | 31,24% | 1100 MB/s | ~1200 MB/s | backup veloci |
| Deflate (gzip/zip) | `-tgzip -mx3` | 31,85% | 820 MB/s | ~800 MB/s | massima compatibilità (gzip, unzip) |
| FLOAT | automatico | BF16 ~66% | ~1 GB/s | ~1,6 GB/s | pesi dei modelli AI |

- **Compatibilità**: LZMA2, Deflate e gli altri metodi standard si aprono con qualunque
  7-Zip; zstd e brotli con Heptazip e 7-Zip-zstd; FLOAT solo con Heptazip.
- **Livelli**: `-mx0`..`-mx9` (zstd fino a 22, brotli fino a 11).
