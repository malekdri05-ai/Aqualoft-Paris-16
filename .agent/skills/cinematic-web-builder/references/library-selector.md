# Library Selector

When to use GSAP, Framer Motion, CSS-only, or combinations.

---

## Decision Tree

```
Is the output a React / Next.js app?
├── YES → Use Framer Motion for transitions + GSAP for scroll sections
└── NO → Is it a multi-page HTML site (multiple .html files)?
    ├── YES → Use GSAP + Barba.js
    └── NO → Is it a single HTML file?
        ├── YES → Use GSAP (+ ScrollTrigger, + plugins as needed)
        └── NO → Does the user need zero JavaScript?
            ├── YES → CSS-only
            └── NO → GSAP (default)
```

---

## When to use GSAP

**Best for:**
- Single-page HTML builds
- Multi-page HTML with Barba.js
- Complex scroll-driven sequences
- Pinned sections, scrubbing
- CounterUp, SplitText, ScrambleText, MorphSVG
- Horizontal scroll panels
- Timeline-based hero sequences
- Maximum browser compatibility

**CDN setup (all plugins free as of 2024):**
```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.14/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.14/dist/ScrollTrigger.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.14/dist/ScrollSmoother.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.14/dist/SplitText.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.14/dist/Flip.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.14/dist/Observer.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.14/dist/ScrambleTextPlugin.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.14/dist/MorphSVGPlugin.min.js"></script>
<script>gsap.registerPlugin(ScrollTrigger, ScrollSmoother, SplitText, Flip, Observer, ScrambleTextPlugin, MorphSVGPlugin);</script>
```

---

## When to use Framer Motion

**Best for:**
- React / Next.js projects
- Page-level enter/exit transitions (AnimatePresence)
- Component-level micro-animations
- Gesture-driven interactions (drag, tap, hover)
- Shared layout animations (layoutId)
- When the whole codebase is already in React

**Basic setup:**
```bash
npm install framer-motion
```

```jsx
// _app.js or layout.tsx
import { AnimatePresence } from 'framer-motion';

export default function App({ Component, pageProps, router }) {
  return (
    <AnimatePresence mode="wait" initial={false}>
      <Component key={router.asPath} {...pageProps} />
    </AnimatePresence>
  );
}

// Each page component
import { motion } from 'framer-motion';
import { curtainVariants } from '@/variants/transitions'; // from presets.md

export default function Page() {
  return (
    <motion.div variants={curtainVariants} initial="initial" animate="animate" exit="exit">
      {/* page content */}
    </motion.div>
  );
}
```

**Combining with GSAP in React:**
```jsx
import { useGSAP } from '@gsap/react';
import gsap from 'gsap';
import ScrollTrigger from 'gsap/ScrollTrigger';
gsap.registerPlugin(ScrollTrigger, useGSAP);

function AnimatedSection() {
  const container = useRef(null);
  
  useGSAP(() => {
    // All GSAP code here — auto-cleanup on unmount
    gsap.from('.card', {
      y: 60, opacity: 0, stagger: 0.15,
      scrollTrigger: { trigger: container.current, start: 'top 80%' }
    });
  }, { scope: container });

  return <div ref={container}>{/* content */}</div>;
}
```

---

## When to use CSS-only

**Best for:**
- Lightweight sites where performance is critical
- Simple hover states and micro-interactions
- Fade-in on scroll via Intersection Observer + class toggle
- When GSAP/Framer would be overkill
- Email templates

**CSS-only scroll reveal pattern:**
```javascript
// Minimal Intersection Observer — no libraries needed
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => e.isIntersecting && e.target.classList.add('visible'));
}, { threshold: 0.15 });
document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
```
```css
.reveal { opacity: 0; transform: translateY(40px); transition: opacity 0.7s ease, transform 0.7s ease; }
.reveal.visible { opacity: 1; transform: translateY(0); }
```

**CSS hover effects:**
```css
/* Sliding button fill */
.btn { position: relative; overflow: hidden; }
.btn::before { content: ''; position: absolute; inset: 0; background: var(--accent); transform: translateX(-101%); transition: transform 0.4s cubic-bezier(0.76,0,0.24,1); z-index: -1; }
.btn:hover::before { transform: translateX(0); }

/* Line reveal underline */
.link { position: relative; }
.link::after { content: ''; position: absolute; bottom: 0; left: 0; width: 100%; height: 1px; background: currentColor; transform: scaleX(0); transform-origin: right; transition: transform 0.4s ease; }
.link:hover::after { transform: scaleX(1); transform-origin: left; }
```

---

## Multi-library combinations

| What you need | Use |
|---|---|
| Page transitions + scroll effects in React | Framer Motion (transitions) + GSAP (scroll) |
| Multi-page HTML site with transitions | GSAP + Barba.js |
| Simple site with one complex scroll section | CSS-only base + GSAP just for that section |
| Zero JS requirement + one animated element | CSS-only animations + SVG SMIL |
| Maximum effect, single HTML file | GSAP only (everything it needs is in the plugin suite) |

---

## Barba.js setup (for multi-page HTML)

```html
<script src="https://cdn.jsdelivr.net/npm/@barba/core"></script>
```

```javascript
// main.js — shared across all pages
barba.init({
  transitions: [/* from presets.md */],
  views: [{
    namespace: 'home',
    afterEnter() { initHomeAnimations(); }
  }]
});

// All pages need:
// <div data-barba="wrapper"> wrapping page content
// <div data-barba="container" data-barba-namespace="home"> around page-specific content
```