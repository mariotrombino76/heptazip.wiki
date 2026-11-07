# Quick start

Commands and options are the same as in 7-Zip (`7zz a`, `x`, `l`, `t`…): this page
covers only the most useful ones and those new in Heptazip.

## Compressing

```sh
7zz a archive.7z folder/                 # 7z, LZMA2 -mx5 (default)
7zz a -mx9 archive.7z folder/            # maximum ratio with LZMA2
7zz a -m0=zstd -mx3 archive.7z data/     # very fast
7zz a -m0=brotli -mx11 archive.7z data/  # excellent ratio, fast decompression
7zz a -m0=bwt archive.7z texts/          # text and structured data (Heptazip only)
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

## Extracting a single file

The path is the one shown by `7zz l`; several files can be given in a row.

```sh
7zz x archive.7z folder/sub/b.txt -odest/      # recreates the path: dest/folder/sub/b.txt
7zz e archive.7z folder/sub/b.txt -odest/      # the file only: dest/b.txt
7zz x archive.7z b.txt -r                      # by name, searched in every folder
7zz x archive.7z '*.txt' -r                    # every .txt (the quotes stop the shell)
7zz e -so archive.7z folder/a.txt              # contents to the screen or into a pipe
```

`.7z` archives are solid by default (files are compressed together in blocks): to extract
one file the program decompresses its block from the start, so on large archives it can
take longer than expected. If an archive is mostly used to extract single files, create it
non-solid (`-ms=off`) or with small blocks (`-ms=64m`). In zip files each file is
compressed on its own.

## Threads and parallelism

- `-mmtN` limits the number of threads (default: all).
- `-mpfd=off` / `-mpfc=off` disable parallel extraction / compression of `.7z`
  folders (on by default; the archive is identical either way); `-mpfd=off` also
  applies to zip extraction.
- The gzip, zip and brotli files produced are **identical** with any number of threads.

## AI models

```sh
7zz a model.7z model.safetensors         # FLOAT automatic for .safetensors and .gguf
7zz a -mf=off model.7z model.safetensors     # without FLOAT: archive opens with 7-Zip
```

## ISO images

Since the version after 26.05-m3 (today in the `develop` branch): 7-Zip reads ISOs,
Heptazip creates them.

```sh
7zz a -tiso disc.iso folder/                        # ISO 9660 with Joliet (Windows) and Rock Ridge (Linux, macOS)
7zz a -tiso -mvol="DATA 2026" -snl disc.iso folder/     # volume label; -snl keeps symbolic links
7zz a disc.iso other.txt                            # adds to an existing ISO (rewrites it)
7zz a -tiso -mjoliet=off disc.iso folder/           # without Joliet;  -mrr=off: without Rock Ridge
```

Files over 4 GB are allowed; the label accepts upper-case letters, digits, `_` and space
(32 characters); from the GUI just pick `Iso` as the format. Bootable ISOs and UDF are not
created.

## Built-in help

```sh
7zz                                      # commands and switches, with Heptazip's methods and parameters
7zz i                                    # formats and methods present in this build
7zz l -slt archive.7z                    # file properties, including the method (Method = ...)
```

The help of `7zz` without arguments lists the fork's methods (`-m0=` ZSTD, BROTLI, BWT,
FLOAT) and the `-mpfc`/`-mpfd` parameters since 26.05-m3; up to 26.05-m2 it shows the
7-Zip help plus `-json`. `7zz i` lists the methods in every version.
