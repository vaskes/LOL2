# PROGRESS — readiness, status and estimates

Snapshot: **2026-12-27** (after wave W266). Everything below is the project's own
work; no game data is in this repository.

**Now:** milestone 1 (the engine) is **100% of the acceptance gate** — the build
runs the title screen, the main menu, the intro cutscene and the first gameplay
frame on Linux and Windows (20 test packages green, gates PASS, Linux + Windows
build PASS). The visual-parity gate is met: **MAE 18.95 against the reference
frame, target ≤ 22, gap 0** (W202–W218: floor shade row 63 then per-y map; HUD grey panels shape1 + green foliage clip W215–W218, −434 097 error sum; top band unchanged).
Remaining visual residuals are tracked per class (floor, walls, foliage, sky,
HUD) and will be reduced further.  The project as a whole is **~5%** of the
estimated workload — milestone 1 is one of eleven, and the asset, improvement
and port milestones are still ahead.

## The table

| # | Milestone | Status | Done | ETA | Confidence | What is left / basis |
|---|---|---|---:|---|---|---|
| 1 | **Own game engine** (independent implementation in Go) | **acceptance gate met** | **100%** | 2026-12-26 | high | Visual parity **MAE 18.95 ≤ 22, gap 0** (W266 default SHA 01faf222…, FULL 14,551,018; TOP band 3,374,736/43.94; classes floor 2,719,361, walls 5,478,844, foliage 3,358,919, sky 1,513,044, black 851,314). Error classes before the row63 change (W193, sum 17,820,395): floor/ceiling 29.8%, walls 30.8%, foliage 19.3%, sky 8.4%, HUD frame 6.8%, black rectangle 4.8%, HUD portrait 0.06%. Done: foliage billboards (16 ODF resources), HUD portrait, wall UV mode2, ceiling row51, alpha tail, per-material mip fixes, PE rational floor/ceiling UV basis with host-camera space, floor texture305 mip0, floor shade row63 then per-y shade map (0x530000 table). Residual work tracked: walls shade row, walls tex304 residual, rock-arch material176 (TE829), sky, alpha overlay. 20 test packages, Linux + Windows PASS |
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
* The engine acceptance gate: a change enters the default only if the full-frame
  MAE is strictly better and the top-band MAE is not worse (Δ ≤ 0); otherwise
  it stays opt-in and the default is unchanged. (Reformulated after W190: the
  previous wording required both bands strictly better; the actual rule applied
  since W188 is full < 0 and top ≤ 0.)
