<p align="center"><img alt="Heptazip" src="https://raw.githubusercontent.com/mariotrombino76/heptazip/develop/docs/logo/heptazip-logo.svg" width="420"></p>

🇬🇧 [English](Home-en)

# Heptazip

**Heptazip** è un fork moderno e ad alte prestazioni di [7-Zip](https://www.7-zip.org)
26.05 di Igor Pavlov: stessi comandi e stessi archivi, ma più veloce, parallelo dove
7-Zip non lo è, con metodi nuovi (zstd, brotli, FLOAT per i modelli AI), la creazione di immagini ISO e
una GUI per Windows con il motore di Heptazip.

> Heptazip non è un prodotto ufficiale di 7-Zip. Gli archivi `.7z` con i metodi
> standard (LZMA, LZMA2, PPMd, BZip2, Deflate) si aprono con qualunque 7-Zip.

## In breve

| | Heptazip | 7-Zip 26.05 |
|---|---|---|
| LZMA2 `-mx5` (silesia, 20 thread) | **23,22% a 16,4 MB/s**, decompressione **580 MB/s** | 23,40% a 9,4 MB/s, 221 MB/s |
| gzip/zip `-mx5` | **30,61% a 105 MB/s** | 30,96% a 13 MB/s |
| gzip `-mx3` | **31,85% a 790 MB/s** | — (pigz -6: 32,20% a 324 MB/s) |
| Decompressione Deflate (1 thread) | **~800 MB/s** | ~300 MB/s |
| Pesi AI BF16 (Qwen3-0.6B) | **66,3% in 1 s** | 70,2% in 90 s (LZMA2) |
| Brotli `-mx11` nei `.7z` | **23,66%**, decompressione 1,3 GB/s | — |
| BWT nei `.7z` (`-m0=bwt`, testi) | **22,41% a 72 MB/s** | — (LZMA2 `-mx9`: 22,97% a 4,6 MB/s) |
| Estrazione e compressione di più folder `.7z` | **in parallelo** | sequenziale |

Misure del 2026-11-05; 7-Zip 26.05 è compilato con le sue routine assembly
(`cmpl_gcc_x64.mak`). Dettagli e limiti in [[Prestazioni]].

## Pagine

- [[Installazione]]: Linux e Windows
- [[Guida rapida]]: i comandi più usati
- [[Quale metodo usare]]: LZMA2, zstd, brotli, Deflate, FLOAT
- [[Prestazioni]]: confronto con 7-Zip, zstd, xz, brotli, pigz, libdeflate
- [[Compatibilità]]: con 7-Zip, 7-Zip-zstd, gzip, Ark, File Roller
- [[Domande frequenti]]
- [[Sviluppo]]: compilare, test, come contribuire

Il codice è su [GitHub](https://github.com/mariotrombino76/heptazip); i documenti
tecnici (una nota per ogni scelta, con le misure) sono in
[`docs/design`](https://github.com/mariotrombino76/heptazip/tree/develop/docs/design).
