# Guida rapida

I comandi e le opzioni sono quelli di 7-Zip (`7zz a`, `x`, `l`, `t`…): qui solo le
cose più utili e quelle nuove di Heptazip.

## Comprimere

```sh
7zz a archivio.7z cartella/              # 7z, LZMA2 -mx5 (default)
7zz a -mx9 archivio.7z cartella/         # massimo rapporto con LZMA2
7zz a -m0=zstd -mx3 archivio.7z dati/    # molto veloce
7zz a -m0=brotli -mx11 archivio.7z dati/ # ottimo rapporto, decompressione veloce
7zz a -m0=bwt archivio.7z testi/         # testi e dati strutturati (solo Heptazip)
7zz a archivio.zip cartella/             # zip (Deflate in parallelo)
7zz a -tgzip -mx3 file.gz file           # gzip veloce (790 MB/s su 20 thread)
```

## Estrarre e controllare

```sh
7zz x archivio.7z                        # estrae con i percorsi
7zz x archivio.7z -odestinazione/
7zz t archivio.7z                        # test di integrità
7zz l archivio.7z                        # elenco
7zz l -json archivio.7z                  # elenco in JSON (per gli script)
```

## Thread e parallelismo

- `-mmtN` limita i thread (default: tutti).
- `-mpfd=off` / `-mpfc=off` disattivano l'estrazione / compressione parallela dei folder
  `.7z` (attive di default; l'archivio è identico in ogni caso); `-mpfd=off` vale anche
  per l'estrazione degli zip.
- I file gzip, zip e brotli prodotti sono **identici** con qualunque numero di thread.

## Modelli AI

```sh
7zz a modello.7z model.safetensors       # FLOAT automatico per .safetensors e .gguf
7zz a -mf=off modello.7z model.safetensors   # senza FLOAT: archivio apribile con 7-Zip
```

## Aiuto integrato

```sh
7zz                                      # comandi e opzioni, con i metodi e i parametri di Heptazip
7zz i                                    # formati e metodi presenti in questa build
7zz l -slt archivio.7z                   # proprietà dei file, tra cui il metodo (Method = ...)
```

L'aiuto di `7zz` senza argomenti elenca i metodi del fork (`-m0=` ZSTD, BROTLI, BWT, FLOAT)
e i parametri `-mpfc`/`-mpfd` dalla versione successiva alla 26.05-m2 (nei sorgenti dal
6 novembre 2026); i pacchetti della 26.05-m2 mostrano ancora l'aiuto di 7-Zip più `-json`.
`7zz i` elenca i metodi in ogni versione.
