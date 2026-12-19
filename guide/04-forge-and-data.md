# 4. Forges and game data

Almost all of Black Flag's content is **data** in `.forge` archives. Many mods that look like they
need code are data edits. Before hooking anything, check whether the behaviour is a field in a data
file.

## The forge container (version 27) [V on all 25 retail PC forges]

64-bit little-endian throughout.

**File header**

| Offset | Type | Value |
|---|---|---|
| `0x00` | `char[9]` | `"scimitar\0"` |
| `0x09` | u32 | `27` (version) |
| `0x0D` | u64 | `0x41A`, data header offset |

**Data header at `0x41A`** (44 bytes): `+0x00` entry count, `+0x1C` max entries per set = **5000**,
`+0x20` file-set count, `+0x24` first file-set offset (`1094`).

**File sets** (48 bytes, singly linked): `+0x00` entries (≤ 5000), `+0x08` index table offset,
`+0x10` next set (−1 = end), `+0x20`/`+0x28` info table start/end. Table space is **always reserved
for 5000 slots**; trailing zero slots are normal and must be preserved on write.

**Index record** (20 bytes): `i64` offset, `u64` file_id, `i32` size on disk.
**Info record** (192 bytes), matched to the index **by position**: `+0x10` root type hash, `+0x2C`
**name** (`char[128]`), and links/timestamps. Entry 0 is always `GlobalMetaFile` (file_id 16, 280 bytes).

Data blobs follow the tables, packed back-to-back, **not aligned and not in index order**. Every
forge is padded to a **32 KiB** multiple.

## A datafile

Each entry is a **datafile**: a prefetch block, then two compressed containers (a header table and a
data stream) that end **exactly** at the recorded size.

```
u32 prefetch_len ; u8 prefetch[prefetch_len]      (filter table + u16 count + 4-byte entries)
Container header_table
Container data_stream
```

**Container** (`CompressedFileData`): magic `u64 0x1004FA9957FBAA33`, `i16 1`, `u8 0`,
`u16 0x8000` ×2, `u16 block_count`, `{u16 raw; u16 packed}[n]`, then per block `u32 checksum` + bytes.

- Checksum = **Adler-32 of the stored bytes with initial value 0** (`zlib.adler32(block, 0)`), not the
  zlib default of 1.
- Compression: if `packed == raw` the block is stored; else **LZO1X**. AC4 does **not** use LZO2A
  (that was AC2) and does not use zstd (later games).

**Header table**: `u16 count`, then `{u64 file_id; u32 size; u16 flags}`. Retail has **no trailing
metadata block**; AnvilToolkit repacks add one. Readers must accept both.

**Data stream**: records of `u32 class_hash, i32 body_size, u32 name_len, name (no NUL), prefix byte,
body`. The body starts with the 13-byte prologue `u8 1, u64 file_id, u32 class_hash`. The **first
record is the root resource**; the others are embedded objects it owns.

### Serialisation primitives

- **ObjectPtr**: tag `0`/`4` = object follows, `3` = null, `2` + u64 = back-reference.
- **Reference** (10 bytes): `01`, mode byte, `u64` id. Null = `03` + nine zeros.
- **LString**: `u32 len` + chars.

### Proof that the model is right

Our writer repacks a forge **byte-identical** to retail (SHA-256 equal on five forges, including the
1.5 GB `DataPC_extra_chr.forge`), and an edit changes exactly the entries it should. Of 723,947
container blocks, all checksum clean; of 75,093 datafiles, all end exactly at their size. If your
writer cannot reproduce retail bytes with no edits, do not trust its edits.

## Shipping data mods: Community Patches ModPackages

The clean way to ship a data mod is a **mod forge** loaded by Community Patches' `ModPackages`:
`Mods\<Name>\DataPC_<Name>.forge`. It overrides datafiles by id, so the retail archives stay untouched.

Rules we learned the hard way:

- A mod forge's `GlobalMetaFile` can register a **brand-new content package** (we copied the shape from
  a retail `dlc_N` GlobalMetaFile: `u32 0x15, 6, 8, u64 package id`). That is how new quest items,
  new outfit slots and own maps were added without code [live].
- **Carry the prefetch companions.** An overridden cell datafile without the files listed in its
  prefetch loaded **solid but invisible** [live].
- Keep companion lists **ascending by id** [live].
- **Never replace a shared single-object file** (one used by many maps): other maps went grey even
  when we wrote the same bytes back [live].
- The `Game Bootstrap Settings` datafile (`file_id 0x800` in `DataPC`) holds the economy, inventory
  items, shop pages and progression. Overriding it is powerful but **all-or-nothing**: two mods that
  both override it cannot coexist.
- Built mod forges **contain Ubisoft data**. Share the recipe (chapter 15), not the forge.

## Where things are

| Data | Where |
|---|---|
| Open world | `DataPC_CaribbeanSea.forge`: 6,531 `GridCellDataBlock`s, the `World`, terrain meshes, ocean |
| Cities | `DataPC_Havana`, `Kingston`, `Nassau` … each has its own world and grid |
| Economy, items, shop, progression | `DataPC` → `Game Bootstrap Settings` (`0x800`) |
| Freedom Cry | `dlc_10` (`DataPC_10_dlc.forge`, *CodeNoir*) |
| Edward's moves | `Human_ActionKit` (`0x8099a`) |
| Cinematics / missions | `DataPC_WhiteRoom` and per-mission data blocks |

## Data-only checks before you write code

The machete is a good example: model, weapon template, inventory item `SW_Machete` and its action
blocks all **ship in the base game**, and the weapon add-on table is already referenced by all 33
Edward outfits [V]. What is missing is the wiring, not the content. Scan the forges for the names
first; our scanner listed every resource of the 16 single-player forges (969k rows) in one pass.
