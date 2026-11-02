# Sviluppo

## Branch e flusso di lavoro

| branch | contenuto |
|---|---|
| `develop` | sviluppo: base delle pull request |
| `modern` | linea stabile, aggiornata a ogni release |
| `main` | 7-Zip 26.05 originale, come riferimento |

Ogni modifica: una **issue**, un branch da `develop` (`tipo/numero-descrizione`), commit,
**pull request** verso `develop`. La CI (GitHub Actions) compila e prova ogni PR:

- GCC e Clang con la suite CTest completa, ASan + UBSan;
- makefile GCC (Linux) e MinGW (Windows, `7zz.exe` provato su un runner Windows);
- MSVC: `7z.dll`, `7zFM`, `7zG`, `7z.exe` provati su Windows;
- interoperabilità con 7-Zip-zstd (zstd e brotli nei due sensi).

## Compilare e provare

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
ctest --test-dir build -j4
```

Opzioni CMake, sanitizer, fuzzing, build ARM64 e strumenti di benchmark sono descritti
in [`BUILD-modern.md`](https://github.com/mariotrombino76/heptazip/blob/develop/BUILD-modern.md).

## Documenti di design

Ogni scelta importante ha una nota in
[`docs/design`](https://github.com/mariotrombino76/heptazip/tree/develop/docs/design)
con problema, misure, alternative scartate e test: estrazione e compressione parallele
dei folder, zstd, match finder, metodo FLOAT, fuzzing, Deflate parallelo, livelli
veloci, decoder Deflate, libdeflate, brotli, e anche le ricerche chiuse con esito
negativo (un nuovo algoritmo LZ, design 0013).

## Codice di terze parti

In `third_party/`: zstd (BSD), libdeflate (MIT, con modifiche documentate), brotli
(MIT). Il codice di 7-Zip resta sotto le sue licenze (LGPL con la restrizione unRAR);
il codice di Heptazip è BSD-2-Clause.
