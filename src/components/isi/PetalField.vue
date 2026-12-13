// Lapisan paling atas: kelopak bunga ungu terhembus angin dari kiri ke kanan.
// Tiap kelopak = SVG berbentuk kelopak melengkung + gradien; animasi
// melayang horizontal, goyangan vertikal, dan rotasi (durasi acak).
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';

interface Petal {
  id: number;
  top: number; // posisi vertikal awal (%)
  size: number; // lebar px
  path: string; // varian bentuk kelopak
  aspect: number; // rasio tinggi/lebar
  dur: number; // durasi melintas
  delay: number;
  bob: number; // amplitudo goyangan vertikal (px)
  spin: number; // derajat rotasi total
  opacity: number;
  blur: number;
  gradId: string;
  shineId: string;
  from: string;
  to: string;
  edge: string; // warna tepi/urat
  veins: string[]; // path urat
  fold: string; // path bayangan lipatan
}

const fieldRef = ref<HTMLElement | null>(null);
const petals = ref<Petal[]>([]);
let observer: IntersectionObserver | null = null;

function rand(a: number, b: number) {
  return a + Math.random() * (b - a);
}

// Beberapa varian bentuk kelopak (lengkung/lebar/langsing/bulat).
const PETAL_PATHS = [
  // 0: lonjong melengkung (ujung meruncing)
  'M2 0 C22 -14 52 -10 60 14 C64 28 52 42 34 46 C16 50 0 40 0 26 C0 16 2 6 2 0 Z',
  // 1: lebar melebar (seperti kelopak mawar)
  'M4 6 C4 -6 26 -14 46 -8 C62 -3 68 16 58 32 C48 46 24 50 10 40 C0 33 -2 18 4 6 Z',
  // 2: lanset panjang melengkung
  'M2 2 C10 -10 34 -12 52 4 C66 17 60 34 44 40 C26 47 6 36 2 20 C0 12 0 6 2 2 Z',
  // 3: kecil membulat (ujung tertekuk)
  'M6 2 C20 -8 40 -4 48 10 C54 22 44 36 28 38 C14 40 2 30 2 18 C2 10 3 6 6 2 Z',
];

let uid = 0;

function buildPetal(layer: number): Petal {
  const base = rand(268, 294);
  const light = layer === 0 ? rand(62, 72) : rand(56, 68);
  const gradId = 'pg' + uid;
  const shineId = 'ps' + uid;
  uid++;
  const from = `hsl(${base} ${rand(55, 75)}% ${light + 14}%)`;
  const to = `hsl(${base - 8} ${rand(60, 80)}% ${light - 22}%)`;
  const edge = `hsl(${base - 6} ${rand(65, 85)}% ${light + 22}%)`;

  // Urat-urat fan dari pangkal kelopak (sekitar 4,26) menuju tepi kanan.
  const originX = 4;
  const originY = 26;
  const veins: string[] = [];
  const veinCount = 4 + Math.floor(rand(0, 3));
  for (let i = 0; i < veinCount; i++) {
    const t = i / (veinCount - 1);
    const ex = 52 + rand(-6, 6);
    const ey = 4 + t * 42 + rand(-4, 4);
    const cxp = originX + (ex - originX) * 0.55;
    const cyp = originY + (ey - originY) * 0.4 + rand(-6, 6);
    veins.push(`M${originX} ${originY} Q${cxp.toFixed(1)} ${cyp.toFixed(1)} ${ex.toFixed(1)} ${ey.toFixed(1)}`);
  }

  // Bayangan lipatan di sisi bawah/tepi (kesan melengkung 3D).
  const fold = `M6 34 Q34 50 ${58} ${26} Q40 44 6 34 Z`;

  return {
    id: uid,
    top: rand(-4, 96),
    size: layer === 0 ? rand(26, 44) : layer === 1 ? rand(18, 30) : rand(34, 60),
    path: PETAL_PATHS[Math.floor(rand(0, PETAL_PATHS.length))],
    aspect: rand(0.7, 1.25),
    dur: rand(9, 18),
    delay: -rand(0, 18),
    bob: rand(10, 40),
    spin: rand(-220, 220),
    opacity: layer === 0 ? rand(0.35, 0.5) : layer === 1 ? rand(0.6, 0.8) : rand(0.85, 1),
    blur: layer === 0 ? rand(2.5, 4) : layer === 1 ? rand(0.8, 1.6) : rand(0, 0.6),
    gradId,
    shineId,
    from,
    to,
    edge,
    veins,
    fold,
  };
}

onMounted(() => {
  const all: Petal[] = [];
  const plan = [
    { count: 6, layer: 0 },
    { count: 5, layer: 1 },
    { count: 5, layer: 2 },
  ];
  for (const p of plan) {
    for (let i = 0; i < p.count; i++) all.push(buildPetal(p.layer));
  }
  all.sort((a, b) => a.opacity - b.opacity);
  petals.value = all;

  const el = fieldRef.value;
  if (el && 'IntersectionObserver' in window) {
    observer = new IntersectionObserver(
      ([entry]) => el.classList.toggle('is-paused', !entry.isIntersecting),
      { threshold: 0.05 },
    );
    observer.observe(el);
  }
});

onUnmounted(() => {
  observer?.disconnect();
  observer = null;
});
</script>

<template>
  <div ref="fieldRef" class="petal-field" aria-hidden="true">
    <div
      v-for="p in petals"
      :key="p.id"
      class="petal"
      :style="{
        top: p.top + '%',
        width: p.size + 'px',
        opacity: p.opacity,
        filter: p.blur ? 'blur(' + p.blur + 'px)' : 'none',
        '--dur': p.dur + 's',
        '--delay': p.delay + 's',
        '--bob': p.bob + 'px',
        '--spin': p.spin + 'deg',
      }"
    >
      <div class="petal-inner" :style="{ aspectRatio: p.aspect }">
        <svg
          class="petal-svg"
          viewBox="0 0 64 50"
          width="100%"
          height="100%"
          preserveAspectRatio="none"
        >
          <defs>
            <linearGradient :id="p.gradId" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" :stop-color="p.from" />
              <stop offset="100%" :stop-color="p.to" />
            </linearGradient>
            <radialGradient :id="p.shineId" cx="0.32" cy="0.34" r="0.55">
              <stop offset="0%" stop-color="#fff" stop-opacity="0.55" />
              <stop offset="55%" stop-color="#fff" stop-opacity="0.08" />
              <stop offset="100%" stop-color="#fff" stop-opacity="0" />
            </radialGradient>
          </defs>
          <!-- Badan kelopak -->
          <path :d="p.path" :fill="`url(#${p.gradId})`" />
          <!-- Bayangan lipatan (kesan melengkung) -->
          <path :d="p.fold" fill="#000" opacity="0.12" />
          <!-- Urat-urat -->
          <g fill="none" :stroke="p.edge" stroke-width="0.5" opacity="0.5" stroke-linecap="round">
            <path v-for="(v, i) in p.veins" :key="i" :d="v" />
          </g>
          <!-- Highlight kilau -->
          <path :d="p.path" :fill="`url(#${p.shineId})`" />
          <!-- Tepi tipis -->
          <path :d="p.path" fill="none" :stroke="p.edge" stroke-width="0.6" opacity="0.45" />
        </svg>
      </div>
    </div>
  </div>
</template>

<style scoped>
.petal-field {
  position: absolute;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
  background: transparent;
  content-visibility: auto;
  contain: layout paint;
  contain-intrinsic-size: 1px 100vh;
}

.petal {
  position: absolute;
  left: -12vw;
  transform-origin: center;
  animation: fly var(--dur, 12s) linear var(--delay, 0s) infinite;
}
.petal-inner {
  transform-origin: center;
  animation: bob var(--dur, 12s) ease-in-out var(--delay, 0s) infinite alternate;
}
.petal-svg {
  display: block;
  filter: drop-shadow(0 0 6px rgba(160, 110, 230, 0.35));
}

/* Terbang kiri -> kanan (melewati layar) sambil sedikit berputar. */
@keyframes fly {
  0% {
    transform: translateX(0) rotate(0deg);
  }
  100% {
    transform: translateX(135vw) rotate(var(--spin, 180deg));
  }
}
/* Goyangan vertikal (seperti tertiup angin). */
@keyframes bob {
  0% {
    transform: translateY(calc(var(--bob, 20px) * -1));
  }
  100% {
    transform: translateY(var(--bob, 20px));
  }
}

.petal-field.is-paused .petal,
.petal-field.is-paused .petal-inner {
  animation-play-state: paused;
}

@media (prefers-reduced-motion: reduce) {
  .petal,
  .petal-inner {
    animation: none;
  }
}
</style>
