# Preset Boxes and Baking

*Level 3: for ROM hackers. The player view (what's in each box) is [Teams and PC Boxes](Teams-and-PC-Boxes); the idea is explained in [How It Works](How-It-Works#the-preset-pc-boxes).*

Source: [`src/preset_parties.c`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/src/preset_parties.c), [`src/data/preset_boxes.h`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/src/data/preset_boxes.h), [`tools/preset_boxes/bake.py`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/tools/preset_boxes/bake.py), `SetBoxMonPersonalityAndOtId` in `src/pokemon.c`.

## Entry point

`GivePresetPartyAndFillBoxes` is a special called from `ArchetypeSelect.inc` with:

- `VAR_0x8004`: menu index (0–7). Out of range → 0.
- `VAR_0x8005`: level, 50 or 100 (the script always passes 50).

```c
archetype = sMenuToArchetype[menuIndex];
if (PRESET_BOXES_BAKED)
    LoadBakedBoxes();
else
    { /* run all the fillers: boxes 0-13 */ }

if (archetype < NUM_ARCHETYPES_BASE)          sFillers[archetype](level, 0xFF, 0);   // party
else if (archetype == ARCHETYPE_RECOMMENDED)  FillPartyRecommended();
else if (archetype == ARCHETYPE_TOWER_FIGHTERS) FillPartyFromBox(level == 100 ? 13 : 10);
else /* ARCHETYPE_TOWER_SAMPLES */            FillPartyFromBox(12);
```

Note that the **party** for the eight style archetypes is always built at runtime by the fillers (`boxId == 0xFF` means "to party"); only the **boxes** are baked. The Recommended party is copied from the (already baked and re-keyed) sample-teams box.

### Archetype IDs and menu mapping

| ID | Constant | Menu index | Box |
|---|---|---|---|
| 0 | `ARCHETYPE_OFFENSE` | 1 | 0 |
| 1 | `ARCHETYPE_STALL` | 2 | 1 |
| 2 | `ARCHETYPE_BALANCED` | — (removed v1.24) | 2 |
| 3 | `ARCHETYPE_SPEED` | 3 | 3 |
| 4 | `ARCHETYPE_TRICKROOM` | 4 | 4 |
| 5 | `ARCHETYPE_RAIN` | 5 | 5 |
| 6 | `ARCHETYPE_SUN` | 6 | 6 |
| 7 | `ARCHETYPE_SAND` | 7 | 7 |
| 8 | `ARCHETYPE_TOWER_FIGHTERS` | — | 10 / 13 |
| 9 | `ARCHETYPE_TOWER_SAMPLES` | — | 12 |
| 10 | `ARCHETYPE_RECOMMENDED` | 0 | (from 12) |

`NUM_ARCHETYPES_BASE` = 8 (archetypes with a box pair), `NUM_ARCHETYPES` = 11.

## Box layout (0-based)

| Box | Name | Filler | Contents |
|---|---|---|---|
| 0–7 | OFFENSE, STALL, BALANCED, SPEED, TRICKRM, RAIN, SUN, SAND | `sFillers[i](50, i, 0)`, `sFillers[i](100, i, 6)` | L50 in slots 0–5, L100 in 6–11 |
| 8 | LGD LV50 | `FillLegendaryBox(50, 8)` | 23 sets, slots 0–22 |
| 9 | LGD L100 | `FillLegendaryBox(100, 9)` | same 23 at L100 |
| 10 | FIGHTERS | `FillTowerFightersBox(50, 10)` | 30 "Conquer the Tower" fighter sets (pp. 5–8), shiny |
| 11 | FIGHTS 2 | `FillTowerFightersOverflowBox(11)` | Registeel, Rhydon, Heracross (Adamant), shiny |
| 12 | SAMPLES | `FillTowerSamplesBox(12)` | Team Blue (0–2), Havoc (3–6), Steamroller (7–9) at L50; same at L100 in 10–19; shiny |
| 13 | FIGHT100 | `FillTowerFightersBox(100, 13)` | the 30 fighters at L100 |

225 Pokémon in all (8×12 + 2×23 + 30 + 3 + 20 + 30). Box names are 8 characters max (`BOX_NAME_LENGTH`), which is why they're abbreviated.

## How a preset Pokémon is created (unbaked path)

All fillers end in `DoAddMonEx`:

```c
DoAddMonEx(mon, species, level, nature, item, move1..4,
           hpEV, atkEV, defEV, speEV, spAtkEV, spDefEV,   // note the order: Spe before SpA/SpD
           hpType, shiny);
```

1. **Personality.**
   - Not shiny: `personality = nature`. `CreateMon` derives nature as `personality % 25`, so this gives the right nature directly. Side effects: the low byte is 0–24, so every species with a gender ratio comes out **female** (`genderRatio > (p & 0xFF)` for every ratio except male-only), and the ability slot (`p & 1`, stored at creation) follows the nature's parity.
   - Shiny: start at `nature`, step by 25 (keeps `% 25`), until `(p >> 16) ^ (p & 0xFFFF) == (otId >> 16) ^ (otId & 0xFFFF)` (shiny value 0). About 32K iterations each; this is what took ~20 s for the whole PC before baking.
2. `CreateMon(mon, species, level, 31, TRUE, personality, OT_ID_PLAYER_ID, 0)`: all IVs 31.
3. **Hidden Power rigging** if `hpType != HP_TYPE_NONE`: `GetTypeBitsForHPType` gives the smallest 6-bit pattern for the type; each IV becomes `31` if its bit is set, else `30`. Bit 1 is set in both 30 and 31, so power is always the maximum 70.
4. Item, four moves, `PP_BONUSES = 0xFF` (3 PP Ups on every move), `MonRestorePP`, the six EVs, `CalculateMonStats`.

Wrappers: `AddPresetMon` (party, non-shiny), `AddBoxMon` (box, non-shiny), `AddBoxMonShiny`, `AddBoxMonHP` (shiny + HP type). Box Pokémon are built in one static `struct Pokemon sBoxMonBuf` and copied with `SetBoxMonAt`, because agbcc mishandled a large stack local across ~48 calls.

**Hidden Power without rigging.** All-31 IVs give Hidden Power **Dark, 70** (type bits `0b111111` → `15 * 63 / 63 = 15` → Dark). The style teams that run Hidden Power (Jolteon, Dugtrio, Electrode) therefore have HP Dark.

## Baking (v1.38)

Building 225 Pokémon with shiny searches at new game was slow, so the result is precomputed.

### The generated header

`src/data/preset_boxes.h` (do not edit by hand):

| Symbol | Type | Contents |
|---|---|---|
| `BAKED_OT_ID` | `#define` | The OT ID the dump was made with (`0x8AAE56E6` at v1.46) |
| `BAKED_BOX_COUNT` | `#define` | 14 |
| `sBakedBoxNames` | `u8[14][BOX_NAME_LENGTH + 1]` | Box names in the game's charset |
| `sBakedBoxSlots` | `u8[][2]` | `{box, slot}` for each baked Pokémon |
| `sBakedBoxMons` | `u32[][20]` | Raw 80-byte `struct BoxPokemon`, **still encrypted** |

### Loading

```c
static void LoadBakedBoxes(void)
{
    u32 otId = /* player's trainer ID from gSaveBlock2Ptr->playerTrainerId */;
    for (i = 0; i < BAKED_BOX_COUNT; i++)
        SetPresetBoxName(i, sBakedBoxNames[i]);
    for (i = 0; i < ARRAY_COUNT(sBakedBoxMons); i++)
    {
        struct BoxPokemon *mon = GetBoxedMonPtr(sBakedBoxSlots[i][0], sBakedBoxSlots[i][1]);
        CpuCopy32(sBakedBoxMons[i], mon, sizeof(struct BoxPokemon));
        personality = mon->personality;
        if (IsShinyOtIdPersonality(BAKED_OT_ID, personality))
            personality = GetShinyPersonalityForOtId(personality, otId);
        SetBoxMonPersonalityAndOtId(mon, personality, otId);
        SetBoxMonData(mon, MON_DATA_OT_NAME, gSaveBlock2Ptr->playerName);
        SetBoxMonData(mon, MON_DATA_OT_GENDER, &gSaveBlock2Ptr->playerGender);
    }
}
```

### `GetShinyPersonalityForOtId`

Finds a personality that's shiny for the new OT and keeps nature, gender and ability:

```c
key = (otId >> 16) ^ (otId & 0xFFFF);
nature = oldPersonality % 25;
for (lo = oldPersonality & 0xFF; lo < 0x10000; lo += 0x100)   // keep the low byte (gender, bit 0)
{
    personality = ((key ^ lo) << 16) | lo;                     // shiny value exactly 0
    if (personality % 25 == nature)
        return personality;
}
// fallback: let the gender byte change, keep bit 0
```

The high half is computed, not searched, so at most 256 candidates are tried (one in 25 matches on average).

### `SetBoxMonPersonalityAndOtId` (`src/pokemon.c`)

`SetBoxMonData` can't change personality or OT ID: both key the XOR encryption, and the personality also selects the order of the four 12-byte substructs (`personality % 24` → one of 24 permutations). The new helper:

1. `DecryptBoxMon(boxMon)`
2. copies the four substructs out in the order given by the **old** personality,
3. writes the new personality and OT ID,
4. writes the substructs back in the order given by the **new** personality,
5. recomputes the checksum,
6. `EncryptBoxMon(boxMon)`.

The [Pokémon editor](Technical-Reference#pokémon-editor) uses the same helper for nature, gender and shininess changes.

## Regenerating the baked data

Required whenever the fillers, `struct BoxPokemon` or the substruct layout change.

1. Set `#define PRESET_BOXES_BAKED FALSE` in `preset_parties.c` and build.
2. Start a new game and stop right after `GivePresetPartyAndFillBoxes` returns (for example, wait for the field to regain control after the style menu).
3. Dump:
   - `*gPokemonStoragePtr`: at least `4 + 14×30×80 + 14×9` = 33,730 bytes (current box byte + padding, 14 boxes of `BoxPokemon`, then box names). `struct PokemonStorage` is `u8 currentBox` (padded to 4 bytes), then `boxes[TOTAL_BOXES_COUNT][IN_BOX_COUNT]`, then `boxNames`. Emerald has exactly 14 boxes and the hack fills all of them, so the script's name offset `4 + 14×30×80` is right; a base with a different box count needs it adjusted.
   - The first 16 bytes of `*gSaveBlock2Ptr` (OT ID is read from offset `0x0A`).
4. `python3 tools/preset_boxes/bake.py storage.bin saveblock2.bin > src/data/preset_boxes.h`
5. Set `PRESET_BOXES_BAKED TRUE` again and rebuild.

Empty slots (personality and OT ID both 0) are skipped, so `sBakedBoxSlots` only lists filled slots.

With a headless emulator, steps 2–3 are a `dump` of the storage pointer's target after the style menu; see [Building from Source](Building-from-Source#testing).

## Adding or changing a team

1. Edit the filler (e.g. `FillOffense`) or add a new one with the same `(level, boxId, slotBase)` signature using the `MON(...)` macro, which routes to `AddPresetMon` (party) or `AddBoxMon` (box).
2. For a new archetype: add an `ARCHETYPE_*` ID, a box name, an entry in `sFillers` and `sBoxNames` (if it gets a box), an entry in `sMenuToArchetype`, and a line in `MultichoiceList_ArchetypeSelect` (`src/data/script_menu.h`).
3. Re-bake (above).
4. Update [Teams and PC Boxes](Teams-and-PC-Boxes).
