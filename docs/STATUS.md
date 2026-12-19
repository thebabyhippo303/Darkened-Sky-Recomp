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
- 01:2x first commit: the Finding Nemo host, scripts, launcher and tests,
  renamed for this game; README, STATUS and PROVENANCE true at that moment.
  The lift profile and the Direct GX descriptor are not in it. Nothing was
  lifted, built or run.
