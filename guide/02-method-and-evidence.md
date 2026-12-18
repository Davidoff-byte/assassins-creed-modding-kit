# 2. Method: how not to fool yourself

This chapter is the most valuable one. Three "impossible" verdicts in our co-op project turned out
to be **false**, and a fourth nearly changed the whole design. Each time, the tool answered a
narrower question than the one asked, and the empty answer was read as "no".

## The rules

1. **The binary is the oracle. Indexes and decompiled trees are hints.** We once had an index whose
   caller/callee columns were all NULL. Every graph query returned empty, and empty was read as "no
   caller". Before trusting an empty result, prove the query *can* return a non-empty one.
2. **"Not a function" is not "no function".** IDA leaves whole bands undefined. In `AC4BFSP.exe`
   the naval code (`0x105xxxx`–`0x134xxxx`) and `0x12xxxxx` were undefined. Before an absence
   claim: scan backwards for a prologue (`55 8B EC`, or the aligned-frame `53 8B DC 83 EC …`),
   define the function, decompile again. A decompile error *inside* the function is a frame
   mismatch, not a wall.
3. **Enumerate encoding families.** A sweep for `mov [reg+disp32], …` misses `lea reg,[reg+disp]`
   followed by `inc [reg]`. Any "exactly one writer" claim lists the families it covered *and* the
   ones it skipped.
4. **Check both binaries.** The multiplayer exe contains player slots, spawn-from-archetype and state
   replication, the very things the SP exe was called incapable of. An absence claim names the
   binary it covers.
5. **Name filters are not evidence.** Few functions are named. A grep proves a *name* is absent,
   nothing more. String searches in most tools are case-sensitive (`claw` 0 hits, `[Cc]law` 11).
6. **Every negative carries METHOD / COVERED / NAMES.** Otherwise it is *unproven*, and unproven is
   never a reason to stop:

   ```
   CLAIM:   <the absence>
   METHOD:  <tool + exact query or byte pattern>
   COVERED: <binaries, address bands, encoding families, data files searched>
   NAMES:   <symbols / addresses examined>
   VERDICT: NEGATIVE | UNPROVEN
   ```
   In one audit, **0 of 12** of our negatives passed this test.
7. **Search what you already wrote down first.** We concluded "there is no spawner" three times
   while our own class table had a `Spawner` row. Keep a searchable index of every note and dump,
   and query it before any "not found".
8. **Re-test a negative before building on it.** Re-read the block, not the verdict.
9. **Prefer a live differential for identifying a field.** Static tells you what *can* write a
   field; two memory snapshots tell you what *does*. The ship hull value was found by diffing.
10. **Static first, live last.** A game session is the scarcest resource. When static analysis
    genuinely forks, name the one runtime fact the run must decide, and write the PASS/FAIL and a
    control before launching.
11. **Resolve every hash before calling it unknown.** Class ids, property ids, bone and material
    names are `crc32(name)` (chapter 3). A hit is a name, not behaviour.
12. **Never port an offset from the PS3 build.** PS3 symbols give names, enum values and member
    order. Layouts differ: the component count is at `+0x66` on PC and `+0x64` on PS3.

## Tool traps we measured

- An IDA MCP `find_bytes` with `limit=10000` silently returned 10 matches. Page at `<= 1000`.
- `xrefs_to`'s count is **capped by your limit**: a count of 1 may mean "you asked for 1".
- A byte pattern with a wildcard returned **0 hits, no error**. Expand wildcards into literals.
- A "code reference" search returned 0 for everything, including known positives. Always run a
  positive control before trusting a zero.
- Quote the **bytes** with any "0 occurrences" result. We once searched the class-id field
  (`descriptor + 0x14`) instead of the descriptor, found 0, and reopened a settled question.
- **Prefer the machine-generated table over prose for any address.** Notes drift; dumps do not.

## Define the oracle before you build

"It loads", "the game boots", "the menu renders" prove nothing about whether a mod does the right
thing. Write the signal that decides PASS or FAIL *before* building, strongest first:

1. a byte or behaviour diff against the original (our map writer reproduces retail forges
   **byte-for-byte**: that is why its edits can be trusted);
2. an automated test against a captured run of the original;
3. a numbered, reproducible in-game check, **with a control run** (the same check without the mod);
4. "I looked at it": the weakest. Say so when it is all you have.

Never weaken or special-case a checker to make something pass, and never let the thing under test
own its own test.

### The control run matters

On our own maps we twice credited ourselves for **retail** gunboats and a retail crowd of
townspeople that would have been there anyway. Always run the same scene **without** the mod.

### "Seen" needs a differential

We shipped a screenshot of "the blunderbuss on Edward's back". It was the **blowpipe**. A visual
claim gets a hide/show differential (hide the thing, frame, show it, frame) before it is believed,
and placement is judged from measured world matrices and full-resolution close-ups, never from a
960×540 thumbnail.

## Write everything down

Every static result (address, byte pattern, what was read, verdict) goes into a dated evidence file
in the project, dead ends included. A trace that lives only in a chat transcript gets paid for
again.

## Lessons that each cost a session

- **`#pragma pack(1)` does not shrink an over-aligned type.** Two people hand-counted a network
  struct at 545 bytes; the compiler said 560, and every packet was dropped by an exact-length check.
  Ask the compiler (`sizeof`, `offsetof`) instead of counting.
- **A diagnostic that `return`s early can switch off the thing it watches.** A self-test branch
  returned before the receive path, so incoming packets were silently ignored.
- **Know which sink a log line goes to.** One line went to `OutputDebugString`, not the log file; a
  watcher waited on it forever.
- **Two UDP sockets on one port both "succeed" on Windows** with `SO_REUSEADDR`, and the first keeps
  receiving. "Bind failed, so I'm the second instance" is dead code there.
- **A hand-written struct mirror is a claim.** Mark every field verified or not.
- **`pushad` order:** `this` (ECX) is at `+24` in the saved block, not `+16` (that is EBX, and it
  looks plausible in a log).
- **MSVC folds identical vtables.** The same vtable does not mean the same layout.
- **Some heap nodes are exactly `0x100` bytes.** Past the end is the *neighbour*; we misread it as
  fields twice.
- **Engine type names can be reflection-only**, with no code xrefs by design. Go through the data
  and the registry, not grep.
- **Never swallow an engine fault.** A caught access violation inside an engine call left the game
  in a state that hung the PC later. Log and end the process instead.
