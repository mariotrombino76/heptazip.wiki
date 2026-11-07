<p align="center"><img alt="Heptazip" src="https://raw.githubusercontent.com/mariotrombino76/heptazip/develop/docs/logo/heptazip-logo.svg" width="420"></p>

🇮🇹 [Italiano](Home)

# Heptazip

**Heptazip** is a modern, high-performance fork of Igor Pavlov's [7-Zip](https://www.7-zip.org)
26.05: same commands and same archives, but faster, parallel where 7-Zip is not,
with new methods (zstd, brotli, FLOAT for AI models), the creation of ISO images and a
Windows GUI running the Heptazip engine.

> Heptazip is not an official 7-Zip product. `.7z` archives using the standard methods
> (LZMA, LZMA2, PPMd, BZip2, Deflate) open with any 7-Zip.

## At a glance

| | Heptazip | 7-Zip 26.05 |
|---|---|---|
| LZMA2 `-mx5` (silesia, 20 threads) | **23.22% at 16.4 MB/s**, decompression **580 MB/s** | 23.40% at 9.4 MB/s, 221 MB/s |
| gzip/zip `-mx5` | **30.61% at 105 MB/s** | 30.96% at 13 MB/s |
| gzip `-mx3` | **31.85% at 790 MB/s** | — (pigz -6: 32.20% at 324 MB/s) |
| Deflate decompression (1 thread) | **~800 MB/s** | ~300 MB/s |
| BF16 AI weights (Qwen3-0.6B) | **66.3% in 1 s** | 70.2% in 90 s (LZMA2) |
| Brotli `-mx11` in `.7z` | **23.66%**, decompression 1.3 GB/s | — |
| BWT in `.7z` (`-m0=bwt`, text) | **22.41% at 72 MB/s** | — (LZMA2 `-mx9`: 22.97% at 4.6 MB/s) |
| Extracting and compressing multiple `.7z` folders | **in parallel** | sequential |

Measured on 2026-11-05; 7-Zip 26.05 is built with its assembly routines
(`cmpl_gcc_x64.mak`). Details and limits in [[Performance]].

## Pages

- [[Installation]]: Linux and Windows
- [[Quick start]]: the most common commands
- [[Which method to use]]: LZMA2, zstd, brotli, Deflate, FLOAT
- [[Performance]]: comparison with 7-Zip, zstd, xz, brotli, pigz, libdeflate
- [[Compatibility]]: with 7-Zip, 7-Zip-zstd, gzip, Ark, File Roller
- [[FAQ]]
- [[Development]]: building, testing, how to contribute

The code is on [GitHub](https://github.com/mariotrombino76/heptazip); the technical
documents (one note for each design choice, with measurements) are in
[`docs/design`](https://github.com/mariotrombino76/heptazip/tree/develop/docs/design).
