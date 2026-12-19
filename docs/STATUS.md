# Status

## Timeline (2026-12-19, CST)

- 01:16:05 the Owner's go: `Darkened Skye.zip` and an empty repository
  (GPL-3.0 `LICENSE`). Queued behind Cars.
- 01:17 the archive is a 7-Zip file named `.zip` (its first bytes `37 7A BC
  AF 27 1C`; 886,685,259 bytes, SHA-256 `d15e40c3…c625`); one member,
  `Darkened Skye (USA).nkit.iso`, 1,413,361,664 bytes, unpacked into
  `../work/disc`.
- 01:18 intake (`new_port.sh GDQE7L`, into `../work/intake`): `GDQE7L`
  "Darkened Skye", USA, header version byte 0, 6,283 files; `main.dol`
  1,491,008 bytes, SHA-256
  `c310505f63cd4f145b42da5f1b2505c6cdba2e460809b7b62f3a190bbbbdc15e`, entry
  `0x80003100`; no REL modules; no ELF or map on the disc. Data: 5 THP movies
  (534.2 MB), 457 DSP-ADPCM `.adp` (404.8 MB). The tool finds no SDK library
  strings and no AX library in the DOL. Disc SHA-256 `208ff0c1…7930`.
- 01:19 strings in the DOL: "Dolphin OS $Revision: 49 $", "Kernel built:
  Dec 17 2001 18:46:45", and `DSPInit(): Build Date: Dec 17 2001 18:25:00`.
  Every earlier port is newer (the oldest, Yu-Gi-Oh! and Super Mario
  Sunshine: Jun 5 2002, revision 54).
- 01:19 `dtk 1.9.1 dol split` on `main.dol`: "Failed to finalize functions"
  at `800EBAB0`. `recomp discover --dol main.dol --symbols-out` finds 4,215
  functions (1,278,400 text bytes), all unnamed.
- 01:21 `sig_name.py` with Super Mario Sunshine, Yu-Gi-Oh! The Falsebound
  Kingdom and Harvest Moon as references: 592 by signature, 66 by call graph,
  75 by anchored similarity = 733 named; 3,482 unnamed; 1 conflicting, left
  unnamed. Named: `OSInit` `800F63BC`, `SelectThread` `800FDC0C` (0x200 bytes),
  `GXInit` `801253A4`, `__GXSetVAT` `8012870C`, `GXBegin` `801299E4` (0xDC
  bytes), `GXSetGPMetric` `8012FA44`.
- 01:22 Direct GX descriptor attempted with `dgx_game.py` and `--ref-gxbegin`
  against the `GXBegin` of four named games: Super Mario Sunshine (`8035DF88`,
  Jun 2002) and Yu-Gi-Oh! (`8004D468`, Jun 2002): "GXBegin: differs from the
  reference at +30, +94, +98, +9C, +A0, +A4, +A8, +AC"; Harvest Moon
  (`801CE2CC`, Jul 2003) and Dino Thunder (`8013EB10`, Nov 2003): "differs
  at +10, +14, +18, +1C, +20, +24, +28, +2C". No descriptor was written.
  Compared by eye with Super Mario Sunshine's: the same prologue and the same
  dirty-flag test ladder on the word at `r13-30976` offset `0x4F4`, ending in
  `stb` of the opcode and `sth r31,-32768(r3)` of the count (here at
  `80129AA0`), with one dirty-flag test fewer. That is a reading, not a proof,
  and it says nothing yet about the layout of `__GXData`'s vertex tables on a
  2001 SDK.
- 01:23 first commit `4ec1ef3`: the Finding Nemo host, scripts, launcher and tests,
  renamed for this game; README, STATUS and PROVENANCE true at that moment.
  The lift profile and the Direct GX descriptor are not in it. Nothing was
  lifted, built or run.
- 01:29 decision: improve the Direct GX tool in place with an explicit,
  opt-in mode for a reference that differs, name the difference exactly,
  refuse anything else, and prove `__GXData`'s vertex-table offsets on this
  SDK build first.
- 01:3x `dgx_game.py` gained `--ref-drop OFF:WORDS` (words the reference has
  and the game lacks, each checked masked against the reference, the
  reference's conditional branches re-based over the gap, the rest compared as
  before), `--layout-check NAME[=ADDR][:WORDS]` (a named reference function
  compared with the game's, calls to the same named callee) and
  `--layout-read NAME=ADDR:REG=OFF,..` (CP register REG written from
  `__GXData+OFF`, read from the game's straight-line code). Committed in the
  tool collection as `48848647`. Unchanged without the options: 28 runs
  against references (Cars, Finding Nemo, Bionicle Heroes, Battalion Wars,
  Dino Thunder, Yu-Gi-Oh!, Super Mario Sunshine, Harvest Moon against the other
  named games, with `--ref-gxbegin`) and 30 runs in the default mode, the
  output and exit status byte-identical to the previous version; the Cars,
  Finding Nemo, Battalion Wars and Yu-Gi-Oh! descriptors in their repositories
  are reproduced by the new tool. The default Super Mario Sunshine-based
  mode could not be rerun against the original reference files (not on these
  machines); the code on that path is unchanged.
- 01:34 `lift/dgx.json`: `GXBegin` `801299E4` equals Super Mario Sunshine's
  `GXBegin` (`8035DF88`) except the five words at its `+0x90` (above); header
  store `80129AA0`, count in r31, `__GXData` at `r13-30976`, GX library
  `80125304..801302DC`; `layout_checked`: `__GXSetVAT`, `__GXXfVtxSpecs` (word
  for word against Super Mario Sunshine's), and the vertex-descriptor setter
  at `80127C5C` (CP `0x50` from `__GXData+20`, CP `0x60` from `+24`, read from
  its code). Negative runs refuse: no drop, a wrong dropped word, a wrong
  offset, a wrong setter. Yu-Gi-Oh!'s `GXBegin` gives the same result.
- 01:36 second commit: the descriptor and `lift/lift-profile.json` (id
  `GDQE7L`, `gx_profile` `dgx.json`, no known stops). Not lifted, built or
  run.
- 01:38 first lift (5070, Kit 07 `c88fc71`, `-O2`, 12 jobs) stopped at once:
  "unknown PowerPC opcode at 800F4D50 (00000000)". The word is the first of
  an 8-byte stub (a zero word, then `blr`) that the code calls only once, by
  `bl` from the function at `800EF860`: it runs the registered exit handlers
  (the list at word 328 of the thread-local block, then the handler word at
  60), then `bl 800F4D50`. That is the C runtime's `exit` calling a
  `_exit` the linker left as a zero word, as in Finding Nemo, BIONICLE Heroes
  and Battalion Wars. On a GameCube that word raises an illegal-instruction
  exception. Named as a known stop in the profile
  (`"known_stops": ["800F4D50:00000000"]`, through
  `lift/kit07-known-stops.patch` on a private copy of the kit).
- 01:38-01:45 second lift (Kit 07 `c88fc71` with the known-stops patch, `-O2`,
  12 jobs, address space capped at 22 GB, 367.6 s of which 232.3 s emit):
  compiled, no further stop. 4,215 guest functions, 17,093 `bl` sites direct,
  300 Direct GX sites in 133 files (133 scopes, 116 gather-pipe batches, 50
  continuations, exactly one GXBegin lift), 109 static-record sites in 44
  files, 18 functions with `mtmsr` (21 sites); 136 compilation units; one
  core `GDQE7L.so`, SHA-256
  `416902760aa44bcd573dc8f415dec16b7a0a3942c8d1c28544f2d6feea10b0c9`. Not
  booted: the core has not been run, so the audio DSP microcode (no AX
  library in this executable), the movies (THP) and the first stop are
  open.
- 2026-12-19 02:35 Eye of Providence 0.1.5 (tag commit `2da1430`, the CPU-written XFB) pinned in `scripts/build_eop.sh`. (Correction: an earlier version of this line said this game's boot was checked on 0.1.5; it was not, the game had not been booted yet.)
- 03:17 first boot (laptop, the published EoP 0.1.5, core 41690276..., disc copied from the desktop and checked by SHA-256): no stop. The intro movie (THP) at 37% speed with the CPU thread at 99% (the laptop was throttling). The menu music file loaded; no DSP program uploaded so far.
- 03:19 the main menu at 60 FPS (Max 476%); New Game; its movie (57% speed).
- 03:20 in the game: Skye on the forest path with the HUD (health and magic orbs, menu icons), 60 FPS, walking under control; the first scene with a gargoyle; control back on the path. A pressed while walking did nothing visible yet.
- 03:22-03:30 the game's Controls screen: Move / Strafe on the stick, Lean Up/Down and Turn Left/Right on the C-stick, Jump R, Attack L. The staff attack (L held ~0.6 s) swings and lands on the hedge with spark effects. Hooded creatures in the open field; Skye's health ring emptied and the screen faded back to the level's start (a death and respawn) while the camera was being turned. No fight won yet.
- 2026-12-19 08:35 Eye of Providence 0.1.6 (tag commit `d5b8fdf`: a texture copy sampled through a larger texture descriptor sits at its top-left, which puts Budokai's projected shadows back under the fighters) pinned in `scripts/build_eop.sh`. This game was not re-run on 0.1.6.
