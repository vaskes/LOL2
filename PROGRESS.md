# PROGRESS — readiness, status and estimates

Snapshot: **2026-12-30 16:45 MSK** (pool 135 closed and accepted, W549–W552; pool 136, W553–W556, in work; a second, smaller track on audio output started).
Everything here is the project's own work; no game data is in this repository.

**In one line:** pixel parity (milestone 1) is paused at its plateau; the active work is milestone 2 — making the engine work as a whole.

## Progress

| # | Milestone | Status | Done | ETA | Confidence | What is left |
|---|---|---|---:|---|---|---|
| 1 | **Own game engine** — pixel parity | paused at plateau | ~81% | after milestone 2 | medium-low | Gate met on the reference frame (MAE 17.28, target 22); scene 2 at 25.32. Paused since W322, kept as a non-regression gate on every milestone-2 wave. Left: parity on the other scenes and levels |
| 1-M2 | **The engine works as a whole** — functional completeness | in progress | ~61% | 2027-01-10 | medium | End-to-end deterministic run with state hashes. 15 pools closed: audit, fixes, 9 renderer-mechanism pools. 8 of 30 tracked renderer pieces implemented, 20 partial, 2 notes only |
| 2 | Assets extraction and decomposition in the original file formats | not started | 0% | 2027-01-02 | medium | All containers unpacked into per-asset files of the original formats |
| 3 | Engine runs on the decomposed assets (ours) | not started | 0% | 2027-01-05 | medium | Engine switched to the decomposed tree, byte-identical output |
| 4 | Assets conversion to modern file formats | not started | 0% | 2027-01-07 | medium | PNG / WAV / JSON / Lua tree |
| 4.1 | in-game music | not started | 0% | 2027-01-04 | medium | WAV, one file per track |
| 4.2 | in-game SFX | not started | 0% | 2027-01-04 | medium | WAV, one file per sound |
| 4.3 | actors' voice | not started | 0% | 2027-01-05 | medium | WAV, one file per line |
| 4.4 | graphics (GFX) | not started | 0% | 2027-01-06 | medium | PNG, indexed + palette |
| 4.5 | in-game animations | not started | 0% | 2027-01-08 | medium | PNG frames + timing JSON |
| 5 | Other game assets — logic, static data, savegames | not started | 0% | 2027-01-07 | medium | Lua logic, JSON levels and savegames |
| 6 | Engine runs on modern file formats | not started | 0% | 2027-01-10 | medium | The engine consumes only the modern tree |
| 6.1 | the extra work for the GFX assets — depalettization | not started | 0% | 2027-01-11 | medium | Palette-free PNG graphics |
| 7 | Assets improvement pipelines | not started | 0% | 2027-01-17 | low-medium | Pipelines for the improved assets |
| 7.1 | improvement of the music, SFX and the original EN voice | not started | 0% | 2027-01-15 | low-medium | Restoration / mastering pipeline |
| 7.1.1 | neural voice regeneration for official translations and unofficial RUS | not started | 0% | 2027-01-21 | low | Voice model, per-language dataset and sync |
| 7.2 | GFX upscale x4 via SeedVR2 | not started | 0% | 2027-01-19 | low-medium | GPU bound; per-texture output and review |
| 8 | Engine runs with GFX upscaled x4 | not started | 0% | 2027-01-21 | low-medium | The engine consumes the x4 GFX tree |
| 9 | GFX improvement via neural networks (complete redrawing) | not started | 0% | 2027-02-06 | low | Redrawn GFX for every texture, human review |
| 10 | in-game animations improvement via neural networks | not started | 0% | 2027-02-13 | low | Per-frame GFX improvement, timing preserved |
| 11 | Port to UE5.9 or other game engines | not started | 0% | 2027-03-16 | low | The engine and the data tree are the blueprint; the port is new work |

## Milestone 1 — engine subsystems

| Engine block | Weight | Done | Basis |
|---|---:|---:|---|
| Reference frame render (gate) | 30% | 100% | MAE 17.28 <= 22, W322 |
| Render residual + other scenes/levels | 15% | ~50% | scene 2 at 25.32 vs 22; overlay layer matches exactly; residual content attributed (spans 38%, walls 31%, floor 15%, type7 10%, overlay 6%) |
| Data and formats (MIX, LCW, VQA, levels, TE/ODF, text, items, saves, audio bank) | 15% | ~95% | 88 archives, 237/237 title frames (MAE 0.0), 15 levels, 170 items, 404 speech cues |
| Script VM | 10% | ~98% | 32 opcodes, 173 cases, 169 implemented, 4 missing; all 15 levels; 60 Hz |
| Gameplay (motion, collision, combat, use, vitals, inventory, dialogs, transitions, save/load, actors) | 15% | ~75% | grows with every render wave; 1 272 tests green; part of actor AI, motion and collision still hypothesis |
| Menu / title / difficulty / intro | 5% | ~90% | title, menu, difficulty, intro cutscene (3 576 frames, 15 fps) |
| Audio | 5% | ~52% | decode, mixer and WAV export exist; output to the sound device is being added now (own PCM core + device sink) |
| End-to-end run of all 15 levels | 5% | ~20% | only a short level chain is checked by the bot; no full playthrough |

## Speed

| Last 7 days (23.12 -> 30.12) | Total |
|---|---:|
| Waves | 552 (plus 270 research/audit waves, merged in) |
| Commits | 1 048 |
| Findings recorded | 4 035 |
| Go code | 94 332 lines, 20 packages |
| Go tests | 97 325 lines, 1 320 test functions |
| Time per wave | 18.5 min |

## What is left in the engine

- **The renderer is only half mapped.** The reference frame is close, but a large share of its pixels still comes from a span pipeline the port has only started: the big span rasterizer, the wall and floor drivers, the placement/sort pass and the actor solver exist as preludes and slices, not as finished code. Of 30 tracked pieces, 8 are done, 20 partial, 2 are notes only.
- **Other scenes are not measured.** The walked scene 2 sits at 25.3 against the target 22; other levels and the HUD states have no measurement yet.
- **Script:** a few opcode cases remain; the mapping from scripts to dialogue text is still missing.
- **Gameplay:** actor movement, pathfinding and collision are partly hypothesis; some use and dialog paths are no-ops.
- **Audio:** decoding and mixing work, but output to the sound device has never been wired.
- **Whole-game run:** the bot checks only a short level chain; there is no full playthrough of the 15 levels and no save/load round-trip parity yet.
- **Runtime capture** works (Wine32 + GDB on the workstation host) and stays the fallback for anything that cannot be read statically.

**Project overall: ~7%** of the estimated workload; optimistic finish of the whole list: ~2027-03. The gate numbers are measured; the percentages are estimates.
