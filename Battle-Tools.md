# Battle Tools

*Level 1: for players. For how these work, see [How It Works](How-It-Works#the-battle-info-screen) (Level 2) or [Battle Info Screen Internals](Battle-Info-Screen-Internals) and [Damage Calculator Internals](Damage-Calculator-Internals) (Level 3).*

The hack adds three tools that show you what's going on in a battle: the **L+R info screen**, a **damage calculator** inside it, and a **damage preview** on the HP bars. Looking never changes the battle: the same moves, rolls and outcomes happen whether you look or not.

## The L+R info screen

### Opening it

In a battle, while you're choosing an action (FIGHT / BAG / POKéMON / RUN) or choosing a move, press **L and R together**. The screen fades out and the info screen appears. Press **B** (or START) to go back to exactly where you were.

If you use the **L=A** button mode in OPTION, pressing L on its own still works as A: the game waits a moment to see whether R follows.

It doesn't work in link battles or in recorded battles (Frontier battle videos). It can be turned off with **OPTION > L+R INFO**.

### What it shows

![Info screen: the opponent's Salamence, stats view](images/info_foe_stats.png)

The screen covers every Pokémon on **both sides**, including the ones still in the party, not only the ones on the field.

- **Header:** your name versus the opponent (trainer class and name, both trainers in a double battle with two opponents, or WILD POKéMON), with party icons for the side you're looking at.
- **Left panel:** the Pokémon's name, level, gender, whether it's IN BATTLE, IN PARTY or FAINTED, SHINY or TRANSFORMED, its nature, ability, held item, HP and status (SLP, PSN, TOX, BRN, FRZ, PAR), Hidden Power type, and its four moves with PP.
- **Right panel (stats view):** a table of each stat with its current value (STAT), IVs, EVs and in-battle stat stage (STG, such as +2 after a Swords Dance), plus accuracy (ACC) and evasion (EVA) stages and the EV total.

| Button | Does |
|---|---|
| D-pad | Previous / next Pokémon on this side |
| L or R | Switch to the other side |
| A | Switch between the stats view and the damage view |
| SELECT | Stats view: switch side. Damage view: pick a different target |
| B or START | Back to the battle |

![Info screen: your Latios after Intimidate, shown as -1 ATK](images/info_your_stats.png) ![Info screen: a party member that isn't in battle](images/info_party_member.png)

The left picture shows your Latios with a **-1** Attack stage from the foe's Intimidate. The right one is a Pokémon still in your party (IN PARTY), so there's no stage column.

By default it opens on the **opponent's side**. **OPTION > INFO START** can make it open on your side instead.

### Seeing the opponent's details

Yes, it shows the opponent's IVs, EVs, nature, item and full moveset. Frontier trainers' Pokémon are generated with fixed sets, so this is information a careful player could work out from guides, made visible. If you'd rather play blind, turn it off in OPTION.

## The damage calculator

In the info screen, press **A** to switch to the damage view. For each of the current Pokémon's moves, it shows what that move would do to a **target** on the other side. The target is shown at the top of the right panel with its icon, HP and status. Press **SELECT** to pick a different target: it cycles through every Pokémon on the other side, including ones in the party. The screen remembers whether you last used the stats or damage view and opens on that one next time.

![Damage view: Salamence's moves against Latios](images/info_damage.png)

Here the foe's Salamence is attacking your Latios: Rock Slide does 49–59% and might take two hits (`2HKO?`); Earthquake is `IMMUNE` because of Latios's Levitate; Fire Blast and Brick Break are not very effective (blue).

| Column | Meaning |
|---|---|
| **DMG%** | Damage range as a percentage of the target's maximum HP, for example `38-45`. **Red** = super effective, **blue** = not very effective. |
| **KO** | How many hits it takes to knock the target out from its **current** HP. `OHKO` = one hit, `2HKO` = two hits, and so on. A `?` means only some damage rolls are enough, for example `2HKO?`. A red OHKO is guaranteed; an orange one is possible. |
| **CRIT%** | The damage range if the move lands a critical hit. For multi-hit moves this column shows the number of hits instead, such as `x2-5`. |

Some moves show a word instead of a number:

| Shown | Meaning |
|---|---|
| `-` | A status move (no damage) |
| `IMMUNE` | The target can't be hit by it: a type immunity (Normal vs. Ghost) or an ability (Levitate vs. Ground, Volt Absorb, Flash Fire, Wonder Guard, …) |
| `FAILS` | The move would fail right now, for example Spit Up with no Stockpile, Explosion against Damp, or Dream Eater on a target that's awake |
| `VARIES` | The damage depends on what happens this turn: Counter, Mirror Coat, Bide |
| `OHKO` (in the DMG% column) | A one-hit-KO move (Fissure, Guillotine, Horn Drill, Sheer Cold) that can work on this target, if it hits |

### What it takes into account

The calculator uses the game's own damage formula, so it includes everything the game does: stats and stat stages, natures, abilities, held items (Choice Band, type-boosting items and so on), STAB, type matchups, weather, Reflect and Light Screen, Mud Sport and Water Sport, Charge and Flash Fire. Moves whose power changes are calculated properly: Hidden Power, Return and Frustration, Flail and Reversal, Low Kick, Weather Ball, Facade, Eruption and Water Spout, Magnitude and Present (shown as the full range), Triple Kick, Rollout and Fury Cutter, Spit Up, Beat Up and Future Sight. Fixed-damage moves (Seismic Toss, Night Shade, Dragon Rage, SonicBoom, Super Fang, Endeavor, Psywave) show their fixed amount, and moves that hit harder in special cases do too: Earthquake against a Pokémon using Dig, Gust and Twister against Fly, Stomp against Minimize, SmellingSalt against paralysis.

The line under the target lists anything on the field that's changing the numbers, for example `RAIN  REFLECT`.

**Pokémon not on the field.** If either Pokémon is in the party instead of in battle, the calculation treats it as if it had just switched in (no stat stages), and the screen says **As if switched in** in orange.

### What the range means

Every hit in Pokémon deals a random 85% to 100% of its full damage. The calculator doesn't pick one of those: it shows the whole range, from the lowest roll to the highest. Critical hits are shown separately because they're a separate chance (normally 1 in 16).

## The HP-bar damage preview

When you're choosing a move in battle, **highlighting** a move (before you press A) makes the target's HP bar flicker between its current HP and what it would have left after the hit:

| No preview (status move) | Thunderbolt: a pale band for the roll | Dragon Claw: knocks it out on any roll |
|---|---|---|
| ![](images/preview_none_zoom.png) | ![](images/preview_thunderbolt_zoom.png) | ![](images/preview_ohko_zoom.png) |

- The **remaining** part of the bar is what's left after the best possible roll for you.
- The **pale** part is the damage that depends on the random roll.
- The **empty** part is damage the move always does, whatever the roll.

In a double battle every Pokémon the move would hit gets a preview, including your partner for moves like Earthquake and Surf. When you choose a target, only that target is previewed. The preview disappears as soon as you leave the move menu. Status moves, immunities and moves like Counter don't show a preview.

It can be turned off with **OPTION > DMG PREVIEW**.

## In the Battle Factory

At the Battle Factory you rent Pokémon instead of using your own, so the info screen also works on the Factory's own screens:

- **Rental screen** (choosing three of six Pokémon): press **L+R** to see all six rentals in full. The ones you've picked are marked `PICK 1`, `PICK 2` and `PICK 3`.
- **Swap screen** (after a win, trading one of yours for one of the opponent's): press **L+R** to see the Pokémon of the trainer you just beat (shown fully healed, as you'd receive them) and your own. Their side is titled with that trainer's class and name.

Press B to return to where you were, with your cursor and choices as you left them.

## Tips

- Before a risky turn, check the KO column against your own Pokémon (press L/R to switch sides): it tells you whether the opponent can knock you out this turn.
- In the Battle Factory, use L+R on the rental screen to compare natures and moves before choosing; the rental Pokémon's IVs depend on your streak.
- The calculator shows damage, not accuracy. A move that would OHKO still has to hit.
