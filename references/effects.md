# Effect Vocabulary — What Each Effect Is and When to Use It

One signature effect per site; at most two supporting effects borrowed. Every effect must teach or mark a chapter — if it only decorates, cut it. Every chapter's effect must differ from its neighbors and be perceptible without reading its label (SKILL.md §0 b). All effects below choreograph **artist models and renders** (ready-made `.glb`/`.gltf` with real textures, generated/rendered imagery, sequences, video); none of them means modeling the actor/object from code primitives or using a simple/low-poly toy model (SKILL.md §0 a, p, q), every chapter sits on a premium **light** living background (§0 h, r — **black/dark forbidden as background/base/majority, black only as text/line/outline detail; light field, vivid color well placed**), cards are premium rich-image cards only (§0 i), and every actor/object has **meaning** (§0 s): born from the project's theme, explaining it in 3 seconds, swap test passed — a beautiful random realistic object fails exactly like geometric form, whatever effect choreographs it.

## Scroll-directed camera around an artist model (the Metropolis recipe — default signature)
One detailed artist model (`.glb`/`.gltf`, real textures, e.g. Poly Haven CC0) loaded with Three.js; scroll moves the camera in chapters — front → close on the face/detail → around to the back (real 360° by camera) → low-angle hero — with giant typography over the model and a premium living background (dust/particles, depth, color/material changing per chapter). Hero may instead/alongside be a rendered looping video. **Nobody drags to rotate**: drag-to-spin is a toy viewer and fails (Metropolis verified 2026-12-31: no drag rotation, no OrbitControls). **Use when** one thing/place/character/machine carries the theme — the default. **Watch:** model must be super-realistic/detailed (marble-bust ruler) **and meaningful** (§0 s — swap test; a detailed random object fails like geometry) on a light premium field (§0 r — dark base fails); low-poly toy model fails; compress model/textures, poster/preload so first screen is never black; text only in calm zones (§0 o).

## Pinned timeline scrub
Section stays fixed; scroll progress scrubs a scene timeline (superverse, chaingpt chapters, b3 canvas). **Use when** one actor/object must transform through several states. **Watch:** pin length — long pins with empty breaths feel unresponsive; always show progress or chapter marker; make it reversible.

## Render-sequence / video scrub (camera dolly / flythrough)
Scroll scrubs a pre-rendered image sequence or video: zoom into a galaxy (messier), fly into a rendered city (meet48 — verified pre-rendered sequence scrubbed by scroll), zoom through a chip (b3), dive toward a rendered actor/world. This is the normal way to get a world actor: render the flight first, then let scroll pilot it. **Use when** the project is a world/ecosystem with spatial parts, or one actor must be approached/orbited/entered. The world must be a specific rendered place (island diorama, city, galaxy — §0 p), not abstract shapes in fog and not code-modeled geometry. **Watch:** heaviest class; poster first frame (never black), cap frames/DPR, pause offscreen, lighter mobile sequence, never let text become illegible over bright scenes.

## Rendered actor state change
One rendered actor shown in successive rendered states, crossfaded/masked/scrubbed by scroll: robot → cube → coin (chaingpt), logo → block → server body (b3), stone head → coin → city (metropolis chapters). **Use when** one character/object carries the funnel. Each state is its own render with material/lighting baked in; code choreographs the transition. **Watch:** states must read as the same actor transforming, not a slideshow of unrelated images; keep one state per chapter question.

## Premium living background — per-chapter field or continuous world
Either each chapter gets its own premium background with its own effect (rendered environment, animated theme field with material/depth/light — dust, particles, atmosphere — scrubbed backdrop sequence), or one strong continuous world runs through the whole site and visibly transforms with scroll (messier universe, superverse color interpolation, meet48 flight, marble-bust dust field changing per chapter). **Mandatory in one of the two forms** (SKILL.md §0 h, q): flat solid color, simple gradient, plain color-per-chapter swap, or static backdrop behind every chapter fails — owner rejected simple backgrounds twice on 2026-12-31. The background is born from the project theme, same as the actor, at the same premium standard — and it is **light** (§0 r): premium light field with material/depth/light and vivid color well placed. Cinematic dark, dark fog, dark panels, and near-black worlds fail however alive they are; a reference's dark world (messier universe, Metropolis near-black field) transfers as mechanism only, recolored onto light. Black only as text/line/outline detail. **Watch:** background must stay calm where text sits (§0 o) — living does not mean busy behind type.

## Premium rich-image cards / floating rendered objects
Cards whose faces **are** rich rendered scenes/illustrations, tilted, floating, parallaxing at different depths/speeds in the living background, giant type sandwiching depth where it helps (Metropolis floating illustrated cards + art cubes + phase cards; buildon meme cards; portrait tiles). **Use when** the project is a catalog/gallery/event/playful world. The only card allowed (SKILL.md §0 i, q). **Watch:** simple text cards, uniform tiles, icon/gradient placeholder faces, bento of text boxes, and stacked dark cards all fail — if removing the image leaves a title + two lines that still "work", it was a simple text card and fails. Owner, 2026-12-31: "cards também não quero esses simples".

## Morph one rendered actor
A single rendered actor transforms without cuts through the story via rendered states: sphere → logo → extruded block → server → orbit (b3); black hole → orbital center (messier); robot → cube faces → coin (chaingpt). **Use when** logo/product/character shape is strong. The actor must be bespoke and recognizable (robot, server body, part, character — SKILL.md §0 p); morphing code-modeled generic rings/crystal/prism through chapters is still generic geometry and fails. The freeze-into-diagram ending (animation stops, becomes labeled infographic) is the payoff — plan it.

## Mask / clip reveal
Shape acts as window: logo layer widens into video mask (superverse), keyhole interior fragments into mask drawing (nullmask), image revealed by clip on scroll (buildon keywords). **Use when** revealing hidden content is the product metaphor (privacy, inside the product, gameplay).

## Horizontal scroll climax
Pinned section; vertical scroll slides a horizontal strip (buildon meme gallery). **Use once**, as climax, for galleries/catalogs that benefit from accumulation. **Watch:** viewport voids, touch affordance, strip length.

## Marquee filled / outline
Infinite ticker rows; alternate filled type and outline type to contrast chapters (buildon). **Use for** playful energy, partner rows, credibility bands (chaingpt awards). **Watch:** marquee as content substitute; duplicated loops; speed vs. readability.

## Drag strip
Tilted card strip the visitor drags, cursor naming the gesture ("DRAG" seal, buildon). **Use for** playful catalogs/memes. **Watch:** affordance must survive touch (visible hint, not cursor-only).

## Rolodex ghost titles
Stacked titles, active solid, neighbors translucent above/below, paragraph swaps (superverse trilogy). **Use for** 3-part frameworks (Distribution/Innovation/Unification). **Watch:** ghost contrast and legibility mid-transition.

## Color field chapter cut
Hard background color change = new chapter, no fade (overflow, superverse interpolation variant) — between **light vivid chapter fields** only; a cut or wipe into a black/dark base fails (§0 r), black survives as line/outline detail inside the wipe. **Use to** mark funnel stages. Pair with section color in nav (overflow bottom bar) so color means chapter consistently.

## Sheet slide
Full sheets slide over the previous scene (b3 second half). **Use after** a canvas story to return to editorial content without losing momentum. Each sheet one material/color.

## Orbit map
Products as bodies on rings around a center (messier, b3 rails). **Use when** ecosystem parts relate to a core. **Watch:** identical orbs teach nothing — differentiate by size/color/icon, label legibly, explain groupings.

## Stroke-draw diagram
Circuit lines draw themselves with scroll, pulses travel them, nodes light in order (messier economy, nullmask cable pulse). **Use to** teach flow: money, data, verification. End state must be a readable diagram, not decoration.

## Parallax layers
Rendered layers move at different speeds: starfields, orbiting icons (Super), art cubes/cards leaking from a media card (Metropolis), letter collage (b3 architects), mascot cards. **Use for** depth in one scene. **Watch:** bubbles/letters passing over text; motion sickness; reduced-motion.

## Text outline / filled alternation
Giant type alternating solid and outline, sometimes over video (superverse "SUPER", chaingpt titles, buildon marquees). **Use for** chapter titles and emphasis hierarchy. **Watch:** outline over busy backgrounds dies; keep one filled anchor per screen.

## Rotating seal
Circular text badge rotating slowly, often with arrow (buildon). **Use as** scroll cue / playful punctuation. One per site.

## Cursor naming the gesture
Custom cursor becomes a label: DRAG, HOLD, PLAY (buildon; b3 hidden HOLD TO PLAY). **Use when** interaction is non-obvious. **Watch:** touch devices have no cursor — duplicate the hint in layout; never hide the only interaction (b3's game).

## Supporting micro-effects (library raw material)
- **Number roll** (NumberFlow): live price/cost/proof numbers changing while watched.
- **Spring layout morph** (Motion): component state changes, shared-element transitions.
- **Beam / animated list / dock** (Magic UI, one maximum, restyled): route drawing, live verifications.
- **Split/blur text reveal** (React Bits, one maximum, recolored): display type entrance.
- **Glass pill** (hand CSS first): one floating control over living background.
- **Drag-and-drop** (dnd kit): tools only, never marketing decoration.
