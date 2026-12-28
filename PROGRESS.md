# PROGRESS — readiness, status and estimates

Snapshot: **2026-12-28 16:20 MSK** (after pool 89 / wave W366; pool 90 — W367..W370 — running).
Everything below is the project's own work; no game data is in this repository.

**Now:** milestone 1 (the own game engine, independent implementation in Go) is
**~81% done** (weighted estimate, measured anchors below). Its acceptance
criterion is **full pixel parity across all scenes**: the earlier gate
(MAE <= 22 on the single reference gameplay frame) is met and the default is
now **W322**: MAE **17.2763** on frame06 (FULL 13 268 208, TOP 2 127 943,
SHA `ee1c157c…`); the second canonical frame (walked scene 2, N63) is at
MAE **25.3209** (FULL 19 446 415) — still 3.32 above 22. The build runs the
title screen, the main menu, the difficulty screen, the intro cutscene and the
first gameplay frame on Linux and Windows (20 test packages green, 856 passing
tests, gates PASS, Linux + Windows build PASS). Pixel parity is proven so far
only for the reference frame (L1_DC) and the title movie; every other
scene/level still has to be verified.

## Speed (2026-12-23 14:00 MSK -> 2026-12-28 16:20 MSK)

Elapsed: **122 h 20 min (5.10 days)**.

| Metric | Total | Per day | Per wave |
|---|---:|---:|---:|
| Waves (wave reports `Wxx-report.md`) | **368** (W00..W366 + fix reports) | 72.2 | — |
| Commits | 486 | 95.3 | — |
| FINDINGS (F-001..F-2128) | **2128** | 417 | ~5.78 |
| Go code (excluding tests) | **72 501 lines**, 20 packages | 14 226 | — |
| Go tests | 67 906 lines, 856 test functions | 13 322 | — |
| Time per wave | 19.9 min (5-day average) | — | — |

Parallel stream: a second agent (qwen, Ghidra headless) has been doing PE
reverse-engineering in pools Q001–Q113 — **90 waves accepted** across 29 closed
pools (pool 30, Q114–Q117, in review); its findings are docs-only and feed the
same rendering model (type table `0x555988`, pipeline order `FUN_004ff86c`, blit
primitives `0x512948 / 0x514ad0 / 0x50a214 / 0x501e94`, overlay writer
`0x4f33b7` = 1 byte/px palette index; per-pixel EMIT7 path `0x4efcbc` →
`0x4f10b8` → 128-entry handler table `0x5a49e8` (17 handlers) → mip select
`0x4f8f64` → shade LUT `0x530000`; MIP-level table `0x5a14cc` by LOD = scale>>18).

MAE trajectory (sum of |delta| over 768 000 channel samples of the 640x400 frame):

- 23.12 W27 — **42.85** (first gameplay frame) -> W32 29.68 -> W35 27.53
- 26.12 W159 — 26.56 -> W173 — 24.26
- **26.12 18:15 W202 — 19.608: gate MAE <= 22 met** (76 h 15 min after start)
- 27.12 W266/W274 — 18.9466 (FULL 14 551 018; TOP 3 374 736/43.9419)
- 28.12 W303 — 18.8613 (FULL 14 485 456; TOP 3 367 680/43.85)
- **28.12 W322 (default) — 17.2763** (FULL 13 268 208; TOP 2 127 943/27.7076);
  scene2 N63 25.3209 (FULL 19 446 415; TOP 2 619 448/34.1074)

Since the gate, 164 waves were closed: FULL fell from 14 551 018 to
13 268 208 (**-1 282 810, -8.8%**), MAE -1.67, 735 new FINDINGS, **2 more
promotions into the default frame** (W303 promoted W300-ID1; W322 promoted
W320-ID1 sky-overlay x640) — 7 promotions in total since the gate (W218, W234,
W242, W246, W266, W303, W322).

## Milestone 1 (engine): subsystem status

| Engine block | Weight | Done | Measured basis |
|---|---:|---:|---|
| Reference frame render L1_DC (gate) | 30% | 100% | MAE 17.2763 <= 22; W322 (28.12) |
| Render residual + other scenes/levels | 15% | ~50% | second canonical frame scene2 N63 25.3209 vs target 22; overlay layer PE == port 251 520/251 520 px; post-overlay compositor/surface path mapped (no fullscreen blit; interleaved surface/EMIT7 stream); residual at default W322 by last writer, frame06: EMIT7 5 082 096 (38.30%), walls 4 104 213 (30.93%), floor 1 951 981 (14.71%), type7 1 284 557 (9.68%), overlay survivors 823 405 (6.21%), outside 21 956 (0.17%); scene2: EMIT7 6 785 402, floor 6 164 599, walls 4 821 107, type7 1 038 686; W363 runtime per-pixel EMIT7 partial: covered 48 474/73 344 (66.09%) f06, 63 793/89 538 (71.25%) s2, pe_none 24 870/25 745; runtime table 0x5a49e8 = 128 dword entries (static == runtime, 17 handlers); runtime shade LUT 0x530000 == CDCACHE.MIX[0x1D6C:+0x4200] == port r.shades (Q058/W343 attribution mismatch reported) |
| Data and formats (MIX, LCW, VQA, levels, TE/ODF, text, items, saves, audio bank) | 15% | ~95% | 88 MIX archives scanned; title 237/237 frames, MAE 0.0; 15 levels; 170 items; TRR / 404 speech cues |
| Script VM | 10% | ~98% | 32 observed opcodes, 173 cases, **169 implemented, 4 missing**; all 15 levels; 35 transitions / 72 commands; 60 Hz |
| Gameplay (motion, collision, combat, use, vitals, inventory, dialogs/prompts, transitions, save/load, actors) | 15% | ~75% | `internal/gameplay` grows with each render wave; 840 tests; part of the actor AI/motion and collision semantics is still hypothesis/no-op; text/dialogue mapping not found (Q13) |
| Menu / title / difficulty / intro | 5% | ~90% | `menu`, `difficulty`, `cutscene` (LOLG.VQA 3576 frames, 15 fps), `title` |
| Audio | 5% | ~50% | bank, IMA/AUD decode, W90 mixer, WAV export exist; **output to the sound device is not wired** (`ebiten/audio` is not used) |
| End-to-end run of 15 levels / full scenario | 5% | ~20% | only the L1_DC -> L3_DH -> L4_HJ chain is checked via the bot; no full playthrough yet |

### What is left in the engine

1. Pixel parity beyond the reference frame: scene 2 (walked N63) is at 25.32,
   needs 22; other gameplay scenes/levels and HUD states are not measured yet.
2. Residual error: the remaining 13.27M FULL on frame06 sits in **content of the
   render pipeline** — EMIT7 ODF billboards 38.3%, walls 30.9%, floor 14.7%,
   type7 9.7%, overlay survivors 6.2%. Pool 89 (W363–W366) captured the EMIT7
   per-pixel path at runtime only partially (covered 66.09% f06 / 71.25% s2;
   eq 1.1–1.3%, neq 79.2%/93.7%, pe_none 24 870/25 745, err 47.6%/56.4% of
   EMIT7 error), confirmed mip `0x4f8f64` and the shade LUT (runtime == port
   `r.shades`), and found the handler table `0x5a49e8` has 128 entries / 17
   handlers. Pool 90 (W367–W370) does the full write/palette capture.
3. Script: 4 missing cases; dialogue/text linkage (Q13) still open.
4. Gameplay semantics: actor AI movement/pathfinding, collision formulas and
   some use/dialog paths are hypothesis/no-op; actor rendering is present (W72).
5. Audio output to the device on top of the decoder/mixer.
6. End-to-end scenario over all 15 levels plus save/load round-trip parity.

## The table

| # | Milestone | Status | Done | ETA | Confidence | What is left / basis |
|---|---|---|---:|---|---|---|
| 1 | **Own game engine** (independent implementation in Go) | **in progress** | **~81%** | 2026-12-30 .. 2027-01-05 | medium | Acceptance: **full pixel parity across all scenes**. Gate met on the reference frame: default W322 MAE 17.2763 <= 22 (SHA ee1c157c…, FULL 13 268 208; TOP band 2 127 943/27.71); scene2 N63 25.3209 (gap +3.32). Remaining: parity on other scenes/levels, residual content (EMIT7 38.3%, walls 30.9%, floor 14.7%, type7 9.7%, overlay 6.2%), 4 script cases + dialogue text, actor AI/collision semantics, audio device output, full 15-level run. ETA assumes the current pace (~45 min per 4-wave pool), the two-agent setup and 14–20 more pools |
| 2 | **Assets extraction and decomposition in the original file formats** | not started | 0% | 2027-01-02 | medium | All containers (88 MIX, 15 levels, graphics, audio, animations) unpacked into per-asset files of the original formats; the engine already reads the formats, this milestone makes the pipeline and the file tree |
| 3 | **Engine runs on the decomposed assets** (ours) | not started | 0% | 2027-01-05 | medium | The engine switched from the original containers to the decomposed tree, byte-identical output |
| 4 | **Assets conversion to modern file formats** | not started | 0% | 2027-01-07 | medium | PNG / WAV / JSON / Lua tree built from the decomposed assets |
| 4.1 | in-game music | not started | 0% | 2027-01-04 | medium | WAV, one file per track |
| 4.2 | in-game SFX | not started | 0% | 2027-01-04 | medium | WAV, one file per sound |
| 4.3 | actors' voice | not started | 0% | 2027-01-05 | medium | WAV, one file per line |
| 4.4 | graphics (GFX) | not started | 0% | 2027-01-06 | medium | PNG, indexed + palette |
| 4.5 | in-game animations | not started | 0% | 2027-01-08 | medium | PNG frame sequences + timing JSON |
| 5 | **Other game assets** — game logic (pseudo-assembler), static data (levels, …), savegames (JSON) | not started | 0% | 2027-01-07 | medium | Lua logic, JSON levels and savegames |
| 6 | **Engine runs on modern file formats** | not started | 0% | 2027-01-10 | medium | The engine consumes only the modern tree: not one original byte |
| 6.1 | the extra work for the GFX assets — depalettization | not started | 0% | 2027-01-11 | medium | Palette-free PNG graphics |
| 7 | **Assets improvement pipelines** | not started | 0% | 2027-01-17 | low-medium | Pipelines for the improved assets |
| 7.1 | improvement of the music, SFX and the original EN voice | not started | 0% | 2027-01-15 | low-medium | Restoration / mastering pipeline |
| 7.1.1 | neural voice regeneration for the official translations and the unofficial RUS, from the original voices of the ENG version | not started | 0% | 2027-01-21 | low | Voice model, per-language dataset and sync |
| 7.2 | GFX upscale x4 via SeedVR2 | not started | 0% | 2027-01-19 | low-medium | GPU bound; per-texture output and review |
| 8 | **Engine runs with GFX upscaled x4** | not started | 0% | 2027-01-21 | low-medium | The engine consumes the x4 GFX tree |
| 9 | GFX improvement via neural networks (complete redrawing) | not started | 0% | 2027-02-06 | low | Redrawn GFX for every texture, human review |
| 10 | in-game animations improvement via neural networks | not started | 0% | 2027-02-13 | low | Per-frame GFX improvement, timing preserved |
| 11 | **Port to UE5.9 or other game engines** | not started | 0% | 2027-03-16 | low | The engine and the data tree are the blueprint; the port is new work |

**Project overall: ~6%** of the estimated workload.  **Optimistic finish of the
whole list: ~2027-03**; the dates after 2027-01-21 are planning estimates, not
commitments.

## How the numbers are made

* **Done %** of milestone 1 = weighted sum of the engine blocks above; the
  weights are the estimated effort share of each block. The gate (MAE <= 22 on
  the reference frame) is measured; the other percentages are estimates backed
  by the measured anchors listed in the block table.
* **ETA** counts from 2026-12-28 and assumes the current pace (~45 min per
  4-wave pool, two agents: Go/runtime streams + PE RE stream) and no blocking
  RE dead ends. Pool 90 (W367–W370) does the full EMIT7 write/palette capture;
  the residual work may take longer if the remaining classes turn out to be
  formula-level rather than table-level.
* **Project overall** weights each milestone by its estimated effort (in days):
  1 — 5, 2 — 4, 3 — 2.5, 4 — 5, 5 — 3, 6 — 3, 7 — 7, 8 — 1.5, 9 — 8, 10 — 6,
  11 — 20; total ~65 days, ~4.05 done => ~6%.
