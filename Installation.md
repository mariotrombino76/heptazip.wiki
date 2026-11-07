# Installation

Packages are in the GitHub [releases](https://github.com/mariotrombino76/heptazip/releases/latest), with `SHA256SUMS`. The command-line
program is called `7zz`, as in 7-Zip.

## Linux

### Package

`heptazip-<version>-linux-x64.tar.xz` contains a static `7zz` for x86-64, with the
assembly routines:

```sh
tar -xJf heptazip-26.05-m3-linux-x64.tar.xz
sudo install -m 755 heptazip-26.05-m3-linux-x64/7zz /usr/local/bin/7zz
7zz                                 # banner and help
```

### From source

You need CMake (3.20+), GCC 13+ or Clang 18+, and Python 3 (for the tests).

```sh
git clone https://github.com/mariotrombino76/heptazip.git
cd heptazip
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
./build/7zz                         # banner and help
ctest --test-dir build              # optional: the test suite
sudo install -m 755 build/7zz /usr/local/bin/7zz
```

Optional: a MASM assembler (`asmc`, `uasm` or `jwasm`) enables the 7-Zip assembly
routines (LZMA decompression ~1.4 times faster); `-DSEVENZIP_NATIVE=ON` optimizes for
the build machine's CPU (the binary will not run on older CPUs).

To use Heptazip from desktop archive managers, see [[Compatibility]].

## Windows

### Full version (GUI)

1. Download `heptazip-<version>-windows-x64.zip` from the [releases](https://github.com/mariotrombino76/heptazip/releases/latest).
2. Extract the zip into a folder: `7zFM.exe` (file manager), `7zG.exe` (compression
   dialogs), `7z.exe` (command line), `7z.dll` (codecs), `7-zip.dll` (Explorer
   menu), the standalone `7zz.exe` and the `Lang` folder with the GUI languages. All
   files must stay in the same folder.
3. Run `7zFM.exe`. The executables are not signed: Windows SmartScreen asks for
   confirmation ("More info" → "Run anyway").

7zFM and 7zG start in the Windows language (since 26.05-m3; the 92 languages of 7-Zip,
with Heptazip's new entries in English and Italian); Tools > Options > Language changes it.

No installation is needed, and Heptazip coexists with an installed 7-Zip: settings,
codecs, file associations and the Explorer extension are kept separate.

### Command line only

`7zz.exe`, in the same zip, is a single static executable: copy it wherever you need it.
The builds of every push are also among the **Actions** (CI) artifacts on `develop`.

### Building on Windows

With Visual Studio 2022 or later ("Desktop development with C++" workload):

```bat
tools\windows\build-msvc.bat out-msvc
```
