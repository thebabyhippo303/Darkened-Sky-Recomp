# Provenance

Everything in this repository is GPL-3.0-only unless a file says otherwise.

## Started from

- **Finding Nemo GameCube port** (same owner, GPL-3.0-only,
  https://github.com/thebabyhippo303/Finding-Nemo-Recomp-Bringup) at
  `6c22548`: the host (`host/`), scripts, launcher, tests and build files,
  renamed (`dsk-gc`,
  `DSK_*` switches, `scripts/dskdisc.py`) and adapted to this game (disc ID,
  `main.dol` digest). It carries the save states and the draw-done ordering
  written in the BIONICLE Heroes and Battalion Wars ports. Its own provenance
  carries over with the files: it started from the BIONICLE Heroes port
  (https://github.com/thebabyhippo303/Bionicle-heros-recomp) at `719c4c0`,
  which started from the Power Rangers: Dino Thunder port at `69f0acf`, which
  started from the Yu-Gi-Oh! The Falsebound Kingdom port
  (https://github.com/thebabyhippo303/Yu-Gi-Oh-The-Falsebound-Kingdom-Timed-Bring-Up
  at `c73687c`), which started from the Harvest Moon: A Wonderful Life port,
  which started from the Super Mario Sunshine port, which started from the
  Beyblade VForce port (Hashi components in `third_party/hashi`,
  the DejaVu font for the IPL ROM font).
- **What was not carried over from the Finding Nemo tree:** its lift profile,
  its Direct GX descriptor, its idle-loop address and its screenshots, which
  belong to that game.
- Function names: none from the disc (it carries no symbols). Names come from
  code-signature matching against the named functions of the Super Mario
  Sunshine, Yu-Gi-Oh! The Falsebound Kingdom and Harvest Moon: A Wonderful
  Life ports; they stay outside this repository.
- Not used: any decompilation of this game, any emulator code.
- **Lifter:** the public Nimbus Lifter at commit `70c9e2c`, which has the
  `known_stops` profile option and the Direct GX tool's named-difference
  options inside it; the per-port patch to a private copy of Kit 07
  (`c88fc71`) that the earlier ports carry is not used here.

## Hashi

`third_party/hashi` holds Hashi components (`gc-dev`: memory card, DTK, SRAM;
`gc-cheats`). Upstream, https://github.com/thebabyhippo303/hashi-lib, is now
licensed GPL-3.0 (its `LICENSE` at `5759a7031c9cbeef36b8af0333ca1bca4ca06981`,
copied to `third_party/hashi/LICENSE`); its source files still carry the MIT SPDX
header they had, as the copies here do.

## Finished programs, version 0.1.3

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `darkened-skye-gdqe7l-linux-x86_64.run` | `2bf754844d2470886aa9328eff37353b22b59a9abf610d0dce5fa8b25099c0cc` |
| Windows x64 | `darkened-skye-gdqe7l-windows-x86_64.exe` | `27cceadb95d0e262c2666bd3b768558cce433f52a667663fe06cddf7fb1b2d7a` |
| Android arm64 | `darkened-skye-gdqe7l-android-arm64.apk` | `81a0847cb5cac32f2e082e791058e09482ebc6951e0a314c35bbbcc7f472b7bd` |

- **Host:** https://github.com/thebabyhippo303/Kami-No-Shinden (`5edcd97a8040bb4d02544514998df20b15785244`)
- **Renderer:** https://github.com/thebabyhippo303/eye-of-providence (`v0.1.21`)
- **Lifter:** https://github.com/thebabyhippo303/Nimbus-Lifter (`3afce85e80091062fe991789825548c9d95c1408`)
- **Bundled shader seed:** `initial_pipeline_cache.db` (64 verified Aurora pipelines precompiled at startup)
