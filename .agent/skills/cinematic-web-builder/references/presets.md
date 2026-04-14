# Presets Reference

All presets for the Cinematic Web Builder. Each preset is self-contained — copy the CSS variables and config into your build.

---

## TABLE OF CONTENTS
1. [Theme Presets](#theme-presets) — 8 themes
2. [Transition Presets](#transition-presets) — 6 page/section transitions
3. [Scroll Style Presets](#scroll-style-presets) — 5 scroll behaviors
4. [Effect Packs](#effect-packs) — 6 micro-interaction systems

---

## THEME PRESETS

### 1. Volt Energy
*Best for: gyms, fitness, sports, energy brands*
```css
:root {
  --bg: #0a0a0a;
  --bg-2: #111111;
  --text: #ffffff;
  --text-muted: #888888;
  --accent: #d4ff00;
  --accent-2: #a8cc00;
  --surface: #1a1a1a;
  --border: rgba(212, 255, 0, 0.15);
  --font-display: 'Bebas Neue', sans-serif;
  --font-body: 'DM Sans', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
  --radius: 4px;
  --grain: url("data:image/svg+xml,..."); /* see grain snippet below */
}
```
Google Fonts: `Bebas+Neue|DM+Sans:wght@300;400;500`
Aesthetic notes: Carbon fiber texture overlay, neon-acid accent, ultra-bold display type, aggressive tracking on headings (0.05em–0.1em), strong contrast blocks.

---

### 2. Noir Luxury
*Best for: agencies, premium brands, high-end services*
```css
:root {
  --bg: #0d0d0d;
  --bg-2: #161616;
  --text: #f5f5f0;
  --text-muted: #888882;
  --accent: #c9a96e;
  --accent-2: #a8844d;
  --surface: #1c1c1c;
  --border: rgba(201, 169, 110, 0.2);
  --font-display: 'Playfair Display', serif;
  --font-body: 'Suisse Intl', 'Inter', sans-serif;
  --font-label: 'Inter', sans-serif;
  --radius: 2px;
}
```
Google Fonts: `Playfair+Display:ital,wght@0,400;0,700;1,400|Inter:wght@300;400`
Aesthetic notes: Heavy grain overlay on hero, gold accent only for key moments (not overused), generous whitespace inside dark sections, section labels in 10px uppercase gold.

---

### 3. Arctic Minimal
*Best for: SaaS, fintech, B2B, productivity tools*
```css
:root {
  --bg: #fafafa;
  --bg-2: #f0f4f8;
  --text: #0f172a;
  --text-muted: #64748b;
  --accent: #3b82f6;
  --accent-2: #1d4ed8;
  --surface: #ffffff;
  --border: #e2e8f0;
  --font-display: 'Monument Extended', 'Inter', sans-serif;
  --font-body: 'Inter', sans-serif;
  --radius: 8px;
}
```
Google Fonts: `Inter:wght@300;400;500;600`
Aesthetic notes: No grain, no texture. Surgical whitespace. Blue accent used sparingly. Prefer subtle shadows over borders. Large numbers/stats as visual anchors.

---

### 4. Chrome Future
*Best for: tech startups, AI tools, crypto, gaming, dark SaaS*
```css
:root {
  --bg: #080808;
  --bg-2: #0f0f0f;
  --text: #e8e8e8;
  --text-muted: #666666;
  --accent: #7928ca;
  --accent-2: #ff0080;
  --accent-gradient: linear-gradient(135deg, #7928ca, #ff0080);
  --surface: #141414;
  --border: rgba(121, 40, 202, 0.25);
  --font-display: 'Syne', sans-serif;
  --font-body: 'Inter', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
  --radius: 6px;
}
```
Google Fonts: `Syne:wght@400;700;800|Inter:wght@300;400|JetBrains+Mono`
Aesthetic notes: Subtle grid lines in background, gradient glows behind key elements, scanline texture on dark sections, mono font for data/stats, gradient used on hero headline and key CTAs only.

---

### 5. Ivory Editorial
*Best for: fashion, restaurants, spas, luxury hospitality*
```css
:root {
  --bg: #f5f0e8;
  --bg-2: #ede8de;
  --text: #1a1a1a;
  --text-muted: #8b7355;
  --accent: #8b7355;
  --accent-2: #6b5a42;
  --surface: #faf8f3;
  --border: rgba(139, 115, 85, 0.2);
  --font-display: 'Cormorant Garamond', serif;
  --font-body: 'Jost', sans-serif;
  --radius: 0px;
}
```
Google Fonts: `Cormorant+Garamond:ital,wght@0,300;0,600;1,300|Jost:wght@300;400`
Aesthetic notes: Warm paper grain texture on hero. Display font at very large sizes (120px–180px on desktop). No radius on cards — sharp corners only. Generous line-height (1.8 on body). Thin horizontal rules as section dividers.

---

### 6. Ember Brand
*Best for: wellness, food, local businesses, organic/artisan brands*
```css
:root {
  --bg: #f7f0e6;
  --bg-2: #efe6d6;
  --text: #2d1b0e;
  --text-muted: #7a5c3a;
  --accent: #e8a87c;
  --accent-2: #c87d4e;
  --surface: #fdf8f2;
  --border: rgba(232, 168, 124, 0.3);
  --font-display: 'Cormorant Garamond', serif;
  --font-body: 'DM Sans', sans-serif;
  --radius: 12px;
}
```
Google Fonts: `Cormorant+Garamond:wght@300;400;600|DM+Sans:wght@300;400`
Aesthetic notes: Warm organic grain on backgrounds. Terracotta accent used generously (unlike gold). Rounded cards. Soft shadow: `0 8px 32px rgba(45,27,14,0.08)`. Earthy photography expected in hero.

---

### 7. Studio Raw
*Best for: architects, creative studios, design agencies, artists*
```css
:root {
  --bg: #ffffff;
  --bg-2: #f8f8f8;
  --text: #111111;
  --text-muted: #999999;
  --accent: #ff3333; /* or override with brand color */
  --accent-2: #cc0000;
  --surface: #ffffff;
  --border: #eeeeee;
  --font-display: 'Bebas Neue', sans-serif;
  --font-body: 'Freight Text Pro', 'Georgia', serif;
  --radius: 0px;
}
```
Google Fonts: `Bebas+Neue`
Aesthetic notes: Zero grain, zero texture. Pure white and black. The single accent color is used maximally on one element (one big word, one line, one button). Everything else is surgical. No decorative elements — let layout and scale do the work.

---

### 8. Dusk Gradient
*Best for: creative agencies, portfolio sites, AI/design tools*
```css
:root {
  --bg: #0f0c29;
  --bg-2: #1a1640;
  --text: #e8e6ff;
  --text-muted: #9d98c8;
  --accent: #a78bfa;
  --accent-2: #7c3aed;
  --accent-gradient: linear-gradient(135deg, #a78bfa, #ec4899);
  --surface: #1e1a3a;
  --border: rgba(167, 139, 250, 0.2);
  --font-display: 'Syne', sans-serif;
  --font-body: 'Inter', sans-serif;
  --radius: 16px;
}
```
Google Fonts: `Syne:wght@400;700;800|Inter:wght@300;400`
Aesthetic notes: Gradient blobs (blurred circles) as background decoration. Purple/pink gradient on display text and buttons. Glassmorphism cards: `background: rgba(255,255,255,0.05); backdrop-filter: blur(12px)`. Stars/particle field optional on hero.

---

### 9. Lux-Glass (Liquid Editorial)
*Best for: design agencies, AI products, high-end specialized services*
```css
:root {
  --bg: #020617; /* Deep Navy/Slate */
  --bg-2: #0f172a;
  --text: #ffffff;
  --text-muted: rgba(255,255,255,0.7);
  --accent: #00f5ff; /* Vibrant Aqua */
  --surface: rgba(255,255,255,0.01);
  --border: rgba(255, 255, 255, 0.1);
  --font-display: 'Instrument Serif', serif;
  --font-body: 'Barlow', sans-serif;
  --radius: 9999px; /* For pill designs */
}
```
Google Fonts: `Instrument+Serif:ital,wght@0,400;1,400|Barlow:wght@300;400;500;600`
Aesthetic notes: Liquid glass components with glowing 1.4px borders. Typography is the anchor: italic display serif paired with technical sans-serif. Cinematic black-to-transparent gradient fades (200px top / 300px bottom). High-blur backgrounds (50px+).

---

## CSS GRAIN TEXTURE SNIPPET (add to any dark theme)
```css
.grain-overlay {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 1000;
  opacity: 0.04;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
  background-size: 200px 200px;
}
```

---

## TRANSITION PRESETS

### 1. Curtain
A full-screen overlay slides across from left to right, hiding old content, then retracts to reveal new content. Classic luxury transition.
```javascript
// GSAP + Barba.js implementation
const curtain = document.querySelector('.page-curtain');

barba.init({
  transitions: [{
    name: 'curtain',
    async leave() {
      await gsap.to(curtain, { scaleX: 1, transformOrigin: 'left center', duration: 0.6, ease: 'power3.inOut' });
    },
    async enter() {
      gsap.set(curtain, { transformOrigin: 'right center' });
      await gsap.to(curtain, { scaleX: 0, duration: 0.6, ease: 'power3.inOut', delay: 0.1 });
    }
  }]
});

// Curtain element:
// <div class="page-curtain" style="position:fixed;inset:0;background:var(--accent);transform:scaleX(0);z-index:9999;"></div>
```
Framer Motion variant:
```javascript
export const curtainVariants = {
  initial: { clipPath: 'inset(0 100% 0 0)' },
  animate: { clipPath: 'inset(0 0% 0 0)', transition: { duration: 0.6, ease: [0.76, 0, 0.24, 1] } },
  exit: { clipPath: 'inset(0 0 0 100%)', transition: { duration: 0.6, ease: [0.76, 0, 0.24, 1] } }
};
```

---

### 2. Dissolve
Content blurs and fades to black, new content fades in from black. Cinematic cut.
```javascript
// GSAP
barba.init({
  transitions: [{
    name: 'dissolve',
    async leave({ current }) {
      await gsap.to(current.container, { opacity: 0, filter: 'blur(8px)', duration: 0.4, ease: 'power2.in' });
    },
    async enter({ next }) {
      gsap.set(next.container, { opacity: 0, filter: 'blur(8px)' });
      await gsap.to(next.container, { opacity: 1, filter: 'blur(0px)', duration: 0.5, ease: 'power2.out' });
    }
  }]
});
```
Framer Motion variant:
```javascript
export const dissolveVariants = {
  initial: { opacity: 0, filter: 'blur(8px)' },
  animate: { opacity: 1, filter: 'blur(0px)', transition: { duration: 0.5 } },
  exit: { opacity: 0, filter: 'blur(8px)', transition: { duration: 0.4 } }
};
```

---

### 3. Push
New page slides in from the right, old page pushes out to the left. Clean directional navigation.
```javascript
barba.init({
  transitions: [{
    name: 'push',
    async leave({ current }) {
      await gsap.to(current.container, { x: '-100%', duration: 0.6, ease: 'power3.inOut' });
    },
    async enter({ next }) {
      gsap.set(next.container, { x: '100%' });
      await gsap.to(next.container, { x: '0%', duration: 0.6, ease: 'power3.inOut' });
    }
  }]
});
```
Framer Motion variant:
```javascript
export const pushVariants = {
  initial: { x: '100%' },
  animate: { x: 0, transition: { duration: 0.6, ease: [0.76, 0, 0.24, 1] } },
  exit: { x: '-100%', transition: { duration: 0.6, ease: [0.76, 0, 0.24, 1] } }
};
```

---

### 4. Morph
A circle expands from the click point, filling the screen in the accent color, then contracts to reveal the new page.
```javascript
// GSAP - requires tracking click coordinates
let clickX = window.innerWidth / 2, clickY = window.innerHeight / 2;
document.querySelectorAll('a').forEach(a => {
  a.addEventListener('click', e => { clickX = e.clientX; clickY = e.clientY; });
});

const circle = document.querySelector('.morph-circle');
barba.init({
  transitions: [{
    name: 'morph',
    async leave() {
      const maxR = Math.hypot(Math.max(clickX, window.innerWidth - clickX), Math.max(clickY, window.innerHeight - clickY));
      circle.style.left = clickX + 'px'; circle.style.top = clickY + 'px';
      await gsap.to(circle, { scale: maxR / 50, duration: 0.7, ease: 'power3.in' });
    },
    async enter() {
      await gsap.to(circle, { scale: 0, duration: 0.6, ease: 'power3.out', delay: 0.1 });
    }
  }]
});
// Circle element: position:fixed, width:100px, height:100px, border-radius:50%, background:var(--accent), transform:scale(0), z-index:9999, translate:-50% -50%
```

---

### 5. Shatter
Page breaks into vertical strips that slide up and out of frame, revealing the new page underneath.
```javascript
// Create strips dynamically
function createStrips(n = 8) {
  const container = document.querySelector('.shatter-container');
  for (let i = 0; i < n; i++) {
    const strip = document.createElement('div');
    strip.style.cssText = `position:absolute;top:0;left:${(100/n)*i}%;width:${100/n}%;height:100%;background:var(--bg);z-index:9999;`;
    container.appendChild(strip);
  }
  return container.querySelectorAll('div');
}

barba.init({
  transitions: [{
    name: 'shatter',
    async leave() {
      const strips = createStrips();
      await gsap.to(strips, { y: '-100%', duration: 0.7, stagger: 0.05, ease: 'power3.in' });
    }
  }]
});
```

---

### 6. Flip
The entire viewport rotates 90° on the Y axis, revealing the new page mid-rotation.
```javascript
export const flipVariants = {
  initial: { rotateY: 90, opacity: 0 },
  animate: { rotateY: 0, opacity: 1, transition: { duration: 0.7, ease: [0.76, 0, 0.24, 1] } },
  exit: { rotateY: -90, opacity: 0, transition: { duration: 0.5 } }
};
// Requires: perspective on parent wrapper (1200px), preserve-3d
```

---

## SCROLL STYLE PRESETS

### 1. Cinematic
Aggressive, film-like. Heavy pinning, slow scrub, maximum parallax depth.
```javascript
const cinematicConfig = {
  scrub: 1.5,          // Lag behind scroll = more filmic
  pin: true,           // Pin sections liberally
  parallaxStrength: 0.4, // Background moves at 40% of scroll speed
  triggerStart: 'top 80%',
  ease: 'none'         // Scrub animations use no ease
};
// ScrollSmoother settings:
ScrollSmoother.create({ smooth: 2, effects: true, smoothTouch: 0.1 });
```

### 2. Gentle
Subtle, editorial. Soft fade-ups, no pinning, light parallax.
```javascript
const gentleConfig = {
  scrub: false,
  pin: false,
  parallaxStrength: 0.15,
  triggerStart: 'top 85%',
  duration: 0.8,
  ease: 'power2.out'
};
```

### 3. Snappy
Full-page section snapping. Each section takes the full viewport.
```javascript
// Using GSAP Observer
Observer.create({
  type: 'wheel,touch',
  onDown: () => goToSection(currentIndex - 1),
  onUp: () => goToSection(currentIndex + 1),
  tolerance: 10,
  preventDefault: true
});

function goToSection(i) {
  if (i < 0 || i >= sections.length || animating) return;
  animating = true;
  gsap.to(sections[i], { autoAlpha: 1, yPercent: 0, duration: 1, ease: 'power4.inOut',
    onComplete: () => { animating = false; currentIndex = i; }
  });
}
```

### 4. Story
Each section pins and plays a scene before releasing. Narrative-first.
```javascript
const storyConfig = {
  scrub: 1,
  pin: true,
  pinSpacing: true,
  anticipatePin: 1,
  triggerStart: 'top top',
  triggerEnd: '+=200%',  // Each section gets 200vh of scroll to tell its story
};
```

### 5. Float
Elements drift in from various directions, no pinning. Organic feel.
```javascript
const floatDirections = [
  { x: -60, y: 0 },   // from left
  { x: 60, y: 0 },    // from right
  { x: 0, y: 40 },    // from below
  { x: -40, y: -20 }, // from top-left
  { x: 40, y: -20 },  // from top-right
];
// Cycle through directions for each element in a section
elements.forEach((el, i) => {
  const dir = floatDirections[i % floatDirections.length];
  gsap.from(el, { ...dir, opacity: 0, duration: 1, ease: 'power3.out',
    scrollTrigger: { trigger: el, start: 'top 85%' }
  });
});
```

---

## EFFECT PACKS

### Agency Pack
The full luxury agency experience. Everything moves, everything reacts.

**Components included:**
- Morphing navbar (transparent → frosted glass pill on scroll)
- Magnetic CTA buttons (follow cursor on hover)
- Custom cursor (dot that scales + inverts on hover)
- ScrambleText on hero headline
- Counter stats (numbers count up on enter)
- Scroll progress bar at top of page

```javascript
// Morphing navbar
ScrollTrigger.create({
  start: 'top -80',
  onEnter: () => nav.classList.add('scrolled'),
  onLeaveBack: () => nav.classList.remove('scrolled'),
});
/* nav.scrolled: background: rgba(10,10,10,0.8); backdrop-filter: blur(20px);
   border-radius: 50px; border: 1px solid rgba(255,255,255,0.1); */

// Magnetic buttons
document.querySelectorAll('.btn-magnetic').forEach(btn => {
  btn.addEventListener('mousemove', e => {
    const r = btn.getBoundingClientRect();
    const x = e.clientX - r.left - r.width/2;
    const y = e.clientY - r.top - r.height/2;
    gsap.to(btn, { x: x * 0.3, y: y * 0.3, duration: 0.4, ease: 'power2.out' });
  });
  btn.addEventListener('mouseleave', () => gsap.to(btn, { x: 0, y: 0, duration: 0.6, ease: 'elastic.out(1,0.5)' }));
});

// Custom cursor
const cursor = document.querySelector('.cursor');
window.addEventListener('mousemove', e => gsap.to(cursor, { x: e.clientX, y: e.clientY, duration: 0.15 }));
document.querySelectorAll('a, button').forEach(el => {
  el.addEventListener('mouseenter', () => gsap.to(cursor, { scale: 3, duration: 0.3 }));
  el.addEventListener('mouseleave', () => gsap.to(cursor, { scale: 1, duration: 0.3 }));
});
```

---

### Editorial Pack
Let typography do the work. Minimal effects, maximum typographic drama.

**Components included:**
- Split Text Reveal (Effect 2, v2 Advanced Manual)
- Minimal cursor (small circle, no inversion)
- Staggered paragraph reveal (lines fade up sequentially)
- Horizontal rule that draws itself in on scroll (Effect 11)
- No magnetic buttons — underline-only hover style (Effect 26)

```javascript
// Line reveal setup
document.querySelectorAll('h1, h2, h3').forEach(el => {
  const wrapper = document.createElement('div');
  wrapper.style.overflow = 'hidden';
  el.parentNode.insertBefore(wrapper, el);
  wrapper.appendChild(el);
  gsap.from(el, { y: '100%', duration: 1, ease: 'power4.out',
    scrollTrigger: { trigger: wrapper, start: 'top 85%' }
  });
});

// HR draw-in
gsap.from('hr, .section-divider', { scaleX: 0, transformOrigin: 'left', duration: 1.2, ease: 'power3.out',
  scrollTrigger: { trigger: 'hr', start: 'top 90%' }
});
```

---

### Tech Pack
Data-driven. Feels like a live system dashboard.

**Components included:**
- Typewriter effect on hero tagline (Effect 22)
- ScrambleText on section headlines (Effect 15)
- MorphSVG icon shifts (Effect 16)
- Flip Layout filters (Effect 17)
- Monospace counter stats (Effect 6)
- Scan-line texture overlay (Effect 31, v1)
- Grid dot pattern backgrounds
- Glitch hover effect on images

```javascript
// Typewriter
function typewriter(el, text, speed = 50) {
  let i = 0; el.textContent = '';
  const cursor = document.createElement('span');
  cursor.style.cssText = 'animation: blink 0.7s infinite; font-weight:300;';
  cursor.textContent = '|'; el.appendChild(cursor);
  const interval = setInterval(() => {
    if (i < text.length) { cursor.insertAdjacentText('beforebegin', text[i++]); }
    else clearInterval(interval);
  }, speed);
}

// Glitch on hover
el.addEventListener('mouseenter', () => {
  gsap.timeline()
    .to(el, { skewX: 5, duration: 0.05 })
    .to(el, { skewX: -3, duration: 0.05 })
    .to(el, { skewX: 0, duration: 0.05 });
});
```

---

### Organic Pack
Warm, natural, breathing. Like a slow exhale.

**Components included:**
- Soft clip reveals (Effect 3, Diagonal)
- Parallax with warm depth (Effect 5)
- Grain overlay (Effect 31, v2 Animated Canvas)
- Cursor that leaves a short trail
- No scramble, no counter — pure visual motion
- Cards that breathe (subtle scale on hover: 1.02)

```javascript
// Diagonal clip reveal
gsap.from(el, {
  clipPath: 'polygon(0 100%, 100% 100%, 100% 100%, 0 100%)',
  duration: 1.2, ease: 'power4.out',
  scrollTrigger: { trigger: el, start: 'top 80%' }
});
// Reveal to: polygon(0 0%, 100% 0%, 100% 100%, 0 100%)

// Cursor trail
const trail = [];
for (let i = 0; i < 8; i++) {
  const dot = document.createElement('div');
  dot.style.cssText = 'position:fixed;width:6px;height:6px;border-radius:50%;background:var(--accent);opacity:0;pointer-events:none;z-index:9999;';
  document.body.appendChild(dot);
  trail.push(dot);
}
let mouseX = 0, mouseY = 0;
window.addEventListener('mousemove', e => { mouseX = e.clientX; mouseY = e.clientY; });
gsap.ticker.add(() => {
  trail.forEach((dot, i) => gsap.to(dot, { x: mouseX, y: mouseY, opacity: 1 - i/8, duration: 0.1 + i * 0.05, overwrite: true }));
});
```

---

### Playful Pack
Bouncy, surprising, joyful. Luxury that smiles.

**Components included:**
- Elastic easing on all hover states (things spring back)
- Color-pop on card hover (accent color floods in)
- Stagger with overshoot (cards bounce past their final position)
- Rotating section labels (text at 90° as decorative element)
- Surprise element: one hidden detail that appears on long scroll

```javascript
// Elastic stagger
gsap.from(cards, {
  y: 60, opacity: 0, scale: 0.9,
  stagger: { each: 0.1, ease: 'power2.out' },
  ease: 'elastic.out(1, 0.6)',
  duration: 1.2,
  scrollTrigger: { trigger: container, start: 'top 75%' }
});

// Color flood on hover
cards.forEach(card => {
  const overlay = card.querySelector('.color-flood');
  card.addEventListener('mouseenter', () => gsap.to(overlay, { scaleY: 1, duration: 0.4, ease: 'power3.out' }));
  card.addEventListener('mouseleave', () => gsap.to(overlay, { scaleY: 0, duration: 0.3, ease: 'power3.in' }));
});
// overlay: position:absolute, inset:0, background:var(--accent), transform:scaleY(0), transformOrigin:bottom, z-index:0
```

---

### Liquid Pack
The future of editorial design. Glassy, fluid, and typographic.

**Components included:**
- BlurText Headlines (Effect 30)
- Sticky Stacking Cards (Effect 10, Advanced GSAP)
- Liquid Glass Utility (Effect 47)
- Liquid Glass Strong (Effect 48)
- Dual Gradient Fades (cinematic framing overlays)
- Barlow/Instrument Pairing (the 'Advanced Agency' look)

```css
/* Liquid glass subtle */
.liquid-glass {
  background: rgba(255, 255, 255, 0.01);
  backdrop-filter: blur(4px);
  position: relative;
}
.liquid-glass::before {
  content: ''; position: absolute; inset: 0; padding: 1.4px;
  background: linear-gradient(180deg, rgba(255,255,255,0.4) 0%, transparent 50%, rgba(255,255,255,0.4) 100%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  mask-composite: exclude;
}
```