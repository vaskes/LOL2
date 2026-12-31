# PROGRESS — readiness, status and estimates

Snapshot: **2026-12-31 03:50 MSK** (DS: pool 144 (G1 actors) ACTIVE — W585 and W586 DONE (F-4365 / F-4375), W587–W588 PENDING; qwen: QP5 audio CLOSED, **QP20 Script VM ACTIVE** (QW077–QW080 PENDING); last full go-test accept 1 675 pass / 0 fail / 0 skip. **Seven plans fixed ahead:** **GAMEPLAY-PLAN** (DS) — pools 144–154 / W585–W628; **RENDER-PLAN** (DS) — pools 155–167 / W629–W680 (8 render remainder pieces + other scenes and 15 levels, MAE ≤ 22 on frame06 and scene2; starts after pool 154); **PIXEL-PLAN** (DS) — pools 168–175 / W681–W712 (pixel identity = byte-exact SHA match, MAE 0.0, on frame06, scene2, L1_DC states and all 15 levels; starts after pool 167); **SCRIPT-PLAN** (qwen) — pools QP20–QP22 / QW077–QW088 (active); **AUDIO-PLAN** (qwen) — pools QP6–QP11 / QW021–QW044; **FRONTEND-PLAN** (qwen) — pools QP12–QP16 / QW045–QW064; **DATA-PLAN** (qwen) — pools QP17–QP19 / QW065–QW076). **Honest correction (31.12):** «Reference frame render (gate) — 100%» means ONE reference frame of ONE level (L1 frame06, W322: MAE 17.28 ≤ 22), not full-game pixel identity — the priority was switched from pixel identity to engine completeness; the full pixel-identity plan is PIXEL-PLAN. **QFIX documentation debt** is tracked in the TODO block below.
Everything here is the project's own work; no game data is in this repository.

**In one line:** pixel parity (milestone 1) is paused — the priority was switched from pixel identity to engine completeness; the gate is passed for ONE reference frame of ONE level only (L1 frame06, MAE 17.28 ≤ 22), not for the whole game. The active work is milestone 2 — making the engine work as a whole: DS runs the Gameplay block (pool 144 active) and will then run the Render block (RENDER-PLAN, 155–167) and the Pixel-identity block (PIXEL-PLAN, 168–175); qwen runs the Script VM block (QP20 active) and then audio, front-end (menu/title/difficulty/intro) and data/formats coverage. All blocks are planned ahead as pools and waves.

## Progress

| # | Milestone | Status | Done | ETA | Confidence | What is left |
|---|---|---|---:|---|---|---|
| 1 | **Own game engine** — pixel parity | paused at plateau (priority switched from pixel identity to engine completeness); fully planned | ~81% (includes the single-frame gate as the 30% block — see honest note below) | after pool 167 | medium-low | Gate met only on **ONE reference frame** (L1 frame06: MAE 17.28 ≤ 22) — **not** full pixel identity; scene 2 at 25.32 (gap +3.32). Paused since W322, kept as a non-regression gate on every milestone-2 wave. Left: 8 render-remainder pieces + other scenes and 15 levels (**docs/RENDER-PLAN.md, DS pools 155–167, W629–W680**, MAE ≤ 22) → then **docs/PIXEL-PLAN.md, DS pools 168–175 (W681–W712)**: pixel identity = byte-exact SHA match, MAE 0.0, on frame06, scene2, L1_DC states and all 15 levels (honest NE where unreachable), strict promotion W300 |
| 1-M2 | **The engine works as a whole** — functional completeness | in progress | ~62% | 2027-01-12 | medium | End-to-end deterministic run with state hashes. Renderer mechanisms (pools 121–143) + Gameplay block (pools 144–154, pool 144 active) + Script VM block (QP20–QP22) + Audio block (QP6–QP11) + Front-end (QP12–QP16) + Data (QP17–QP19) + Render block (155–167) + Pixel-identity block (168–175). 8 of 30 tracked renderer pieces implemented, 18 partial, 2 notes only, 2 in the last slice |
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

| Engine block | Weight | Done | Subtasks (DS / qwen) | Basis |
|---|---:|---:|---|---|
| Reference frame render — **gate on ONE reference frame (L1 frame06, W322)** | 30% | **gate: 1 frame of 1 level (MAE 17.28 ≤ 22, W322); full pixel identity NOT achieved** | DS: render mechanism pools 121–143 (gate only); then RENDER-PLAN 155–167 → **PIXEL-PLAN 168–175 (W681–W712): pixel identity exact (SHA match, MAE 0.0) on frame06/scene2 and 15 levels** | MAE 17.28 <= 22, W322 — **one reference frame only**; pixel identity priority was deferred to engine completeness; exact is the goal of PIXEL-PLAN (with honest NE where unreachable) |
| Render residual + other scenes/levels | 15% | ~50% | **DS: RENDER-PLAN, pools 155–167 (13 pools, 52 waves W629–W680) planned; starts after pool 154 (G11)** | scene 2 at 25.32 vs 22; overlay layer matches exactly; residual content attributed (spans 38%, walls 31%, floor 15%, type7 10%, overlay 6%); plan covers 8 remainder pieces (clip bodies, wall driver, floor driver, light, span render, qsort + F-4291, element dispatch, camera emitter) + new reference scenes and 15 levels |
| Data and formats (MIX, LCW, VQA, levels, TE/ODF, text, items, saves, audio bank) | 15% | ~95% | **qwen: DATA-PLAN, pools QP17–QP19 (QW065–QW076) planned (audit of 88 archives + `lol2 dataaudit` + gap closure)** | 88 archives, 237/237 title frames (MAE 0.0), 15 levels, 170 items, 404 speech cues; native .SAVEGAME stays in DS G10, audio formats in qwen AUDIO-PLAN |
| Script VM | 10% | ~98% | **qwen: SCRIPT-PLAN, QP20 ACTIVE (QW077–QW080), QP21–QP22 planned (QW081–QW088)**; DS: script effects pool G7 (remove/move runtime) | 32 opcodes, 173 cases, 169 implemented, 4 missing (0x0E timer arm5/6, 0x16, 0xC9, 0xD1 — W64 closed them from community docs, to be confirmed in corpus A or marked honest NE); manifest 37 vs 32 (0x00/0x0b/0xc8/0xcd/0xf0); all 15 levels; 60 Hz |
| Gameplay (motion, collision, combat, use, vitals, inventory, dialogs, transitions, save/load, actors) | 15% | ~75% | **DS: GAMEPLAY-PLAN, pools 144–154 (11 pools, 44 waves W585–W628); pool 144 (G1 actors) ACTIVE — W585 REA audit accepted (F-4365), W586–W588 PENDING** | 1 570 tests green; pool 143 closed (camera emitter slice, RNG helper 0x4eaf98); pool 144 W585 audit done (POOL144-BACKLOG: 0x45c1f0 remainder, 0x41cfb4 solver, 0x46a04c rest); G-plan adopted 31.12: audit-first pools for actors G1–G2, player motion/region G3, use/ODF G4, inventory G5, combat G6, script effects G7, dialogs G8, vitals/XP G9, saves/transitions G10, 15-level self-play G11 |
| Menu / title / difficulty / intro | 5% | ~90% | **qwen: FRONTEND-PLAN, pools QP12–QP16 (QW045–QW064) planned (state machine, menu action wrapper, Options/Help/Extras/Save-Load screens, mouse, E2E)** | title, menu, difficulty, intro cutscene (3 576 frames, 15 fps) — screens render, but menu items do nothing yet (no code wrapper, no single title→menu→difficulty→intro→gameplay flow) |
| Audio | 5% | ~55% | **qwen: AUDIO-PLAN, QP5 CLOSED (QW017–QW020 DONE/accepted, QW020 pool closure accepted), QP6–QP11 planned (QW021–QW044) — run after the Script VM block** | PCM core, mixer, runtime, WAV read/write, mixdown + CLI, runtime control, pump to sink; device sink wired; 1 675 tests pass; plan QP6–QP11 adopted 31.12: PE voice engine, music formats/render, music manager + buses, internal/audiogame session, volumes, PE trace |
| End-to-end run of all 15 levels | 5% | ~20% | DS: pool 154 (G11) | only a short level chain (L1→L3→L4) is checked by the bot; full 15-level self-play planned in G11 |

**Honest note (31.12.2026).** The 30% block «Reference frame render (gate)» is credited as passed only because the W322 gate frame (L1 frame06: MAE 17.2763125 ≤ 22; FULL 13 268 208, TOP 2 127 943) matches the oracle. That is **ONE reference frame of ONE level out of 15** — not full pixel identity. The priority was switched from pixel identity to engine completeness (milestone 2), so the rest of the scenes and levels were not brought to parity. The full path to 100% is planned: **RENDER-PLAN** (pools 155–167: residual render + scene harness + ≥ 6 reference scenes + 15-level baseline + MAE ≤ 22 on frame06 and scene2) → **PIXEL-PLAN** (pools 168–175, W681–W712: pixel identity — byte-exact frame SHA match / MAE 0.0 — on frame06, scene2, L1_DC full states and all 15 levels, honest NE for what cannot be captured).

## Subtask tracks (DS and qwen) — for 12h checkpoints

Sources of truth: docs/TASK-POOL.md (DS), docs/QTASK-POOL.md (qwen branch), plans docs/GAMEPLAY-PLAN.md + docs/RENDER-PLAN.md + docs/PIXEL-PLAN.md (DS), docs/SCRIPT-PLAN.md + docs/AUDIO-PLAN.md + docs/FRONTEND-PLAN.md + docs/DATA-PLAN.md (qwen); documentation debt TODO: docs/QFIX-TODO.md. Refreshed with every snapshot; child tasks are listed in docs/re/GAMEPLAY-CHILDREN.md + docs/re/RENDER-CHILDREN.md + docs/re/PIXEL-CHILDREN.md (DS) and docs/QSTATE.md (qwen).

**DS track — plan docs/GAMEPLAY-PLAN.md (pools 144–154)**

| Pool | Waves | Theme | Status at snapshot |
|---|---|---|---|
| 143 (pre-plan) | W581–W584 | M2 mechanisms: camera emitter 0x4d5744 slice, RNG helper 0x4eaf98, closure | CLOSED — W581–W584 DONE (accepted) |
| 144 — G1 (active) | W585–W588 | Actors: motion, animation, states (0x45c1f0 remainder, 0x41cfb4 solver, 0x46a04c rest) | W585 DONE (accepted; REA audit, POOL144-BACKLOG, F-4365); W586 DONE (Go p1, F-4375; in review on main `bac695e`); W587–W588 PENDING |
| 145 — G2 | W589–W592 | Actors: AI, X/Y/heading writer, path planner | planned |
| 146 — G3 | W593–W596 | Player: motion, collision, region, event→VM | planned |
| 147 — G4 | W597–W600 | Use/world: doors, chests, switches, ODF links, effects | planned |
| 148 — G5 | W601–W604 | Inventory: starter kit, pickup/drop, equip, item effects | planned |
| 149 — G6 | W605–W608 | Combat: damage descriptors, actor HP, player-strike | planned |
| 150 — G7 | W609–W612 | Script world effects: remove/move runtime, spawn, rooms | planned |
| 151 — G8 | W613–W616 | Dialogs/NPC/speech: talk opcode, window, speech cue | planned |
| 152 — G9 | W617–W620 | Vitals, XP, level-up, death, economy | planned |
| 153 — G10 | W621–W624 | Transitions and saves: native .SAVEGAME, flags, victory | planned |
| 154 — G11 | W625–W628 | End-to-end self-play of 15 levels + gameplay block closure | planned |

DS child tasks: 0 (journal empty). Each pool is 4 waves: audit (RE, code-0) → Go #1 → Go #2 → QA/verdict + closure.

**DS track — next block after pool 154: plan docs/RENDER-PLAN.md (pools 155–167, waves W629–W680) — "Render residual + other scenes/levels"**

| Pool | Waves | Theme | Status at snapshot |
|---|---|---|---|
| 155 — R1 | W629–W632 | Scenes, oracle reference frames, scene harness, baseline of 15 levels | planned (starts after pool 154) |
| 156 — R2 | W633–W636 | 0x5048fc qsort remainder + OPEN F-4291 (ascending vs descending) | planned |
| 157 — R3 | W637–W640 | 0x4ed638 clip bodies: 4FA684 (183) + 4FB920 (297) | planned |
| 158 — R4 | W641–W644 | 0x4ed638 clip bodies: 4FAA10 (241) + 4F83A0 (192) + clip closure | planned |
| 159 — R5 | W645–W648 | 0x4f3c2c wall driver: case1 778–1031 + case2 1032–1290 | planned |
| 160 — R6 | W649–W652 | 0x4f3c2c wall driver: case4 + case6 + clip 322–543 + rowadv | planned |
| 161 — R7 | W653–W656 | 0x4f6548 floor driver: x87 clamp + stride-epilogue + 4f752c | planned |
| 162 — R8 | W657–W660 | 0x4f10b8 span render: slice 1 | planned |
| 163 — R9 | W661–W664 | 0x4f10b8 span render: slice 2 + closure | planned |
| 164 — R10 | W665–W668 | 0x4d4a6c per-vertex light remainder + 0x4f8744 ring256 | planned |
| 165 — R11 | W669–W672 | 0x4d5744 camera emitter remainder 141–570 + tail 571–623 | planned |
| 166 — R12 | W673–W676 | 0x5026ec element dispatch remainder (wrappers/cache/LRU/allocators/crop/emitter) | planned |
| 167 — R13 | W677–W680 | Final: parity ≤ 22 (frame06 + scene2), scenes/15 levels, DoD, block closure | planned |

Render block acceptance (DoD in docs/RENDER-PLAN.md §1): 8 backlog pieces closed (IMPL/PARTIAL/NE), F-4291 resolved, frame06 MAE ≤ 22 (already 17.28) and scene2 MAE ≤ 22 (now 25.32, gap +3.32), ≥ 6 reference scenes measured, 15 levels baseline or honest NE, deterministic scene harness, non-regression gate kept, strict promotion W300, FINDINGS range F-4796..F-5315 (pool 155 = F-4796..F-4835 … pool 167 = F-5276..F-5315).

**DS track — after the Render block: plan docs/PIXEL-PLAN.md (pools 168–175, waves W681–W712) — "Pixel identity (M1)"**

| Pool | Waves | Theme | Status at snapshot |
|---|---|---|---|
| 168 — P1 | W681–W684 | Protocol & inventory of exact matches; frame-SHA/MAE harness; oracle campaign; matrix docs/re/PIXEL-MATRIX.md over 15 levels | planned (starts after pool 167) |
| 169 — P2 | W685–W688 | frame06 (L1) residual → exact: MAE 17.2763125 → 0.0 (EMIT7/classes/zones, opt-in fixes, strict promotion) | planned |
| 170 — P3 | W689–W692 | scene2 N63 residual → exact: MAE 25.320852864583 → 0.0 | planned |
| 171 — P4 | W693–W696 | L1_DC full coverage: spawn + motion + actions + HUD — exact/NE | planned |
| 172 — P5 | W697–W700 | L3_DH, L4_HJ, L5_HC — exact/NE | planned |
| 173 — P6 | W701–W704 | L7_DH, L8_SJ, L9_DR, L10_DC — exact/NE | planned |
| 174 — P7 | W705–W708 | L12_CM, L13_RC, L14_HT, L16_CA, L17_HC, L19_BC, L20_BB — exact/NE | planned |
| 175 — P8 | W709–W712 | Animations/transitions/HUD states on all levels; full 15-level run; block closure M1 | planned |

Pixel-identity block acceptance (DoD in docs/PIXEL-PLAN.md §1): pixel identity = byte-exact frame match to the oracle (SHA-256 RGB 640×400 equal, MAE 0.0); frame06 and scene2 exact or honest NE per class; L1_DC spawn/motion/actions/HUD exact or NE; all 15 levels ≥ 3 reference scenes each — exact or honest NE; frame-stepped SHA chains (W290 walk N1..111 method extended to 15 levels); HUD/overlay states; deterministic harness; non-regression gate kept; strict promotion W300; FINDINGS range F-5316..F-5635 (pool 168 = F-5316..F-5355 … pool 175 = F-5596..F-5635); child journal docs/re/PIXEL-CHILDREN.md.

**qwen track — plans docs/SCRIPT-PLAN.md (QP20–QP22, runs right after QP5), then docs/AUDIO-PLAN.md (QP6–QP11), docs/FRONTEND-PLAN.md (QP12–QP16), docs/DATA-PLAN.md (QP17–QP19)**

| Pool | Waves | Theme | Status at snapshot |
|---|---|---|---|
| QP5 (closed) | QW017–QW020 | Mixdown to WAV, runtime control, pump to sink | CLOSED — QW017–QW020 DONE, QW020 closure accepted (1 675 tests pass / 0 fail / 0 skip) |
| QP20 (active) | QW077–QW080 | Script VM S-1 (RE, code-0): opcode dispatcher + handler VA map (QW077); bodies 0x0E arm5/6 + RNG 0x12415C and 0xC9 + 0x64C48 (QW078); bodies 0x16 (0x61190/0xE3D2C) and 0xD1 (0x6583C) (QW079); verdict + closure (QW080) | ACTIVE — QW077–QW080 PENDING; qwen's zone temporarily includes internal/script/**, cmd/lol2/script*.go, cmd/lol2/w63_test.go (docs/SCRIPT-PLAN.md §5) |
| QP21 | QW081–QW084 | Script VM S-2 (Go): 0x0E, 0xC9, 0x16 + 0xD1 by confirmed corpus A semantics, verdict, closure | planned (after QP20) |
| QP22 | QW085–QW088 | Script VM S-3: manifest 37 vs 32 (0x00/0x0b/0xc8/0xcd/0xf0), coverage run over 15 levels, block closure, internal/script returned to DS | planned |
| QP6 | QW021–QW024 | PE voice engine: slots/priorities/triggers, speech engine | planned (starts after QP22) |
| QP7 | QW025–QW028 | Music: DMUSIC.MIX/XMI/AUD/Bnk formats, sampler render | planned |
| QP8 | QW029–QW032 | Music manager + mix buses (music/voice/sfx) | planned |
| QP9 | QW033–QW036 | internal/audiogame session + wiring contract for DS | planned |
| QP10 | QW037–QW040 | Volumes, options, robustness | planned |
| QP11 | QW041–QW044 | PE trace diff + audio DoD close (M16) | planned |

**qwen track (after audio) — plan docs/FRONTEND-PLAN.md (pools QP12–QP16, waves QW045–QW064) and docs/DATA-PLAN.md (pools QP17–QP19, waves QW065–QW076)**

| Pool | Waves | Theme | Status at snapshot |
|---|---|---|---|
| QP12 — FE-1 | QW045–QW048 | Front-end state machine and working menu wrapper: RE boot/menu dispatch → `internal/frontend` → `cmd/lol2/frontend` (title→menu→difficulty→intro→gameplay) | planned (starts after QP11) |
| QP13 — FE-2 | QW049–QW052 | Options screen (RE → render/nav → apply settings; volumes → audio runtime) | planned |
| QP14 — FE-3 | QW053–QW056 | Help (helptext.trr) + Extras/credits (credits.trr) | planned |
| QP15 — FE-4 | QW057–QW060 | Save/Load/Delete/Autosave slot screens + save-API calls (W54 envelope) | planned |
| QP16 — FE-5 | QW061–QW064 | Mouse input, end-to-end scenario, front-end block closure | planned |
| QP17 — DF-1 | QW065–QW068 | Data audit of 88 archives/formats → DATA-BACKLOG + `lol2 dataaudit` + gap #1 | planned |
| QP18 — DF-2 | QW069–QW072 | Format gap closure (VQA/levels/TE-ODF/TRR/items per backlog) | planned |
| QP19 — DF-3 | QW073–QW076 | Final verification, DATA-COVERAGE.md + DATA-INVENTORY, block closure | planned |

qwen child tasks: 0.

## TODO — QFIX: documentation correction debt

**Status: OPEN / TODO** (not a pool; recorded by the architect 31.12.2026 on the operator's instruction; tracked in the repo as docs/QFIX-TODO.md).

**What it is.** A single task for fixing accumulated documentation debt: stale numbers, wrong/overstated declarations (like the «Reference frame render — 100%» row, corrected in this snapshot), duplicated status tables drifting apart between docs, and leftover QFIX marks after the QFIX track was stopped on 30.12 16:05 (its Q-corpus merged into main as 21ff589).

**Examples of the debt (not exhaustive):**
- Public PROGRESS.md: «Reference frame render (gate) — 100%» was true only for one reference frame of one level (frame06, W322) — fixed in this snapshot; full pixel identity is PIXEL-PLAN.
- Counters of waves/FINDINGS/tests, PAUSED/100% declarations and references to old plans inside docs/STATE.md, docs/PROGRESS.md and old reports.
- Duplicated status tables between docs/TASK-POOL.md, docs/QTASK-POOL.md, docs/STATE.md, docs/QSTATE.md and PROGRESS.md — need one source of truth and a cross-check.
- Leftover QFIX notes/headers in older sections.

**Planned work when a slot is assigned by the architect:** (1) inventory contradictions with a checker script (counts / F-numbers / pool statuses / file references); (2) fix current doc sections without rewriting history; (3) report «was → became» and what remains.

## Speed

| Last 7 days (24.12 -> 31.12) | Total |
|---|---:|
| Waves | 601 wave commits (632 wave spec files; 434 DONE rows in the task pool) |
| Commits | 1 096 |
| Findings recorded | 4 365 (F-4365), FINDINGS-Q Q267 |
| Go code | 96 671 lines, 20 packages |
| Go tests | 102 460 lines, 1 562 test functions |
| Time per wave | 18.5 min |

## What is left in the engine

- **The renderer is only half mapped — and the «100%» gate is one frame of one level.** The W322 gate (MAE 17.2763125 ≤ 22) matches ONE reference frame (L1 frame06). Of 30 tracked pieces, 8 are done, 18 are partial, 2 are notes only, 2 in the last slice. Renderer remainder (8 backlog pieces: clip bodies, wall driver, floor driver, light, span render, qsort + OPEN F-4291, element dispatch, camera emitter) is planned as **docs/RENDER-PLAN.md — DS pools 155–167 (W629–W680)**, starting after pool 154; full pixel identity (byte-exact SHA match, MAE 0.0) on frame06, scene2 and all 15 levels is planned as **docs/PIXEL-PLAN.md — DS pools 168–175 (W681–W712)**, starting after pool 167.
- **Other scenes are not measured yet — planned.** The walked scene 2 sits at 25.32 against the target 22; other levels and the HUD states have no measurement yet. RENDER-PLAN pool 155 adds ≥ 4 new reference scenes (≥ 6 total) + baseline for all 15 levels (or honest NE); final pool 167 requires MAE ≤ 22 on frame06 and scene2 under strict promotion W300; PIXEL-PLAN 168–175 then brings frame06/scene2 and all 15 levels to exact (SHA match, MAE 0.0) or honest NE.
- **Script:** 32 opcodes / 173 cases / 169 implemented, 4 missing (0x0E timer arm5/6, 0x16 audio request, 0xC9 random local byte, 0xD1 region move). W64 closed them from community docs; **qwen SCRIPT-PLAN (QP20–QP22, QW077–QW088)** must confirm them in corpus A or mark honest NE, resolve manifest 37 vs 32 (0x00/0x0b/0xc8/0xcd/0xf0), run coverage on all 15 levels and return internal/script to DS; the mapping from scripts to dialogue text is still missing.
- **Gameplay (pools 144–154; pool 144 active):** actor motion/pathfinding/collision are parts + hypotheses (G1–G2); use/dialog paths are no-ops (G4, G8); combat is calibrated only, actor HP not decoded (G6); inventory has no starter kit or pickup yet (G5); native saves are not implemented (G10); only 3 of 15 levels are covered by the self-play chain (G11). W585 (pool 144) audit done; W586–W588 pending.
- **Audio (planned: QP6–QP11, after Script VM block):** decoding, mixing, runtime control and pump to sink work (QP5 closed, 19 audio waves accepted), device sink wired; PE voice policy, music formats (XMI/AUD/BNK), music manager, game wiring, volumes and the PE trace are QP6–QP11.
- **Front-end (planned: QP12–QP16, qwen):** the title, main menu, difficulty screen and intro cutscene render correctly, but menu items are visual only — they log an action instead of calling game code; there is no single title→menu→difficulty→intro→gameplay flow, and Options/Help/Extras/Save-Load screens and mouse input are missing.
- **Data and formats (planned: QP17–QP19, qwen):** decoders exist for MIX/LCW/VQA/levels/TE-ODF/text/items; what is missing is a full-corpus coverage audit (all 88 archives, every VQA/level/TRR occurrence), a machine-readable `lol2 dataaudit` report, and closure of whatever gaps it finds.
- **Whole-game run:** the bot checks only a short level chain; there is no full playthrough of the 15 levels and no save/load round-trip parity yet.
- **Runtime capture** works (Wine32 + GDB on the workstation host) and stays the fallback for anything that cannot be read statically.

**Project overall: ~7%** of the estimated workload; optimistic finish of the whole list: ~2027-03. The gate numbers are measured; the percentages are estimates.
