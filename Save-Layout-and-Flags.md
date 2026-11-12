# Save Layout and Flags

*Level 3: for ROM hackers. The player-facing view of these settings is [Options and Presets](Options-and-Presets); the design reasoning is in [How It Works](How-It-Works#options-without-breaking-saves).*

The hack adds seven settings and one new text-speed value **without changing the size or layout of any save structure**. Everything below is designed so that a zeroed field means "Frontier Start default", which is why pre-v1.39 saves need no migration.

## `SaveBlock2` options word

`include/global.h`, `struct SaveBlock2` at offset `0x14`, a `u16` bitfield. agbcc packs bitfields from bit 0 upward:

| Bits | Field | Values | Notes |
|---|---|---|---|
| 0–2 | `optionsTextSpeed:3` | 0 SLOW, 1 MID, 2 FAST, **3 INSTANT** | INSTANT is new (v1.45); the field already had room |
| 3–7 | `optionsWindowFrameType:5` | 0–19 | vanilla |
| 8 | `optionsSound:1` | MONO / STEREO | vanilla |
| 9 | `optionsBattleStyle:1` | SHIFT / SET | vanilla |
| 10 | `optionsBattleSceneOff:1` | | vanilla |
| 11 | `regionMapZoom:1` | | vanilla |
| 12 | **`optionsDamagePreviewOff:1`** | 1 = no HP-bar preview | v1.37, from the old padding |
| 13 | **`optionsInfoStartYours:1`** | 1 = info screen opens on your side | v1.37, from the old padding |
| 14–15 | padding | | still free |

`optionsButtonMode` (`u8` at `0x13`) is vanilla.

## Event flags

`include/constants/flags.h`. pret labels a number of low flags `FLAG_UNUSED_0x0xx`; vanilla code never reads or writes `0x27`–`0x2B`. The hack aliases those five. **Clear = Frontier Start behavior.**

| Flag | Alias | Set means |
|---|---|---|
| `FLAG_UNUSED_0x027` | `FLAG_OPT_INFO_SCREEN_OFF` | L+R info screen off (battle and Factory) |
| `FLAG_UNUSED_0x028` | `FLAG_OPT_EDIT_OFF` | No EDIT in party menu / PC |
| `FLAG_UNUSED_0x029` | `FLAG_OPT_TUTOR_COSTS_BP` | Lounge 7 tutors charge BP (vanilla) |
| `FLAG_UNUSED_0x02A` | `FLAG_OPT_FACTORY_IV_VANILLA` | Vanilla Battle Factory IV bug |
| `FLAG_UNUSED_0x02B` | `FLAG_OPT_KEEP_STREAK` | Keep streaks on quit-without-save |

In RAM the flags array is `gSaveBlock1Ptr->flags` at `SaveBlock1 + 0x1270` (`flags[NUM_FLAG_BYTES]`), so flag `n` is bit `n & 7` of byte `0x1270 + (n >> 3)`:

| Flag | Byte offset in SaveBlock1 | Bit |
|---|---|---|
| `0x27` | `0x1274` | 7 |
| `0x28` | `0x1275` | 0 |
| `0x29` | `0x1275` | 1 |
| `0x2A` | `0x1275` | 2 |
| `0x2B` | `0x1275` | 3 |

Save blocks move around in RAM (Emerald shuffles them on load), so read `gSaveBlock1Ptr` / `gSaveBlock2Ptr` first. In a modern v1.46 build they're at `0x03007254` / `0x03007258` (`pokeemerald_modern.map`); check `pokeemerald.map` for an agbcc build, as addresses differ between builds.

**Collision warning.** Other hacks also use the "unused" flags. If you merge this hack with another, grep both for `FLAG_UNUSED_0x02[7-9AB]`.

## Settings presets

`ApplySettingsPreset` (`src/option_menu.c`), a special. Reads `VAR_0x8004` (out of range → VANILLA+) and writes from `sSettingsPresets[]`:

| Field | VANILLA (0) | VANILLA+ (1) | MODERN (2) |
|---|---|---|---|
| `optionsTextSpeed` | MID | FAST | INSTANT |
| `optionsWindowFrameType` | 0 | 1 | 1 |
| `optionsSound` | MONO | STEREO | STEREO |
| `optionsBattleStyle` | SHIFT | SHIFT | SET |
| `optionsBattleSceneOff` | FALSE | FALSE | TRUE |
| `optionsDamagePreviewOff` | TRUE | FALSE | FALSE |
| `FLAG_OPT_INFO_SCREEN_OFF` | set | clear | clear |
| `FLAG_OPT_EDIT_OFF` | set | clear | clear |
| `FLAG_OPT_TUTOR_COSTS_BP` | set | clear | clear |
| `FLAG_OPT_FACTORY_IV_VANILLA` | set | clear | clear |
| `FLAG_OPT_KEEP_STREAK` | clear | clear | set |

All presets also set `optionsButtonMode = NORMAL` and `optionsInfoStartYours = FALSE`, then call `SetPokemonCryStereo` and `LoadMessageBoxAndBorderGfx` (so the next message box uses the new frame).

VANILLA's values are `SetDefaultOptions` from pret's `new_game.c`; VANILLA+ is Frontier Start's own default up to v1.44.

## OPTION menu

`src/option_menu.c`. Rows:

```
TEXTSPEED, BATTLESCENE, BATTLESTYLE, SOUND, BUTTONMODE, FRAMETYPE,
INFOSCREEN, INFOSTART, DMGPREVIEW, EDITMENU, FREETUTORS, FACTORYIVS,
KEEPSTREAK, GUIDE, CANCEL
```

The list is taller than the screen: 7 visible rows with scroll arrows. The window starts at the top of BG0 and BG0 is scrolled, so the existing per-row highlight logic still works. GUIDE draws `gText_FrontierGuide` in a panel over the bottom of the list.

![OPTION, scrolled to the end](images/options2.png)

## INSTANT text

`OPTIONS_TEXT_SPEED_INSTANT` = 3 (`include/constants/global.h`). In `RunTextPrinters` (`src/text.c`):

```c
u16 renderCmd = RenderFont(&sTextPrinters[i]);
if (renderCmd == RENDER_PRINT && sTextPrinters[i].textSpeed == 0
 && GetPlayerTextSpeed() == OPTIONS_TEXT_SPEED_INSTANT)
{
    for (n = 0; n < 0x400 && renderCmd == RENDER_PRINT; n++)
    {
        if (sTextPrinters[i].callback != NULL)
            sTextPrinters[i].callback(&sTextPrinters[i].printerTemplate, renderCmd);
        renderCmd = RenderFont(&sTextPrinters[i]);
    }
    CopyWindowToVram(windowId, COPYWIN_GFX);
    if (renderCmd == RENDER_PRINT)
        renderCmd = RENDER_UPDATE; // already copied
}
```

Only printers at the player's speed (`textSpeed == 0`, i.e. "use the option") are affected; fixed-speed printers (credits, some cutscenes) keep their timing. The loop stops at the first non-`RENDER_PRINT` result: a button wait, a pause, a scroll or the end. The per-speed table also maps INSTANT to 16 characters per frame for printers that bypass the loop. `menu.c` maps INSTANT to delay 1 and accepts the new maximum in `GetPlayerTextSpeedDelay`.

## KEEP STREAK

In each of the seven lobbies' `EventScript_QuitWithoutSaving` (`data/maps/BattleFrontier_*Lobby/scripts.inc`), after the "didn't save" message:

Battle Tower lobby, for example:

```
    goto_if_set FLAG_OPT_KEEP_STREAK, BattleFrontier_BattleTowerLobby_EventScript_KeepStreak
    tower_set TOWER_DATA_WIN_STREAK, 0               @ vanilla reset
    tower_set TOWER_DATA_WIN_STREAK_ACTIVE, FALSE
BattleFrontier_BattleTowerLobby_EventScript_KeepStreak::
    frontier_set FRONTIER_DATA_CHALLENGE_STATUS, 0
    setvar VAR_TEMP_CHALLENGE_STATUS, 255
    release
    end
```

The new label sits right after the vanilla reset lines, so with the flag set the script jumps over them; without it, it falls through exactly as before. Either way the in-progress status is cleared so the receptionist doesn't trigger again. The other six lobbies have the same shape with their own `*_set` commands.

## Battle Factory IV fix

`src/battle_tower.c`, where Factory opponent IVs are chosen. Vanilla (pret without `BUGFIX`) takes the challenge number from `towerWinStreaks[battleMode][FRONTIER_LVL_50]`: the Tower's streak, and always the Lv50 one. The hack makes the `BUGFIX` lookup unconditional and adds the option:

```c
u8 lvlMode = gSaveBlock2Ptr->frontier.lvlMode;
u8 battleMode = VarGet(VAR_FRONTIER_BATTLE_MODE);
u8 challengeNum = gSaveBlock2Ptr->frontier.factoryWinStreaks[battleMode][lvlMode] / FRONTIER_STAGES_PER_CHALLENGE;
if (FlagGet(FLAG_OPT_FACTORY_IV_VANILLA))
    challengeNum = gSaveBlock2Ptr->frontier.towerWinStreaks[battleMode][FRONTIER_LVL_50] / FRONTIER_STAGES_PER_CHALLENGE;
if (gSaveBlock2Ptr->frontier.curChallengeBattleNum < FRONTIER_STAGES_PER_CHALLENGE - 1)
    fixedIV = GetFactoryMonFixedIV(challengeNum, FALSE);
else
    fixedIV = GetFactoryMonFixedIV(challengeNum, TRUE); // last trainer in a challenge
```

## Lounge 7 (move tutors)

`data/maps/BattleFrontier_Lounge7/scripts.inc`:

- `EventScript_ConfirmMoveSelection`: `goto_if_set FLAG_OPT_TUTOR_COSTS_BP` → the vanilla BP check and confirmation; otherwise a free confirmation.
- `EventScript_TeachTutorMove`: after `ChooseMonForMoveTutor`, `goto_if_unset FLAG_OPT_TUTOR_COSTS_BP` skips `special TakeFrontierBattlePoints`.
- New NPCs in `map.json`: `EventScript_MoveRelearner` (uses `ChooseMonForMoveRelearner` / `TeachMoveRelearnerMove`, no Heart Scale) and `EventScript_MoveDeleter`.
