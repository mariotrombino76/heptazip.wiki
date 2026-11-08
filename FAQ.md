# FAQ

**Is it safe? Are the archives the same as 7-Zip's?**
For the standard methods, yes: `.7z` archives with LZMA, LZMA2, PPMd, BZip2 or Deflate
open with any 7-Zip, and `.gz`/`.zip` files with any gzip or unzip. Every change goes through automated tests
(Linux, Windows, ARM64, sanitizers), differential tests against 7-Zip 26.05, and
fuzzing campaigns.

**Why is the program still called `7zz`?**
For compatibility with scripts, archive managers and habits: commands and options are
the same as 7-Zip's.

**Can I open an archive created by Heptazip with 7-Zip?**
Yes, if it uses the standard methods (default LZMA2). With `-m0=zstd`/`brotli` you need
Heptazip or 7-Zip-zstd; with `-m0=bwt` and with FLOAT (automatic for AI models) you need
Heptazip: `-mf=off` disables FLOAT. The method of an archive is shown by `7zz l -slt`.

**Can I create an ISO?**
Yes, from `develop` (it will be in the release after 26.05-m3): `7zz a -tiso disc.iso folder/`,
or `Iso` as the format in the Add dialog. ISO 9660 with Joliet and Rock Ridge, mountable on
Windows, Linux and macOS; bootable under BIOS and UEFI with `-mboot=`/`-mefi=` (from USB
sticks too, with `-mmbr=`). See [[Quick-start]].

**Why was it called Tensor7?**
That was the original name; it was changed on 2 November 2026 to avoid confusion with
a company of the same name.

**Is there a macOS version?**
Not tested yet: the CMake build is designed for Linux; the 7-Zip code supports
macOS, but it needs work and a dedicated CI.

**Where do I report a problem?**
In the repository's [issues](https://github.com/mariotrombino76/heptazip/issues).
