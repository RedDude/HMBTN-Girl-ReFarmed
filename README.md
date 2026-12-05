# Harvest Moon for Girl, experimental native PC port

A native Windows build of ***Harvest Moon for Girl*** (PlayStation, Japan, SLPS-03087), made by
**static recompilation**. It is not a decompilation.

**No game files are included.** You need your own disc.

## What works

- The Japanese game, as released
- English, only if you patch your own disc with
  [HarvestMoonForGirl-English](https://github.com/Yome-cmd/HarvestMoonForGirl-English) by Yome-cmd,
  a separate project. No other language is offered.
- 16:9 widescreen in the game world, HUD and menus

This is experimental. It has only been tested by automated runs of the first part of the game, and
saving and loading are untested.

**Build instructions, tested status and changes: [GIRL.md](GIRL.md)**

## Credits

Built on [HMBTN ReFarmed](https://github.com/d4rksp4rt4n/HMBTN-ReFarmed) by DarkSpartan, a fork of
[HarvestMoonBTN-Recomp](https://github.com/GabrielBigardi/HarvestMoonBTN-Recomp) by Gabriel
Bigardi. Both are ports of the US *Harvest Moon: Back to Nature*; see them for that game and for
the features they offer. Much of their code is still in this repository, but their launcher,
co-op, mods and cheats do not work with the Girl version.

## License and legal

The source code in this repository is released under the [MIT License](LICENSE). The license covers
only the port's own code. It grants no rights to the game, and it does not cover what the build
generates from your disc (the extracted files, the translated game code and the executable), which
is derived from the game and is for your personal use only.

This is an unofficial fan project, not affiliated with or endorsed by Marvelous Inc., Victor
Interactive Software, Natsume Inc. or Sony Interactive Entertainment. This repository contains no
code, graphics, music, text or other data from the game.

The port uses [SDL2](https://libsdl.org) (zlib license, see `dist-template/LICENSE-SDL2.txt`). The
Vulkan renderer includes parallel-psx (ISC/MIT), volk (MIT), SPIRV-Cross and the Vulkan headers
(Apache-2.0); see [runtime/vk/README.md](runtime/vk/README.md). The toolchain downloaded by
`tools/fetch_deps.py` is used only to build and is not part of this repository.
