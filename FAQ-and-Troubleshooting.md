# FAQ and Troubleshooting

*Level 1: for players.*

## General

**Do I have to play the story?**
No. A new game skips the story entirely and starts you at the Battle Frontier with all eight badges. The rest of Hoenn is still there: you can Fly or Surf anywhere if you want to.

**Can I use my old Emerald save?**
No. The Frontier start, teams, PC boxes and items are set up when you start a **new game**. An old save loads as an ordinary Emerald save.

**Does this work on real hardware?**
It's built from the same decompilation as retail Emerald, so it should run on a GBA, DS or flash cart like Emerald does. Most testing has been in emulators, so reports from real hardware are welcome.

**Which emulator should I use?**
mGBA is recommended. Any accurate GBA emulator should work. The save type is the same as Emerald's (128 KB flash), so set your emulator or flash cart to that if it doesn't detect it.

**Is it hard?**
The Frontier is the hardest part of Emerald, and the hack doesn't change the opponents (except fixing the Battle Factory bug). What it changes is how quickly you get there and how much information you have.

**Is using the L+R screen cheating?**
It's your choice. It shows information a careful player could work out from guides and records, and it never changes the battle. If you'd rather play without it, turn it off in OPTION, or pick the VANILLA preset.

**Why are some legendaries refused at the Frontier?**
Emerald bans Mew, Mewtwo, Lugia, Ho-Oh, Celebi, Kyogre, Groudon, Rayquaza, Jirachi and Deoxys from all Frontier challenges. The hack keeps that rule. They're in the PC for use elsewhere and for fun.

**Why won't a facility accept my level 100 team?**
Level 50 challenges only accept Pokémon at level 50 or lower. Use the level 50 half of each box, or choose Open Level.

**Can I get more of an item?**
The debug menu (R + START) has Give X > Item. You start with 99 or 900 of most useful things anyway.

**Can I make my own team?**
Yes. Use the [Pokémon Editor](Pokemon-Editor) on any preset Pokémon, or create a new one from the debug menu (Give X > Pokémon (complex)).

## Patching problems

**The patcher says the ROM doesn't match / checksum error.**
The patch only applies to the clean **Pokémon Emerald (USA)** ROM, MD5 `605b89b67018abcea91e693a4dd25be3`. Common reasons for a mismatch:

- It's another region (European, Japanese, etc.) or a different game.
- It's already patched, or has been trimmed, headered or saved over by a tool.

**The game starts but shows the original Emerald title and story.**
The patch didn't apply, or you loaded the original ROM. Check the MD5 of the patched file: `6b0559abe18d52d705dc6445aa337b74` for v1.46.

**The game shows "The save file is corrupted" or loses my save.**
Make sure your emulator uses a 128 KB flash save for this ROM. If you copied an old Emerald `.sav` next to the patched ROM, the game will load that instead of starting fresh; remove or rename it to start a new game.

**I patched a newer version but my save is from an older one.**
Saves from older versions of the hack load fine: new settings are designed to read as their defaults. Teams and boxes from the older version stay as they were.

## In game

**L+R does nothing in battle.**
Check:
- OPTION > L+R INFO is ON.
- You're on the action menu (FIGHT / BAG / POKéMON / RUN) or the move menu, not during a message or animation.
- It's not a link battle or a recorded battle (battle video), where it's turned off.
- Press both buttons at the same time. With BUTTON MODE set to L=A, pressing L first and R a moment later still works, but not with a long gap.

**The HP bar doesn't show a preview.**
Check OPTION > DMG PREVIEW. Status moves, moves the target is immune to, and moves like Counter don't show one. In a double battle, pressing START swaps your Pokémon's HP bars for numbers, and those don't show a preview either.

**EDIT isn't in the menu.**
It's turned off in OPTION > EDIT MENU, or you're in the Battle Pyramid or Battle Pike, where it's always hidden.

**The tutors want Battle Points.**
OPTION > FREE TUTORS is OFF (the VANILLA preset does this).

**My streak reset after I switched off.**
OPTION > KEEP STREAK is OFF (the default for VANILLA and VANILLA+). Turn it ON, or save before switching off.

**The debug menu broke something.**
The debug menu can set flags and warp to places the normal game wouldn't allow. Reload your last save. If you can reproduce a problem *without* the debug menu, please report it.

## Reporting a bug

Please [open an issue on GitHub](https://github.com/andrewjose/pokeemerald-frontier-start/issues) with:

1. **The version** (shown on the Releases page you downloaded from, e.g. v1.46).
2. **Your emulator or flash cart**, and its version.
3. **What you were doing**: which facility, menu or battle, and what you pressed.
4. **What happened** and what you expected.
5. **A screenshot**, and if you can, your **save file** or a **save state** from just before the problem.

Graphics glitches, text that runs off the screen, wrong damage numbers, and anything that crashes or freezes are all useful reports.

If you're a developer and know where the problem is, see the Level 3 pages starting at [Technical Reference](Technical-Reference).
