// Kupu-kupu ungu berterbangan bebas di latar hitam (section ASCII #1).
// Sayap dianimasikan "flap" via CSS; perjalanan melayang memakai keyframes
// perjalanan (translate + rotate) dengan durasi/delay acak per kupu-kupu.
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';

interface Wing {
  path: string; // path sayap (lokal, engsel di 0,0)
  fill: string;
}
interface Butterfly {
  id: number;
  x: number; // posisi awal (%) di dalam wadah
  y: number;
  size: number; // lebar px
  wingColor: string;
  bodyColor: string;
  opacity: number;
  blur: number;
  flyDur: number; // durasi perjalanan
  flyDelay: number;
  flySway: number; // amplitudo goyangan lintasan (px)
  flip: boolean; // menghadap kiri/kanan
  flapDur: number; // durasi kepak sayap
  layer: number; // 0 belakang, 1 tengah, 2 depan (untuk z-index)
}

const fieldRef = ref<HTMLElement | null>(null);
const butterflies = ref<Butterfly[]>([]);
const textShown = ref(false);
let observer: IntersectionObserver | null = null;
let textObserver: IntersectionObserver | null = null;

function rand(a: number, b: number) {
  return a + Math.random() * (b - a);
}

// Bentuk sayap kupu-kupu. Sayap atas lebar memanjang & bersudut, sayap bawah
// lebih kecil membulat. Kembar kiri dibangun dengan x dicerminkan.
const WING_UPPER =
  'M0 0 C10 -22 34 -34 52 -28 C62 -24 65 -12 58 -2 C50 8 28 12 14 8 C8 6 3 3 0 0 Z';
const WING_LOWER = 'M0 0 C8 2 24 8 32 18 C38 26 34 40 20 40 C8 40 2 24 0 0 Z';
const WING_UPPER_L = mirror(WING_UPPER);
const WING_LOWER_L = mirror(WING_LOWER);

// Cermin horizontal path SVG sederhana (x -> -x) untuk path yang hanya memakai
// perintah M/C/L/Z dengan koordinat absolut.
function mirror(d: string): string {
  return d.replace(/([MLC])|(-?\d+(?:\.\d+)?)\s+(-?\d+(?:\.\d+)?)/g, (m, cmd, x, y) => {
    if (cmd) return cmd;
    return `${(-parseFloat(x)).toFixed(1)} ${y}`;
  });
}

function buildButterfly(id: number, layer: number): Butterfly {
  const base = rand(270, 292); // ungu
  const wingLight = layer === 0 ? rand(58, 68) : rand(62, 74);
  return {
    id,
    x: rand(4, 96),
    y: rand(8, 92),
    size: layer === 0 ? rand(34, 52) : layer === 1 ? rand(52, 84) : rand(80, 130),
    wingColor: `hsl(${base} ${rand(55, 72)}% ${wingLight}%)`,
    bodyColor: `hsl(${base + 6} ${rand(45, 60)}% ${wingLight - 24}%)`,
    opacity: layer === 0 ? rand(0.55, 0.68) : layer === 1 ? rand(0.78, 0.9) : rand(0.92, 1),
    blur: layer === 0 ? rand(2, 3.2) : layer === 1 ? rand(0.6, 1.2) : 0,
    flyDur: rand(18, 34),
    flyDelay: -rand(0, 20),
    flySway: rand(24, 70) * (layer === 0 ? 0.6 : 1),
    flip: Math.random() > 0.5,
    flapDur: rand(0.45, 0.8),
    layer,
  };
}

onMounted(() => {
  const all: Butterfly[] = [];
  let id = 0;
  const plan = [
    { count: 4, layer: 0 },
    { count: 2, layer: 1 },
    { count: 2, layer: 2 },
  ];
  for (const p of plan) {
    for (let i = 0; i < p.count; i++) all.push(buildButterfly(id++, p.layer));
  }
  all.sort((a, b) => a.opacity - b.opacity);
  butterflies.value = all;

  const el = fieldRef.value;
  if (el && 'IntersectionObserver' in window) {
    // Sleep: pause semua animasi saat section tak terlihat (hemat performa).
    observer = new IntersectionObserver(
      ([entry]) => el.classList.toggle('is-paused', !entry.isIntersecting),
      { threshold: 0.05 },
    );
    observer.observe(el);

    // Fade-in teks sekali saat section mulai terlihat.
    textObserver = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          textShown.value = true;
          textObserver?.disconnect();
          textObserver = null;
        }
      },
      { threshold: 0.35 },
    );
    textObserver.observe(el);
  } else {
    textShown.value = true;
  }
});

onUnmounted(() => {
  observer?.disconnect();
  observer = null;
  textObserver?.disconnect();
  textObserver = null;
});
</script>

<template>
  <div ref="fieldRef" class="butterfly-field" aria-hidden="true">
    <div class="btf-text" :class="{ 'is-shown': textShown }" aria-hidden="true">
      <img
        class="btf-img"
        src="/iloveyou-flower.png"
        alt="I Love You"
        draggable="false"
      />
    </div>
    <div
      v-for="b in butterflies"
      :key="b.id"
      class="b-fly"
      :style="{
        left: b.x + '%',
        top: b.y + '%',
        width: b.size + 'px',
        opacity: b.opacity,
        filter: b.blur ? 'blur(' + b.blur + 'px)' : 'none',
        zIndex: b.layer === 2 ? 4 : b.layer === 1 ? 2 : 1,
        '--fly-dur': b.flyDur + 's',
        '--fly-delay': b.flyDelay + 's',
        '--fly-sway': b.flySway + 'px',
        '--flap-dur': b.flapDur + 's',
        transform: b.flip ? 'scaleX(-1)' : 'none',
      }"
    >
      <div class="b-path">
        <div class="b-scale">
          <svg class="b-svg" viewBox="-70 -36 140 92" width="100%" height="100%">
            <!-- Sayap kiri -->
            <g class="wing wing-left">
              <path :d="WING_UPPER_L" :fill="b.wingColor" />
              <path :d="WING_LOWER_L" :fill="b.wingColor" opacity="0.85" />
            </g>
            <!-- Sayap kanan -->
            <g class="wing wing-right">
              <path :d="WING_UPPER" :fill="b.wingColor" />
              <path :d="WING_LOWER" :fill="b.wingColor" opacity="0.85" />
            </g>
            <!-- Badan -->
            <ellipse cx="0" cy="6" rx="2.6" ry="15" :fill="b.bodyColor" />
            <circle cx="0" cy="-8" r="3.2" :fill="b.bodyColor" />
            <!-- Antena -->
            <path
              d="M-1 -10 C-6 -19 -12 -21 -15 -20 M1 -10 C6 -19 12 -21 15 -20"
              :stroke="b.bodyColor"
              stroke-width="1.1"
              fill="none"
              stroke-linecap="round"
            />
          </svg>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.butterfly-field {
  position: absolute;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
  background: transparent;
  content-visibility: auto;
  contain: layout paint;
  contain-intrinsic-size: 1px 120vh;
}

/* Teks di lapisan tengah: kupu depan (z-index 4) menutupinya → efek 3D. */
.btf-text {
  position: absolute;
  inset: 0;
  z-index: 3;
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: none;
  /* Fade-in + sedikit naik saat section terlihat. */
  opacity: 0;
  transform: translateY(24px);
  transition:
    opacity 0.7s ease-out,
    transform 0.7s ease-out;
}
.btf-text.is-shown {
  opacity: 1;
  transform: translateY(0);
}
.btf-img {
  width: min(96%, 1500px);
  height: auto;
  user-select: none;
  pointer-events: none;
  filter: drop-shadow(0 0 18px rgba(150, 100, 220, 0.25));
}

.b-fly {
  position: absolute;
  transform-origin: center;
  will-change: transform;
  animation: meander var(--fly-dur, 26s) ease-in-out var(--fly-delay, 0s) infinite alternate;
}
.b-fly .b-path {
  transform-origin: center;
  animation: drift var(--fly-dur, 26s) ease-in-out var(--fly-delay, 0s) infinite alternate;
}

/* Pembungkus untuk glow + reaksi hover (terpisah agar tak bentrok dengan
   animasi translate/rotate di .b-fly dan .b-path). */
.b-scale {
  transform-origin: center;
  filter: drop-shadow(0 0 5px rgba(170, 120, 255, 0.55));
  transition:
    transform 0.25s ease-out,
    filter 0.25s ease-out;
  pointer-events: auto;
  cursor: default;
}
.b-fly:hover {
  /* Naikkan di atas teks saat hover (menimpa z-index inline). */
  z-index: 6 !important;
}
.b-fly:hover .b-scale {
  transform: scale(1.3);
  filter: drop-shadow(0 0 14px rgba(200, 160, 255, 0.95));
}

/* Lintasan melayang: geser horizontal + goyangan vertikal. */
@keyframes meander {
  0% {
    translate: -6vw calc(var(--fly-sway, 40px) * -1);
  }
  50% {
    translate: 6vw var(--fly-sway, 40px);
  }
  100% {
    translate: 14vw calc(var(--fly-sway, 40px) * -0.3);
  }
}
@keyframes drift {
  0% {
    transform: rotate(-6deg) translateY(0);
  }
  100% {
    transform: rotate(6deg) translateY(-18px);
  }
}

/* Kepak sayap: kedua sayap mengecil ke arah engsel (badan di x=0). */
.wing {
  transform-box: fill-box;
  animation: flap var(--flap-dur, 0.6s) ease-in-out infinite alternate;
}
.wing-left {
  transform-origin: 100% 60%;
}
.wing-right {
  transform-origin: 0% 60%;
}
@keyframes flap {
  0% {
    transform: scaleX(1);
  }
  100% {
    transform: scaleX(0.5);
  }
}

/* Sleep: pause semua animasi saat section tak terlihat. */
.butterfly-field.is-paused .b-fly,
.butterfly-field.is-paused .wing {
  animation-play-state: paused;
}

@media (prefers-reduced-motion: reduce) {
  .b-fly,
  .b-fly .b-path,
  .wing {
    animation: none;
  }
  .btf-text {
    transition: none;
  }
}
</style>
