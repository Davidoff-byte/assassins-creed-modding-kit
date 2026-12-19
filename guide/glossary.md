# Glossary

| Word | Meaning |
|---|---|
| **AnvilNext / Scimitar** | the engine; its code and file magic still say `scimitar` |
| **forge** | a `.forge` archive (version 27 in Black Flag) holding many datafiles |
| **datafile** | one forge entry: a root resource plus the objects it embeds, compressed in LZO1X blocks |
| **GlobalMetaFile** | entry 0 of every forge (file_id 16); a mod forge's copy can register a new content package |
| **prefetch / companions** | the list of other datafiles a datafile needs loaded with it |
| **Entity** | anything in the world; has a world matrix and a sorted component array |
| **component** | a reflected object attached to an entity (Visual, WeaponComponent, RigidBodyComponent …) |
| **class-info** | the engine's per-class reflection record: name, crc32 id, size, property descriptors |
| **crc32 id** | class, property, bone and many event ids are `crc32(name)` |
| **HandleContainer** | the engine's ref-counted handle; `+0x0C` holds the 64-bit ObjectID |
| **EntityBuilder / BuildTable / Row / Column** | load-time scenery and character composition from a template plus tables |
| **GridCellDataBlock** | the list of resources a world grid cell owns |
| **ActionKit / action block / alias** | sets of moves; blocks group actions; aliases are crc32 names for clips |
| **service** | an AI component of a character (health is a service) |
| **SpawningSpecification / client / request** | the NPC spawn pipeline (chapter 9) |
| **DLC addon** | an object that switches DLC content on (`CodeNoirDLCAddon` = Freedom Cry) |
| **CodeNoir, CN** | internal name of Freedom Cry |
| **Community Patches (CP)** | Kamzik123's loader and module set; `ModPackages` loads mod forges from `Mods\` |
| **ASI** | a plugin DLL loaded by an ASI loader |
| **oracle** | the signal that decides PASS or FAIL without opinion |
| **[V] / [live] / [U]** | verified in the binary or data / seen in game / unverified |
| **METHOD / COVERED / NAMES** | the three lines every negative claim must carry |
