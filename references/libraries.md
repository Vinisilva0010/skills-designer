# Component / Animation Libraries — Raw Material, Never Identity

Verified against READMEs on 2026-12-30. Choose by need **after** identity and signature mechanism are decided. A library's default look shipping recognizable in a screenshot = generic = rejected.

## 1. Affect UI — agent mechanism UI (best for serious AI-agent sites)
- Repo: https://github.com/flohoeller/affectui — active, ~3k stars.
- License: MIT for free part. Pro is paid one-time (reported $249 individual / $699 team); largest agent views (Agent Tree, Trace Waterfall, Agent Inbox, Context Map, Agent Handoff) and full app screens are Pro, not in repo.
- Stack: React 19 required, TS or JS, Next/Vite/Remix/plain. No Tailwind, no CSS setup: each item is one self-contained `.tsx` with styles inside.
- Install: `npx shadcn@latest add https://www.affectui.com/r/reaction-bar.json` (per item) or copy file from repo. MCP: `claude mcp add --transport http affectui https://www.affectui.com/api/mcp`.
- Gives: UI for AI agents — runs, tool calls, traces with cost per step, handoffs, approvals, context window, decision inbox — plus general inputs/menus/charts. ~75 free items of 332 claimed.
- Best: agent tools/demos where the interface must explain what the agent is doing (tool call, trace, approval, cost). Only library here built for agent mechanism.
- Risks: young (live Oct 2026), no versioned releases to pin, React 19 only, free set may lack the exact view — never design around a Pro component without buying. Restyle or it reads as someone else's dashboard.

## 2. NumberFlow — live numbers
- Repo: https://github.com/barvian/number-flow — ~8k stars, maintained.
- License: MIT. Dependency-free custom element; React/Vue/Svelte/vanilla wrappers; Intl formatting; respects motion preference.
- Install: `npm i @number-flow/react` / `npm i number-flow`.
- Best: price, token cost, proof stats, any number changing while the visitor watches. One hero number or live readout, not decoration on every stat.
- Risks: no scientific notation / RTL yet. Tiny bundle; safe default.

## 3. Magic UI — microinteractions (highest generic risk)
- Repo: https://github.com/magicuidesign/magicui — ~25k stars, active.
- License: MIT free library; Pro templates separate.
- Stack: React + TypeScript + Tailwind + Motion, shadcn companion, copy-in source.
- Install: `npx shadcn@latest add @magicui/dock` (per component).
- Gives: 150+ animated components: beams, marquees, docks, animated lists, text effects, backgrounds, copy buttons, progress.
- Best: **one** supporting microinteraction after identity (beam drawing a route, animated list of live verifications, dock in playful project).
- Risks: default look (dark, neon glow, gradient, bento) is exactly the banned pattern and instantly recognizable. Never hero, never background system, never more than one signature-adjacent effect. Copy-in = no auto updates.

## 4. Liquid Glass React — Apple-style glass (stale, heavy)
- Repo: https://github.com/rdev/liquid-glass-react — ~7k stars, v1.1.1.
- License: MIT. React (peer reported >=19 in npm; verify at install).
- Install: `npm install liquid-glass-react`, wrap in `<LiquidGlass>`.
- Best: playful sites only — one floating pill nav/control over a living background.
- Risks: last push 2025-06-13 (stale); Safari/Firefox don't show refraction, so identity cannot depend on it; ~33KB gzipped + backdrop-filter cost on weak phones. Prefer hand CSS `backdrop-filter` + border highlight unless refraction is the signature. Glass cards as system: banned.

## 5. dnd kit — drag and drop (tools only)
- Repo: https://github.com/clauderic/dnd-kit — ~18k stars, active.
- License: MIT. Framework-agnostic core + DOM layer + React/Vue/Svelte/Solid/vanilla adapters. Legacy `@dnd-kit/core` 6.3.1 is the old line — do not copy old examples.
- Install (current React line): `npm install @dnd-kit/react @dnd-kit/dom` — verify against dndkit.com/react/quickstart at build time.
- Best: sortable lists, boards, configurators, admin scheduling. Accessible keyboard/screen-reader path.
- Risks: API transition (0.5 line); overkill for one simple list (native drag or Motion Reorder may suffice). Never add drag to a marketing page to look interactive.

## 6. Bézier Easing — signature curves
- Repo: https://github.com/gre/bezier-easing — mature, v3.2.0.
- License: MIT, zero dependencies, TS declarations.
- Install: `npm install bezier-easing`. `BezierEasing(x1,y1,x2,y2)` returns an easing function with CSS cubic-bezier semantics.
- Best: define the site's 2–3 signature eases once; reuse in canvas/WebGL/scroll scrub/NumberFlow timings. Invisible infrastructure, zero generic look.
- Risks: almost none. Don't invent a new curve per component. CSS-only motion needs no library.

## 7. Motion — component-state engine (formerly Framer Motion)
- Repo: https://github.com/motiondivision/motion — ~37k stars, very active.
- License: MIT core; Motion+ paid tier (premium APIs/examples) — do not assume.
- Stack: React 18.2+/19, vanilla JS, Vue. Hybrid WAAPI + ScrollTimeline engine.
- Install: `npm install motion`, import `{ motion } from "motion/react"`.
- Best: default engine for React component states everywhere — springs, layout/shared-element transitions, exit animations, gestures, stagger. Pairs with GSAP ScrollTrigger + Lenis for scroll-film narrative; Motion does not replace scroll choreography design.
- Risks: fade/slide-up defaults = generic SaaS if used as entrance recipe on every section. Springs follow grammar tokens, not random bounce.

## 8. React Bits — animated text/backgrounds (one per site, recolored)
- Repo: https://github.com/DavidHDev/react-bits — ~42–45k stars, active.
- License: **MIT + Commons Clause** — free use inside your sites/apps; may NOT sell/redistribute/host the components themselves as a competing product/bundle.
- Stack: copy-in source, JS/TS × CSS/Tailwind flavors (pick TS-TW for Next/TS/Tailwind). Some components pull three/ogl/gsap/motion — check before adding.
- Install: `npx shadcn@latest add @react-bits/SplitText-TS-TW` or `npx jsrepo@latest add https://reactbits.dev/r/SplitText-TS-TW`.
- Best: playful projects, one text reveal or one shader background recolored to identity material.
- Risks: second-highest generic risk — aurora/galaxy/particles + split text is the current template look. Heavy backgrounds break performance budget if stacked. One component per site, restyled, or none.

## 9. Animate UI — shadcn primitives with spring feel
- Repo: https://github.com/imskyleen/animate-ui — ~5.4k stars, v2.4.6.
- License: **MIT + Commons Clause** (LICENSE.md governs). Free in product; may not sell/redistribute components themselves.
- Stack: React + TypeScript + Tailwind + Motion on shadcn/ui primitives. Requires existing shadcn project.
- Install: `npm install @animate-ui/react motion` then `npx @animate-ui/cli@latest animate accordion` (single) — avoid `animate all`.
- Best: tools/dashboards already on shadcn: toggles, accordion, dialog, buttons, loading states with spring feel.
- Risks: useless without shadcn; codemod rewrites imports (pin and review diff); animating every primitive breaks restraint.

## Selection table

| Need | Library | Why |
|---|---|---|
| Show what an AI agent is doing | Affect UI (free items) | Built for agent mechanism; explains in 3s |
| Live number / price / cost / proof | NumberFlow | Dependency-free, aligned digits, reduced-motion |
| React component states, layout morph | Motion | Default engine, MIT, maintained |
| Scroll-film pinned scenes | GSAP ScrollTrigger + Lenis + Motion for states | None of the nine replaces scroll choreography |
| Signature easing in canvas/scroll | Bézier Easing | Zero-dep curve token |
| Sortable list/board in a tool | dnd kit (`@dnd-kit/react`) | Accessible, maintained new line |
| shadcn toggles/accordion feel | Animate UI (selective) | Same API, spring primitives |
| One playful text/background moment | React Bits (one, recolored) | Widest variation; restyle or template |
| One beam/marquee/dock support effect | Magic UI (one, restyled) | Raw material only; default banned |
| Floating glass pill | Hand CSS first; Liquid Glass only if refraction is signature | Stale, partial browser support, heavy |
| Serious crypto/AI identity | None as style — identity brief first, then Motion + NumberFlow + maybe Affect UI | Library look = generic |

## Rules
- Commons Clause (React Bits, Animate UI): fine inside sites/products; never bundle/resell components as a kit/template. Selling a site that *uses* them is fine; selling the pack is not.
- Pro tiers (Affect UI Pro, Magic UI Pro, Motion+): never design around paid components without explicit purchase decision.
- Copy-in libraries don't auto-update: record component + date in the repo, diff on re-install.
- Verify at build time: React version, Tailwind presence, shadcn `components.json`.
