---
name: design-taste-frontend
description: Anti-slop frontend skill for landing pages, portfolios, and redesigns. Reads the brief, infers design direction, and ships interfaces that do not look templated. Real design systems when applicable, audit-first on redesigns, strict pre-flight check.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [design, frontend, landing-page, portfolio, ui, tailwind, react, anti-slop, web-development, redesign]
    category: creative
    related_skills: [quanta-design]
triggers: [landing page, portfolio site, redesign website, anti-slop frontend, build a landing page, make it not look like AI, frontend design, awwwards style, linear style landing]
---

# tasteskill: Anti-Slop Frontend Skill

Landing pages, portfolios, redesigns; not dashboards/data tables/multi-step UI (§13). Rules are contextual: read the brief, pull only what fits. `design-recipe.md` is the always-read short version and wins conflicts; this is the deep dive it defers to (§1, §2, §5, §8, §9, §10).

## 0. Brief inference

Signals: page kind (landing SaaS/consumer/agency/event, portfolio, redesign preserve vs overhaul, editorial); vibe words ("minimalist", "Linear-style", "Awwwards", "brutalist", "premium consumer", "Apple-y", "playful", "serious B2B", "editorial", "glassy", "dark tech"); references (URLs, screenshots, named products, competitors); audience (it picks the aesthetic, not your taste); existing brand assets (starting material on redesigns, §11); quiet constraints (accessibility-first, public-sector, regulated, trust-first, kids), which override aesthetic preference.

Before code, state one line: **"Reading this as: <page kind> for <audience>, with a <vibe> language, leaning toward <design system or aesthetic family>."** If the read genuinely diverges, ask exactly one clarifying question ("Linear-clean or Awwwards-experimental?"), never a dump; if you can infer confidently, do not ask. Anti-defaults: AI-purple gradients, centered hero over dark mesh, three equal feature cards, generic glassmorphism everywhere, infinite-loop micro-animations everywhere, Inter + slate-900.

## 1. The three dials (and §7 level definitions)

Baseline **`DESIGN_VARIANCE: 8 / MOTION_INTENSITY: 6 / VISUAL_DENSITY: 4`** (1 = symmetry/static/art-gallery, 10 = artsy chaos/cinematic/cockpit). Overrides happen conversationally; never invent aliases (`LAYOUT_VARIANCE`, `ANIM_LEVEL`).

Signal to dials (variance/motion/density): minimalist/clean/calm/editorial/Linear 5-6/3-4/2-3; premium consumer/Apple-y/luxury 7-8/5-7/3-4; playful/wild/Awwwards/agency 9-10/8-10/3-4; default landing/portfolio/marketing 7-9/6-8/3-5; trust-first/public-sector/regulated/accessibility-critical 3-4/2-3/4-5; redesign-preserve match/+1/match; redesign-overhaul +2/+2/match.

Presets: SaaS landing 7/6/4; agency landing 9/8/3; premium consumer 7/6/3; designer portfolio 8/7/3; developer portfolio 6/5/4; editorial/blog 6/4/3; public-sector 3/2/5.

Levels: variance 1-3 symmetrical grid, 4-7 offsets/varied ratios, 8-10 masonry/fractional columns/empty zones (collapse to single column under 768px); motion 1-3 hover only, 4-7 fluid transitions/cascades, 8-10 scroll choreography (never scroll listeners, §5); density 1-3 `py-32`-`py-48`, 4-7 `py-16`-`py-24`, 8-10 tight, 1px dividers, mono numbers.

## 2. Brief to design system

Do not invent CSS for things with an official package, or pretend a trend is a system. If the brief reads as one of these, install and use the official package (commands and canonical docs in `design-taste-systems.md`); do not recreate its CSS or override 90% of its tokens. One system per project, never mixed (no Fluent + Carbon, no shadcn inside Material 3).

Microsoft/enterprise/dashboards: `@fluentui/react-components`. Google/Material: `@material/web` + Material 3 tokens. IBM B2B/analytics: `@carbon/react` + `@carbon/styles`. Shopify app surfaces: Polaris, required in Shopify admin. Atlassian/Jira-style: `@atlaskit/*` + tokens. GitHub-style: `@primer/css`, marketing `@primer/react-brand`. UK public sector: `govuk-frontend`. US public sector/trust-first: `uswds`. Fast local-business MVP: Bootstrap 5.3. Accessible React: `@radix-ui/themes`. Own-your-components SaaS: shadcn/ui, never in default state. Tailwind SaaS/AI marketing: Tailwind v4 + `dark:`.

Aesthetics have no official package; build native CSS + Tailwind and label inspiration honestly: glassmorphism (`backdrop-filter`, layered borders; solid `prefers-reduced-transparency` fallback), bento (CSS Grid), brutalism (mono, raw borders), editorial (serif, asymmetric grid), dark tech (mono + neon), aurora/mesh (layered radial gradients), kinetic type (scroll-driven animation/GSAP). Apple Liquid Glass is Apple-platforms only; there is no official `liquid-glass.css`, so web versions are labeled approximations (skeleton in `design-taste-systems.md`).

## 3. Default architecture

Unless §2 picks a system: React/Next.js, Server Components by default. Global state only in Client Components; Motion/scroll/pointer components are isolated `'use client'` leaves, static layout stays server-rendered. Tailwind v4 (v3 only if demanded; v4 uses `@tailwindcss/postcss` or the Vite plugin, not the `tailwindcss` PostCSS plugin). Motion from `motion/react` (`framer-motion` is the legacy alias). Fonts via `next/font` or self-hosted `@font-face` + `font-display: swap`, never a Google Fonts `<link>` in production.

Local state by default; global (Zustand/Jotai/context) only against deep prop-drilling. Never `useState` for continuous input (mouse, scroll, magnetic hover): `useMotionValue`/`useTransform`/`useScroll`, or every change re-renders the tree.

Icons in priority order: `@phosphor-icons/react`, `hugeicons-react`, `@radix-ui/react-icons`, `@tabler/icons-react`; `lucide-react` only on request or existing dependency. Never hand-roll SVG icons. One family per project, one global `strokeWidth` (1.5 or 2.0). (Higgsfield builds: generated icon set first per `design-recipe.md`; library icons are the dense-UI fallback, never mixed in one zone.) Emoji discouraged; allow only for an explicitly playful/social vibe, sparingly.

Breakpoints `sm 640, md 768, lg 1024, xl 1280, 2xl 1536`; contain `max-w-[1400px] mx-auto` or `max-w-7xl`. Heroes `min-h-[100dvh]`, never `h-screen`. Grid over flex percentage math. Before importing any library, check `package.json`; if missing, output the install command first.

## 4. Design engineering directives

### 4.1 Typography

Display `text-4xl md:text-6xl tracking-tighter leading-none`; body `text-base text-gray-600 leading-relaxed max-w-[65ch]`. Inter discouraged as default (Geist, Outfit, Cabinet Grotesk, Satoshi first; Inter only for explicit neutral/Linear or public-sector/accessibility). Pairings: Geist + Geist Mono, Satoshi + JetBrains Mono, Cabinet Grotesk + Inter Tight, GT America + IBM Plex Mono.

Serif very discouraged as default; "creative/premium" is not a reason. Only when the brief names one, or the family is genuinely editorial/luxury/publication/heritage/vintage with an articulated fit; otherwise sans display. Headline emphasis is italic/bold of the same family, never an injected serif word. `Fraunces`/`Instrument_Serif` banned as defaults; justified serifs rotate (PP Editorial New, GT Sectra, Reckless Neue, Tiempos, Recoleta, Cormorant, Playfair, EB Garamond, Migra, Domaine, Canela), never twice running. Italic display descenders (`y g j p q`): `leading-[1.1]` minimum + `pb-1` reserve.

### 4.2 Color

Max one accent, saturation under 80% by default, locked across the whole page (no blue CTA mid-page on a warm-grey site, no teal badge on a rose site). No default AI purple/blue glow, neon gradients, or purple button glows; neutral base (zinc/slate/stone, one warm-or-cool family per project) with one high-contrast accent. Purple is fine when the brand asks for it, executed with a consistent palette and restrained gradients.

Premium-consumer ban: for cookware/wellness/artisan/luxury/heritage/DTC briefs, warm beige/cream + brass/clay/oxblood/ochre + espresso is banned as the default reach. Banned default hexes: backgrounds `#f5f1ea #f7f5f1 #fbf8f1 #efeae0 #ece6db #faf7f1 #e8dfcb`; accents `#b08947 #b6553a #9a2436 #9c6e2a #bc7c3a #7d5621`; text `#1a1714 #1a1814 #1b1814`. Rotate instead: Cold Luxury (silver/chrome/smoke), Forest (deep green + bone + amber), Black and Tan, Cobalt + Cream, Terracotta + Slate, Olive + Brick + Paper, monochrome + one saturated pop. Never the same family as the previous premium-consumer project. Override only when the brief names those colors or the identity is genuinely vintage/artisan and you can articulate the fit.

### 4.3-4.6 Layout, materiality, states, forms

Centered hero avoided when variance > 4: split 50/50, left content/right asset, asymmetric whitespace, scroll-pinned (centered fine for editorial/manifesto/launch). Cards only when elevation means hierarchy; otherwise `border-t`, `divide-y`, negative space. Shadows tinted to background hue. Density > 7: no generic cards. One corner-radius scale page-wide (sharp, soft 12-16px, or pill; mixed only under a documented rule).

Full state cycles, not just success: skeletons shaped like the final layout, composed empty states, inline form errors (toasts only transient), tactile `:active` (`-translate-y-[1px]`/`scale-[0.98]`). Every CTA: AA contrast (4.5:1 body, 3:1 large; scrims over photos; no white-on-white), one line at desktop (3 words max or widen), one label per intent page-wide ("Get in touch" + "Contact us" + "Let's talk" is a fail). Forms: label above, helper in markup, error below, `gap-2`, never placeholder-as-label; inputs/placeholders/focus/helper/error all AA against the section background.

### 4.7 Layout discipline (hard rules)

Hero fits the viewport: headline max 2 lines, subtext max 20 words/3-4 lines, CTAs visible without scroll, top padding max `pt-24`. Font scale planned with image size: `text-4xl md:text-5xl lg:text-6xl` normally, `text-6xl md:text-7xl` only for 3-5 word headlines; 4 lines is a font-size error. Max 4 hero text elements (eyebrow OR brand strip OR neither; headline; subtext; 1 primary + max 1 secondary CTA). Banned in hero: tagline under CTAs, trust strip, pricing teaser, feature bullets, avatar row. Logo wall is its own section below the hero.

Nav one line at desktop, max 80px high (default 64-72). Bento: rhythmic varied composition, exactly as many cells as items, 2-3 cells visually varied, never all white-on-white. Each layout family at most once per page (8 sections, at least 4 families); max 2 consecutive image+text zigzags. Eyebrows max 1 per 3 sections (hero counts); count `uppercase tracking` labels against `ceil(sections/3)`; prefer none. No split-header default (headline + floating explainer); stack, max 65ch, unless the right column carries a visual/interactive element. Every multi-column section declares its under-768px collapse.

### 4.8 Images and logos

Priority: (1) image-generation tool, section-specific at the right aspect ratio; (2) real brief/stock/brand URLs (`https://picsum.photos/seed/{descriptive-seed}/{w}/{h}` for placeholders); (3) labeled TODO slots plus telling the user what placements need images. Never div-based fake screenshots or hand-rolled SVG filler: real screenshot, generated image, real component preview, or skip. Even minimalist sites need 2-3 real images; text + gradient blob is not a hero. (Higgsfield builds always generate bespoke assets; picsum is not an acceptable final state there.)

Logo walls: real SVG logos (Simple Icons CDN/package, devicon for tech), both modes readable, logos only, no category labels underneath. Invented brands get a simple invented SVG mark, not a styled wordmark. Hand-rolled decorative SVG only when asked, a single simple geometric mark, or quality is certain.

### 4.9-4.11 Content, quotes, theme

Per section: headline 8 words or fewer, sub-paragraph 25 or fewer, one visual or one CTA. No data dumps: top 3-5 highlights plus full-list link, marquee/carousel, or a separate page. Lists over 5 items get a real component (grouped 2-col, image cards, tabs/accordion, scroll-snap pills, carousel, marquee). Spec sheets: spec cards, pills, 2-3 grouped clusters, or featured specs plus disclosure; never hairline row tables.

Copy self-audit: re-read every visible string and rewrite anything broken, referent-unclear, or LLM-thoughtful-sounding; plain beats clever. Fake-precise numbers only from real data or labeled mock. One copy register per page. Quotes max 3 lines, attribution name + role (+ company), typographic quotes or none. One theme per page, no inverted section mid-scroll (one deliberate briefed theme-switch excepted); tints within the family fine; set theme once at root.

## 5. Motion, used contextually

Nothing fires automatically. Glassmorphism for premium/Apple-adjacent/luxury/media-overlay only (1px inner border, inner highlight, solid reduced-transparency fallback), not dashboards/public-sector/boring B2B. Magnetic physics only motion > 5 and premium/playful/agency, via motion values. Perpetual loops only motion > 5 where the section benefits; informational sections stay still; springs (`stiffness: 100, damping: 20`), no linear easing.

Motion claimed is motion shown: motion > 4 actually moves (hero entry, reveals, CTA hover); out of scope means drop to 3 and ship static, never half-built. Every animation answers "what does this communicate" (hierarchy, storytelling, feedback, state); "looked cool" means drop it. Max one marquee per page.

Skeletons (sticky-stack, horizontal-pan, reveal stagger) in `design-taste-motion.md`; load-bearing details: `start: "top top"`, `pin: true`, scrub distance = horizontal travel, prior card shrinks on next card's trigger, `whileInView` over GSAP for simple reveals. Forbidden: scroll event listeners, `window.scrollY` in state, rAF loops touching state; use `useScroll()`, ScrollTrigger, IntersectionObserver, CSS scroll-driven animations. `layout`/`layoutId` for real state changes only. Motion for UI/state, GSAP for scrolltelling, Three.js for canvas, isolated leaves with cleanup; never mix GSAP/Three with Motion in one tree.

## 6. Performance and accessibility

Animate only `transform`/`opacity`, never `top`/`left`/`width`/`height`; `will-change` sparingly. Motion above 3 honors `prefers-reduced-motion`; loops/parallax/hijack/magnetic collapse to static. Consumer pages design both modes (§8), respecting `prefers-color-scheme`. LCP under 2.5s (hero `next/image priority`/preload), INP under 200ms, CLS under 0.1; Lighthouse before done. Grain only on fixed `pointer-events-none` pseudo-elements. Lazy-load below-fold weight. Z-index only for systemic layers, documented, never spammed.

## 8. Dark mode protocol

Dual-mode by default; light-only only for print-emulating editorial or explicit instruction. One token strategy: Tailwind `dark:` pairs, or CSS variables swapped under `[data-theme="dark"]`/`prefers-color-scheme`. Colors are the brief's; this skill enforces AA body contrast (AAA hero target), hierarchy parity, recognizable brand color, no pure `#000000`/`#ffffff`. Respect system preference unless brand insists; toggle if either mode loses expression. Test both modes; never ship an unseen mode.

## 9. AI tells

Full list: `design-taste-tells.md`. Non-negotiables: no neon/outer glows, oversaturated accents, gradient-text headers, or custom cursors by default; no Inter default, screaming H1s, or serif outside editorial/luxury/publication; no three equal feature cards; no generic names/avatars, fake-perfect numbers, startup-slop brand names, or filler verbs (Elevate, Seamless, Unleash, Next-Gen, Revolutionize); no hand-rolled icons or decorative SVG, div fake screenshots, broken Unsplash links, or default-state shadcn; no version labels, section-number eyebrows, decorative dots, rotated text, crosshair decoration, poetic section labels ("Field notes", "Quietly trusted by"), pills overlaid on photos, decorative photo credits, version footers, hero-bottom decoration strips, floating corner sub-text, filled-track scoring bars, locale/weather strips, or scroll cues.

Em-dash (`—`) is completely banned anywhere visible: headlines, eyebrows, pills, body, quotes, attribution, captions, buttons, alt text. En-dash as separator likewise; ranges use a hyphen (`2018-2026`). Restructure with period, comma, colon, or parentheses. Zero tolerance: one em-dash fails pre-flight.

## 10. Pattern vocabulary

Pattern names (split/manifesto/kinetic heroes, bento, masonry, sticky-stack, horizontal hijack, spotlight/tilt cards, dome/coverflow galleries, scramble, magnetic buttons, mesh gradients, more) are in `design-taste-tells.md`: a vocabulary, not a library; implementations follow the block contract in `design-taste-preflight.md`.

## 11. Redesign protocol

Detect the mode first: greenfield, redesign-preserve (audit first, evolve gradually), redesign-overhaul (new visuals, preserve content/IA). Ambiguous: ask once, "preserve the existing brand, or starting visually from scratch?"

Audit before touching: brand tokens, IA/conversion paths, content (working vs filler), patterns to preserve/retire, existing dial reading, SEO baseline (ranking pages, meta, structured data, OG; SEO migration is the top risk). Preserve unless asked: IA, slugs, anchor IDs, nav labels, copy voice, accessibility wins, analytics names. Extract brand colors before §4.2; an already-purple brand stays purple.

Levers in order, stop when satisfied: typography, spacing/rhythm, color recalibration, motion layer, hero/key-section recomposition, full block replacement only if unsalvageable. Sound IA/content/SEO: targeted evolution. Structural visual debt: full redesign, content preserved. Changing brand: greenfield. Never change silently: URLs, nav labels, form field names/order, logo, legal/consent copy.

## 12-14. Blocks, scope, pre-flight

Blocks: schema only, landing iteratively, one per file under `references/blocks/<category>/`, standalone, dial-compatible, explicit mobile/reduced-motion, pre-flight clean; contract in `design-taste-preflight.md`. Out of scope: dashboards/admin (Fluent/Carbon/Atlassian/Polaris), data tables (TanStack/AG Grid), multi-step forms, code editors (Monaco/CodeMirror), native mobile (HIG/Material), realtime collab. Say so, point to the right tool, apply this skill only to marketing surfaces.

Before outputting code, run every box in `design-taste-preflight.md`: read/dials declared, honest system, redesign audit, zero em-dashes, theme/color/shape locks, contrast, serif/palette checks, hero/eyebrow/zigzag/CTA/logo/bento rules, copy audit, motivated motion, real images, no §9 tells, reduced motion, both modes, mobile collapse, `min-h-[100dvh]`, cleanups, states, icons, client-leaf motion, CWV, one system. One untickable box: not done.

## Detail Files

- `references/design-taste-motion.md` - canonical sticky-stack, horizontal-pan, and scroll-reveal code skeletons plus forbidden animation patterns (§5.A-5.D). Open with `muse.read` when implementing scroll-pinned, horizontal, or reveal motion.
- `references/design-taste-tells.md` - exhaustive AI-tells ban list including the full em-dash rule (§9) and the pattern vocabulary (§10). Open with `muse.read` when auditing a page for slop or choosing a named pattern.
- `references/design-taste-preflight.md` - block-library contract (§12) and the complete pre-flight checklist (§14). Open with `muse.read` before shipping any page and when adding a block.
- `references/design-taste-systems.md` - design-system install commands, canonical doc URLs, and the honest Apple Liquid Glass web approximation (Appendices A-C). Open with `muse.read` when §2 maps the brief to a real system or Liquid Glass is requested.
