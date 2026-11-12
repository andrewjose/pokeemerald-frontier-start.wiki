# Technical Reference

*Level 3: for ROM hackers and decomp contributors who want to study, port or extend the hack. Everything here refers to the [`frontier-start`](https://github.com/andrewjose/pokeemerald-frontier-start/tree/frontier-start) branch at v1.46. For the "why" behind the design, read [How It Works](How-It-Works) (Level 2) first.*

Deep dives:

- [Preset Boxes and Baking](Preset-Boxes-and-Baking)
- [Battle Info Screen Internals](Battle-Info-Screen-Internals)
- [Damage Calculator Internals](Damage-Calculator-Internals)
- [Save Layout and Flags](Save-Layout-and-Flags)
- [Porting and Extending](Porting-and-Extending)

## Base and build

| | |
|---|---|
| **Base** | pret/pokeemerald `e178c18bf`. The branch carries its own copy of that history: its first parent `bafe1b27e` has the identical tree. |
| **Merged** | TheXaman's `tx_debug_system` (`Merge xaman/tx_debug_system`), then `02-xaman-bitrot-fixes` for drift between the two (e.g. `InBattlePyramid_()` in `battle_setup.c`). |
| **Then** | One commit per version, v1.0 → v1.46. |
| **Compiler** | `agbcc` (non-modern). `make` → `pokeemerald.gba`, MD5 `6b0559abe18d52d705dc6445aa337b74` at v1.46. `make modern` also builds. |
| **`make compare`** | Fails by design (vanilla SHA1 in `rom.sha1`). |
| **Release assets** | BPS against the US ROM (MD5 `605b89b67018abcea91e693a4dd25be3`), and `source-patches-vX.zip` (`git format-patch` series against the base above). |

New translation units are placed explicitly in `ld_script.ld`: `.text` and `.rodata` of `battle_info_screen.o`, `battle_info_damage.o`, `battle_damage_preview.o` and `pokemon_editor.o`.

`include/constants/map_groups.h` shows a large diff against the merge base. It's generated from `data/maps/map_groups.json` by the build, not hand-edited.

## File map

### New files

| File | Role |
|---|---|
| `src/preset_parties.c`, `include/preset_parties.h` | Archetype parties, box fillers (unbaked path), baked-box loader, `GivePresetPartyAndFillBoxes` |
| `src/data/preset_boxes.h` | **Generated.** 225 encrypted `BoxPokemon` + box names |
| `src/battle_info_screen.c`, `include/battle_info_screen.h` | L+R info screen (battle mode and list mode) |
| `src/battle_info_damage.c`, `include/battle_info_damage.h` | Side-effect-free damage calculator |
| `src/battle_damage_preview.c` | HP-bar damage preview |
| `src/pokemon_editor.c` | Pokémon editor |
| `src/debug.c` | TheXaman's debug menu (from `tx_debug_system`) |
| `data/scripts/ArchetypeSelect.inc` | New-game script: guide, preset, fighting style, party/box setup |
| `tools/preset_boxes/bake.py` | RAM dump → `preset_boxes.h` |
| `tools/title_screen/make_banner.py`, `vanilla_emerald_version.png` | Title banner generator and its source art |

### Modified files

| File | Change |
|---|---|
| `src/new_game.c` | `NewGameInitData`: options, story flags, badges, items, warp to the Frontier |
| `src/main_menu.c` | Birch speech skipped (straight to gender/name, no send-off) |
| `src/overworld.c` | First field callback runs `ArchetypeSelect_Script` instead of `ExecuteTruckSequence` |
| `src/battle_controller_player.c` | Hooks: L+R combo in action/move input, preview update/hide, exit paths back into the menus |
| `src/battle_factory_screen.c` | L+R on the rental (select) and swap screens; restore state on return |
| `src/party_menu.c` | `MENU_EDIT` in the field party menu (`actions[]` grew to 9) |
| `src/pokemon_storage_system.c` | EDIT in the PC's Pokémon menu (`SCREEN_CHANGE_EDIT`, `Task_EditMon`) |
| `src/pokemon.c` | `SetBoxMonPersonalityAndOtId` (re-key in place) |
| `src/option_menu.c` | New rows, scrolling list, GUIDE panel, `ApplySettingsPreset`, `gText_FrontierGuide` |
| `src/text.c`, `src/menu.c` | INSTANT text speed |
| `src/battle_tower.c` | Battle Factory IV fix (`FLAG_OPT_FACTORY_IV_VANILLA` restores the bug) |
| `data/maps/BattleFrontier_*Lobby/scripts.inc` | KEEP STREAK branch in each `QuitWithoutSaving` script |
| `data/maps/BattleFrontier_Lounge7/scripts.inc`, `map.json` | Free tutors, move relearner and move deleter NPCs |
| `src/title_screen.c`, `src/graphics.c`, `graphics/title_screen/emerald_version.png` | 128×64 8bpp banner, 32-color palette |
| `include/global.h` | Two new option bits in `SaveBlock2` |
| `include/constants/flags.h` | `FLAG_OPT_*` aliases on unused flags `0x27`–`0x2B` |
| `include/constants/script_menu.h`, `src/data/script_menu.h` | `MULTI_ARCHETYPE_SELECT` (114), `MULTI_ARCHETYPE_LEVEL` (115), `MULTI_SETTINGS_PRESET` (116) |

## New-game flow

```
Title → NEW GAME
  main_menu.c        Birch skipped → gender → name → (send-off skipped)
  new_game.c         NewGameInitData(): reset + Frontier setup + warp
  overworld.c        first field CB → ArchetypeSelect_Script
  ArchetypeSelect    guide → MULTI_SETTINGS_PRESET → special ApplySettingsPreset
                           → MULTI_ARCHETYPE_SELECT → special GivePresetPartyAndFillBoxes
```

### `NewGameInitData` (`src/new_game.c`)

After the vanilla reset:

- **Options:** frame 1, STEREO, BUTTON MODE NORMAL, FAST text. Written again at the end of the function, because later zero-fills in the init chain clobbered the packed bitfield. (`ApplySettingsPreset` overwrites them moments later anyway.)
- **Flags:** `FLAG_SYS_GAME_CLEAR`, `FLAG_SYS_FRONTIER_PASS`, `FLAG_SYS_POKEMON_GET`, `FLAG_SYS_POKEDEX_GET`, `FLAG_SYS_POKENAV_GET`, `FLAG_SYS_B_DASH`, `FLAG_RECEIVED_RUNNING_SHOES`, `FLAG_LANDMARK_BATTLE_FRONTIER`, `FLAG_RESCUED_BIRCH`, `FLAG_RECEIVED_POKEDEX_FROM_BIRCH`, `FLAG_HIDE_BATTLE_FRONTIER_RECEPTION_GATE_SCOTT`, `FLAG_HIDE_BATTLE_FRONTIER_SUDOWOODO`, `FLAG_ENABLE_PROF_BIRCH_MATCH_CALL`, `FLAG_BADGE01_GET`..`FLAG_BADGE08_GET` (v1.46).
- `EnableNationalPokedex()`; `VAR_HAS_ENTERED_BATTLE_FRONTIER = 1` (skips Scott's gate cutscene).
- **Items:** 900 × each berry (overflow to the PC), 99 × TM01–TM50, 1 × HM01–HM08, 99 × Master Ball, Max Repel, Rare Candy, HP Up, Protein, Iron, Carbos, Calcium, Zinc.
- **Warp:** `MAP_BATTLE_FRONTIER_OUTSIDE_WEST`, x 26, y 40.

### `main_menu.c`

The intro task's timer drops from `0xD8` to 30 frames. The Birch sprite branch is replaced by setting up the dialogue window and jumping to `Task_NewGameBirchSpeech_WaitForPlayerFadeIn` with Brendan at x 180, which reuses the existing gender/name flow. After the name is confirmed, the send-off speech is skipped and the player shrinks into the game.

### `ArchetypeSelect.inc`

1. `delay 120`, `special HideMapNamePopUpWindow`, `delay 10`. The location pop-up's slide animation breaks the multichoice scroll box if a menu opens while it's running.
2. `call FrontierGuide_ShowText` → `msgbox gText_FrontierGuide` (the string lives in `option_menu.c`, shared with OPTION > GUIDE).
3. Preset info text, then `multichoicedefault 0, 0, MULTI_SETTINGS_PRESET, 1, FALSE` (B re-asks) → `VAR_0x8004` → `special ApplySettingsPreset`.
4. `multichoice 0, 0, MULTI_ARCHETYPE_SELECT, FALSE` (B re-asks) → `VAR_0x8004`; `setvar VAR_0x8005, 50`.
5. `special GivePresetPartyAndFillBoxes`.

`MULTI_ARCHETYPE_LEVEL` (115) and the per-archetype `GivePresetParty_*` specials are older entry points kept for compatibility; nothing calls them.

## Hooks into vanilla code

Every place where the hack's code is called from vanilla code paths:

| Vanilla site | Hook | Effect |
|---|---|---|
| `HandleInputChooseAction` (player controller) | `BattleInfoScreen_CheckCombo()` before A handling | `OPEN` → fade, `OpenBattleInfoFromActionMenu`; `WAIT` → return (L=A grace) |
| `HandleInputChooseMove` | same, → `OpenBattleInfoFromMoveMenu`; plus `DamagePreview_Update(..., MAX_BATTLERS_COUNT)` each frame | Info screen; preview on all valid targets |
| `HandleInputChooseTarget` | `DamagePreview_Update(..., gMultiUsePlayerCursor)` | Preview on the selected target only |
| Every exit from move/target menus | `DamagePreview_Hide()` | Restore saved bar tiles |
| `PlayerHandleChooseMove` | `DamagePreview_Reset()` | New menu: forget state without VRAM writes |
| Battle Factory select screen input | `InfoScreen_CheckComboOutsideBattle()` → `Select_Task_OpenInfoScreen` | List-mode info screen; `CB2_InitSelectScreen` rebuilds on return |
| Battle Factory swap screen input | → `Swap_Task_OpenInfoScreen` | List mode; `Swap_RestoreAfterInfoScreen` restores sub-screen, cursor, highlight |
| Field party menu actions | `MENU_EDIT` → `PokemonEditor_OpenParty` | Editor |
| PC Pokémon menu | `SCREEN_CHANGE_EDIT` / `Task_EditMon` → `PokemonEditor_OpenBox` | Editor |
| Debug menu (Party add / Party edit / PC edit / Give > Pokémon (complex)) | `PokemonEditor_Open*` | Editor |
| `RunTextPrinters` (`text.c`) | INSTANT branch | Render to the next stop, one VRAM copy |
| `GetPlayerTextSpeedDelay` (`menu.c`) | accepts INSTANT | Delay 1 |
| Factory opponent IV tier (`battle_tower.c`) | `FlagGet(FLAG_OPT_FACTORY_IV_VANILLA)` | `BUGFIX` path unless set |
| Lobby `EventScript_QuitWithoutSaving` (×7) | `goto_if_set FLAG_OPT_KEEP_STREAK` | Skip streak reset |
| Lounge 7 tutor confirm/teach | `goto_if_set` / `goto_if_unset FLAG_OPT_TUTOR_COSTS_BP` | Free or BP |

## Pokémon editor

API (`include/pokemon_editor.h`):

| Function | Use |
|---|---|
| `PokemonEditor_IsAllowed()` | False in the Battle Pyramid and Battle Pike (`InBattlePyramid_()`, `InBattlePike()`), or with `FLAG_OPT_EDIT_OFF` |
| `PokemonEditor_OpenParty(slot, cb)` | Edit a party member |
| `PokemonEditor_OpenBox(box, pos, allBoxes, cb)` | Edit a box Pokémon; `allBoxes` lets L/R walk across boxes |
| `PokemonEditor_OpenNew(cb)` | Create from scratch (debug) |

On exit `gLastViewedMonIndex` holds the slot or box position last shown (L/R can change it), so callers can put their cursor back.

Internals worth knowing:

- Modes `EDMODE_PARTY / BOX / NEW`; states `NAV / NUMBER / PICKER / PROMPT`; a cell enum (`CELL_NICK`, `CELL_SPECIES`, … `CELL_IV1..6`, `CELL_EV1..6`, …) drives navigation.
- **Personality changes** (nature, gender, shiny): `FindPersonality` builds the low half for gender (`Random() % ratio` for female, `ratio + Random() % (256 - ratio)` for male) and the high half for shininess (`key ^ lo ^ (Random() & 7)`), then retries up to 20,000 times until `pid % 25 == nature`; non-shiny requests reject shiny hits. `RebuildWithPersonality` then calls `SetBoxMonPersonalityAndOtId` (same re-key as the baked boxes) and `CalculateMonStats`. *(The file header and `docs/3-technical.md` still describe an older `CreateMon` rebuild.)*
- **Ability** is the stored `MON_DATA_ABILITY_NUM` bit; changing species to one with a single ability clears it.
- **Hidden Power**: `GetHiddenPowerPattern` picks the 6-bit low-bit pattern for the type that differs from the current IV low bits in the fewest positions (ties → more 31s), then flips those IVs by one.
- **Learnable set**: a `MOVES_COUNT`-bit bitset filled from level-up learnsets, TM/HM compatibility and tutor compatibility of the species and every pre-evolution (`GetPreEvolution` walks `gEvolutionTable`), plus `gEggMoves` of the base form.
- **EVs**: per-stat max `MAX_PER_STAT_EVS`, clipped so the total stays ≤ `MAX_TOTAL_EVS`; R jumps to 252.
- **Level / species** set `MON_DATA_EXP` from `gExperienceTables`. In NEW mode, untouched moves are reset to the level-up moveset.

The old complex-give flow stays in `debug.c` as `DebugAction_Give_PokemonComplex_Old` (unused).

## Title banner

`graphics/title_screen/emerald_version.png` is 128×64 at 8bpp (`-mwidth 8 -mheight 8`, 0x2000 bytes) with 32 colors: 0–15 are the original banner's, 16–21 the outline, the BATTLE FRONTIER gradient and the shadow. The two sprites are 64×64 (`VERSION_BANNER_RIGHT_TILEOFFSET` 128); X moved 8 px left and Y 16 px down so EMERALD stays where it was on screen. It's drawn by `tools/title_screen/make_banner.py` from `tools/title_screen/vanilla_emerald_version.png` with Poppins Bold.

![Title screen](images/title.png)

## Known issues and notes

- `MULTI_ARCHETYPE_LEVEL` and the `GivePresetParty_*` specials are unused leftovers.
- The baked boxes depend on `struct BoxPokemon` and the substruct layout. Any change to the box fillers needs a re-bake ([Preset Boxes and Baking](Preset-Boxes-and-Baking#regenerating-the-baked-data)).
- The hack uses vanilla flags `0x27`–`0x2B`. Other hacks that also use these "unused" flags will collide.
- The info screen's header comment says it opens on the player's side (v1.34); since v1.37 the default is the foe's side, controlled by `optionsInfoStartYours`.
- `pokemon_editor.c`'s header comment and `docs/3-technical.md` describe personality changes as a `CreateMon` rebuild; the code re-keys in place (see above).
