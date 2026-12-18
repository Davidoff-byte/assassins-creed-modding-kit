# Earlier projects (Rogue, first Black Flag co-op prototype, plugin framework)

Moved here from the old README on 2026-12-18. Paths are relative to the repository root.


### 1. AC Rogue — mod + data pipeline (shipped)

Two released mods (in `mods/`, zips are self-contained):

- **One-Handed Sword** — remaps the player's weapon class so Shay fights with the single-sword
  moveset; a plugin hook, toggleable in the INI.
- **Hidden Dagger** — hides the off-hand dagger on all sword sets; a pure `.forge` data edit
  (Python installer edits your own `DataPC.forge`).

Tooling built along the way (`tools/rogue/`):

- `forge.py` — AnvilNext `scimitar` **forge reader, version 27**. Validated against 330 entries of
  Rogue's `DataPC.forge`; resolves names, offsets, sizes.
- `forge_patch.py` — **in-place blob replacement** inside a forge (same or different size).
  Proven with an A/B experiment: swapping the *active* localization package hangs the game, an
  inactive one doesn't — i.e. the modded forge *is* what the game loads. (See the journal.)
- `forge_append.py` — grow the forge and repoint an entry; the game loads it.
- `anvil.py` — **`.data` container reader** (LZO1X blocks, TOC form). Reads localization packages,
  weapon resources and the 46 MB `Game Bootstrap Settings` (20,988 resources). Reverse-engineered
  from AnvilToolkit 1.3.6's own code.
- `memscan.ps1` / `memread.ps1` / `memwrite.ps1` — live process memory scan/read/write
  (P/Invoke, no debugger attach needed).
- `atktool/` — small .NET wrapper around AnvilToolkit's own `DataFile` (needs ATK 1.3.6 DLLs).
- Plus the scan/verify helpers (`bin_diff.py`, `find_float.py`, `scan_*.py`, `resolve_sigs.py`, …)
  and `re_scratch/` with the raw pipeline experiments.

Research (`docs/rogue/COMBAT_STEALTH_RESEARCH.md` + journal): weapon-class chain, stance names,
the engine's crouch machinery, and the full counter-window investigation — the conclusion there
was **"this is a data wall, not a code lever"**, with all the evidence for why (FightSettings live
writes, event-driven fight-action state machine, action-map dispatch). If you ever hack on fight
feel, read that first; it saves days.

### 2. Rogue + Black Flag co-op — the big one

Goal: two-player free-roam co-op (parkour together) over Radmin VPN, in the single-player games
(no netcode shipped — it had to be synthesised).

**What worked:**

- **Player transform read** — Rogue (x64) and Black Flag (x86): engine's own PlayerPosition path,
  crash-safe pointer reads; streamed over a small UDP protocol (`tools/coop/coop_proto.h`, 72 B
  player packet with position + quaternion).
- **Interpolation rig** (`tools/coop/playback_rig.py`) — render ~100 ms in the past, extrapolate on
  loss: ~6× smoother than naive playback on a real capture.
- **Black Flag: a visible ghost avatar.** Identified the character-node class by signature
  (vtable + marker + a humanoid flag + child count), then wrote the node matrix from UDP packets —
  a crowd NPC walks around as the peer. User-confirmed on two machines over Radmin.
- **The engine's own clone/spawn recipe** — character class descriptor + clone (sync = job-posting
  chain; async = serialize + post = a complete renderable character). Parked project, but the
  recipe is written down.
- **Action/behaviour machine mapped** — `BhvAssassin` family: the action writer, the per-frame
  machine, the request slots to command actions (climb/vault), and the read-side fields
  (phase / hang / flags) that are already in the protocol.

**Tooling of note inside `tools/blackflag/`:**

- `bp-capture-param2.ps1` — a **WOW64 PowerShell debugger**: INT3 breakpoint, single-step re-arm,
  captures a wanted register/pointer, clean detach. (Gotcha inside: WOW64 breakpoints arrive as
  `0x4000001F`, not `0x80000003`.)
- `watch-writer.ps1` — hardware **write-watchpoints** (DR0–DR7, all threads) that find *who* writes
  a field, with EIP + registers. This is how the action writer was caught.
- `puppet-test.ps1` / `drag-body-test.ps1` / `shove-edward-and-burst.ps1` — drive/puppet tests.
- `scan-npcs.ps1`, `sample-looks.ps1`, `outfit-probe.ps1` — the (parked) model/outfit-swap project;
  the write-and-revert probes conclusively ruled out runtime field writes.
- `bms/*.bms` — QuickBMS scripts for the scimitar archive format (extract-only).

The Rogue co-op notes (`docs/rogue-coop/`) share the protocol/rig work and its dead ends
(debug-spawn objects are transient; actors are not the teleport `char`; the set-transform path is
debug-scoped). The BF project then found the real character-node route — read both, the contrast
saves time.

### 3. The plugin framework (`plugin/`)

`plugin/` is a modified working copy of **playday3008/AC.PatchFix** (MIT). Ours:

- **MSVC 2022 build fixes** (the upstream targets clang): `flat_map`→`map`, `consteval`→`constexpr`,
  `/EHa`, SEH guard thunk refactor.
- **x86 core port** so the framework runs on 32-bit titles (that's Black Flag; if you ever put a
  native hook into AC1, it's 32-bit too — this is the starting point).
- **Rogue target additions**: player transform/probe, avatar hijack, debug spawn, set-transform,
  co-op net, weapon class — plus upstream display features.
- **Black Flag target** (new): camera probe, player transform read, co-op net, ghost body driver,
  combat sync, an overlay.
- **`plugin/excluded-hooks/`** — the parked combat hooks (counter window/probe/gate, combat tweaks,
  AI pacing, knife probes). `registry.hpp.full` next to `registry.hpp` shows how they were wired in.
- See **`plugin/OUR-CHANGES.md`** for the full list and build instructions.

### 4. `knowledge/` — the distilled field notes

Four short notes written during the work (front matter included):

- `ac-family-modding-survey.md` — the AC-family modding ecosystem: what tools exist per title
  (ACUFixes, ACExplorer, AnvilToolkit, ScriptEngine), who shipped multiplayer, and why co-op
  prior art doesn't exist.
- `rogue-anvilnext-internals.md` — Rogue co-op internals: task graph, player transform, debug
  cheat system, set-transform path, entity ids.
- `blackflag-player-transform.md` — reading the player's world transform/body in BF (x86).
- `blackflag-coop-ghost-avatar.md` — the co-op ghost, the node class, the spawn/clone recipe.

---

## Gotchas worth more than the code (all learned the hard way)

1. **ASI loaders recurse subfolders.** Backup `.asi` files inside `_backup/` folders *load too* —
   we had 8 copies of a plugin loaded at once (only half the hooks installed, weird faults).
   Keep backups out of the game folder entirely.
2. **The pattern scanner's wildcard is one `?` per byte.** `??` parses as two wildcard bytes and
   silently matches nothing.
3. **Guard every pointer with a readability check** (`VirtualQuery`) before dereferencing from a
   hook. A fault inside a callback permanently disables it — validate first, then read.
4. **An unkillable game process can wedge a relaunch** (windowless, taskkill says "no running
   instance"). It clears only on reboot. Design tests for one launch per boot when live-tuning.
5. **Wrong-thread engine calls deadlock, they don't crash.** Calling the clone from a worker
   thread hung in a TLS job-context init while the game kept running. Engine creation/
   deserialisation must run on the engine's own thread/job queue.
6. **Game pauses when it loses focus.** Any memory scan during an alt-tab sees a frozen world —
   wait for movement or keep the game focused.
7. **D3D overlays crash games randomly.** ReShade/Bandicam/Fraps gave us `0xC0000005` inside
   `D3D11CreateDeviceAndSwapChain` — nothing to do with the mod. Rule them out before debugging.
8. **A "field diff" can lie.** MSVC folds identical vtables (same vtable ≠ same layout), and
   dynamic fields can look "shared across variants". Sample twice; probe with write-and-revert.
9. **Some nodes are exactly 0x100 bytes.** Everything past the end is the *neighbouring* heap
   allocation — easy to misread as fields (we did, twice).
10. **Engine type names can be reflection-only** — no code xrefs, by design (spawn types, skin
    components). Grep won't find them; go through the data/registry instead.

