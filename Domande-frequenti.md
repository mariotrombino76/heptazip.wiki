# Domande frequenti

**È sicuro? Gli archivi sono gli stessi di 7-Zip?**
Per i metodi standard sì: gli archivi `.7z` con LZMA, LZMA2, PPMd, BZip2 o Deflate si
aprono con qualunque 7-Zip, e i `.gz`/`.zip` con qualunque gzip o unzip. Ogni modifica passa da test automatici
(Linux, Windows, ARM64, sanitizer), da test differenziali contro 7-Zip 26.05 e da
campagne di fuzzing.

**Perché il programma si chiama ancora `7zz`?**
Per compatibilità con script, gestori di archivi e abitudini: comandi e opzioni sono
quelli di 7-Zip.

**Posso aprire con 7-Zip un archivio creato da Heptazip?**
Sì, se usa i metodi standard (default LZMA2). Con `-m0=zstd`/`brotli` serve Heptazip o
7-Zip-zstd; con `-m0=bwt` e con FLOAT (automatico per i modelli AI) serve Heptazip:
`-mf=off` disattiva FLOAT. Il metodo di un archivio si legge con `7zz l -slt`.

**Posso creare una ISO?**
Sì, da `develop` (sarà nella release dopo la 26.05-m3): `7zz a -tiso disco.iso cartella/`,
o `Iso` nel formato del dialogo Aggiungi. ISO 9660 con Joliet e Rock Ridge, montabile su
Windows, Linux e macOS; avviabile in BIOS e UEFI con `-mboot=`/`-mefi=` (anche da chiavetta,
con `-mmbr=`). Vedi [[Guida-rapida]].

**Perché si chiamava Tensor7?**
Era il nome iniziale; è cambiato il 2 novembre 2026 per non confonderlo con una
società omonima.

**C'è una versione per macOS?**
Non ancora provata: la build CMake è pensata per Linux; il codice di 7-Zip supporta
macOS, ma serve lavoro e una CI dedicata.

**Dove segnalo un problema?**
Nelle [issue](https://github.com/mariotrombino76/heptazip/issues) del repository.
