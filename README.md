# Darkened Skye · GameCube to Linux - Windows & Android coming soon

A native static-recompilation port of **Darkened Skye** (GameCube, USA,
`GDQE7L`) built with the TNRP method: the game's PowerPC code is lifted ahead
of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)
Kit 07**) and compiled to a native module, and a GPL-3.0 host supplies guest
RAM, the Flipper device registers, timing and interrupts, pads, memory card,
disc and the audio DSP's work. Graphics go only through
**[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence)
(EoP)**, the TNRP Vulkan renderer, opened as a GX window session. There is no
emulator and no interpreter anywhere in this tree, and no fallback path: an
unlifted guest address, an unknown device register or an unrecognised DSP
command is a loud stop that names itself. You supply your own disc.

A timed bring-up, built live on stream. This README is updated with every
step; `docs/STATUS.md` has the exact state.

[Quick start](#quick-start) · [Controls](#controls) · [Status](#status) ·
[Timed development](#timed-development)

## Gameplay

No pictures yet: the game has not been booted. They come with the first
boot, captured from the Linux port.

**Verified so far** - the disc intake and the executable's identity (below).
Not yet done: the Direct GX descriptor, the lift, a boot, any picture, play,
saves. **Blocked at the Direct GX descriptor** (see Status).

## No game code or assets are in this repository

You need your own disc of the USA release (`GDQE7L`): a plain ISO, an NKit
ISO, or the 7z/zip archive it came in (the common download is a 7-Zip
archive named `.zip`; the type is read from its first bytes). Setup checks
the game ID and the SHA-256 of its `main.dol`. Everything made from the disc
(the lifted C, the compiled core, saves, save states, renderer caches) is
written to `../work` next to this checkout and is never committed (see
`.gitignore`).

## Requirements

- Linux x86-64 with a Vulkan driver (the renderer needs `libvulkan.so.1`,
  `libpng16` and `libfreetype`; see EoP's `REQUIREMENTS.txt`).
- Clang 20 (or clang), CMake 3.25+, Ninja, Python 3.12+, git, curl, patch,
  binutils (`nm`).
- For the launcher window: `python3-gi` with GTK 3. For archives: `7z`.
- Memory for the lift: not measured yet (the executable is 1.49 MB, with
  4,215 functions found).

## Quick start

```sh
# 1. Once: download Eye of Providence 0.1.4 (checksum pinned), build the host,
#    unpack and check your disc, lift and compile the game (all into ../work).
scripts/setup.sh "/path/to/your/Darkened Skye disc or archive"

# 2. Play: the graphical launcher ...
scripts/launcher.sh
#    ... or straight from the command line
scripts/run.sh
```

The scripts and the host are the Finding Nemo port's, renamed for this game
(see `PROVENANCE.md`); none of them has been run for Darkened Skye yet. The
lift profile and the Direct GX descriptor are not in the tree (the
descriptor could not be made yet), so setup does not finish a lift today.

## Controls

The port's key table (the launcher's **Controls**):

| Keyboard | GameCube |
|---|---|
| Arrow keys | Control stick |
| `X` | A |
| `Z` | B |
| `C` / `S` | X / Y |
| `D` | Z |
| `Q` / `W` | L / R |
| `I` `J` `K` `L` | C-stick |
| `T` `F` `G` `H` | D-pad |
| `Return` | Start |
| `F5` / `F7` | Save state / load the newest state |
| `F1` / `F3` / `F11` | Renderer menu / performance overlay / full screen |

What each button does in the game is filled in as it is played.

## Status

**Disc intake done.** What the disc holds, read by the lifter's intake tool
(`new_port.sh`):

- `GDQE7L`, "Darkened Skye", USA, header version byte 0; an NKit ISO of
  1,413,361,664 bytes in a 7-Zip archive of 886,685,259 bytes; 6,283 files.
- `main.dol`: 1,491,008 bytes, SHA-256 `c310505f…c15e`, entry `0x80003100`;
  text `0x80003100` (0x1E0) and `0x800032E0` (0x137FE0). No REL modules.
- **An older SDK than any earlier port in this lineage.** The executable's
  OS banner reads "Dolphin OS $Revision: 49 $", kernel built Dec 17 2001,
  and the DSP library's build date is Dec 17 2001. The earlier ports start at
  Jun 5 2002 (Yu-Gi-Oh! The Falsebound Kingdom, Super Mario Sunshine, OS
  revision 54). The executable carries no `Dolphin SDK` library strings and
  no AX library (the intake tool notes it), so the audio DSP microcode is
  still to be identified.
- Data: 5 THP movies (`.thp`, 534.2 MB), 457 DSP-ADPCM sounds (`.adp`,
  404.8 MB), and many files of the game's own formats (`.gct` 4,340,
  `.snd` 603, `.gca` 373, `.pak` 16).
- No executable with symbols and no map file on the disc: the function
  names have to come from signatures.

**Function boundaries and names.** `dtk 1.9.1 dol split` fails on this
`main.dol` ("Failed to finalize functions", the same as Bionicle Heroes);
the lifter's own discovery (`recomp discover --symbols-out`) finds **4,215
functions**. Named by code signature from Super Mario Sunshine, Yu-Gi-Oh! The
Falsebound Kingdom and Harvest Moon: A Wonderful Life (`sig_name.py`): 733
named (592 by signature, 66 by call graph, 75 by anchored similarity), 3,482
still unnamed, 1 left unnamed for conflicting evidence. Among them `OSInit`
`800F63BC`, `SelectThread` `800FDC0C`, `GXInit` `801253A4`, `GXBegin`
`801299E4` (0xDC bytes), `GXSetGPMetric` `8012FA44`.

**Direct GX descriptor: not made.** `dgx_game.py` stops: this game's `GXBegin`
differs from the `GXBegin` of every reference it was tried against, so the
tool refused rather than guess: Super Mario Sunshine and Yu-Gi-Oh! (Jun 2002),
at +30, +94..+AC; Harvest Moon (Jul 2003) and Dino Thunder (Nov 2003), at
+10..+2C. Read by eye (not a proof): the function has the same shape as Super
Mario Sunshine's (the same dirty-flag test ladder on `__GXData` via `r13`
at offset `0x4F4`, then `stb` the opcode and `sth r31,-32768(r3)` the count)
but one test fewer, and its header store is at `80129AA0`. The descriptor
needs a reference of the same SDK build, or a change to the tool: a decision
the Owner takes, not this repository.

Not yet done: the Direct GX descriptor, the lift profile, the lift, a boot,
any picture, play, saves.

## Timed development

Clock started with the Owner's go, 2026-12-19 01:16:05 CST. Times are from
then.

- **T+0** - Bring-up given: the disc archive and an empty repository
  (GPL-3.0 `LICENSE`). Queued behind Cars.
- **T+1 min** - The archive identified (a 7-Zip archive named `.zip`; its
  first bytes `37 7A BC AF 27 1C`) and unpacked: one member, `Darkened Skye
  (USA).nkit.iso`.
- **T+2 min** - Intake: `GDQE7L`, no REL modules, THP movies; the executable
  carries no SDK library strings. No ELF or map on the disc.
- **T+3 min** - The OS banner read from the executable: Dolphin OS revision
  49, built Dec 17 2001: older than every earlier port.
- **T+3 min** - `dtk dol split` fails; the lifter's discovery finds 4,215
  functions.
- **T+5 min** - 733 of them named by signature.
- **T+6 min** - `dgx_game.py` refuses against four references (above).
- **T+7 min** - This repository's first commit: the host, scripts, launcher
  and tests from the Finding Nemo port, renamed for this game (`dsk-gc`,
  `DSK_*`, `scripts/dskdisc.py`, disc ID and `main.dol` digest).

## License and provenance

The host, scripts, launcher and documents are **GPL-3.0-only** (`LICENSE`).
The vendored Hashi components keep their MIT notice
(`third_party/hashi/LICENSE-MIT.txt`). Nimbus Lifter (pinned Kit 07 commit),
Eye of Providence (0.1.4 release) and the game disc are not bundled and stay
under their own terms. The host started from the Finding Nemo port, whose
lineage goes back through BIONICLE Heroes, Power Rangers: Dino Thunder,
Yu-Gi-Oh! The Falsebound Kingdom, Harvest Moon: A Wonderful Life and Super
Mario Sunshine to Beyblade VForce; no emulator code is used and no
decompilation of this game. Exact revisions and borrowed components are in
`PROVENANCE.md`.
