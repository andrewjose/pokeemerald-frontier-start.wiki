# Frontier Services

*Level 1: for players. For the script changes behind these, see [Save Layout and Flags](Save-Layout-and-Flags) (Level 3).*

Besides the teams and battle tools, the hack changes a few things around the Battle Frontier so you can spend your time battling.

## The move tutors' house

The house with the two Frontier move tutors (Battle Frontier Lounge 7, in the Frontier's western half) now has four helpers:

| Who | What they do | In the original game |
|---|---|---|
| **Left tutor** | Teaches Softboiled, Seismic Toss, Dream Eater, Mega Punch, Mega Kick, Body Slam, Rock Slide, Counter, Thunder Wave and Swords Dance | Charged Battle Points |
| **Right tutor** | Teaches Defense Curl, Snore, Mud-Slap, Swift, Icy Wind, Endure, Psych Up, Ice Punch, ThunderPunch and Fire Punch | Charged Battle Points |
| **Move relearner** | Teaches a Pokémon a move it could have learned by leveling up. Free, no Heart Scale needed | Not here (the relearner is in Fallarbor Town and wants a Heart Scale) |
| **Move deleter** | Makes a Pokémon forget a move, including HMs | Not here (the deleter is in Lilycove City) |

With **OPTION > FREE TUTORS** set to OFF, the two tutors charge Battle Points again. The relearner and deleter are always free.

The [Pokémon Editor](Pokemon-Editor) can also set moves directly, including moves a Pokémon can't normally learn.

## Starting items

You start with:

| Item | Amount |
|---|---|
| Every berry | 900 of each (what doesn't fit in the Berry Pocket goes to the PC's item storage) |
| TM01–TM50 | 99 of each |
| HM01–HM08 | 1 of each |
| Master Ball | 99 |
| Max Repel | 99 |
| Rare Candy | 99 |
| HP Up, Protein, Iron, Carbos, Calcium, Zinc | 99 of each |

Plus all eight badges, the National Pokédex, running shoes, the PokéNav and the Frontier Pass.

## Badges and obedience

You start with all eight badges (since v1.46). That means:

- HMs like Surf, Fly and Waterfall work outside battle, so you can travel anywhere.
- Pokémon with another trainer's ID obey you at any level. The preset Pokémon already have you as their trainer, but this matters for Pokémon you trade in.

## Keeping your streak

In the original game, if you switch off in the middle of a Frontier challenge without saving, the next time you load the receptionist tells you that you didn't save and your **win streak resets to zero**.

With **OPTION > KEEP STREAK** set to ON (the MODERN preset turns it on), the receptionist still says you didn't save, but your streak is kept. You just restart the challenge from the lobby. It works at all seven facilities.

## Battle Factory fix

The Battle Factory gives its opponents' Pokémon better IVs as your win streak grows. Emerald has a bug here: it looks at your **Battle Tower** streak instead of your **Factory** streak. So a player with a long Tower streak met very strong Factory opponents from the first battle, and a player with no Tower streak met weak ones however far they got in the Factory.

The hack fixes this, so the Factory uses its own streak. Set **OPTION > FACTORY IVS** to VANILLA if you want the original behavior (for example, to compare with records set on the original game).

## The debug menu

Press **R + START** on the map to open TheXaman's debug menu. It can warp you anywhere, give items and Pokémon, change flags and variables, start test battles, fill the PC and open the PC from anywhere. It's meant for testing; using it can put your game into states the normal game never reaches, so save first.
