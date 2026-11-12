# Damage Calculator Internals

*Level 3: for ROM hackers. Player guide: [Battle Tools](Battle-Tools#the-damage-calculator). Concepts: [How It Works](How-It-Works#the-damage-calculator).*

Source: [`src/battle_info_damage.c`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/src/battle_info_damage.c), [`include/battle_info_damage.h`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/include/battle_info_damage.h), [`src/battle_damage_preview.c`](https://github.com/andrewjose/pokeemerald-frontier-start/blob/frontier-start/src/battle_damage_preview.c).

## Design constraints

1. **Same numbers as the real attack.** Use the game's own `CalculateBaseDamage` (which applies stats, stages, abilities like Huge Power/Thick Fat, items, weather, screens, Mud/Water Sport, Flash Fire boosts) rather than reimplementing it.
2. **No side effects.** The battle must proceed exactly as if the screen had never opened. That rules out running the battle scripts and rules out calling `Random()` (every call advances the RNG and changes later rolls).
3. **Report ranges**, not samples.

## API

```c
enum {
    DMG_CALC_HIT,     // min/max (and critMin/critMax if hasCrit)
    DMG_CALC_STATUS,  // no damage
    DMG_CALC_IMMUNE,  // type or ability immunity
    DMG_CALC_FAILS,   // would fail here (no Stockpile, Damp, Dream Eater on an awake target, ...)
    DMG_CALC_VARIES,  // depends on damage taken this turn (Counter, Mirror Coat, Bide)
    DMG_CALC_OHKO,    // OHKO move that can work (accuracy permitting)
};

struct DamageCalcMon {
    struct BattlePokemon mon;
    u8 battler;            // for side/field lookups (a placeholder on that side when not in battle)
    bool8 active;          // in battle now; otherwise treated as just switched in
    struct Pokemon *party; // the side's party (Beat Up)
};

struct DamageCalcResult {
    u8 kind, effectiveness;   // MOVE_RESULT_SUPER_EFFECTIVE / _NOT_VERY_EFFECTIVE
    bool8 hasCrit, cantKO;    // cantKO: False Swipe
    u8 minHits, maxHits;      // multi-hit; 1 otherwise
    s32 min, max, critMin, critMax;  // totals over all hits
};

void DamageCalc_InitMon(struct DamageCalcMon *, struct Pokemon *party, u8 partyIndex, u8 side, u8 activeBattler);
void DamageCalc_Move(const struct DamageCalcMon *atk, const struct DamageCalcMon *def, u16 move, struct DamageCalcResult *);
u16  DamageCalc_GetActiveWeather(void);  // gBattleWeather, or 0 under Cloud Nine / Air Lock
```

### `DamageCalc_InitMon`

- `activeBattler < MAX_BATTLERS_COUNT`: copies `gBattleMons[activeBattler]` (current stats, stages, types after Color Change, status2, ability after Trace/Skill Swap…), `active = TRUE`.
- Otherwise builds a `BattlePokemon` **as a switch-in would**: party stats, species types and ability (`GetAbilityBySpecies(species, abilityNum)`), neutral stages, party status. `battler` is set to the left position on that side so `gSideStatuses` lookups (Reflect, Light Screen) work. `active = FALSE`.

## `DamageCalc_Move`

```c
SaveGlobals(&saved, attacker->battler);
gCurrentMove = move; gBattlerAttacker = attacker->battler; gBattlerTarget = defender->battler;
if (!attacker->active)
    gBattleResources->flags->flags[attacker->battler] &= ~RESOURCE_FLAG_FLASH_FIRE; // a switch-in has no boost
CalcMoveInternal(attacker, defender, move, result);
RestoreGlobals(&saved, attacker->battler);
```

### Saved globals

| Global | Why |
|---|---|
| `gCurrentMove`, `gBattlerAttacker`, `gBattlerTarget` | Read by ability and item checks inside `CalculateBaseDamage` |
| `gBattleMovePower` | Written by power overrides |
| `gCritMultiplier` | Set per call (1 or 2) |
| `gLastUsedAbility` | Written by `AbilityBattleEffects` lookups |
| `gBattleResources->flags->flags[attacker]` | Flash Fire bit, cleared for switch-ins |

Anything else `CalculateBaseDamage` touches must be added here if you port to a base where it touches more (see [Porting and Extending](Porting-and-Extending)).

## `CalcMoveInternal` pipeline

Mirrors the order of a real attack: attack canceler → script-level adjustments → `Cmd_damagecalc` → `Cmd_typecalc` → `Cmd_adjustnormaldamage`.

### 1. Moves outside the formula

| Effect | Result |
|---|---|
| `EFFECT_COUNTER`, `EFFECT_MIRROR_COAT`, `EFFECT_BIDE` | `VARIES` |
| `power == 0` | `STATUS` |

### 2. Script-level power and type changes

| Effect | Rule (copied from the script command) |
|---|---|
| `EFFECT_HIDDEN_POWER` | Power `40 * powerBits / 63 + 30` (bit 1 of each IV); type `15 * typeBits / 63 + 1`, skipping `TYPE_MYSTERY`; passed as `typeOverride | F_DYNAMIC_TYPE_SET | F_DYNAMIC_TYPE_IGNORE_PHYSICALITY` |
| `EFFECT_RETURN` / `EFFECT_FRUSTRATION` | `10 * friendship / 25`, `10 * (255 - friendship) / 25` |
| `EFFECT_FLAIL` | `GetScaledHPFraction(hp, maxHP, 48)` through a copy of `sFlailHpScaleToPowerTable` |
| `EFFECT_ERUPTION` | `hp * power / maxHP`, min 1 (Eruption, Water Spout) |
| `EFFECT_LOW_KICK` | Target weight (`GetPokedexHeightWeight`) through a copy of `sWeightToDamageTable`; 120 above the table |
| `EFFECT_MAGNITUDE` | Range 10–150 (`power`/`powerMax`); ×2 against a target underground (Dig) |
| `EFFECT_PRESENT` | Range 40–120 (heal outcome ignored) |
| `EFFECT_ROLLOUT` | Power for the *next* hit from `rolloutTimer`, ×2 per stage, ×2 after Defense Curl |
| `EFFECT_FURY_CUTTER` | Next hit from `furyCutterCounter` (max 5 doublings) |
| `EFFECT_WEATHER_BALL` | ×2 and type from active weather (respects Cloud Nine / Air Lock) |
| `EFFECT_FACADE` | ×2 when burned, poisoned or paralyzed |
| `EFFECT_SMELLINGSALT` | ×2 against paralysis (not through a Substitute) |
| `EFFECT_GUST`, `EFFECT_TWISTER` | ×2 against a target in the air (Fly, Bounce) |
| `EFFECT_EARTHQUAKE` | ×2 against a target underground |
| `EFFECT_FLINCH_MINIMIZE_HIT` (Stomp) | ×2 after Minimize |
| `EFFECT_EXPLOSION` | `FAILS` if Damp is on the field |
| `EFFECT_DREAM_EATER` | `FAILS` if the target is awake or behind a Substitute |
| `EFFECT_SNORE` | `FAILS` unless the user is asleep |
| `EFFECT_SPIT_UP` | `FAILS` with no Stockpile |
| `EFFECT_FALSE_SWIPE` | `cantKO = TRUE` |
| Surf, Whirlpool (by move ID) | ×2 against a target underwater (Dive) |

### 3. Ability immunities (attack canceler)

Volt Absorb vs. Electric, Water Absorb vs. Water, Flash Fire vs. Fire (unless frozen), Soundproof vs. Snore/Uproar/Hyper Voice → `IMMUNE`.

### 4. Set-damage moves

`fixedDamage` is set for Night Shade/Seismic Toss (`EFFECT_LEVEL_DAMAGE` = level), Dragon Rage (40), SonicBoom (20), Super Fang (½ current HP, min 1), Endeavor (`def.hp - atk.hp`, `FAILS` if not positive), Psywave (50%–150% of level), OHKO moves. Then `ApplyTypeCalc(1, …)` only decides whether it connects (Ghost vs. Seismic Toss → `IMMUNE`). OHKO moves → `FAILS` against Sturdy or a higher-level target, else `OHKO`.

### 5. Special multi-step moves

- **Beat Up:** one typeless hit per healthy party member (`IsHealthyForBeatUp`), each `baseAttack * power * (level*2/5 + 2) / baseDefense / 50 + 2`, with its own 85% low end. `minHits = maxHits = count`.
- **Future Sight / Doom Desire:** base damage now, no type calc (typeless on impact in Gen 3), roll range.
- **Spit Up:** base damage × `stockpileCounter`, type calc, no roll, no crit.

### 6. Normal hits

For each hit power (one, or 10/20/30 for Triple Kick):

```c
normal = ApplyTypeCalc(BaseDamage(atk, def, move, power, typeOverride, dmgMultiplier, 1), ...);
crit   = ApplyTypeCalc(BaseDamage(atk, def, move, power, typeOverride, dmgMultiplier, 2), ...);
lo     += ApplyRoll(normal, 85);   critLo += ApplyRoll(crit, 85);
hi     += normal (or the powerMax version for Magnitude/Present);  critHi += crit;
```

- `BaseDamage` sets `gCritMultiplier`, calls `CalculateBaseDamage(&atkCopy, &defCopy, move, gSideStatuses[defSide], power, typeOverride, atkBattler, defBattler)` on **local copies** of the `BattlePokemon`s, then applies crit × `dmgMultiplier`, Charge (×2 Electric) and Helping Hand (×1.5) for active attackers, as `Cmd_damagecalc` does.
- `ApplyTypeCalc` is a local copy of `Cmd_typecalc` working on a local damage value: STAB ×1.5, Levitate vs. Ground, the type chart with Foresight handling (`TYPE_FORESIGHT` sentinel), and Wonder Guard. `ModulateByType` mirrors `ModulateDmgByType` including the min-1 rule and effectiveness flag cancellation.
- `ApplyRoll(damage, 85)` = `damage * 85 / 100`, min 1: the bottom of `Cmd_adjustnormaldamage`'s 85–100 roll. The top is the unrolled value.
- **Crits:** `canCrit` is false against Battle Armor / Shell Armor or when the attacker has `STATUS3_CANT_SCORE_A_CRIT`. `hasCrit` is cleared for multi-hit moves.
- **Multi-hit totals:** `EFFECT_MULTI_HIT` 2–5 hits (`lo × 2`, `hi × 5`), `EFFECT_DOUBLE_HIT` and `EFFECT_TWINEEDLE` 2, Triple Kick 3 (already summed per kick).
- `effectiveness` comes from the first hit's flags. Any `MOVE_RESULT_NO_EFFECT` → `IMMUNE`.

### Not modelled

- Accuracy, evasion and Bright Powder (damage is shown assuming a hit).
- Effects that depend on turn order this turn: Pursuit on a switching target, Revenge-style doubling, Focus Punch failing.
- Substitute absorbing the hit (the numbers are for the Pokémon behind it).
- The damage view applies to the four moves on the current Pokémon; Struggle isn't listed.

## HP-bar preview (`battle_damage_preview.c`)

### API

```c
void DamagePreview_Update(u8 attacker, u16 move, u8 onlyTarget); // every frame in the move/target menus
void DamagePreview_Hide(void);   // restore tiles; every exit path
void DamagePreview_Reset(void);  // forget state, no VRAM writes (new menu)
```

`onlyTarget = MAX_BATTLERS_COUNT` previews every valid target (move menu); a battler ID previews only that one (target menu, `gMultiUsePlayerCursor`).

### Target selection (`CanPreviewOn`)

Skip the attacker itself, absent or fainted battlers, healthboxes not in use, and battlers whose bar is replaced by HP numbers (`hpNumbersNoBars`, doubles START toggle). On the attacker's side, only moves with `MOVE_TARGET_FOES_AND_ALLY` (Earthquake, Surf…). On the other side, everything except `MOVE_TARGET_USER`, `MOVE_TARGET_DEPENDS` and `MOVE_TARGET_OPPONENTS_FIELD`. Disabled entirely by `optionsDamagePreviewOff` or a 0-power move.

### Per bar (`SetUpBar`)

1. `DamageCalc_Move`. Only `HIT` (min/max) and `OHKO` (min = max = current HP) draw anything. False Swipe clamps to `hp - 1`.
2. Clamp `hi` to current HP, `lo` to `[0, hi]`.
3. Healthbar sprite: `gSprites[gHealthboxSpriteIds[target]].hMain_HealthBarSpriteId`. Copy its tiles (`BAR_BYTES`, 6 tiles = 48 px) to `bar->saved`; count currently filled pixels.
4. `afterMin = HpToPixels(hp - lo)`, `afterMax = HpToPixels(hp - hi)`.

### Drawing (`DrawBar`)

On a 60-frame cycle, frames 0–39 show the forecast and 40–59 the original:

```
x in [afterMax, afterMin)  → COLOR_ROLL_TOP / _BOTTOM    (pale: depends on the roll)
x in [afterMin, now)       → COLOR_EMPTY_TOP / _BOTTOM   (empty: lost on any roll)
```

Only pixel rows 3 and 4 of the bar tiles (`BAR_ROW_TOP`, `BAR_ROW_BOTTOM`) are painted, on a word-aligned copy, then `CpuCopy32`'d to the sprite's VRAM. The battle's own healthbar state is never touched, which is why `Hide` only has to copy `saved` back.

| No preview (status move) | Thunderbolt | Dragon Claw (OHKO) |
|---|---|---|
| ![](images/preview_none_zoom.png) | ![](images/preview_thunderbolt_zoom.png) | ![](images/preview_ohko_zoom.png) |
