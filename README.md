# Assassin's Creed modding kit: Black Flag, Rogue and the AnvilNext engine

Notes, tools and source for modding the Assassin's Creed games on the AnvilNext ("Scimitar")
engine, with **Black Flag** (PC, `AC4BFSP.exe` 1.08) as the main target.

What this work produced, so you know the notes are tested against real results:

- a **map creator** that adds props, people, animals, ships, quests and travel boats to existing
  places, shapes terrain and caves, and builds **whole new island maps**, shipped as data only;
- **co-op**: two players in the single-player game, host-authoritative NPC, combat and ship sync;
- the **Freedom Cry blunderbuss** ported into Black Flag with its moves, sound and selector slot;
- **healing** through rum (bottle in hand, drink while walking), campfires, taverns and the helm;
- a **rope-dart swing** that anchors where you aim, in cities too;
- an **outfit editor** with new shop slots, a **combat** mod, a **graphics** mod and a live
  **hot-swap** panel;
- earlier: two released **Rogue** mods (One-Handed Sword, Hidden Dagger) and a Rogue forge pipeline.

No game files are in this repository. Every tool reads *your own* copy of the game.

## Start here: [the Black Flag modding guide](guide/README.md)

| | |
|---|---|
| [1. Setup and a safe lab](guide/01-setup-and-safe-lab.md) | [9. Spawning objects and NPCs](guide/09-spawning.md) |
| [2. Method: how not to fool yourself](guide/02-method-and-evidence.md) | [10. Maps and world editing](guide/10-maps-and-world.md) |
| [3. The engine model](guide/03-engine-model.md) | [11. Outfits](guide/11-outfits.md) |
| [4. Forges and game data](guide/04-forge-and-data.md) | [12. Graphics](guide/12-graphics.md) |
| [5. Native plugins](guide/05-native-plugins.md) | [13. Co-op lessons](guide/13-coop.md) |
| [6. Health, damage and combat](guide/06-health-damage-combat.md) | [14. Testing and automation](guide/14-testing-and-automation.md) |
| [7. Weapons, items and DLC content](guide/07-weapons-items-dlc.md) | [15. Sharing and releasing](guide/15-sharing-and-releasing.md) |
| [8. Animation, actions and movement](guide/08-animation-and-actions.md) | [Address book](guide/address-book.md) · [Glossary](guide/glossary.md) |

If you read one chapter, read **chapter 2**. Three "impossible" verdicts in our co-op project were
false because a tool answered a narrower question than the one asked. The rules there stop that.

## What else is in this repository

| Path | What it is |
|---|---|
| `guide/` | the Black Flag modding guide (above) |
| `knowledge/` | short field notes: AC-family tooling survey, Rogue internals, BF player transform, the first co-op ghost |
| `docs/rogue/`, `docs/rogue-coop/` | Rogue mod journal, combat/stealth research, Rogue co-op notes |
| `docs/blackflag-coop/` | journal of the first Black Flag co-op prototype (ghost avatar, anim pipeline, crash analyses) |
| `docs/PROJECTS-ARCHIVE.md` | one-screen descriptions of the Rogue mods, the co-op prototype and the plugin framework |
| `tools/rogue/` | Rogue forge (v27) reader and in-place patcher, `.data` container reader (LZO), live memory scripts |
| `tools/blackflag/` | ~250 live-RE scripts from the co-op prototype, incl. a WOW64 PowerShell debugger and hardware write-watchpoints |
| `tools/ghidra/` | Ghidra scripts used across both games |
| `tools/coop/` | the first co-op protocol and an interpolation rig |
| `plugin/` | a modified AC.PatchFix: MSVC fixes, x86 core port, Rogue and Black Flag targets |
| `mods/` | the two released Rogue mods |

The newer Black Flag tools (map creator, outfit studio, healing, rope, weapons, combat, graphics,
blunderbuss) are being prepared for their own public repository. Co-op lives at
[Davidoff-byte/AC4Coop](https://github.com/Davidoff-byte/AC4Coop).

## Ten facts that save the most time

1. Retail forges are version 27, LZO1X blocks, **Adler-32 with initial value 0**. A correct writer
   reproduces retail **byte-for-byte**; test that before trusting any edit. ([ch. 4](guide/04-forge-and-data.md))
2. Class, property and bone ids are **`crc32(name)`**; the big community dictionary is multi-game, so
   the exe's own class-info name wins. ([ch. 3](guide/03-engine-model.md))
3. Ship data mods as **Community Patches mod forges**; share edit lists, never built forges.
   ([ch. 4](guide/04-forge-and-data.md), [ch. 15](guide/15-sharing-and-releasing.md))
4. Any object spawns with **Instantiate → SetPosition → AddEntity**; NPCs go through one spawner
   pipeline. ([ch. 9](guide/09-spawning.md))
5. A copied map prop needs new ids, its cell reference, its prefetch companions, its collision flag
   cleared and an index set to −1, or it is invisible or not solid. ([ch. 10](guide/10-maps-and-world.md))
6. Engine calls from your own thread **hang**; queue them to the game-thread tick and chain the tick
   hook. ([ch. 5](guide/05-native-plugins.md))
7. Melee tuning is data: `FightSettings` has 334 properties. ([ch. 6](guide/06-health-damage-combat.md))
8. DLC content is switched on by **addon objects**; activate them in the world, not at boot.
   ([ch. 7](guide/07-weapons-items-dlc.md))
9. The land sun is the **deferred** light at `$Globals+2096`, not `g_SunColor`. ([ch. 12](guide/12-graphics.md))
10. A covered or minimised game window loses its 1 ms timer, and so do its child processes.
    ([ch. 13](guide/13-coop.md))

## Gotchas from the Rogue and prototype days

1. **ASI loaders recurse sub-folders**: backup `.asi` files inside the game folder load too.
2. **A scanner wildcard is one `?` per byte**; `??` silently matches nothing.
3. **Guard every pointer read from a hook** with `VirtualQuery`.
4. **An unkillable game process can wedge a relaunch** until reboot.
5. **Wrong-thread engine calls deadlock**, they don't crash.
6. **The game pauses when it loses focus**: scans during alt-tab see a frozen world.
7. **D3D overlays crash games at random**: rule out ReShade/recorders first.
8. **A field diff can lie**: MSVC folds identical vtables. Sample twice; probe with write-and-revert.
9. **Some nodes are exactly 0x100 bytes**: past the end is the neighbour.
10. **Type names can be reflection-only**, with no code xrefs.

## Running the tools

- Python 3.11+ (mostly standard library). PowerShell 5.1 with `-ExecutionPolicy Bypass -File`.
- Ghidra 12.1.4 + JDK 21 headless; raise `GHIDRA_HEADLESS_MAXMEM` (big x86 exes ran out at 8 GB; we used 20 GB).
- `tools/rogue/atktool` needs AnvilToolkit 1.3.6's DLLs beside the exe.

## Ground rules

- No game files here, ever. Everything reads your own installs.
- Single-player and offline only, on copies we own. No anti-cheat or DRM was involved or worked around.
- The notes exist so people can mod their own copies.

## Credits

- **AC4BF Community Patches**, **AnvilToolkit**, the original AC4Coop skeleton — Kamzik123.
- **AC.PatchFix** — playday3008 (MIT). `plugin/` is a modified working copy.
- **BF-RW** (`bf_assets` forge reader) — rdev-rna.
- **AC4Tweaker** and the AnvilNext community for format knowledge and the hash dictionary.
- **Ultimate ASI Loader** — ThirteenAG. **QuickBMS** — Luigi Auriemma (the `.bms` scripts are ours).
- **SafetyHook**, **Hooking.Patterns**, **Dear ImGui**, **three.js**.
- **Ghidra**, **IDA**, **gamedb** for analysis; field notes made with the `universal-modder` agent toolkit.

*Network endpoints in the journals are placeholders (`[Radmin IP]`).*

Assassin's Creed is a trademark of Ubisoft. This is an unofficial fan project, not affiliated with or
endorsed by Ubisoft.
