# Designer Skill — Choose the Perfect Site for the Project

A reusable design skill for anyone building a website with an AI agent (Claude, Muse, or similar). You describe the project; the skill chooses the site approach: which scroll-film mechanism, which effects in which sequence, which colors with which jobs, and which component libraries — sometimes mixing a bit of several references, sometimes taking one reference and changing its colors or effect order.

The core lesson behind this repo: **each scroll should be a different scene, and scrolling should teach the project.** Effect for effect's sake is banned. Every scene answers one question about the project, in funnel order.

**The production lesson (2026-12-31, third failed builder test): the reference sites do not model 3D with code.** Their cities, robots, coins, keys, and worlds are rendered imagery — renders, image sequences, video — scrubbed and transformed by scroll. Code only assembles geometric primitives, so any builder told to model the actor ships generic rings/crystals/shapes. This skill therefore forbids code-modeled actors: the protagonist is a render born from the project's theme, over a living background (per-chapter effects or one continuous transforming world), with a different perceptible effect per scroll. Rich rendered image cards are welcome; generic text cards/bento are not.

## ⚠️ Warning — paste the demand, not just the link

Handing an agent this repo link alone is **not enough**: tested live twice on 2026-12-30, a builder given only the link first produced a simple editorial page with zero 3D and no images, then — after the gate was added — a dark card/bento page with primitive background 3D that declared itself 6/6 PASS while the screen contradicted it (see the named rejected example in `examples/worked-examples.md`). The skill now carries an anti-lying gate (§0.5): evidence per claim, label test, screenshot test, no self-awarded PASS seals. The skill now opens with a **Minimum Spectacle Gate** (rendered actor scrubbed by scroll — never code-modeled geometry — living background, a different perceptible effect in every scroll chapter, rich rendered imagery, signature in the first screen, funnel teaching) and a self-rejection checklist the builder must print. Use the copy-paste prompt below so the gate is forced, not hoped for:

```text
Use the skill in this repo: https://github.com/Vinisilva0010/skills-designer
Read SKILL.md and all references before proposing anything.

My project: [name + what it is + who it is for + what the visitor should do]

Non-negotiable, from the skill's Minimum Spectacle Gate:
- Rendered actor: generated/rendered imagery, image-sequence or video scrubbed
  by scroll, or rendered states transforming per chapter. Modeling the actor
  from code primitives (Three.js shapes) FAILS. SVG-only FAILS.
- Living background: per-chapter background effect OR one continuous
  transforming world. Flat/static background FAILS.
- Every scroll chapter a DIFFERENT effect from references/effects.md,
  perceptible without reading its label.
- Rich rendered imagery/material born from the project theme.
  Text + SVG + grid FAILS. No rendered imagery FAILS.
- Signature visible and alive in the first screen.
- Scrolling teaches the project in funnel order.
- No editorial numbered chapters, no hero→sections→form skeleton, no declaring
  "0 WebGL" as a virtue, no invented metrics.

Build order: first show me the scroll map table (chapter → teaches → effect →
rendered asset + how made → living background → color job), then assets, then code. Before delivering, print
the self-rejection checklist from SKILL.md §0.3 with visible evidence per line
(screenshot/scroll description — naming an effect is not executing it; no PASS
seals the screen contradicts). No generic text cards/bento (rich rendered image cards welcome), no majority-dark chapters, no split SaaS hero, no code-modeled
geometry, no flat background, no recycled renders, no copied identity/effects. If any answer is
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
- **metropolisworld.io** — rendered world collage: giant rendered city/stone head/$CLAY coin in media cards, art cubes and illustrated cards leaking out at their own speed, giant title sandwiching depth layers.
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
