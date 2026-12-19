# 5. Native plugins

A native mod is a 32-bit DLL (`.asi`) loaded into `AC4BFSP.exe` by an ASI loader or by Community
Patches. Build it x86 with MSVC; the game is 32-bit.

## Loading beside Community Patches

[AC4BF Community Patches](https://github.com/Kamzik123/AC4BFCommunityPatches) replaces
`dinput8.dll` with its own proxy and loads `CommunityPatches\modules\*.dll`. To keep classic `.asi`
plugins working beside it we wrote a last-loading module, `ZZ_AC4Mods.dll`, that loads `*.asi` from
the game root, `plugins\` and `scripts\` **after** every CP module. Before installing, we compared
every hook of our mods against 192 patch sites in CP's source: no shared addresses except the game
tick below.

If you write a CP module instead: **never return `false` from `ModuleLoad` after you patched
anything**. The core `FreeLibrary`s a failed module, leaving your patches jumping into unmapped memory.

## Hook hygiene

- **Check the prologue bytes before patching.** Every hook we ship verifies the exact bytes it
  expects (e.g. `55 8B EC 56 8B F1` at `0x115ACC0`) and refuses to install on a mismatch. That one
  check catches a wrong game version, another mod at the same spot, and your own bad address.
- **Call-site hooks** check the instruction they replace (e.g. `8D 85 A0 FE FF FF` at `0x16E9B14`).
- Pattern scanners: one `?` per wildcard byte. `??` is two wildcards and silently matches nothing.
- Guard pointer reads from hooks with `VirtualQuery` (or an SEH wrapper that only reads). A fault in a
  callback can disable it for good.
- **Do not swallow faults inside engine calls.** Log and stop the process; a caught fault left the
  engine half-updated and hung the PC later.

## Running on the game thread

You need a per-frame callback on the **game thread** for anything that touches the engine.

- Our mods share a tick hook at **`0x016FAACD`** by **chaining**: each plugin reads the jump that is
  there, installs its own, and calls the previous target. Community Patches' Cheats module owns that
  same site; CP also offers a shared `HumanUpdate` callback (call patch at `0x16FAA43`) for modules.
- **Chaining without a compare-and-swap races.** One plugin overwrote the jump without checking, so a
  later plugin now waits until the site has been stable for 6 s and then chains last.
- A queue you fill from other threads and drain in the tick is the safe pattern for any engine call
  that the UI or network thread wants to make.
- Do not load a forge datafile from the tick **while the world loads**: calling the loader
  (`0xA2A6C0`) at that moment threw inside a datafile and hung the PC. The same call 15 s after the
  player appears worked [live].

## Overlay (Dear ImGui)

The renderer is D3D11 through DXGI.

- Grab `IDXGISwapChain::Present` (vtable **slot 8**) from a throwaway swap chain, or catch
  `CreateDXGIFactory1` through the exe's import table (`0x1E3A618`), and draw ImGui in your Present
  hook.
- **Several plugins can hook Present.** Chain, and decide who draws the mouse cursor.
- Screenshots: `PrintWindow` returns black for this game. We grab frames from inside the mod (copy
  the back buffer in Present). A screenshot taken from outside the game misses your ImGui panel.

## Input

- **Controller**: wrap `XInputGetState` in the import table. While your editor or panel is open,
  return a **neutral pad** to the game so Edward stands still, and read the real pad yourself.
- Debounce your own button handling; the game polls faster than you think (our editor needed six
  consecutive "up" reads before accepting a release).
- **Keyboard/mouse**: block the game's input while ImGui wants it (the Community Patches window does
  the same with Insert).
- A pad you fake for automated tests replaces the real one on that index. Put automation on pad
  index 3 when a person wants to play the copy.

## Camera

- Render camera: `sub_40C1E0`, called from the frame function `sub_46FDF0`. To fly a free camera,
  overwrite position + quaternion **after** it ran [live].
- Read the camera: position `0x2ABE530`, forward = the quaternion's +Y row at `0x2ABE540` [live].

## Raycasts and the HUD

- Ray: `sub_630600`, layer 11 = static geometry only ("OnlyStatic") [live]. Cast from the camera
  thread; that is where our ground brushes started hitting.
- Hide the HUD: `sub_133FD70(*0x4DE3788, 14)`; show it again with `sub_1345150` [live].

## World state you can drive

| What | Where |
|---|---|
| Time of day | game hour `float` at `0x27485B8`; time-of-day manager at `world+0x8F0` [live] |
| Weather presets | `sub_6C3370`; season `world+0x91C → +0x28` [live] |
| Fog density | WorldFog `+0x60` multiplier, reached as `*(world+0x5C)+0x8A0` [live] |
| Air colour | WorldFog `+0xAC` / `+0xBC` RGB [live] |

## Log, then probe, then change

Every plugin we wrote has a log file and a "probe" mode that only reads. Ship the reader first, look
at real values, then write. A small command file the plugin polls (`watch.txt` with lines like
`goto x y z`, `find text`, `perf 300`) turned out to be the most useful test tool we built: it lets a
script drive the mod while the game runs.
