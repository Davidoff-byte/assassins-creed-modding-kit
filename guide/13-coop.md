# 13. Co-op: lessons from two players in a single-player game

Black Flag has no co-op. Our mod ([Davidoff-byte/AC4Coop](https://github.com/Davidoff-byte/AC4Coop),
branch `rewrite/v2`) adds two players to the single-player game: each player sees the other as a
**puppet**, the host owns the world, and NPCs, guards, ships and kills are synced. This chapter is the
part that applies to any co-op mod for this engine. The full record (journals, evidence, crash
analyses) is in the repo's `docs/` and `ops/`.

## Architecture that held up

- **Host-authoritative.** The host's game decides; the guest's copies of NPCs are replicas. Kills
  from the guest are sent to the host as requests.
- **Identity = the engine's ObjectID** (`HandleContainer +0x0C`), not a pointer and not a list index.
- **Puppets are built like the player** (from the player's cached EntityBuilder), not through the
  spawner pipeline (chapter 9).
- **Drive, don't teleport.** The multiplayer build replicates ground movement as a steering target
  plus speed; sending matrices made puppets slide and fight collision (chapter 8).
- **Engine-native death**: kill through the health service's SetLife so the game's own corpse,
  notoriety and reward logic runs.
- Look at `AC4BFMP.exe` first for anything "single-player cannot do": player slots, spawn from an
  archetype and replication all exist there.

## Things that broke us

- **A covered window loses its timer resolution.** On Windows 11, a game copy whose window is
  minimised or fully covered drops from 1 ms to ~15.6 ms timer resolution, and so does any child
  process it starts (our network bridge). Clock sync then read −4 to −7 ms and failed its gate. Fix:
  the child calls `SetProcessInformation(ProcessPowerThrottling, IGNORE_TIMER_RESOLUTION |
  EXECUTION_SPEED, state 0)` and keeps 1.4 ms. Check the loop's max wait before chasing "network lag".
- **Replica deaths crashed the guest** until world-coordination was gated (one owner decides).
- **Following the host's save overwrote the guest's save.** Each player keeps their own saves.
- **Changing outfit or sword in the cabin moved the camera to the partner's puppet** (white world,
  no control) until swaps kept the local world and hid the puppet during the swap.
- **Asking the engine to load a mesh by id from the network crashed both copies.** Only load what the
  game itself references.
- Packed network structs and exact-length dispatch: see chapter 2 (the 545 vs 560 bytes story).

## Testing co-op on one PC

- Two copies run at once when both are **started directly from the exe** (chapter 1).
- Give each copy its own folder (hard links), its own saves and its own ini.
- Put the windows where they will not be covered (see the timer problem above) and keep the display
  awake: with the monitor asleep, capture APIs deliver no frames and the game drops to ~30 fps, which
  changes any smoothness measurement.
- Measure sync with numbers (position error, clock offset, packet loss), not by watching.

## Order of work that the owner wanted

Players judge co-op by **visible sync**: NPCs in the same state, same place, doing the same thing.
Infrastructure (scripting layers, libraries) that does not move that forward reads as delay. Build a
tool only when a specific sync step needs it.
