<template>
  <div class="spiral-wrapper" ref="wrapEl">
    <div class="scene">
      <div class="world" ref="worldEl">
        <SakuraBlossom ref="blossom" />
        <article
          v-for="(c, i) in cards"
          :key="i"
          :ref="(el) => (cardEls[i] = el)"
          class="card"
          :class="{ 'card--open': !c.real }"
        >
          <div class="card-front">
          <component
            :is="linkComponent(c)"
            class="card-link"
            v-bind="linkAttrs(c)"
            :aria-label="c.real ? `${c.title} — ${c.category}` : 'Open project slot — get in touch'"
          >
            <div class="proj-thumb">
              <template v-if="c.real">
                <img class="proj-photo" :src="c.image" :alt="`${c.title} preview`" draggable="false" />
                <span v-if="isStaticLink(c)" class="proj-external" aria-hidden="true">↗</span>
              </template>
              <template v-else>
                <img class="proj-sakura" :src="sakuraBranch" alt="" aria-hidden="true" draggable="false" />
              </template>
              <span class="proj-sheen"></span>
            </div>

            <div class="proj-info">
              <template v-if="c.real">
                <p class="proj-cat">{{ c.category }}</p>
                <h3 class="proj-title">{{ c.title }}</h3>
                <span class="proj-link">{{ c.linkLabel || 'Visit site →' }}</span>
              </template>
              <template v-else>
                <p class="proj-cat">Open Slot</p>
                <h3 class="proj-title">Nothing here (yet)</h3>
                <span class="proj-link">Want to be next? →</span>
              </template>
            </div>
          </component>
          </div>
          <!-- phones only: the frosted back you see when a card swings round behind the coil -->
          <div class="card-rear" aria-hidden="true"></div>
        </article>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import SakuraBlossom from '@/components/SakuraBlossom.vue'

import massageAcademyThumb from '@/assets/massage-academy-thumb.png'
import lashesThumb from '@/assets/lashes-thumb.png'
import zeroHourThumb from '@/assets/0hour-thumb.png'
import galaxyThumb from '@/assets/galaxy-thumb.png'
import sakuraBranch from '@/assets/sakura-branch.png'
import dropThumb from '@/assets/dropThumb.png'
import studioThumb from '@/assets/studio-thumb.webp'
import aelwynThumb from '@/assets/aelwyn-thumb.webp'

const blossom = ref(null)

/* ── card content (same projects as the gallery fan) ─────────
   `url` is either a static link (full external URL or an .html file in
   public/ → plain <a>, new tab) or an internal Vue route (→ RouterLink).
   Array order = order around the spiral; the first one starts in front. */
const projects = [
  { id: 8, real: true, title: 'Immersive', category: 'Website', url: 'https://above.maikl.agency/', image: aelwynThumb, linkLabel: 'View website →' },
  { id: 7, real: true, title: 'Studio', category: 'Website', url: 'https://maikl.agency/', image: studioThumb, linkLabel: 'View website →' },
  { id: 6, real: true, title: 'Portfolio', category: 'Website', url: 'https://portfolio.maikl.agency/', image: dropThumb, linkLabel: 'View website →' },
  { id: 5, real: true, title: 'Maikl', category: 'Website', url: '/fancy.html', image: sakuraBranch, linkLabel: 'View website →' },
  { id: 2, real: true, title: '0hour', category: 'Web App', url: 'https://dayline.0hour.app/', image: zeroHourThumb },
  { id: 1, real: true, title: 'Lashes', category: 'Animation', url: '/lashes.html', image: lashesThumb, linkLabel: 'View animation →', hideOnMobile: true },
  { id: 3, real: true, title: 'Massage Academy', category: 'Booking Platform', url: 'https://massage-academy.onrender.com/', image: massageAcademyThumb },
  { id: 4, real: true, title: 'Galaxy', category: 'Animation', url: '/galaxy.html', image: galaxyThumb, linkLabel: 'View animation →' },
]

function isStaticLink(item) {
  const url = item.url || ''
  return /^https?:\/\//.test(url) || url.endsWith('.html')
}
function linkComponent(item) {
  return item.real && isStaticLink(item) ? 'a' : 'RouterLink'
}
function linkAttrs(item) {
  if (!item.real) return { to: '/hire' }
  if (isStaticLink(item)) return { href: item.url, target: '_blank', rel: 'noopener', draggable: 'false' }
  return { to: item.url }
}

// same rule the gallery used: Lashes is not shown on phones
const isPhone = typeof window !== 'undefined' && window.matchMedia('(max-width: 700px)').matches
const baseCards = projects.filter((p) => !(isPhone && p.hideOnMobile))
const cards = [...baseCards, ...baseCards] // doubled, denser helix

/* ── spiral ─────────────────────────────────────────────── */
const N = cards.length
let STEP = 0.52            // angle between cards (rad), set in updateGeometry()
let FADE = 0.25            // how much of the helix end fades out (fraction of N/2)
let TILT = 6               // world tilt in degrees (phones use a slightly steeper 8)
const SNAP = true          // settle onto a card when idle
const ACTIVE_RANGE = 0.5   // how close to the front a card must be to count as active
const INTRO_MS = 1800
const EASE_RATE = 8        // how quickly p chases the target
const BLOSSOM_SPIN = 0.67

const wrapEl = ref(null)
const worldEl = ref(null)
const cardEls = []
const activeFlags = [] // last applied active state per card, so the DOM is only touched on change

let R = 760                // helix radius, scaled to card width in updateGeometry()
let DY = 190               // vertical spacing, ~56% of card height
let cardScale = 0.8        // visual card size multiplier (set in updateGeometry)
let compact = false        // phones / short windows: small cards, whole coil kept on screen
let dir = 0                // direction of the last input, used to page on snap
let snapped = true
let p = N / 2              // current position (N/2 = first card in front)
let tp = N / 2             // target position
let touchY = null
let lastInput = 0
let t0 = 0
let last = 0
let raf = null
let visible = true
let io = null

const ease = (t) => 1 - Math.pow(1 - Math.min(Math.max(t, 0), 1), 3) // capped at 1 once the intro is done
const clamp = (v, a, b) => Math.max(a, Math.min(b, v))

// the reference was tuned for 360px cards, so scale radius + perspective with card width
function updateGeometry() {
  const W = wrapEl.value?.clientWidth || window.innerWidth
  const Hh = wrapEl.value?.clientHeight || window.innerHeight
  const wide = window.innerWidth >= 900
  compact = !wide || Hh < 560
  // desktop cards stay 540x340; on phones they are 320x273 (still landscape), so the coil can be tighter
  const cw = compact ? 320 : 540
  const ch = compact ? 273 : 340
  let persp

  if (compact) {
    // phones: a wide-step helix (cards fan round the axis instead of stacking), sized so ALL of it stays on screen
    const Dw = Math.max(80, Math.min(W * 0.29, (Hh * 0.2 * cw) / ch, 150)) // on-screen card width
    cardScale = Dw / cw
    persp = Math.max(700, W * 2.3)
    const rp = Math.max(60, Math.min(W / 2 - Dw * 0.45 - 8, Hh * 0.6)) // visible half-width of the coil
    R = (rp * persp) / (persp - rp)                                     // world radius that projects to rp
    DY = Math.min((Hh * 0.36) / (N * 0.46), ch * cardScale * 0.9)       // coil height fits the screen
    STEP = 0.8   // wide angle between cards: the readable ones never overlap
    FADE = 0.08
    TILT = 8
  } else {
    cardScale = 0.8 // shrinks the whole card, content included
    const k = (cw * cardScale) / 360
    persp = 1300 * k
    R = 760 * k
    DY = ch * cardScale * 0.5625
    STEP = 0.52
    FADE = 0.25
    TILT = 6
  }
  blossom.value?.resize(R * 1.6)
  const w = wrapEl.value
  if (w) {
    w.style.setProperty('--persp', `${persp}px`)
    w.style.setProperty('--cw', `${cw}px`)
    w.style.setProperty('--ch', `${ch}px`)
    w.classList.toggle('is-compact', compact)
  }
}

function nudge(d) {
  tp += d
  dir = Math.sign(d) || dir
  snapped = false
  lastInput = performance.now()
}

function onWheel(e) {
  e.preventDefault() // the spiral owns the wheel while the cursor is over it
  const unit = e.deltaMode === 1 ? 33 : 1
  nudge(-clamp(e.deltaY * unit, -120, 120) * 0.0035)
}
function onTouchStart(e) { touchY = e.touches[0].clientY }
function onTouchMove(e) {
  const y = e.touches[0].clientY
  nudge((y - touchY) * (compact ? 0.85 / Math.max(DY, 30) : 0.006))
  touchY = y
}
function onTouchEnd() { touchY = null; lastInput = performance.now() }
function onKey(e) {
  if (!visible) return
  if (e.key === 'ArrowDown' || e.key === 'PageDown' || e.key === ' ') { nudge(-1); e.preventDefault() }
  if (e.key === 'ArrowUp' || e.key === 'PageUp') { nudge(1); e.preventDefault() }
}

function frame(now) {
  raf = requestAnimationFrame(frame)
  const dt = clamp(now - last, 0, 50) / 1000
  last = now
  if (!visible) return

  const intro = ease((now - t0) / INTRO_MS)

  // idle: aim the target at the nearest card so content stays readable
  // lean the rounding toward the scroll direction so a single wheel notch still pages one card
  if (SNAP && !snapped && touchY === null && now - lastInput > 140) {
    tp = Math.round(tp - N / 2 + dir * 0.4) + N / 2
    snapped = true
  }
  p += (tp - p) * (1 - Math.exp(-dt * EASE_RATE))
  blossom.value?.update((p - N / 2) * STEP * BLOSSOM_SPIN, intro)

  if (worldEl.value) worldEl.value.style.transform = `translateZ(${-R}px) rotateX(-${TILT}deg)`

  for (let i = 0; i < N; i++) {
    const el = cardEls[i]
    if (!el) continue
    // s: signed position along the helix, wraps -N/2..N/2
    const s = ((((i + p) % N) + N) % N) - N / 2
    const ang = s * STEP * intro
    const y = s * DY * intro
    const d = Math.abs(s) / (N / 2)
    let o = clamp((1 - d) / FADE, 0, 1) * intro
    if (compact) o *= 0.9 + 0.1 * ((1 + Math.cos(ang)) / 2) // cards round the back sit slightly fainter

    // the card facing the viewer gets the "hover" look and is the only one that takes clicks
    const active = intro > 0.98 && Math.abs(s) < ACTIVE_RANGE
    if (active !== activeFlags[i]) {
      activeFlags[i] = active
      el.classList.toggle('is-active', active)
    }

    el.style.transform = `translateY(${y}px) rotateY(${ang}rad) translateZ(${R}px) scale(${cardScale})`
    el.style.pointerEvents = active ? 'auto' : 'none'
    el.style.setProperty('--o', o.toFixed(3)) // opacity/brightness live on the faces, so the card can keep its 3D (and its frosted back)
    el.style.visibility = o > 0.01 ? 'visible' : 'hidden'
    el.style.zIndex = Math.round(1000 - Math.abs(s) * 10)
    el.style.setProperty('--b', (1 - d * 0.5).toFixed(2))
  }
}

onMounted(() => {
  const w = wrapEl.value
  updateGeometry()
  window.addEventListener('resize', updateGeometry)
  w.addEventListener('wheel', onWheel, { passive: false })
  w.addEventListener('touchstart', onTouchStart, { passive: true })
  w.addEventListener('touchmove', onTouchMove, { passive: true })
  w.addEventListener('touchend', onTouchEnd, { passive: true })
  w.addEventListener('touchcancel', onTouchEnd, { passive: true })
  window.addEventListener('keydown', onKey)
  io = new IntersectionObserver(([entry]) => { visible = entry.isIntersecting })
  io.observe(w)
  t0 = last = performance.now()
  raf = requestAnimationFrame(frame)
})
onBeforeUnmount(() => {
  const w = wrapEl.value
  if (w) {
    w.removeEventListener('wheel', onWheel)
    w.removeEventListener('touchstart', onTouchStart)
    w.removeEventListener('touchmove', onTouchMove)
    w.removeEventListener('touchend', onTouchEnd)
    w.removeEventListener('touchcancel', onTouchEnd)
  }
  window.removeEventListener('resize', updateGeometry)
  window.removeEventListener('keydown', onKey)
  if (io) io.disconnect()
  if (raf) cancelAnimationFrame(raf)
})
</script>

<style>
/* registered globally so the browser can animate the angle */
@property --border-angle {
  syntax: '<angle>';
  inherits: false;
  initial-value: 135deg;
}
</style>

<style scoped>
.spiral-wrapper {
  --cw: 540px;
  --ch: 340px;
  position: relative;
  width: 100%;
  touch-action: none;
  height: 100vh;
  height: 100svh;
  background-color: var(--bg-color, #111);
  font-family: 'Inter Variable', 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  overflow: hidden;
  -webkit-user-select: none;
  user-select: none;
  -webkit-touch-callout: none;
}

.scene {
  position: absolute;
  inset: 0;
  perspective: var(--persp, 1300px);
  perspective-origin: 50% 50%;
  pointer-events: none;
}
.world {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 0;
  height: 0;
  transform-style: preserve-3d;
}

.card {
  position: absolute;
  width: var(--cw);
  height: var(--ch);
  margin: calc(var(--ch) / -2) 0 0 calc(var(--cw) / -2);
  box-sizing: border-box;
  transform-style: preserve-3d;
  will-change: transform;
  pointer-events: none;
  /* `translate` is separate from `transform`, so the lift eases
     independently of the per-frame transform set from JS */
  transition: translate 0.5s cubic-bezier(0.2, 0.8, 0.2, 1);
  -webkit-tap-highlight-color: transparent;
}
.card-front,
.card-rear {
  position: absolute;
  inset: 0;
  box-sizing: border-box;
  border-radius: 2px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  opacity: var(--o, 1);
  filter: brightness(var(--b, 1));
}
.card-front {
  overflow: hidden;
  will-change: opacity, filter;
  backface-visibility: visible;
  background: linear-gradient(145deg, #1a1a1a 0%, #121212 55%, #0b0b0b 100%);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.6);
  transition: border-color 0.3s ease;
}
.card-rear {
  display: none;
  transform: rotateY(180deg);
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
  pointer-events: none;
  background: linear-gradient(145deg, rgba(255, 255, 255, 0.09), rgba(255, 255, 255, 0.015)), #0f0f0f;
}

/* rotating gradient border (same as the pricing cards' hover) */
.card-front::after {
  content: '';
  position: absolute;
  inset: 0;
  padding: 1px;
  border-radius: inherit;
  background: linear-gradient(
    var(--border-angle),
    rgba(255, 192, 203, 0.9) 0%,
    rgba(255, 192, 203, 0.7) 15%,
    rgba(255, 192, 203, 0.15) 30%,
    rgba(255, 192, 203, 0) 36%,
    rgba(255, 192, 203, 0) 64%,
    rgba(255, 192, 203, 0.15) 70%,
    rgba(255, 192, 203, 0.7) 85%,
    rgba(255, 192, 203, 0.9) 100%
  );
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
  mask: linear-gradient(#000 0 0) content-box exclude, linear-gradient(#000 0 0);
  opacity: 0;
  transition: opacity 0.5s ease;
  pointer-events: none;
  animation: border-spin 4.6s infinite;
  animation-play-state: paused;
}

@keyframes border-spin {
  0%   { --border-angle: 135deg; animation-timing-function: cubic-bezier(0.6, 0, 0.4, 1); }
  50%  { --border-angle: 315deg; animation-timing-function: cubic-bezier(0.6, 0, 0.4, 1); }
  100% { --border-angle: 495deg; }
}

/* the card currently facing the viewer */
.card.is-active { translate: 0 -15px; }
.card.is-active .card-front::after {
  opacity: 1;
  animation-play-state: running;
}


.card-link {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  color: inherit;
  text-decoration: none;
  outline: none;
  -webkit-user-drag: none;
}
.card-link:focus-visible { box-shadow: inset 0 0 0 2px rgba(255, 192, 203, 0.5); }

.proj-thumb {
  position: relative;
  flex: 0 0 212px;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(160deg, #171717 0%, #101010 100%);
}
.proj-thumb::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.45) 0%, transparent 40%);
  pointer-events: none;
  z-index: 1;
}
.proj-sheen {
  position: absolute;
  inset: 0;
  z-index: 2;
  background: linear-gradient(155deg, rgba(255, 255, 255, 0.05) 0%, transparent 40%);
  pointer-events: none;
}
.proj-photo {
  position: relative;
  z-index: 0;
  max-width: 92%;
  max-height: 92%;
  width: auto;
  height: auto;
  object-fit: contain;
  transition: transform 0.6s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.card.is-active .proj-photo { transform: scale(1.04); }

.proj-sakura {
  position: relative;
  z-index: 1;
  max-width: 88%;
  max-height: 88%;
  width: auto;
  height: auto;
  object-fit: contain;
  opacity: 0.6;
  filter: brightness(0.85) saturate(0.75);
  transition: opacity 0.5s ease, filter 0.5s ease, transform 0.5s ease;
}
.card.is-active .proj-sakura {
  opacity: 0.95;
  filter: brightness(1) saturate(1.05);
  transform: translateY(-2px) scale(1.03);
}

.proj-external {
  position: absolute;
  z-index: 2;
  top: 14px;
  right: 14px;
  width: 30px;
  height: 30px;
  display: grid;
  place-items: center;
  font-size: 14px;
  color: rgba(255, 255, 255, 0.4);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 50%;
  background: rgba(10, 10, 10, 0.4);
  backdrop-filter: blur(6px);
  transition: color 0.3s ease, border-color 0.3s ease, background 0.3s ease;
}
.card.is-active .proj-external {
  color: #ffd1dc;
  border-color: rgba(255, 192, 203, 0.4);
  background: rgba(255, 192, 203, 0.08);
}

.proj-info {
  position: relative;
  z-index: 1;
  flex: 1 1 auto;
  min-height: 0;
  padding: 16px 28px 18px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}
.proj-cat {
  margin: 0 0 6px;
  font-size: 0.8rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.4);
  font-weight: 300;
}
.proj-title {
  margin: 0 0 10px;
  font-size: 1.9rem;
  font-weight: 100;
  letter-spacing: 0.02em;
  line-height: 1.2;
  color: #fff;
}
.proj-link {
  display: inline-block;
  font-size: 0.8rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  font-weight: 300;
  color: #ffd1dc;
  opacity: 0;
  transform: translateX(-6px);
  transition: opacity 0.3s ease, transform 0.3s ease;
}
.card.is-active .proj-link { opacity: 1; transform: translateX(0); }

.card--open .proj-cat { color: rgba(255, 255, 255, 0.3); }
.card--open .proj-title { color: rgba(255, 255, 255, 0.6); font-style: italic; }

/* ── phones / short windows: the wide-step helix with frosted card backs ── */
.is-compact .scene {
  -webkit-mask-image: linear-gradient(transparent, #000 4%, #000 96%, transparent);
  mask-image: linear-gradient(transparent, #000 4%, #000 96%, transparent);
}
.is-compact .card-front {
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden; /* the far side shows the frosted back instead of mirrored text */
}
.is-compact .card-rear { display: block; }
/* 320x273 card: the image takes whatever the text row leaves */
.is-compact .proj-thumb { flex: 1 1 auto; min-height: 0; }
.is-compact .proj-info { flex: 0 0 auto; padding: 12px 16px 14px; }
.is-compact .proj-cat { font-size: 0.7rem; margin-bottom: 4px; }
.is-compact .proj-title { font-size: 1.5rem; margin-bottom: 6px; }
.is-compact .proj-link { font-size: 0.7rem; }
.is-compact .proj-external { width: 26px; height: 26px; font-size: 12px; top: 10px; right: 10px; }

@media (prefers-reduced-motion: reduce) {
  .card-front::after { animation: none !important; }
  .card { transition: none; }
}
</style>
