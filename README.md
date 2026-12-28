# Langville — A Language-Learning Town Builder

Langville is a browser-based 3D town builder where progression is gated by real spaced-repetition exercises in Spanish or Russian instead of timers or in-app purchases. Gathering clay at the pit, raising a market hall, unlocking a new district, or growing a settlement into its next historical stage all cost successful language exercises pulled from a genuine SM-2-style spaced-repetition queue — never a countdown, never a currency you can buy your way past.

The core idea: most "edutainment" fails because the quiz is bolted in front of gameplay as an obstacle — players learn to game the quiz, not the language. Langville's exercises *are* the resource-gathering mechanic, not a toll gate in front of it.

Live at [langville.kalotech.dev](https://langville.kalotech.dev). Solo project, in active development since July 2026 (300+ commits).

---

## Why Private?

Langville isn't shipping as a commercial product today — there's no payment system, no accounts, nothing to protect from a live-money standpoint. It's private so implementation and content-curation decisions can keep changing freely while the design is still evolving, and so the option to eventually turn it into a real product stays open without the full implementation already being public. This README exists so the architecture and design decisions are visible to technical reviewers regardless.

---

## What It Does

- **Real spaced repetition, not a fake progress bar** — an SM-2-adapted scheduler (`src/srs/`) tracks per-word repetitions, easiness, and due dates. A correct answer advances the schedule; a wrong one doesn't fail the player, it just keeps the word in rotation — spaced repetition doing its job, not a punishment.
- **Six exercise types plus a matching screen.** Multiple-choice translation, fill-in-the-blank, reverse fill-in-the-blank (English → Spanish or Russian production), sentence-scramble (reorder word tiles into a full sentence), full-sentence dictation, and a grammatical-gender check (*el* or *la*? *он*, *она* or *оно*?). Multiple-choice and fill-in-the-blank can each independently be a listening variant via the browser's native `SpeechSynthesis` API — no paid TTS. One interaction in five opens a tap-to-match pairing screen over several already-introduced words instead.
- **Difficulty rises with mastery, not with a level number** — a brand-new word is hard-gated away from sentence-production exercises; as its own repetition count climbs, harder distractors, reverse translation, scramble/dictation odds, and a second, richer example-sentence tier all unlock in step. Distractors for multiple choice are scored by confusability (shared-prefix length and length-closeness against the English translation, with semantic-cluster preference in hard mode).
- **An adaptive difficulty controller** holds each learner near an ~85% success rate: a rolling window over the last 20 answers nudges the exercise ladder faster above ~90% and backs it off below ~80% (`src/game/adaptiveDifficulty.ts`). New-word introduction interleaves with review after three new words in a row, so a fresh profile is never buried under novelty.
- **Gather, then build.** Resources (food, water, wood) come from gathering nodes scattered around each settlement — an orchard, a spring, a grove, a sheep pasture, a clay pit — each tied to one vocab category. Buildings are then placed by the player on the grid, and construction costs successful exercises in that building's category. Three multi-stage settlements also have a settlement-specific resource (clay, stone, gold) that funds their growth stage.
- **A real 3D world** (Three.js) — CC0 model packs (compressed to 1.7 MB of GLB) for buildings, characters, and nature, a day/night cycle, cel-style rim-glow and bloom post-processing, click/tap-to-move alongside WASD, wandering villagers with stuck-detection, procedurally scattered decoration that collides properly, and per-settlement terrain reflecting each location's actual historical geography (a dry inland valley, a lake-ringed island city with causeways, a stepped highland plateau).
- **Four settlements that grow into real historical stages** — Tlaquepaque → Guadalajara, Tlaquepaque Centro, Tenochtitlan → Mexico City, and Teotihuacán. Reaching a growth-stage threshold doesn't just raise a number: buildings, terrain, and even the water table transform into the next researched historical period (Tenochtitlan's lake visibly drains as it becomes Mexico City, the moment its harbor vocabulary is mastered), with plainly written, researched settlement history available from the map.
- **Progression systems that reward variety, not grinding**: XP weighted by exercise difficulty, 11 permanent achievements, daily streaks, a bounded monthly festival, and a one-time celebratory "Fluency Trial" the first time a category (or all of them) reaches full mastery.
- **Two languages, one game.** Spanish or Russian is chosen per profile and downloaded on its own. Each word can list other right answers (synonyms, natural word orders), so a fair answer is not marked wrong. Russian teaches its own alphabet in play: before the first word that needs a letter, a letter card and a drill that pays like any exercise; a Latin row under every Russian text that fades letter by letter as the player masters them; and every place named in the language being learned.
- **An opt-in adaptive placement diagnostic** for players who already know some of the language — never a mandatory gate, never a self-report checklist, just a few sampled words per category that fast-track the real SM-2 schedule on a correct answer.
- **Villager dialogue that reacts to real mastery** — NPCs mix in terms the player has actually mastered, English otherwise, rather than reading a static script.
- **Multiple household profiles on one browser**, each with fully independent saved progress, plus an almanac (per-word collection roster) and an achievements gallery.

---

## Architecture

```mermaid
graph TD
    User["Player (Browser)"]

    subgraph Client["Client-only SPA — Vite + TypeScript, no server"]
        subgraph Rendering["Rendering"]
            World3D["World3D (Three.js)\nterrain · buildings · characters · villagers\nday/night · post-processing"]
            Hud["DOM/CSS HUD\nresources · nav icons · toasts"]
            DomUI["DOM/CSS panels\nexercise & matching cards · menu · almanac\nprofile select · nameplates"]
        end

        subgraph SRSEngine["src/srs/ — pure logic, zero rendering imports"]
            Queue["Due-item queue\ncategory-aware · new-word interleaving"]
            Scheduler["SM-2-adapted scheduler"]
            Scoring["Answer scoring"]
        end

        subgraph GameShell["src/game/ — game shell, never teaches language itself"]
            ExGen["exerciseGenerator.ts\nexercise-type + difficulty selection"]
            Adaptive["adaptiveDifficulty.ts\nrolling success-rate window"]
            Progression["leveling · achievements · streak\nfestival · fluencyTrial"]
            Settlements["settlements · settlementTerrain\ngatheringNodes · buildings"]
        end

        TTS["Browser SpeechSynthesis\nlistening-variant exercises"]
    end

    Storage[("localStorage\nprofiles · SRS state · game state")]

    User --> World3D
    User --> Hud
    User --> DomUI
    World3D -->|building / node interaction| ExGen
    Adaptive --> ExGen
    ExGen --> Queue --> Scheduler --> Scoring
    Scoring --> Progression
    Scoring --> Adaptive
    ExGen --> TTS
    Progression --> Storage
    Settlements --> Storage
    Scheduler --> Storage
```

The two halves are deliberately independent: `src/srs/` has zero knowledge of buildings, resources, or rendering — it can be (and is) unit-tested as pure input → output logic. `src/game/` calls into it whenever a game action requires a language check, but never contains language-teaching logic itself.

---

## Technical Architecture

### Spaced Repetition Engine (`src/srs/`)

An SM-2-adapted scheduler: each `VocabItem` carries a `SchedulingState` (repetitions, easiness factor, interval in days, due date). A correct answer increases the interval and easiness; an incorrect one resets repetitions without ever locking the player out of retrying — there's no fail state, only "still due." The due-item queue is category-aware, so a building or gathering node only ever surfaces exercises relevant to its own vocab category (market → food/goods, well → water/nature, builder's yard → materials, etc.) — the mechanism that keeps every exercise contextually tied to the action it gates, per the project's own core design rule. The queue also caps consecutive brand-new words at three before forcing an interleaved review.

### Exercise Generation & Difficulty Curve (`exerciseGenerator.ts`, `adaptiveDifficulty.ts`)

Exercise *type* is a function of a word's own repetitions, not independent of it — a brand-new word (repetitions 0) is hard-gated away from sentence-scramble/dictation entirely, since testing free production on a word the player has never even recognized once contradicts basic recognition → cued-recall → free-production ordering. As repetitions climb, three probabilities rise in step: scramble/dictation eligibility, reverse-translation odds, and fill-in-the-blank-over-multiple-choice odds. A per-learner rolling success-rate window then shifts that whole ladder up or down by one rung. Multiple-choice distractors get harder past a repetitions threshold — chosen by a `confusabilityScore` (shared-prefix length + length-closeness) computed over each candidate's *English translation*, since that's what's actually rendered as an option. Nouns carry `grammarTags` (gender), which both feeds the gender-check exercise and keeps the data model language-agnostic rather than Spanish-specific.

### Content (`src/content/`, `buildings.ts`, `gatheringNodes.ts`, `settlements.ts`)

More than 180 vocabulary items in each language, across the same 10 categories (greetings, market, nature, materials, clothing, crafts, home, harbor, civic, Teotihuacán), each category tied to one building archetype and one gathering node, spread over four settlements modeled on real Mexican places. Every word carries a baseline example sentence (deliberately simple, present-tense, drawn from a small closed set of high-frequency conjugated forms already taught as vocabulary in their own right) and a richer, natural "advanced" sentence (for Spanish mostly Tatoeba-derived, via a re-runnable `scripts/sentence-candidates.mjs`) that only appears once the word is genuinely mastered. Vocabulary itself was expanded from an open (CC BY-SA) Spanish frequency list through `scripts/vocab-candidates.mjs`, then hand-curated.

### 3D World (`src/game/world3d/`)

Built on Three.js, with no game framework underneath: `GameLoop.ts` is the single frame loop and game-time clock (it pauses on a hidden tab), and `PointerRouter.ts` routes DOM pointer events to movement and placement. `World3D.ts` puts the scene together from one file per layer (camera, lights, terrain, buildings, decorations, villagers) and loads per-settlement assets through `ModelLibrary.ts` (GLB loading, caching, skinned-mesh cloning) with a real readiness signal (`loadProgress.ts`) driving the splash screen. `TerrainMeshFactory.ts` builds ground, background silhouettes, and settlement-specific water/terrain features (an animated lake ring with causeways, a stepped terrace ring) from pure per-settlement `TerrainProfile` data keyed by settlement *and* growth stage, so terrain changes the instant a growth-stage purchase completes. `BuildingMeshFactory.ts`/`ModularBuildingFactory.ts` composite buildings from a modular kit, including stage-gated facade transformations researched against real historical architecture. The pure-logic tier — `CharacterController.ts`, `PlacementController.ts`, `interaction.ts`, `villagerWander.ts`, `decorationLayout.ts`, `dayNightMath.ts` — has zero `three` import and is unit-tested under Node, kept apart from the Three.js glue that renders it. `PostProcessing.ts` runs an `EffectComposer` chain (bloom while the lamps are lit, ACES tone mapping).

### UI (`dialogueCard.ts`, `journalCard.ts`, `menuPanel.ts`, `ExercisePanel.ts`, …)

Every panel is real DOM/CSS in a shared "village bulletin board" visual family — word-intro and exercise cards with a speaker nameplate, the almanac/achievements/settlement-map journal, the menu, confirm dialogs, the character picker, profile selection, and world-space nameplates (`WorldUIOverlay.ts`) projected from the 3D scene. The HUD and status toasts are DOM too. A visually hidden ARIA live region announces exercise results to screen readers; the profile-select screen loads without Three.js at all.

### Persistence & Analytics (`persistence.ts`, `profiles.ts`, `gameState.ts`, `analytics.ts`)

Entirely client-side — no server, no accounts. `window.localStorage` holds per-profile SRS scheduling state, game state (resources, placed buildings, settlement stages, achievements, streak, recent answers), and settings, with shape validation on load so a corrupted save can never crash the game. Multiple named profiles share one browser with fully independent progress. This is a deliberate, disclosed scope cut: real accounts are the complete answer for cross-device continuity, held off until usage would justify that infrastructure. Optional anonymous product analytics (PostHog — session, exercise, and milestone events under a random id, no personal data) activates only when a key is configured at build time.

---

## Key Design Decisions

**Exercises are load-bearing, never a toll gate.** The single biggest failure mode in edutainment is a quiz bolted in front of gameplay that players learn to game rather than learn from. Every exercise in Langville is pulled from whatever vocab is genuinely due, in the category tied to the action that triggered it — gathering and construction cost successful exercises directly, never a timer or a currency that can bypass the check.

**No fail state.** An incorrect answer doesn't lose the player resources or block retrying — it just means the word stays in the spaced-repetition queue at its current (or reset) schedule. Spaced repetition already has a mechanism for "this needs more review"; a punitive fail state would just be a second, redundant one.

**Difficulty is per-word, then per-learner.** A player's "level" is a motivational/XP construct; what determines exercise difficulty is each individual word's own repetition count, adjusted by the learner's recent success rate. A player can be a beginner on a new category and advanced on an old one at the same time, and the exercise stream reflects that.

**Research-backed pacing, not folk wisdom.** The new-word cap and the ~85% success target both came out of a written literature pass (`language-learning-research.md`) rather than gut feel — including rejecting an earlier "N new words per day" proposal once it turned out to misapply working-memory research that no real SRS system follows.

**Settlement growth changes the world, not just a number.** Reaching a growth-stage resource threshold transforms the settlement's actual buildings and terrain into a real historical stage researched against the location's own history, rather than an abstract "level 2 town" reskin — the reward for sustained play is a visibly different, historically grounded place.

**Two independent modules, enforced by directory structure.** `src/srs/` (pure logic, 100% coverage on everything testable) and `src/game/` (the game shell, calls into `src/srs/` but never teaches language itself) are kept structurally separate so each can be iterated on and tested without the other breaking — a stated constraint in the project's own contributor docs, not just an emergent pattern.

**CC0 art first, no paid services.** Every model today is from a CC0 pack (Kenney, Quaternius, a modular village kit); AI-generated models are allowed only for landmarks no CC0 pack has, each with its tool and licence on record; speech is the browser's own `SpeechSynthesis`; sound effects are synthesized with the Web Audio API. Browser `SpeechRecognition` was researched for a speaking checkpoint and deliberately rejected (disabled by default in Firefox, routes audio to Google in Chrome, materially worse accuracy for non-native accents).

---

## Tech Stack

| Layer | Technology |
|---|---|
| 3D rendering | Three.js — world, characters, buildings, terrain, day/night, post-processing |
| HUD and UI panels | Plain DOM/CSS, no framework |
| Language | TypeScript 7 (strict), no `any` in application code |
| Build tooling | Vite 8 |
| Unit/integration testing | Vitest + `@vitest/coverage-v8`, 100% coverage on all pure-logic modules |
| E2E testing | Playwright (Chromium); two projects — `logic` runs the game with its 3D renderer swapped for a null renderer, `visual` runs on the real GPU |
| Speech | Browser-native `SpeechSynthesis` (listening exercises) — no paid TTS/ASR |
| Persistence | `localStorage` only — no server, no database, no accounts |
| Hosting | Vercel (static SPA, no server-rendered routes), deployed from a git post-push hook |

---

## Testing

More than 800 unit/integration tests (Vitest) cover the SRS engine and every pure-logic module in the game shell — exercise generation, adaptive difficulty, leveling, achievements, streaks, festival/fluency-trial logic, settlement/terrain data, the vocabulary files, persistence shape-validation, villager dialogue, and the 3D world's pure tier (collision, placement, wander, decoration layout, lighting math) — at 100% statement/branch/function/line coverage on the pure modules. Around 50 Playwright end-to-end tests cover the exercise flow for every exercise type, the Russian alphabet path (letter card and drill before a word, the Latin row, place names), persistence across reload, construction and placement, growth-stage purchases and reveals, the matching panel, fluency trials, the placement diagnostic, new-word interleaving, settlement travel, and profile switching; nearly all of them run against a null world renderer (same scene graph, camera math and model loading, no WebGL context), the rest assert on the real GPU that the backend is hardware-accelerated and that frames are actually drawn. Rendering glue (`TownScene.ts`, `World3D.ts`, the DOM panels) is deliberately excluded from the coverage target and verified through E2E and scripted live playtests instead — the same logic/glue split the project applies everywhere.

Pre-push hooks run the typecheck, the unit suite and a size budget (JS, assets, unused models, longest source file) on every push (and the renderer-off E2E project when game or SRS code changed; the GPU project runs before each minor version); a passing push deploys to Vercel automatically.

---

## Project Structure

```
src/
  content/                 One folder per language, behind one Language interface
    Language.ts            Words, voice, function words, gender question and answer rules of a language
    es/                    Spanish: 10 category files, two example-sentence tiers, grammar tags
    ru/                    Russian: the same 10 categories, the 33-letter alphabet with its teaching order, transliteration, place names
  srs/                     Pure spaced-repetition engine — no DOM/Three.js imports
    types.ts               VocabItem, SchedulingState, the six exercise shapes
    scheduler.ts           SM-2-adapted interval/easiness updates
    scoring.ts             Per-exercise-type answer scoring (incl. scramble rotation matching)
    queue.ts               Category-aware due-item selection, new-word interleaving cap
  game/                    Game shell — world, resources, buildings, progression
    buildings.ts / gatheringNodes.ts / settlements.ts / settlementTerrain.ts / settlementHistory.ts
    exerciseGenerator.ts   Exercise-type + difficulty selection, distractors, gender check
    adaptiveDifficulty.ts  Rolling success-rate window → ladder adjustment
    matching.ts            Tap-to-match pairing screen selection
    leveling.ts / achievements.ts / streak.ts / festival.ts / fluencyTrial.ts / progress.ts
    villagers.ts / villagerDialogue.ts   NPC lines that mix in mastered words
    speech.ts / pickVoice.ts   Speaks the learned language with the best installed voice
    persistence.ts / profiles.ts / gameState.ts / analytics.ts
    TownScene.ts           Connects the parts of the town and runs one frame
    town/                  One file per part: exercises, construction, travel, villagers, menu, almanac, ...
    ExercisePanel.ts / MatchingPanel.ts / dialogueCard.ts / journalCard.ts / menuPanel.ts /
    confirmModal.ts / characterPicker.ts / constructionPicker.ts / profileSelect.ts / hudOverlay.ts
    loop/GameLoop.ts       The one frame loop and game-time timers
    input/PointerRouter.ts DOM pointer events → movement / placement
    world3d/
      World3D.ts           Puts the layers together: camera, lights, terrain, buildings, villagers, effects
      buildings/           One file per building model
      ModelLibrary.ts / loadProgress.ts          GLB loading, caching, splash progress
      TerrainMeshFactory.ts / BuildingMeshFactory.ts / ModularBuildingFactory.ts / DecorationMeshFactory.ts
      CharacterController.ts / PlacementController.ts / interaction.ts / villagerWander.ts   Pure logic
      DayNightCycle.ts / dayNightMath.ts / PostProcessing.ts / proceduralArt.ts / WorldUIOverlay.ts
  main.ts                  Boots profile select (no profile) or TownScene (active profile)
e2e/                       Playwright end-to-end tests (fixtures + helpers + one spec per area)
assets-source/             Original CC0 model packs (not shipped)
scripts/                   Model build, performance measurement, vocab and sentence sourcing (dev-time only)
docs/                      Design docs, plans index, engineering write-up, research notes
project-memory/            Running decision log, history by feature area, progress
```

---

## Live App

[langville.kalotech.dev](https://langville.kalotech.dev)

---

I'm happy to do a live walkthrough or answer any questions about the implementation. Reach out via [LinkedIn](https://www.linkedin.com/in/danielkalo) or the contact on my resume.
