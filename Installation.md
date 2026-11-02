# Installation

There are no packages yet: Heptazip is built from source (Linux) or downloaded from
the CI (Windows). The command-line program is called `7zz`, as in 7-Zip.

## Linux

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

1. On GitHub open **Actions**, pick the latest successful **CI** run on the `develop`
   branch, and download the **heptazip-windows-x64-msvc** artifact at the bottom of
   the page (requires GitHub access).
2. Extract the zip into a folder: `7zFM.exe` (file manager), `7zG.exe` (compression
   dialogs), `7z.exe` (command line), `7z.dll` (codecs), `7-zip.dll` (Explorer
   menu). All files must stay in the same folder.
3. Run `7zFM.exe`. The executables are not signed: Windows SmartScreen asks for
   confirmation ("More info" → "Run anyway").

No installation is needed, and Heptazip coexists with an installed 7-Zip: settings,
codecs, file associations and the Explorer extension are kept separate.

### Command line only

The **7zz-windows-x64-mingw** artifact contains `7zz.exe`, a single static executable.

### Building on Windows

With Visual Studio 2022 or later ("Desktop development with C++" workload):

```bat
tools\windows\build-msvc.bat out-msvc
```
