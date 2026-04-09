# Multi-Page Architecture

Patterns for building cinematic multi-page sites — both HTML and React/Next.js.

---

## TABLE OF CONTENTS
1. [Site structure patterns](#site-structure-patterns)
2. [Navigation architecture](#navigation-architecture)
3. [HTML multi-page wiring](#html-multi-page-wiring-gsap--barbajs)
4. [React/Next.js multi-page wiring](#reactnextjs-multi-page)
5. [Page-by-page effect assignments](#page-by-page-effect-assignments)

---

## Site Structure Patterns

### Pattern A: Brand Website (5–8 pages)
```
/                   → Hero landing + feature overview
/about              → Story, team, values
/services           → What you offer (or /work for agencies)
/[service-slug]     → Individual service detail page
/contact            → Contact form + map
/blog (optional)    → Articles
```
**Recommended transition**: Curtain or Push
**Scroll style**: Gentle (most pages) + Cinematic (hero only)

### Pattern B: Agency Portfolio (4–6 pages)
```
/                   → Showreel hero + selected work grid
/work               → Full project grid
/work/[slug]        → Case study detail (heavy scroll animation)
/about              → Team + philosophy
/contact            → Single-focus contact page
```
**Recommended transition**: Morph or Dissolve
**Scroll style**: Cinematic on case studies, Snappy on main portfolio grid

### Pattern C: SaaS Product (5–7 pages)
```
/                   → Hero + features + social proof + pricing
/features           → Deep dive on capabilities
/pricing            → Pricing tiers
/about              → Company story
/blog               → Articles
/[slug]             → Blog post
```
**Recommended transition**: Dissolve or Push
**Scroll style**: Gentle

### Pattern D: Gym / Fitness Brand (4–5 pages)
```
/                   → High-energy hero + classes + trainers
/classes            → Class schedule or service grid
/trainers           → Team profiles
/membership         → Pricing / join CTA
/contact            → Location + hours
```
**Recommended transition**: Curtain or Shatter
**Scroll style**: Cinematic or Snappy

### Pattern E: Creative One-Pager with Subpages
```
/                   → Long scroll one-pager (sections = pseudo-pages)
/project/[slug]     → Separate detail pages for each project
/contact            → Focused contact page
```
**Recommended transition**: Morph
**Scroll style**: Story on home, Dissolve on detail pages

---

## Navigation Architecture

### The morphing nav (use on every build)
```html
<nav id="main-nav">
  <div class="nav-logo"><a href="/">BRAND</a></div>
  <ul class="nav-links">
    <li><a href="/about">About</a></li>
    <li><a href="/work">Work</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
  <a href="/contact" class="nav-cta btn-magnetic">Let's Talk</a>
  <button class="nav-burger" aria-label="Menu">
    <span></span><span></span>
  </button>
</nav>
```

```css
#main-nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  display: flex; align-items: center; justify-content: space-between;
  padding: 24px 48px;
  transition: all 0.4s cubic-bezier(0.76, 0, 0.24, 1);
}

/* Scrolled state — applied by JS */
#main-nav.scrolled {
  top: 16px;
  left: 24px; right: 24px;
  padding: 16px 28px;
  border-radius: 50px;
  background: rgba(10, 10, 10, 0.85);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.08);
}
```

```javascript
ScrollTrigger.create({
  start: 'top -80',
  onEnter: () => document.getElementById('main-nav').classList.add('scrolled'),
  onLeaveBack: () => document.getElementById('main-nav').classList.remove('scrolled'),
});
```

### Mobile menu (full-screen overlay)
```javascript
const burger = document.querySelector('.nav-burger');
const mobileMenu = document.querySelector('.mobile-menu');

burger.addEventListener('click', () => {
  const isOpen = mobileMenu.classList.contains('open');
  if (!isOpen) {
    mobileMenu.classList.add('open');
    gsap.timeline()
      .to(mobileMenu, { autoAlpha: 1, duration: 0.01 })
      .from('.mobile-menu-links li', { y: 40, opacity: 0, stagger: 0.08, ease: 'power3.out', duration: 0.6 });
  } else {
    gsap.to(mobileMenu, { autoAlpha: 0, duration: 0.3, onComplete: () => mobileMenu.classList.remove('open') });
  }
});
```

### Active page indicator
```javascript
// Highlight current page in nav
const currentPath = window.location.pathname;
document.querySelectorAll('.nav-links a').forEach(link => {
  if (link.getAttribute('href') === currentPath) link.classList.add('active');
});
```

---

## HTML Multi-Page Wiring (GSAP + Barba.js)

### Required HTML structure (every page)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <link rel="stylesheet" href="/css/main.css">
</head>
<body>

  <!-- SHARED: Custom cursor -->
  <div class="cursor"></div>
  <div class="cursor-follower"></div>

  <!-- SHARED: Page transition overlay (Curtain style) -->
  <div class="page-transition"></div>

  <!-- SHARED: Nav -->
  <nav id="main-nav"><!-- ... --></nav>

  <!-- PAGE-SPECIFIC content inside Barba wrapper -->
  <div data-barba="wrapper">
    <div data-barba="container" data-barba-namespace="home">
      <main><!-- page content --></main>
    </div>
  </div>

  <!-- SHARED: Footer -->
  <footer><!-- ... --></footer>

  <!-- Scripts -->
  <script src="/js/vendor/gsap.min.js"></script>
  <script src="/js/vendor/ScrollTrigger.min.js"></script>
  <script src="/js/vendor/barba.min.js"></script>
  <script src="/js/main.js"></script>
  <script src="/js/pages/home.js"></script><!-- page-specific -->
</body>
</html>
```

### main.js structure
```javascript
// main.js — runs on every page, before and after each transition

function initShared() {
  initCursor();
  initNav();
  initSmoothScroll();
  ScrollTrigger.refresh();
}

function killShared() {
  ScrollTrigger.getAll().forEach(t => t.kill());
}

// Cursor
function initCursor() { /* see Agency Pack in presets.md */ }

// Nav
function initNav() {
  ScrollTrigger.create({
    start: 'top -80',
    onEnter: () => document.getElementById('main-nav').classList.add('scrolled'),
    onLeaveBack: () => document.getElementById('main-nav').classList.remove('scrolled'),
  });
}

// Smooth scroll
function initSmoothScroll() {
  if (ScrollSmoother) {
    ScrollSmoother.create({ smooth: 1.5, effects: true });
  }
}

// Barba lifecycle
barba.hooks.afterLeave(() => killShared());
barba.hooks.afterEnter(() => initShared());

// Page-specific init map
const pageInits = {
  home: () => import('./pages/home.js').then(m => m.init()),
  about: () => import('./pages/about.js').then(m => m.init()),
  work: () => import('./pages/work.js').then(m => m.init()),
};

barba.hooks.afterEnter(({ next }) => {
  const ns = next.namespace;
  if (pageInits[ns]) pageInits[ns]();
});

// Initialize Barba with chosen transition preset
barba.init({
  transitions: [/* paste from presets.md */],
});

// First page load
initShared();
```

---

## React/Next.js Multi-Page

### File structure
```
/app (or /pages)
  layout.tsx          ← AnimatePresence lives here
  page.tsx            ← Home
  /about/page.tsx
  /work/page.tsx
  /work/[slug]/page.tsx
/components
  Nav.tsx
  Footer.tsx
  PageWrapper.tsx     ← motion.div with chosen transition
/variants
  transitions.ts      ← All transition variants from presets.md
/hooks
  useScrollAnimation.ts ← GSAP + ScrollTrigger hook
```

### layout.tsx
```tsx
'use client';
import { AnimatePresence } from 'framer-motion';
import { usePathname } from 'next/navigation';

export default function RootLayout({ children }) {
  const pathname = usePathname();
  return (
    <html>
      <body>
        <Nav />
        <AnimatePresence mode="wait" initial={false}>
          <div key={pathname}>{children}</div>
        </AnimatePresence>
        <Footer />
      </body>
    </html>
  );
}
```

### PageWrapper.tsx
```tsx
'use client';
import { motion } from 'framer-motion';
import { curtainVariants } from '@/variants/transitions'; // swap to chosen preset

export default function PageWrapper({ children }) {
  return (
    <motion.main
      variants={curtainVariants}
      initial="initial"
      animate="animate"
      exit="exit"
    >
      {children}
    </motion.main>
  );
}
```

### useScrollAnimation hook
```tsx
'use client';
import { useEffect, useRef } from 'react';
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
gsap.registerPlugin(ScrollTrigger);

export function useScrollAnimation(callback, deps = []) {
  const ref = useRef(null);
  useEffect(() => {
    const ctx = gsap.context(() => callback(ref), ref);
    return () => ctx.revert();
  }, deps);
  return ref;
}

// Usage in a component:
// const sectionRef = useScrollAnimation((ref) => {
//   gsap.from(ref.current.querySelectorAll('.card'), { y: 60, opacity: 0, stagger: 0.1, scrollTrigger: { trigger: ref.current } });
// });
// <section ref={sectionRef}>
```

---

## Page-by-Page Effect Assignments

When building a multi-page site, distribute effects so each page feels distinct:

| Page | Hero effect | Section effects | Special |
|---|---|---|---|
| Home | Full timeline sequence + Split Text | Clip reveal, stagger grid, parallax CTA, counters | Most effects here |
| About | Slow fade + oversized headline | Line reveals, horizontal scroll of timeline | Minimal — let story breathe |
| Services/Work | Grid reveal on scroll | Individual service: pin + scroll scene | Hover: color flood per item |
| Case Study | Immersive full-bleed image | Scrub-driven content reveal, sticky sidebar | Horizontal scroll gallery |
| Contact | Simple curtain open | Focus single form, no scroll effects | Magnetic submit button |
| Blog | Editorial fade | Card stagger on scroll | Progress bar per article |