# Development

## Branches and workflow

| branch | contents |
|---|---|
| `develop` | development: base for pull requests |
| `modern` | stable line, updated at every release |
| `main` | original 7-Zip 26.05, for reference |

Every change: an **issue**, a branch from `develop` (`type/number-description`), commits,
a **pull request** to `develop`. The CI (GitHub Actions) builds and tests every PR:

- GCC and Clang with the full CTest suite, ASan + UBSan;
- GCC makefile (Linux) and MinGW (Windows, `7zz.exe` tested on a Windows runner);
- MSVC: `7z.dll`, `7zFM`, `7zG`, `7z.exe` tested on Windows;
- interoperability with 7-Zip-zstd (zstd and brotli both ways).

## Building and testing

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
ctest --test-dir build -j4
```

CMake options, sanitizers, fuzzing, ARM64 builds and benchmark tools are described
in [`BUILD-modern.md`](https://github.com/mariotrombino76/heptazip/blob/develop/BUILD-modern.md).

## Design documents

Every important choice has a note in
[`docs/design`](https://github.com/mariotrombino76/heptazip/tree/develop/docs/design)
with the problem, measurements, rejected alternatives and tests: parallel extraction
and compression of folders, zstd, match finders, the FLOAT method, fuzzing, parallel
Deflate, fast levels, the Deflate decoder, libdeflate, brotli, and also the research
that ended with a negative result (a new LZ algorithm, design 0013).

## Third-party code

In `third_party/`: zstd (BSD), libdeflate (MIT, with documented changes), brotli
(MIT). The 7-Zip code remains under its own licenses (LGPL with the unRAR restriction);
the Heptazip code is BSD-2-Clause.
