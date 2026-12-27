<template>
  <div
    class="c3d"
    :class="{ 'is-wide': wide }"
    :style="{ height, '--c3d-ch': ch + 'px' }"
  >
    <div
      ref="stageEl"
      class="stage"
      tabindex="0"
      role="region"
      aria-roledescription="carousel"
      aria-label="About me"
      :style="{ perspective: perspective + 'px' }"
      @pointerdown="onPointerDown"
      @pointermove="onPointerMove"
      @pointerup="onPointerUp"
      @pointercancel="onPointerUp"
      @click.capture="onClickCapture"
      @keydown.right.prevent="go(1)"
      @keydown.left.prevent="go(-1)"
    >
      <div ref="worldEl" class="world">
        <article
          v-for="(type, i) in CARD_TYPES"
          :key="type"
          class="face"
          :class="{ 'is-active': i === active, 'face--fun': type === 'fun' }"
          :style="{
            width: cw + 'px',
            height: ch + 'px',
            marginLeft: -cw / 2 + 'px',
            marginTop: -ch / 2 + 'px',
            transform: `rotateY(${i * step}deg) translateZ(${radius}px)`,
          }"
          @click="i !== active && goTo(i)"
        >
          <!-- only the card facing you takes clicks on its links -->
          <div class="face-body">
            <!-- 01 — Bio -->
            <template v-if="type === 'bio'">
              <div class="label">01 / WHO</div>
              <h3 class="card-title">Maikl</h3>
              <p class="lead">Web developer &amp; cybersecurity student, based in Prague.</p>
              <div class="status"><i></i> Available for work</div>
            </template>

            <!-- 02 — Stack -->
            <template v-else-if="type === 'stack'">
              <div class="label">02 / STACK</div>
              <h3 class="card-title">Tools of the trade</h3>
              <div v-for="s in stack" :key="s.name" class="stack">
                <div class="stack-head">{{ s.name }}</div>
                <div class="chips">
                  <span v-for="it in s.items" :key="it" class="chip">{{ it }}</span>
                </div>
              </div>
            </template>

            <!-- 03 — Journey -->
            <template v-else-if="type === 'journey'">
              <div class="label">03 / JOURNEY</div>
              <h3 class="card-title">The path so far</h3>
              <ul class="timeline">
                <li v-for="j in journey" :key="j.title">
                  <span class="dot-mark"></span>
                  <div>
                    <div class="t-title">{{ j.title }}</div>
                    <div class="t-desc">{{ j.desc }}</div>
                  </div>
                </li>
              </ul>
            </template>

            <!-- 04 — Now -->
            <template v-else-if="type === 'now'">
              <div class="label">04 / NOW</div>
              <h3 class="card-title">Currently</h3>
              <ul class="now-list">
                <li v-for="n in now" :key="n.k">
                  <span class="now-k">{{ n.k }}</span>
                  <span class="now-v">{{ n.v }}</span>
                </li>
              </ul>
            </template>

            <!-- 05 — Services -->
            <template v-else-if="type === 'services'">
              <div class="label">05 / WHAT I DO</div>
              <h3 class="card-title">Services</h3>
              <div class="services-grid">
                <div v-for="s in services" :key="s" class="service">{{ s }}</div>
              </div>
            </template>

            <!-- 06 — Contact -->
            <template v-else-if="type === 'contact'">
              <div class="label">06 / CONTACT</div>
              <h3 class="card-title">Let's talk</h3>
              <div class="links">
                <a class="link-row" href="mailto:maiklstrnad@gmail.com">
                  <span class="link-ico"><Icon icon="lucide:mail" aria-hidden="true" /></span>
                  <span class="link-text">maiklstrnad@gmail.com</span>
                  <span class="link-arrow"><Icon icon="lucide:arrow-up-right" aria-hidden="true" /></span>
                </a>
                <a class="link-row" href="https://github.com/MajklStrnad" target="_blank" rel="noopener">
                  <span class="link-ico"><Icon icon="simple-icons:github" aria-hidden="true" /></span>
                  <span class="link-text">github.com/MajklStrnad</span>
                  <span class="link-arrow"><Icon icon="lucide:arrow-up-right" aria-hidden="true" /></span>
                </a>
                <a
                  class="link-row"
                  href="https://www.linkedin.com/in/michal-strnad-11aa763b9/"
                  target="_blank"
                  rel="noopener"
                >
                  <span class="link-ico"><Icon icon="simple-icons:linkedin" aria-hidden="true" /></span>
                  <span class="link-text">linkedin.com/in/michal-strnad</span>
                  <span class="link-arrow"><Icon icon="lucide:arrow-up-right" aria-hidden="true" /></span>
                </a>
                <a
                  class="link-row"
                  href="https://www.instagram.com/majkl_strnad/"
                  target="_blank"
                  rel="noopener"
                  @click="openInstagram"
                >
                  <span class="link-ico"><Icon icon="simple-icons:instagram" aria-hidden="true" /></span>
                  <span class="link-text">@majkl_strnad</span>
                  <span class="link-arrow"><Icon icon="lucide:arrow-up-right" aria-hidden="true" /></span>
                </a>
              </div>
              <RouterLink class="cta" to="/hire">START A PROJECT →</RouterLink>
            </template>

            <!-- 07 — Bonus -->
            <template v-else>
              <div class="label">07 / P.S.</div>
              <div class="ps-wrap">
                <Icon class="ps-heart" icon="mdi:heart" aria-label="Heart" />
                <span class="ps-glow"></span>
              </div>
              <p class="fun-text">// made with ♥ in Prague</p>
            </template>
          </div>
        </article>
      </div>
    </div>

    <div class="nav">
      <button type="button" class="arrow" aria-label="Previous card" @click="go(-1)">
        <Icon icon="lucide:chevron-left" aria-hidden="true" />
      </button>

      <div class="dots">
        <button
          v-for="(type, i) in CARD_TYPES"
          :key="type"
          type="button"
          class="dot"
          :class="{ 'is-on': i === active }"
          :aria-label="`Show card ${i + 1} of ${n}`"
          :aria-current="i === active"
          @click="goTo(i)"
        ></button>
      </div>

      <button type="button" class="arrow" aria-label="Next card" @click="go(1)">
        <Icon icon="lucide:chevron-right" aria-hidden="true" />
      </button>
    </div>
  </div>
</template>

<script setup>
/*
  Usage:  <ThreeDAboutCarousel />
  Needs:  @iconify/vue (already in your project), vue-router (for the /hire RouterLink).
  No framer-motion / Tailwind — drag, snap and the spring are plain Vue + pointer events.
*/
import { Icon } from '@iconify/vue'
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

// the carousel fills this height and keeps the active card dead-centre in it (horizontally and vertically)
defineProps({
  height: { type: String, default: '100svh' },
})

/* ── content ───────────────────────────────────────────── */
const stack = [
  { name: 'Frontend', items: ['Vue 3', 'TypeScript', 'Vite', 'CSS / Motion', 'WebGL / Canvas'] },
  { name: 'Backend', items: ['FastAPI', 'Supabase', 'PostgreSQL', 'REST APIs'] },
  { name: 'Security', items: ['Pentesting', 'Recon', 'CTFs', 'Security research'] },
]
const journey = [
  { title: 'Cybersecurity student', desc: 'Systems, networks, how they break.' },
  { title: 'Freelance web dev', desc: 'Building sites for clients.' },
  { title: 'Motion-first builds', desc: 'Animation & interaction detail.' },
  { title: 'CTFs & research', desc: 'Independent security research.' },
]
const now = [
  { k: 'Learning', v: 'Offensive security & exploit dev' },
  { k: 'Building', v: 'Client sites + this portfolio' },
]
const services = ['Web Design', 'Frontend Development', 'Security Review', 'Ongoing Support']
const CARD_TYPES = ['bio', 'stack', 'journey', 'now', 'services', 'contact', 'fun']

/* instagram: try the app, fall back to the web page */
function openInstagram(e) {
  const username = 'majkl_strnad'
  const appUrl = `instagram://user?username=${username}`
  const webUrl = `https://www.instagram.com/${username}/`

  const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent)
  if (!isMobile) return

  e.preventDefault()
  let leftPage = false
  const onVisibilityChange = () => { if (document.hidden) leftPage = true }
  document.addEventListener('visibilitychange', onVisibilityChange)

  window.location.href = appUrl
  setTimeout(() => {
    document.removeEventListener('visibilitychange', onVisibilityChange)
    if (!leftPage) window.location.href = webUrl
  }, 1000)
}

/* ── geometry ──────────────────────────────────────────── */
const n = CARD_TYPES.length
const step = 360 / n

const wide = ref(false) // desktop: landscape 540x340 cards, phones: portrait 320x440
const cw = computed(() => (wide.value ? 540 : 320))
const ch = computed(() => (wide.value ? 340 : 440))
const gap = computed(() => (wide.value ? 40 : 24))
// radius chosen so neighbouring faces never touch: chord between two faces >= card width + gap
const radius = computed(() => (cw.value + gap.value) / (2 * Math.sin(Math.PI / n)))
const perspective = computed(() => Math.max(1400, radius.value * 3))
// degrees of rotation per dragged pixel, so the front surface follows the finger 1:1
const degPerPx = computed(() => 180 / (Math.PI * radius.value))

const stageEl = ref(null)
const worldEl = ref(null)
const active = ref(0)

/* ── rotation + spring ─────────────────────────────────── */
let rot = 0
let vel = 0
let target = 0
let raf = null
let last = 0
let mql = null

const mod = (a, m) => ((a % m) + m) % m

function apply() {
  if (worldEl.value) {
    // push the cylinder back by its radius so the front card sits at z = 0 (true size)
    worldEl.value.style.transform = `translateZ(${-radius.value}px) rotateY(${rot}deg)`
  }
  const idx = mod(Math.round(-rot / step), n)
  if (idx !== active.value) active.value = idx
}

function tick(now) {
  const dt = Math.min((now - last) / 1000, 0.032)
  last = now
  const k = 120, c = 22, m = 0.6 // spring: stiffness, damping, mass
  const acc = (-k * (rot - target) - c * vel) / m
  vel += acc * dt
  rot += vel * dt
  if (Math.abs(rot - target) < 0.02 && Math.abs(vel) < 0.05) {
    rot = target
    vel = 0
    raf = null
    apply()
    return
  }
  apply()
  raf = requestAnimationFrame(tick)
}

function springTo(t) {
  target = t
  if (!raf) {
    last = performance.now()
    raf = requestAnimationFrame(tick)
  }
}
function stopSpring() {
  if (raf) cancelAnimationFrame(raf)
  raf = null
  vel = 0
}

function goTo(index) {
  const base = -index * step
  const turns = Math.round((rot - base) / 360)
  springTo(base + turns * 360)
}
function go(dir) {
  springTo(Math.round(rot / step) * step - dir * step)
}

/* ── drag / swipe ──────────────────────────────────────── */
let pointerId = null
let startX = 0
let startRot = 0
let dragging = false
let lastX = 0
let lastT = 0
let vx = 0 // px/s
let swallowClick = false

function onPointerDown(e) {
  if (e.pointerType === 'mouse' && e.button !== 0) return
  pointerId = e.pointerId
  startX = lastX = e.clientX
  lastT = e.timeStamp
  startRot = rot
  vx = 0
  dragging = false
  stopSpring() // let the user grab it mid-spin
}
function onPointerMove(e) {
  if (e.pointerId !== pointerId) return
  const dx = e.clientX - startX
  if (!dragging) {
    if (Math.abs(dx) < 4) return
    dragging = true
    // capture only once it is a real drag, so plain taps on links still work
    stageEl.value?.setPointerCapture(pointerId)
  }
  const dt = e.timeStamp - lastT
  if (dt > 0) vx = 0.7 * vx + 0.3 * (((e.clientX - lastX) / dt) * 1000)
  lastX = e.clientX
  lastT = e.timeStamp
  rot = startRot + dx * degPerPx.value
  apply()
}
function onPointerUp(e) {
  if (e.pointerId !== pointerId) return
  pointerId = null
  if (dragging) {
    swallowClick = true // swallow the click that ends a drag
    setTimeout(() => { swallowClick = false }, 60)
    const projected = rot + vx * degPerPx.value * 0.2
    springTo(Math.round(projected / step) * step)
  } else {
    springTo(Math.round(rot / step) * step)
  }
  dragging = false
}
function onClickCapture(e) {
  if (swallowClick) {
    e.preventDefault()
    e.stopPropagation()
  }
}

/* ── lifecycle ─────────────────────────────────────────── */
const onMq = () => {
  wide.value = mql.matches
  requestAnimationFrame(apply) // radius changed → re-apply the world transform
}
onMounted(() => {
  mql = window.matchMedia('(min-width: 900px)')
  wide.value = mql.matches
  mql.addEventListener('change', onMq)
  requestAnimationFrame(apply)
})
onBeforeUnmount(() => {
  mql?.removeEventListener('change', onMq)
  stopSpring()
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
.c3d {
  position: relative;
  width: 100%;
  min-height: calc(var(--c3d-ch, 440px) + 130px); /* never shorter than the card plus breathing room + button row */
  margin-inline: auto;
  align-self: stretch;
  background: var(--bg-color, #0a0a0a);
  font-family: 'Inter Variable', 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  -webkit-user-select: none;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
}

.stage {
  position: absolute; /* fills the whole component, so the cylinder's centre is the component's centre */
  inset: 0;
  overflow: hidden;
  cursor: grab;
  outline: none;
  touch-action: pan-y; /* vertical swipes still scroll the page, horizontal ones spin the carousel */
}
.stage:active { cursor: grabbing; }
.stage:focus-visible { box-shadow: inset 0 0 0 1px rgba(255, 192, 203, 0.5); }

.world {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 0;
  height: 0;
  transform-style: preserve-3d;
  will-change: transform;
}

.face {
  position: absolute;
  left: 50%;
  top: 50%;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border-radius: 2px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  background: linear-gradient(145deg, #161616, #0d0d0d);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.6);
  backface-visibility: hidden; /* the far side never shows mirrored text */
  filter: brightness(0.55);
  cursor: pointer;
  transition: filter 0.5s ease, border-color 0.5s ease, box-shadow 0.5s ease;
}
.face.is-active {
  cursor: auto;
  filter: brightness(1);
  border-color: rgba(255, 255, 255, 0.05); /* the spinning border takes over */
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.6), 0 0 40px rgba(255, 192, 203, 0.12);
}

/* rotating gradient border, same as the gallery cards */
.face::after {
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
.face.is-active::after {
  opacity: 1;
  animation-play-state: running;
}
@keyframes border-spin {
  0%   { --border-angle: 135deg; animation-timing-function: cubic-bezier(0.6, 0, 0.4, 1); }
  50%  { --border-angle: 315deg; animation-timing-function: cubic-bezier(0.6, 0, 0.4, 1); }
  100% { --border-angle: 495deg; }
}

.face-body {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 15px;
  height: 100%;
  box-sizing: border-box;
  padding: 32px 28px;
  pointer-events: none; /* side cards: clicks hit the face itself and bring it to the front */
}
.face.is-active .face-body { pointer-events: auto; }
.is-wide .face-body { gap: 12px; padding: 30px 38px; }
.face--fun .face-body { align-items: center; justify-content: center; }

/* nav: prev / dots / next */
.nav {
  position: absolute; /* overlaid at the bottom so it doesn't push the card off-centre */
  left: 0; right: 0;
  bottom: max(16px, env(safe-area-inset-bottom, 0px));
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 18px;
  pointer-events: none; /* only the buttons themselves are clickable */
}
.nav > * { pointer-events: auto; }
.dots { display: flex; gap: 8px; }

.arrow {
  width: 36px; height: 36px;
  display: grid; place-items: center;
  padding: 0;
  border-radius: 2px;
  color: rgba(255, 255, 255, 0.7);
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.12);
  cursor: pointer;
  -webkit-backdrop-filter: blur(6px);
  backdrop-filter: blur(6px);
  transition: color 0.25s, border-color 0.25s, background 0.25s, transform 0.2s;
}
.arrow :deep(svg) { width: 18px; height: 18px; }
.arrow:hover {
  color: #ffd1dc;
  border-color: rgba(255, 192, 203, 0.4);
  background: rgba(255, 192, 203, 0.08);
}
.arrow:active { transform: scale(0.92); }
.arrow:focus-visible { outline: 1px solid rgba(255, 192, 203, 0.6); outline-offset: 2px; }
.dot {
  width: 6px; height: 6px;
  padding: 0; border: 0;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.2);
  cursor: pointer;
  transition: width 0.3s, background 0.3s;
}
.dot:hover { background: rgba(255, 255, 255, 0.4); }
.dot.is-on { width: 24px; background: #ffd1dc; }

/* ── card content ── */
.label {
  font-size: 0.72rem;
  font-weight: 300;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: #ffd1dc;
  flex: 0 0 auto;
}
.card-title {
  margin: 0;
  font-size: 1.35rem;
  font-weight: 100;
  letter-spacing: 0.04em;
  line-height: 1.3;
  color: #fff;
  flex: 0 0 auto;
}
.lead { margin: 0; font-size: 15px; line-height: 1.6; font-weight: 300; color: rgba(255, 255, 255, 0.75); }

.status {
  margin-top: auto;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 0.7rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-weight: 300;
  color: rgba(255, 255, 255, 0.5);
  flex: 0 0 auto;
}
.status i {
  width: 7px; height: 7px;
  border-radius: 50%;
  background: #ffc0cb;
  box-shadow: 0 0 10px rgba(255, 192, 203, 0.7);
  animation: pulse 1.8s ease-in-out infinite;
}
@keyframes pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50%      { opacity: 0.4; transform: scale(0.7); }
}

.stack { display: flex; flex-direction: column; gap: 7px; flex: 0 0 auto; }
.stack-head {
  font-size: 0.68rem;
  letter-spacing: 0.26em;
  text-transform: uppercase;
  font-weight: 300;
  color: rgba(255, 255, 255, 0.4);
}
.chips { display: flex; flex-wrap: wrap; gap: 6px; }
.chip {
  font-size: 11.5px;
  font-weight: 300;
  padding: 5px 11px;
  border-radius: 2px;
  color: rgba(255, 255, 255, 0.85);
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: border-color 0.25s, color 0.25s;
}
.chip:hover { color: #fff; border-color: rgba(255, 192, 203, 0.4); }

.timeline { list-style: none; display: flex; flex-direction: column; gap: 15px; margin: 4px 0 0; padding: 0; }
.timeline li { position: relative; display: flex; gap: 14px; }
.timeline li::after {
  content: '';
  position: absolute;
  left: 3px; top: 16px;
  width: 1px; height: calc(100% + 5px);
  background: linear-gradient(rgba(255, 192, 203, 0.35), rgba(255, 192, 203, 0));
}
.timeline li:last-child::after { display: none; }
.is-wide .timeline { display: grid; grid-template-columns: 1fr 1fr; gap: 18px 24px; }
.is-wide .timeline li::after { display: none; }
.dot-mark {
  flex: 0 0 auto;
  width: 8px; height: 8px;
  margin-top: 4px;
  border-radius: 50%;
  background: #ffc0cb;
  box-shadow: 0 0 10px rgba(255, 192, 203, 0.6);
}
.t-title { font-size: 14px; font-weight: 400; color: #f2f2f2; }
.t-desc { font-size: 12.5px; line-height: 1.5; font-weight: 300; color: rgba(255, 255, 255, 0.5); }

.now-list { list-style: none; display: flex; flex-direction: column; gap: 12px; margin: 4px 0 0; padding: 0; }
.now-list li {
  display: flex; flex-direction: column; gap: 2px;
  padding-bottom: 10px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}
.now-list li:last-child { border-bottom: none; }
.now-k {
  font-size: 0.68rem;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  font-weight: 300;
  color: #ffd1dc;
}
.now-v { font-size: 14px; font-weight: 300; color: rgba(255, 255, 255, 0.8); }

.services-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; margin-top: 6px; }
.is-wide .services-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); }
.service {
  padding: 20px 14px;
  border-radius: 2px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.05);
  font-size: 13px;
  font-weight: 300;
  color: rgba(255, 255, 255, 0.85);
  min-width: 0;
  transition: border-color 0.25s, color 0.25s;
}
.is-wide .service { padding: 26px 12px; }
.service:hover { color: #fff; border-color: rgba(255, 192, 203, 0.35); }

.links { display: flex; flex-direction: column; gap: 10px; margin-top: 2px; flex: 0 0 auto; }
.is-wide .links { display: grid; grid-template-columns: 1fr 1fr; }
.link-row {
  display: flex; align-items: center; gap: 12px;
  padding: 8px 14px;
  border-radius: 2px;
  text-decoration: none;
  color: rgba(255, 255, 255, 0.85);
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.08);
  transition: background 0.2s, border-color 0.2s, transform 0.2s;
  min-width: 0;
}
.is-wide .link-row { padding: 10px 12px; }
.link-row:hover {
  background: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 192, 203, 0.35);
  transform: translateX(3px);
}
.is-wide .link-row:hover { transform: none; }
.link-ico {
  flex: 0 0 30px; height: 30px;
  display: grid; place-items: center;
  color: #ffd1dc;
}
.link-ico :deep(svg),
.link-arrow :deep(svg) { width: 18px; height: 18px; }
.link-text {
  flex: 1;
  font-size: 13px;
  font-weight: 300;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.link-arrow { color: rgba(255, 255, 255, 0.35); flex: 0 0 auto; }

.cta {
  position: relative;
  isolation: isolate;
  margin-top: auto;
  display: block;
  text-align: center;
  text-decoration: none;
  font-size: 0.75rem;
  font-weight: 300;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  padding: 16px 0;
  border-radius: 2px;
  color: #fff;
  background: #141414;
  border: 1px solid rgba(255, 255, 255, 0.15);
  overflow: hidden;
  transition: letter-spacing 0.4s cubic-bezier(0.2, 0.8, 0.2, 1), transform 0.2s;
  flex: 0 0 auto;
}
.cta::before {
  content: '';
  position: absolute;
  top: -250%;
  left: -250%;
  width: 600%;
  height: 600%;
  background: conic-gradient(
    from 0deg,
    rgba(255, 192, 203, 0.8),
    rgba(255, 182, 193, 0.8),
    rgba(255, 218, 224, 0.8),
    rgba(255, 192, 203, 0.8)
  );
  animation: rotate-gradient 12s linear infinite;
  z-index: -2;
  filter: blur(40px);
  opacity: 0.6;
}
.cta::after {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(18, 18, 18, 0.7);
  z-index: -1;
}
.cta:hover { letter-spacing: 0.4em; transform: scale(1.02); }
@keyframes rotate-gradient {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}

.face--fun .label { position: absolute; top: 32px; left: 28px; }
.is-wide.c3d .face--fun .label { top: 30px; left: 38px; }

.ps-wrap { position: relative; display: grid; place-items: center; }
.ps-heart {
  position: relative;
  z-index: 1;
  width: 110px;
  height: auto;
  color: #ffd1dc;
  fill: currentColor;
  filter: drop-shadow(0 0 16px rgba(255, 192, 203, 0.4));
  transform-origin: center;
  animation: heartbeat 1.5s ease-in-out infinite;
}
.is-wide .ps-heart { width: 84px; }
@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  12%      { transform: scale(1.14); }
  24%      { transform: scale(1); }
  36%      { transform: scale(1.09); }
  50%      { transform: scale(1); }
}
.ps-glow {
  position: absolute;
  width: 150px;
  height: 150px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 192, 203, 0.3), transparent 68%);
  pointer-events: none;
  animation: psGlow 1.5s ease-in-out infinite;
}
@keyframes psGlow {
  0%, 100% { opacity: 0.35; transform: scale(0.85); }
  50%      { opacity: 0.7;  transform: scale(1.1); }
}
.fun-text {
  position: absolute;
  left: 0; right: 0;
  bottom: 28px;
  margin: 0;
  text-align: center;
  font-family: monospace;
  font-size: 12.5px;
  font-weight: 300;
  letter-spacing: 0.04em;
  color: rgba(255, 255, 255, 0.5);
}

@media (prefers-reduced-motion: reduce) {
  .cta::before, .status i, .ps-heart, .ps-glow, .face::after { animation: none !important; }
  .face { transition: border-color 0.3s ease; }
}
</style>
