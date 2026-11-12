# Getting Started

*Level 1: for players. For how this works under the hood, see [How It Works](How-It-Works).*

## What you need

- A legally obtained **Pokémon Emerald (USA)** ROM. This project doesn't provide one. It must be the clean, unmodified US release:
  - MD5 `605b89b67018abcea91e693a4dd25be3`
- The patch file, `pokeemerald-frontier-start-v1.46.bps`, from the [Releases page](https://github.com/andrewjose/pokeemerald-frontier-start/releases).
- A patching tool:
  - [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) runs in your browser, nothing to install.
  - [Flips](https://github.com/Alcaro/Flips) for Windows, macOS or Linux.
- A GBA emulator ([mGBA](https://mgba.io/) is recommended) or a GBA flash cart.

## Patching the ROM

1. Open Rom Patcher JS (or Flips).
2. Choose your clean Emerald ROM as the **ROM file** and the `.bps` as the **patch**.
3. Apply the patch and save the result, for example as `Emerald Frontier Start.gba`.
4. *(Optional but recommended)* Check the patched file's MD5. It should be `6b0559abe18d52d705dc6445aa337b74`. Rom Patcher JS shows the checksum of the file you load, and most emulators can show it too.

If the patcher complains that the source ROM doesn't match, your ROM isn't the clean US version. See [FAQ and Troubleshooting](FAQ-and-Troubleshooting#patching-problems).

## Starting a new game

You must start a **new game**. Loading an existing Emerald save won't give you the Frontier start, the teams or the PC boxes.

1. **Title screen.** It reads EMERALD with BATTLE FRONTIER underneath. Press START.

   ![Title screen](images/title.png)

2. **NEW GAME.** There's no Professor Birch speech. You go straight to choosing boy or girl, then your name.
3. **The guide.** You arrive at the Battle Frontier and a short overview of the hack appears. You can read it again any time from **OPTION > GUIDE**.

   ![The guide on arrival](images/guide.png)

4. **Pick a settings preset.** This sets several options at once. You can change any of them later in OPTION.
   - **VANILLA**: Emerald's own settings, with this hack's extra features turned off.
   - **VANILLA+** *(the default)*: the hack's features on, FAST text.
   - **MODERN**: everything on, plus INSTANT text, battle animations off, SET battle style and your win streak kept if you switch off mid-challenge.

   ![Settings preset menu](images/preset_menu.png)

   The full list of what each preset changes is on [Options and Presets](Options-and-Presets).
5. **Pick a fighting style.** You get that team at level 50, ready to battle. The menu calls them RECOMMENDED, OFFENSE, STALL, SPEED, TRICK ROOM, RAIN DANCE, SUN and SAND.

   ![Fighting style menu](images/style_menu.png)


   | Style | Team | Idea |
   |---|---|---|
   | **Recommended** | Latios, Metagross, Swampert, Salamence, Snorlax, Suicune | Proven Battle Tower picks from the "Conquer the Tower" guide. A good first choice. |
   | **Offense** | Salamence, Gengar, Heracross, Starmie, Metagross, Jolteon | Hit hard and fast before the opponent sets up |
   | **Stall** | Skarmory, Blissey, Umbreon, Quagsire, Dusclops, Claydol | Wear the opponent down with Spikes, Toxic and recovery |
   | **Speed Control** | Aerodactyl, Dugtrio, Crobat, Electrode, Ninjask, Sneasel | Outspeed everything |
   | **Trick Room** | Dusclops, Porygon2, Hariyama, Marowak, Torkoal, Mawile | Slow, bulky hitters |
   | **Rain** | Ludicolo, Kingdra, Kabutops, Lanturn, Pelipper, Tentacruel | Rain Dance plus Swift Swim and water moves |
   | **Sun** | Ninetales, Venusaur, Charizard, Victreebel, Flygon, Armaldo | Sunny Day, Chlorophyll and instant Solar Beams |
   | **Sand** | Tyranitar, Flygon, Claydol, Steelix, Cacturne, Armaldo | Sandstorm chip damage and sturdy Rock/Ground types |

   Full movesets are on [Teams and PC Boxes](Teams-and-PC-Boxes). Trick Room in this list is a team style: the move Trick Room doesn't exist in Emerald, so the team relies on naturally slow Pokémon.

That's it. You're standing in the middle of the Battle Frontier.

![Free to explore at the Battle Frontier](images/arrival.png)

## What you start with

- Your chosen team at **level 50** (the level most Frontier challenges use).
- **14 PC boxes** of ready-made Pokémon: every style's team at level 50 and level 100, the legendaries, and the Battle Tower sets from the "Conquer the Tower" guide. See [Teams and PC Boxes](Teams-and-PC-Boxes).
- **All eight badges**, so HMs work in the field and every Pokémon obeys you.
- The **National Pokédex**, **running shoes**, the **Frontier Pass** and the PokéNav.
- Items:
  - 900 of every berry (what doesn't fit in the Berry Pocket goes to the PC)
  - 99 of every TM (TM01 to TM50) and one of every HM (HM01 to HM08)
  - 99 each of Master Ball, Max Repel and Rare Candy
  - 99 each of HP Up, Protein, Iron, Carbos, Calcium and Zinc
- Every Frontier facility open.

## Your first five minutes

1. **Look at your team.** Open the party menu, pick a Pokémon and choose SUMMARY. If you want to change anything (moves, nature, item, EVs), choose **EDIT** instead. See [Pokémon Editor](Pokemon-Editor).
2. **Pick a facility.** The Battle Tower is the simplest: straight battles with your own team. The Battle Factory (rental Pokémon) is a good way to try the battle tools, because L+R also works on its rental screen.
3. **Try L+R in battle.** When you're choosing FIGHT/BAG/POKéMON/RUN, or choosing a move, press L and R together. You'll see every Pokémon on both sides: stats, IVs, EVs, moves and more. Press A for damage estimates. See [Battle Tools](Battle-Tools).
4. **Highlight a move.** The opponent's HP bar flickers to show how much damage that move would do.
5. **Save often.** Saving works as normal. If you picked MODERN, quitting mid-challenge without saving no longer resets your streak.

## Controls added by the hack

| Where | Buttons | What happens |
|---|---|---|
| Battle (action or move menu) | **L + R** | Opens the battle info screen |
| Battle Factory rental / swap screen | **L + R** | Opens the info screen for the rental Pokémon |
| Party menu or PC | choose **EDIT** | Opens the Pokémon editor |
| Overworld | **R + START** | Opens the debug menu (below) |
| OPTION | **GUIDE** | Shows the overview again |

![TheXaman's debug menu](images/debug_menu.png)

The debug menu has warping, items, flags and variables, battle tests, a Pokémon creator and a shortcut to the PC. It's there for testing; you don't need it to play.

## Next steps

- [Teams and PC Boxes](Teams-and-PC-Boxes): what's in each team and box.
- [Battle Tools](Battle-Tools): reading the info screen and damage numbers.
- [Frontier Services](Frontier-Services): free move tutors, relearner and deleter.
