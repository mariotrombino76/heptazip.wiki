# Quick start

Commands and options are the same as in 7-Zip (`7zz a`, `x`, `l`, `t`…): this page
covers only the most useful ones and those new in Heptazip.

## Compressing

```sh
7zz a archive.7z folder/                 # 7z, LZMA2 -mx5 (default)
7zz a -mx9 archive.7z folder/            # maximum ratio with LZMA2
7zz a -m0=zstd -mx3 archive.7z data/     # very fast
7zz a -m0=brotli -mx11 archive.7z data/  # excellent ratio, fast decompression
7zz a archive.zip folder/                # zip (parallel Deflate)
7zz a -tgzip -mx3 file.gz file           # fast gzip (790 MB/s on 20 threads)
```

## Extracting and checking

```sh
7zz x archive.7z                         # extract with full paths
7zz x archive.7z -odestination/
7zz t archive.7z                         # integrity test
7zz l archive.7z                         # list
7zz l -json archive.7z                   # list as JSON (for scripts)
```

## Threads and parallelism

- `-mmtN` limits the number of threads (default: all).
- `-mpfd=off` / `-mpfc=off` disable parallel extraction / compression of `.7z`
  folders (on by default; the archive is identical either way).
- The gzip, zip and brotli files produced are **identical** with any number of threads.

## AI models

```sh
7zz a model.7z model.safetensors         # FLOAT automatic for .safetensors and .gguf
7zz a -mf=off model.7z model.safetensors     # without FLOAT: archive opens with 7-Zip
```
