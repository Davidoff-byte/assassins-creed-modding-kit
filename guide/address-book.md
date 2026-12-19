# Address book

`AC4BFSP.exe` 1.08 (45,056,040 bytes), image base `0x400000`. Every row comes from a chapter of this
guide; the chapter has the context and the evidence tag. Check prologue bytes before hooking any of
them.

## World, entities, reflection

| Address | What | Ch. |
|---|---|---|
| `0x54D4D0` | GetWorld (`*(0x2AC1630 + 0x50)`) | 3 |
| `0x70E810` | player entity from the world | 3 |
| `0x1E4CE90` | Entity vtable | 3 |
| `0x27F3F90` | null handle (`*(void**)`) | 3 |
| `0x5200C0` | GetComponentByType | 3 |
| `0x27A2710` | World class-info | 3 |
| `0x2AC17A0` | global operation queue (`dword_`) | 3, 8 |

## Spawning

| Address | What | Ch. |
|---|---|---|
| `0x527BA0` | Instantiate | 9 |
| `0x431490` | SetPosition | 9 |
| `0x70E860` / `0x70E880` | World AddEntity / RemoveEntity | 9 |
| `0x5A8A80` | queued add | 9 |
| `0x569560` | spec submit helper | 9 |
| `0x79B8D0` / `0x79B920` | SpawningRequest spawn / unspawn | 9 |
| `0x5C5770` | client build job | 9 |
| `0x5FAC00` | EntityBuilder::BuildEntityWithSelector | 9 |
| `0x01E4A278` | SpawningSpecification vtable | 9 |
| `0x2AC11B4` | AI frame graph object (`dword_`) | 9 |

## Health, combat, inventory

| Address | What | Ch. |
|---|---|---|
| `0x6F5F70` | AI of an entity (cdecl) | 6 |
| `0x0269BBF8` | CSrvPlayerHealth vtable | 6 |
| `0x115ACC0` | player SetLife (vtable slot `0x269BC38`) | 6 |
| `0x19FB4C0` | NPC SetLife | 6 |
| `0x173E7C0` / `0x173E190` | damage compute / reaction | 6 |
| `0x4DE6D48` | FightSettings root: `*(*(u32*)0x4DE6D48 + 0x834)` | 6 |
| `0x15D1080` / `0x15D1150` | next attack / next decision delay | 6 |
| `0x26D87A0` | ActionPlayerDrink vtable (slot 22 `0x15C5170`) | 6 |
| `0x19DB9B0` / `0x19DB5C0` / `0x17F11E0` | inventory count / remove / add | 6 |
| `0x11FE840` | take the helm | 6 |
| `0x13FAB80` | tool consume | 7 |
| `0x1310BF0` / `0x14AA130` | tool enum name / tool → category | 7 |
| `0x016A1000` | select weapon | 7 |
| `0x0169A430` | weapon slot getter (Human `+0x10C`) | 7 |
| `0x1310D00` | WeaponType → name | 7 |

## Actions, animation, DLC

| Address | What | Ch. |
|---|---|---|
| `0x4914D0` | push an action block into a kit | 8 |
| `0x6625D0` | play an action | 8 |
| `0xA2A6C0` | load a datafile (not during world load) | 5, 8 |
| `0x6352C0` | attach to a bone (queued) | 8 |
| `0x01CB91B0` / `0x01D51690` | IHumanGround SetDirection / SetSpeedRatio | 8 |
| `0x0052DFF0` / `0x0052C330` / `0x0052C2E0` | AI context enter / exit / current id | 8 |
| `0x016F19E0` | Human::GetContextByID | 8 |
| `0x4E1CC54` | active Freedom Cry addon global | 7 |
| `0x16DEE60` | weapon shot | 7 |
| `0x16E9B14` | weapon slot attach matrix push (hook site) | 7 |

## Frame, camera, input, world state

| Address | What | Ch. |
|---|---|---|
| `0x016FAACD` | shared game-thread tick hook site (chained) | 5 |
| `0x16FAA43` | Community Patches HumanUpdate call patch | 5 |
| `0x1E3A618` | CreateDXGIFactory1 import slot | 5 |
| `0x40C1E0` / `0x46FDF0` | render camera / frame function | 5 |
| `0x2ABE530` / `0x2ABE540` | camera position / orientation | 5 |
| `0x630600` | raycast (layer 11 = static) | 5 |
| `0x133FD70` / `0x1345150` | hide / show HUD (`*0x4DE3788`) | 5 |
| `0x27485B8` | game hour (float) | 5 |
| `0x6C3370` | weather preset | 5 |
| `0x1EBD978` | final composite shader (bound in play) | 12 |
