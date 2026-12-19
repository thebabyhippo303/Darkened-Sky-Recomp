# Darkened Skye · GameCube to Linux - Windows & Android coming soon

A native static-recompilation port of **Darkened Skye** (GameCube, USA,
`GDQE7L`) built with the TNRP method: the game's PowerPC code is lifted ahead
of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)
commit `70c9e2c`**) and compiled to a native module, and a GPL-3.0 host supplies guest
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

| | |
|---|---|
| ![The intro movie (THP), decoded by the game on the CPU](docs/screenshots/intro-movie.png) | ![The main menu: New Game, Save/Load, Options, Credits](docs/screenshots/main-menu.png) |
| ![In the game: Skye with her staff in the forest, the health and magic orbs](docs/screenshots/forest.png) | ![The first scene: Skye and a gargoyle on the forest path](docs/screenshots/gargoyle.png) |

Captured from the Linux port's first boot in the EoP window at 1× (640 ×
480), performance overlay on, played live with the keyboard on the Eye of
Providence 0.1.5 release.

**Verified so far** - the disc intake, the executable's identity, the
Direct GX descriptor and a compiled lift, then a first boot with no stop:
the intro movie (THP), the main menu at 60 FPS, New Game, its movie, and in
the game: Skye in control on the forest path at 60 FPS with the HUD, and the
first scene with the gargoyle; the staff attack (L) landing with its spark
effects; the field's hooded creatures, which knocked Skye down once (she
came back at the level's start). Not yet done: a fight won, saves, sound (the game
has not loaded a DSP program yet, so nothing is played), a game started with
the launcher's PLAY button, a controller, Windows and Android.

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
# 1. Once: download Eye of Providence 0.1.5 (checksum pinned), build the host,
#    unpack and check your disc, lift and compile the game (all into ../work).
scripts/setup.sh "/path/to/your/Darkened Skye disc or archive"

# 2. Play: the graphical launcher ...
scripts/launcher.sh
#    ... or straight from the command line
scripts/run.sh
```

The scripts and the host are the Finding Nemo port's, renamed for this game
(see `PROVENANCE.md`); none of them has been run for Darkened Skye yet. The
lift profile (one known stop, the C runtime's `_exit` stub) and the Direct GX
descriptor are in `lift/`. The first lift compiled (below); setup and the
scripts have not been run end to end for Darkened Skye.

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

**Direct GX descriptor made, against a reference that differs by one named
block.** Tried as it was, `dgx_game.py` refused: this game's `GXBegin` differs
from the `GXBegin` of every reference (Super Mario Sunshine and Yu-Gi-Oh!, Jun
2002; Harvest Moon, Jul 2003; Dino Thunder, Nov 2003). The tool gained opt-in
options for exactly this case (`--ref-drop`, `--layout-check`, `--layout-read`;
the default behaviour is unchanged, checked on 58 earlier runs, below). Used
here: the Super Mario Sunshine `GXBegin` (`8035DF88`) has five words at `+0x90`
that this one lacks, the last dirty-flag test (`lwz r3,SDA(r13)`,
`lwz r0,0x4F4(r3)`, `rlwinm r0,r0,0,27,28`, `beq +8`, `bl`: the words
`806D8D08 800304F4 540006F9 41820008 4BFFE6D9`, small-data offset and call target
masked); with those removed and the branches over the gap re-based, the rest
equals this game's `GXBegin` word for word, and any other difference still
refuses (tried: no drop, a wrong word, a wrong function). Result
(`lift/dgx.json`): `GXBegin` `801299E4`, its header store `80129AA0`
(`sth r31,-32768(r3)`, the vertex count in r31), `__GXData` at `r13-30976`, GX
library `80125304..801302DC`. The layout of `__GXData`'s vertex tables was
proven on this SDK build: `__GXSetVAT` (`8012870C`) and `__GXXfVtxSpecs`
(`80127420`) equal Super Mario Sunshine's word for word (VAT A/B/C read at
`__GXData+28`, `+60`, `+92`), and the vertex-descriptor setter at `80127C5C`
(unnamed; its body differs from Super Mario Sunshine's, so it was read, not
compared) writes CP `0x50` from `__GXData+20` and CP `0x60` from
`__GXData+24`. Not covered by this check: the rest of that setter (it keeps
vertex-size bookkeeping inline) and every other `__GXData` field the host or
the renderer reads.

**First lift compiled** (second attempt; the first stopped at once on a known
stop): 4,215 guest functions and one native core in 367.6 seconds (232.3 of
them emitting source), on a desktop with 25 GB of memory, 12 jobs. The stop:
`800F4D50` is a zero word followed by `blr`, called once, by `bl` from the C
runtime's `exit` after its exit handlers (as in Finding Nemo, BIONICLE Heroes
and Battalion Wars); it is named in the lift profile as a known stop. 300
Direct GX sites, one `GXBegin` lift. The core is not booted yet.

**First boot, no stop** (laptop, Eye of Providence 0.1.5): the intro movie
(THP, decoded by the game on the CPU, slow for now: 37-57% speed while a
movie plays on this laptop), the main menu at 60 FPS (Max 476%), New Game,
its movie, then in the game at 60 FPS: Skye walking the forest path under
control, the first scene with a gargoyle, control back after it. The game
loaded its menu music file but has not uploaded a DSP program, so the
audio path has not run yet.

**Controls, from the game's own Options > Controls screen** (checked in
play: moving, turning, the attack): the stick moves and strafes, the
C-stick turns and leans up / down, L attacks with the staff, R jumps; Start
opens the game's menu (L / R switch its pages).

Not yet done: a fight won, saves, sound.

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
- **T+14-19 min** - The Direct GX tool extended in place with opt-in options
  for a reference that differs by named words; the earlier runs reproduced
  unchanged (58 runs); `__GXData`'s vertex-table layout read from this game's
  own code.
- **T+20 min** - The Direct GX descriptor and the lift profile committed
  (no known stops recorded yet).
- **T+22 min** - First lift: stopped at once on the C runtime's `_exit` stub
  (`800F4D50`, a zero word); named as a known stop.
- **T+23-29 min** - Second lift (`make_core.sh`, Kit 07, `-O2`): 4,215
  functions, one core, 367.6 s.
- **T+2 h 01 min** - First boot on the laptop, no stop: the intro movie (THP).
- **T+2 h 03 min** - The main menu at 60 FPS; New Game and its movie.
- **T+2 h 04 min** - In the game: Skye in control on the forest path, the
  first scene with a gargoyle, 60 FPS.

## License and provenance

The host, scripts, launcher and documents are **GPL-3.0-only** (`LICENSE`).
The vendored Hashi components are GPL-3.0, as upstream Hashi now is
(`third_party/hashi/LICENSE`). Nimbus Lifter (pinned commit `70c9e2c`),
Eye of Providence (0.1.5 release) and the game disc are not bundled and stay
under their own terms. The host started from the Finding Nemo port, whose
lineage goes back through BIONICLE Heroes, Power Rangers: Dino Thunder,
Yu-Gi-Oh! The Falsebound Kingdom, Harvest Moon: A Wonderful Life and Super
Mario Sunshine to Beyblade VForce; no emulator code is used and no
decompilation of this game. Exact revisions and borrowed components are in
`PROVENANCE.md`.
