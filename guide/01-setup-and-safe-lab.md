# 1. Setup and a safe lab

## The target

| Item | Value |
|---|---|
| Game | Assassin's Creed IV Black Flag, PC, Steam, patch 1.08 |
| Single-player exe | `AC4BFSP.exe`, 45,056,040 bytes, 32-bit, image base `0x400000`, no ASLR |
| Multiplayer exe | `AC4BFMP.exe`, 28.9 MB, same engine family, ships in the same folder |
| Memory | Both exes are already **large-address-aware** (PE characteristics `0x0123`) [V]: the game gets the full 4 GB a 32-bit process can have. There is nothing to patch. |
| Freedom Cry | ships inside Black Flag as `dlc_10` (codename *CodeNoir*, "CN") [V] |

Every address in this guide is for that exe. If your file size differs, your addresses differ.

## Tools we actually used

| Tool | For |
|---|---|
| **IDA Pro** (9.x) with an MCP bridge, or **Ghidra** 12 headless | static RE. IDA was the oracle; Ghidra scripts are in `tools/ghidra/`. |
| **AnvilToolkit** (Kamzik123) | unpack/repack forges, schemas, a 276k-name hash list |
| **AC4Tweaker** bundle | an 820,037-entry crc32 → name dictionary (multi-game, see chapter 3) |
| **AC4BF Community Patches** (Kamzik123) | loader + modules, and `ModPackages`: the way to ship a data-only mod forge |
| **Ultimate ASI Loader** (ThirteenAG) | loads `.asi` plugins if you don't use Community Patches |
| **FFDec** (JPEXS) | the game's UI is Scaleform/Flash: read and patch `.swf` menus |
| **Dear ImGui** | in-game panels and editors (chapter 5) |
| Python 3 + Rust | forge readers, scanners, the map and outfit studios |

## Rule zero: never work in your real install

Make a **test copy** per experiment. We kept one per workstream (healing, rope, weapons, maps,
blunderbuss, graphics, co-op) so a broken mod in one never cost another.

1. Create a folder (e.g. `D:\AC4-TEST\game`).
2. **Hard-link** the big archives (`*.forge`, videos) from the Steam install and **copy** the small
   files (exe, dlls, ini). A hard-linked forge costs no disk space.
3. **Never write into a hard-linked file.** It *is* the original. Any tool that patches a forge in
   place must work on a real copy. Our map editor refuses the install path in code.
4. Give the copy its **own saves**: copy `savegames\<your id>\437` and point the copy at it.
5. Keep a `backup\<timestamp>-<what>\` folder next to it and put every file you replace there
   *before* replacing it.

### Launching

- **Start `AC4BFSP.exe` directly** (double-click or `Start-Process`), not through Steam. A
  direct start is also what lets **two copies run at once** on one PC, which co-op testing needs
  [live]. A second copy next to a Steam-started one exits immediately.
- **ASI loaders recurse into sub-folders.** A backup `.asi` inside `plugins\_backup\` loads too. We
  once had eight copies of one plugin loaded, and later a stale copy of the map editor in
  `plugins\` loading beside the real one in the game root. Keep backups *outside* the game folder.
- The game **pauses when it loses focus**. A memory scan during alt-tab sees a frozen world.
- **Overlays crash the game at random** (ReShade, Bandicam, Fraps gave `0xC0000005` inside
  `D3D11CreateDeviceAndSwapChain`). Rule them out before blaming your mod.

## Your own IDB per workstream

IDA locks its database. When several people (or agents) work at once, each takes **its own copy**
of the `.i64`. Copy the exe out of the install before opening it: IDA writes side files next to it.

## Hangs, not crashes

Most of our worst failures were **hangs**: an engine call from the wrong thread, a forge load at the
wrong moment, a debugger attached to the game. A hung AC4 can take the desktop with it. Every test
launch should run with a **watchdog** that kills the process when its window stops responding or
when your log prints an exception. Never attach a debugger to a running AC4: it hangs. Use an
in-process hardware watch instead (chapter 14).

## A minimal checklist before every run

- [ ] which copy, which plugins, which ini values (write them down)
- [ ] saves backed up
- [ ] watchdog running
- [ ] the PASS/FAIL signal written down before launching (chapter 2)
