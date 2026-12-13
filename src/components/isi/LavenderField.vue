<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';

// Padang lavender prosedural dalam 3 lapisan kedalaman.
// Tiap bulir = rangkaian node bunga. Tiap node = gerombol kelopak berbentuk
// mangkuk/sekop yang tersusun melingkar, dengan bracts di pangkalnya.
// Rumput di dasar dengan panjang bervariasi.

interface Petal {
  d: string; // path kelopak
  fill: string; // warna kelopak
  shade: string; // bayangan sisi dalam
  rot: number;
  lift: number; // jarak dari pusat node (membuat kesan melingkar)
}
interface Bud {
  x: number;
  y: number;
  s: number;
  petals: Petal[];
  bracts: { d: string; fill: string; rot: number }[];
}
interface Blade {
  d: string; // path daun lanset (lokal)
  veinD: string; // urat tengah (lokal)
  fill: string;
  vein: string;
  x: number;
  y: number;
  rot: number;
}
interface Stem {
  id: number;
  d: string;
  buds: Bud[];
  blades: Blade[];
  stemColor: string;
  dur: number;
  delay: number;
  sway: number;
  opacity: number;
  blur: number;
  animate: boolean;
}

const stems = ref<Stem[]>([]);
// Rumput / daun lavender yang tersebar merata di dasar ladang.
const grass = ref<(Blade & { dur: number; delay: number; sway: number })[]>([]);
const fieldRef = ref<HTMLElement | null>(null);
let observer: IntersectionObserver | null = null;

function rand(a: number, b: number) {
  return a + Math.random() * (b - a);
}
const f = (n: number) => n.toFixed(1);

const VW = 1200;
const BASE_Y = 760;

// Kelopak lonjong (oval) dengan ujung membulat — bentuk kelopak lavender.
function petalPath(len: number, wid: number): string {
  const w = wid / 2;
  return `M0 0 C${f(-w * 0.6)} ${f(-len * 0.12)} ${f(-w)} ${f(-len * 0.45)} ${f(-w)} ${f(-len * 0.68)} C${f(-w)} ${f(-len * 0.9)} ${f(-w * 0.55)} ${f(-len)} 0 ${f(-len)} C${f(w * 0.55)} ${f(-len)} ${f(w)} ${f(-len * 0.9)} ${f(w)} ${f(-len * 0.68)} C${f(w)} ${f(-len * 0.45)} ${f(w * 0.6)} ${f(-len * 0.12)} 0 0 Z`;
}

// Titik pada kurva Bezier kubik (batang) pada t = 0..1.
function bez(
  p0: number, p1: number, p2: number, p3: number, t: number,
): number {
  const u = 1 - t;
  return u * u * u * p0 + 3 * u * u * t * p1 + 3 * u * t * t * p2 + t * t * t * p3;
}

// Daun lavender (lanset): panjang, sempit, meruncing di ujung. Path dibangun
// lokal dengan pangkal di (0,0) tumbuh ke -Y; template memindah & memutarnya.
function leafShape(len: number, wid: number): { d: string; veinD: string } {
  const w = wid / 2;
  const d = `M0 0 C${f(-w * 0.9)} ${f(-len * 0.15)} ${f(-w)} ${f(-len * 0.55)} ${f(-w * 0.35)} ${f(-len * 0.9)} L0 ${f(-len)} C${f(w * 0.35)} ${f(-len * 0.9)} ${f(w)} ${f(-len * 0.55)} ${f(w * 0.9)} ${f(-len * 0.15)} 0 0 Z`;
  const veinD = `M0 ${f(-len * 0.02)} L0 ${f(-len * 0.82)}`;
  return { d, veinD };
}

// Gerombol bunga (satu node bulir): 6–9 kelopak lonjong mengelilingi penuh
// dengan panjang & jarak bervariasi sehingga tampak rimbun, plus bracts.
function buildBud(bx: number, by: number, scale: number, hue: number, layer: number): Bud {
  const petals: Petal[] = [];
  const baseLen = rand(8.5, 11) * scale;
  const baseWid = baseLen * rand(0.36, 0.46);
  const lit = layer === 0 ? rand(34, 44) : rand(52, 64);
  const sat = rand(50, 66);
  const nPetal = 6 + Math.floor(rand(0, 3)); // 6–8 kelopak per node
  const start = rand(0, 360);
  for (let k = 0; k < nPetal; k++) {
    const h = hue + rand(-7, 7);
    // Kelopak belakang (sudut menghadap jauh) sedikit lebih gelap.
    const back = Math.abs(Math.sin(((k / nPetal) * Math.PI * 2))) * 6;
    const l = lit + rand(-5, 7) - back;
    const ang = start + (k / nPetal) * 360 + rand(-10, 10);
    petals.push({
      d: petalPath(baseLen * rand(0.8, 1.15), baseWid * rand(0.85, 1.1)),
      fill: `hsl(${f(h)} ${f(sat)}% ${f(l + 3)}%)`,
      shade: `hsl(${f(h)} ${f(sat + 8)}% ${f(l - 18)}%)`,
      rot: ang,
      lift: rand(0, 1.4) * scale,
    });
  }
  // Bracts: 2 daun penutup kecil di pangkal node (hijau keunguan).
  const bracts: { d: string; fill: string; rot: number }[] = [];
  for (let k = 0; k < 2; k++) {
    const dir = k === 0 ? -1 : 1;
    bracts.push({
      d: petalPath(baseLen * 0.8, baseWid * 0.55),
      fill: `hsl(${f(rand(118, 150))} ${f(rand(22, 32))}% ${f(rand(36, 46))}%)`,
      rot: dir * rand(58, 76),
    });
  }
  return { x: bx, y: by, s: scale, petals, bracts };
}

function buildStem(id: number, layer: number): Stem {
  const x = rand(-60, VW + 60);
  const h = rand(160, 400) * (layer === 0 ? 0.72 : layer === 1 ? 0.9 : 1);
  const topY = BASE_Y - h;
  const bend = rand(-95, 95);
  const topX = x + bend;
  const c1x = x + bend * 0.25;
  const c1y = BASE_Y - h * 0.4;
  const c2x = x + bend * 0.75;
  const c2y = BASE_Y - h * 0.72;
  const d = `M${f(x)} ${BASE_Y} C${f(c1x)} ${f(c1y)} ${f(c2x)} ${f(c2y)} ${f(topX)} ${f(topY)}`;

  const baseHue = rand(266, 290);

  // Bulir bunga menempel tepat pada kurva batang.
  // t berjalan dari ujung (1) turun ke pangkal bulir (~0.6).
  const buds: Bud[] = [];
  const n = 10 + Math.floor(rand(0, 5));
  const tBottom = rand(0.56, 0.66);
  for (let i = 0; i < n; i++) {
    const u = i / (n - 1); // 0 di ujung -> 1 di pangkal bulir
    const t = 1 - u * (1 - tBottom);
    const px = bez(x, c1x, c2x, topX, t);
    const py = bez(BASE_Y, c1y, c2y, topY, t);
    // Makin ke ujung (t besar) makin kecil.
    const scale = 0.45 + (1 - u) * 0.55;
    // Sedikit selang-seling ke kiri/kanan sumbu batang agar bulir terlihat padat.
    const side = (i % 2 === 0 ? 1 : -1) * rand(0.4, 1.2) * scale;
    buds.push(buildBud(px + side, py, scale, baseHue, layer));
  }

  const bladeColor = () => `hsl(${f(rand(82, 104))} ${f(rand(32, 46))}% ${f(rand(24, 34))}%)`;
  const bladeVein = () => `hsl(${f(rand(84, 104))} ${f(rand(26, 38))}% ${f(rand(40, 52))}%)`;

  const blades: Blade[] = [];
  if (layer >= 1) {
    // Daun lanset menempel di batang. Tidak semua tangkai berdaun, dan
    // jumlah pasangnya bervariasi agar vegetasi lebih sedikit & tidak seragam.
    const hasLeaves = layer === 2 ? Math.random() < 0.7 : Math.random() < 0.45;
    if (hasLeaves) {
      const pairs = Math.random() < 0.6 ? 1 : 2;
      for (let i = 0; i < pairs; i++) {
        const tLeaf = rand(0.18, 0.55); // posisi di batang (0 pangkal, 1 ujung)
        const lx = bez(x, c1x, c2x, topX, tLeaf);
        const ly = bez(BASE_Y, c1y, c2y, topY, tLeaf);
        const len = rand(60, 130) * (layer === 2 ? 1 : 0.8);
        const wid = len * rand(0.09, 0.13);
        for (const dir of [-1, 1]) {
          const { d, veinD } = leafShape(len * rand(0.85, 1.05), wid);
          blades.push({
            d,
            veinD,
            x: lx,
            y: ly,
            rot: dir * rand(22, 40),
            fill: bladeColor(),
            vein: bladeVein(),
          });
        }
      }
    }
  }

  return {
    id,
    d,
    buds,
    blades,
    stemColor: `hsl(${rand(98, 124)} 32% ${rand(14, 22)}%)`,
    dur: rand(3.4, 5.6),
    delay: rand(0, 3),
    sway: rand(1.4, 3) * (layer === 0 ? 1.3 : 1),
    opacity: layer === 0 ? rand(0.32, 0.45) : layer === 1 ? rand(0.72, 0.9) : 1,
    // Blur kedalaman untuk 2 lapisan belakang (depan tajam).
    blur: layer === 0 ? rand(1.6, 2.6) : layer === 1 ? rand(0.4, 1) : 0,
    // Lapisan belakang (blur + redup) tidak dianimasikan agar hemat.
    animate: layer >= 1,
  };
}

onMounted(() => {
  const all: Stem[] = [];
  let id = 0;
  const plan = [
    { count: 61, layer: 0 },
    { count: 48, layer: 1 },
    { count: 31, layer: 2 },
  ];
  for (const p of plan) {
    for (let i = 0; i < p.count; i++) all.push(buildStem(id++, p.layer));
  }
  all.sort((a, b) => a.opacity - b.opacity);
  stems.value = all;

  // Rumput merata di seluruh dasar — populasi dikurangi, panjang bervariasi.
  const blades: (Blade & { dur: number; delay: number; sway: number })[] = [];
  const grassCount = 35;
  for (let i = 0; i < grassCount; i++) {
    const x = rand(-40, VW + 40);
    const dir = Math.random() > 0.5 ? 1 : -1;
    // Panjang dibagi ke beberapa kelas agar tidak seragam.
    const lenClass = Math.random();
    const len =
      lenClass < 0.4 ? rand(35, 70)      // pendek
      : lenClass < 0.8 ? rand(80, 150)   // sedang
      : rand(170, 260);                  // tinggi
    const hue = rand(92, 138);
    const wid = len * rand(0.08, 0.14);
    const { d, veinD } = leafShape(len, wid);
    blades.push({
      d,
      veinD,
      x,
      y: BASE_Y + rand(-6, 6),
      rot: dir * rand(4, 26),
      fill: `hsl(${f(hue)} ${f(rand(24, 42))}% ${f(rand(16, 28))}%)`,
      vein: `hsl(${f(hue + 8)} ${f(rand(20, 34))}% ${f(rand(34, 46))}%)`,
      dur: rand(4, 7),
      delay: rand(0, 4),
      sway: rand(2, 4),
    });
  }
  blades.sort(() => Math.random() - 0.5);
  grass.value = blades;

  // Pause animasi saat section tak terlihat (hemat & hemat baterai).
  const el = fieldRef.value;
  if (el && 'IntersectionObserver' in window) {
    observer = new IntersectionObserver(
      ([entry]) => {
        el.classList.toggle('is-paused', !entry.isIntersecting);
      },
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
  <div ref="fieldRef" class="lavender-field" aria-hidden="true">
    <svg class="lav-svg" viewBox="0 -400 1200 1160" preserveAspectRatio="xMidYMax slice">
      <!-- Padang digeser sedikit ke bawah agar puncak bunga tak menutupi teks. -->
      <g transform="translate(0 120)">
      <!-- Rumput latar (di belakang tangkai) -->
      <g
        v-for="(b, i) in grass"
        :key="'gr' + i"
        class="stem"
        :style="{
          '--dur': b.dur + 's',
          '--delay': b.delay + 's',
          '--sway': b.sway + 'deg',
        }"
      >
        <g :transform="`translate(${f(b.x)} ${f(b.y)}) rotate(${f(b.rot)})`">
          <path :d="b.d" :fill="b.fill" :stroke="b.fill" stroke-width="0.5" stroke-linejoin="round" />
          <path :d="b.veinD" :stroke="b.vein" stroke-width="0.7" fill="none" stroke-linecap="round" />
        </g>
      </g>

      <g
        v-for="s in stems"
        :key="s.id"
        class="stem"
        :class="{ 'stem--static': !s.animate }"
        :style="{
          '--dur': s.dur + 's',
          '--delay': s.delay + 's',
          '--sway': s.sway + 'deg',
          opacity: s.opacity,
          filter: s.blur ? 'blur(' + s.blur + 'px)' : 'none',
        }"
      >
        <!-- Daun lavender (lanset) menempel di batang -->
        <g
          v-for="(b, i) in s.blades"
          :key="'b' + i"
          :transform="`translate(${f(b.x)} ${f(b.y)}) rotate(${f(b.rot)})`"
        >
          <path :d="b.d" :fill="b.fill" :stroke="b.fill" stroke-width="0.5" stroke-linejoin="round" />
          <path :d="b.veinD" :stroke="b.vein" stroke-width="0.7" fill="none" stroke-linecap="round" />
        </g>

        <!-- Batang -->
        <path
          :d="s.d"
          :stroke="s.stemColor"
          stroke-width="3.6"
          fill="none"
          stroke-linecap="round"
        />

        <!-- Gerombol bunga (node bulir) -->
        <g
          v-for="(bud, bi) in s.buds"
          :key="'bud' + bi"
          :transform="`translate(${f(bud.x)} ${f(bud.y)})`"
        >
          <!-- bracts di bawah kelopak -->
          <g v-for="(br, ri) in bud.bracts" :key="'br' + ri" :transform="`rotate(${br.rot})`">
            <path :d="br.d" :fill="br.fill" opacity="0.95" />
          </g>
          <!-- kelopak -->
          <g
            v-for="(c, ci) in bud.petals"
            :key="'c' + ci"
            :transform="`rotate(${c.rot}) translate(0 ${f(-c.lift)})`"
          >
            <path :d="c.d" :fill="c.fill" />
          </g>
        </g>
      </g>
      </g>
    </svg>
  </div>
</template>

<style scoped>
.lavender-field {
  position: absolute;
  inset: 0;
  overflow: hidden;
  background: transparent;
  /* Hindari render/paint saat section di luar viewport. */
  content-visibility: auto;
  contain: layout paint;
  contain-intrinsic-size: 1px 120vh;
}
.lav-svg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}
.stem {
  transform-box: fill-box;
  transform-origin: 50% 100%;
  animation: sway var(--dur, 4s) ease-in-out var(--delay, 0s) infinite alternate;
}
/* Lapisan belakang (blur + redup): statis untuk hemat. */
.stem--static {
  animation: none;
}
/* Pause seluruh animasi saat section tak terlihat. */
.lavender-field.is-paused .stem {
  animation-play-state: paused;
}
@keyframes sway {
  0% {
    transform: rotate(calc(var(--sway, 2.5deg) * -1));
  }
  100% {
    transform: rotate(var(--sway, 2.5deg));
  }
}
@media (prefers-reduced-motion: reduce) {
  .stem {
    animation: none;
  }
}
</style>
