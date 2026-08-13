# Langville — A Language-Learning Town Builder

Langville is a browser-based 3D town builder where progression is gated by real Spanish spaced-repetition exercises instead of timers or in-app purchases. Building a market stall, unlocking a new district, or growing a settlement into its next historical stage all cost successful language exercises pulled from a genuine SM-2-style spaced-repetition queue — never a countdown, never a currency you can just buy your way past.

The core idea: most "edutainment" fails because the quiz is bolted in front of gameplay as an obstacle — players learn to game the quiz, not the language. Langville's exercises are the resource-gathering mechanic itself, not a toll gate in front of it.

---

## Why Private?

Langville isn't shipping as a commercial product today — there's no payment system, no accounts, nothing to protect from a live-money standpoint. It's private so implementation and content-curation decisions can keep changing freely while the design is still evolving, and so the option to eventually turn it into a real product stays open without the full implementation already being public. This README exists so the architecture and design decisions are visible to technical reviewers regardless.

---

## What It Does

- **Real spaced repetition, not a fake progress bar** — an SM-2-adapted scheduler (`src/srs/`) tracks per-word repetitions, easiness, and due dates. A correct answer advances the schedule; a wrong one doesn't fail the player, it just keeps the word in rotation — spaced repetition doing its job, not a punishment.
- **Five exercise types**, with multiple-choice and fill-in-the-blank each independently able to be a listening variant via the browser's native `SpeechSynthesis` API (no paid TTS): multiple-choice translation, fill-in-the-blank (both directions), sentence-scramble, and full-sentence dictation — plus a separate tap-to-match pairing screen a building interaction has a chance of opening instead of a normal exercise.
- **Difficulty rises with mastery, not with a level number** — a brand-new word is hard-gated away from sentence-production exercises; as its own repetition count climbs, harder distractors, reverse-translation, and sentence-scramble/dictation odds all rise in step. Distractor selection for multiple choice gets genuinely harder too, scored by shared-prefix length and length-closeness against the English translation.
- **A real 3D world** (Three.js) — day/night cycle, per-settlement terrain reflecting each location's actual historical geography (a dry inland valley, a lake-ringed island city with causeways, a stepped highland plateau), click-to-move alongside WASD, and a cel-shaded post-processing pass.
- **Settlements grow into real historical stages** — reaching a growth-stage resource threshold doesn't just raise a number, it transforms the settlement's buildings, terrain, and even its water table into the next real historical period (e.g. Tenochtitlan's lake visibly drains as it becomes Mexico City, the exact moment its harbor vocabulary is mastered).
- **Progression systems that reward variety, not grinding**: XP that varies by exercise difficulty and one-time milestones, 11+ permanent achievements, a bounded monthly festival event, and a one-time celebratory "Fluency Trial" the first time a category (or all of them) reaches full mastery.
- **An opt-in adaptive placement diagnostic** for players who already know some Spanish — never a mandatory gate, never a self-report checklist, just a few sampled words per category that fast-track the real SM-2 schedule on a correct answer.
- **Villager dialogue that reacts to real mastery** — an NPC mixes in Spanish terms the player has actually mastered, English otherwise, rather than a static script.
- **Multiple household profiles on one browser**, each with fully independent saved progress.

---

## Architecture

```mermaid
graph TD
    User["Player (Browser)"]

    subgraph Client["Client-only SPA — Vite + TypeScript, no server"]
        subgraph Rendering["Rendering"]
            World3D["World3D (Three.js)\nterrain · buildings · characters\nday/night · post-processing"]
            PhaserUI["Phaser 4\nHUD · menus · exercise & matching panels"]
        end

        subgraph SRSEngine["src/srs/ — pure logic, zero rendering imports"]
            Queue["Due-item queue\ncategory-aware"]
            Scheduler["SM-2-adapted scheduler"]
            Scoring["Answer scoring"]
        end

        subgraph GameShell["src/game/ — game shell, never teaches language itself"]
            ExGen["exerciseGenerator.ts\nexercise-type + difficulty selection"]
            Progression["leveling · achievements\nfestival · fluencyTrial"]
            Settlements["settlements · settlementTerrain\ngrowth stages, per-location geography"]
        end

        TTS["Browser SpeechSynthesis\nlistening-variant exercises"]
    end

    Storage[("localStorage\nprofiles · SRS state · game state")]

    User --> World3D
    User --> PhaserUI
    World3D -->|building interaction| ExGen
    ExGen --> Queue --> Scheduler --> Scoring
    Scoring --> Progression
    ExGen --> TTS
    Progression --> Storage
    Settlements --> Storage
    Scheduler --> Storage
```

The two halves are deliberately independent: `src/srs/` has zero knowledge of buildings, resources, or rendering — it can be (and is) unit-tested as pure input → output logic. `src/game/` calls into it whenever a game action requires a language check, but never contains language-teaching logic itself.

---

## Technical Architecture

### Spaced Repetition Engine (`src/srs/`)

An SM-2-adapted scheduler: each `VocabItem` carries a `SchedulingState` (repetitions, easiness factor, interval in days, due date). A correct answer increases the interval and easiness; an incorrect one resets repetitions without ever locking the player out of retrying — there's no fail state, only "still due." The due-item queue is category-aware, so a building only ever surfaces exercises relevant to its own vocab category (market → food/goods vocab, well → water/imperative-verb vocab, etc.) — the mechanism that keeps every exercise contextually tied to the action it gates, per the project's own core design rule.

### Exercise Generation & Difficulty Curve (`exerciseGenerator.ts`)

Exercise *type* selection is a function of a word's own repetitions, not independent of it — a brand-new word (repetitions 0) is hard-gated away from sentence-scramble/dictation entirely, since testing free production on a word the player has never even recognized once contradicts basic recognition → cued-recall → free-production ordering. As repetitions climb, three probabilities rise in step: sentence-scramble/dictation eligibility, reverse-translation odds, and fill-in-the-blank-over-multiple-choice odds. Multiple-choice distractor selection separately gets harder past a repetitions threshold — distractors are chosen by a `confusabilityScore` (shared-prefix length + length-closeness) computed over each candidate's *English translation*, since that's what's actually rendered as an option.

### Content (`vocab.ts`, `buildings.ts`, `settlements.ts`)

Vocabulary is organized into categories, each tied to one building archetype (market, well, builder's yard, town square, tailor's shop, dock, ...), spanning multiple settlements across a set of real Mexican locations, each with its own vocab category (harbor terms at the port town, materials at a ceramics-producing settlement, etc.). Every word carries a baseline example sentence (deliberately simple, present-tense, a small closed set of high-frequency conjugated forms already taught as vocabulary in their own right) and an optional richer, more naturally-sourced "advanced" sentence that only appears once the word is genuinely mastered — the same mastery-gated "harder once you've earned it" pattern used elsewhere in the game.

### 3D World (`src/game/world3d/`)

Built on Three.js, entirely separate from Phaser's 2D HUD layer. `World3D.ts` owns the scene, camera, and per-settlement asset loading; `TerrainMeshFactory.ts` builds ground color, background silhouettes, and settlement-specific water/terrain features (an animated lake ring with causeways, a stepped terrace ring) driven by pure per-settlement `TerrainProfile` data, keyed by settlement *and* growth stage, so terrain changes the instant a growth-stage purchase completes. `BuildingMeshFactory.ts`/`ModularBuildingFactory.ts` composite building meshes, including stage-gated facade transformations researched against real historical architecture (an enclosed market hall, a colonnaded monument, a stone customs-house). `CharacterController.ts` and `PlacementController.ts` are the framework-agnostic pure-logic pieces (collision, movement, footprint math) kept unit-testable, separate from the Three.js glue that renders them. `PostProcessing.ts` runs a bloom + soft rim-glow outline pass via `EffectComposer`.

### Persistence (`persistence.ts`, `profiles.ts`, `gameState.ts`)

Entirely client-side — no server, no accounts. `window.localStorage` holds per-profile SRS scheduling state, game state (resources, unlocked buildings, achievements), and settings. Multiple named profiles can share one browser with fully independent progress. This is a deliberate, disclosed scope cut, not an oversight: real accounts are the actual complete answer for cross-device continuity, held off until real usage would justify that infrastructure.

---

## Key Design Decisions

**Exercises are load-bearing, never a toll gate.** The single biggest failure mode in edutainment is a quiz bolted in front of gameplay that players learn to game rather than learn from. Every exercise in Langville is pulled from whatever vocab is genuinely due, in the category tied to the action that triggered it — building construction costs successful exercises directly, never a timer or a currency that can bypass the check.

**No fail state.** An incorrect answer doesn't lose the player resources or block retrying — it just means the word stays in the spaced-repetition queue at its current (or reset) schedule. Spaced repetition already has a mechanism for "this needs more review"; a punitive fail state would just be a second, redundant one.

**Difficulty is per-word, not per-player-level.** A player's "level" is a motivational/XP construct; what actually determines exercise difficulty is each individual word's own repetition count. This means a player can be simultaneously a beginner on a new category and advanced on an old one, with the exercise stream reflecting that accurately rather than a single global difficulty setting.

**Settlement growth changes the world, not just a number.** Reaching a growth-stage resource threshold was deliberately built to transform the settlement's actual buildings and terrain into a real historical stage researched against the location's own history, rather than an abstract "level 2 town" reskin — the reward for sustained play is a visibly different, historically-grounded place, not just a bigger number.

**Two independent modules, enforced by directory structure.** `src/srs/` (pure logic, unit-tested at 100% coverage on everything testable) and `src/game/` (the game shell, calls into `src/srs/` but never teaches language itself) are kept structurally separate so each can be iterated on and tested without the other breaking — a deliberate constraint stated in the project's own contributor docs, not just an emergent pattern.

---

## Tech Stack

| Layer | Technology |
|---|---|
| 3D rendering | Three.js — world, characters, buildings, terrain, day/night, post-processing |
| 2D HUD/UI | Phaser 4 — menus, exercise panels, matching panel (draws no part of the town itself) |
| Language | TypeScript (strict), no `any` in application code |
| Build tooling | Vite |
| Unit/integration testing | Vitest + `@vitest/coverage-v8`, 100% coverage on all pure-logic modules |
| E2E testing | Playwright (Chromium) |
| Speech | Browser-native `SpeechSynthesis` (listening exercises) — no paid TTS/ASR |
| Persistence | `localStorage` only — no server, no database, no accounts |
| Hosting | Vercel (static SPA, no server-rendered routes) |

---

## Testing

549 unit/integration tests (Vitest) covering the SRS engine and every pure-logic module in the game shell (exercise generation, leveling, achievements, festival/fluency-trial logic, settlement/terrain data, character-controller collision math, decoration/footprint layout) at 100% statement/branch/function/line coverage. 33 Playwright end-to-end tests cover the exercise flow, persistence across reload, building unlocks, growth-stage purchases and reveals, matching panel, and profile switching. Phaser/Three.js rendering glue (`TownScene.ts`, `World3D.ts`, and similar DOM/canvas-only files) is deliberately excluded from the coverage target — verified through E2E and live testing instead, the same split the project applies consistently between "logic" and "glue."

---

## Project Structure

```
src/
  srs/                    Pure spaced-repetition engine — no Phaser/Three.js imports
    types.ts              VocabItem, SchedulingState, exercise-type shapes
    scheduler.ts          SM-2-adapted interval/easiness updates
    scoring.ts            Per-exercise-type answer scoring
    queue.ts              Category-aware due-item selection
  game/                    Game shell — town view, resources, buildings, progression
    vocab.ts               Vocabulary data, organized by category
    buildings.ts           Building archetypes, vocab-category ties, unlock costs
    settlements.ts         Settlement list, growth stages, travel buildings
    settlementTerrain.ts   Per-settlement, per-growth-stage terrain profiles
    exerciseGenerator.ts   Exercise-type + difficulty selection
    exerciseSource.ts      Building → due exercise wiring
    leveling.ts             XP curve, exercise-type multipliers, milestones
    achievements.ts / festival.ts / fluencyTrial.ts
    persistence.ts / profiles.ts / gameState.ts
    TownScene.ts / ExercisePanel.ts / MatchingPanel.ts   Phaser HUD glue
    world3d/
      World3D.ts            Scene/camera/asset-loading orchestration
      TerrainMeshFactory.ts / BuildingMeshFactory.ts / ModularBuildingFactory.ts
      CharacterController.ts / PlacementController.ts   Pure collision/movement logic
      DayNightCycle.ts / PostProcessing.ts / proceduralArt.ts
  main.ts                  Boots into ProfileSelectScene
e2e/                       Playwright end-to-end tests
docs/                      Design docs, plans, engineering write-up
project-memory/            Running decision log and progress history
```

---

## Live App

[langville.kalotech.dev](https://langville.kalotech.dev)

---

I'm happy to do a live walkthrough or answer any questions about the implementation. Reach out via [LinkedIn](https://www.linkedin.com/in/danielkalo) or the contact on my resume.
