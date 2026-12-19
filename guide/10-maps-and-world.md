# 10. Maps and world editing

Our map creator places props, people, animals, ships, quest items and travel boats, shapes terrain,
digs caves, and builds whole new island maps from an empty sea, all shipped as a **data-only mod
forge** (chapter 4). These are the rules it runs on. Every one was learned from a failed run.

## How a map is stored

- A world is split into a **grid of cells**. Each cell has a `GridCellDataBlock` listing the
  resources it owns (references), not geometry or heights. `DataPC_CaribbeanSea` alone has 6,531.
- Cell number = `row * W + col`, with the origin in the **middle** of the grid. City worlds use
  W = 32 with 32 m cells; the Caribbean sea uses 128 with 128 m cells.
- An entity's placement is its **GlobalMatrix** (16 × f32, row-major) in its Entity record.
- Much scenery is **generated at load** by `EntityBuilder` / `BuildTable` / `Row` / `Column`
  records: the builder spawns its template at the builder's matrix and **ignores the template's own
  matrix**; "Proxy" visuals are dropped; exact duplicates are dropped. Editing the template's
  position does nothing. Find out whether an object is authored or built before editing it.
- **Collision is forge data**, not a Havok runtime blob: `MeshShape` (`0xB22B3E61`) holds vertices
  and triangle indices directly.

## Moving and adding objects: the copy rule

To **add** a prop, copy an existing one:

1. a new `Entity` record with **new ids for itself and for every embedded component**;
2. one reference to it in the cell's `GridCellDataBlock`, inserted **before the trailing GI
   references**, and both counts +1;
3. the mod forge carries the cell's **prefetch companions** (else: solid but invisible);
4. clear the copied prop's **merged-collision flag** (else: visible but not solid);
5. set the `i32` **16 bytes before the entity's BoundingVolume hash** (entity `+0x6C`) to **−1** on
   every copied or moved prop (else: solid but invisible). The original value is an index that
   belongs to the retail spot;
6. keep companion lists **sorted by id**.

With those six rules, 49 of 49 test spots were both visible and solid in game [live].

## Own maps from an empty world

- We build new maps on top of a small existing world (Cozumel's slot, `AI_Integration`), flooding its
  ground to −8 m for a blank sea. **One own map at a time**: the map screen and world list live in
  one shared settings datafile.
- **Never replace a shared single-object file**: other maps went grey even with identical bytes.
- **Leave crowd files and carried multi-object files under the game's id**, or the game crashes when
  leaving the map.
- Keep the upper 32 bits of new ids below 64.
- **Travel boats** placed in the editor connect maps; the menu text for an own map is data in a
  `LocalizationPackage`, which we read and write. The game can only show its own fixed words for new
  quest names.
- **Map screen**: re-send the bootstrap settings datafile (`0x800`) with our own table and world info.
  A `MapContextDLCAddon` in a mod hung the main game's map screen.
- Size: following references from World entries pulled in story data blocks (1.49 GB mod forge). Not
  following them gave 797 MB.

## Terrain

- Black Flag islands are `<island>_Terrain_LOD0_Chunk_NNNN_MeshShape` collision plus `TerrainChunkMesh`
  LOD1/LOD2 entries, in **32 m LOD0 tiles**.
- Growing the canvas: copy the nearest LOD0 tile into each missing spot (entity into the top cell, a
  mesh-file companion, ids in a fresh range, parent link `+0x6F` zeroed). New tiles drew **grey**
  until the terrain material (class `0x85C817C3`, kept in the LOD1/LOD2 mesh files, not LOD0) was copied
  into the new mesh file and its mask listed in that file's prefetch.
- **Never renumber the embedded ids inside a material**: that broke a count.
- Collision MOPP has a hard triangle limit: its terminal is `51 u16`, so **65,535 triangles** per shape.
  Drop deep squares when a shape would overflow.
- Shaping the ground (raise/lower/flatten/smooth/noise, flood, caves) is a rewrite of those meshes at
  save time; a cave is ground lifted over a tunnel and cut away at its mouths.
- Still unsolved at the time of writing: a pale rectangle of old shallow-water data over new land;
  ocean topology masks (`OceanTopology 0xCC8E6FD5`) must match a moved coastline.

## People, guards and animals

- People only stand on walking ground (collision layer 1); see chapter 9.
- Keep `CrowdDutyRegion` records when copying guards, or nobody spawns.
- Some soldiers and guard posts from the sea map never spawned on own maps; city soldiers did.

## Ships

- A ship needs a **BuildTag from the world record's list**; Rank02 tags never launched. The editor
  swaps the tag.
- On own maps ships needed: the crowd triangle "everywhere", an own naval-mesh chart, the Jackdaw's
  docking point moved, out-of-bounds walls removed (but the POI record kept).
- Ships vanished as soon as Edward walked a few metres. Cause, measured live on the crowd manager
  (vtable `0x2729308`): our copied crowd-settings record made the cell's crowd **cost** exceed its
  budget (radius 20 m → 1,257), so the manager freed every runtime. Fix: the copied
  `CROWD_SETTINGS` float at byte 34 (runtime `+32`, value 1.0) set to **0.0**. Ships then stayed
  [live].
- Ships written into one particular long-range cell hung the load; the editor writes all ships into a
  long-range cell that worked.

## Quests from data

A new quest item, a pickup and a money reward worked **without code**: a brand-new content package
registered by the mod forge's own `GlobalMetaFile`, an `InventoryItemSettings` for the item, and goals
(go / collect / kill / wait / reward). Saved and reloaded correctly.

## An editor inside the game

We first built an offline web app (reads every map, drag objects, build). The in-game editor is a
plugin: fly camera (chapter 5), cursor = a ray on the static layer, a ghost of the chosen object
follows the cursor, place = Instantiate + SetPosition + AddEntity on the game thread. **Saving** writes
the edit list and rebuilds the mod forge with the offline tool; the next start loads it. Only
data reaches players: the editor plugin is for authors.

Performance check from the editor: 300 added props cost about 4 % (27.3 vs 28.1 fps) and 11 MB.

## Prove the writer before trusting it

Our forge writer repacks retail forges **byte-identical** with no edits, and an edit changes only the
entries it touches. That byte-identity test is the reason every rule above could be found by
changing one thing at a time.
