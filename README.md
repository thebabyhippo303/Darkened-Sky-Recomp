<div align="center">

# Darkened Skye

**Native static recompilation of *Darkened Skye* (GameCube, USA · `GDQE7L`) for Linux x86-64, Windows x64, and Android arm64**

[![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-blue.svg)](LICENSE)
[![Release: v0.1.5](https://img.shields.io/badge/Release-v0.1.5%20(Linux%20%2B%20Windows%20%2B%20Android)-brightgreen)](https://github.com/thebabyhippo303/Darkened-Sky-Recomp/releases/tag/v0.1.5)
[![Platform](https://img.shields.io/badge/platform-Linux%20x86--64%20%7C%20Windows%20x64%20%7C%20Android%20arm64-2f81f7.svg)](#quick-start)
[![Host: Kami-No-Shinden](https://img.shields.io/badge/host-Kami--No--Shinden%206d4b543-8957e5.svg)](https://github.com/thebabyhippo303/Kami-No-Shinden)
[![Lifter: Nimbus Lifter](https://img.shields.io/badge/lifter-Nimbus%20Lifter%2066c75eb-d29922.svg)](https://github.com/thebabyhippo303/Nimbus-Lifter)
[![Renderer: Eye of Providence](https://img.shields.io/badge/renderer-Eye%20of%20Providence%20v0.1.26-0e8a16.svg)](https://github.com/thebabyhippo303/eye-of-providence)
[![Visit nimbusrecomp.org](https://img.shields.io/badge/web-nimbusrecomp.org-ff69b4.svg)](https://nimbusrecomp.org)

<br>

<img src="docs/screenshots/forest.png" alt="Skye with her staff on the forest path in Darkened Skye running natively through Eye of Providence" width="760">

*Skye on the forest path with HUD, running natively through **Eye of Providence** (Direct GX Vulkan renderer, zero emulation, zero interpreter fallback).*

</div>

---

> **Playability Status:** Mostly playable according to DecompBuddy standards. A finished playthrough has not been completed yet.

> **Android Touch Controls:** On-screen touch controls are available in every game on Android — and always have been — alongside Bluetooth/USB controllers and handheld rumble (`F1` / on-screen Eye button → **Controls**). Any source reporting on a week-old `v0.1.x` build as an official release or claiming touch controls are missing is fake news; nothing has been publicly announced outside our personal subreddit (~12 weekly visitors).

## Standalone Single-File Releases

This standalone release was built as a streamlined single-file port packaging system for **Linux x86-64 (`.run`)**, **Windows x64 (`.exe`)**, and **Android arm64 (`.apk`)**.

- **More efficient & lightweight:** each game ships as one self-contained standalone launcher instead of a full multi-console hub, with direct intake for `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` discs.
- **Pre-built Aurora shader warmup:** ships with a verified initial Aurora shader pipeline table (`initial_pipeline_cache.db`, **64 pipelines**) precompiled at startup so shaders warm up before gameplay begins, while any unseen shaders still compile seamlessly on demand.
- **Same-day upgrades across every port:** because every title shares the same open packaging pipeline, once shader tooling or any new host, renderer, or launcher feature is integrated, **all ports can be updated together quickly** so every game receives the update together.

**Related standalone GameCube ports:**
[Beyblade VForce: Super Tournament Battle](https://github.com/thebabyhippo303/BeyBlade-VForce-GameCube-Recomp) (`GBTE70`) · [Darkened Skye](https://github.com/thebabyhippo303/Darkened-Sky-Recomp) (`GDQE7L`) · [Finding Nemo](https://github.com/thebabyhippo303/Finding-Nemo-Recomp) (`GNEE78`) · [Disney-Pixar Cars](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup) (`GKJE78`) · [Hello Kitty Roller Rescue](https://github.com/thebabyhippo303/Hello-Kitty-Roller-Rescue-GC-Recomp) (`GH6EAF`) · [TMNT 3: Mutant Nightmare](https://github.com/thebabyhippo303/TMNT3-GC-RECOMP) (`G3QEA4`) · [Samurai Jack: The Shadow of Aku](https://github.com/thebabyhippo303/Samurai-Jack-The-Shadow-of-Aku-GC-Recomp) (`GJCE8P`) · [BIONICLE Heroes](https://github.com/thebabyhippo303/Bionicle-heros-recomp) (`GVHE4F`) · [Power Rangers: Dino Thunder](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp) (`GRUE78`) · [BIONICLE](https://github.com/thebabyhippo303/Bionicle-GC-Recomp) (`GVOE69`) · [Teenage Mutant Ninja Turtles (2003)](https://github.com/thebabyhippo303/TMNT-GC-RECOMP) (`GTFEA4`) · [Battalion Wars](https://github.com/thebabyhippo303/Batallion-Wars-recomp) (`G8WE01`) · [Army Men: RTS](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-) (`GARE5H`) · [Godzilla: Destroy All Monsters Melee](https://github.com/thebabyhippo303/Godzilla-KOAM-GC-Recomp) (`GZDE70`) · [Harvest Moon: A Wonderful Life](https://github.com/thebabyhippo303/Harvest-Moon-AWL-GC-RECOMP) (`GYWEE9`) · [TMNT 2: Battle Nexus](https://github.com/thebabyhippo303/TMNT2-GC-RECOMP) (`GNIEA4`) · [Dragon Ball Z: Sagas, Budokai & Budokai 2](https://github.com/thebabyhippo303/SAGAS-BK-BK2-RECOMP-Rebuilt-on-the-new-Dev-Stack-to-feed-the-other-ports-made-with-it-) (`GZEE70`/`GD7E70`/`GZ3E70`) · **[TNRP GameCube Vault](https://github.com/thebabyhippo303/TNRP-GameCube-Vault)** (all 19 games in one package)

---

A native static-recompilation port of **Darkened Skye** (GameCube, USA, `GDQE7L`) built with the TNRP method and part of **[nimbusrecomp.org](https://nimbusrecomp.org)**: the game's PowerPC code is translated ahead of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)**) and compiled natively for your system. A clean GPL-3.0 host (**[Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden)**) supplies guest RAM, Flipper device registers, timing and interrupts, controllers, memory card, disc I/O, and audio DSP work, while **[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) (EoP)** renders graphics directly over Vulkan. There is no emulator and no interpreter anywhere in this project, and no fallback path.

> **No game code or assets are in this repository or in any release.** You must supply your own legally dumped disc of the USA release (`GDQE7L`). The launcher checks the game ID and `main.dol` SHA-256 (`c310505f…c15e`) before launching.

[Quick Start](#quick-start) · [What's in v0.1.5](#whats-in-v015) · [Gameplay](#gameplay) · [Controls](#controls) · [Bring-Up Notes](#bring-up-notes) · [License & Provenance](#license-and-provenance)

---

## Quick Start

### Prebuilt Launchers ([`v0.1.5` on Releases](https://github.com/thebabyhippo303/Darkened-Sky-Recomp/releases/tag/v0.1.5))

Download the standalone launcher for your platform, open it, pick your legally dumped USA `GDQE7L` disc, and press **Play** — no coding or build toolchain required.

| Platform | Download (`v0.1.5`) | Size | How to run |
| :--- | :--- | ---: | :--- |
| **Linux x86-64** | [`darkened-skye-gdqe7l-linux-x86_64.run`](https://github.com/thebabyhippo303/Darkened-Sky-Recomp/releases/download/v0.1.5/darkened-skye-gdqe7l-linux-x86_64.run) | 47.4 MiB | `chmod +x darkened-skye-gdqe7l-linux-x86_64.run && ./darkened-skye-gdqe7l-linux-x86_64.run` |
| **Windows x64** | [`darkened-skye-gdqe7l-windows-x86_64.exe`](https://github.com/thebabyhippo303/Darkened-Sky-Recomp/releases/download/v0.1.5/darkened-skye-gdqe7l-windows-x86_64.exe) | 48.3 MiB | Double-click to launch |
| **Android arm64** | [`darkened-skye-gdqe7l-android-arm64.apk`](https://github.com/thebabyhippo303/Darkened-Sky-Recomp/releases/download/v0.1.5/darkened-skye-gdqe7l-android-arm64.apk) | 59.1 MiB | Install APK, choose your disc, and tap **Play** |
| **Checksums** | [`SHA256SUMS`](https://github.com/thebabyhippo303/Darkened-Sky-Recomp/releases/download/v0.1.5/SHA256SUMS) | — | Verify download integrity |

**Supported disc formats:** `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` (including multi-part `.rar` archives on desktop).

---

## Rumble

Game vibration reaches controllers and Android handhelds, at 33% strength by default; `F1` → Controls → Rumble switches it off or changes the strength.

## Real-Time AI (A.P.I.S)

Eye of Providence `v0.1.26` integrates **[A.P.I.S — Asynchronous Pyramid Inference Shaders](https://github.com/thebabyhippo303/A.P.I.S-Asynchronous-Pyramid-Inference-Shaders)** for zero-stall real-time 4× texture upscaling directly on the GPU:

- **APIS Scout V2.1 (4×):** lightweight embedded real-time upscaler (~380K folded FP16 parameters) tailored for handhelds, iGPUs, and everyday GPUs.
- **APIS Worker V2 (4×):** higher-quality embedded real-time upscaler (~4.09M folded FP16 parameters) tailored for discrete GPUs.
- **Async off-thread compute & HD-pack lock:** runs on a dedicated worker thread and secondary GPU device so gameplay holds target frame rate without stalls. Press **`F9`** (or open **`F1` → AI**) to cycle **Off → Scout V2.1 → Worker V2 → Off**. When an HD texture pack is loaded, live AI locks off automatically (`Off (HD pack loaded)`).
- **Alpha & format accuracy:** preserves specular/matte alpha masks, dual-IA8 alpha pairing, tiled Wrap/Mirror borders, and skips streaming FMV frames cleanly. See the [A.P.I.S repository](https://github.com/thebabyhippo303/A.P.I.S-Asynchronous-Pyramid-Inference-Shaders) for architecture details, visual comparisons, the technical write-up, and Pack Forge releases.

## What's in `v0.1.5`

Updated `v0.1.2` release across **Linux x86-64**, **Windows x64**, and **Android arm64**:

- **Measured performance:** **400+ FPS** in-game at 1080p on an Intel Core Ultra 7 155H with Arc integrated graphics, and **95 FPS** on a Retroid Pocket 5.
- **Vulkan rendering (1×–6×):** Powered by [Eye of Providence `v0.1.26`](https://github.com/thebabyhippo303/eye-of-providence) with configurable internal resolution scaling, VSync, fullscreen, performance overlay (`F3`), and in-game menu (`F1`).
- **Controller upgrades (Eye of Providence `v0.1.26`):** Full-range smooth radial sticks, per-axis stick inversion and stick swap, 1–10 C-stick sensitivity, fixed controller rebinding, and a live dual-stick monitor in `F1 -> Controls`.
- **Save states & memory card:** Save and load states (`F5`/`F7` and via the `F1` menu) fixed across Linux, Windows, and Android.
- **HD texture packs:** Load custom texture packs directly through the launcher.
- **Broad disc intake:** Reads uncompressed, compressed, and archived GameCube disc images directly without manual unpacking.

### Release Stack (`v0.1.5`)

| Component | Source | Revision |
| :--- | :--- | :--- |
| Host | [Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden) | `main @ 6d4b543` |
| Renderer | [Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) | `v0.1.26` |
| Translator | [Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter) | `main @ 66c75eb` |

---

## Gameplay

| | |
| :---: | :---: |
| ![The intro movie (THP), decoded by the game on the CPU](docs/screenshots/intro-movie.png) <br> *Intro movie (THP)* | ![The main menu: New Game, Save/Load, Options, Credits](docs/screenshots/main-menu.png) <br> *Main menu — New Game, Save/Load, Options, Credits* |
| ![In the game: Skye with her staff in the forest, the health and magic orbs](docs/screenshots/forest.png) <br> *Forest path — Skye with staff and HUD* | ![The first scene: Skye and a gargoyle on the forest path](docs/screenshots/gargoyle.png) <br> *First scene — Skye and a gargoyle* |

*Initial bring-up captures in the Eye of Providence window at 1× (640 × 480) with the performance overlay enabled.*

---

## Controls

GameCube controllers and standard gamepads work out of the box. Default keyboard bindings and in-game actions (from the game's *Options → Controls* screen):

| Keyboard | GameCube | In-game action |
| :--- | :--- | :--- |
| Arrow keys | Control stick | Move / strafe |
| `I` `J` `K` `L` | C-stick | Turn left/right & lean up/down |
| `Q` | L | Staff attack / previous menu page |
| `W` | R | Jump / next menu page |
| `X` | A | Action / confirm |
| `Z` | B | Cancel |
| `C` / `S` | X / Y | Item / spell bindings |
| `D` | Z | Target / secondary |
| `T` `F` `G` `H` | D-pad | D-pad |
| `Return` | Start | Pause / game menu |
| `F5` / `F7` | — | Save state / load newest state |
| `F1` / `F3` / `F11` | — | Renderer menu / performance overlay / fullscreen |

---

## Building from Source (Linux Bring-Up Tree)

This repository contains the Linux bring-up scripts, host setup, lift profile (`lift/lift-profile.json`), and Direct GX descriptor (`lift/dgx.json`). Everything generated from your disc is written to `../work` outside this checkout and is never committed (see `.gitignore`).

### Requirements

- Linux x86-64 with a Vulkan driver (`libvulkan.so.1`, `libpng16`, `libfreetype`)
- Clang 20 (or `clang`), CMake 3.25+, Ninja, Python 3.12+, `git`, `curl`, `patch`, `binutils` (`nm`)
- For the bring-up GTK launcher: `python3-gi` with GTK 3; for archives: `7z`

### Commands

```sh
# 1. Once: fetch renderer, build host, verify your disc, and run the lift into ../work
scripts/setup.sh "/path/to/your/Darkened Skye disc or archive"

# 2. Play via the graphical launcher...
scripts/launcher.sh
#    ...or straight from the command line
scripts/run.sh
```

---

## Bring-Up Notes

Detailed step-by-step bring-up history lives in [`docs/STATUS.md`](docs/STATUS.md). Key technical findings from the initial bring-up:

- **Disc & executable (`GDQE7L`, USA):** `main.dol` is 1,491,008 bytes (`SHA-256 c310505f…c15e`), entry `0x80003100`, no REL modules, 6,283 files including 5 THP movies (534.2 MB) and 457 DSP-ADPCM `.adp` audio files (404.8 MB). No symbols or map file on disc.
- **Older SDK build:** The executable carries an older OS banner (`Revision: 49`, kernel & DSP built Dec 17 2001) than earlier ports in this lineage, with no SDK library strings and no AX library.
- **Function discovery & naming:** Lifter discovery found **4,215 functions**; signature and call-graph matching named 733 of them (`OSInit` `800F63BC`, `SelectThread` `800FDC0C`, `GXInit` `801253A4`, `GXBegin` `801299E4`, `GXSetGPMetric` `8012FA44`).
- **Direct GX descriptor (`lift/dgx.json`):** `GXBegin` (`801299E4`) matched the Jun 2002 SDK reference word for word once a five-word dirty-flag test absent from this Dec 2001 SDK build was accounted for (`--ref-drop`), and `__GXData`'s vertex-table offsets were verified directly against `__GXSetVAT` (`8012870C`), `__GXXfVtxSpecs` (`80127420`), and the vertex-descriptor setter (`80127C5C`).
- **Known stop:** `800F4D50` is an unlinked C-runtime `_exit` stub (`00000000` followed by `blr`), recorded in `lift/lift-profile.json`.

### Timed Bring-Up Log (2026-12-19, CST)

- **T+0** — Bring-up started (01:16:05 CST) from the disc archive and an empty GPL-3.0 repository.
- **T+1–3 min** — Disc unpacked and verified (`GDQE7L`, Dec 2001 SDK Rev. 49); lifter discovery found 4,215 functions.
- **T+5–7 min** — 733 functions named by signature; initial host, scripts, and launcher scaffold committed.
- **T+14–20 min** — Direct GX reference-diff and `__GXData` layout verification added; `lift/dgx.json` and `lift/lift-profile.json` committed.
- **T+22–29 min** — `_exit` stub (`800F4D50`) recorded as known stop; full 4,215-function lift succeeded in 367.6 s (300 Direct GX sites).
- **T+2 h 01–04 min** — First boot with zero stops: intro THP movie, main menu at 60 FPS, New Game, and live forest gameplay with Skye and the gargoyle.

---

## License and Provenance

This repository is licensed under **GPL-3.0-only** ([`LICENSE`](LICENSE)). Third-party components and their licenses are documented in [`PROVENANCE.md`](PROVENANCE.md) (including vendored Hashi components under GPL-3.0 in `third_party/hashi/LICENSE`).

No game code, assets, or copyrighted materials from *Darkened Skye* are included. *Darkened Skye* belongs to its respective rights holders, who are not affiliated with this project.
