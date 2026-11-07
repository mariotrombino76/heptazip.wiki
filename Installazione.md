# Installazione

I pacchetti sono nelle [release](https://github.com/mariotrombino76/heptazip/releases/latest) su GitHub, con le somme `SHA256SUMS`. Il programma
da riga di comando si chiama `7zz`, come in 7-Zip.

## Linux

### Pacchetto

`heptazip-<versione>-linux-x64.tar.xz` contiene `7zz` statico per x86-64, con le routine
assembly:

```sh
tar -xJf heptazip-26.05-m3-linux-x64.tar.xz
sudo install -m 755 heptazip-26.05-m3-linux-x64/7zz /usr/local/bin/7zz
7zz                                 # banner e aiuto
```

### Dai sorgenti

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

1. Scarica `heptazip-<versione>-windows-x64.zip` dalle [release](https://github.com/mariotrombino76/heptazip/releases/latest).
2. Estrai lo zip in una cartella: `7zFM.exe` (file manager), `7zG.exe` (finestre di
   compressione), `7z.exe` (riga di comando), `7z.dll` (codec), `7-zip.dll` (menu di
   Explorer), `7zz.exe` (a sé stante) e la cartella `Lang` con le lingue dell'interfaccia.
   Tutti i file devono restare nella stessa cartella.
3. Avvia `7zFM.exe`. Gli eseguibili non sono firmati: Windows SmartScreen chiede
   conferma ("Ulteriori informazioni" → "Esegui comunque").

7zFM e 7zG partono nella lingua di Windows (dalla 26.05-m3; le 92 lingue di 7-Zip, con le
voci nuove di Heptazip in italiano e inglese); si cambia da Strumenti > Opzioni > Lingua.

Non serve installazione e Heptazip convive con 7-Zip installato: impostazioni, codec,
associazioni dei file ed estensione di Explorer sono separati.

### Solo riga di comando

`7zz.exe`, nello stesso zip, è un unico eseguibile statico: basta copiarlo dove serve.
Le build di ogni push sono anche tra gli artefatti di **Actions** (CI) su `develop`.

### Compilare su Windows

Con Visual Studio 2022 o successivo (carico di lavoro "Sviluppo di applicazioni desktop
con C++"):

```bat
tools\windows\build-msvc.bat out-msvc
```
