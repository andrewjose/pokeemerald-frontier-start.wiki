# Porting and Extending

*Level 3: for ROM hackers who want to reuse parts of the hack in their own project, or add to it.*

## Reusing the hack in your own pokeemerald tree

Each release's `source-patches-vX.zip` is a numbered `git format-patch` series against **pret `e178c18bf` + TheXaman's `tx_debug_system`** (merged, plus the bit-rot fix-up). On a tree close to that base:

```sh
git am /path/to/source-patches/*.patch
```

If your tree has drifted, apply with `git am -3` and resolve conflicts, or cherry-pick features by file (below). The features are fairly independent:

| Feature | Files | Depends on |
|---|---|---|
| Battle info screen | `battle_info_screen.c/.h`, hooks in `battle_controller_player.c` | Damage calculator (damage view); `FLAG_OPT_INFO_SCREEN_OFF`; `optionsInfoStartYours` |
| Damage calculator | `battle_info_damage.c/.h` | Vanilla battle engine internals (see below) |
| HP-bar preview | `battle_damage_preview.c`, hooks in `battle_controller_player.c` | Damage calculator; `optionsDamagePreviewOff` |
| Factory L+R | `battle_factory_screen.c` hooks | Info screen list mode |
| Pokémon editor | `pokemon_editor.c/.h`, `party_menu.c`, `pokemon_storage_system.c` | `SetBoxMonPersonalityAndOtId` (`pokemon.c`); `FLAG_OPT_EDIT_OFF`; `InBattlePyramid_()` from the debug merge |
| Preset boxes | `preset_parties.c/.h`, `data/preset_boxes.h`, `bake.py` | `SetBoxMonPersonalityAndOtId` |
| Frontier start | `new_game.c`, `main_menu.c`, `overworld.c`, `ArchetypeSelect.inc`, script menus | Preset boxes |
| Options, presets, INSTANT text | `option_menu.c`, `text.c`, `menu.c`, `global.h`, `flags.h` | — |
| KEEP STREAK, Factory IV fix, free tutors | Lobby scripts, `battle_tower.c`, Lounge 7 | Their flags |

Remember to add new `.o` files to `ld_script.ld` and new specials to `data/specials.inc`.

## Porting to other bases

The hack is written against vanilla pret pokeemerald. These are the places that are most tied to that, roughly in order of how much work they'd need on a heavily modified base such as pokeemerald-expansion.

### Battle engine (damage calculator, preview, info screen)

- **`CalculateBaseDamage` signature and behavior.** The calculator calls it directly with copies of `BattlePokemon`. Bases with a rewritten damage pipeline use different functions and parameters, and handle many effects inside the main calculation that vanilla handles in scripts. The script-level mirrors (Hidden Power, Return, Flail, Weather Ball, Facade…) may then be redundant or double-counted.
- **The saved-globals list.** Any global the new damage path reads or writes (more of them in larger engines) must be added to `SaveGlobals`/`RestoreGlobals`, or the calculator will change the battle.
- **RNG.** If the base's damage function rolls internally, it must be refactored to take the roll as a parameter; the calculator must not call `Random()`.
- **Type chart.** `ApplyTypeCalc` walks vanilla's `gTypeEffectiveness` triples with the `TYPE_FORESIGHT` sentinel. A 2D type chart, new types (Fairy) or different immunities need this rewritten.
- **Move data.** `gBattleMoves[move].effect/power/type/target` and `EFFECT_*` constants are vanilla's. Physical/special split bases decide category per move, not per type.
- **Abilities and items** checked directly (Levitate, Volt/Water Absorb, Flash Fire, Soundproof, Damp, Sturdy, Wonder Guard, Battle/Shell Armor) need extending for newer ones.
- **Controllers.** The input hooks assume vanilla `HandleInputChooseAction` / `HandleInputChooseMove` and `ReshowBattleScreenAfterMenu`. Bases with extra menus (e.g. a mega/Z button) need the hook placed before their extra input checks too.
- **Healthbar layout.** The preview paints rows 3–4 of a 48-px bar sprite. Different healthbox graphics need different constants.

### Pokémon data

- `SetBoxMonPersonalityAndOtId` assumes four 12-byte substructs ordered by `personality % 24`, XOR-encrypted with `personality ^ otId`, and a 16-bit checksum. Bases that change `BoxPokemon` (e.g. to store more data) need this and the baked boxes adjusted.
- The editor and fillers assume `MON_DATA_ABILITY_NUM` is a single bit (two ability slots). Bases with hidden abilities need a third choice.
- Nature from `personality % 25` is assumed everywhere. Bases that store nature separately (or allow mints) need the editor's nature path changed.
- **Baked boxes must be re-baked** on any base with a different `BoxPokemon`. Or set `PRESET_BOXES_BAKED FALSE` and accept the slower new-game.

### Save data

- Flags `0x27`–`0x2B` may already be used by your base. Pick other free flags and update the five `FLAG_OPT_*` aliases.
- The two option bits use the last free padding in `SaveBlock2`'s options word on vanilla. Expansion-style bases often use that space; move them elsewhere.

### Script and map changes

- `ArchetypeSelect.inc` uses vanilla script commands; the multichoice IDs 114–116 must not collide with the base's.
- The seven lobby scripts and Lounge 7 are patched in place; bases that have edited those maps need a manual merge.
- The new-game warp (`MAP_BATTLE_FRONTIER_OUTSIDE_WEST`, 26, 40) and the flag list in `NewGameInitData` assume vanilla Emerald's story flags.

## Extending

### Add a team or archetype
See [Preset Boxes and Baking](Preset-Boxes-and-Baking#adding-or-changing-a-team). Re-bake afterwards.

### Add an option
1. Find storage: a spare bit in `SaveBlock2` (two padding bits remain in the options word) or another unused flag. Make **0 = default** so old saves need no migration.
2. Add a row to the `option_menu.c` row enum, its draw and input handlers, and its entry in each `sSettingsPresets[]` row if presets should set it.
3. Read it where the behavior lives.
4. Document it in [Save Layout and Flags](Save-Layout-and-Flags) and [Options and Presets](Options-and-Presets).

### Add something to the info screen
Per-Pokémon data is gathered into an `InfoPageData` and drawn by `DrawPage` (left panel, then stats or damage panel). Space is tight at 240×160: the small font is used throughout, and the header falls back to shorter strings when needed.

### Add a move to the calculator
If a move's power or type is adjusted by its battle script rather than inside `CalculateBaseDamage`, add a `case EFFECT_…` in step 2 of `CalcMoveInternal` that mirrors the script. If it fails under conditions, return `DMG_CALC_FAILS`. Test against the real attack in battle: the displayed range must contain the actual damage, and the battle afterwards must be identical with and without opening the screen.

### Test the "no side effects" rule
1. Save state at the action menu.
2. Run a turn without opening the screen; record the damage and the RNG value (`gRngValue`).
3. Reload, open the screen and the damage view, page through every Pokémon and target, close it, and run the same turn.
4. Damage, RNG value and battle outcome must match.

## Known limits

- US (`pokeemerald`) only.
- The ROM no longer matches retail, so `make compare` can't catch accidental changes.
- Five "unused" flags and two padding bits are consumed.
- Baked boxes are coupled to `struct BoxPokemon`.
