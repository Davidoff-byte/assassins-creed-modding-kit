# 3. The engine model

Black Flag runs on AnvilNext, whose code still calls itself **Scimitar**. Everything is an
**entity** with **components**, held by a **world**, described by **reflected classes** whose ids are
`crc32(name)`.

## World and entities [V]

```
GetWorld        0x54D4D0           == *(0x2AC1630 + 0x50)
World class     crc 0xFBB63E47     class-info 0x27A2710
World+0x7C      entity container
World+0x80      HandleContainer*[] (entity list)     World+0x84 count     World+0x88 capacity|flags
Player entity   0x70E810(world)
```

A **HandleContainer** is the engine's reference-counted handle: `+0x00` object pointer, `+0x04`/`+0x08`
ref counts, `+0x0C` **u64 ObjectID**. The null handle is `*(void**)0x27F3F90`. Identity across
save/load and across machines is this ObjectID.

Entity test: `*(u32*)obj == 0x1E4CE90` (the Entity vtable).

### Entity layout (PC) [V]

| Offset | Meaning |
|---|---|
| `+0x04` | flags |
| `+0x08` | hierarchy (parent link) |
| `+0x10..+0x4F` | **world matrix**, 4×4 row-major, translation at `+0x40/+0x44/+0x48` (Z up) |
| `+0x50` | flags: `1` SkipGroupMatrixUpdate, `8` IsVisible, `0x40` IsStatic, bit 2 = runtime instance |
| `+0x54` | flags2; entity category = `(+0x54 >> 14) & 0x1F` |
| `+0x5C` | owning world |
| `+0x60` | component array; `+0x64` u16 capacity (mask `0x3FFF`); **`+0x66` u16 count** |
| `+0xA8` | callback id used by the world add |
| `+0xE8` | AI |

The PS3 build reads the component count at `+0x64`. **Do not port PS3 offsets.**

### Components

`GetComponentByType 0x5200C0(entity, class_info)` binary-searches the component array, which is
sorted by class-id range (`class_info+0x2C/+0x2E`). Components get **no per-frame call from their
entity**: ticking happens through job graphs (chapter 9).

### Units and axes

Metres, **Z up**, right-handed. Ships' bows point along +Y. Entity matrices on disk and in memory
are row-major (DirectX convention); row 3 is the position.

## Reflection: class-info and descriptors [V]

Every reflected class has a class-info record:

| Offset | Meaning |
|---|---|
| `+0x0C` | name (`char*`) |
| `+0x14` | class crc32 |
| `+0x18` | instance size |
| `+0x54` | u16 descriptor count; descriptors are 0x20 bytes each |

Descriptor: `+0x04` property-name crc, **type = `(+0x0C >> 16) & 0x3F`**, **offset = `+0x10 >> 18`**,
bit index for bit-fields = `(+0x10 >> 5) & 31`.

**Getting the class name of any live object:** its vtable slot 5 is either `A1 imm32 C3`
(record = `*imm`) or `B8 imm32 C3` (record = `imm`); the name pointer is at record `+0x0C`.
Example: `GamePlaySettings` vtable `0x026956A8` → slot 5 `0x10A9D80` → `0x028BD5C4` → `0x028C1378`
→ `+0x0C` = "GamePlaySettings".

The descriptors exist, but the engine has **no generic property getter/setter**. Walk the descriptor
table yourself to read or write a component by property name. This is how we decoded `FightSettings`
(334 properties) and the weapon component without a single hard-coded offset.

## Hashes and names

Class ids, property ids, bone names, material parameters and many events are
**`crc32(name)`** (zlib/standard CRC-32: polynomial `0xEDB88320`, init and final xor `0xFFFFFFFF`).
Check: `crc32("NavigationManager") = 0x09B9C3F3`, `crc32("CSrvNPCHealth") = 1475276487`, the literal in
`sub_1371140`.

Two dictionaries exist and they are **not interchangeable**:

| Dictionary | Size | Format | Caveat |
|---|---|---|---|
| AC4Tweaker `Hashes.hl` | 22,947,626 B, **820,037** names | **uncompressed**: `u32 count`, then `{u32 crc32, u16 len, char name[len]}` | **multi-game**: contains names from other Anvil titles. A hit is not evidence about AC4. About 78 real collisions (e.g. `0xE503E276`). |
| AnvilToolkit embedded `hashes.hl` | 276,086 names | one property byte + raw **LZMA2** stream (`dict_size 1<<28`) | each name stored three times in different cases |

```python
import lzma  # AnvilToolkit's embedded hashes.hl, NOT the AC4Tweaker file
names = lzma.LZMADecompressor(format=lzma.FORMAT_RAW,
    filters=[{"id": lzma.FILTER_LZMA2, "dict_size": 1 << 28}]
).decompress(open("hashes.hl", "rb").read()[1:]).split(b"\0")
```

When a dictionary and the exe's own class-info name disagree, **the class-info name wins**.

## Object ids

Game objects in data files have 64-bit ids. When you mint new ones (map objects, outfit slots,
items), pick a range retail never uses and keep the **upper 32 bits below 64**: ids above that
broke our own maps. We used `0x0000_AC4D_xxxx_xxxx` (maps) and `0x0000_AC40_xxxx_xxxx` (outfits).

## Threads and queues

The engine is multi-threaded and very sensitive to *where* you call it from:

- World adds and removes are **queued** (`QueueAdd 0x5A8A80` → applied by the world pump), and
  attaches go through a global operation queue at `dword_2AC17A0`.
- Creating or deserialising engine objects from your own thread **deadlocks** (it hangs in job-context
  initialisation while the game keeps drawing). Run engine calls on the game thread (chapter 5).
- Raycasts must run on the camera/render thread in our experience: casting from the game-thread tick
  gave nothing until we moved them.
