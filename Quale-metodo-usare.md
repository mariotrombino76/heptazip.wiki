# Quale metodo usare

Misure su silesia (212 MB, testi e binari), i7-12700H, 20 thread in compressione e in
decompressione (Deflate su un thread), benchmark di mercato del 2026-11-05: un ordine di
grandezza, non un confronto al megabyte.

| Metodo | Comando | Rapporto | Compressione | Decompressione | Quando |
|---|---|---|---|---|---|
| LZMA2 | `-mx5` (default) | 23,22% | 16,4 MB/s | 580 MB/s | archivi da conservare, compatibili con ogni 7-Zip |
| LZMA2 | `-mx9` | 22,97% | 7,8 MB/s | ~145 MB/s | il rapporto massimo compatibile con 7-Zip |
| BWT | `-m0=bwt` | **22,41%** | 72 MB/s | 114 MB/s | testi, sorgenti, dati strutturati (solo Heptazip; webster 16% contro 20% di LZMA2) |
| BWT | `-m0=bwt -mx3` | 22,85% | 102 MB/s | 237 MB/s | testi, più veloce |
| brotli | `-m0=brotli -mx11` | 23,66% | 2,8 MB/s | 1,3 GB/s (20 thread) | si comprime una volta, si estrae molte volte |
| brotli | `-m0=brotli -mx5` | 28,28% | 234 MB/s | ~1,9 GB/s (20 thread) | equilibrato |
| zstd | `-m0=zstd -mx19` | 24,93% | 10 MB/s | ~1200 MB/s | estrazione velocissima |
| zstd | `-m0=zstd -mx3` | 31,24% | 1040 MB/s | ~1180 MB/s | backup veloci |
| Deflate (gzip/zip) | `-tgzip -mx3` | 31,85% | 790 MB/s | ~780 MB/s | massima compatibilità (gzip, unzip) |
| FLOAT | automatico | BF16 ~66% | ~1 GB/s | ~1,6 GB/s | pesi dei modelli AI |

- **Compatibilità**: LZMA2, Deflate e gli altri metodi standard si aprono con qualunque
  7-Zip; zstd e brotli con Heptazip e 7-Zip-zstd; FLOAT solo con Heptazip.
- **Livelli**: `-mx0`..`-mx9` (zstd fino a 22, brotli fino a 11).
- **LZMA2 dal livello 5**: dimensione parola 64 (come xz) e blocchi grandi quanto il
  dizionario del livello (a `-mx5` 32 MiB, con dizionario di 16 MiB per risparmiare
  memoria), così la decompressione usa più thread: `-mx5` comprime meglio e più in
  fretta di xz -6 e decomprime al 91% della sua velocità; gli archivi restano standard.
