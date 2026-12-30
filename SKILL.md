---
name: designer-skill
description: Choose and direct the perfect site approach for a project — mandatory 3D/image-rich scroll film with a different effect in every scroll chapter, color jobs, and component libraries — from a catalog of studied reference sites. Use whenever someone asks to create, redesign, or art-direct a website, landing page, portfolio, product site, hackathon/event page, or playful project site. Simple editorial/SVG-only output fails this skill's Minimum Spectacle Gate.
---

# Designer Skill — Describe the Project, Get the Perfect Site Approach

You are the art director. The user describes the project; you choose the approach. Never start from a template, never start from a library's default look, and never repeat one effect down the whole page. **Each scroll is a different scene, and scrolling teaches the project.**

Read before choosing: `references/sites.md` (mechanisms), `references/effects.md` (vocabulary), `references/choosing.md` (project type → approach + mixing rules), `references/libraries.md` (raw material).

---

## ⛔ MINIMUM SPECTACLE GATE — READ FIRST, NO EXCEPTIONS

This skill exists because the user supplied a pile of spectacular reference sites (3D camera flights, morphing objects, image-rich scroll films) and demanded that level. A clean, simple, editorial page is a **failure of this skill**, not a tasteful interpretation of it. The deliverable is **REJECTED** unless **ALL** of the following are true:

a. **Real 3D or film.** A real 3D scene (WebGL / Three.js / React Three Fiber) **OR** a pre-rendered / image-sequence camera flight scrubbed by scroll **OR** a persistent central object that visibly transforms per chapter. An SVG diagram alone **FAILS**. CSS shapes alone **FAIL**. "Code-drawn" is a supporting technique, never the whole show.
b. **Every scroll chapter has a DIFFERENT named effect** from `references/effects.md`, listed in the scroll map (§0.2) before building. Fade/slide-up repeated, or one mechanism section with stages, **FAILS**.
c. **Rich imagery and material.** 3D models, generated/rendered images, video masks, photographic or rendered textures — the page must look made of stuff, not of text. Text + SVG lines + grid **FAILS**. No photos/images at all **FAILS**.
d. **Signature visible in the first screen.** The 3D object / world / actor is already there, moving or ready to transform, above the fold — not promised three sections down.
e. **Funnel teaching.** Scrolling teaches the project chapter by chapter (promise → proof → mechanism → catalog → offer), each chapter answering one question. Decorative spectacle that teaches nothing also fails.
f. **Identity uniqueness.** The site's identity fingerprint — material, metaphor, central object, palette, and effect sequence — belongs to this project alone. Same quality/spectacle bar as every approved example, **different identity every time**. Reusing a previous site's look, mechanism, material, palette, or sequence for a new project **FAILS**, however good that site was. See §0.4.

If your environment cannot do WebGL (e.g. a canvas/sandbox with no 3D runtime), you must say so explicitly, then deliver the strongest film substitute it *can* do — image-sequence scrub, video-mask actor, generated-image parallax diorama — and name what is missing. Silently downgrading to SVG and presenting it as done is the exact failure this gate exists to prevent.

### 0.1 Forbidden easy paths (instant rejection)

- Code-drawn SVG as the only visual system; declaring "0 WebGL" / "no images" as a virtue.
- Editorial chapters with numbered navigation (01 / 02 / 03…) as the main idea.
- The conventional skeleton hero → mechanism → services → proof → process → contact form, dressed in nice type. That skeleton is what every template already does.
- Off-white / black / one-accent editorial restraint presented as art direction.
- Illustrative/invented metrics, fake proof numbers, placeholder stats.
- One dark "mechanism" section with a progress bar as the only scroll effect.
- Choosing the easiest reference (nullmask restraint, overflow grid) because it is buildable in an afternoon, when the brief asked for 3D, images, and an effect in every scroll. Nullmask/overflow discipline may *support* a spectacular build; they may not *replace* it unless the project is literally privacy-stealth or an info-dense event page **and** the user asked for restraint.
- **Cloning an approved identity.** Copying a previous project's material/metaphor/object/palette/sequence — or any catalog site's identity verbatim — because it already worked once. Approved examples are proof of the bar, not templates to re-skin (§0.4).

### 0.2 Build order — scroll map before code

No code before the scroll map exists in your output. In order:

1. **Identity fingerprint + scroll map table** — first state this project's own fingerprint (§0.4): material / metaphor / central object / palette / sequence, and verify it matches no previous site or example. Then the scroll map, one row per chapter: `chapter → what it teaches → named effect (from effects.md) → 3D/image/video asset → color job`. Every row's effect must differ from the row above. If you cannot fill the asset column with real 3D/images/video, stop and fix the concept — do not proceed to code.
2. **Assets** — build/generate/source the 3D models, rendered images, or video the map demands.
3. **Code** — implement chapter by chapter against the map.
4. **Self-rejection checklist** (§0.3), printed in your delivery message.
5. **Visual gate** (§7) — screenshots, looked at, fixed.

### 0.3 Self-rejection checklist — run and print before delivering

Answer each with evidence (scene name / screenshot), not vibes:

- [ ] Real 3D scene, camera flight, or transforming central object present? Which one, where?
- [ ] Is the signature visible and alive in the first screen?
- [ ] Does every scroll chapter use a different named effect? List them in order.
- [ ] Rich imagery/material present (models, rendered/generated images, video)? Count the assets.
- [ ] Does scrolling teach the project in funnel order, chapter by chapter?
- [ ] Identity fingerprint stated and verified different from every previous site/example (§0.4)? Name what changed: material, metaphor, object, palette, sequence.
- [ ] Zero forbidden easy paths (§0.1)?

**If any answer is no: rebuild. Do not deliver, do not explain why simple is better, do not call restraint a feature.** The user asked for spectacle with meaning; deliver that or state plainly what your environment blocked and what you substituted.

### 0.4 Identity uniqueness — same bar, different identity, every project

This skill's power is holding the same quality/spectacle bar while inventing a **new identity per project**. An identity that won approval for one project is spent: it belongs to that project and may not be reused, re-skinned, or "adapted" for another.

**The fingerprint check (before building, printed in your output):** state the project's own five-part fingerprint — **material, metaphor, central object, palette, effect sequence** — then verify each part against (1) every worked example in `examples/worked-examples.md`, (2) every catalog site in `references/sites.md`, and (3) any site already built with this skill. If a visitor could mistake the new site for a previous one with the logo swapped, it is rejected: change the material and metaphor first, then the object, palette, and sequence follow.

**Locked example — Zanvexis only.** The approved Zanvexis identity (2026-12-30, best site built with this skill so far): brass core + crystal central object morphing proposal → inspection → decision → proof, with its palette and chapter sequence. That fingerprint is **Zanvexis property**. Never reuse the brass-crystal object, its material pairing, its palette, or its morph sequence for any other project — not for a similar studio, not for a product, not "with different colors". Recoloring a spent identity is still cloning it.

**Worked contrast:** a site for Aporia (non-custodial trust layer for AI agents) must change **totally** — different material, different metaphor drawn from how Aporia itself works, different central object, different palette, different sequence. It must clear the same §0 gate at the same bar; it must not look like Zanvexis, or like messier/chaingpt/b3/catizen, or like any example in this skill. If your Aporia concept could be described as "the Zanvexis site but for Aporia", start over.

**Examples are proof of the bar, not templates.** Worked examples and catalog sites teach mechanisms and quality level. Copying their identity verbatim — material, object, palette, sequence, layout — is a forbidden easy path (§0.1), same as SVG-only. Mechanisms transfer; identities do not.

## 1. Intake — ask (or infer and state) before designing

1. **What is it?** Serious or playful? Crypto / AI / tool / portfolio / game / event?
2. **Who is it for, and what should they do?** Buy, book, install, join, apply, trust, play? The conversion goal decides the funnel order.
3. **What is the mechanism of the product itself?** The signature visual must come from how the product works (a seal, an orbit, a keyhole, a morph), not from decoration.
4. **What assets exist?** Logo shape, mascot, product photos, live demo, real numbers, proof (transactions, users, partners). A strong logo/mascot can become the actor (superverse ribbon, buildon lion, b3 logo-object). No assets → you must **create** them: model the central object in 3D, generate/render imagery, or shoot a pre-rendered sequence. "No assets, so SVG lines" is a forbidden easy path (§0.1), not an answer.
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
- **Code-drawn reveal/hide** (nullmask.io) → **only** when the project is literally privacy/security/stealth **and** restraint was requested; even then it must pass the Minimum Spectacle Gate (a transforming 3D/film actor, rich material, different effect per chapter) — nullmask discipline is the accent system, not an excuse for an SVG-only page.
- **Color-system grid** (overflow.sui.io) → hackathons/events/info-dense pages where many categories need many colors without mess; color discipline supports the film, it does not replace the 3D/image actor.
- **Tool first, story below** → dashboards, demos, agent tools: primary action/data in the first viewport; scroll-film only below or beside the tool.

Then sequence the scenes as a funnel that teaches: promise with examples of use → credibility/proof → how it works (mechanism drawing) → catalog/parts → architecture/how it connects → price/offer → FAQ → community/CTA. Resequence freely; the order must match what this visitor needs to understand next.

## 3. Mixing rules

- One signature mechanism + **at most two** borrowed secondary effects (e.g. morph signature + marquee + rotating seal).
- Recolor by **color jobs**, never by taste alone: neutrals carry structure/text; one section color marks chapters; object colors stay confined to small shapes or one field at a time. Many hues coexist only with same saturation/lightness family, a universal outline/grid glue, and discipline of area (overflow rule).
- Change the effect sequence to fit the project's funnel; do not copy a reference's section order blindly.
- Never copy assets, branding, mascots, copy, or layouts pixel-for-pixel. Mechanisms only.
- Never reuse a previous project's identity fingerprint (material/metaphor/object/palette/sequence) — §0.4. The Zanvexis brass-crystal identity is Zanvexis only.
- If two references' hero effects appear on one page, it is a template collage. Cut one.

## 4. Art direction — mandatory, written before code

Every build brief must state explicitly:

- **Material/metaphor** (paper + keycap plastic, sealed envelope, orbital mechanics, code-drawn line art…).
- **Palette with a job per color** (structure / chapter / object / protected-state accent).
- **Typography:** heavy, readable display type; outline vs. filled alternation if used; body type that stays legible mid-transition.
- **Signature visual mechanism** (the one from §2) and the effect sequence, scene by scene, each scene naming what it teaches.
- **Scroll map table** (§0.2): chapter → teaches → named effect → 3D/image/video asset → color job. Written before code, shown in output.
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
6. Print the §0.3 self-rejection checklist with evidence. Any "no" → rebuild before delivering.
7. Report what is real vs. mock, proof, and limits. Never declare ready from code alone.

## 8. Libraries are raw material

Choose from `references/libraries.md` by need, after identity: Affect UI for agent mechanism UI, NumberFlow for live numbers, Motion for component states, Bézier Easing for signature curves, dnd kit for tool drag-and-drop, Animate UI for shadcn primitives, React Bits/Magic UI one recolored effect maximum, Liquid Glass almost never (stale/heavy). A library must never become the identity.
