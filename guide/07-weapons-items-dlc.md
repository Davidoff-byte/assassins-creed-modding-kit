# 7. Weapons, items and DLC content

## WeaponType [V]

From the debug name function `sub_1310D00`:

| # | Type | # | Type |
|---|---|---|---|
| 0 | Unarmed | 17 | Arrow |
| 1 | Medium | 18 | Blowpipe |
| 2 | Machete(DLC) | 19–21 | Blowpipe Normal / Sleep / Berserk dart |
| 3 | Heavy (axes) | 22 | Rock |
| 4 | Long | 23 | Gun |
| 5 | Musket | 24 | AppleOfEden |
| 6 | Blunt | 25 | RopeDart |
| 7/8 | Dual Wield | 26 | LeftHolsterPistol |
| 9 | Machete | 27 | Explosive |
| 11 | (Double) Hidden Blade | 28 | LeftHandKnife |
| 12 | Medium Blunt | 29 | SnitchDrum |
| 13 | Crossbow | 30/31 | Left/Right UpHolsterPistol |
| 14 | RightHolsterPistol | **33** | **ShotGun** (the Freedom Cry blunderbuss) |
| 15 | Bow | 34 | MaxType |
| 16 | Throwing dagger | | |

There is no tomahawk or axe value; axes are Heavy (3).

## The weapon component and its item [V]

`WeaponComponent` (serialised after hash `0x1C1EEAC3`): `u32 WeaponType`, `u32 WeaponDesc`,
WeaponStats `{Speed, Damage, MaxCombo, EnableParry, MoraleHit}` (5 bytes), **ItemSettings handle
(u64)**, sound sets, and `RangedWeaponProperties` for ranged weapons.

`InventoryItemSettings`: flags, price, ItemName / ItemDescription UIString ids,
**Categorization `{2 = weapon, sub = WeaponType}`**, Rank. The shop page, the item → builder mapping
and the progression inventory live in `Game Bootstrap Settings` (chapter 4).

## What already ships

| Weapon | What exists | Verdict |
|---|---|---|
| **Machete** | Aveline's machete entity (WeaponType 9), item `SW_Machete` (price 2475), 4 fight action blocks, and the weapon add-on table that **all 33 Edward outfits already reference**. Freedom Cry adds four more machetes (type 2). | Content complete; only wiring missing |
| **Tomahawk** | an AC3 mesh and a menu prop (type 2), 27 assassination clips, HUD icons | a machete re-skin |
| **Bow** | ~470 clips in Edward's own action kit, an arrow entity (type 17), HUD icons. **No in-hand bow mesh** anywhere (SP, DLC, MP names searched) | a blowpipe-engine weapon wearing bow visuals |

## Porting the Freedom Cry blunderbuss

This took the most RE of any single item and is a good model for porting DLC content.

1. **Find it under its internal name.** In data the blunderbuss is `Shotgun`:
   `DLC_CN_CHR_W_P_Shotgun_{Basic,WMD,LongLethalShot,LargeShot}` in `DataPC_10_dlc.forge`.
2. **DLC content is gated by addon objects.** The blunderbuss's effects need the Freedom Cry addon
   object (`CodeNoirDLCAddon`, vtable `0x026F96A0`) set in the global at `0x4E1CC54`.
   - Activate it **in the world**. Adding it to the boot addon list hangs the game thread at the title.
3. **Give the moves.** The shotgun action blocks live in Adewale's datafile. Freedom Cry pushes them
   with a `DynamicActionBlockPusher` component into the player's `ActionKit` (`0x8099a`) through
   `sub_4914D0(kit, HC** block)`. Doing the same push gave aim, fire, upright reload and the native
   reload-cancel (kit went from 88 to 92 blocks) [live]. Push the hit-reaction block too, or guards
   do not react.
4. **Let the game fire.** We first called the shot function (`sub_16DEE60`) ourselves; once the
   blocks were in, the game did aim, fire and reload itself and our own call caused double shots.
   Native beats imitation.
5. **Holster bone.** Weapon slots attach to *tag bones*: slot 36 wants `A_Shotgun_Tag` (`0xCD3BF5DF`
   = `crc32("A_Shotgun_Tag")`), which **Edward's skeleton does not have**. We attach to the blowpipe
   back bone (`0xAE2A0BAA`) with our own matrix (hook at `0x16E9B14`), solved from **measured world
   matrices**, not from thumbnails (the first two poses ended up on his chest and then inside him).
6. **Selector icon.** The wheel item (`UIWheelItemTool`, vtable `0x026C7778`: value `+0x48`, icon name
   `+0x10`) had no icon: Freedom Cry's icon name has no linkage in Black Flag's HUD library. We
   point it at an existing linkage (`IconWeapons_Musket`) and reselect the slot once after load.
7. **Sound.** The DLC copy of the weapon's sound set had every id at 0. Fill it from a donor; the
   FC blast was not missing but ~16 dB too quiet in BF.
8. **Ammo.** The game's own reload already takes shells on most shots; settle to exactly one per
   shot instead of adding a second decrement.

Then we moved as much as possible **into data** (a Community Patches mod forge that switches the
content on), so the release needs the fewest hooks.

## Inventory and categories

Items are counted by **category number**, not by item id (chapter 6 has the count/add/remove calls).
Rope darts are category 32, rum 44.

Tools have their own id enum (`0x1310BF0`: 4 RopeDart, 5 Smoke, 7 Throwing Knife, 16–18 darts), mapped
to a category by `0x14AA130` (4 → 32, 5 → 5, 7 → 8, 16–18 → 34–36) [V]. Every tool use goes through
one consume function, **`0x13FAB80`** `thiscall(this, tool, bool deselectWhenEmpty, count)` `retn 0Ch`
(vtable slot `0x02953C3C`), which removes `count` of the tool's category (and, for knives, the item in
the economic-settings slot `+0x84`). Our infinite knives and rope darts hook that one function and
return 0 for the chosen tools without removing anything.

Selecting a weapon the game's way: `0x016A1000` `thiscall(Human*, WeaponType, bool)` maps the type to
the selected-weapon enum and runs the same statechart methods the pickup handler uses [V]. Weapon
slots are on the Human interface at `+0x10C` (getter `0x0169A430`, index = WeaponType).
