# Compatibilità

| Con | Cosa |
|---|---|
| **7-Zip** (ogni versione) | legge e scrive gli stessi formati; gli archivi `.7z` con i metodi standard si scambiano nei due sensi. zstd, brotli e FLOAT non si aprono con 7-Zip |
| **7-Zip-zstd** | zstd (`0x4F71101`) e brotli (`0x4F71102`) nello stesso formato: archivi scambiati nei due sensi (verificato a ogni modifica dalla CI con la release ufficiale) |
| **gzip, unzip, zlib, pigz** | i `.gz` e `.zip` di Heptazip sono standard, anche quelli compressi in parallelo |
| **Ark (KDE)** | esegue `7z`: `sudo ln -sf /usr/local/bin/7zz /usr/local/bin/7z` |
| **File Roller (GNOME)** | usa `7zz` se è nel PATH |
| **7-Zip installato su Windows** | convivono: impostazioni in `HKCU\Software\Heptazip`, codec e associazioni separati, estensione di Explorer con un CLSID proprio; le traduzioni di 7-Zip (`Lang\*.txt`) funzionano |

La prima riga del banner di `7zz` resta quella di 7-Zip (`7-Zip (z) 26.05 ...`, poi
`Heptazip 26.05-m1 ...`): i programmi che leggono la versione di 7-Zip continuano a
funzionare.
