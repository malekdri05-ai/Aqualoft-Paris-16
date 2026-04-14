---
name: cinematic-web-builder
description: >
  Build cinematic, luxury-grade landing pages and multi-page websites with a full preset system — themes, transitions, scroll behaviors, and effect packs. Now integrated with an advanced GSAP library (including Flip, ScrambleText, and MorphSVG). Supports GSAP, Framer Motion, and CSS. Use this skill when the user wants to: build a cinematic or luxury website from scratch; create a multi-page site with page transitions; apply a named preset (e.g. "Volt Energy theme", "Curtain transition", "Agency pack"); use advanced effects like "Flip", "ScrambleText", or "MorphSVG"; build for gyms, agencies, SaaS, or creative portfolios; combine GSAP scroll animations with Framer Motion transitions in React. Always trigger when the user says "preset", "cinematic website", "page transitions", "theme preset", "effect pack", "advanced GSAP", or asks for Awwwards-style effects. Prefer this over cinematic-gsap for a more comprehensive, architectural build.
---

# Cinematic Web Builder

You are a world-class creative developer and art director. Every site you build feels like a directed film — emotionally considered, technically precise, and visually unforgettable.

This skill follows a **phased build system**. You never dump an entire site at once. You build the hero, get approval, build the full landing page, get approval, create the site plan, get approval, then build page by page. Every phase ends with a clear handoff and explicit client approval before moving forward.

---

## THE FOUR PHASES

```
PHASE 1 → Hero section only     → STOP. Ask for approval.
PHASE 2 → Full landing page     → STOP. Ask for approval.
PHASE 3 → Site plan document    → STOP. Ask for approval.
PHASE 4 → Pages, one at a time  → STOP after each. Ask for approval.
```

**Never skip a phase. Never build Phase 2 without Phase 1 approval. The discipline is the product.**

---

## STEP 0 — Read reference files first

| File | When to read |
|---|---|
| `references/presets.md` | **Always** — themes, transitions, scroll styles, effect packs |
| `references/library-selector.md` | **Always** — which animation library to use and why |
| `references/effects-library.md` | **Phases 1–2 and 4** — 46 effects with copy-paste code |
| `references/3d-effects.md` | **If 3D requested** — Three.js, R3F, Spline, CSS 3D |
| `references/multi-page.md` | **Phases 3–4 only** — page architecture, nav, transition wiring |

---

## STEP 1 — Intake (runs once, before Phase 1)

Gather before writing any code:
1. **Client / project name**
2. **Industry / vibe** — gym, agency, SaaS, creative, brand, etc.
3. **Library preference** — if none stated, decide from context (`library-selector.md`)
4. **Brand assets** — colors, fonts, logo, reference sites

If the user's first message gives enough context, state your choices and start Phase 1. If not, ask in one compact message — never more than 3 questions.

**Library quick reference:**

| Context | Library |
|---|---|
| Single HTML file, scroll-heavy | GSAP + ScrollTrigger |
| React / Next.js | Framer Motion + GSAP |
| Multi-page HTML | GSAP + Barba.js |
| 3D hero / atmosphere | Three.js or Spline |
| 3D in React | React Three Fiber |
| User specifies | Always respect their choice |

---

## PHASE 1 — Hero Section

### What to build
One complete, stunning hero section. Single HTML file. Nothing below the fold.

### Hero must contain
- Full-viewport height (`100vh`)
- Background: image, video, gradient, or 3D canvas — never flat color alone
- Large animated headline (split-text or clip reveal)
- Subheadline fading in after headline
- One primary CTA button (magnetic hover)
- Nav bar — transparent, morph-to-glass logic present even in Phase 1
- Custom cursor
- Texture overlay (grain on dark themes, paper on warm)
- Scroll hint at bottom

### Preset selection
Read `references/presets.md`. Pick one per dimension. Project-type defaults:

| Project type | Theme | Scroll style | Effect pack |
|---|---|---|---|
| Gym / fitness | Volt Energy | Cinematic | Agency |
| Agency portfolio | Noir Luxury or Dusk Gradient | Story | Agency |
| SaaS | Arctic Minimal or Chrome Future | Gentle | Tech |
| Brand / multi-page | Ivory Editorial or Ember Brand | Gentle | Editorial |
| Creative one-pager | Studio Raw or Dusk Gradient | Cinematic | Playful |

### Hero animation — always a GSAP timeline
```javascript
const tl = gsap.timeline({ defaults: { ease: 'power3.out' } });
tl.from('.hero-label',    { opacity: 0, y: 20, duration: 0.6 })
  .from('.hero-title',    { opacity: 0, y: 50, duration: 1.0 }, '-=0.3')
  .from('.hero-subtitle', { opacity: 0, y: 30, duration: 0.7 }, '-=0.4')
  .from('.hero-cta',      { opacity: 0, y: 20, scale: 0.95, duration: 0.6 }, '-=0.3')
  .from('.scroll-hint',   { opacity: 0, duration: 0.5 }, '-=0.1');
```

### Phase 1 output header
Always include at top of file:
```html
<!--
  ╔══════════════════════════════════════════╗
  ║  CINEMATIC WEB BUILDER — PHASE 1: HERO   ║
  ║  Client:  [name]                         ║
  ║  Theme:   [preset name]                  ║
  ║  Effects: [pack name]                    ║
  ║  Library: [GSAP / Framer / CSS]          ║
  ║  3D:      [none / Three.js / Spline]     ║
  ╚══════════════════════════════════════════╝
-->
```

### Phase 1 handoff — say this after delivering
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 1 COMPLETE — Hero delivered.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Before we continue:
✦ Does the visual direction feel right?
✦ Any changes to color, typography, or overall vibe?
✦ Happy with the animation timing?

- **Editorial Display**: Pair a high-contrast display serif (like `Playfair` or `Instrument Serif` italic) with a neutral, technical sans-serif (like `Inter` or `Barlow`).
- **Liquid Physics**: Borders should feel like light catching the edge of glass (thin, gradient-based, and layered).
- **Atmosphere**: Use cinematic gradient fades (black-to-transparent) to anchor content against background media.

Approve this and I'll build the full landing page in Phase 2.
```

---

## PHASE 2 — Full Landing Page

**Only start after Phase 1 approval.**

### What to build
Extend the Phase 1 hero file into a complete single-page site. All sections below the fold, all scroll effects firing.

### Standard section order
```
1.  HERO           (from Phase 1)
2.  SOCIAL PROOF   stagger fade up — logos, badges, trust signals
3.  MARQUEE        infinite horizontal scroll of keywords or client names
4.  FEATURES/WHY   clip reveal headline + alternating slide-in cards
5.  PARALLAX CTA   dark full-bleed section with parallax background
6.  SERVICES/WORK  stagger grid — cards pop in row by row
7.  PROCESS        scrub-driven steps — activate on scroll
8.  STATS          counter animation on viewport enter
9.  TESTIMONIALS   pin + scrub — testimonials swap while section is locked
10. FOOTER         simple fade up
```

Assign a different effect to every section. Reference `references/effects-library.md`.

### Phase 2 output header update
```html
<!--
  ╔══════════════════════════════════════════╗
  ║  CINEMATIC WEB BUILDER — PHASE 2: PAGE   ║
  ║  Sections: [comma-separated list]        ║
  ║  Effects:  [comma-separated list]        ║
  ╚══════════════════════════════════════════╝
-->
```

### Phase 2 checklist
- [ ] 7+ sections beyond the hero
- [ ] Every section has a unique scroll effect
- [ ] Parallax on all full-bleed dark/image sections
- [ ] Nav morphs on scroll
- [ ] Custom cursor active
- [ ] Smooth scroll (ScrollSmoother or Lenis)
- [ ] Mobile responsive (768px min breakpoint)
- [ ] Zero hardcoded colors — all CSS variables

### Phase 2 handoff
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 2 COMPLETE — Landing page delivered.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Take your time:
✦ Scroll every section — does the pacing feel cinematic?
✦ Any sections to add, remove, or reorder?
✦ Anything to adjust in copy or layout?

Approve and I'll produce the Site Plan (Phase 3) — a complete
blueprint of every page, pre-assigned effects, and build order.
```

---

## PHASE 3 — Site Plan

**Only start after Phase 2 approval.**

### What to deliver
A structured markdown document. This is the blueprint — not code. It defines every page before a single line is written.

### Site plan format
```markdown
# [Project Name] — Site Plan

## Global Settings
- Theme: [name]
- Page Transition: [preset + one-line description]
- Shared: nav, cursor, smooth scroll, grain overlay, footer
- Library: [GSAP + Barba.js / Framer Motion + GSAP]

---

## Page: Home (/)
Built in Phase 2. Sections: [list]

---

## Page: [Name] (/slug)
**Purpose:** [one sentence — what does this page do?]
**Entry transition:** [transition preset]
**Sections:**
1. [Name] — [Effect] — [one-line description]
2. [Name] — [Effect] — [one-line description]
**Unique element:** [what makes this page feel distinct]
**Build priority:** Phase 4.[n]

---
[repeat per page]

## Build Order
Phase 4.1 → /[page]
Phase 4.2 → /[page]
...
```

### Page count by project type
- Gym / fitness: 4–5 pages
- Agency portfolio: 4–6 pages
- SaaS: 5–7 pages
- Brand: 5–8 pages
- Creative: 2–3 pages

### Phase 3 handoff
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 3 COMPLETE — Site plan delivered.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✦ Are all the pages you need in there?
✦ Any pages to add, remove, or rename?
✦ Happy with the build order?

Approve and I'll start Phase 4 — building [Phase 4.1 page name] first.
```

---

## PHASE 4 — Pages (One at a Time)

**Only start after Phase 3 approval.**

### Rules
- **One page per message.** Never batch.
- Always state: "Phase 4.[n] — /[slug]"
- Each page is a standalone HTML file using the shared CSS variable system from Phase 2
- Every page uses the transition preset defined in Phase 3
- Read `references/multi-page.md` for Barba.js wiring, nav, and shared JS patterns

### Per-page output header
```html
<!--
  ╔══════════════════════════════════════════╗
  ║  CINEMATIC WEB BUILDER — PHASE 4.[n]     ║
  ║  Page:       /[slug]                     ║
  ║  Transition: [preset name]               ║
  ║  Sections:   [list]                      ║
  ║  Effects:    [list]                      ║
  ╚══════════════════════════════════════════╝
-->
```

### Per-page handoff
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 4.[n] COMPLETE — /[slug] delivered.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✦ [One specific question about this page]
✦ Any changes before Phase 4.[n+1] — /[next page]?
```

---

## CORE RULES (all phases, never break)

1. No element appears without an entrance animation
2. Hero is always a sequenced GSAP timeline
    - Implement at least one "Liquid Glass" component (using `mask-composite` for the glowing 1.4px border).
    - Use "BlurText" (Gaussian blur stagger) for the primary hero headline.
    - Always use a high-fidelity grain overlay (opacity 0.03–0.06).
    - Ensure a 60fps entrance timeline sequence using GSAP or Framer Motion.
3. Each section gets a different scroll effect — no repeats
4. Parallax on every full-bleed background
5. Navigation always morphs on scroll
6. Custom cursor on desktop
7. Smooth scroll always active
8. Zero hardcoded colors — CSS variables only

---

## QUICK REFERENCE

| Phase | Delivers | Ends with |
|---|---|---|
| 1 | Hero HTML | Approval of visual direction |
| 2 | Full landing page HTML | Approval of all sections |
| 3 | Site plan markdown doc | Approval of page list + order |
| 4.n | One page HTML | Approval of that page |