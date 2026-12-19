# 8. Animation, actions and movement

## How moves reach a character

A character plays **actions**. Actions come from **action blocks**, grouped in an **ActionKit**.
Edward's kit is `Human_ActionKit`, id **`0x8099a`**. Clips are addressed by **aliases** (crc32 ids) that
the blocks map to real animations.

- **Push a block into a live kit**: `sub_4914D0` `thiscall(kit, HC** block)`, with
  `kit = ActionComponent + 92` [live]. The kit list is refcounted (count at `+0x16`). This is what
  Freedom Cry's `DynamicActionBlockPusher` component (vtable `0x1E4A1B0`) does when Adewale gets
  his moves; we used it to give Edward the blunderbuss set (88 → 92 blocks) and a drinking scene.
- Script-side route: `DynamicActionBlockLoaderOperator` (vtable `0x26C5CD0`).
- **Load the data first.** A block that lives in a mission datafile (e.g. a cinematic in
  `DataPC_WhiteRoom`) must be loaded before you push it; the loader is `0xA2A6C0`, and calling it from
  the tick during world load hung the game (chapter 5).
- **Play an action**: `0x6625D0`. Our combat mod hooks this function, so any other hook on it must
  accept a prologue that is already patched.
- **Remap aliases** to change which clip a move plays: our weapons mod remapped the kill aliases of
  the machete to the tomahawk assassination set and the blowpipe aim/shoot/sheath aliases to the bow
  ones.

## Upper-body actions (drink while walking) [live]

A full-body action stops Edward. To make the rum drink play on the upper body only, copy the layer
fields from an action that already plays upper-body (the smoke bomb, `0x875FB862`):

```
action+0x0C, +0x10   = smoke-bomb action's layer pointer and 1
action+0x2C         |= 0x40
play with 0x6625D0 (no activity start/stop, no move-cancel)
```

The clip length float at `anim+0xC` **cuts** the clip; it does not speed it up.

## Something in the hand [live]

The bottle in Edward's hand is a spawned prop attached to a bone. The working order (the game's own,
from `sub_19064C0`):

```
Instantiate          0x527BA0(template)
attach to the bone   0x6352C0             queued on the global operation queue dword_2AC17A0
switch off one component: get it with 0x5281A0, then 0x738AB0(0) and byte +0x155 = 0
remove later         0x70E880 (RemoveEntity)
```

**Do not add it to the world first**: an added prop attaches frozen in place. A resident generic
template (`TPL_Props_Bottle`) rendered white; a textured bottle only works if its datafile is loaded.

Weapon slots use **tag bones**: slot attach points are bones named `A_<Weapon>_Tag`, hashed
(`A_Machete_Tag 0x2B9D1535`, `A_Bow_Tag 0x95C93005`, `A_Pistol_R_Tag 0x2919567D`, `P_Sword_Tag 0xB62122F9`,
`A_Knife_L_Tag 0x133DA4D7`, `A_Blowpipe_Tag 0xAE2A0BAA`). A slot whose bone the skeleton lacks is
"equipped" but draws nothing, or draws at the root.

## Movement: drive the character, don't move it

Setting an NPC's matrix every frame makes it slide; collision and animation fight you. The engine has
an input seam that takes intentions instead:

- `IHumanGround` (vtable `0x026E7DC0`): slot 0 **SetDirection** `0x01CB91B0` (HumanGroundData `+0x20`),
  slot 1 **SetSpeedRatio** `0x01D51690` (`+0x98`). The ground state machine reads the speed ratio and
  leaves idle for the move state when it is above 0 [V].
- The multiplayer build (from an Xbox 360 MP symbol file) replicates ground movement as **a steering
  target plus a speed**, extrapolated on the remote copy, and sends in-air position and yaw directly.
  That is the model to copy for any puppet.
- AI contexts: `AIActor::EnterContext(id)` `0x0052DFF0`, `ExitCurrentContext` `0x0052C330`,
  `GetCurrentContextID` `0x0052C2E0`; `Human::GetContextByID` `0x016F19E0`. Context 19 is Dead.

## Ropes

Swinging uses `SwingRopeComponent`, whose start/end are settable. A copy of the Jackdaw's swing rope
placed in a city could be grabbed and swung [live] (grab state 41) when Edward was within **0.6 m of
the rope's bottom and facing its row 1**. Write the rope's start (`+0xF0`) **before** adding the entity,
or the engine fixes the length first. No swing rope is placed in city data, so our mod loads the
Jackdaw datafile itself and copies rope `_01` from it.

## The older engine, for comparison

`research/movement` in our main repository is a full static write-up of **Assassin's Creed (2008)**
movement on the same Scimitar lineage: locomotion contexts (Ground, InAir, Ledge, Climb, Walling,
Beam, Pole, Ladder, Rope), animation-driven state machines with root motion, baked "guidance" edges
for climbable geometry, jumps that pick a landing target first and warp the clip onto it. Black
Flag's `Human` keeps the same shape: one active locomotion context and always-on layers.
