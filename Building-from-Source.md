# Building from Source

*Level 2: for software engineers. If you just want to play, use the patch from [Releases](https://github.com/andrewjose/pokeemerald-frontier-start/releases) and see [Getting Started](Getting-Started).*

## Branches

| Branch | What it is |
|---|---|
| `frontier-start` | The hack. Build this. |
| `master` | An untouched copy of [pret/pokeemerald](https://github.com/pret/pokeemerald). Diff against it to see the whole hack. |

## Toolchain

You need the same toolchain as pret's decomp. [`INSTALL.md`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/INSTALL.md) in the repo covers Linux, macOS and Windows (WSL1 recommended, msys2 or Cygwin also work). In short:

- **Build essentials:** `make`, a host C/C++ compiler (`gcc`/`g++`), `git`, `libpng` headers (`libpng-dev`) and `pkg-config`. The build compiles its own helper tools from `tools/` (`gbagfx`, `scaninc`, `preproc`, `mapjson`, `jsonproc` and so on).
- **ARM binutils:** `arm-none-eabi-as`, `-ld`, `-objcopy` (from devkitARM or your distro's `binutils-arm-none-eabi`).
- **`agbcc`:** pret's rebuild of the original GBA C compiler, for the standard build. It's installed into the repo directory.

## Build

```sh
git clone -b frontier-start https://github.com/andrewjose/pokeemerald-frontier-start
cd pokeemerald-frontier-start

# agbcc (one time)
git clone https://github.com/pret/agbcc ../agbcc
(cd ../agbcc && ./build.sh && ./install.sh ../pokeemerald-frontier-start)

make -j$(nproc)
```

This produces `pokeemerald.gba` (plus `pokeemerald.elf` and `pokeemerald.map`). Built with `agbcc`, it's byte-identical to the release: MD5 `6b0559abe18d52d705dc6445aa337b74` for v1.46.

**Don't run `make compare`.** It checks the ROM against vanilla Emerald's SHA1 in `rom.sha1`, which this ROM intentionally doesn't match.

### The modern build

`make modern` builds with a current `arm-none-eabi-gcc` instead of `agbcc` and produces `pokeemerald_modern.gba`. It doesn't need `agbcc`, builds the same game from the same source, and is handy for quick testing (the screenshots on this wiki were taken from a modern build). It won't match the release's MD5, and pret only guarantees the `agbcc` build, so use `make` for anything you distribute.

## Making a patch

To distribute your build as a BPS patch against the clean US ROM (MD5 `605b89b67018abcea91e693a4dd25be3`):

```sh
flips --create --bps clean-emerald.gba pokeemerald.gba my-patch.bps
```

## Source patches

Each release also has `source-patches-vX.zip`: the same changes as numbered `git format-patch` files against pret `e178c18bf` plus TheXaman's `tx_debug_system`. Use them if you'd rather apply the hack to your own pokeemerald tree:

```sh
cd your-pokeemerald
git am /path/to/source-patches/*.patch
```

They apply cleanly only to a tree close to that base. See [Porting and Extending](Porting-and-Extending) for other bases.

## Project layout

The hack follows pret's layout. The directories you'll touch most:

| Path | Contents |
|---|---|
| `src/` | C source. The hack's new files are `preset_parties.c`, `battle_info_screen.c`, `battle_info_damage.c`, `battle_damage_preview.c`, `pokemon_editor.c` and `debug.c` (TheXaman's) |
| `src/data/preset_boxes.h` | Generated: the baked PC boxes |
| `include/` | Headers. `include/constants/flags.h` and `include/global.h` document the save space the hack uses |
| `data/scripts/ArchetypeSelect.inc` | The new-game script |
| `data/maps/*/scripts.inc` | Map scripts: the seven Frontier lobbies (KEEP STREAK) and Lounge 7 (tutors) |
| `graphics/title_screen/` | The title banner |
| `ld_script.ld` | Linker script. The hack's new `.o` files are placed here explicitly |
| `tools/preset_boxes/bake.py` | Regenerates `preset_boxes.h` from a RAM dump |
| `tools/title_screen/make_banner.py` | Redraws the title banner (needs Pillow and the Poppins Bold font) |
| `docs/` | Short three-level docs (this wiki expands on them) |

The [Technical Reference](Technical-Reference) maps every file the hack changes.

## Adding a new C file

Two things trip people up the first time:

1. **Link order.** pret's `ld_script.ld` lists object files explicitly so the layout matches retail. A new `src/foo.c` must be added there (its `.text` and `.rodata`) or it won't be linked where you expect. Look at how `battle_info_screen.o` is listed.
2. **Strings.** In-game text uses the game's own character encoding. Write strings as `_("TEXT")` in C, or `.string "TEXT$"` in scripts; the `preproc` tool converts them using `charmap.txt`.

## Testing

There's no automated test suite. Changes are checked by playing:

- A **headless emulator** (libmgba) driven by a script of button presses can reach a scene, take screenshots and read memory. Save states make it quick to return to a battle.
- **TheXaman's debug menu** (R + START) warps anywhere and starts test battles, which saves a lot of walking.
- Function and variable addresses for scripted tests come from `pokeemerald.map` or `arm-none-eabi-nm pokeemerald.elf`. They change with every build.
