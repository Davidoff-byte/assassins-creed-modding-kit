# 11. Outfits

## Where an outfit lives

Each outfit is an **EntityBuilder datafile** that embeds its own materials and textures. Overriding
that one datafile in a mod forge changes the outfit.

- Clothing materials (`CHR_Unique`) have **no tint parameter**. A recolour rewrites the BC1 diffuse
  texture.
- Hair textures are masks; hair colour is the material's `Hair Color` parameter.

## What works [live]

- Recolour, material parameters, shine.
- Removing pieces (a belt, a cloth layer).
- Adding pieces that need **no new skeleton** (a necklace).
- **New outfit slots in the shop**: wrap the builder in a Community Patches `ModPackage` plus an
  `OutfitDLCAddon`, the same shape as a retail DLC outfit (we copied Aveline's DLC package). The mod
  forge's `GlobalMetaFile` carries `u32 0x15, 6, 8, u64 package id`, copied from a retail `dlc_N`
  GlobalMetaFile. Shop data lives in `Game Bootstrap Settings`: the progression mapping (item →
  builder), the shop page, `InventoryItemSettings` (price `u32` at body `+21`) and the UI item. A
  new slot clones a base item (price 0 → 100) and its UI item; the menu shows the base outfit's name.

## What crashes

Adding a piece that brings a **new add-on skeleton** (a Templar body onto Edward's default outfit)
crashed in the bone composer, in every variant we tried: prefetch rebuilt, skeleton kept on its retail
id, duplicate bone names renamed, skeleton column copied from the retail slot. Our exporter now
refuses such adds. The next step would be a live probe of the composed bone count, not more blind
runs.

## Hot-swapping live

A panel that swaps outfits, weapons, tools, ship parts and whole characters at runtime is in the
main repository (`hotswap/`). It was the fastest way to see what a data change would look like before
building a forge.
