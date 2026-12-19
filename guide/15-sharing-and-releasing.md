# 15. Sharing and releasing

## What you may publish

| Publish | Do not publish |
|---|---|
| your source code, tools, scripts | the game's `.forge`, `.exe`, `.dll`, videos, sounds, textures |
| notes, offsets, byte signatures, format descriptions | IDA databases, decompiler dumps of game functions |
| **edit lists / recipes** that rebuild a mod from the player's own install | built mod forges (they contain the game's data) |
| your own screenshots and videos | the game's UI `.swf` files, decompiled ActionScript, shader disassembly |

Short quoted snippets of decompiled code in a write-up are common in the modding community; keep them
to the lines your explanation needs.

## Data mods without shipping game data

Our map creator never shares a forge. It shares an `.ac4map` file: the **edit list** (which objects,
where, which ids, which terrain strokes). The receiving player's copy of the tool rebuilds the mod forge
from **their** game files. We rebuilt a shared map and got **0 of 1,051** files different from the
author's build.

Do the same for any data mod: ship a builder plus a recipe.

## Before you push

- Scan for secrets (tokens, keys, passwords) and for personal data: VPN addresses, Steam ids, real
  names, save files.
- List every binary you are about to commit and justify each one.
- Check the licences of what you vendor (Dear ImGui and three.js are MIT; some community format
  libraries are GPL, which would bind your whole project if you copy their code).
- Credit the people whose work you build on.

## Packaging a plugin release

- One folder per mod: the `.asi`, its `.ini` with safe defaults, a README with install, uninstall and
  keys.
- Every feature switchable from the ini; deleting the `.asi` removes the mod.
- State the exact game version (`AC4BFSP.exe` 1.08, 45,056,040 bytes) and what the mod refuses to do on
  another version (the prologue checks of chapter 5).
- Say which other mods it was tested beside (Community Patches, other ASIs) and which hooks are shared.
