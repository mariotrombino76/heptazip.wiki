# Prestazioni

Le misure complete, ripetibili con `tools/bench/market-bench.py`, sono in
[`docs/benchmark-mercato.md`](https://github.com/mariotrombino76/heptazip/blob/develop/docs/benchmark-mercato.md).
Macchina: i7-12700H (20 thread), file su `/dev/shm`; misure del 2026-11-05. 7-Zip 26.05 è
compilato con le sue routine assembly (`cmpl_gcc_x64.mak`), il build più veloce che i suoi
sorgenti documentano.

## gzip (silesia, 212 MB)

| | Rapporto | Compressione | Decompressione (1 thread) |
|---|---|---|---|
| **Heptazip `-mx1`** | 32,78% | **1018 MB/s** | 779 MB/s |
| **Heptazip `-mx3`** | 31,85% | **791 MB/s** | 782 MB/s |
| **Heptazip `-mx5`** | **30,61%** | 105 MB/s | 767 MB/s |
| 7-Zip 26.05 `-mx5` | 30,96% | 13 MB/s | 298 MB/s |
| pigz -6 (20 thread) | 32,20% | 324 MB/s | 305 MB/s |
| pigz -9 (20 thread) | 31,92% | 143 MB/s | 317 MB/s |
| libdeflate -6 (1 thread) | 31,85% | 139 MB/s | **904 MB/s** |
| gzip -6 | 32,19% | 37 MB/s | 242 MB/s |

## LZMA2 (silesia, 212 MB, 20 thread)

| | Rapporto | Compressione | Decompressione |
|---|---|---|---|
| **Heptazip `-mx1`** | 27,88% | **197 MB/s** | **932 MB/s** |
| 7-Zip 26.05 `-mx1` | 27,88% | 189 MB/s | 875 MB/s |
| xz -1 -T0 | 27,74% | 113 MB/s | 921 MB/s |
| **Heptazip `-mx5`** | **23,22%** | **16,4 MB/s** | 580 MB/s |
| 7-Zip 26.05 `-mx5` | 23,40% | 9,4 MB/s | 221 MB/s |
| xz -6 -T0 | 23,35% | 13,3 MB/s | **635 MB/s** |
| **Heptazip `-mx9`** | **22,97%** | **7,8 MB/s** | 143 MB/s |
| 7-Zip 26.05 `-mx9` | 22,97% | 4,6 MB/s | 148 MB/s |
| xz -9 -T0 | 23,01% | 2,9 MB/s | **158 MB/s** |

Gli archivi `.7z` di Heptazip e di 7-Zip ai livelli `-mx1` e `-mx9` sono identici byte per
byte; a `-mx5` Heptazip usa dimensione parola 64, blocchi da 32 MiB e un dizionario di 16 MiB
(metà della memoria di compressione), e l'archivio resta leggibile da ogni 7-Zip.
Con un solo blocco in volo (file medi, `-mx9`, LZMA puro) il match finder lavora su più
thread con archivi identici: `-mx9` a 7,8 MB/s contro 4,6 di 7-Zip.

Il decoder LZMA è lo stesso di 7-Zip (le sue routine assembly): a `-mx1` e `-mx9`, dove
gli archivi sono identici, la decompressione è alla pari, e il vantaggio a `-mx5` viene dai
blocchi più piccoli decodificati in parallelo. Un 7-Zip compilato senza assembly
(`makefile.gcc`) decomprime 1,4-1,5 volte più piano (615, 156 e 101 MB/s).

Il prezzo della velocità è il tempo di CPU: a `-mx5` Heptazip usa 93 s di CPU contro 58 di
7-Zip (103 di xz -6), a `-mx9` 90 contro 65, e a `-mx5` 1,4 GB di memoria contro 0,9.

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
- **Decoder Deflate** riscritto con le tecniche di libdeflate (2,6-2,9 volte 7-Zip).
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
