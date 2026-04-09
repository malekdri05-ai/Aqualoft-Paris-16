# Effects Library

Ready-to-use effect code for GSAP, Framer Motion, and CSS. Each effect includes a section comment label to use in your output.

---

## TABLE OF CONTENTS

**GSAP Effects**
1. Hero Timeline Sequence
2. Split Text Reveal
3. Clip Reveal (straight)
4. Clip Reveal (diagonal)
5. Stagger Fade Up
6. Parallax Background
7. Counter Stats
8. Marquee / Infinite Scroll
9. Horizontal Scroll Panel
10. Pinned Scrub Scene
11. Sticky Stacking Cards
12. SVG Path Draw
13. Curtain Reveal (overlapping panels)
14. Layered Zoom Scroll
15. Variable Font Wave
16. ScrambleText Headline
17. MorphSVG Shape Shift
18. Flip Layout Transition
19. Kinetic Typography (per-character scroll)
20. Preloader + Hero Sequence
21. 3D Card Tilt on Mouse Move
22. Morphing Navbar
23. Telemetry Typewriter
24. Diagnostic Shuffler
25. EKG Waveform SVG
26. Scanning Laser Line
27. Sliding Button Hover
28. Text Velocity Skew
29. Image Distortion Grid
30. Spotlight Cursor
31. BlurText Headline (gaussian blur stagger)

**Framer Motion Effects**
31. Spring Card Entrance
32. Shared Layout (layoutId) Gallery
33. Gesture Drag Carousel
34. Staggered List
35. Viewport Reveal (whileInView)
36. Motion Path Follow
37. Orchestrated Section Reveal
38. Parallax useScroll Hook

**CSS-Only Effects**
39. Sliding Button Fill
40. Line Underline on Hover
41. Shimmer Loading Skeleton
42. Floating Label Input
43. CSS Scroll-Driven Animation (modern)
44. Grain Texture Overlay
45. CSS 3D Perspective Card
46. Neon Glow Pulse
47. Liquid Glass Utility (mask-composite border)
48. Liquid Glass Strong (high-blur frosted)

**→ 3D Effects** — read `references/3d-effects.md` for all 3D builds:
- Three.js: Floating Particle Field
- Three.js: Interactive 3D Product Viewer
- Three.js: Scroll-Linked 3D Scene
- Three.js: Shockwave Ripple on Click
- Three.js: Morphing Geometry Hero
- Spline: Embed + Event Triggers
- CSS 3D: Perspective Section Flip
- CSS 3D: Rotating Cube Navigation
- React Three Fiber: Animated 3D Card Grid
- React Three Fiber: Environment-Lit Product Showcase

---

## GSAP EFFECTS

### Effect 1: Hero Timeline Sequence
`<!-- EFFECT: Hero Timeline -->`
```javascript
function initHero() {
  const tl = gsap.timeline({ defaults: { ease: 'power3.out' } });
  tl.from('.hero-label', { opacity: 0, y: 20, duration: 0.6 })
    .from('.hero-title', { opacity: 0, y: 40, duration: 0.9 }, '-=0.3')
    .from('.hero-subtitle', { opacity: 0, y: 30, duration: 0.7 }, '-=0.5')
    .from('.hero-cta', { opacity: 0, y: 20, scale: 0.95, duration: 0.6 }, '-=0.4')
    .from('.hero-media', { opacity: 0, scale: 1.05, duration: 1.2, ease: 'power4.out' }, '-=0.8')
    .from('.hero-scroll-hint', { opacity: 0, duration: 0.5 }, '-=0.2');
}
```

---

### Effect 2: Split Text Reveal
`<!-- EFFECT: Split Text -->`
```javascript
// Requires SplitText plugin
function splitReveal(selector) {
  const elements = document.querySelectorAll(selector);
  elements.forEach(el => {
    const split = new SplitText(el, { type: 'lines,words', linesClass: 'split-line' });
    // Each line gets overflow:hidden wrapper
    document.querySelectorAll('.split-line').forEach(line => {
      line.style.overflow = 'hidden';
    });
    gsap.from(split.words, {
      y: '110%',
      opacity: 0,
      duration: 1,
      stagger: 0.04,
      ease: 'power4.out',
      scrollTrigger: { trigger: el, start: 'top 85%' }
    });
  });
}
splitReveal('h1, h2');
```

---

### Effect 3: Clip Reveal (straight)
`<!-- EFFECT: Clip Reveal -->`
```javascript
gsap.utils.toArray('.clip-reveal').forEach(el => {
  gsap.from(el, {
    clipPath: 'inset(0 100% 0 0)',
    duration: 1.2,
    ease: 'power4.inOut',
    scrollTrigger: { trigger: el, start: 'top 80%' }
  });
});
```

---

### Effect 4: Clip Reveal (diagonal)
`<!-- EFFECT: Diagonal Clip Reveal -->`
```javascript
gsap.utils.toArray('.diagonal-reveal').forEach(el => {
  gsap.from(el, {
    clipPath: 'polygon(0 100%, 100% 100%, 100% 100%, 0 100%)',
    duration: 1.3,
    ease: 'power4.out',
    scrollTrigger: { trigger: el, start: 'top 80%' }
  });
  // Target state: polygon(0 0%, 100% 0%, 100% 100%, 0 100%)
});
```

---

### Effect 5: Stagger Fade Up
`<!-- EFFECT: Stagger Fade Up -->`
```javascript
gsap.utils.toArray('.stagger-section').forEach(section => {
  const items = section.querySelectorAll('.stagger-item');
  gsap.from(items, {
    y: 50, opacity: 0,
    stagger: { each: 0.12, ease: 'power2.out' },
    duration: 0.8, ease: 'power3.out',
    scrollTrigger: { trigger: section, start: 'top 75%' }
  });
});
```

---

### Effect 6: Parallax Background
`<!-- EFFECT: Parallax Background -->`
```javascript
gsap.utils.toArray('.parallax-section').forEach(section => {
  const bg = section.querySelector('.parallax-bg');
  if (!bg) return;
  gsap.to(bg, {
    yPercent: -30,
    ease: 'none',
    scrollTrigger: { trigger: section, start: 'top bottom', end: 'bottom top', scrub: 1 }
  });
});
```
```css
.parallax-section { position: relative; overflow: hidden; }
.parallax-bg { position: absolute; inset: -20%; will-change: transform; background-size: cover; background-position: center; }
```

---

### Effect 7: Counter Stats
`<!-- EFFECT: Counter Stats -->`
```javascript
gsap.utils.toArray('.counter').forEach(counter => {
  const target = +counter.dataset.target;
  gsap.from({ val: 0 }, {
    val: target, duration: 2, ease: 'power2.out',
    scrollTrigger: { trigger: counter, start: 'top 85%', once: true },
    onUpdate: function() { counter.textContent = Math.round(this.targets()[0].val).toLocaleString(); }
  });
});
```
```html
<span class="counter" data-target="1250">0</span>
```

---

### Effect 8: Marquee (Infinite horizontal scroll)
`<!-- EFFECT: Marquee -->`
```javascript
function initMarquee() {
  const track = document.querySelector('.marquee-track');
  const clone = track.innerHTML;
  track.innerHTML += clone; // duplicate for seamless loop
  gsap.to(track, {
    xPercent: -50,
    ease: 'none',
    duration: 20,
    repeat: -1
  });
  // On hover: pause
  track.addEventListener('mouseenter', () => gsap.globalTimeline.pause());
  track.addEventListener('mouseleave', () => gsap.globalTimeline.resume());
}
```
```css
.marquee { overflow: hidden; }
.marquee-track { display: flex; width: max-content; gap: 48px; align-items: center; }
```

---

### Effect 9: Horizontal Scroll Panel
`<!-- EFFECT: Horizontal Scroll -->`
```javascript
const panels = gsap.utils.toArray('.h-panel');
const totalWidth = panels.length * window.innerWidth;

gsap.to(panels, {
  xPercent: -100 * (panels.length - 1),
  ease: 'none',
  scrollTrigger: {
    trigger: '.h-scroll-container',
    pin: true, scrub: 1,
    end: () => `+=${totalWidth}`,
    snap: 1 / (panels.length - 1)
  }
});
```
```css
.h-scroll-container { display: flex; flex-wrap: nowrap; width: 400vw; /* panels * 100vw */ }
.h-panel { width: 100vw; height: 100vh; flex-shrink: 0; }
```

---

### Effect 10: Pinned Scrub Scene
`<!-- EFFECT: Pinned Scene -->`
```javascript
const tl = gsap.timeline({
  scrollTrigger: {
    trigger: '.scrub-section',
    start: 'top top', end: '+=300%',
    pin: true, scrub: 1
  }
});
tl.from('.scrub-text-1', { opacity: 0, y: 30 })
  .to('.scrub-text-1', { opacity: 0, y: -30 })
  .from('.scrub-text-2', { opacity: 0, y: 30 })
  .to('.scrub-text-2', { opacity: 0, y: -30 })
  .from('.scrub-image', { scale: 0.8, opacity: 0 });
```

---

### Effect 11: Sticky Stacking Cards
`<!-- EFFECT: Sticky Stack -->`
```javascript
const cards = gsap.utils.toArray('.stack-card');
cards.forEach((card, i) => {
  ScrollTrigger.create({
    trigger: card,
    start: `top ${80 - i * 5}px`,
    pin: true, pinSpacing: false,
    onEnter: () => {
      if (i > 0) gsap.to(cards[i-1], { scale: 0.95, filter: 'blur(2px)', duration: 0.4 });
    }
  });
});
```

---

### Effect 12: SVG Path Draw
`<!-- EFFECT: SVG Draw -->`
```javascript
gsap.utils.toArray('.draw-path').forEach(path => {
  const length = path.getTotalLength();
  gsap.set(path, { strokeDasharray: length, strokeDashoffset: length });
  gsap.to(path, {
    strokeDashoffset: 0,
    ease: 'none', duration: 1.5,
    scrollTrigger: { trigger: path, start: 'top 80%', scrub: 0.5 }
  });
});
```

---

### Effect 13: Curtain Reveal (overlapping panels)
`<!-- EFFECT: Panel Curtain -->`
```javascript
const panels = gsap.utils.toArray('.curtain-panel');
gsap.to(panels, {
  xPercent: -100,
  stagger: 0.1,
  ease: 'power3.inOut',
  duration: 1,
  scrollTrigger: { trigger: '.curtain-container', start: 'top 60%' }
});
```

---

### Effect 14: Layered Zoom Scroll (Telescope)
`<!-- EFFECT: Zoom Scroll -->`
```javascript
gsap.timeline({
  scrollTrigger: {
    trigger: '.zoom-section',
    start: 'top top', end: '+=150%',
    pin: true, scrub: 1
  }
})
.to('.zoom-image', { scale: 1.4, ease: 'none' })
.to('.zoom-text-left', { x: '-20vw', opacity: 0, ease: 'none' }, 0)
.to('.zoom-text-right', { x: '20vw', opacity: 0, ease: 'none' }, 0)
.from('.zoom-reveal-text', { opacity: 0, scale: 0.8, ease: 'none' }, 0.5);
```

---

### Effect 15: Variable Font Wave
`<!-- EFFECT: Variable Font Wave -->`
```javascript
// Requires a variable font with 'wght' axis
const headline = document.querySelector('.wave-headline');
const split = new SplitText(headline, { type: 'chars' });
split.chars.forEach((char, i) => {
  gsap.to(char, {
    fontVariationSettings: `'wght' 800`,
    duration: 1, repeat: -1, yoyo: true,
    ease: 'sine.inOut',
    delay: i * 0.08
  });
});
```

---

### Effect 16: ScrambleText Headline
`<!-- EFFECT: Scramble Text -->`
```javascript
// Requires ScrambleTextPlugin
gsap.to('.scramble-text', {
  duration: 1.5,
  scrambleText: { text: '{original}', chars: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789', speed: 0.5 },
  scrollTrigger: { trigger: '.scramble-text', start: 'top 80%', once: true }
});
```

---

### Effect 17: MorphSVG Shape Shift
`<!-- EFFECT: MorphSVG -->`
```javascript
// Requires MorphSVGPlugin
gsap.to('#shape-a', {
  morphSVG: '#shape-b',
  duration: 1.5, ease: 'power3.inOut',
  scrollTrigger: { trigger: '.morph-section', start: 'top 70%' }
});
// Both SVG paths must be in the DOM; #shape-b can be hidden
```

---

### Effect 18: Flip Layout Transition
`<!-- EFFECT: Flip Layout -->`
```javascript
// Requires Flip plugin
const items = document.querySelectorAll('.grid-item');
const toggleBtn = document.querySelector('.layout-toggle');

toggleBtn.addEventListener('click', () => {
  const state = Flip.getState(items);
  container.classList.toggle('list-view'); // CSS changes layout
  Flip.from(state, { duration: 0.7, ease: 'power3.inOut', stagger: 0.05 });
});
```

---

### Effect 19: Kinetic Typography (per-character)
`<!-- EFFECT: Kinetic Type -->`
```javascript
const chars = new SplitText('.kinetic-text', { type: 'chars' }).chars;
chars.forEach((char, i) => {
  gsap.to(char, {
    y: () => (i % 2 === 0 ? -20 : 20),
    ease: 'none',
    scrollTrigger: { trigger: char, start: 'top bottom', end: 'bottom top', scrub: true }
  });
});
```

---

## FRAMER MOTION EFFECTS

### Effect 20: Spring Card Entrance
`<!-- EFFECT: Spring Entrance -->`
```jsx
import { motion } from 'framer-motion';

const cardVariants = {
  hidden: { opacity: 0, y: 60, scale: 0.95 },
  visible: (i) => ({
    opacity: 1, y: 0, scale: 1,
    transition: { delay: i * 0.1, type: 'spring', stiffness: 100, damping: 15 }
  })
};

function Card({ data, index }) {
  return (
    <motion.div
      custom={index}
      initial="hidden"
      whileInView="visible"
      viewport={{ once: true, amount: 0.3 }}
      variants={cardVariants}
    >
      {/* card content */}
    </motion.div>
  );
}
```

---

### Effect 21: Shared Layout Gallery (layoutId)
`<!-- EFFECT: Shared Layout -->`
```jsx
import { motion, AnimatePresence } from 'framer-motion';
import { useState } from 'react';

function Gallery({ items }) {
  const [selected, setSelected] = useState(null);
  return (
    <>
      <div className="grid">
        {items.map(item => (
          <motion.div key={item.id} layoutId={item.id} onClick={() => setSelected(item)}>
            <img src={item.thumb} alt={item.title} />
          </motion.div>
        ))}
      </div>
      <AnimatePresence>
        {selected && (
          <motion.div className="lightbox" layoutId={selected.id} onClick={() => setSelected(null)}>
            <img src={selected.full} alt={selected.title} />
          </motion.div>
        )}
      </AnimatePresence>
    </>
  );
}
```

---

### Effect 22: Gesture Drag Carousel
`<!-- EFFECT: Drag Carousel -->`
```jsx
import { motion } from 'framer-motion';

function Carousel({ items }) {
  return (
    <div style={{ overflow: 'hidden' }}>
      <motion.div
        drag="x"
        dragConstraints={{ left: -(items.length - 1) * 320, right: 0 }}
        dragElastic={0.1}
        style={{ display: 'flex', gap: 24, cursor: 'grab' }}
        whileDrag={{ cursor: 'grabbing' }}
      >
        {items.map(item => (
          <motion.div key={item.id} style={{ width: 300, flexShrink: 0 }}>
            {/* item */}
          </motion.div>
        ))}
      </motion.div>
    </div>
  );
}
```

---

### Effect 23: Staggered List
`<!-- EFFECT: Stagger List -->`
```jsx
const container = {
  hidden: {},
  show: { transition: { staggerChildren: 0.1 } }
};
const item = {
  hidden: { opacity: 0, x: -20 },
  show: { opacity: 1, x: 0, transition: { type: 'spring', stiffness: 120 } }
};

function List({ items }) {
  return (
    <motion.ul variants={container} initial="hidden" whileInView="show" viewport={{ once: true }}>
      {items.map(i => <motion.li key={i.id} variants={item}>{i.text}</motion.li>)}
    </motion.ul>
  );
}
```

---

### Effect 24: Viewport Reveal (whileInView)
`<!-- EFFECT: Viewport Reveal -->`
```jsx
function Section({ children }) {
  return (
    <motion.section
      initial={{ opacity: 0, y: 40 }}
      whileInView={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.7, ease: [0.25, 0.46, 0.45, 0.94] }}
      viewport={{ once: true, amount: 0.2 }}
    >
      {children}
    </motion.section>
  );
}
```

---

## CSS-ONLY EFFECTS

### Effect 25: Sliding Button Fill
`<!-- EFFECT: CSS Button Slide -->`
```css
.btn { position: relative; overflow: hidden; padding: 14px 32px; border: 1px solid var(--accent); color: var(--accent); background: transparent; cursor: pointer; transition: color 0.4s; }
.btn::before { content: ''; position: absolute; inset: 0; background: var(--accent); transform: translateX(-101%); transition: transform 0.4s cubic-bezier(0.76, 0, 0.24, 1); z-index: -1; }
.btn:hover { color: var(--bg); }
.btn:hover::before { transform: translateX(0); }
```

---

### Effect 26: Line Underline on Hover
`<!-- EFFECT: CSS Link Underline -->`
```css
.link-reveal { position: relative; display: inline-block; }
.link-reveal::after { content: ''; position: absolute; bottom: -2px; left: 0; width: 100%; height: 1px; background: currentColor; transform: scaleX(0); transform-origin: right center; transition: transform 0.4s cubic-bezier(0.76, 0, 0.24, 1); }
.link-reveal:hover::after { transform: scaleX(1); transform-origin: left center; }
```

---

### Effect 27: Shimmer Loading Skeleton
`<!-- EFFECT: CSS Shimmer -->`
```css
.skeleton { background: linear-gradient(90deg, var(--surface) 25%, rgba(255,255,255,0.08) 50%, var(--surface) 75%); background-size: 200% 100%; animation: shimmer 1.5s infinite; border-radius: var(--radius); }
@keyframes shimmer { 0% { background-position: 200% 0; } 100% { background-position: -200% 0; } }
```

---

### Effect 28: Floating Label Input
`<!-- EFFECT: CSS Floating Label -->`
```css
.field { position: relative; }
.field input { width: 100%; padding: 20px 16px 8px; background: transparent; border: none; border-bottom: 1px solid var(--border); color: var(--text); font-size: 16px; outline: none; }
.field label { position: absolute; left: 16px; top: 14px; font-size: 14px; color: var(--text-muted); pointer-events: none; transition: all 0.3s ease; }
.field input:focus + label, .field input:not(:placeholder-shown) + label { top: 4px; font-size: 11px; letter-spacing: 0.1em; text-transform: uppercase; color: var(--accent); }
.field input::placeholder { opacity: 0; }
```

---

### Effect 29: CSS Scroll-Driven Animation (modern browsers)
`<!-- EFFECT: CSS Scroll-Driven -->`
```css
/* Fade in as element enters viewport — no JS needed */
@keyframes fadeUp { from { opacity: 0; translate: 0 40px; } to { opacity: 1; translate: 0 0; } }

.scroll-reveal {
  animation: fadeUp linear both;
  animation-timeline: view();
  animation-range: entry 0% entry 30%;
}
```

---

### Effect 30: Grain Texture Overlay (full CSS)
`<!-- EFFECT: CSS Grain -->`
```css
body::after {
  content: '';
  position: fixed; inset: 0;
  pointer-events: none; z-index: 9999;
  opacity: 0.04;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  background-size: 180px 180px;
}
/* For warm themes: opacity 0.06; for dark: 0.03–0.04 */
```

---

## NEW GSAP EFFECTS (20–30)

### Effect 20: Preloader + Hero Sequence
`<!-- EFFECT: Preloader -->`
```javascript
// Counting preloader that reveals itself, then fires hero entrance
function initPreloader() {
  const preloader = document.querySelector('.preloader');
  const counter = preloader.querySelector('.preloader-count');
  const bar = preloader.querySelector('.preloader-bar');

  const tl = gsap.timeline({
    onComplete: () => {
      document.body.style.overflow = '';
      initHero(); // fire hero entrance after preloader exits
    }
  });

  // Count 0 → 100
  tl.to({ val: 0 }, {
    val: 100, duration: 1.8, ease: 'power2.inOut',
    onUpdate: function () { counter.textContent = Math.round(this.targets()[0].val); }
  })
  // Bar fills
  .to(bar, { scaleX: 1, duration: 1.8, ease: 'power2.inOut' }, 0)
  // Clip the preloader away upward
  .to(preloader, { clipPath: 'inset(0 0 100% 0)', duration: 0.7, ease: 'power4.inOut' });
}
document.body.style.overflow = 'hidden';
window.addEventListener('load', initPreloader);
```
```css
.preloader { position: fixed; inset: 0; background: var(--bg); z-index: 10000; display: flex; align-items: center; justify-content: center; clip-path: inset(0 0 0% 0); }
.preloader-count { font-family: var(--font-display); font-size: clamp(80px, 15vw, 180px); color: var(--text); }
.preloader-bar { position: absolute; bottom: 0; left: 0; width: 100%; height: 3px; background: var(--accent); transform: scaleX(0); transform-origin: left; }
```

---

### Effect 21: 3D Card Tilt on Mouse Move
`<!-- EFFECT: 3D Card Tilt -->`
```javascript
document.querySelectorAll('.tilt-card').forEach(card => {
  card.addEventListener('mousemove', e => {
    const r = card.getBoundingClientRect();
    const x = (e.clientX - r.left) / r.width - 0.5;
    const y = (e.clientY - r.top) / r.height - 0.5;
    gsap.to(card, {
      rotateY: x * 20, rotateX: -y * 20,
      transformPerspective: 800,
      duration: 0.4, ease: 'power2.out'
    });
    // Shine layer follows mouse
    const shine = card.querySelector('.card-shine');
    if (shine) gsap.to(shine, { opacity: 0.15, x: x * 40, y: y * 40, duration: 0.4 });
  });
  card.addEventListener('mouseleave', () => {
    gsap.to(card, { rotateY: 0, rotateX: 0, duration: 0.7, ease: 'elastic.out(1, 0.5)' });
    const shine = card.querySelector('.card-shine');
    if (shine) gsap.to(shine, { opacity: 0, duration: 0.4 });
  });
});
```
```css
.tilt-card { transform-style: preserve-3d; will-change: transform; }
.card-shine { position: absolute; inset: 0; background: radial-gradient(circle at center, white, transparent 70%); pointer-events: none; opacity: 0; border-radius: inherit; }
```

---

### Effect 22: Morphing Navbar
`<!-- EFFECT: Morphing Navbar -->`
```javascript
const nav = document.getElementById('main-nav');
ScrollTrigger.create({
  start: 'top -80',
  onEnter: () => nav.classList.add('scrolled'),
  onLeaveBack: () => nav.classList.remove('scrolled'),
});
```
```css
#main-nav { position: fixed; top: 0; left: 0; right: 0; z-index: 100; display: flex; align-items: center; justify-content: space-between; padding: 28px 48px; transition: all 0.5s cubic-bezier(0.76, 0, 0.24, 1); }
#main-nav.scrolled { top: 12px; left: 20px; right: 20px; padding: 14px 28px; border-radius: 50px; background: rgba(10,10,10,0.85); backdrop-filter: blur(20px); border: 1px solid rgba(255,255,255,0.08); }
```

---

### Effect 23: Telemetry Typewriter
`<!-- EFFECT: Typewriter -->`
```javascript
function typewriter(selector, speed = 40) {
  document.querySelectorAll(selector).forEach(el => {
    const text = el.textContent;
    el.textContent = '';
    const cursor = document.createElement('span');
    cursor.className = 'tw-cursor'; el.appendChild(cursor);
    let i = 0;
    const st = ScrollTrigger.create({
      trigger: el, start: 'top 85%', once: true,
      onEnter: () => {
        const iv = setInterval(() => {
          if (i < text.length) { cursor.insertAdjacentText('beforebegin', text[i++]); }
          else clearInterval(iv);
        }, speed);
      }
    });
  });
}
typewriter('.typewriter');
```
```css
.tw-cursor { display: inline-block; width: 2px; height: 1em; background: var(--accent); margin-left: 2px; vertical-align: middle; animation: blink 0.7s step-end infinite; }
@keyframes blink { 50% { opacity: 0; } }
```

---

### Effect 24: Diagnostic Shuffler
`<!-- EFFECT: Shuffler -->`
```javascript
function initShuffler(container) {
  const cards = container.querySelectorAll('.shuffle-card');
  let current = 0;
  function showNext() {
    const prev = cards[current];
    current = (current + 1) % cards.length;
    const next = cards[current];
    gsap.timeline()
      .to(prev, { y: -20, opacity: 0, scale: 0.95, duration: 0.3, ease: 'power2.in',
        onComplete: () => { prev.style.display = 'none'; next.style.display = 'flex'; }
      })
      .from(next, { y: 30, opacity: 0, scale: 0.95, duration: 0.4, ease: 'back.out(1.5)' });
  }
  cards.forEach((c, i) => { c.style.display = i === 0 ? 'flex' : 'none'; });
  setInterval(showNext, 3000);
}
document.querySelectorAll('.shuffler').forEach(initShuffler);
```

---

### Effect 25: EKG Waveform SVG
`<!-- EFFECT: EKG Waveform -->`
```javascript
// Requires an SVG path with class .ekg-path
document.querySelectorAll('.ekg-path').forEach(path => {
  const len = path.getTotalLength();
  gsap.set(path, { strokeDasharray: len, strokeDashoffset: len });
  gsap.to(path, {
    strokeDashoffset: 0, duration: 1.5, ease: 'power2.inOut',
    scrollTrigger: { trigger: path, start: 'top 80%', once: true }
  });
  // After draw, pulse it
  gsap.to(path, {
    opacity: 0.3, duration: 1, repeat: -1, yoyo: true, ease: 'sine.inOut', delay: 1.5
  });
});
```
```html
<!-- SVG heartbeat path example -->
<svg viewBox="0 0 300 80" fill="none" xmlns="http://www.w3.org/2000/svg">
  <path class="ekg-path" d="M0 40 L60 40 L75 10 L90 70 L105 20 L120 60 L135 40 L300 40" stroke="var(--accent)" stroke-width="2"/>
</svg>
```

---

### Effect 26: Scanning Laser Line
`<!-- EFFECT: Laser Scan -->`
```javascript
function initLaser(container) {
  const laser = container.querySelector('.laser-line');
  gsap.to(laser, {
    x: container.offsetWidth,
    duration: 2, ease: 'none', repeat: -1,
    onRepeat: () => gsap.set(laser, { x: 0 })
  });
}
document.querySelectorAll('.laser-card').forEach(initLaser);
```
```css
.laser-card { position: relative; overflow: hidden; }
.laser-line { position: absolute; top: 0; left: 0; width: 2px; height: 100%; background: linear-gradient(to bottom, transparent, var(--accent), transparent); box-shadow: 0 0 12px var(--accent); opacity: 0.7; }
```

---

### Effect 27: Sliding Button Hover (GSAP)
`<!-- EFFECT: Magnetic Button -->`
```javascript
document.querySelectorAll('.btn-magnetic').forEach(btn => {
  btn.addEventListener('mousemove', e => {
    const r = btn.getBoundingClientRect();
    const x = (e.clientX - r.left - r.width / 2) * 0.3;
    const y = (e.clientY - r.top - r.height / 2) * 0.3;
    gsap.to(btn, { x, y, duration: 0.4, ease: 'power2.out' });
  });
  btn.addEventListener('mouseleave', () => {
    gsap.to(btn, { x: 0, y: 0, duration: 0.8, ease: 'elastic.out(1, 0.5)' });
  });
});
```

---

### Effect 28: Text Velocity Skew
`<!-- EFFECT: Velocity Skew -->`
```javascript
// Headlines skew in the direction of scroll speed — the Stripe/Linear feel
let lastY = 0, velocity = 0;
gsap.ticker.add(() => {
  const currentY = window.scrollY;
  velocity = (currentY - lastY) * 0.08;
  lastY = currentY;
  gsap.to('.velocity-text', { skewY: velocity, ease: 'power3.out', overwrite: true });
});
```

---

### Effect 29: Image Distortion Grid
`<!-- EFFECT: Image Distortion -->`
```javascript
// On hover, image warps using clip-path segments
function initDistortion(img) {
  const cols = 4, rows = 4;
  img.parentElement.style.position = 'relative';

  img.addEventListener('mousemove', e => {
    const r = img.getBoundingClientRect();
    const x = ((e.clientX - r.left) / r.width) * 100;
    const y = ((e.clientY - r.top) / r.height) * 100;
    // Push corners toward cursor
    const offset = 8;
    gsap.to(img, {
      clipPath: `polygon(
        ${x > 50 ? offset : 0}% ${y > 50 ? offset : 0}%,
        ${x > 50 ? 100 : 100 - offset}% ${y > 50 ? offset : 0}%,
        ${x > 50 ? 100 : 100 - offset}% ${y > 50 ? 100 : 100 - offset}%,
        ${x > 50 ? offset : 0}% ${y > 50 ? 100 : 100 - offset}%
      )`,
      duration: 0.4, ease: 'power2.out'
    });
  });
  img.addEventListener('mouseleave', () => {
    gsap.to(img, { clipPath: 'polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%)', duration: 0.6, ease: 'power3.out' });
  });
}
document.querySelectorAll('.distort-img').forEach(initDistortion);
```

---

### Effect 30: Spotlight Cursor
`<!-- EFFECT: Spotlight -->`
```javascript
// Dark section glows where the cursor is — the Apple hero effect
const spotlight = document.querySelector('.spotlight');
document.addEventListener('mousemove', e => {
  gsap.to(spotlight, {
    x: e.clientX, y: e.clientY,
    duration: 0.6, ease: 'power2.out'
  });
});
```
```css
.spotlight-section { position: relative; overflow: hidden; }
.spotlight { position: fixed; width: 600px; height: 600px; border-radius: 50%; background: radial-gradient(circle, rgba(var(--accent-rgb), 0.12) 0%, transparent 70%); pointer-events: none; z-index: 0; transform: translate(-50%, -50%); }
/* Set --accent-rgb as RGB values of your accent color, e.g. 212,255,0 for Volt Energy */
```

---

### Effect 31: BlurText Headline (gaussian blur stagger)
`<!-- EFFECT: BlurText -->`
```javascript
function initBlurText(id) {
  const el = document.getElementById(id);
  const text = el.innerText;
  el.innerHTML = '';
  const words = text.split(' ');
  words.forEach(word => {
    const span = document.createElement('span');
    span.className = 'blur-word';
    span.innerText = word + ' ';
    el.appendChild(span);
  });
  const wordsElements = el.querySelectorAll('.blur-word');
  gsap.to(wordsElements, {
    opacity: 1, y: 0, filter: 'blur(0px)',
    duration: 0.8, stagger: 0.1,
    scrollTrigger: { trigger: el, start: 'top 85%' },
    onStart: () => gsap.set(wordsElements, { y: 40, filter: 'blur(12px)', opacity: 0 })
  });
}
```
```css
.blur-word { display: inline-block; white-space: pre; will-change: transform, filter, opacity; }
```

---

## NEW FRAMER MOTION EFFECTS (36–38)

### Effect 36: Motion Path Follow
`<!-- EFFECT: Motion Path -->`
```jsx
import { motion, useScroll, useTransform } from 'framer-motion';
import { useRef } from 'react';

function PathFollower() {
  const ref = useRef(null);
  const { scrollYProgress } = useScroll({ target: ref, offset: ['start end', 'end start'] });
  const x = useTransform(scrollYProgress, [0, 1], ['-40vw', '40vw']);
  const y = useTransform(scrollYProgress, [0, 0.5, 1], ['0px', '-120px', '0px']);
  const rotate = useTransform(scrollYProgress, [0, 1], [0, 360]);

  return (
    <section ref={ref} style={{ height: '200vh', position: 'relative' }}>
      <motion.div style={{ x, y, rotate, position: 'sticky', top: '50vh' }}
        className="path-follower">
        {/* logo, icon, or decorative shape */}
      </motion.div>
    </section>
  );
}
```

---

### Effect 37: Orchestrated Section Reveal
`<!-- EFFECT: Orchestrated Reveal -->`
```jsx
const sectionVariants = {
  hidden: {},
  visible: { transition: { staggerChildren: 0.15, delayChildren: 0.2 } }
};
const childVariants = {
  hidden: { opacity: 0, y: 50, filter: 'blur(4px)' },
  visible: { opacity: 1, y: 0, filter: 'blur(0px)', transition: { duration: 0.8, ease: [0.25, 0.46, 0.45, 0.94] } }
};

function Section({ label, title, body, children }) {
  return (
    <motion.section variants={sectionVariants} initial="hidden" whileInView="visible" viewport={{ once: true, amount: 0.2 }}>
      <motion.p variants={childVariants} className="section-label">{label}</motion.p>
      <motion.h2 variants={childVariants}>{title}</motion.h2>
      <motion.p variants={childVariants}>{body}</motion.p>
      <motion.div variants={childVariants}>{children}</motion.div>
    </motion.section>
  );
}
```

---

### Effect 38: Parallax useScroll Hook
`<!-- EFFECT: Framer Parallax -->`
```jsx
import { useScroll, useTransform, motion } from 'framer-motion';
import { useRef } from 'react';

function ParallaxSection({ bgSrc, children, speed = 0.3 }) {
  const ref = useRef(null);
  const { scrollYProgress } = useScroll({ target: ref, offset: ['start end', 'end start'] });
  const y = useTransform(scrollYProgress, [0, 1], ['-30%', '30%']);

  return (
    <section ref={ref} style={{ position: 'relative', overflow: 'hidden' }}>
      <motion.div style={{ y, position: 'absolute', inset: '-30%', backgroundImage: `url(${bgSrc})`, backgroundSize: 'cover' }} />
      <div style={{ position: 'relative', zIndex: 1 }}>{children}</div>
    </section>
  );
}
```

---

## NEW CSS-ONLY EFFECTS (45–46)

### Effect 45: CSS 3D Perspective Card
`<!-- EFFECT: CSS 3D Card -->`
```css
.card-3d-wrapper { perspective: 1000px; }
.card-3d {
  transform-style: preserve-3d;
  transition: transform 0.6s cubic-bezier(0.23, 1, 0.32, 1);
  position: relative;
}
.card-3d:hover { transform: rotateY(12deg) rotateX(-6deg) scale(1.02); }
.card-3d .card-face { backface-visibility: hidden; }
.card-3d .card-back {
  position: absolute; inset: 0;
  transform: rotateY(180deg);
  background: var(--accent); color: var(--bg);
  display: flex; align-items: center; justify-content: center;
  backface-visibility: hidden;
}
/* Flip card: add .flipped class via JS to show back */
.card-3d.flipped { transform: rotateY(180deg); }
```

---

### Effect 46: Neon Glow Pulse
`<!-- EFFECT: Neon Glow -->`
```css
.neon-text {
  color: var(--accent);
  text-shadow:
    0 0 7px var(--accent),
    0 0 10px var(--accent),
    0 0 21px var(--accent),
    0 0 42px var(--accent);
  animation: neon-flicker 3s infinite alternate;
}
@keyframes neon-flicker {
  0%, 19%, 21%, 23%, 25%, 54%, 56%, 100% {
    text-shadow: 0 0 7px var(--accent), 0 0 21px var(--accent), 0 0 42px var(--accent);
  }
  20%, 24%, 55% { text-shadow: none; }
}

.neon-border {
  border: 1px solid var(--accent);
  box-shadow: 0 0 8px var(--accent), inset 0 0 8px rgba(var(--accent-rgb), 0.1);
  animation: neon-border-pulse 2s ease-in-out infinite alternate;
}
@keyframes neon-border-pulse {
  from { box-shadow: 0 0 8px var(--accent), inset 0 0 8px rgba(var(--accent-rgb), 0.1); }
  to   { box-shadow: 0 0 20px var(--accent), 0 0 40px var(--accent), inset 0 0 16px rgba(var(--accent-rgb), 0.2); }
}

---

### Effect 47: Liquid Glass Utility (mask-composite border)
`<!-- EFFECT: Liquid Glass -->`
```css
.liquid-glass {
  background: rgba(255, 255, 255, 0.01);
  background-blend-mode: luminosity;
  backdrop-filter: blur(4px);
  -webkit-backdrop-filter: blur(4px);
  border: none;
  box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.1);
  position: relative;
  overflow: hidden;
}

.liquid-glass::before {
  content: '';
  position: absolute; inset: 0;
  border-radius: inherit;
  padding: 1.4px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.45) 0%, rgba(255, 255, 255, 0.15) 20%, rgba(255, 255, 255, 0) 40%, rgba(255, 255, 255, 0) 60%, rgba(255, 255, 255, 0.15) 80%, rgba(255, 255, 255, 0.45) 100%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}
```

---

### Effect 48: Liquid Glass Strong (high-blur frosted)
`<!-- EFFECT: Liquid Glass Strong -->`
```css
.liquid-glass-strong {
  background: rgba(255, 255, 255, 0.01);
  background-blend-mode: luminosity;
  backdrop-filter: blur(50px);
  -webkit-backdrop-filter: blur(50px);
  border: none;
  box-shadow: 4px 4px 4px rgba(0, 0, 0, 0.05), inset 0 1px 1px rgba(255, 255, 255, 0.15);
  position: relative;
  overflow: hidden;
}

.liquid-glass-strong::before {
  content: '';
  position: absolute; inset: 0;
  border-radius: inherit;
  padding: 1.4px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.5) 0%, rgba(255, 255, 255, 0.2) 20%, rgba(255, 255, 255, 0) 40%, rgba(255, 255, 255, 0) 60%, rgba(255, 255, 255, 0.2) 80%, rgba(255, 255, 255, 0.5) 100%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}
```
```