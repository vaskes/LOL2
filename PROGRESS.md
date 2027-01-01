# PROGRESS — readiness, status and estimates

Snapshot: **2027-01-01 14:45 MSK** (DS: **pool 153 (G10 transitions and saves) CLOSED** — W621, W621-child1 AUDIO-WIRE, W622, W623, W624 accepted (40 of 44 gameplay plan waves W585–W624 plus the child wave; FINDINGS F-4526..F-4765); **pool 154 (G11 self-play) ⛔ DEFERRED by the operator 01.01.2027 and SKIPPED** — a deferred pool is not a blocker, pools continue down the list; **pool 155 (R1 — scenes, oracle reference frames, scene harness, 15-level baseline; docs/RENDER-PLAN.md) ACTIVE** — W629 in work, W630–W632 PENDING; qwen: **QP6–QP11 audio block CLOSED (QW021–QW044, 24/24 waves)** — DoD M16 8/8, point 8 (wiring the audio into the game) delivered by DS W621-child1 AUDIO-WIRE; **QP12–QP15 CLOSED** (QW045–QW060: front-end state machine + menu wrapper, Options screen + settings apply, Help + Extras/credits, Save/Load/Delete/Autosave); **QP16 front-end FE-5 ACTIVE** (QW061 RE mouse/clicks and title/intro skip in work; QW062 mouse in the window, QW063 end-to-end `--e2e`, QW064 closure of the front-end block); **QW027-child1 (FM/BNK synthesis of XMI) DEFERRED** by the operator until asset conversion; last full go-test accept 1 923 pass / 0 fail / 0 skip (QW059). **Seven plans fixed ahead:** **GAMEPLAY-PLAN** (DS) — pools 144–154 / W585–W628 (154 deferred, skipped); **RENDER-PLAN** (DS) — pools 155–167 / W629–W680 (8 render remainder pieces + other scenes and 15 levels, MAE ≤ 22 on frame06 and scene2); **PIXEL-PLAN** (DS) — pools 168–175 / W681–W712 (pixel identity = byte-exact SHA match, MAE 0.0, on frame06, scene2, L1_DC states and all 15 levels; starts after pool 167); **SCRIPT-PLAN** (qwen) — pools QP20–QP22 / QW077–QW088 (CLOSED, 12/12); **AUDIO-PLAN** (qwen) — pools QP6–QP11 / QW021–QW044 (CLOSED); **FRONTEND-PLAN** (qwen) — pools QP12–QP16 / QW045–QW064 (QP12–QP15 closed, QP16 active); **DATA-PLAN** (qwen) — pools QP17–QP19 / QW065–QW076 (after QP16). FINDINGS last **F-4765**; FINDINGS-Q last **Q317** (next free Q318). **Honest correction (31.12):** «Reference frame render (gate) — 100%» means ONE reference frame of ONE level (L1 frame06, W322: MAE 17.28 ≤ 22), not full-game pixel identity — the priority was switched from pixel identity to engine completeness; the full pixel-identity plan is PIXEL-PLAN. **QFIX documentation debt** is tracked in the TODO block below.
Everything here is the project's own work; no game data is in this repository.

**In one line:** pixel parity (milestone 1) is paused — the priority was switched from pixel identity to engine completeness; the gate is passed for ONE reference frame of ONE level only (L1 frame06, MAE 17.28 ≤ 22), not for the whole game. The active work is milestone 2 — making the engine work as a whole: DS has CLOSED the whole Gameplay block (pools 144–153, G1–G10, 40 of 44 plan waves W585–W624 plus the child wave AUDIO-WIRE; pool 154 G11 self-play is deferred and skipped) and is now on the Render block (RENDER-PLAN — pool 155 R1 ACTIVE, W629 in work), with the Pixel-identity block (PIXEL-PLAN, 168–175) after it; qwen has closed the Script VM block (QP20–QP22), the whole Audio block (QP6–QP11 — M16 8/8 after DS W621-child1 AUDIO-WIRE) and front-end pools QP12–QP15 (menu wrapper, Options, Help/Extras, Save/Load), and is now on QP16 (mouse, end-to-end E2E, front-end closure), with Data (QP17–QP19) after it. All blocks are planned ahead as pools and waves.


## Changes since the previous snapshot (03:25 → 14:45 MSK, 01.01.2027)

- **DS pool 153 (G10 transitions and saves) CLOSED — the whole Gameplay block is closed:** W621-child1 AUDIO-WIRE (8e5caab; step 0 merged the qwen branch into main — internal/audiogame, commit 4bec97f; fix commits 649ba94, 7ccdef4) → W622 opt-in native .SAVEGAME header (74d4891) → W623 opt-in savegame.end 0x4A189C (9e194d9) → W624 QA/RE verdict + pool closure (9c5e119: QA 394 checks, extended smoke 64+2, regress W322/W290 4/4). FINDINGS F-4746..F-4765 (total 4765).
- **Pool 154 (G11, W625–W628, 15-level self-play) stays ⛔ DEFERRED — and is skipped, not a blocker** (operator decision 01.01.2027: «a deferred pool is not a blocker»): DS continued down the list — **pool 155 (R1, W629–W632, docs/RENDER-PLAN.md) announced ACTIVE** (docs-only commit 468bf76) and **W629 is in work** in a fresh session; pools 156–167 follow as each pool closes.
- **qwen: QP13, QP14, QP15 CLOSED; QP16 ACTIVE.** QP13 (QW049–QW052, Options screen — QW050 model/render/navigation, QW051 applying settings to the port, 1 876 pass) → QP14 (QW053–QW056, Help + Extras/credits) → QP15 (QW057–QW060, Save/Load/Delete/Autosave: slot screen, 795 lines + 10 skip-free tests, calls to the save API — W54 envelope) → **QP16 announced ACTIVE** (dbb6662): QW061 RE mouse/clicks + title/intro skip (in work), QW062 mouse in the frontend window, QW063 end-to-end `lol2 frontend --e2e`, QW064 closure of the front-end block.
- **Architect decisions recorded (docs/QSTATE.md, qwen commit a537564):** M1 — the enabled set of the boot menu follows the original enabled flags (Save + Resume enabled at boot; Load/Delete only when the slot directory is non-empty; Load Auto only when the autosave file exists) — code change in a child task; M7 — canonical INI section is `[Volume]` (the reader also accepts `[Audio]`, the writer emits `[Volume]`); save-on-exit (facade 0x470e56) — confirmed D6, not added.
- **QW059 review incident:** the first automatic review of 4a491cc rejected on one failing test — TestQW043SmokeBudgetResources, a timing-sensitive 60 Hz render-cost budget from an earlier audio pool that the wave did not touch; a manual review rerun passed: **1 923 pass / 0 fail / 0 skip**, accepted.
- **Honest note:** audio DoD M16 is now 8/8 — point 8 (wiring the audio into the game) came with W621-child1 AUDIO-WIRE on the DS side.

## Progress

| # | Milestone | Status | Done | ETA | Confidence | What is left |
|---|---|---|---:|---|---|---|
| 1 | **Own game engine** — pixel parity | paused at plateau (priority switched from pixel identity to engine completeness); fully planned | ~83% (includes the single-frame gate as the 30% block — see honest note below) | after pool 167 | medium-low | Gate met only on **ONE reference frame** (L1 frame06: MAE 17.28 ≤ 22) — **not** full pixel identity; scene 2 at 25.32 (gap +3.32). Paused since W322, kept as a non-regression gate on every milestone-2 wave. Left: 8 render-remainder pieces + other scenes and 15 levels (**docs/RENDER-PLAN.md, DS pools 155–167, W629–W680**, MAE ≤ 22) → then **docs/PIXEL-PLAN.md, DS pools 168–175 (W681–W712)**: pixel identity = byte-exact SHA match, MAE 0.0, on frame06, scene2, L1_DC states and all 15 levels (honest NE where unreachable), strict promotion W300 |
| 1-M2 | **The engine works as a whole** — functional completeness | in progress | ~70% | 2027-01-10 | medium | End-to-end deterministic run with state hashes. Renderer mechanisms (pools 121–143) + Gameplay block (pools 144–153: 144–153 CLOSED — G1–G10, 40/44 waves, incl. W621-child1 AUDIO-WIRE; pool 154 G11 deferred and skipped) + Script VM block (QP20–QP22, CLOSED) + Audio block (QP6–QP11, CLOSED — M16 8/8) + Front-end (QP12–QP16: QP12–QP15 CLOSED, QP16 ACTIVE — QW061 in work) + Data (QP17–QP19, after QP16) + Render block (155–167: pool 155 R1 ACTIVE) + Pixel-identity block (168–175). 8 of 30 tracked renderer pieces implemented, 18 partial, 2 notes only, 2 in the last slice |
| 2 | Assets extraction and decomposition in the original file formats | not started | 0% | 2027-01-02 | medium | All containers unpacked into per-asset files of the original formats |
| 3 | Engine runs on the decomposed assets (ours) | not started | 0% | 2027-01-05 | medium | Engine switched to the decomposed tree, byte-identical output |
| 4 | Assets conversion to modern file formats | not started | 0% | 2027-01-07 | medium | PNG / WAV / JSON / Lua tree |
| 4.1 | in-game music | not started | 0% | 2027-01-04 | medium | WAV, one file per track. Engine side (music formats XMI/AUD/BNK, sampler render, MusicManager, mix buses, volumes) is CLOSED — qwen AUDIO-PLAN pools QP7–QP8 + QP10 (QW025–QW044); the mass conversion of every track into the WAV asset tree is not pooled yet |
| 4.2 | in-game SFX | not started | 0% | 2027-01-04 | medium | WAV, one file per sound. Engine side (PE voice pool, SFX with PE params) is CLOSED — qwen AUDIO-PLAN pool QP6 (QW021–QW024); the mass conversion of every sound is not pooled yet |
| 4.3 | actors' voice | not started | 0% | 2027-01-05 | medium | WAV, one file per line. Engine side (SpeechEngine, W82 speech clips) is CLOSED — qwen AUDIO-PLAN pool QP6 (QW023); the mass conversion of every line is not pooled yet |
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
| Render residual + other scenes/levels | 15% | ~50% | **DS: RENDER-PLAN, pools 155–167 (13 pools, 52 waves W629–W680) — ACTIVE since 01.01.2027: pool 155 (R1) in work (W629); pool 154 (G11) is deferred and skipped** | scene 2 at 25.32 vs 22; overlay layer matches exactly; residual content attributed (spans 38%, walls 31%, floor 15%, type7 10%, overlay 6%); plan covers 8 remainder pieces (clip bodies, wall driver, floor driver, light, span render, qsort + F-4291, element dispatch, camera emitter) + new reference scenes and 15 levels |
| Data and formats (MIX, LCW, VQA, levels, TE/ODF, text, items, saves, audio bank) | 15% | ~95% | **qwen: DATA-PLAN, pools QP17–QP19 (QW065–QW076) planned (audit of 88 archives + `lol2 dataaudit` + gap closure)** | 88 archives, 237/237 title frames (MAE 0.0), 15 levels, 170 items, 404 speech cues; native .SAVEGAME stays in DS G10, audio formats in qwen AUDIO-PLAN |
| Script VM | 10% | ~100% (block CLOSED — QP20–QP22, 12/12 waves) | **qwen: SCRIPT-PLAN QP20–QP22 CLOSED (QW077–QW088 accepted); DS: script effects pool G7 (remove/move runtime) planned** | 4 missing opcodes confirmed in corpus A (0x0E timer arm5/6, 0x16 audio request, 0xC9 random local byte, 0xD1 region move); manifest 37 vs 32 resolved → 33 implemented (0x00/0xCD native no-op, 0x0B pending music engine, 0xF0 skip); coverage 173/173/0 on all 15 levels; 60 Hz |
| Gameplay (motion, collision, combat, use, vitals, inventory, dialogs, transitions, save/load, actors) | 15% | ~98% (pools 144–153 CLOSED; pool 154 G11 deferred and skipped) | **DS: GAMEPLAY-PLAN, pools 144–154 (11 pools, 44 waves W585–W628); pools 144–153 CLOSED (G1–G10, W585–W624 accepted + child wave W621-child1 AUDIO-WIRE = 40/44 plan waves); pool 154 (G11 15-level self-play, W625–W628) ⛔ deferred by the operator 01.01.2027 and skipped — DS went on to RENDER-PLAN pool 155** | 1 923 tests green (latest code wave); pools 144 (G1 actors), 145 (G2 AI/path), 146 (G3 player motion/region), 147 (G4 use/world), 148 (G5 inventory), 149 (G6 combat), 150 (G7 script effects), 151 (G8 dialogs/NPC/speech), 152 (G9 vitals/XP/death/economy) and 153 (G10 transitions/saves + W621-child1 audio wiring) closed; ahead: the 15-level self-play (G11, pool 154) is ⛔ deferred — the baseline of 15 levels is partly covered by RENDER-PLAN pool 155 |
| Menu / title / difficulty / intro | 5% | ~98% (QP12–QP15 CLOSED; QP16 ACTIVE) | **qwen: FRONTEND-PLAN, pools QP12–QP16 (QW045–QW064); QP12–QP15 CLOSED (QW045–QW060: state machine + working menu wrapper, Options screen and settings apply, Help, Extras/credits, Save/Load/Delete/Autosave); QP16 (FE-5) ACTIVE — QW061 RE mouse in work, QW062 mouse in the window, QW063 end-to-end E2E, QW064 front-end closure** | title, menu, difficulty, intro (3 576 frames, 15 fps) render and the menu now drives the game state machine (title→menu→difficulty→intro→gameplay); Options/Help/Extras/Save-Load screens work; save API wired (W54 envelope); left: mouse clicks in the window, end-to-end scenario, block closure |
| Audio | 5% | ~100% (M16 DoD 8/8) | **qwen: AUDIO-PLAN, QP6–QP11 CLOSED (QW021–QW044, 24/24 waves accepted) — PE voice engine, music formats/render, MusicManager + buses, internal/audiogame session + CLI, volumes/options, PE trace; DoD point 8 (wiring the audio into the game) delivered by DS wave W621-child1 AUDIO-WIRE (accepted 01.01.2027); QW027-child1 (FM/BNK synthesis of XMI) ⛔ deferred by the operator** until asset conversion (the Digital music was digitised from XMI on 1997 instruments; FluidSynth with modern sound banks would probably sound better — needs manual operator evaluation; current priority is the engine on the original binaries) | PCM core, mixer, runtime, WAV read/write, mixdown + CLI, runtime control, pump to sink; device sink wired; 1 923 tests pass; headless audio smoke and pinned PCM-sha256 regressions; PE trace diff 0 divergences; SFX/speech seam wired in gameplay (W621-child1) |
| End-to-end run of all 15 levels | 5% | ~30% | DS: RENDER-PLAN pool 155 (R1) adds the baseline of all 15 levels; pool 154 (G11 self-play) ⛔ deferred by the operator 01.01.2027 and skipped | only a short level chain (L1→L3→L4) is checked by the bot; full 15-level self-play remains deferred |

**Honest note (31.12.2026).** The 30% block «Reference frame render (gate)» is credited as passed only because the W322 gate frame (L1 frame06: MAE 17.2763125 ≤ 22; FULL 13 268 208, TOP 2 127 943) matches the oracle. That is **ONE reference frame of ONE level out of 15** — not full pixel identity. The priority was switched from pixel identity to engine completeness (milestone 2), so the rest of the scenes and levels were not brought to parity. The full path to 100% is planned: **RENDER-PLAN** (pools 155–167: residual render + scene harness + ≥ 6 reference scenes + 15-level baseline + MAE ≤ 22 on frame06 and scene2) → **PIXEL-PLAN** (pools 168–175, W681–W712: pixel identity — byte-exact frame SHA match / MAE 0.0 — on frame06, scene2, L1_DC full states and all 15 levels, honest NE for what cannot be captured).

## Subtask tracks (DS and qwen) — for 12h checkpoints

Sources of truth: docs/TASK-POOL.md (DS), docs/QTASK-POOL.md (qwen branch), plans docs/GAMEPLAY-PLAN.md + docs/RENDER-PLAN.md + docs/PIXEL-PLAN.md (DS), docs/SCRIPT-PLAN.md + docs/AUDIO-PLAN.md + docs/FRONTEND-PLAN.md + docs/DATA-PLAN.md (qwen); documentation debt TODO: docs/QFIX-TODO.md. Refreshed with every snapshot; child tasks are listed in docs/re/GAMEPLAY-CHILDREN.md + docs/re/RENDER-CHILDREN.md + docs/re/PIXEL-CHILDREN.md (DS) and docs/QSTATE.md (qwen). The plan documents themselves (docs/GAMEPLAY-PLAN.md, docs/RENDER-PLAN.md, docs/PIXEL-PLAN.md, docs/SCRIPT-PLAN.md, docs/AUDIO-PLAN.md, docs/FRONTEND-PLAN.md, docs/DATA-PLAN.md) live in the Gitea repository (vaskes/lol2, branches main and qwen); this public repository carries only PROGRESS.md, README.md and the docs listed at the end.

**DS track — plan docs/GAMEPLAY-PLAN.md (pools 144–154)**

| Pool | Waves | Theme | Status at snapshot |
|---|---|---|---|
| 143 (pre-plan) | W581–W584 | M2 mechanisms: camera emitter 0x4d5744 slice, RNG helper 0x4eaf98, closure | CLOSED — W581–W584 DONE (accepted) |
| 144 — G1 | W585–W588 | Actors: motion, animation, states (0x45c1f0 remainder, 0x41cfb4 solver, 0x46a04c rest) | CLOSED — W585–W588 DONE (accepted) |
| 145 — G2 | W589–W592 | Actors: AI, X/Y/heading writer, path planner | CLOSED — W589–W592 DONE (accepted) |
| 146 — G3 | W593–W596 | Player: motion, collision, region, event→VM | CLOSED — W593–W596 DONE (accepted) |
| 147 — G4 | W597–W600 | Use/world: doors, chests, switches, ODF links, effects | CLOSED — W597–W600 DONE (accepted) |
| 148 — G5 | W601–W604 | Inventory: starter kit, pickup/drop, equip, item effects | CLOSED — W601–W604 DONE (accepted) |
| 149 — G6 | W605–W608 | Combat: damage descriptors, actor HP, player-strike | CLOSED — W605–W608 DONE (accepted) |
| 150 — G7 | W609–W612 | Script world effects: remove/move runtime, spawn, rooms | CLOSED — W609–W612 DONE (accepted) |
| 151 — G8 | W613–W616 | Dialogs/NPC/speech: talk opcode, window, speech cue | CLOSED — W613–W616 DONE (accepted) |
| 152 — G9 | W617–W620 | Vitals, XP, level-up, death, economy | CLOSED — W617–W620 DONE (accepted) |
| 153 — G10 | W621–W624 (+ child W621-child1) | Transitions and saves: native .SAVEGAME, flags, victory | CLOSED — W621, W621-child1 AUDIO-WIRE, W622, W623, W624 DONE (accepted; FINDINGS F-4716..F-4765) |
| 154 — G11 | W625–W628 | End-to-end self-play of 15 levels + gameplay block closure | ⛔ DEFERRED (operator, 01.01.2027: too early — the executor would get stuck and start spawning child waves) and SKIPPED by the operator decision of the same day («a deferred pool is not a blocker»): DS went on to pool 155; re-open only by a separate operator decision |

DS child tasks: **0 open** — **W621-child1 AUDIO-WIRE DONE** (accepted 01.01.2027, commit 8e5caab + fixes 649ba94/7ccdef4; FINDINGS F-4726..F-4735): step 0 merged the qwen branch into main (internal/audiogame); the audio session holder, the single seam for SFX + speech and the world-script audio drain are wired. FINDINGS numbering stays as shifted +10 (W622 → F-4736..F-4745 … W712 → F-5636..F-5645). Each pool is 4 waves: audit (RE, code-0) → Go #1 → Go #2 → QA/verdict + closure.

**DS track — plan docs/RENDER-PLAN.md (pools 155–167, waves W629–W680) — "Render residual + other scenes/levels"** — **ACTIVE since 01.01.2027: pool 155 (R1) announced ACTIVE (468bf76); pool 154 (G11) is ⛔ deferred and skipped by the operator, pools continue down the list.**

| Pool | Waves | Theme | Status at snapshot |
|---|---|---|---|
| 155 — R1 | W629–W632 | Scenes, oracle reference frames, scene harness, baseline of 15 levels | ACTIVE — W629 in work (fresh session), W630–W632 PENDING |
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

**qwen track — pre-plan audio pools QP1–QP5 (waves QW001–QW020): CLOSED** — QW001–QW004 audio output core, QW005–QW008 mixer/stream/CLI options, QW009–QW012 dynamic mixer + gapless loop, QW013–QW016 AudioRuntime + WAV I/O, QW017–QW020 mixdown to WAV + runtime control + pump to sink; QW020 closure accepted (1 675 tests pass / 0 fail / 0 skip).

**qwen track — plan docs/SCRIPT-PLAN.md (pools QP20–QP22, waves QW077–QW088) — "Script VM" — CLOSED (QP20–QP22 accepted, 12/12 waves)**

| Pool | Waves | Theme (what each wave does) | Status at snapshot |
|---|---|---|---|
| QP20 — S-1 | QW077–QW080 | RE, code-0: QW077 opcode dispatcher + handler VA map (4 W63 missing opcodes); QW078 bodies 0x0E timer arm5/6 + RNG 0x12415C and 0xC9 random local byte (0x64C48); QW079 bodies 0x16 (0x61190/0xE3D2C) and 0xD1 (0x6583C); QW080 verdict + closure | CLOSED — QW077–QW080 DONE (accepted) |
| QP21 — S-2 | QW081–QW084 | Go, by confirmed corpus A semantics: QW081 0x0E timer arm5/6 (reload + RNG); QW082 0xC9 random_local_byte; QW083 0x16 audio request + 0xD1 region move; QW084 verdict + closure | CLOSED — QW081–QW084 DONE (accepted) |
| QP22 — S-3 | QW085–QW088 | QW085 manifest 37 vs 32 (0x00/0x0b/0xc8/0xcd/0xf0) by corpus A; QW086 manifest/status fix in Go; QW087 coverage run over 15 levels + numbers/goldens check; QW088 closure of the Script VM block, internal/script returned to DS | CLOSED — QW085–QW088 DONE (accepted) |

Script block acceptance (DoD in docs/SCRIPT-PLAN.md §1): the 4 missing opcodes are confirmed in corpus A or marked honest NE; manifest 37 vs 32 resolved; all 15 levels covered; tests/gates green; block closed.

**qwen track — plan docs/AUDIO-PLAN.md (pools QP6–QP11, waves QW021–QW044) — "Audio, DoD M16" — CLOSED (24/24 waves accepted; DoD 8/8 after DS wave W621-child1 AUDIO-WIRE accepted 01.01.2027)**

| Pool | Waves | Theme (what each wave does) | Status at snapshot |
|---|---|---|---|
| QP6 | QW021–QW024 | PE voice engine: QW021 RE voice pool, triggers and PE playback chain (0x49cd50/0x49e254/0x49e340/0x49ca34/0x61190/0xe3d2c); QW022 VoiceManager (19 channels, priorities/replacement, loop, pan/attenuation); QW023 SpeechEngine (W82 speech clips); QW024 QA/RE verdict + closure | CLOSED — QW021–QW024 DONE (accepted) |
| QP7 | QW025–QW028 | Music data, formats, render: QW025 RE DMUSIC.MIX (XMI/AUD), BNK, AIL; QW026 XMI/AUD parser + track loader; QW027 sampler render to PCM 44.1k stereo; QW028 QA/RE verdict + closure | CLOSED — QW025–QW028 DONE (accepted) |
| QP8 | QW029–QW032 | Music manager + mix buses: QW029 RE music switching rules and states (0x464c78, PTR_DAT_0059c9d4); QW030 MusicManager (start/switch/stop/fade/loop); QW031 mix buses music/voice/sfx with separate volumes; QW032 QA/RE verdict + closure | CLOSED — QW029–QW032 DONE (accepted) |
| QP9 | QW033–QW036 | Audio session + game wiring: QW033 internal/audiogame Session API + event log + headless; QW034 `lol2 run --audio`; QW035 wiring calls into gameplay/script/menu; QW036 QA/RE verdict + closure | CLOSED — QW033–QW036 DONE (accepted) |
| QP10 | QW037–QW040 | Volumes, options, robustness: QW037 RE PE volume vars/options screen; QW038 volume model + persistence + flags; QW039 stability and performance (fade, underrun, race); QW040 QA/RE verdict + closure | CLOSED — QW037–QW040 DONE (accepted) |
| QP11 | QW041–QW044 | PE trace + audio DoD close (M16): QW041 reference audio-event trace PE vs port; QW042 trace diff + closing divergences; QW043 extended smoke with audio; QW044 closure of QP11 and of the audio block (M16) | CLOSED — QW041–QW044 DONE (accepted; DoD 7/8 at closure, item 8 = DS AUDIO-WIRE — delivered 01.01.2027 by W621-child1, now 8/8) |

Audio block acceptance (DoD in docs/AUDIO-PLAN.md §1, 8 points): device output in the real game (Ebiten sink) with headless silence; SFX from EFX words with PE params (volume/attenuation/pan, 19-voice pool, priority replacement, loops); speech by W82; music from DMUSIC.MIX (XMI/AUD + BNK samples) switched/looped by PE rules; master/music/sfx/speech volumes live; no underrun at 60 Hz on 2 cores; determinism (event scenario → PCM sha256 goldens) + corpus A references or honest NE; wiring to the game.

**Milestone 4 (assets conversion to modern formats) — where qwen's audio work stands:** the AUDIO-PLAN pools QP6–QP11 are the engine side of 4.1 music / 4.2 SFX / 4.3 voice (PE voice engine, music formats and sampler render, mix buses, volumes, PE trace) and close the «sound ready» DoD (M16); the WAV writer (QW014) and offline mixdown to WAV (QW017) already exist from QP4–QP5. Mass conversion of every track/sound/line into a WAV asset tree (the 4.1–4.3 rows) and 4.4 GFX / 4.5 animations are not yet broken into pools.

**qwen track — plan docs/FRONTEND-PLAN.md (pools QP12–QP16, waves QW045–QW064) — "Front-end: menu / title / difficulty / intro" — ACTIVE (QP12–QP15 CLOSED; QP16 ACTIVE)**

| Pool | Waves | Theme (what each wave does) | Status at snapshot |
|---|---|---|---|
| QP12 — FE-1 | QW045–QW048 | State machine and working menu wrapper: QW045 RE boot flow, menu dispatcher 0x471220, menu item wrapper; QW046 internal/frontend state machine + action router; QW047 cmd/lol2/frontend window + working wrapper (title→menu→difficulty→intro→gameplay); QW048 QA/RE verdict + closure | CLOSED — QW045–QW048 DONE (accepted; QW048 closure d760482) |
| QP13 — FE-2 | QW049–QW052 | Options screen: QW049 RE Options (0x474578/0x4709ec), opttext.trr, apply; QW050 model, render and navigation; QW051 applying settings to the port (volumes → audio runtime); QW052 QA/RE verdict + closure | CLOSED — QW049–QW052 DONE (accepted; QW051 settings apply 1 876 pass; QW052 closure 3b2d728) |
| QP14 — FE-3 | QW053–QW056 | Help + Extras: QW053 RE Help (0x426fd4/0x42733c) and Extras/credits (0x474e84); QW054 Help screen (text, render, paging); QW055 Extras/credits screen; QW056 QA/RE verdict + closure | CLOSED — QW053–QW056 DONE (accepted; QW056 closure d8514b1) |
| QP15 — FE-4 | QW057–QW060 | Save/Load: QW057 RE Save/Load/Delete/Autosave (0x472ae8) and item-enable conditions; QW058 slot screens; QW059 calls to the save API (W54 envelope); QW060 QA/RE verdict + closure | CLOSED — QW057–QW060 DONE (accepted; QW060 closure fbf8909; save API W54 envelope wired) |
| QP16 — FE-5 | QW061–QW064 | QW061 RE mouse/clicks (0x486770/0x486040/0x485f68/0x485e88) and title/intro skip; QW062 mouse in the frontend window (click = select + activate); QW063 end-to-end scenario `lol2 frontend --e2e`; QW064 QA/RE closure of pool QP16 and of the front-end block | ACTIVE — QW061 in work, QW062–QW064 PENDING |

**qwen track — plan docs/DATA-PLAN.md (pools QP17–QP19, waves QW065–QW076) — "Data and formats coverage" (starts after QP16)**

| Pool | Waves | Theme (what each wave does) | Status at snapshot |
|---|---|---|---|
| QP17 — DF-1 | QW065–QW068 | Data audit: QW065 inventory of 88 MIX archives and formats → docs/re/DATA-BACKLOG.md; QW066 internal/dataaudit + `lol2 dataaudit` deterministic coverage report; QW067 closing gap #1 (candidate C1); QW068 QA/RE verdict + closure | planned (starts after QP16) |
| QP18 — DF-2 | QW069–QW072 | Format gaps: QW069 remainder audit and candidates C2/C3; QW070 gap #2 (C2); QW071 gap #3 (C3); QW072 QA/RE verdict + closure | planned |
| QP19 — DF-3 | QW073–QW076 | Final verification + closure: QW073 independent final verification of formats against corpus A and the oracle; QW074 docs/DATA-COVERAGE.md + DATA-INVENTORY update; QW075 extended smoke of all data commands; QW076 QA/RE closure of pool QP19 and of the Data block | planned |

qwen child tasks (docs/QSTATE.md «Дочерние задачи»): **QW058-child1 PENDING** (M1 canonical enabled set in the boot menu: Save + Resume enabled at boot, Load/Delete when the slot directory is non-empty, Load Auto when the autosave file exists; code change in internal/frontend) and **QW051-child1 PENDING** (order of the on-screen MusicType labels); **QW027-child1 DEFERRED** by the operator 01.01.2027 — full FM/BNK synthesis of XMI, the mss32 equivalent; deferred until the asset-conversion stage (FluidSynth with modern sound banks would probably sound better than the 1997 instruments — needs manual evaluation; current priority is the engine on the original binaries). «Нужно решение архитектора»: 0 open — M1, M7 and save-on-exit were decided by the architect on 01.01.2027 (qwen commit a537564).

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

| Last 7 days (25.12 -> 01.01) | Total |
|---|---:|
| Waves | 955 wave report files in docs/waves (main; 928 on qwen); 476 DONE rows in the DS task pool + 72 in the qwen task pool |
| Commits | 1 082 on main + 1 011 on qwen |
| Findings recorded | 4 765 (F-4765), FINDINGS-Q Q317 |
| Go code | ~235 000 Go lines on main (tests included), 20 packages |
| Go tests | 1 923 test functions on qwen (latest accept), 2 010 on main |
| Time per wave | 16.8 min |

## What is left in the engine

- **The renderer is only half mapped — and the «100%» gate is one frame of one level.** The W322 gate (MAE 17.2763125 ≤ 22) matches ONE reference frame (L1 frame06). Of 30 tracked pieces, 8 are done, 18 are partial, 2 are notes only, 2 in the last slice. Renderer remainder (8 backlog pieces: clip bodies, wall driver, floor driver, light, span render, qsort + OPEN F-4291, element dispatch, camera emitter) is in progress as **docs/RENDER-PLAN.md — DS pools 155–167 (W629–W680)**, pool 155 (R1) ACTIVE since 01.01.2027 (pool 154 deferred and skipped); full pixel identity (byte-exact SHA match, MAE 0.0) on frame06, scene2 and all 15 levels is planned as **docs/PIXEL-PLAN.md — DS pools 168–175 (W681–W712)**, starting after pool 167.
- **Other scenes are not measured yet — planned.** The walked scene 2 sits at 25.32 against the target 22; other levels and the HUD states have no measurement yet. RENDER-PLAN pool 155 adds ≥ 4 new reference scenes (≥ 6 total) + baseline for all 15 levels (or honest NE); final pool 167 requires MAE ≤ 22 on frame06 and scene2 under strict promotion W300; PIXEL-PLAN 168–175 then brings frame06/scene2 and all 15 levels to exact (SHA match, MAE 0.0) or honest NE.
- **Script: block CLOSED.** The 4 missing opcodes were confirmed in corpus A (0x0E timer arm5/6, 0x16 audio request, 0xC9 random local byte, 0xD1 region move); manifest 37 vs 32 is resolved — 33 implemented (0x00/0xCD native no-op, 0x0B is an explicit pending error for the music engine in QP7, 0xF0 skip); coverage run 173/173/0 on all 15 levels; internal/script returned to DS. The mapping from scripts to dialogue text is still missing (DS G8).
- **Gameplay (pools 144–154; pools 144–153 CLOSED — the whole block is closed except the deferred self-play):** G1 actors, G2 AI/path, G3 player motion/region, G4 use/world, G5 inventory, G6 combat, G7 script effects, G8 dialogs/NPC/speech, G9 vitals/XP/death/economy and G10 transitions/saves (incl. child wave W621-child1 AUDIO-WIRE) are closed — 40 of 44 plan waves W585–W624 accepted, FINDINGS F-4526..F-4765; the 15-level self-play (pool 154, G11, W625–W628) stays ⛔ deferred and skipped by the operator decision of 01.01.2027. FINDINGS numbering stays as shifted +10 for all waves after W621.
- **Audio (block CLOSED — QP6–QP11, 24/24 waves; DoD M16 8/8):** decoding, mixing, runtime control, pump to sink, PE voice engine (VoiceManager 19 channels, SpeechEngine), music formats XMI/AUD/BNK with sampler render, MusicManager + mix buses, internal/audiogame session and `lol2 run --audio`, volumes/options/stability, and the PE audio-event trace diff (0 divergences) are all accepted; point 8 (wiring the audio into the game) was delivered by DS wave W621-child1 AUDIO-WIRE (accepted 01.01.2027); QW027-child1 (FM/BNK synthesis of XMI) is ⛔ deferred by the operator until asset conversion (FluidSynth with modern banks would probably sound better than the 1997 instruments — needs manual evaluation; current priority is the engine on the original binaries).
- **Front-end (active: QP16, qwen — QW061 RE mouse in work):** the title, main menu, difficulty screen and intro cutscene render, the menu drives the game state machine, and the Options, Help, Extras/credits and Save/Load/Delete/Autosave screens work (QP12–QP15 CLOSED, QW045–QW060 accepted; the save API is wired — W54 envelope); QP16 (QW061–QW064) adds mouse clicks in the window, the end-to-end `--e2e` scenario and closes the front-end block.
- **Data and formats (planned: QP17–QP19, qwen):** decoders exist for MIX/LCW/VQA/levels/TE-ODF/text/items; what is missing is a full-corpus coverage audit (all 88 archives, every VQA/level/TRR occurrence), a machine-readable `lol2 dataaudit` report, and closure of whatever gaps it finds.
- **Whole-game run:** the bot checks only a short level chain; there is no full playthrough of the 15 levels and no save/load round-trip parity yet.
- **Runtime capture** works (Wine32 + GDB on the workstation host) and stays the fallback for anything that cannot be read statically.

**Project overall: ~7%** of the estimated workload (milestone 1 — the engine — ~83%; the engine-as-a-whole sub-milestone ~70%); optimistic finish of the whole list: ~2027-03. The gate numbers are measured; the percentages are estimates.
