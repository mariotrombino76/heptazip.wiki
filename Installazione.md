# Installazione

Non ci sono ancora pacchetti: Heptazip si compila dai sorgenti (Linux) o si scarica
dalla CI (Windows). Il programma da riga di comando si chiama `7zz`, come in 7-Zip.

## Linux

Servono CMake (3.20+), GCC 13+ o Clang 18+ e Python 3 (per i test).

```sh
git clone https://github.com/mariotrombino76/heptazip.git
cd heptazip
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
./build/7zz                         # banner e aiuto
ctest --test-dir build              # facoltativo: la suite di test
sudo install -m 755 build/7zz /usr/local/bin/7zz
```

Facoltativi: un assembler MASM (`asmc`, `uasm` o `jwasm`) attiva le routine assembly di
7-Zip (decompressione LZMA ~1,4 volte più veloce); `-DSEVENZIP_NATIVE=ON` ottimizza per
la CPU della macchina (il binario non gira su CPU più vecchie).

Per usare Heptazip dai gestori di archivi del desktop vedi [[Compatibilità]].

## Windows

### Versione completa (GUI)

1. Su GitHub apri **Actions**, l'ultima esecuzione **CI** riuscita sul branch
   `develop`, e scarica in fondo l'artefatto **heptazip-windows-x64-msvc** (serve
   l'accesso a GitHub).
2. Estrai lo zip in una cartella: `7zFM.exe` (file manager), `7zG.exe` (finestre di
   compressione), `7z.exe` (riga di comando), `7z.dll` (codec), `7-zip.dll` (menu di
   Explorer). Tutti i file devono restare nella stessa cartella.
3. Avvia `7zFM.exe`. Gli eseguibili non sono firmati: Windows SmartScreen chiede
   conferma ("Ulteriori informazioni" → "Esegui comunque").

Non serve installazione e Heptazip convive con 7-Zip installato: impostazioni, codec,
associazioni dei file ed estensione di Explorer sono separati.

### Solo riga di comando

L'artefatto **7zz-windows-x64-mingw** contiene `7zz.exe`, un unico eseguibile statico.

### Compilare su Windows

Con Visual Studio 2022 o successivo (carico di lavoro "Sviluppo di applicazioni desktop
con C++"):

```bat
tools\windows\build-msvc.bat out-msvc
```
