# 3D Effects Reference

Three.js, React Three Fiber (R3F), Spline, and CSS 3D techniques for cinematic web builds.

---

## WHEN TO USE 3D

| Use case | Best tool |
|---|---|
| Atmospheric hero background (particles, nebula, abstract) | Three.js (vanilla) |
| Interactive product viewer / configurator | Three.js or R3F |
| Scroll-driven 3D scene | Three.js + ScrollTrigger |
| React app with 3D sections | React Three Fiber |
| No-code 3D embed (client-friendly) | Spline |
| Lightweight 3D card or UI element | CSS 3D |
| Morphing/animated abstract geometry | Three.js or R3F |

**Performance rule**: Never load Three.js just for a CSS-achievable effect. Use R3F only when the whole app is React. Use Spline for client sites where the 3D scene is pre-designed and doesn't need programmatic control.

---

## CDN SETUP

### Three.js (vanilla HTML)
```html
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.165/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.165/examples/jsm/"
  }
}
</script>
<script type="module" src="/js/scene.js"></script>
```

### React Three Fiber
```bash
npm install three @react-three/fiber @react-three/drei
```

### Spline
```bash
npm install @splinetool/react-spline @splinetool/runtime
```
Or via CDN for HTML builds:
```html
<script type="module" src="https://unpkg.com/@splinetool/viewer@1.9.82/build/spline-viewer.js"></script>
```

---

## TABLE OF CONTENTS
1. [Floating Particle Field](#1-floating-particle-field) — Three.js
2. [Interactive 3D Product Viewer](#2-interactive-3d-product-viewer) — Three.js
3. [Scroll-Linked 3D Scene](#3-scroll-linked-3d-scene) — Three.js + GSAP
4. [Shockwave Ripple on Click](#4-shockwave-ripple-on-click) — Three.js
5. [Morphing Geometry Hero](#5-morphing-geometry-hero) — Three.js
6. [Spline Embed + Event Triggers](#6-spline-embed--event-triggers)
7. [CSS 3D Perspective Section Flip](#7-css-3d-perspective-section-flip)
8. [CSS 3D Rotating Cube Navigation](#8-css-3d-rotating-cube-navigation)
9. [R3F Animated 3D Card Grid](#9-r3f-animated-3d-card-grid)
10. [R3F Environment-Lit Product Showcase](#10-r3f-environment-lit-product-showcase)

---

## 1. Floating Particle Field
*Three.js — Perfect for dark hero backgrounds. Zero interaction required.*
`<!-- EFFECT: 3D Particle Field -->`

```javascript
// scene.js
import * as THREE from 'three';

export function initParticleField(canvasId, options = {}) {
  const {
    count = 3000,
    color = 0xd4ff00,      // matches --accent (Volt Energy default)
    size = 0.015,
    spread = 6,
    speed = 0.0002,
  } = options;

  const canvas = document.getElementById(canvasId);
  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(75, canvas.clientWidth / canvas.clientHeight, 0.1, 100);
  camera.position.z = 3;

  const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
  renderer.setSize(canvas.clientWidth, canvas.clientHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

  // Geometry: random points in a sphere
  const positions = new Float32Array(count * 3);
  for (let i = 0; i < count * 3; i++) {
    positions[i] = (Math.random() - 0.5) * spread;
  }
  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));

  const material = new THREE.PointsMaterial({ color, size, sizeAttenuation: true, transparent: true, opacity: 0.8 });
  const particles = new THREE.Points(geometry, material);
  scene.add(particles);

  // Mouse parallax
  let mouseX = 0, mouseY = 0;
  document.addEventListener('mousemove', e => {
    mouseX = (e.clientX / window.innerWidth - 0.5) * 0.5;
    mouseY = (e.clientY / window.innerHeight - 0.5) * 0.5;
  });

  // Animate
  function animate() {
    requestAnimationFrame(animate);
    particles.rotation.y += speed;
    particles.rotation.x += speed * 0.5;
    camera.position.x += (mouseX - camera.position.x) * 0.05;
    camera.position.y += (-mouseY - camera.position.y) * 0.05;
    camera.lookAt(scene.position);
    renderer.render(scene, camera);
  }
  animate();

  // Resize
  window.addEventListener('resize', () => {
    camera.aspect = canvas.clientWidth / canvas.clientHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(canvas.clientWidth, canvas.clientHeight);
  });
}
```

```html
<!-- Hero section -->
<section class="hero">
  <canvas id="particle-canvas" style="position:absolute;inset:0;width:100%;height:100%;z-index:0;"></canvas>
  <div class="hero-content" style="position:relative;z-index:1;"><!-- ... --></div>
</section>

<script type="module">
  import { initParticleField } from './scene.js';
  initParticleField('particle-canvas', { color: 0xd4ff00, count: 2500 });
</script>
```

---

## 2. Interactive 3D Product Viewer
*Three.js — Load a GLTF model, orbit on drag, zoom on scroll.*
`<!-- EFFECT: 3D Product Viewer -->`

```javascript
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

export function initProductViewer(canvasId, modelUrl, options = {}) {
  const { autoRotate = true, envColor = 0x111111, accentColor = 0xd4ff00 } = options;

  const canvas = document.getElementById(canvasId);
  const scene = new THREE.Scene();
  scene.background = null; // transparent

  const camera = new THREE.PerspectiveCamera(45, canvas.clientWidth / canvas.clientHeight, 0.1, 100);
  camera.position.set(0, 1, 4);

  const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
  renderer.setSize(canvas.clientWidth, canvas.clientHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  renderer.shadowMap.enabled = true;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.2;

  // Lighting
  const ambient = new THREE.AmbientLight(0xffffff, 0.4);
  scene.add(ambient);
  const key = new THREE.DirectionalLight(0xffffff, 2);
  key.position.set(2, 4, 3);
  key.castShadow = true;
  scene.add(key);
  const fill = new THREE.DirectionalLight(accentColor, 0.8);
  fill.position.set(-2, 0, -2);
  scene.add(fill);
  const rim = new THREE.DirectionalLight(0xffffff, 1);
  rim.position.set(0, -2, -3);
  scene.add(rim);

  // Controls
  const controls = new OrbitControls(camera, canvas);
  controls.enableDamping = true;
  controls.dampingFactor = 0.05;
  controls.autoRotate = autoRotate;
  controls.autoRotateSpeed = 1.5;
  controls.enablePan = false;
  controls.minDistance = 2;
  controls.maxDistance = 8;

  // Load model
  const loader = new GLTFLoader();
  loader.load(modelUrl, gltf => {
    const model = gltf.scene;
    // Center + normalize scale
    const box = new THREE.Box3().setFromObject(model);
    const center = box.getCenter(new THREE.Vector3());
    const size = box.getSize(new THREE.Vector3());
    const maxDim = Math.max(size.x, size.y, size.z);
    model.scale.setScalar(2 / maxDim);
    model.position.sub(center.multiplyScalar(2 / maxDim));
    scene.add(model);
  });

  function animate() {
    requestAnimationFrame(animate);
    controls.update();
    renderer.render(scene, camera);
  }
  animate();

  window.addEventListener('resize', () => {
    camera.aspect = canvas.clientWidth / canvas.clientHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(canvas.clientWidth, canvas.clientHeight);
  });
}
```

```html
<canvas id="product-canvas" style="width:100%;height:600px;"></canvas>
<script type="module">
  import { initProductViewer } from './scene.js';
  initProductViewer('product-canvas', '/models/product.glb', { accentColor: 0xd4ff00 });
</script>
```

---

## 3. Scroll-Linked 3D Scene
*Three.js + GSAP ScrollTrigger — Camera moves through a 3D space as the user scrolls.*
`<!-- EFFECT: Scroll 3D Scene -->`

```javascript
import * as THREE from 'three';
import gsap from 'gsap';
import ScrollTrigger from 'gsap/ScrollTrigger';
gsap.registerPlugin(ScrollTrigger);

export function initScrollScene(canvasId) {
  const canvas = document.getElementById(canvasId);
  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(60, canvas.clientWidth / canvas.clientHeight, 0.1, 100);
  camera.position.set(0, 0, 5);

  const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
  renderer.setSize(canvas.clientWidth, canvas.clientHeight);

  // Add objects along Z axis (the "tunnel")
  const geometry = new THREE.IcosahedronGeometry(0.4, 1);
  const material = new THREE.MeshStandardMaterial({ color: 0xd4ff00, wireframe: true });
  const objects = [];
  for (let i = 0; i < 8; i++) {
    const mesh = new THREE.Mesh(geometry, material);
    mesh.position.set((Math.random() - 0.5) * 4, (Math.random() - 0.5) * 3, -i * 3);
    scene.add(mesh);
    objects.push(mesh);
  }

  scene.add(new THREE.AmbientLight(0xffffff, 1));

  // GSAP scroll → camera Z position
  gsap.to(camera.position, {
    z: -20,
    ease: 'none',
    scrollTrigger: {
      trigger: '.scroll-3d-section',
      start: 'top top',
      end: 'bottom bottom',
      scrub: 1,
      pin: canvas, // pin the canvas while scrolling
    }
  });

  // Slight camera sway on mouse
  let mx = 0, my = 0;
  document.addEventListener('mousemove', e => {
    mx = (e.clientX / window.innerWidth - 0.5) * 0.5;
    my = (e.clientY / window.innerHeight - 0.5) * 0.3;
  });

  function animate() {
    requestAnimationFrame(animate);
    objects.forEach(obj => { obj.rotation.x += 0.005; obj.rotation.y += 0.007; });
    camera.position.x += (mx - camera.position.x) * 0.05;
    camera.position.y += (-my - camera.position.y) * 0.05;
    camera.lookAt(camera.position.x * 0.5, camera.position.y * 0.5, camera.position.z - 5);
    renderer.render(scene, camera);
  }
  animate();
}
```

---

## 4. Shockwave Ripple on Click
*Three.js — A ripple expands from any click on the canvas. Great for dark hero sections.*
`<!-- EFFECT: Shockwave Ripple -->`

```javascript
import * as THREE from 'three';

export function initShockwave(canvasId) {
  const canvas = document.getElementById(canvasId);
  const scene = new THREE.Scene();
  const camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
  const renderer = new THREE.WebGLRenderer({ canvas, alpha: true });
  renderer.setSize(canvas.clientWidth, canvas.clientHeight);

  const uniforms = {
    uTime: { value: 0 },
    uMouse: { value: new THREE.Vector2(0.5, 0.5) },
    uActive: { value: 0 },
    uResolution: { value: new THREE.Vector2(canvas.clientWidth, canvas.clientHeight) },
  };

  const material = new THREE.ShaderMaterial({
    uniforms,
    transparent: true,
    vertexShader: `
      varying vec2 vUv;
      void main() { vUv = uv; gl_Position = vec4(position, 1.0); }
    `,
    fragmentShader: `
      uniform float uTime;
      uniform vec2 uMouse;
      uniform float uActive;
      varying vec2 vUv;

      void main() {
        vec2 uv = vUv;
        float dist = distance(uv, uMouse);
        float wave = sin(dist * 40.0 - uTime * 8.0) * 0.5 + 0.5;
        float ring = smoothstep(0.0, 0.02, 0.08 - abs(dist - uTime * 0.3));
        float alpha = ring * wave * uActive * (1.0 - uTime * 0.5);
        gl_FragColor = vec4(0.831, 1.0, 0.0, alpha); // --accent Volt
      }
    `
  });

  const mesh = new THREE.Mesh(new THREE.PlaneGeometry(2, 2), material);
  scene.add(mesh);

  canvas.addEventListener('click', e => {
    const r = canvas.getBoundingClientRect();
    uniforms.uMouse.value.set((e.clientX - r.left) / r.width, 1 - (e.clientY - r.top) / r.height);
    uniforms.uTime.value = 0;
    uniforms.uActive.value = 1;
  });

  function animate() {
    requestAnimationFrame(animate);
    uniforms.uTime.value += 0.016;
    if (uniforms.uTime.value > 2) uniforms.uActive.value = 0;
    renderer.render(scene, camera);
  }
  animate();
}
```

---

## 5. Morphing Geometry Hero
*Three.js — Geometric shape continuously morphs between forms. Pairs perfectly with Volt Energy or Chrome Future themes.*
`<!-- EFFECT: Morphing Geometry -->`

```javascript
import * as THREE from 'three';

export function initMorphingGeo(canvasId, options = {}) {
  const { color = 0xd4ff00, wireframe = true } = options;

  const canvas = document.getElementById(canvasId);
  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(60, canvas.clientWidth / canvas.clientHeight, 0.1, 100);
  camera.position.z = 3;

  const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
  renderer.setSize(canvas.clientWidth, canvas.clientHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

  // Two geometries to morph between
  const geoA = new THREE.IcosahedronGeometry(1, 4);
  const geoB = new THREE.TorusKnotGeometry(0.7, 0.25, 128, 16);

  // Normalize vertex counts (use the smaller one's count)
  const posA = geoA.attributes.position.array;
  const posB = geoB.attributes.position.array;

  const material = new THREE.MeshStandardMaterial({
    color,
    wireframe,
    emissive: color,
    emissiveIntensity: 0.2,
  });

  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute('position', new THREE.BufferAttribute(posA.slice(), 3));
  geometry.setAttribute('positionB', new THREE.BufferAttribute(
    posB.length >= posA.length ? posB.slice(0, posA.length) : new Float32Array(posA.length).map((_, i) => posB[i % posB.length] || 0),
    3
  ));

  const mesh = new THREE.Mesh(geometry, material);
  scene.add(mesh);
  scene.add(new THREE.AmbientLight(0xffffff, 1));

  let t = 0;
  function animate() {
    requestAnimationFrame(animate);
    t += 0.005;
    const alpha = (Math.sin(t) + 1) / 2; // 0 → 1 → 0
    const positions = geometry.attributes.position.array;
    const pA = geoA.attributes.position.array;
    const pB = geometry.attributes.positionB.array;
    for (let i = 0; i < positions.length; i++) {
      positions[i] = pA[i] * (1 - alpha) + pB[i] * alpha;
    }
    geometry.attributes.position.needsUpdate = true;
    geometry.computeVertexNormals();
    mesh.rotation.y += 0.004;
    mesh.rotation.x += 0.002;
    renderer.render(scene, camera);
  }
  animate();
}
```

---

## 6. Spline Embed + Event Triggers
*No-code 3D for client sites. Pre-design in Spline, embed with script.*
`<!-- EFFECT: Spline 3D -->`

### HTML embed (simplest)
```html
<script type="module" src="https://unpkg.com/@splinetool/viewer@1.9.82/build/spline-viewer.js"></script>
<spline-viewer url="https://prod.spline.design/YOUR-SCENE-ID/scene.splinecode"
  style="width:100%;height:600px;"></spline-viewer>
```

### React embed with event triggers
```jsx
import Spline from '@splinetool/react-spline';
import { useRef } from 'react';

export default function SplineHero() {
  const splineRef = useRef(null);

  function onLoad(spline) {
    splineRef.current = spline;
  }

  function triggerAnimation() {
    // Trigger a named event from Spline's event system
    splineRef.current?.emitEvent('mouseDown', 'Button');
  }

  return (
    <section className="hero">
      <Spline
        scene="https://prod.spline.design/YOUR-SCENE-ID/scene.splinecode"
        onLoad={onLoad}
        style={{ width: '100%', height: '100vh' }}
      />
      <button onClick={triggerAnimation} className="hero-cta">
        Experience It
      </button>
    </section>
  );
}
```

### Spline + GSAP scroll link
```javascript
// Control a Spline variable (e.g. rotation) from scroll position
import { Application } from '@splinetool/runtime';
import gsap from 'gsap';
import ScrollTrigger from 'gsap/ScrollTrigger';

const app = new Application(document.getElementById('spline-canvas'));
await app.load('https://prod.spline.design/YOUR-SCENE-ID/scene.splinecode');
const obj = app.findObjectByName('HeroShape');

gsap.to({ progress: 0 }, {
  progress: 1,
  ease: 'none',
  scrollTrigger: { trigger: '.hero', start: 'top top', end: '+=200%', scrub: 1 },
  onUpdate: function () {
    if (obj) obj.rotation.y = this.targets()[0].progress * Math.PI * 2;
  }
});
```

---

## 7. CSS 3D Perspective Section Flip
*Pure CSS — Section enters by flipping in on the Y axis. Dramatic page transition feel.*
`<!-- EFFECT: CSS Section Flip -->`

```css
.flip-section {
  perspective: 1200px;
  perspective-origin: center center;
}

.flip-card {
  transform-style: preserve-3d;
  transition: transform 1s cubic-bezier(0.23, 1, 0.32, 1);
  transform: rotateY(-90deg);
  opacity: 0;
}

.flip-card.in-view {
  transform: rotateY(0deg);
  opacity: 1;
}
```

```javascript
// Trigger with IntersectionObserver
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) e.target.classList.add('in-view');
  });
}, { threshold: 0.3 });
document.querySelectorAll('.flip-card').forEach(el => observer.observe(el));
```

---

## 8. CSS 3D Rotating Cube Navigation
*Pure CSS — A cube rotates to reveal different content faces.*
`<!-- EFFECT: CSS Cube Nav -->`

```html
<div class="cube-wrapper">
  <div class="cube" id="cube">
    <div class="face front">Home</div>
    <div class="face back">About</div>
    <div class="face right">Work</div>
    <div class="face left">Contact</div>
  </div>
</div>

<nav>
  <button onclick="rotateCube('front')">Home</button>
  <button onclick="rotateCube('right')">Work</button>
  <button onclick="rotateCube('back')">About</button>
  <button onclick="rotateCube('left')">Contact</button>
</nav>
```

```css
.cube-wrapper { perspective: 800px; width: 100vw; height: 100vh; }
.cube { width: 100%; height: 100%; transform-style: preserve-3d; transition: transform 1s cubic-bezier(0.76, 0, 0.24, 1); }
.face { position: absolute; width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; backface-visibility: hidden; }
.front  { transform: translateZ(50vw); }
.back   { transform: rotateY(180deg) translateZ(50vw); }
.right  { transform: rotateY(90deg) translateZ(50vw); }
.left   { transform: rotateY(-90deg) translateZ(50vw); }
```

```javascript
const rotations = { front: 'rotateY(0deg)', right: 'rotateY(-90deg)', back: 'rotateY(-180deg)', left: 'rotateY(90deg)' };
function rotateCube(face) {
  document.getElementById('cube').style.transform = rotations[face];
}
```

---

## 9. R3F Animated 3D Card Grid
*React Three Fiber — Cards in a 3D space, tilt on hover, explode on scroll.*
`<!-- EFFECT: R3F Card Grid -->`

```jsx
import { Canvas, useFrame, useThree } from '@react-three/fiber';
import { useRef, useState } from 'react';
import { RoundedBox, Text } from '@react-three/drei';
import * as THREE from 'three';

function Card3D({ position, title, color, index }) {
  const ref = useRef();
  const [hovered, setHovered] = useState(false);

  useFrame((state) => {
    const t = state.clock.elapsedTime;
    ref.current.rotation.y = THREE.MathUtils.lerp(ref.current.rotation.y, hovered ? 0.3 : 0, 0.1);
    ref.current.position.y = position[1] + Math.sin(t + index) * 0.05;
    ref.current.scale.setScalar(THREE.MathUtils.lerp(ref.current.scale.x, hovered ? 1.05 : 1, 0.1));
  });

  return (
    <group ref={ref} position={position} onPointerEnter={() => setHovered(true)} onPointerLeave={() => setHovered(false)}>
      <RoundedBox args={[1.6, 2.2, 0.08]} radius={0.06} smoothness={4}>
        <meshStandardMaterial color={hovered ? color : '#1a1a1a'} metalness={0.2} roughness={0.7} />
      </RoundedBox>
      <Text position={[0, 0.4, 0.05]} fontSize={0.18} color="white" anchorX="center">{title}</Text>
    </group>
  );
}

export default function CardGrid({ cards }) {
  return (
    <Canvas camera={{ position: [0, 0, 6], fov: 50 }} style={{ height: '600px' }}>
      <ambientLight intensity={0.5} />
      <pointLight position={[5, 5, 5]} intensity={1} />
      <pointLight position={[-5, -5, 5]} color="#d4ff00" intensity={0.5} />
      {cards.map((card, i) => (
        <Card3D
          key={card.id}
          title={card.title}
          color={card.color || '#d4ff00'}
          position={[(i % 3 - 1) * 2, Math.floor(i / 3) * -2.5, 0]}
          index={i}
        />
      ))}
    </Canvas>
  );
}
```

---

## 10. R3F Environment-Lit Product Showcase
*React Three Fiber + Drei — GLTF product with HDR environment lighting. The Apple-quality product reveal.*
`<!-- EFFECT: R3F Product Showcase -->`

```jsx
import { Canvas } from '@react-three/fiber';
import { useGLTF, Environment, ContactShadows, OrbitControls, Float, PresentationControls } from '@react-three/drei';
import { Suspense } from 'react';

function Product({ url }) {
  const { scene } = useGLTF(url);
  return <primitive object={scene} scale={1.5} />;
}

export default function ProductShowcase({ modelUrl }) {
  return (
    <div style={{ height: '600px', background: 'transparent' }}>
      <Canvas camera={{ position: [0, 0, 4], fov: 45 }} gl={{ alpha: true }}>
        <Suspense fallback={null}>
          {/* Presentation controls: drag to rotate, no scroll interference */}
          <PresentationControls
            global speed={1.5} zoom={0.7} polar={[-0.3, 0.3]} azimuth={[-0.8, 0.8]}
          >
            <Float rotationIntensity={0.4} floatIntensity={0.5} speed={2}>
              <Product url={modelUrl} />
            </Float>
          </PresentationControls>

          {/* HDR environment lighting */}
          <Environment preset="studio" />

          {/* Shadow on ground plane */}
          <ContactShadows position={[0, -1.5, 0]} opacity={0.4} scale={5} blur={2} />
        </Suspense>
      </Canvas>
    </div>
  );
}

// Usage: <ProductShowcase modelUrl="/models/shoe.glb" />
// Preload: useGLTF.preload('/models/shoe.glb')
```

---

## ADDING 3D TO A PRESET

When the user asks for 3D, update the SKILL.md preset block like this:

```
Theme: Volt Energy
Transitions: Curtain
Scroll: Cinematic
Effects: Agency Pack
3D: Particle Field (hero) + Morphing Geometry (feature section)
Library: GSAP + Three.js
```

**3D × Theme pairings (recommended):**

| Theme | Best 3D effect |
|---|---|
| Volt Energy | Particle Field (acid green), Morphing Geometry (wireframe) |
| Noir Luxury | Product Viewer (gold-lit GLTF), Spline scene |
| Chrome Future | Shockwave Ripple, Scroll Scene (sci-fi tunnel) |
| Dusk Gradient | R3F Card Grid, Morphing Geometry (purple/pink) |
| Arctic Minimal | R3F Product Showcase, CSS 3D cards only |
| Studio Raw | Spline embed (client pre-designed), CSS Cube Nav |
| Ivory Editorial | Minimal — CSS 3D Perspective Flip only |
| Ember Brand | Particle Field (warm orange), Floating orbs |

---

## PERFORMANCE CHECKLIST FOR 3D

- [ ] Canvas uses `alpha: true` so page background shows through
- [ ] `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))` — cap at 2x
- [ ] `will-change: transform` on canvas wrapper
- [ ] Lazy init: only start `animate()` loop when canvas is in viewport
- [ ] On mobile: reduce particle count by 50%, disable orbit controls, replace complex scenes with CSS 3D
- [ ] GLTF models: compress with `gltf-transform` before deployment (target < 2MB)
- [ ] Add a CSS fallback for the canvas section in case WebGL is unavailable