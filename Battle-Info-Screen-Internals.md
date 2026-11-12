# Battle Info Screen Internals

*Level 3: for ROM hackers. Player guide: [Battle Tools](Battle-Tools). Concepts: [How It Works](How-It-Works#the-battle-info-screen).*

Source: [`src/battle_info_screen.c`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/src/battle_info_screen.c), [`include/battle_info_screen.h`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/include/battle_info_screen.h), hooks in `src/battle_controller_player.c` and `src/battle_factory_screen.c`.

![Stats view](images/info_foe_stats.png) ![Damage view](images/info_damage.png)

## Public API

```c
enum {
    BATTLE_INFO_COMBO_NONE, // carry on with normal menu input
    BATTLE_INFO_COMBO_WAIT, // L=A: L pressed alone, waiting briefly for R
    BATTLE_INFO_COMBO_OPEN, // L+R pressed: open the info screen
};

struct InfoScreenSideArgs {
    struct Pokemon *party;  // must stay valid until the screen exits
    u8 count;               // slots to show (max PARTY_SIZE)
    const u8 *title;        // header (copied; at most 31 chars)
    const u8 *shortName;    // for the other side's L/R hint; NULL = title
    u16 color;              // backdrop color
    const u8 *picks;        // optional per-slot pick order (1-3, 0 = not picked)
    bool8 asHealed;         // show full HP/PP and no status
};

u8   BattleInfoScreen_CheckCombo(void);            // in battle
u8   InfoScreen_CheckComboOutsideBattle(void);     // Factory screens
void ShowBattleInfoScreen(MainCallback exitCallback);
void ShowMonListInfoScreen(const struct InfoScreenSideArgs *sides, u8 numSides,
                           u8 startSide, u8 startSlot, MainCallback exitCallback);
```

## Combo detection

Both entry points call a shared `CheckCombo(enabled)`:

- In battle, `enabled` = not `BATTLE_TYPE_LINK | BATTLE_TYPE_RECORDED` and not `FLAG_OPT_INFO_SCREEN_OFF`.
- Outside battle, `enabled` = not `FLAG_OPT_INFO_SCREEN_OFF`.

Logic:

1. If L and R are **both held** and at least one is **newly pressed** this frame → `OPEN`.
2. If BUTTON MODE isn't L=A → `NONE`.
3. **L=A grace period** (`L_EQUALS_A_GRACE_FRAMES` = 5): when raw L is newly pressed (and raw A isn't), the synthesized A is removed from `gMain.newKeys` and the function returns `WAIT` for up to 5 frames. If R arrives, rule 1 fires. If L is released, raw A is pressed, or the timer runs out, the held-back A is re-injected (`gMain.newKeys |= A_BUTTON`) and `NONE` is returned, so the menu sees a normal press.

This is why the controller hook runs **before** `JOY_NEW(A_BUTTON)` is checked.

## Battle-mode lifecycle

### Opening (`battle_controller_player.c`)

```c
// in HandleInputChooseAction / HandleInputChooseMove, before A handling
switch (BattleInfoScreen_CheckCombo())
{
case BATTLE_INFO_COMBO_OPEN:
    PlaySE(SE_SELECT);
    BeginNormalPaletteFade(PALETTES_ALL, 0, 0, 16, RGB_BLACK);
    gBattlerControllerFuncs[gActiveBattler] = OpenBattleInfoFromActionMenu; // or ...FromMoveMenu
    gBattlerInMenuId = gActiveBattler;
    return;
case BATTLE_INFO_COMBO_WAIT:
    return;
}
```

`OpenBattleInfoFrom*Menu` waits for the fade, sets the controller to `WaitForBattleInfoExit_*`, calls `FreeAllWindowBuffers()` and `ShowBattleInfoScreen(CB2_SetUpReshowBattleScreenAfterMenu)`. This is the same pattern the in-battle Bag and party menu use.

### On the screen

- State is `AllocZeroed` into `sInfo`. On failure, `SetMainCallback2(exitCallback)` immediately.
- Saved and restored GPU registers: `DISPCNT`, `BLDCNT`, `BLDALPHA`, `BLDY`, `WININ`, `WINOUT`, `WIN0H/V`, `WIN1H/V`.
- Data for each Pokémon comes from the **live battle copy** (`gBattleMons`) for active battlers (current stats, stages, status, transformed state) and from party data otherwise.
- **Remembered view:** A toggles `damageView` and stores it in `sDamageViewLastUsed`, so the next time the screen opens in battle it starts on the same view. A is read from `newKeysRaw`, because in L=A mode L also sets A in `newKeys`.
- **SELECT in the damage view** cycles the target through every Pokémon on the other side, party members included (they're calculated "as if switched in").
- **Opening side:** foe by default since v1.37; with `optionsInfoStartYours`, your side on the battler being commanded. (The file's header comment still says "opens on the player's side", from v1.34.)

### Closing

B/START → fade → `exitCallback` = `CB2_SetUpReshowBattleScreenAfterMenu` → `ReshowBattleScreenAfterMenu` rebuilds the battle scene. When `gMain.callback2` is `BattleMainCB2` again, the controller's `WaitForBattleInfoExit_*` redraws the menu exactly as `PlayerHandleChooseAction` / the move menu would:

```c
// WaitForBattleInfoExit_Action
BattlePutTextOnWindow(gText_BattleMenu, B_WIN_ACTION_MENU);
for (i = 0; i < 4; i++) ActionSelectionDestroyCursorAt(i);
ActionSelectionCreateCursorAt(gActionSelectionCursor[gActiveBattler], 0);
BattleStringExpandPlaceholdersToDisplayedString(gText_WhatWillPkmnDo);
BattlePutTextOnWindow(gDisplayedStringBattle, B_WIN_ACTION_PROMPT);
gBattle_BG0_X = 0; gBattle_BG0_Y = DISPLAY_HEIGHT;
gBattlerControllerFuncs[gActiveBattler] = WaitForFadeThenChooseAction;
```

then `WaitForFadeThenChoose*` → `HandleChoose*AfterDma3`, back into normal input. The move path calls `InitMoveSelectionsVarsAndStrings()` instead.

**No battle state is written** at any point. Cursor positions are read, not changed.

## Layout

| Region | Contents |
|---|---|
| Header (2 lines) | Side title + `n/6`; L/R hint with the other side's short name; party icons (current one highlighted) |
| Left panel | Name, level, gender; Nature; Ability; Item; HP (colored by fraction); Hid.Pow type and power; 4 moves with PP; status line: IN BATTLE / IN PARTY / FAINTED, SHINY, TRANSFORMED |
| Right panel, stats view | STAT / IV / EV / STG columns for HP, ATK, DEF, SPA, SPD, SPE (nature-raised stat red, lowered blue); ACC / EVA stages; EV total |
| Right panel, damage view | Target icon, name, level, HP bar and status; field effects line; "As if switched in" when relevant; DMG% / KO / CRIT% per move |
| Footer | Control hints |

**Header text.** Player name vs. what the battle prints for the opponent: `{B_TRAINER1_CLASS} {B_TRAINER1_NAME}`, or `A & B` for two opponents, or `WILD POKéMON`. If the full string doesn't fit, it tries the small font, then just the name. (In the screenshots above, from a debug trainer battle, it shows the bare name.)

**Field effects line** (damage view): RAIN, SUN, SAND, HAIL, REFLECT, L.SCREEN, MUD SPORT, WTR SPORT, CHARGE, FLASH FIRE, whichever apply to this attacker/target pair.

**Formatting** (`FormatPercentRange`, `FormatKO`):

- Percent: `lo * 100 / maxHp` rounded down, `hi * 100 / maxHp` rounded up, capped at 999; a single number when equal.
- KO: `possible = ceil(hp / max)`, `guaranteed = ceil(hp / min)`. Shown only if `possible <= 9`. `OHKO` / `nHKO`, with `?` when `guaranteed != possible`. Red for a guaranteed OHKO, orange for a possible one. Suppressed for `cantKO` (False Swipe).
- Multi-hit moves show `xN` or `xN-M` in the CRIT% column instead of a crit range.

## List mode (Battle Factory)

`ShowMonListInfoScreen(sides, numSides, startSide, startSlot, exitCallback)` runs the same screen over arbitrary `struct Pokemon` arrays. There's no damage view outside battle (A does nothing).

### Rental screen (`battle_factory_screen.c`)

The select screen's input task checks `InfoScreen_CheckComboOutsideBattle()` and switches to `Select_Task_OpenInfoScreen`:

1. Fade out; destroy the species-name fade task and all sprites; free the select screen's four tileset/tilemap buffers and all window buffers.
2. `AllocZeroed` 6 `struct Pokemon` (`sFactorySelectMons`, freed by `CB2_InitSelectScreen` on return), copy each rental's `monData`, and build `picks[]` from `selectedId`.
3. One side: title `RENTALS`, `picks` set, `asHealed = FALSE`, start at the current cursor; `exitCallback = CB2_InitSelectScreen`, which rebuilds the select screen from the persistent `sFactorySelectScreen` state.

### Swap screen

`Swap_Task_OpenInfoScreen`, same teardown, then two sides:

| Side | Party | Title | `asHealed` |
|---|---|---|---|
| 0 | `gEnemyParty` | class + name of the trainer you **just beat** | `TRUE` (they're healed before you'd receive them) |
| 1 | `gPlayerParty` | player name | `FALSE` |

The trainer comes from `frontier.trainerIds[curChallengeBattleNum - 1]`: by the time the swap screen runs, `gTrainerBattleOpponent_A` already holds the *next* opponent, but the swap candidates are the last one's. In the Slateport Battle Tent (`FRONTIER_LVL_TENT`) or out of range, the title falls back to "FOE'S".

`startSide` is 0 if the swap screen was on the enemy sub-screen, else 1. Before opening, it stores `fromInfoScreen = TRUE` and `infoReturnCursor`, and clamps `cursorPos` to a ball (the sprite init places the arrow over `ballSpriteIds[cursorPos]`). On return, `CB2_InitSwapScreen` calls `Swap_RestoreAfterInfoScreen`, which re-inits the right action set (`SWAP_ENEMY_SCREEN` / `SWAP_PLAYER_SCREEN`), puts the "Pkmn for Swap" button sprites where the slide-in animation would have left them, and restores the cursor and highlight.

*(`docs/3-technical.md` says the swap screen's opponent name comes from the next opponent; the code, since v1.35, names the trainer just beaten.)*

## Extending

- **Another menu that should open the screen:** call `InfoScreen_CheckComboOutsideBattle()` in its input task; on `OPEN`, fade, free your own graphics buffers, and call `ShowMonListInfoScreen` with an `exitCallback` that fully rebuilds your screen from saved state. Keep any `struct Pokemon` arrays alive until then.
- **Another battle controller** (e.g. a partner controller): copy the hook into its input handler and add matching `WaitForBattleInfoExit_*` functions.
- **Memory:** `sInfo` plus the icons fit comfortably in EWRAM heap during a battle; the screen frees everything on exit.
