# 14. Testing and automation

The goal: prove a mod works **without asking a person to play it**, and know exactly what a run
proved.

## The shape of a good run

1. Write the **PASS/FAIL signal** and the **control** (the same run without the mod) first.
2. Start a clean test copy (chapter 1) with known plugins and ini values; log both.
3. Drive the game from a script, never by hand.
4. Collect the mod's log, game-only frames and numbers.
5. Record the result as evidence (what ran, what was seen, the verdict tag), including failures.

## Driving the game from a script

- **A virtual pad.** Our plugins can wrap `XInputGetState` and feed a scripted pad (`pad A 200`,
  `stick x y ms`, `lt ms`, `rt ms`). The game cannot tell it from a real controller. Pick an unused
  pad index when a person also wants to play the copy: the virtual pad replaces the real one on its
  index.
- **Auto-boot and continue.** Pressing A until the player exists, then "continue" through the game's
  own menu calls, gets from the exe to gameplay with no human.
- **A command file.** Each plugin polls a text file (`AC4Weapons.cmd`, `watch.txt` …) for verbs like
  `status`, `add <id>`, `select <type>`, `goto x y z`, `find text`, `frame <name>`, `perf N`. A test is
  then a list of lines.
- **Frames from inside the game.** Grab the back buffer in the Present hook. `PrintWindow` returns
  black, and desktop capture both misses overlays and records whatever covers the window. Never
  capture the whole desktop.
- **Hidden, muted runs.** Running the test copy on its own Windows desktop (and muted) lets someone use
  the PC meanwhile. Pilot input and in-game frames still work there.

## Watchdogs

- Kill the game when its window stops responding or the log prints an exception. Every launch, no
  exceptions: one unguarded hang took the whole PC.
- Give every recording a timeout; with the display asleep capture hangs forever.
- Close only the process ID you started.

## In-process watchpoints

Attaching a debugger to AC4 hangs it. To find **who writes a field**, set the CPU debug registers
from inside the game (a plugin sets DR0–DR3 on all threads through `SetThreadContext` and logs EIP and
registers from a vectored exception handler). This caught the action writer and the walk-state
writers in the co-op project. On WOW64 a breakpoint arrives as `0x4000001F`, not `0x80000003`.

## Differential tests

- **Two memory snapshots** of the same object in two states identify a field faster than another
  decompile (the ship hull value was found this way).
- **Hide/show differentials** for anything visual (chapter 2).
- **With and without the mod**: the same scene, the same route.

## Offline oracles

- **Signature gates**: every SDK function is checked against its byte signature at load and in an
  offline script; a failed gate disables the feature instead of calling a wrong address.
- **Byte-identity** of a repacked forge against retail.
- **Preset tests**: a headless check that every preset loads, round-trips and stays in range.
