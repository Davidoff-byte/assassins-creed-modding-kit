# 6. Health, damage and combat

Combat in Black Flag is **mostly data**: the exe holds the layouts, the forges hold the numbers. Look
for a field before writing a hook.

## Health [V]

Health lives in an AI **service** of the character:

```
player entity   0x70E810(GetWorld())
AI              0x6F5F70(entity)                  cdecl
services        AI+0x70 array, AI+0x76 u16 count
player health   the service whose vtable is 0x0269BBF8 (CSrvPlayerHealth)
```

`CSrvHealth` fields: **LifePoints s16 `+0x5C`**, MaxLifePoints s16 `+0x5E`, IncapacitatedLimit `+0x60`,
bits at `+0x62` (GodMode, IsPoisoned, IsKO, IsIncapacitated). Getters `0x1BFF520` / `0x1BFF530`.

| Function | Address | Notes |
|---|---|---|
| Player SetLife | **`0x115ACC0`** (vtable `0x269BBF8 + 0x40`) | `thiscall(health, int newLife)`, `retn 4`. Clamps to max, writes `+0x5C`, posts low-health/death events. Flag `+0xD4 & 8` forces max. |
| NPC SetLife | `0x19FB4C0` (vtable `0x2712F60 + 0x40`) | negative = dead, fires the death event |
| Damage compute | `0x173E7C0` | damage = event `+0x0C`, or a table lookup `sub_199A160(attackType, target, attacker, flags)` |
| Damage reaction | `0x173E190` | handles `DamageEvent` and `ExplosionDamageEvent` |

`CSrvPlayerHealth` regen tuning: `+0x68` HealthRegenDelay, `+0x6C` Frequency, `+0x70` Amount,
`+0x78` CriticalHealthThreshold, `+0x84` ImmunityTime.

**DamageEvent**: `+0x08` AttackType, **`+0x0C` DamageLife**, `+0x10` AttackWeapon, `+0x18` HitLocation,
`+0x1C` bits: NonLethal `0x1`, Spectacular `0x2`, Drowning `0x4`, FriendlyFire `0x8`, DangerEvent
`0x10`, IsRanged `0x20`.

### How our combat and healing mods share health

- The combat mod swaps the player-health vtable slot (`0x269BC38`) and **drops every partial
  increase** while "no natural regen" is on: the game's own regeneration is gone.
- The healing mod then calls `0x115ACC0` **directly**, so its heals pass while regen stays blocked.
  Two mods, one rule, no conflict.

## Melee tuning: FightSettings [V]

`FightSettings` (class-info `0x2937268`, size `0x808`, **334 properties**) holds nearly every melee and
ranged number. Live pointer:

```
FS = *(*(u32*)0x4DE6D48 + 0x834)
```

Examples (offsets from the reflection, confirmed by readers in the exe): `+0x208` LowHealthPacingRatio,
`+0x3FC` DamageMultiplierByTargetArchtype, `+0x498` total fighters in the player's inner+outer ring,
`+0x49C` max fighters in the player's inner ring, `+0x4A0` max in NPC inner rings.

Per NPC: **`FightDataItem`** (62 properties): FighterType, DecisionTree, FightRank, Courage, Rank,
PreferredWeapon, ArmorType, CanDodge, CanPerformGrab, IsBerserk, InitialMorale, ImmuneToMoraleBreak …

**FightManager** (a world component): `+0x10` active pacing, current attack/decision delays, `+0x15C`
MoraleEnabled, `+0x304` kill-streak object. Next-attack delay `0x15D1080`, next-decision delay
`0x15D1150`.

> From Rogue (same engine generation): the counter window turned out to be **a data wall, not a code
> lever**. FightSettings live writes, an event-driven fight-action state machine and action-map
> dispatch decide it. Read `docs/rogue/COMBAT_STEALTH_RESEARCH.md` before you spend days on it.

## Healing: tavern, rum, campfire, ship's wheel

What we found building the healing mod:

- **Tavern drink** is an action, `ActionPlayerDrink` (vtable `0x26D87A0`, class id `0x9B966862`).
  Slot 22 (`0x15C5170`) sends the drunk statechart event (or the sober one, which the mission reset
  also sends). It appears in `Economy_Tavern_GameplayInteract_Domino` in 11 tavern cells. Swapping
  that slot gives a heal on each tavern drink.
- **Rum is already an item**: `ACGA_Resource_Rum` is inventory **category 44** (sugar 45, cloth 43,
  metal 42, wood 41, rope darts 32). Inventory is counted by category:
  - count `0x19DB9B0` `thiscall(&ai, category, int* out)`; the game's own telemetry reads cargo rum
    exactly so;
  - remove `0x19DB5C0` `thiscall(&ai, count, category, 0, 0, 1)`;
  - add `0x17F11E0` `cdecl(item slot, owner cell, n, 1, 0, 1)`.
- **Campfires and rum barrels** are props: scan the world list for entities within a few metres
  whose Visual mesh id is a campfire/barrel mesh (Visual vtable `0x01E7F568`, mesh handle `+0x0C`).
  World props may reference a `LODSelector` instead of a mesh; match both.
- **Ship's wheel**: the take-helm function `0x11FE840` is a good place for "refill at the ship".
- **A brand-new item type needs data**, not code: an `InventoryItemSettings` (class `0xC69075AB`)
  listed in `EconomicSystemSettings`. Reusing an existing category is far simpler.

The drink animation with a bottle in hand is in chapter 8.
