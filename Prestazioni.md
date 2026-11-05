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

## LZMA2 (silesia, 212 MB, 20 thread)

| | Rapporto | Compressione | Decompressione |
|---|---|---|---|
| **Heptazip `-mx1`** | 27,88% | **197 MB/s** | **933 MB/s** |
| 7-Zip 26.05 `-mx1` | 27,88% | 189 MB/s | 604 MB/s |
| xz -1 -T0 | 27,74% | 112 MB/s | 894 MB/s |
| **Heptazip `-mx5`** | **23,22%** | **15,5 MB/s** | 560 MB/s |
| 7-Zip 26.05 `-mx5` | 23,40% | 9,2 MB/s | 159 MB/s |
| xz -6 -T0 | 23,35% | 13,3 MB/s | **595 MB/s** |
| **Heptazip `-mx9`** | **22,97%** | **8,1 MB/s** | 148 MB/s |
| 7-Zip 26.05 `-mx9` | 22,97% | 4,5 MB/s | 104 MB/s |
| xz -9 -T0 | 23,01% | 2,9 MB/s | **156 MB/s** |

Gli archivi `.7z` di Heptazip e di 7-Zip ai livelli `-mx1` e `-mx9` sono identici byte per
byte; a `-mx5` Heptazip usa dimensione parola 64, blocchi da 32 MiB e un dizionario di 16 MiB
(metà della memoria di compressione), e l'archivio resta leggibile da ogni 7-Zip.
Con un solo blocco in volo (file medi, `-mx9`, LZMA puro) il match finder lavora su più
thread con archivi identici: `-mx9` da 5,0 a 8,1 MB/s.

## Estrazione zip (file in parallelo)

I file di uno zip sono flussi indipendenti: Heptazip li decodifica su più thread e riproduce
in ordine gli stessi risultati per file dell'estrazione a un thread (`-mpfd=off` la
disattiva). Tempi di `7zz t` con 1 e 8 thread:

| Archivio (`-tzip -mx5`) | 1 thread | 8 thread |
|---|---|---|
| silesia (12 file, 203 MB) | 0,25 s | **0,13 s** |
| 1285 file con AES-256 (110 MB) | 0,45 s | **0,13 s** |
| 1200 file sorgente (27 MB) | 0,021 s | **0,010 s** |

Con ZipCrypto il limite resta il file più grande (cifrario seriale a byte, ~156 MB/s).

## Cosa rende Heptazip più veloce

- **Deflate a blocchi in parallelo**, compressi da libdeflate, in un solo stream standard.
- **Decoder Deflate** riscritto con le tecniche di libdeflate (2,7-3 volte 7-Zip).
- **Folder `.7z` estratti e compressi in parallelo**, con archivi identici byte per byte;
  **file degli zip estratti in parallelo** con gli stessi risultati per file.
- **brotli e zstd** nei `.7z`, con frame compressi e decompressi in parallelo.
- **BWT** (`-m0=bwt`, libbsc): per i testi batte LZMA2 `-mx9` di mezzo punto a 9 volte la
  velocità (silesia 22,41% a 72 MB/s); sui binari resta meglio LZMA2.
- **FLOAT**: un metodo per i pesi dei modelli AI (Huffman sugli esponenti, rANS a
  contesti per i GGUF quantizzati).
- **LZMA2**: decoder assembly attivo di default, dal livello 5 blocchi pari al dizionario del livello
  (più thread in decompressione) e dimensione parola 64; a `-mx5` dizionario di 16 MiB
  nei blocchi da 32 MiB.
- CRC32 con PCLMULQDQ, match finder ottimizzati.
