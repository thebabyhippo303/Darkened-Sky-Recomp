# Provenance

## Game input (not in this repository)

- Darkened Skye, GameCube `GDQE7L`, SHA-256 of `main.dol`: `c310505f63cd4f145b42da5f1b2505c6cdba2e460809b7b62f3a190bbbbdc15e`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.4

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `darkened-skye-gdqe7l-linux-x86_64.run` | `d8ef2c46c325c4d3686004c2c322174b3c3bc75f85a629f17709b6e8c4e36c9d` |
| Windows x64 | `darkened-skye-gdqe7l-windows-x86_64.exe` | `87a663b773862678fb258da69c2357fc6d07973aa74b1fdc3e0fddb802b502f0` |
| Android arm64 | `darkened-skye-gdqe7l-android-arm64.apk` | `398e9a9c43ea562b0013fd1bb5f7aa243a2ca452d2cca9165042f8421075f1e5` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `5edcd97a8040bb4d02544514998df20b15785244` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.24` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `66c75eb4c045be1be1324e05ce33ac24fa9ce8c0` |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a program from the game's name and code. They contain no game art.
