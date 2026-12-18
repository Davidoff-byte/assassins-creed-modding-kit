# The Black Flag modding guide

Everything we learned modding **Assassin's Creed IV Black Flag** (PC, Steam, `AC4BFSP.exe` 1.08),
written for the next modder. It comes out of several months of work: a co-op mod, a map creator
that builds new islands, healing, a rope-dart swing, the Freedom Cry blunderbuss ported into the
main game, an outfit editor, a graphics mod and a combat mod.

Every engine address here is for the **single-player** executable, image base `0x400000`, no ASLR.
Tags: **[V]** read in the binary or in game data, **[live]** seen working in a running game,
**[U]** unverified lead. If a line has no tag, it is advice, not a fact about the engine.

## Read in this order

| # | Chapter | You need it when |
|---|---|---|
| 1 | [Setup and a safe lab](01-setup-and-safe-lab.md) | before anything: tools, test copies, saves, launching |
| 2 | [Method: how not to fool yourself](02-method-and-evidence.md) | before you write a single "impossible" |
| 3 | [The engine model](03-engine-model.md) | world, entities, components, class-info, hashes |
| 4 | [Forges and game data](04-forge-and-data.md) | reading or writing `.forge` files, data-only mods |
| 5 | [Native plugins](05-native-plugins.md) | writing an `.asi`: hooks, game thread, overlay, input, camera |
| 6 | [Health, damage and combat](06-health-damage-combat.md) | healing, difficulty, combat tuning |
| 7 | [Weapons, items and DLC content](07-weapons-items-dlc.md) | new weapons, inventory, Freedom Cry content |
| 8 | [Animation and actions](08-animation-and-actions.md) | playing moves, action blocks, upper-body anims |
| 9 | [Spawning objects and NPCs](09-spawning.md) | putting anything new into the world at runtime |
| 10 | [Maps and world editing](10-maps-and-world.md) | moving/adding props, people, ships, terrain, own maps |
| 11 | [Outfits](11-outfits.md) | recolours, new outfit slots |
| 12 | [Graphics](12-graphics.md) | lighting, tonemap, shaders |
| 13 | [Co-op: lessons from two players in a single-player game](13-coop.md) | networking, puppets, sync |
| 14 | [Testing and automation](14-testing-and-automation.md) | proving a mod works without guessing |
| 15 | [Sharing and releasing](15-sharing-and-releasing.md) | what you may publish, and how |
| — | [Address book](address-book.md) | one table of the verified addresses used above |
| — | [Glossary](glossary.md) | engine words: forge, datafile, BuildTable, HandleContainer … |

## Where the code is

- This repository: the earlier Rogue mods and tools, the first Black Flag co-op prototype, the
  plugin framework (`plugin/`), forge/memory tools (`tools/`), and the archive of journals (`docs/`).
- The newer Black Flag work (map creator, outfit studio, healing, rope dart, weapons, combat,
  graphics, blunderbuss) lives in its own repository, which will be published separately.
- Co-op: [Davidoff-byte/AC4Coop](https://github.com/Davidoff-byte/AC4Coop) (branch `rewrite/v2`).

## Ground rules

- **Single-player, offline, your own copy.** Nothing here touches anti-cheat, DRM or online play.
- **Never redistribute game files.** Share code, notes, and *edit lists* that rebuild a mod from the
  player's own install. Chapter 15 explains how.
- **Back up your saves** before any test. Chapter 1 shows the folder.
