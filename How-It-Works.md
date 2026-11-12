# How It Works

*Level 2: for software engineers who haven't worked on GBA games or decompilations. Game-specific ideas are explained as they come up. For exact files, functions and layouts, go to the [Technical Reference](Technical-Reference) (Level 3).*

## Contents

1. [The starting point: a decompilation](#the-starting-point-a-decompilation)
2. [The machine: GBA constraints that shape the code](#the-machine-gba-constraints-that-shape-the-code)
3. [How the game is structured](#how-the-game-is-structured)
4. [How a new game starts](#how-a-new-game-starts)
5. [The preset PC boxes](#the-preset-pc-boxes)
6. [The battle info screen](#the-battle-info-screen)
7. [The damage calculator](#the-damage-calculator)
8. [The HP-bar preview](#the-hp-bar-preview)
9. [The Pokémon editor](#the-pokémon-editor)
10. [Options without breaking saves](#options-without-breaking-saves)
11. [INSTANT text](#instant-text)
12. [Rule changes: streaks and the Factory fix](#rule-changes-streaks-and-the-factory-fix)
13. [Trade-offs and limits](#trade-offs-and-limits)

---

## The starting point: a decompilation

Pokémon Emerald shipped in 2005 as a 16 MB binary for the Game Boy Advance's ARM7 CPU. The [pret](https://github.com/pret/pokeemerald) project rewrote it by hand as C and assembly that **compiles back to the byte-identical original ROM**. To get identical bytes they use `agbcc`, a rebuild of the GCC 2.95-era compiler Game Freak used; a modern compiler would generate different (often better) machine code.

"Matching" is the whole point: if the output hashes the same as the retail cartridge, the source is a faithful, buildable model of the game. That turns ROM hacking into ordinary software work:

| Old-style ROM hacking | Decomp hacking (this project) |
|---|---|
| Find code by reverse engineering, patch bytes at fixed addresses | Read and edit C functions with real names |
| Hunt for free space in the ROM, write jumps to it | Add a `.c` file; the linker lays everything out |
| Change a table → recalculate every pointer to it | Change a `const` array; the build updates references |
| Hex-edit scripts | Edit readable script source (`.inc` files) |

The cost is that the output no longer matches retail, so pret's `make compare` (which checks the ROM's SHA1) can't be used as a regression test on this branch.

**Branch history.** `frontier-start` is pret's `master`, merged with [TheXaman's `tx_debug_system`](https://github.com/TheXaman/pokeemerald/tree/tx_debug_system) (a debug menu and Pokémon creator), then one commit per version of the hack, v1.0 to v1.46. `master` stays an untouched copy of pret, so `git diff master frontier-start` shows the whole hack.

## The machine: GBA constraints that shape the code

If you've written backend or app code, these are the surprises:

- **No operating system, tiny RAM.** 256 KB of slow work RAM (EWRAM) and 32 KB of fast RAM (IWRAM). There's a small heap. New screens allocate their state when they open, free it when they close, and handle allocation failure (the info screen simply returns to the battle if it can't get memory).
- **The ROM is read-only and memory-mapped.** Data that never changes can live in ROM as `const` arrays and be read directly at no RAM cost. The preset PC boxes (18 KB of Pokémon data) live there since v1.38.
- **Tile-based graphics.** The screen is 240×160, built from 8×8-pixel **tiles** on up to four **background layers**, plus up to 128 **sprites**. Drawing a screen means loading tile graphics, **palettes** (16-color tables) and **tilemaps** (grids of tile indices) into video RAM. When the L+R info screen opens, the battle's tiles are thrown away and rebuilt on exit, exactly the way the game already handles opening the Bag mid-battle.
- **One frame at a time.** Everything runs from a 60 Hz main loop. There are no threads. Long work is split into **tasks** (small state machines run once per frame) and **callbacks** (the current "screen" function). Waiting for a fade means returning and checking again next frame.
- **The save is a fixed-size struct** written to 128 KB of flash. You can't add fields without breaking old saves, so this hack reuses spare bits and unused flags (see [Options without breaking saves](#options-without-breaking-saves)).
- **Old C.** `agbcc` is a 1990s GCC. No C99 `for (int i...)`, careful with large stack arrays (the box-filling code reuses one static buffer rather than a big local, because agbcc mishandled it across a loop).

## How the game is structured

A few game concepts that come up everywhere:

| Concept | What it is | Analogy |
|---|---|---|
| **Callback (CB2)** | The function the main loop calls every frame; switching screens swaps it | The current "route" or top-level view |
| **Task** | A small function plus 16 words of state, run every frame until it destroys itself | A coroutine or a job on an event loop |
| **Script** | Event bytecode (`msgbox`, `goto_if_set`, `special`, …) assembled from `.inc` files | A DSL for cutscenes and NPCs |
| **Special** | A C function a script can call by name | An FFI call from the DSL into C |
| **Flag** | One of ~2,400 global booleans in the save | Feature flags / persisted state bits |
| **Var** | A 16-bit global in the save (or a temporary one like `VAR_0x8004`) | Persisted integer; `0x8004`–`0x8007` are used to pass arguments to specials |
| **Battle controller** | A per-battler state machine that runs during a battle (one for the player, one for the AI, others for link and recorded battles) | An input handler per player |

## How a new game starts

Vanilla Emerald starts with Professor Birch's speech, then a moving-truck cutscene in Littleroot Town. The hack changes three places:

1. **The intro** (`main_menu.c`): the Birch sprite and speech are skipped. The code jumps straight into the existing "boy or girl?" and naming steps, then skips the send-off speech.
2. **New-game setup** (`new_game.c`): after the normal reset of the save, it sets the story flags a finished game would have (game clear, Frontier Pass, badges, Pokédex, running shoes, the Frontier's intro cutscene already seen), gives the starting items, and warps the player to the Battle Frontier instead of the truck.
3. **A script** (`data/scripts/ArchetypeSelect.inc`) runs when the player arrives. It waits for the "BATTLE FRONTIER" location banner to finish sliding in (its animation corrupts the menu box otherwise), shows the guide, the settings-preset menu and the fighting-style menu, then calls two specials: `ApplySettingsPreset` and `GivePresetPartyAndFillBoxes`.

Setting **flags** is how you "skip" content in this kind of game: nearly every event checks flags to decide whether it has already happened. Rather than editing every script, the hack sets the flags that the rest of the game already checks.

## The preset PC boxes

A Pokémon in the save isn't a plain struct you can write fields into:

- Its 48 bytes of core data are split into **four 12-byte blocks** (growth, attacks, EVs/condition, misc).
- The **order of the blocks depends on the Pokémon's "personality"**, a random 32-bit value that also decides its nature, gender, ability and shininess.
- The blocks are **XOR-encrypted** with a key made from the personality and the original trainer's ID, and a **checksum** guards the result.

That's the game's anti-cheat: change a byte naively and the checksum fails, and the Pokémon becomes a "Bad Egg". The game's own `SetMonData`/`GetMonData` decrypt, edit and re-encrypt for you.

**Before v1.38**, the hack built all 225 box Pokémon at new-game time with the game's own `CreateMon`. Shiny Pokémon need a personality whose halves XOR with the player's ID to a small number, which meant a brute-force search for each one: about 20 seconds of a frozen screen.

**Since v1.38**, the boxes are **precomputed**: the old code path was run once with a fixed trainer ID, the PC was dumped from RAM, and `tools/preset_boxes/bake.py` turned the dump into a C array in ROM. At new game each Pokémon is copied out and **re-keyed** for the real player: decrypted under the old ID, re-encrypted under the player's ID and name. The shiny ones get a new personality that's shiny for the player and keeps the same nature, gender and ability.

It's the same idea as replacing slow startup work with a precomputed fixture plus a small migration for the one field that varies per user. The original code path is kept behind a compile-time switch (`PRESET_BOXES_BAKED`) so the data can be regenerated. Details: [Preset Boxes and Baking](Preset-Boxes-and-Baking).

## The battle info screen

**Hooking input.** The player's battle controller is a state machine that runs each frame while the player picks an action or a move. The hack adds a check at the top of those two input handlers: if L and R are held together, fade out and open the info screen; otherwise carry on as normal. Doing the check *before* the A button is handled matters for the L=A button mode, where L alone means A: the code waits a few frames after L to see whether R follows.

**Suspending the battle.** Opening a new full-screen UI mid-battle sounds risky, but the game already does it for the Bag and the party menu. The info screen follows the same pattern: tear down the battle graphics, run its own callback, and on exit call the game's own `ReshowBattleScreenAfterMenu` to rebuild them. Nothing in the battle state is written, so the battle continues exactly as it would have. The screen even saves and restores a few display registers it changes.

**Reuse.** The screen takes "one or two lists of Pokémon" as input rather than reading the battle directly. So the Battle Factory's rental and swap screens reuse it by passing their own lists (six rentals; the opponent's team "as healed" plus yours) and a callback that rebuilds their own screen on exit.

Details: [Battle Info Screen Internals](Battle-Info-Screen-Internals).

## The damage calculator

The game computes damage inside **battle-script commands** that run when a move is used. They work on shared globals (current attacker, target, move, power, flags) and call the random number generator along the way. That's fine for running a battle but awkward for asking "what would happen?".

`battle_info_damage.c` answers that question without changing anything:

- It **mirrors the script-level power changes**: the code that, for example, computes Hidden Power's type, Return's power from friendship, Flail's power from HP, or Weather Ball's type from the weather lives in individual script commands, so the calculator has its own copy of those rules.
- It **saves every global** that the damage functions read or write, sets them up for the hypothetical attack, calls the game's own `CalculateBaseDamage`, applies critical hits, STAB and the type chart as the scripts do, then **restores the globals**.
- It **never calls `Random()`**. Instead of rolling the 85–100% damage factor, it reports the whole range. (Calling the RNG would advance it and change what actually happens in the battle.)

Reusing the game's functions means abilities, items, weather and type quirks behave exactly as in a real attack, with no second damage formula to drift out of sync. The trade-off is that those functions were never meant to be called this way, so the save-and-restore list has to cover everything they touch.

Details: [Damage Calculator Internals](Damage-Calculator-Internals).

## The HP-bar preview

The preview reuses the calculator, but drawing it was its own problem. The HP bar is a **sprite** whose tiles the battle code redraws when HP changes. Rather than go through that code (which would change the bar's state), the preview:

1. copies the bar's current tiles out of video RAM,
2. paints the forecast directly into a copy of those pixels (two rows of the bar), and
3. writes them back, alternating with the original every 40 of 60 frames so you see it flicker,
4. and puts the original tiles back as soon as the cursor moves or the menu closes.

It's the equivalent of drawing an overlay into a framebuffer and restoring the saved region afterwards, instead of mutating the widget's model.

## The Pokémon editor

The editor is a full-screen UI with the same layout as the info screen, but every cell is editable. The interesting part is the **personality** problem again. Nature, gender and shininess are *derived* from the personality value, and the personality also keys the encryption and block order of everything else. You can't change "nature" as a field.

So when you change one of those three, the editor:

1. **searches for a new personality** that gives the wanted nature, gender and shininess. It builds the value to satisfy gender (low byte) and shininess (the two halves XORed with the trainer ID) directly, then tries random values until the nature (personality mod 25) also matches, about 1 try in 25 on average;
2. **re-keys the Pokémon in place** with the same helper the preset boxes use: decrypt under the old personality, write the blocks back in the new order, encrypt under the new personality, fix the checksum;
3. **recalculates its stats** for the new nature.

It's like changing a primary key that's also the encryption salt and the column order: decrypt, rewrite, re-encrypt. Everything else (moves, IVs, EVs, item, nickname and so on) is untouched. The ability is a separate stored bit in Gen 3, so it's set directly. Other fields go through `SetMonData` as normal.

(The comment at the top of `pokemon_editor.c` still describes an older approach that rebuilt the Pokémon with `CreateMon`; the code now re-keys in place.)

The move list shows **learnable moves first**: level-up moves, TMs/HMs and tutor moves of the species and all its earlier evolutions, plus its base form's egg moves, collected into a bitset when the editor opens.

## Options without breaking saves

The save format is fixed. The hack needed seven new settings and found room for them without changing the size of anything:

- **Two** went into **spare bits** in the options word that was already in the save (padding after the existing bitfields): DMG PREVIEW and INFO START.
- **Five** use **event flags that Emerald never touches** (flags `0x27`–`0x2B`): L+R INFO, EDIT MENU, FREE TUTORS, FACTORY IVS and KEEP STREAK.
- INSTANT text needed a new value for the **existing** 3-bit text-speed field, which had room.

Every new setting is designed so that **0 / clear means the hack's default**. A save from an older version has zeros there, so it reads the right values with no migration code. The settings presets just write all of these at once.

Details: [Save Layout and Flags](Save-Layout-and-Flags).

## INSTANT text

The game's text printer is a per-window state machine that draws **one character per frame** (more at FAST), copying the window to video RAM as it goes. At INSTANT, the printer instead loops: render a glyph, render the next, … until it reaches a pause or a "wait for button", then copies the window to video RAM **once**. It's bounded (at most 1,024 steps per frame) so a malformed string can't hang the game.

## Rule changes: streaks and the Factory fix

**KEEP STREAK.** If you switch the GBA off mid-challenge without saving, Emerald notices on the next load (a "challenge in progress" status is still set) and each facility's receptionist script resets your streak. Each of the seven lobby scripts got one branch: if the KEEP STREAK flag is set, skip the reset and only clear the in-progress status.

**Battle Factory IVs.** pret's source has `#ifdef BUGFIX` blocks marking known bugs in the original game, with the correct code beside them. The Factory reads the wrong streak (the Tower's) when choosing opponent IVs; the hack always takes the `BUGFIX` path unless the FACTORY IVS option asks for the original behavior.

## Trade-offs and limits

- **US only.** Everything targets the US ROM (`pokeemerald`); the patch needs it.
- **No `make compare`.** The ROM intentionally differs from retail, so there's no automatic "nothing else changed" check.
- **Finite free space in the save.** Unused flags and spare bits run out, and other hacks may use the same "unused" flags. The hack documents each one it uses.
- **Baked data is coupled to the struct layout.** Change how box Pokémon are built and the baked array has to be regenerated.
- **Calculator coupling.** The damage calculator's copies of script logic must be kept in step with the battle scripts if those are changed.

## Where next

- [Building from Source](Building-from-Source): build it yourself.
- [Technical Reference](Technical-Reference): the Level 3 map of every change.
