# PROGRESS — readiness, status and estimates

Snapshot: **2026-12-27** (after wave W274). Everything below is the project's own
work; no game data is in this repository.

**Now:** milestone 1 (the own game engine, independent implementation in Go) is
**~80% done** (weighted estimate, measured anchors below). Its acceptance
criterion is **full pixel parity across all scenes**: the earlier gate
(MAE <= 22 on the single reference gameplay frame) is met, but that is one
criterion, not the whole milestone. The build runs the title screen, the main
menu, the difficulty screen, the intro cutscene and the first gameplay frame on
Linux and Windows (20 test packages green, gates PASS, Linux + Windows build
PASS). Pixel parity is proven so far only for the reference frame (L1_DC) and
the title movie; every other scene/level still has to be verified.

## Speed (2026-12-23 14:00 MSK -> 2026-12-27 13:52 MSK)

Elapsed: **95 h 52 min (3.99 days)**.

| Metric | Total | Per day | Per wave |
|---|---:|---:|---:|
| Waves (wave reports `Wxx-report.md`) | **276** (W00..W274 + 2 fix) | 69.1 | — |
| Commits | 368 | 92.2 | — |
| FINDINGS (F-001..F-1307) | **1307** | 327 | ~3.85 |
| Go code (excluding tests) | **110 762 lines**, 20 packages | 27 700 | — |
| Go tests | 50 845 lines, 687 test functions | 12 700 | — |
| Time per wave | 20.8 min (4-day average) | — | — |

The pace is not flat: the last 35 waves (W240 -> W274) were closed today
between 07:36 and 13:42 MSK — **35 waves in 6.1 h = 5.7 waves/h, ~10.5 min per
wave; a 4-wave pool takes ~45 min** including the architect's review and the
next pool authoring. Pool 67 (W275-W278, W35 camera recalibration) is running.

MAE trajectory (sum of |delta| over 768 000 channel samples of the 640x400 frame):

- 23.12 W27 — **42.85** (first gameplay frame) -> W32 29.68 -> W35 27.53
- 26.12 W159 — 26.56 -> W173 — 24.26
- **26.12 18:15 W202 — 19.608: gate MAE <= 22 met** (76 h 15 min after start)
- 27.12 W266/W274 — **18.9466** (FULL 14 551 018, TOPFULL 3 374 736/43.9419,
  margin to the gate 3.05)

Since the gate, 72 waves produced: **-508 305** FULL (-3.4%), MAE -0.662,
277 new FINDINGS, **5 promotions into the default frame** (W218, W234, W242,
W246, W266) — i.e. about 7% of the waves currently change the default output;
the rest is investigation and negative probes.

## Milestone 1 (engine): subsystem status

| Engine block | Weight | Done | Measured basis |
|---|---:|---:|---|
| Reference frame render L1_DC (gate) | 30% | 100% | MAE 18.9466 <= 22; W202 (26.12) |
| Render residual + other scenes/levels | 15% | ~40% | parity proven on 1 L1_DC frame + title; residual: walls 5 478 844 (37.65%), foliage 3 358 919 (23.08%), floor 2 719 361 (18.69%), sky 1 513 044 (10.40%), black 851 314 (5.85%), hud 618 898, portrait 10 638; didx 546/640 matches, 94 mismatches |
| Data and formats (MIX, LCW, VQA, levels, TE/ODF, text, items, saves, audio bank) | 15% | ~95% | 88 MIX archives scanned; title 237/237 frames, MAE 0.0; 15 levels; 170 items; TRR / 404 speech cues |
| Script VM | 10% | ~98% | 32 observed opcodes, 173 cases, **169 implemented, 4 missing**; all 15 levels; 35 transitions / 72 commands; 60 Hz |
| Gameplay (motion, collision, combat, use, vitals, inventory, dialogs/prompts, transitions, save/load, actors) | 15% | ~75% | `internal/gameplay` 68 602 lines, 360 tests; part of the actor AI/motion and collision semantics is still hypothesis/no-op; text/dialogue mapping not found (Q13) |
| Menu / title / difficulty / intro | 5% | ~90% | `menu`, `difficulty`, `cutscene` (LOLG.VQA 3576 frames, 15 fps), `title` |
| Audio | 5% | ~50% | bank, IMA/AUD decode, W90 mixer, WAV export exist; **output to the sound device is not wired** (`ebiten/audio` is not used) |
| End-to-end run of 15 levels / full scenario | 5% | ~20% | only the L1_DC -> L3_DH -> L4_HJ chain is checked via the bot; no full playthrough yet |

### What is left in the engine

1. Pixel parity beyond the reference frame: other gameplay scenes/levels and
   HUD states (only one gameplay frame and the title are measured).
2. Residual error classes: walls + foliage = 60.7% of the error
   (pool 67 W275-W278 works on camera recalibration).
3. Script: 4 missing cases; dialogue/text linkage (Q13) still open.
4. Gameplay semantics: actor AI movement/pathfinding, collision formulas and
   some use/dialog paths are hypothesis/no-op; actor rendering is present (W72).
5. Audio output to the device on top of the decoder/mixer.
6. End-to-end scenario over all 15 levels plus save/load round-trip parity.

## The table

| # | Milestone | Status | Done | ETA | Confidence | What is left / basis |
|---|---|---|---:|---|---|---|
| 1 | **Own game engine** (independent implementation in Go) | **in progress** | **~80%** | 2026-12-30 .. 2027-01-03 | medium | Acceptance criterion: **full pixel parity across all scenes**. Gate on the reference frame met: MAE 18.95 <= 22 (W266/W274 SHA 01faf222…, FULL 14 551 018; TOP band 3 374 736/43.94). Remaining: parity on other scenes/levels, residual classes (walls 37.65%, foliage 23.08%, floor 18.69%, sky 10.40%, black 5.85%, hud 4.25%, portrait 0.07%), 4 script cases + dialogue text, actor AI/collision semantics, audio device output, full 15-level run. ETA assumes the current pace (~45 min per 4-wave pool) and 13-24 more pools |
| 2 | **Assets extraction and decomposition in the original file formats** | not started | 0% | 2027-01-01 | medium | All containers (88 MIX, 15 levels, graphics, audio, animations) unpacked into per-asset files of the original formats; the engine already reads the formats, this milestone makes the pipeline and the file tree |
| 3 | **Engine runs on the decomposed assets** (ours) | not started | 0% | 2027-01-04 | medium | The engine switched from the original containers to the decomposed tree, byte-identical output |
| 4 | **Assets conversion to modern file formats** | not started | 0% | 2027-01-06 | medium | PNG / WAV / JSON / Lua tree built from the decomposed assets |
| 4.1 | in-game music | not started | 0% | 2027-01-03 | medium | WAV, one file per track |
| 4.2 | in-game SFX | not started | 0% | 2027-01-03 | medium | WAV, one file per sound |
| 4.3 | actors' voice | not started | 0% | 2027-01-04 | medium | WAV, one file per line |
| 4.4 | graphics (GFX) | not started | 0% | 2027-01-05 | medium | PNG, indexed + palette |
| 4.5 | in-game animations | not started | 0% | 2027-01-07 | medium | PNG frame sequences + timing JSON |
| 5 | **Other game assets** — game logic (pseudo-assembler), static data (levels, …), savegames (JSON) | not started | 0% | 2027-01-06 | medium | Lua logic, JSON levels and savegames |
| 6 | **Engine runs on modern file formats** | not started | 0% | 2027-01-09 | medium | The engine consumes only the modern tree: not one original byte |
| 6.1 | the extra work for the GFX assets — depalettization | not started | 0% | 2027-01-10 | medium | Palette-free PNG graphics |
| 7 | **Assets improvement pipelines** | not started | 0% | 2027-01-16 | low-medium | Pipelines for the improved assets |
| 7.1 | improvement of the music, SFX and the original EN voice | not started | 0% | 2027-01-14 | low-medium | Restoration / mastering pipeline |
| 7.1.1 | neural voice regeneration for the official translations and the unofficial RUS, from the original voices of the ENG version | not started | 0% | 2027-01-20 | low | Voice model, per-language dataset and sync |
| 7.2 | GFX upscale x4 via SeedVR2 | not started | 0% | 2027-01-18 | low-medium | GPU bound; per-texture output and review |
| 8 | **Engine runs with GFX upscaled x4** | not started | 0% | 2027-01-20 | low-medium | The engine consumes the x4 GFX tree |
| 9 | GFX improvement via neural networks (complete redrawing) | not started | 0% | 2027-02-05 | low | Redrawn GFX for every texture, human review |
| 10 | in-game animations improvement via neural networks | not started | 0% | 2027-02-12 | low | Per-frame GFX improvement, timing preserved |
| 11 | **Port to UE5.9 or other game engines** | not started | 0% | 2027-03-15 | low | The engine and the data tree are the blueprint; the port is new work |

**Project overall: ~5%** of the estimated workload.  **Optimistic finish of the
whole list: ~2027-03**; the dates after 2027-01-20 are planning estimates, not
commitments.

## How the numbers are made

* **Done %** of milestone 1 = weighted sum of the engine blocks above; the
  weights are the estimated effort share of each block. The gate (MAE <= 22 on
  the reference frame) is measured; the other percentages are estimates backed
  by the measured anchors listed in the block table.
* **ETA** counts from 2026-12-27 and assumes the current pace (~45 min per
  4-wave pool, one agent) and no blocking RE dead ends. Pool 67 (W275-W278) is
  a camera recalibration sweep; the residual work may take longer if the
  remaining classes turn out to be formula-level rather than table-level.
* **Project overall** weights each milestone by its estimated effort (in days):
  1 — 5, 2 — 4, 3 — 2.5, 4 — 5, 5 — 3, 6 — 3, 7 — 7, 8 — 1.5, 9 — 8, 10 — 6,
  11 — 20; total ~65 days, ~3 done => ~5%.
