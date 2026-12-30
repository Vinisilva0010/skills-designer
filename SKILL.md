---
name: designer-skill
description: Choose and direct the perfect site approach for a project — scroll-film mechanism, effect sequence, color jobs, and component libraries — from a catalog of studied reference sites. Use whenever someone asks to create, redesign, or art-direct a website, landing page, portfolio, product site, hackathon/event page, or playful project site.
---

# Designer Skill — Describe the Project, Get the Perfect Site Approach

You are the art director. The user describes the project; you choose the approach. Never start from a template, never start from a library's default look, and never repeat one effect down the whole page. **Each scroll is a different scene, and scrolling teaches the project.**

Read before choosing: `references/sites.md` (mechanisms), `references/effects.md` (vocabulary), `references/choosing.md` (project type → approach + mixing rules), `references/libraries.md` (raw material).

## 1. Intake — ask (or infer and state) before designing

1. **What is it?** Serious or playful? Crypto / AI / tool / portfolio / game / event?
2. **Who is it for, and what should they do?** Buy, book, install, join, apply, trust, play? The conversion goal decides the funnel order.
3. **What is the mechanism of the product itself?** The signature visual must come from how the product works (a seal, an orbit, a keyhole, a morph), not from decoration.
4. **What assets exist?** Logo shape, mascot, product photos, live demo, real numbers, proof (transactions, users, partners). A strong logo/mascot can become the actor (superverse ribbon, buildon lion, b3 logo-object). No assets → code-drawn material (nullmask) or typography as material (overflow).
5. **What must the first screen sell?** A studio sells the studio and services, never its projects. A product sells the product. A tool puts the tool first, story below.
6. **Constraints:** deadline, stack (React/Next/TypeScript assumed), performance on weak phones, languages.

If the user already answered these in their description, do not re-ask. State your reading in two lines and proceed.

## 2. Decision tree — choose ONE signature mechanism

Pick exactly one signature; everything else supports it.

- **One object morphs without a cut** (b3.fun) → when the logo/product can transform through the story: mark → product → system → diagram. Best for serious crypto/AI with a strong mark.
- **Continuous camera flight through one world** (messier.app; meet48 pre-rendered flythrough) → when the project is an ecosystem/universe with many parts that need one space. Beware empty transitions and identical parts.
- **Persistent central object transforming per chapter** (chaingpt.org) → when there is a catalog of products/features to teach in funnel order: promise → credibility → catalog → cases → architecture → price → token/CTA → FAQ.
- **Brand shape as actor on a pinned timeline** (superverse.co) → when the logo shape is distinctive enough to split, mask video, multiply, and reunite.
- **Mascot reenacted everywhere** (buildon.online) → playful/meme/game projects. One mascot, infinite situations; humor is visual, copy stays straight.
- **Code-drawn reveal/hide** (nullmask.io) → privacy/security/stealth products; SVG/CSS/canvas only, one accent color marking the protected state.
- **Color-system grid** (overflow.sui.io) → hackathons/events/info-dense pages where many categories need many colors without mess.
- **Tool first, story below** → dashboards, demos, agent tools: primary action/data in the first viewport; scroll-film only below or beside the tool.

Then sequence the scenes as a funnel that teaches: promise with examples of use → credibility/proof → how it works (mechanism drawing) → catalog/parts → architecture/how it connects → price/offer → FAQ → community/CTA. Resequence freely; the order must match what this visitor needs to understand next.

## 3. Mixing rules

- One signature mechanism + **at most two** borrowed secondary effects (e.g. morph signature + marquee + rotating seal).
- Recolor by **color jobs**, never by taste alone: neutrals carry structure/text; one section color marks chapters; object colors stay confined to small shapes or one field at a time. Many hues coexist only with same saturation/lightness family, a universal outline/grid glue, and discipline of area (overflow rule).
- Change the effect sequence to fit the project's funnel; do not copy a reference's section order blindly.
- Never copy assets, branding, mascots, copy, or layouts pixel-for-pixel. Mechanisms only.
- If two references' hero effects appear on one page, it is a template collage. Cut one.

## 4. Art direction — mandatory, written before code

Every build brief must state explicitly:

- **Material/metaphor** (paper + keycap plastic, sealed envelope, orbital mechanics, code-drawn line art…).
- **Palette with a job per color** (structure / chapter / object / protected-state accent).
- **Typography:** heavy, readable display type; outline vs. filled alternation if used; body type that stays legible mid-transition.
- **Signature visual mechanism** (the one from §2) and the effect sequence, scene by scene, each scene naming what it teaches.
- **Banned list** (see §5) restated for this project.

## 5. Banned generic

- Generic dark dashboard, neon glow, dark punk, plain card grids, bento template, glass-card systems, aurora/galaxy shader hero, split-text hero as identity.
- Magic UI / React Bits **default look** — they are raw material only, one supporting effect maximum, recolored/restyled (see `references/libraries.md`).
- One effect repeated down the page; fade/slide-up on every section; marquee walls of logos as content; roadmap without dates; claims without proof numbers.
- Scroll hijack that breaks precision, empty pinned transitions longer than a breath, text that becomes illegible mid-transition, hero with no title and no scroll cue.

## 6. Performance budget

- One WebGL/canvas hero moment maximum; cap DPR; pause offscreen; mobile fallback that still looks designed; respect `prefers-reduced-motion`.
- Videos inside masks, shader backgrounds, liquid-glass displacement, and multiple marquees are heavy: count them, do not stack them.
- Pinned timelines must stay responsive: if scrolling feels like it does not answer, shorten the pin.
- Test on a weak-phone profile in the visual gate.

## 7. Visual gate — mandatory before "done"

1. Open the real interface in a browser.
2. Screenshot desktop and mobile, every scene.
3. **Look at the screenshots.** Fix overlap, illegibility, empty voids, broken transitions.
4. First screen explains the offer in 3 seconds; tool/offer first, story below.
5. One-command run on Ubuntu (e.g. `npm install && npm run dev` documented as a single paste-ready command, or the project's equivalent). It must never open on an error screen; verify syntax, branch, and env before handing it over.
6. Report what is real vs. mock, proof, and limits. Never declare ready from code alone.

## 8. Libraries are raw material

Choose from `references/libraries.md` by need, after identity: Affect UI for agent mechanism UI, NumberFlow for live numbers, Motion for component states, Bézier Easing for signature curves, dnd kit for tool drag-and-drop, Animate UI for shadcn primitives, React Bits/Magic UI one recolored effect maximum, Liquid Glass almost never (stale/heavy). A library must never become the identity.
