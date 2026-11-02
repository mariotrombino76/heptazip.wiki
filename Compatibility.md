# Compatibility

| With | What |
|---|---|
| **7-Zip** (any version) | reads and writes the same formats; `.7z` archives with the standard methods can be exchanged both ways. zstd, brotli and FLOAT do not open with 7-Zip |
| **7-Zip-zstd** | zstd (`0x4F71101`) and brotli (`0x4F71102`) in the same format: archives exchanged both ways (checked by the CI against the official release on every change) |
| **gzip, unzip, zlib, pigz** | Heptazip's `.gz` and `.zip` files are standard, including those compressed in parallel |
| **Ark (KDE)** | runs `7z`: `sudo ln -sf /usr/local/bin/7zz /usr/local/bin/7z` |
| **File Roller (GNOME)** | uses `7zz` if it is in the PATH |
| **7-Zip installed on Windows** | they coexist: settings in `HKCU\Software\Heptazip`, separate codecs and associations, Explorer extension with its own CLSID; 7-Zip translations (`Lang\*.txt`) work |

The first line of the `7zz` banner stays the 7-Zip one (`7-Zip (z) 26.05 ...`, followed
by `Heptazip 26.05-m1 ...`): programs that read the 7-Zip version keep working.
