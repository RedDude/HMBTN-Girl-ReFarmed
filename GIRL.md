# Harvest Moon for Girl (SLPS-03087)

Experimental native PC build of the Japanese *Harvest Moon for Girl*, made by retargeting the
static recompiler of [HMBTN ReFarmed](https://github.com/d4rksp4rt4n/HMBTN-ReFarmed), which is a
fork of [HarvestMoonBTN-Recomp](https://github.com/GabrielBigardi/HarvestMoonBTN-Recomp).
This is a static recompilation, not a decompilation. Based on upstream commit `14867c6`.

No game files are included. You need your own disc. Do not share your `extract/`, `generated/`
or `build/` folders: they contain the game's code and data.

## Status

- The game starts and gets into the first day.
- Saving and loading have not been tested.
- Not working, because they hook US addresses: widescreen extras, HUD tweaks, quick text, co-op,
  mods and cheats.
- Only the Girl version is supported on this branch. `build.py` and the launcher are US-only.

## English translation

[HarvestMoonForGirl-English](https://github.com/Yome-cmd/HarvestMoonForGirl-English) by
Yome-cmd is a separate English translation patch for the same disc (SLPS-03087). It is made to
produce a patched disc image for emulators or real hardware. It has **not been tested with this
native port**: the port was only run with the original Japanese files, and a patch that changes
the game's code could break the recompilation.

## Building (Windows)

1. Copy `SLPS_030.87`, `A_FILE.BIN` and `A_FILE.HDT` from your disc into `extract/`.
2. Run `python tools/fetch_deps.py` to download SDL2 and the compiler.
3. Create an empty `build/` folder, run `python tools/recomp.py`, then `python tools/compile.py --release`.

## Changes from the US build

- `tools/recomp.py`: `SLPS_030.87`, Girl code ranges and entry point, 36-entry `A_FILE.HDT`,
  all US-address hooks removed (VSync wait kept at `0x80033F30`).
- `tools/overlays.json`, `tools/extra_entries.json`: Girl members, load bases
  (`0x800B8A28` / `0x80130338`) and code ranges.
- `runtime/bios.c`: BIOS `memcpy` treats a negative length as "copy nothing", as the console does.
  Without this the game crashed when the first day started.
