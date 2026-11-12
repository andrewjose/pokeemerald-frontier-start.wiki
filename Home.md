# Pokémon Emerald: Battle Frontier Start

![Title screen](images/title.png)

**Battle Frontier Start** is a ROM hack of Pokémon Emerald (US) built on the [pret/pokeemerald](https://github.com/pret/pokeemerald) decompilation. A new game skips the story and puts you at the **Battle Frontier** with a competitive level 50 team, a PC full of more teams, all eight badges, and tools for seeing what's going on in each battle.

- **Current version:** v1.46 ([Releases](https://github.com/andrewjose/pokeemerald-frontier-start/releases))
- **Source:** the [`frontier-start`](https://github.com/andrewjose/pokeemerald-frontier-start/tree/frontier-start) branch (`master` is an untouched copy of pret's pokeemerald)
- **Bugs and feedback:** [open an issue](https://github.com/andrewjose/pokeemerald-frontier-start/issues)

## How this wiki is organized

The documentation is written at three levels. Start with whichever fits you; each level links down to the next one when you want more detail.

### Level 1: for players

Plain-language guides. No programming knowledge needed.

| Page | What's in it |
|---|---|
| [Getting Started](Getting-Started) | Patching the ROM, starting a new game, the first five minutes |
| [Teams and PC Boxes](Teams-and-PC-Boxes) | Every fighting style's team and every Pokémon in the 14 preset boxes, with natures, items, moves and EVs |
| [Battle Tools](Battle-Tools) | The L+R info screen, the damage calculator and the HP-bar damage preview |
| [Pokémon Editor](Pokemon-Editor) | Changing any Pokémon from the party menu or the PC |
| [Options and Presets](Options-and-Presets) | Every OPTION setting and what the VANILLA / VANILLA+ / MODERN presets set |
| [Frontier Services](Frontier-Services) | Free move tutors, the move relearner and deleter, starting items, kept streaks and the Battle Factory fix |
| [FAQ and Troubleshooting](FAQ-and-Troubleshooting) | Common questions, patching problems and how to report a bug |

### Level 2: for software engineers new to game development

How the hack works, explained for people who write software but haven't worked on GBA games or decompilations.

| Page | What's in it |
|---|---|
| [How It Works](How-It-Works) | Decompilations, GBA constraints, and a walkthrough of each feature's design |
| [Building from Source](Building-from-Source) | Toolchain, build, making a patch, project layout |

### Level 3: for ROM hackers and decomp contributors

Files, functions, hooks, data layouts and save-format details for studying, porting or extending the hack.

| Page | What's in it |
|---|---|
| [Technical Reference](Technical-Reference) | File map, new-game flow, every hook into vanilla code |
| [Preset Boxes and Baking](Preset-Boxes-and-Baking) | Box layout, Pokémon creation, Hidden Power and shiny rigging, the bake pipeline and re-keying |
| [Battle Info Screen Internals](Battle-Info-Screen-Internals) | Controller hooks, screen lifecycle, list mode and the Battle Factory integration |
| [Damage Calculator Internals](Damage-Calculator-Internals) | Side-effect-free damage calculation and the HP-bar preview renderer |
| [Save Layout and Flags](Save-Layout-and-Flags) | Option bits, reused event flags, presets, INSTANT text, KEEP STREAK and the Factory IV fix |
| [Porting and Extending](Porting-and-Extending) | Applying the source patches, porting to other bases, adding teams, known limits |

### Reference

- [Changelog](Changelog): every version from v1.0 to v1.46
- [Credits](Credits)

The same three levels also exist as short documents inside the repo: [`docs/1-overview.md`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/docs/1-overview.md), [`docs/2-engineering.md`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/docs/2-engineering.md) and [`docs/3-technical.md`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/docs/3-technical.md). This wiki expands on them.

> **Help wanted: playtesting.** The hack needs more people playing it. If you find a bug, crash or anything that looks wrong, please [open an issue](https://github.com/andrewjose/pokeemerald-frontier-start/issues). See [FAQ and Troubleshooting](FAQ-and-Troubleshooting#reporting-a-bug) for what to include.
