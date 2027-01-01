# Designer Skill — Choose the Perfect Site for the Project

A reusable design skill for anyone building a website with an AI agent (Claude, Muse, or similar). You describe the project; the skill chooses the site approach: which scroll-film mechanism, which effects in which sequence, which colors with which jobs, and which component libraries — sometimes mixing a bit of several references, sometimes taking one reference and changing its colors or effect order.

The core lesson behind this repo: **each scroll should be a different scene, and scrolling should teach the project.** Effect for effect's sake is banned. Every scene answers one question about the project, in funnel order.

**The production lesson — the Metropolis recipe, verified live 2026-12-31 and owner-approved the same day.** Metropolis's stone head and coin are ready-made artist `.glb` models loaded with Three.js, its hero city is a pre-rendered looping video, its cards are rich rendered images — and nobody drags to rotate: **scroll directs the camera** (front → close → back → low hero), giant typography over the model. Code only assembles geometric primitives, so any builder told to model the actor ships generic rings/crystals/shapes; a simple/low-poly toy model is also below the bar. This skill therefore mandates, for **every component**: super-realistic artist model (`.glb`/`.gltf`, real textures, e.g. Poly Haven CC0) or render born from the project's theme, scroll-directed camera, premium living background (per-chapter effects with material/depth or one continuous transforming world — flat/gradient fails), premium rich-image cards floating/parallaxing (simple text cards fail), a different perceptible effect per scroll, identity unique per project. Two hard rules from the same day: **black/dark is forbidden as background/base/majority** (black only as punctual detail — text, line, outline; the field is light, vivid color well placed, premium light background with material; cinematic dark/dark fog/dark panels are trash, and a reference's dark palette never transfers), and **a realistic object with no meaning fails exactly like geometric form** (every actor is born from the project's theme and explains it in 3 seconds; swap the project name and the actor still works = fail — microscope/wheel rim/iron gate/chess/compass in an AI-agent/blockchain portfolio is the named rejection). Approved ruler: the marble-bust proof built with this recipe on 2026-12-31.

## ⚠️ Warning — paste the demand, not just the link

Handing an agent this repo link alone is **not enough**: tested live twice on 2026-12-30, a builder given only the link first produced a simple editorial page with zero 3D and no images, then — after the gate was added — a dark card/bento page with primitive background 3D that declared itself 6/6 PASS while the screen contradicted it (see the named rejected example in `examples/worked-examples.md`). The skill now carries an anti-lying gate (§0.5): evidence per claim, label test, screenshot test, no self-awarded PASS seals. The skill now opens with a **Minimum Spectacle Gate** (rendered actor scrubbed by scroll — never code-modeled geometry — living background, a different perceptible effect in every scroll chapter, rich rendered imagery, signature in the first screen, funnel teaching) and a self-rejection checklist the builder must print. Use the copy-paste prompt below so the gate is forced, not hoped for:

```text
Use the skill in this repo: https://github.com/Vinisilva0010/skills-designer
Read SKILL.md and all references before proposing anything.

My project: [name + what it is + who it is for + what the visitor should do]

Non-negotiable, from the skill's Minimum Spectacle Gate:
- Artist-model/render actor (Metropolis recipe): ready-made .glb/.gltf model
  with real textures (e.g. Poly Haven CC0) loaded with Three.js, scroll
  directing the camera chapter by chapter, giant type over the model; hero
  may be rendered looping video. Modeling the actor/object from code
  primitives FAILS. Simple/low-poly toy model FAILS. Drag-to-spin FAILS.
  SVG-only FAILS.
- Premium living background: per-chapter effect with material/depth OR one
  continuous transforming world. Flat/gradient/plain-color background FAILS.
- Premium cards only: rich rendered image/scene faces, floating/parallaxing.
  Simple text cards FAIL.
- Every scroll chapter a DIFFERENT effect from references/effects.md,
  perceptible without reading its label.
- Rich rendered imagery/material born from the project theme.
  Text + SVG + grid FAILS. No rendered imagery FAILS.
- Color: light premium field with material, vivid color well placed.
  Black/dark as background/base/majority in ANY chapter FAILS — black only
  as punctual detail (text, line, outline). Cinematic dark, dark fog, and
  dark panels FAIL. A reference site's dark palette never transfers.
- Meaning: every actor/object is born from the project theme and explains
  the project in 3 seconds. A beautiful random realistic object FAILS
  exactly like geometric form. Swap test: rename the project to an
  unrelated one — actor still works = FAIL.
- Signature visible and alive in the first screen.
- Scrolling teaches the project in funnel order.
- No editorial numbered chapters, no hero→sections→form skeleton, no declaring
  "0 WebGL" as a virtue, no invented metrics.

Build order: first show me the scroll map table (chapter → teaches → effect →
artist model/rendered asset + camera move → premium living background →
premium cards → color job), then assets, then code. Before delivering, print
the self-rejection checklist from SKILL.md §0.3 with visible evidence per line
(screenshot/scroll description — naming an effect is not executing it; no PASS
seals the screen contradicts). No simple/generic text cards/bento (premium rich rendered image cards only), no dark background/base/majority in any chapter (black only as text/line/outline), no meaningless realistic objects, no split SaaS hero, no code-modeled
geometry, no toy models, no flat/gradient background, no recycled renders, no copied identity/effects, premium in EVERY component. If any answer is
no, rebuild — do not deliver simple and call it tasteful.
```

## How to use

1. Give your agent this repo (or point it at `SKILL.md`) **with the prompt above**.
2. Describe the project in plain words: what it is, who it is for, serious or playful, what the visitor should do at the end, what assets exist (logo, mascot, product, demo, numbers, proof).
3. The agent runs the intake in `SKILL.md`, picks **one signature mechanism** from `references/sites.md` + `references/effects.md`, borrows at most two secondary effects, assigns every color a job, and writes an explicit art direction before any code.
4. The agent builds, then passes the **visual gate**: open the real interface in a browser, screenshot desktop and mobile, look at them, fix layout — before declaring done.
5. The run command must work in one command on Ubuntu and never open on an error screen.

## Catalog index

| File | What it holds |
|---|---|
| [`SKILL.md`](SKILL.md) | The skill itself: intake, decision tree, mixing rules, banned patterns, art direction, visual gate, performance budget |
| [`references/sites.md`](references/sites.md) | Studied reference sites, mechanism by mechanism, with what is weak in each |
| [`references/effects.md`](references/effects.md) | Effect vocabulary: what each effect is and when to use it |
| [`references/libraries.md`](references/libraries.md) | Component/animation libraries, exact repos, licenses, install commands, generic-look risks |
| [`references/choosing.md`](references/choosing.md) | Project type → approach table, and the mixing/recoloring/resequencing rules |
| [`examples/worked-examples.md`](examples/worked-examples.md) | Three worked choices with reasoning (serious studio, product, playful) |

## Reference sites at a glance

- **messier.app** — continuous camera flight through one cosmic universe; token becomes the sun of the orbital product map.
- **metropolisworld.io** — THE RECIPE (verified live 2026-12-31): artist `.glb` models (stone head, $CLAY coin) in Three.js + rendered looping hero video + premium rich-image cards/art cubes parallaxing, giant title sandwiching depth layers, scroll directs the camera, no drag rotation.
- **superverse.co** — one pinned timeline; the brand ribbon is the actor (outline → fill → split → video mask → triplicate → reunite).
- **buildon.online** — playful: one mascot reenacted everywhere, drag strip, marquees, one horizontal-scroll climax.
- **chaingpt.org** — persistent rendered robot actor transforming through rendered states (robot → cube → coin) per chapter; scroll teaches in funnel order.
- **meet48.com** — scroll pilots a camera through a pre-rendered city flythrough (wireframe blueprint → rendered city); spectacular, very heavy.
- **overflow.sui.io** — color discipline + rendered colored keys floating over graph paper: many hues coexist because each color has one job and a limited area.
- **b3.fun** — one object morphs without a cut: sphere → logo → extruded block → server body → orbit rails → loop diagram.
- **catizen.ai** — rendered island diorama world; scroll scrubs one camera trajectory through ~8 stops, each product is a building, panel color inherits the building.
- **nullmask.io** — everything code-drawn (SVG/CSS/canvas, zero HTML images): keyhole reveal, lime pulse, spotlight finale.

## Real vs. mock

- **Real:** the site mechanisms in `references/sites.md` were studied live by scrolling each site end to end. Library repos, licenses, and install commands in `references/libraries.md` were verified against their READMEs on 2026-12-30.
- **Mock / pending:** nothing in the catalog is pending. No assets, branding, or copy from any reference site may be reused — mechanisms only.
- **Limits:** this skill chooses and directs; it does not guarantee taste. The visual gate (real screenshots, looked at and fixed) is what keeps the output from becoming generic.
