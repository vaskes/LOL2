# PROGRESS — readiness, status and estimates

Snapshot: **2026-12-30 15:40 MSK** (after pool 134 / wave W548; pool 135 — W549..W552 — active, milestone 2 "mechanisms" stream).
Everything below is the project's own work; no game data is in this repository.

**Now (priority changed on 29.12.2026):** milestone 1 (the own game engine,
independent implementation in Go) **pixel parity is PAUSED at a plateau** and
**milestone 2 "the engine works as a whole" (functional completeness) is the
active priority**. The M1 result is frozen: the gate (MAE <= 22 on the single
reference gameplay frame) is met and the default stays **W322**: MAE **17.2763**
on frame06 (FULL 13 268 208, TOP 2 127 943, SHA ee1c157c…); the second
canonical frame (walked scene 2, N63) is at MAE **25.3209** (FULL 19 446 415)
— 3.32 above 22. Pools 121–134 (14 pools, W491–W548) did not touch the pixel
default: every milestone 2 wave is gated by the same **non-regression gate
("not worse")**: frame06 FULL <= 13 268 208 / TOP <= 2 127 943, scene2 N63
FULL <= 19 446 415 / TOP <= 2 619 448, walk W290 N1..111 exact, cascade exact.
The gap to the M1 target has not moved since W322.

Why the switch: the engine still does not run as a whole. It builds and shows
the title screen, the main menu, the difficulty screen, the intro cutscene and
the first gameplay frame on Linux and Windows (20 test packages green, 1 272
passing tests in 1 272 test functions, gates PASS, Linux + Windows build PASS),
but `internal/bot/gameplay_stub.go` is still the W19 placeholder ("not
implemented yet"), part of the menu screens exist only as action codes (W14),
combat kind 2 is not implemented, audio output to the sound device is not
wired, and 435 of 684 files in `internal/gameplay` are tests. Milestone 2
acceptance: an end-to-end deterministic run (title -> menu -> difficulty ->
intro -> New Game -> gameplay screen -> movement -> interaction -> inventory ->
save/load round-trip -> level transition -> exit) with state hashes and
behavioural comparison against the oracle, not pixels. Pixel parity returns as
milestone 3 on top of a working engine.

**What milestone 2 has done so far (pools 121–134, 56 waves).** Pool 121 —
functional coverage audit and prioritized backlog; pools 122–125 — first
functional gaps (menu routing, script VM arms, region collision, audio
playback word); pool 126 — a FIX phase: **53 findings (RD-01..RD-53: P1 2 /
P2 24 / P3 27)** from a closed review of 160 functions anchored to the
decompiled code corpus (stale statuses, shifted constants, missing witnesses);
pools 127–134 — **milestone 2 "mechanisms"**, the current stream. Each
mechanism pool is 4 waves: a RE audit of the top P1 remainders with the
decompiled function corpus as the primary source (4 352 functions indexed;
every claim carries an evidence id) → two additive **opt-in** Go mechanism
waves (unit tests, golden hashes, non-regression gate; the default path is
untouched) → a QA/RE verdict and closure that re-checks the formulas against
the corpus. Implemented opt-in mechanisms so far: EMIT7 span prelude
(selector + row table, 4ec9d0/4ecbf4), wall driver palette/flags/LOD/column
bounds (4f3c2c), floor driver prelude + row writer (4f6548), 4-plane remainder
and edge bake (4fb5cc/4fb2a8), transform + clip-flags (4f9fe0, 4d4a6c/4d5744),
element dispatch prelude (5026ec), static display record + placement loop +
qsort comparator (5048fc: main path, alt 4-edge, placement 456-697, 5055e8),
producer chain + orientation slice (4ed638), RLE entry + first block (4ecc28),
actor prelude flags/progress/heading/snap/a3-clip (41cfb4). The registry of
unimplemented/partial anchors (ANCHOR-GAPS) tracks 30 top anchors: **8 IMPL
(26.7%), 20 PARTIAL (66.7%), 2 DOC-ONLY (6.7%)**. Deferred as XL (not yet
ported): 4f10b8 span raster (4 941 lines / 128 cases), 4f3c2c float DDA and
8-row cases, 4f6548 x87 DDA / multi-row dispatch, libc qsort 50fc6a inside
5048fc (269 internals), 4ed638 full 463-line emitter and clip bodies, 5026ec
emitters/allocators, 4d5744/4d4a6c full emitters, 41cfb4 full solver. QA
verdicts re-checked against the corpus and corrected three defects (W530
palette remap, W544fix rank table, W548 block/field semantics).

Runtime capture is **not** blocked: the game is launched and its memory dumped
on the workstation host (Wine32 + GDB + own Xvfb :98, driven over ssh from the
executor's sandbox, where gdb/wine32 themselves are absent). It was used in
W419, then redone properly in W487 (nohup, exact per-BP totals f06
59/42/3776/3780/2621/0/97, walk 61/37/3397/3429/2687/0/89, all keys 5466/5152,
raw dumps; EMIT7 is called only from site 0x4ab29b in the captured frames);
it stays a standard tool for milestone 2 too.

## Speed (2026-12-23 14:00 MSK -> 2026-12-30 15:40 MSK)

Elapsed: **169 h 40 min (7.07 days)**.

| Metric | Total | Per day | Per wave |
|---|---:|---:|---:|
| Waves (wave reports `Wxx-report.md`) | **549** (W00..W548 + fix reports, 551 files) | 77.9 | — |
| Commits | 744 | 105.2 | — |
| FINDINGS (F-001..F-3995; 2 960 table rows, early historic gaps) | **3995** | 565 | ~7.25 |
| Go code (excluding tests) | **93 977 lines**, 20 packages, 318 source files | 13 295 | — |
| Go tests | 95 999 lines, 1 272 test functions, 721 test files | 13 581 | — |
| Time per wave | 18.5 min (7-day average) | — | — |

Parallel stream: a second agent (qwen) has done PE reverse-engineering —
**265 Q-waves accepted** in total on its branch; the latest accepted QFIX is
Q270, Q-pool 68 (Q266..Q274) is in work, and the verification corpus REVIEW-Q
covers 253 Q-reports / 303 findings: VERIFIED 174 (57.4%), WRONG 85 (28.1%),
STALE 37 (12.2%), UNPROVEN 7 (2.3%). Its findings are docs-only and feed the
same rendering model: emitter table `0x555988` = render vtable + 0x18
(dispatch `call [vtable+0x18+slot*4]`, 300 call sites; slot0 → overlay emitter
`0x4113e4`, slot7 → `0x4efcbc` EMIT7/TYPE7); span-table builder `0x4f10b8`
has exactly 4 static callers (`0x41161b` emitter[0], `0x417f06` emitter[1],
`0x418093` emitter[2], `0x4f0644` EMIT7) and 0 pointer references; overlay
Form B chain byte-verified end to end: loader `0x411310` → `DAT_005b5940` →
emitter[0] (desc[0] = 1 overlay flag at `0x4115b0`, desc[11] = 0x500 = 1280) →
U-axis wrap → dispatch index 1 → handler `0x4f33b7` (raw copy); handler table
`0x5a49e8` = 128 entries, 17 handlers; EMIT7 record produced by texture decode
`0x41e3a4` (desc[0] = record[0x12], rec0 bits 14/15 are asset data, bit1
transient); mip select `0x4f8f64`, shade LUT `0x530000`. Every qwen claim is
now re-verified against the decompiled function corpus (e.g. desc[0] = 1
written at `0x4115b0`; DGROUP mapping VA = file + `0x419a00`).

MAE trajectory (sum of |delta| over 768 000 channel samples of the 640x400 frame):

- 23.12 W27 — **42.85** (first gameplay frame) -> W32 29.68 -> W35 27.53
- 26.12 W159 — 26.56 -> W173 — 24.26
- **26.12 18:15 W202 — 19.608: gate MAE <= 22 met** (76 h 15 min after start)
- 27.12 W266/W274 — 18.9466 (FULL 14 551 018; TOP 3 374 736/43.9419)
- 28.12 W303 — 18.8613 (FULL 14 485 456; TOP 3 367 680/43.85)
- **28.12 W322 (default) — 17.2763** (FULL 13 268 208; TOP 2 127 943/27.7076);
  scene2 N63 25.3209 (FULL 19 446 415; TOP 2 619 448/34.1074)
- 29.12 W490 — **unchanged** (default W322; pools 103–120 honest no-change)
- 30.12 W548 — **unchanged** (default W322; pools 121–134, 14 more pools of milestone 2, no promotion)

After the gate, FULL fell from 14 551 018 to 13 268 208 (**-1 282 810,
-8.8%**), MAE -1.67, 1 151 new FINDINGS, **2 more promotions into the default
frame** (W303 promoted W300-ID1; W322 promoted W320-ID1 sky-overlay x640) — 7
promotions in total since the gate (W218, W234, W242, W246, W266, W303, W322).
In pools 103–120 the residual work reached an information wall: the dominant
error was attributed to EMIT7/TYPE7 and the static bridge to assets was proven
absent (honest NE). W487 (runtime redo) finally measured the per-breakpoint
counts and showed EMIT7 is reached only through one dispatch site (0x4ab29b)
in the captured frames, with the record fields set from texture data. From
pool 127 the RE stream switched to the decompiled function corpus as the
primary source: mechanism audits now read the XL bodies that were previously
unread (e.g. 4f10b8 span raster 4 941 lines / 128 cases, 4ecc28 4 141 lines of
body, 4ed638 463 lines / 16 771 instructions), each claim with an evidence id.

## Milestone 1 (engine): subsystem status

| Engine block | Weight | Done | Measured basis |
|---|---:|---:|---|
| Reference frame render L1_DC (gate) | 30% | 100% | MAE 17.2763 <= 22; W322 (28.12) |
| Render residual + other scenes/levels | 15% | ~50% | second canonical frame scene2 N63 25.3209 vs target 22; overlay layer PE == port 251 520/251 520 px; post-overlay compositor/surface path mapped (no fullscreen blit; interleaved surface/EMIT7 stream); residual at default W322 by last writer, frame06: EMIT7 5 082 096 (38.30%), walls 4 104 213 (30.93%), floor 1 951 981 (14.71%), type7 1 284 557 (9.68%), overlay survivors 823 405 (6.21%), outside 21 956 (0.17%); scene2: EMIT7 6 785 402, floor 6 164 599, walls 4 821 107, type7 1 038 686; EMIT7+TYPE7 = 6 366 653 (47.98%) f06 / 7 824 088 (40.23%) s2; by port bucket those pixels are wall/stone134/floor (f06 72.5% px/83.2% err; s2 97.1%/95.2%), proxy 4 ODF only 990/114 px; PE↔ODF bridge NE (no object id in PE logs), EMIT7/TYPE7 producer chain NE (only indirect dispatch in table 0x555988: slot0 emitter[0], slot7 0x4efcbc; 0 e8-callers of either); runtime table 0x5a49e8 = 128 dword entries (17 handlers); runtime shade LUT 0x530000 == CDCACHE.MIX[0x1D6C:+0x4200] == port r.shades; overlay Form B chain byte-verified (emitter[0] desc[0]=1/desc[11]=1280 → dispatch idx1 → handler 0x4f33b7). Pools 127–134 read the mechanism bodies of these writers (preludes, row tables, placement, orientation); the pixel default is unchanged |
| Data and formats (MIX, LCW, VQA, levels, TE/ODF, text, items, saves, audio bank) | 15% | ~95% | 88 MIX archives scanned; title 237/237 frames, MAE 0.0; 15 levels; 170 items; TRR / 404 speech cues |
| Script VM | 10% | ~98% | 32 observed opcodes, 173 cases, 169 implemented, 4 missing; all 15 levels; 35 transitions / 72 commands; 60 Hz |
| Gameplay (motion, collision, combat, use, vitals, inventory, dialogs/prompts, transitions, save/load, actors) | 15% | ~75% | `internal/gameplay` grows with each render wave; all 1 272 test functions green; part of the actor AI/motion and collision semantics is still hypothesis/no-op; text/dialogue mapping not found (Q13) |
| Menu / title / difficulty / intro | 5% | ~90% | `menu`, `difficulty`, `cutscene` (LOLG.VQA 3576 frames, 15 fps), `title` |
| Audio | 5% | ~50% | bank, IMA/AUD decode, W90 mixer, WAV export exist; **output to the sound device is not wired** (`ebiten/audio` is not used) |
| End-to-end run of 15 levels / full scenario | 5% | ~20% | only the L1_DC -> L3_DH -> L4_HJ chain is checked via the bot; no full playthrough yet |

### What is left in the engine

1. Pixel parity beyond the reference frame: scene 2 (walked N63) is at 25.32,
   needs 22; other gameplay scenes/levels and HUD states are not measured yet.
2. Residual error: the remaining 13.27M FULL on frame06 is content of the render
   pipeline — EMIT7 38.3%, walls 30.9%, floor 14.7%, type7 9.7%, overlay
   survivors 6.2%. Its producer chain is being implemented as opt-in mechanisms
   from the decompiled corpus (pools 127–134): 8 of 30 tracked anchors are
   IMPL, 20 are PARTIAL (preludes and slices in place, XL bodies deferred),
   2 DOC-ONLY. The XL bodies still to port: 4f10b8 span raster (4 941 lines /
   128 cases, window 0x530000 + desc[10], UV/LOD/mip/shade/lighting), 4f3c2c
   float DDA and 8-row cases, 4f6548 x87 DDA / multi-row dispatch, libc qsort
   50fc6a, 4ed638 full emitter and clip bodies, 5026ec emitters/allocators,
   4d5744/4d4a6c full emitters, 41cfb4 full solver. What blocks a pixel fix is
   still the missing link from PE objects to assets (no object id / ODF index
   in PE records) and the asset-dependent fields of the EMIT7 record.
3. Script: the few remaining opcode cases; dialogue/text linkage (Q13) still open.
4. Gameplay semantics: actor AI movement/pathfinding, collision formulas and
   some use/dialog paths are hypothesis/no-op; actor rendering is present (W72).
5. Audio output to the device on top of the decoder/mixer.
6. End-to-end scenario over all 15 levels plus save/load round-trip parity.
7. Runtime capture works and is the fallback: Wine32 + GDB on the workstation
   host (gdb, wine32-stable, own Xvfb :98 over ssh — used up to W419, last
   dump 29.12 02:17 MSK; W487 redo measured per-BP totals).

## The table

| # | Milestone | Status | Done | ETA | Confidence | What is left / basis |
|---|---|---|---:|---|---|---|
| 1 | **Own game engine** (independent implementation in Go) — *pixel parity* | **paused at plateau** | **~81%** | returns after milestone 2 | medium-low | Acceptance: **full pixel parity across all scenes**. PAUSED 29.12.2026: default W322 frozen; pools 121–134 (14 pools) left the default untouched; kept as a non-regression gate ("not worse") on every milestone 2 wave. Gate met on the reference frame: default W322 MAE 17.2763 <= 22 (SHA ee1c157c…, FULL 13 268 208; TOP band 2 127 943/27.71); scene2 N63 25.3209 (gap +3.32, unchanged since W322). Remaining: parity on other scenes/levels, residual content (EMIT7 38.3%, walls 30.9%, floor 14.7%, type7 9.7%, overlay 6.2%), XL mechanism bodies (4f10b8, 4f3c2c, 4f6548, 5048fc/qsort, 4ed638, 5026ec, 4d5744/4d4a6c, 41cfb4), few script cases + dialogue text, actor AI/collision semantics, audio device output, full 15-level run. ETA shifted from 2026-12-30..2027-01-05: pools 103–120 produced no promotion because the dominant residual (EMIT7+TYPE7, 48%/40%) needs either the asset bridge (static NE so far) or the runtime capture route (works on the workstation host: Wine32 + GDB over ssh) |
| 1-M2 | **The engine works as a whole** (functional completeness) — *active* | **in progress** | ~60% | 2027-01-10 | medium | Acceptance: end-to-end deterministic run (title -> menu -> difficulty -> intro -> New Game -> gameplay screen -> movement -> interaction -> inventory -> save/load round-trip -> level transition -> exit), state hashes + behavioural oracle comparison, not pixels. Closed pools 121–134 (56 waves): functional coverage audit + prioritized backlog, first functional gaps, FIX pool 126 (53 findings from a review of 160 anchors), 8 mechanism pools (RE audit of the P1 remainders with the decompiled function corpus → 2 additive opt-in Go mechanism waves with tests + golden + non-regression gate → QA/RE verdict and closure). Registry ANCHOR-GAPS top-30: 8 IMPL (26.7%), 20 PARTIAL (66.7%), 2 DOC-ONLY (6.7%). Known gaps: gameplay_stub (W19 placeholder), menu screens as action codes only (W14), combat kind 2, audio output to device not wired, no full playthrough; deferred XL bodies listed above |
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

**Project overall: ~7%** of the estimated workload. **Optimistic finish of the
whole list: ~2027-03**; the dates after 2027-01-21 are planning estimates, not
commitments.

## How the numbers are made

* **Done %** of milestone 1 = weighted sum of the engine blocks above; the
  weights are the estimated effort share of each block. The gate (MAE <= 22 on
  the reference frame) is measured; the other percentages are estimates backed
  by the measured anchors listed in the block table. The milestone 2 “done %”
  is an estimate: 14 closed pools (121–134), the ANCHOR-GAPS registry
  (8 IMPL / 20 PARTIAL / 2 DOC-ONLY of 30 tracked anchors), 53 closed fix
  findings and 8 mechanism pools with tests, goldens and QA verdicts.
* **ETA** counts from 2026-12-30 and assumes the current pace (~80 min per
  4-wave pool, two agents: Go/runtime stream + RE stream, both reading the
  decompiled function corpus; the QA/RE closure of every wave re-checks the
  formulas against the corpus) and no blocking RE dead ends. The current
  stream is milestone 2 mechanisms: each pool reads the top P1 remainders and
  lands two opt-in Go mechanism waves; XL bodies (4f10b8, 4f3c2c, 4f6548,
  5048fc/qsort, 4ed638, 5026ec, 4d5744/4d4a6c, 41cfb4) are the backlog of the
  next mechanism pools.
* **Project overall** weights each milestone by its estimated effort (in days):
  1 — 5, 1-M2 — 1.5, 2 — 4, 3 — 2.5, 4 — 5, 5 — 3, 6 — 3, 7 — 7, 8 — 1.5,
  9 — 8, 10 — 6, 11 — 20; total ~66.5 days; M1 0.81 × 5 = 4.05 d, M2
  0.60 × 1.5 = 0.9 d => 4.95 done => ~7%.
