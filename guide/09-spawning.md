# 9. Spawning objects and NPCs

There are two paths, and mixing them up cost us weeks.

## Path 1: any object, directly [V, live]

Props, ropes, crates, smoke, FX and naval objects all go through one generic path:

```
template (an Entity in a loaded data file, or a live entity to clone)
  Instantiate        0x527BA0   thiscall(src, Entity** out)
                                duplicates every component; marks the copy +0x50 |= 4|8|0x800000
                                (bit 2 = runtime instance, swept when the world unloads)
  SetPosition        0x431490   thiscall(ent, __m128* pos)
  World::AddEntity   0x70E860   thiscall(world, ent)   -> queued add (0x5A8A80), applied by the world pump
  World::RemoveEntity 0x70E880
```

Byte signatures that matched exactly once in the SP exe (use them to find the functions in another
build):

| Function | Pattern |
|---|---|
| Instantiate | `55 8B EC 56 6A 01 6A 00 8B F1 E8 ? ? ? ? 8B 06` |
| SetPosition | `55 8B EC 56 8B F1 8B 4E ? 85 C9 74 ? E8 ? ? ? ? 0F 28 05` |
| AddEntity | `55 8B EC 8B 45 ? 6A 00 68 FF FF 00 00` |
| QueueAdd | `55 8B EC 8B 45 ? B9 FF FF 00 00 66 3B C1` |
| GetComponent | `55 8B EC 56 8B F1 8B 4D ? 8D 45 ? 50 51 8B CE E8 ? ? ? ? 0F B7 56` |

Our live test passed 8 of 8 spawns, six of them clones of placed objects. Cloning a placed entity
copies its components, so a cloned rope keeps its rope and navigation parts. What differs per type is
only *who holds the template* and *who removes it*. The engine itself calls Instantiate from 42 sites:
FX pools, `SpawnObjectParams`, inventory spawns, the smoke bomb …

**Placed objects stream in through the NPC pipeline**, not through a world-root add. If you are
looking for "how does the city put its crates in", look at path 2.

## Path 2: the spawner pipeline (NPCs, guards, crew, crowds, AI ships) [V]

Every AI body enters the world through **one request pipeline**:

```
requester                      spec (what to build)                client (who builds)
GameplayCoordinator            SpawningSpecification               a SpawningClient
CrowdHerder                      vtable 0x01E4A278, size 0x60        (8 kinds)
SpawnerComponent / Spawner       +0x24 client key                    vt[22] build job
NotorietyLogic                   +0x28 position params               vt[34] enqueue spawn
VehicleManager                   +0x2C params array                  vt[35] enqueue unspawn
     │
     └─ sub_569560(spec, owner, ctx, 0, 0) = create request + owner + SpawningRequest::Spawn (0x79B8D0)
              build job (client vt[22], 0x5C5770) when the params are ready
              EntityBuilder::BuildEntityWithSelector 0x005FAC00   (template + row selector)
              owner->vt[3](request, entity) ; client adds it to the world queue
```

One submit (`0x79B8D0`), one unspawn (`0x79B920`), one build (`0x5FAC00`). The **player** (and a co-op
puppet built like the player) is the exception: it is built straight from the player's cached
EntityBuilder and never enters the request pipeline.

What we learned along the way:

- The crowd system **reuses bodies** (CrowdAcquisition): "despawn" often means "returned to a pool".
- The engine already builds an NPC spec from scratch in one place, so a mod can too.
- A spec counts as "armed" through its container link at `+0x1C`.

## Ticking: components are not ticked by their entity [V]

An added entity gets no per-frame call from the entity itself. The AI frame graph object
(`dword_2AC11B4`, vtable `0x01E5C92C`) holds 14 job nodes whose function slots run navigation
steering (`sub_6221D0`), pathing (`sub_61F230`) and the AI world managers. Those slots are a
**data-only tick seam**: a mod can hang its own job there instead of hooking a function.

## People and guards on edited maps

From the map creator (chapter 10):

- People only appear on **walking ground**. A soldier placed on top of a placed floor or rock fell
  through until we added walkable floors, and only collision layer 1 counts as walking ground (the
  byte after the `CollisionFilterInfo` hash `0x43EF99C2`).
- **Keep the crowd duty regions** (`CrowdDutyRegion` records) when you copy guards into a new map, or
  nobody spawns.
- Animals need some distance from the landing point (15 m worked; some spots still failed, cause unknown).
