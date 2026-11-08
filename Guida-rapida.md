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

## Estrarre un solo file

Il percorso è quello mostrato da `7zz l`; si possono indicare più file di seguito.

```sh
7zz x archivio.7z cartella/sub/b.txt -odest/   # ricrea il percorso: dest/cartella/sub/b.txt
7zz e archivio.7z cartella/sub/b.txt -odest/   # solo il file: dest/b.txt
7zz x archivio.7z b.txt -r                     # per nome, cercato in tutte le cartelle
7zz x archivio.7z '*.txt' -r                   # tutti i .txt (le virgolette fermano la shell)
7zz e -so archivio.7z cartella/a.txt           # contenuto a schermo o in una pipe
```

Gli archivi `.7z` sono solidi di default (i file sono compressi insieme a blocchi): per
estrarre un file il programma decomprime il suo blocco dall'inizio, quindi su archivi grandi
può volerci più del previsto. Se un archivio serve soprattutto per estrarre singoli file,
conviene crearlo non solido (`-ms=off`) o con blocchi piccoli (`-ms=64m`). Negli zip ogni
file è compresso da solo.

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

## Immagini ISO

Dalla versione successiva alla 26.05-m3 (oggi nel branch `develop`): 7-Zip legge le ISO,
Heptazip le crea.

```sh
7zz a -tiso disco.iso cartella/                     # ISO 9660 con Joliet (Windows) e Rock Ridge (Linux, macOS)
7zz a -tiso -mvol="DATI 2026" -snl disco.iso cartella/   # etichetta del volume; -snl conserva i link simbolici
7zz a disco.iso altro.txt                           # aggiunge a una ISO esistente (la riscrive)
7zz a -tiso -mjoliet=off disco.iso cartella/        # senza Joliet;  -mrr=off: senza Rock Ridge
```

File oltre 4 GB ammessi; l'etichetta accetta ASCII stampabile (32 caratteri, maiuscole e
minuscole conservate); dalla GUI basta scegliere `Iso` come formato. Non si scrive UDF.

**ISO avviabili** (BIOS e UEFI, anche da chiavetta). I percorsi sono quelli dentro
l'immagine: lanciare il comando dalla directory che diventa la radice. Esempio con una live
estratta (`7zz x live.iso`, poi togliere la cartella `[BOOT]`):

```sh
cd live/
7zz a -tiso ../nuova.iso -mboot=isolinux/isolinux.bin -mefi=boot/grub/efi.img \
    -mcatalog=isolinux/boot.cat -mmbr=isolinux/isohdpfx.bin -mvol="LIVE" .
```

`-mboot=` è l'immagine BIOS (isolinux.bin, o `eltorito.img` di GRUB; la boot info table
viene scritta da sola), `-mefi=` l'immagine UEFI (il file FAT con `EFI/BOOT/BOOTX64.EFI`),
`-mcatalog=` il file del catalogo (predefinito `boot.catalog`; se esiste già, come il vecchio
catalogo della live, viene sostituito), `-mmbr=` il codice di avvio dell'MBR per le chiavette
(`isohdpfx.bin` di syslinux: ogni live lo porta con sé). Senza `-mmbr` da chiavetta parte solo
l'UEFI; `-mhybrid=off` toglie del tutto l'MBR. Riscrivere una ISO avviabile (`7zz a live.iso
altro.txt`) conserva l'avvio; `7zz d live.iso "[BOOT]/2-Boot-NoEmul.img"` toglie una voce.
Collaudato con Alpine Linux in QEMU (SeaBIOS e OVMF, da CD e da disco USB).

## Aiuto integrato

```sh
7zz                                      # comandi e opzioni, con i metodi e i parametri di Heptazip
7zz i                                    # formati e metodi presenti in questa build
7zz l -slt archivio.7z                   # proprietà dei file, tra cui il metodo (Method = ...)
```

L'aiuto di `7zz` senza argomenti elenca i metodi del fork (`-m0=` ZSTD, BROTLI, BWT, FLOAT)
e i parametri `-mpfc`/`-mpfd` dalla 26.05-m3; fino alla 26.05-m2 mostra l'aiuto di 7-Zip più
`-json`. `7zz i` elenca i metodi in ogni versione.
