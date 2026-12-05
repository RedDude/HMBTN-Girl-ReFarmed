# Harvest Moon for Girl (SLPS-03087)

Experimental native PC build of the Japanese *Harvest Moon for Girl*, made by retargeting the
static recompiler of [HMBTN ReFarmed](https://github.com/d4rksp4rt4n/HMBTN-ReFarmed), which is a
fork of [HarvestMoonBTN-Recomp](https://github.com/GabrielBigardi/HarvestMoonBTN-Recomp).
This is a static recompilation, not a decompilation. Based on upstream commit `14867c6`.

No game files are included. You need your own disc. Do not share your `extract/`, `generated/`
or `build/` folders: they contain the game's code and data.

## Status

Tested with automated headless runs only, not by playing:

| | Japanese disc | English patched disc |
|---|---|---|
| Title, new game, opening, name entry | works | works |
| First morning in the house, status screen | not tested | works |
| 16:9 widescreen | works up to name entry | works up to the status screen |

- Not tested: saving and loading, the map screen, the minigames, field work (held and thrown
  items), real play.
- Opening scenes with painted 2D backgrounds stay 4:3 with black sides. In the English build the
  bar scenes also show thin blue grid lines, with or without widescreen; the Japanese test run did
  not show them.
- Not working, because they hook US addresses: quick text, co-op, mods, cheats, the see-through
  clock and the stamina bar.
- Only the Girl version is supported on this branch. `build.py` and the launcher are US-only.

## Building (Windows)

1. Copy `SLPS_030.87`, `A_FILE.BIN` and `A_FILE.HDT` from your disc into `extract/`. For English,
   take them from the patched disc (see below).
2. Run `python tools/fetch_deps.py` to download SDL2 and the compiler.
3. Create an empty `build/` folder, run `python tools/recomp.py`, then `python tools/compile.py --release`.
4. Run `build/release/HarvestMoonBTN.exe` with the `.cue` of the same disc as its argument, or put
   that disc in a `disc/` folder at the top of the repository.

For widescreen, set these in `build/release/hmbtn.ini` (`upscale` 2 or more keeps 2D objects and
people from looking wider):

```ini
upscale = 3
widescreen = 16:9
pgxp = 1
```

## English translation

[HarvestMoonForGirl-English](https://github.com/Yome-cmd/HarvestMoonForGirl-English) by Yome-cmd
translates the same disc (SLPS-03087). It is a separate project and is not included here. Its
patcher is an unsigned Windows program that writes a new `.bin`/`.cue` next to your original.

- Tested with patch v1.0: original disc SHA-1 `cfc39fc126717bf5f9cae25bf7e84f65fce1ce4a`, patched
  disc SHA-1 `3543192e9d17507ee1acd39f566438f05db96706`.
- The patch changes the game's code, so the build must be made from the patched files and run with
  the patched disc.
- With the patch, Cross confirms and holding SELECT fast-forwards (fast-forward not tested here).

## Changes from the US build

- `tools/recomp.py`: `SLPS_030.87`, Girl code ranges and entry point, 36-entry `A_FILE.HDT`,
  US-address hooks disabled (VSync wait kept at `0x80033F30`).
- `tools/recomp.py`: the widescreen hooks again, at the Girl version's addresses. The routines were
  found by comparing instructions with the US executable; the English patch leaves them unchanged.
- `tools/overlays.json`, `tools/extra_entries.json`: Girl members, load bases
  (`0x800B8A28` / `0x80130338`) and code ranges.
- `runtime/bios.c`: BIOS `memcpy` treats a negative length as "copy nothing", as the console does.
  Without this the game crashed when the first day started.
