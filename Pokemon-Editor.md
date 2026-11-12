# Pokémon Editor

*Level 1: for players. For how it works, see [How It Works](How-It-Works#the-pokémon-editor) (Level 2) or [Technical Reference](Technical-Reference#pokémon-editor) (Level 3).*

The editor lets you change anything about a Pokémon: species, nickname, level, nature, ability, gender, shininess, held item, Poké Ball, IVs, EVs, friendship, Hidden Power type, moves and PP Ups. It's meant for building the exact team you want for the Frontier without breeding or EV training.

## Opening it

![EDIT in the party menu](images/party_edit.png) ![EDIT in the PC](images/pc_edit.png)

- **Party menu:** choose a Pokémon, then **EDIT**.
- **PC:** choose a Pokémon in a box, then **EDIT**.
- **Debug menu** (R + START on the map): Party add, Party edit, PC edit, and Give > Pokémon (complex) all open the editor. *Give* and *Party add* start a brand-new Pokémon.

EDIT isn't offered:

- inside the **Battle Pyramid** and **Battle Pike**, where the rules don't let you change your team mid-challenge, or
- when **OPTION > EDIT MENU** is set to OFF.

## The screen

![The editor](images/editor.png)

It looks like the [L+R info screen](Battle-Tools): a header with the Pokémon's nickname, a strip of party icons, and two panels. The difference is that every value can be selected and changed.

| Button | Does |
|---|---|
| D-pad | Move between values |
| A | Change the selected value (see below) |
| START | Save and leave |
| B | Leave. If you changed something, it asks first |
| L / R | Previous / next Pokémon in the party or box (asks to save first if you changed something) |

When you leave with unsaved changes, you get a choice: **A** save, **SELECT** discard, **B** keep editing.

## Changing each value

| Value | How |
|---|---|
| **Nickname** (header) | A opens the naming screen |
| **Species, Nature, Held item, Ball, Hidden Power, Moves** | A opens a list. Up/down to choose, **L/R jump by letter** (A–Z), A to confirm, B to cancel |
| **Level, IVs, EVs, Friendship** | A starts editing the number. D-pad changes it; **L sets the minimum, R the maximum**; A confirms |
| **Gender, Ability, Shiny** | A switches between the choices |
| **PP Ups** (one per move) | A adds a PP Up (0 to 3) |
| **Max IVs** | A sets every IV to 31 |

### Details worth knowing

- **Moves.** The move list starts on **LEARNABLE**: moves this species can learn by level-up, TM or HM, or move tutor, including moves from its earlier evolutions and its base form's egg moves. Press **SELECT** to switch to **ALL MOVES**. Moves the species can't learn are shown faded but can still be chosen; the battle engine will let it use them.
![The move list](images/editor_moves.png)

- **EVs.** Each stat goes up to 255, and the total can't go over 510. R sets a stat to 252, not 255, because the last 3 points don't add any stat at level 100.
- **IVs** go from 0 to 31. **Max IVs** sets all six to 31.
- **Hidden Power.** Picking a type adjusts the IVs to give that type with the fewest changes possible, each changed IV only by one point.
- **Gender, ability and shininess** can only be changed where the species allows it. Genderless or single-gender species, and species with only one ability, show "Fixed for this species".
- **Nature, gender and shininess** are all tied to a hidden value in each Pokémon (its *personality*). Changing one of them gives the Pokémon a new personality, but everything else (moves, IVs, EVs, item, nickname and so on) is kept. See [How It Works](How-It-Works#the-pokémon-editor) if you're curious why.
- **Level** changes the Pokémon's experience to match, and the stats are recalculated when you save.
- **Mail.** A Pokémon holding Mail can't have its item changed: take the Mail off first.
- **New Pokémon** (from the debug menu): when you finish, you're asked **Keep this one?** and can add it to your party or send it to the PC. If both are full, the editor says there's no room.

## Ideas

- Change a preset team member's nature or EVs to suit a different facility (for example, more bulk for the Battle Palace, where your Pokémon choose their own moves).
- Copy a set from a guide exactly, including the Hidden Power type.
- Swap a legendary that's [banned from the Frontier](Teams-and-PC-Boxes#legendaries-boxes-9-and-10) for an allowed one.
