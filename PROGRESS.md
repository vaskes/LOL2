# PROGRESS — readiness, status and estimates

Snapshot: **2026-12-25** (after wave W159). Everything below is the project's own
work; no game data is in this repository.

**Now:** milestone 1 (the engine) is **95%** — the build runs the title screen,
the main menu, the intro cutscene and the first gameplay frame on Linux and
Windows (20 test packages green, gates PASS, Linux + Windows build PASS).  The
remaining 5% of the engine is the visual-parity gate (MAE 26.56 against the
reference frame, target **≤ 22**, gap 4.56) and the missing visual content
listed below.  The project as a whole is **~5%** of the estimated workload —
milestone 1 is one of eleven, and the asset, improvement and port milestones
are still ahead.

**Priority.** Milestone 1 (the engine) is the only hard part and the top priority: it is what makes this project different from the original *Lands of Lore*. Milestones 2-6 are routine engineering that was already worked out on *Lands of Lore 1* — the formats and the pipeline are known — so their estimates are low-risk and they do not compete with the engine for priority.

## The table

| # | Milestone | Status | Done | ETA | Confidence | What is left / basis |
|---|---|---|---:|---|---|---|
| 1 | **Own game engine** (independent implementation in Go) | in progress | **95%** | 2026-12-28 | high | Visual parity: MAE 26.56 → ≤22. Error classes of the reference frame (sum 20,399,345): floor/ceiling 28.8%, walls 28.7%, foliage 22.2%, sky 5.7%, HUD frame 5.5%, black rectangle 4.9%, HUD portrait 4.3%. Missing: foliage (source not the prop selector), tone (our frame is darker: 54.8/48.1/43.0 vs 62.3/57.8/46.8), HUD portrait asset, black rectangle background. 84,768 lines of Go incl. tests (374 files), 20 test packages, Linux + Windows PASS |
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
| 7.2 | GFX upscale ×4 via SeedVR2 | not started | 0% | 2027-01-18 | low-medium | GPU bound; per-texture output and review |
| 8 | **Engine runs with GFX upscaled ×4** | not started | 0% | 2027-01-20 | low-medium | The engine consumes the ×4 GFX tree |
| 9 | GFX improvement via neural networks (complete redrawing) | not started | 0% | 2027-02-05 | low | Redrawn GFX for every texture, human review |
| 10 | in-game animations improvement via neural networks | not started | 0% | 2027-02-12 | low | Per-frame GFX improvement, timing preserved |
| 11 | **Port to UE5.9 or other game engines** | not started | 0% | 2027-03-15 | low | The engine and the data tree are the blueprint; the port is new work |

**Project overall: ~5%** of the estimated workload (milestone 1 accounts for the
only finished work).  **Optimistic finish of the whole list: ~2027-03**; the
dates after 2027-01-20 are planning estimates, not commitments.

## How the numbers are made

* **Velocity now:** ~10 waves a day (W151→W159 in one day, 171 wave commits in
  three days, ~40 min per wave); a pool is four waves ≈ half a day.  At that pace milestone 1 is about four pools away.
* **Done %** = finished work / estimated total work of the milestone; the
  project overall weights each milestone by its estimated effort (in days):
  1 — 5, 2 — 4, 3 — 2.5, 4 — 5, 5 — 3, 6 — 3, 7 — 7, 8 — 1.5, 9 — 8, 10 — 6,
  11 — 20; total ≈ 65 days, ~3 done ⇒ ~5%.
* **ETA** counts from 2026-12-25 and assumes the current pace and one agent at a
  time, a host GPU for the SeedVR2 / neural steps, and no blocking external
  dependency.  **Confidence:** high through 2026-12-31, medium to 2027-01-10,
  low after 2027-01-20.
* The engine acceptance gate stays as it is: the default frame must improve
  **both** full-frame and top-band MAE at once, otherwise changes stay opt-in
  and the default is unchanged.
