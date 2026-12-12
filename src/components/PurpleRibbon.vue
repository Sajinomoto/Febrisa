<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue';
import gsap from 'gsap';

const props = withDefaults(
  defineProps<{
    href?: string;
  }>(),
  {
    href: '/isi',
  }
);

const rootRef = ref<HTMLDivElement | null>(null);
const ribbonSvgRef = ref<SVGSVGElement | null>(null);
const bowSvgRef = ref<SVGSVGElement | null>(null);
const bowWrapRef = ref<HTMLDivElement | null>(null);
const overlayRef = ref<HTMLElement | null>(null);

// ============================================================
// KONFIGURASI TRANSISI (ubah di sini kapan saja)
// ------------------------------------------------------------
// FADE_DURATION = lama fade hitam (detik).
// EXTRA_DELAY   = jeda tambahan setelah fade selesai sebelum pindah halaman
//                 (detik). Kalau 0, pindah tepat saat fade hitam penuh.
// ============================================================
const FADE_DURATION = 5;
const EXTRA_DELAY = 0;

let isOpening = false;
let timeline: gsap.core.Timeline | null = null;

function open() {
  if (isOpening) return;
  isOpening = true;

  const root = rootRef.value;
  const overlay = overlayRef.value;
  if (!root || !overlay) return;

  const q = <T extends SVGElement>(sel: string) => root.querySelector<T>(sel);

  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  let navigated = false;
  const navigate = () => {
    if (navigated) return;
    navigated = true;
    window.location.href = props.href;
  };

  if (reduceMotion) {
    gsap.to(overlay, { opacity: 1, duration: 0.25, pointerEvents: 'auto', onComplete: navigate });
    return;
  }

  // Hentikan efek idle agar tidak bentrok dengan animasi buka.
  idleTween?.kill();
  idleTween = null;
  if (bowSvgRef.value) {
    // Reset scale + matikan glow statis (drop-shadow) agar tidak tertinggal.
    gsap.set(bowSvgRef.value, { scale: 1, filter: 'none' });
    bowSvgRef.value.style.filter = 'none';
  }

  const leftRibbon = q<SVGGElement>('[data-ribbon-left]');
  const rightRibbon = q<SVGGElement>('[data-ribbon-right]');
  const bow = q<SVGGElement>('[data-bow]');
  const leftLoop = q<SVGGElement>('[data-bow-loop-left]');
  const rightLoop = q<SVGGElement>('[data-bow-loop-right]');
  const leftTail = q<SVGGElement>('[data-bow-tail-left]');
  const rightTail = q<SVGGElement>('[data-bow-tail-right]');
  const knot = q<SVGGElement>('[data-bow-knot]');
  const flash = q<SVGLineElement>('[data-snip-flash]');
  const flashGlow = q<SVGCircleElement>('[data-snip-glow]');

  // Partikel percikan (elemen HTML overlay di dalam rootRef)
  const sparks = Array.from(root.querySelectorAll<HTMLElement>('[data-spark]'));

  const tl = gsap.timeline({ onComplete: navigate });
  timeline = tl;

  // ========================================================
  // ALUR: IKAT → LEPAS → TERURAI
  // ========================================================

  // FASE 1 — IKAT: batang pita ditarik MASUK ke simpul, simpul mengencang.
  // (fase yang sebelumnya tidak ada — memberi jeda "ditarik ketat")
  const TIGHTEN = 0.42; // durasi fase mengencang
  if (bow) {
    timeline.to(
      bow,
      { scale: 0.82, duration: TIGHTEN, ease: 'power2.inOut', transformOrigin: '50% 50%' },
      0
    );
  }
  if (leftRibbon) {
    timeline.to(leftRibbon, { x: '2.2%', scaleX: 0.98, duration: TIGHTEN, ease: 'power2.inOut' }, 0);
  }
  if (rightRibbon) {
    timeline.to(rightRibbon, { x: '-2.2%', scaleX: 0.98, duration: TIGHTEN, ease: 'power2.inOut' }, 0);
  }
  if (knot) {
    // simpul sedikit menyempit (terikat rapat)
    timeline.to(knot, { scale: 1.12, scaleX: 0.8, transformOrigin: '50% 50%', duration: TIGHTEN, ease: 'power2.inOut' }, 0);
  }

  // FASE 2 — TEGANG: getaran kecil saat tali ditarik maksimal (hold + tremor)
  const HOLD_T = TIGHTEN; // waktu mulai tremor
  if (bow) {
    timeline.to(bow, { rotation: 1.2, duration: 0.06, ease: 'power1.inOut', transformOrigin: '50% 50%' }, HOLD_T)
      .to(bow, { rotation: -1.2, duration: 0.06, ease: 'power1.inOut', transformOrigin: '50% 50%' }, HOLD_T + 0.08)
      .to(bow, { rotation: 0, duration: 0.06, ease: 'power1.inOut', transformOrigin: '50% 50%' }, HOLD_T + 0.16);
  }

  // FASE 3 — LEPAS: sekar garis potong + kilatan, lalu SNAP batang pita keluar.
  const SNAP_T = HOLD_T + 0.24;
  if (flash) {
    gsap.set(flash, { opacity: 0, scaleX: 0, transformOrigin: '500px 30px' });
    timeline
      .to(flash, { opacity: 1, scaleX: 1, duration: 0.08, ease: 'power4.out' }, SNAP_T)
      .to(flash, { opacity: 0, duration: 0.2, ease: 'power2.in' }, SNAP_T + 0.16);
  }
  if (flashGlow) {
    gsap.set(flashGlow, { opacity: 0, scale: 0.15, transformOrigin: '500px 30px' });
    timeline
      .to(flashGlow, { opacity: 0.85, scale: 1.9, duration: 0.2, ease: 'power2.out' }, SNAP_T)
      .to(flashGlow, { opacity: 0, scale: 2.6, duration: 0.3, ease: 'power2.in' }, SNAP_T + 0.2);
  }

  // batang pita terpelanting keluar dengan elastic (respon ketegangan yang lepas)
  if (leftRibbon) {
    timeline.to(
      leftRibbon,
      { x: '-55%', rotation: -4, scaleX: 1.06, opacity: 0, transformOrigin: '100% 50%', duration: 0.9, ease: 'elastic.out(0.9, 0.55)' },
      SNAP_T
    );
  }
  if (rightRibbon) {
    timeline.to(
      rightRibbon,
      { x: '55%', rotation: 4, scaleX: 1.06, opacity: 0, transformOrigin: '0% 50%', duration: 0.9, ease: 'elastic.out(0.9, 0.55)' },
      SNAP_T
    );
  }

  // FASE 4 — TERURAI: simpul meletus, kelopak terbang, ekor jatuh
  if (knot) {
    timeline
      .to(knot, { scale: 1.4, scaleX: 1.4, duration: 0.08, ease: 'back.out(3)', transformOrigin: '50% 50%' }, SNAP_T)
      .to(knot, { scale: 0, opacity: 0, duration: 0.3, ease: 'back.in(2)', transformOrigin: '50% 50%' }, SNAP_T + 0.1);
  }
  if (leftLoop) {
    timeline.to(
      leftLoop,
      { x: -50, y: -44, rotation: -80, scale: 0.28, opacity: 0, transformOrigin: '100% 100%', duration: 0.8, ease: 'power3.out' },
      SNAP_T + 0.02
    );
  }
  if (rightLoop) {
    timeline.to(
      rightLoop,
      { x: 50, y: -44, rotation: 80, scale: 0.28, opacity: 0, transformOrigin: '0% 100%', duration: 0.8, ease: 'power3.out' },
      SNAP_T + 0.02
    );
  }
  if (leftTail) {
    timeline.to(
      leftTail,
      { x: -28, y: 86, rotation: -60, opacity: 0, transformOrigin: '100% 0%', duration: 0.95, ease: 'power2.in' },
      SNAP_T
    );
  }
  if (rightTail) {
    timeline.to(
      rightTail,
      { x: 28, y: 86, rotation: 60, opacity: 0, transformOrigin: '0% 0%', duration: 0.95, ease: 'power2.in' },
      SNAP_T
    );
  }

  // FASE 4b — pastikan SELURUH wrapper bow (termasuk filter/shadow SVG) memudar
  if (bowWrapRef.value) {
    timeline.to(bowWrapRef.value, { opacity: 0, duration: 0.5, ease: 'power2.in' }, SNAP_T + 0.18);
  }

  // FASE 4c — batang pita SVG punya drop-shadow sendiri; fade seluruh SVG agar
  // bayangan tipisnya tidak tertinggal.
  if (ribbonSvgRef.value) {
    timeline.to(ribbonSvgRef.value, { opacity: 0, duration: 0.4, ease: 'power2.in' }, SNAP_T + 0.35);
  }

  // FASE 5 — percikan ungu menyebar dari titik lepas
  sparks.forEach((spark, i) => {
    const angle = (Math.PI * 2 * i) / sparks.length + Math.random() * 0.6;
    const dist = 60 + Math.random() * 90;
    const dx = Math.cos(angle) * dist;
    const dy = Math.sin(angle) * dist;
    const t0 = SNAP_T + 0.02 + i * 0.01;
    tl.fromTo(
      spark,
      { x: 0, y: 0, opacity: 0, scale: 0.3 },
      { x: dx, y: dy, opacity: 1, scale: 1, duration: 0.35, ease: 'power3.out' },
      t0
    );
    tl.to(
      spark,
      { y: dy + 40, opacity: 0, scale: 0.2, duration: 0.6, ease: 'power2.in' },
      t0 + 0.35
    );
  });

  // FASE 6 — fade ke hitam lalu navigasi (durasi diatur FADE_DURATION).
  timeline.to(overlay, { opacity: 1, duration: FADE_DURATION, ease: 'power2.inOut' }, SNAP_T + 0.7);

  // Pengaman: pastikan semua elemen efek benar-benar hilang sebelum navigasi
  timeline.call(() => {
    if (flash) flash.style.opacity = '0';
    if (flashGlow) flashGlow.style.opacity = '0';
    if (ribbonSvgRef.value) {
      ribbonSvgRef.value.style.opacity = '0';
      ribbonSvgRef.value.style.visibility = 'hidden';
    }
    if (bowWrapRef.value) {
      bowWrapRef.value.style.opacity = '0';
      bowWrapRef.value.style.visibility = 'hidden';
    }
    if (bowSvgRef.value) bowSvgRef.value.style.filter = 'none';
    sparks.forEach((s) => {
      s.style.opacity = '0';
      s.style.display = 'none';
    });
  }, undefined, SNAP_T + 1.15);

  // Jaminan navigasi: lepas dari onComplete timeline agar tidak bisa "nyangkut".
  // Navigasi terjadi setelah fade penuh: SNAP_T + 0.7 + FADE_DURATION + EXTRA_DELAY.
  window.setTimeout(navigate, (SNAP_T + 0.7 + FADE_DURATION + EXTRA_DELAY) * 1000);

  // Jaminan pembersihan: apa pun yang terjadi pada timeline GSAP, sembunyikan
  // semua elemen pita & efek secara paksa sebelum navigasi. Ini menjaga agar
  // tidak ada bow/garis/glow/spark yang tertinggal di frame transisi.
  window.setTimeout(() => {
    if (bowWrapRef.value) {
      bowWrapRef.value.style.opacity = '0';
      bowWrapRef.value.style.visibility = 'hidden';
    }
    if (ribbonSvgRef.value) {
      ribbonSvgRef.value.style.opacity = '0';
      ribbonSvgRef.value.style.visibility = 'hidden';
    }
    if (flash) flash.style.opacity = '0';
    if (flashGlow) flashGlow.style.opacity = '0';
    sparks.forEach((s) => {
      s.style.opacity = '0';
      s.style.display = 'none';
    });
  }, (SNAP_T + 1.05) * 1000);
}

function handleKeydown(event: KeyboardEvent) {
  if (event.key === 'Enter' || event.key === ' ') {
    event.preventDefault();
    open();
  }
}

// Efek idle: zoom in/out halus + glow berdenyut pada simpul bow.
let idleTween: gsap.core.Timeline | null = null;

onMounted(() => {
  const bowSvg = bowSvgRef.value;
  if (!bowSvg) return;
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;

  idleTween = gsap
    .timeline({ repeat: -1, yoyo: true, defaults: { duration: 1.8, ease: 'sine.inOut' } })
    .to(bowSvg, {
      scale: 1.06,
      filter: 'drop-shadow(0 0 10px rgba(192,132,252,0.75)) drop-shadow(0 0 22px rgba(168,85,247,0.45))',
    });
});

onBeforeUnmount(() => {
  idleTween?.kill();
});
</script>

<template>
  <div class="relative flex w-full items-center justify-center">
    <button
      type="button"
      @click="open"
      @keydown="handleKeydown"
      aria-label="Buka halaman selanjutnya"
      class="group relative flex w-full cursor-pointer items-center justify-center border-0 bg-transparent p-0 select-none focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-purple-300/70 focus-visible:ring-offset-2 focus-visible:ring-offset-transparent"
    >
      <div ref="rootRef" class="relative block w-full pb-20">
        <!-- Batang pita panjang (stretch horizontal, bergelombang) -->
        <svg
          ref="ribbonSvgRef"
          viewBox="0 0 1000 60"
          preserveAspectRatio="none"
          class="block h-10 w-full overflow-visible"
          role="presentation"
        >
          <defs>
            <!-- Bayangan lembut dibuat DI DALAM SVG agar ikut memudar bersama path -->
            <filter id="ribbonShadow" x="-5%" y="-120%" width="110%" height="340%">
              <feDropShadow dx="0" dy="6" stdDeviation="7" flood-color="#3b0764" flood-opacity="0.5" />
            </filter>

            <linearGradient id="ribbonBodyGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#a855f7" />
              <stop offset="45%" stop-color="#7e22ce" />
              <stop offset="100%" stop-color="#4c1d95" />
            </linearGradient>
            <linearGradient id="ribbonShineGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#f3e8ff" stop-opacity="0.55" />
              <stop offset="35%" stop-color="#f3e8ff" stop-opacity="0" />
            </linearGradient>

            <!-- Mask: alpha memudar ke transparan di kedua ujung -->
            <linearGradient id="edgeFade" x1="0" y1="0" x2="1000" y2="0" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#fff" stop-opacity="0" />
              <stop offset="8%" stop-color="#fff" stop-opacity="0.15" />
              <stop offset="22%" stop-color="#fff" stop-opacity="1" />
              <stop offset="78%" stop-color="#fff" stop-opacity="1" />
              <stop offset="92%" stop-color="#fff" stop-opacity="0.15" />
              <stop offset="100%" stop-color="#fff" stop-opacity="0" />
            </linearGradient>
            <mask id="ribbonEdgeMask">
              <rect x="0" y="0" width="1000" height="60" fill="url(#edgeFade)" />
            </mask>

            <!-- Desaturasi ujung: gradien kelabu ber-alpha di kiri & kanan -->
            <linearGradient id="desatLeft" x1="0" y1="0" x2="220" y2="0" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#9ca3af" stop-opacity="0.85" />
              <stop offset="100%" stop-color="#9ca3af" stop-opacity="0" />
            </linearGradient>
            <linearGradient id="desatRight" x1="1000" y1="0" x2="780" y2="0" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#9ca3af" stop-opacity="0.85" />
              <stop offset="100%" stop-color="#9ca3af" stop-opacity="0" />
            </linearGradient>

            <!-- Glow kilatan potong (radial) -->
            <radialGradient id="snipGlowGrad" cx="500" cy="30" r="18" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#f5eaff" stop-opacity="1" />
              <stop offset="45%" stop-color="#c084fc" stop-opacity="0.7" />
              <stop offset="100%" stop-color="#a855f7" stop-opacity="0" />
            </radialGradient>
          </defs>

          <!-- Batang pita: kiri & kanan bertemu di tengah (x=500).
               Tiap sisi adalah SATU grup (body + shine + desat) sehingga bergerak
               & memudar bersama — tidak ada dekorasi yang tertinggal. -->
          <g mask="url(#ribbonEdgeMask)">
            <!-- ===== Sisi kiri ===== -->
            <g data-ribbon-left>
              <path
                d="M0 18 C 120 14, 220 22, 340 17 C 410 14, 460 20, 500 18 L 500 42 C 460 40, 410 46, 340 43 C 220 48, 120 40, 0 44 Z"
                fill="url(#ribbonBodyGrad)"
                filter="url(#ribbonShadow)"
              />
              <path
                d="M0 22 C 120 18, 220 26, 340 21 C 410 18, 460 24, 500 22 L 500 25 C 460 27, 410 21, 340 24 C 220 29, 120 21, 0 25 Z"
                fill="url(#ribbonShineGrad)"
              />
              <path
                d="M0 18 C 120 14, 220 22, 340 17 C 410 14, 460 20, 500 18 L 500 42 C 460 40, 410 46, 340 43 C 220 48, 120 40, 0 44 Z"
                fill="url(#desatLeft)"
              />
            </g>

            <!-- ===== Sisi kanan ===== -->
            <g data-ribbon-right>
              <path
                d="M500 18 C 540 20, 590 14, 660 17 C 780 22, 880 14, 1000 18 L 1000 44 C 880 40, 780 48, 660 43 C 590 46, 540 40, 500 42 Z"
                fill="url(#ribbonBodyGrad)"
                filter="url(#ribbonShadow)"
              />
              <path
                d="M500 22 C 540 24, 590 18, 660 21 C 780 26, 880 18, 1000 22 L 1000 25 C 880 21, 780 29, 660 24 C 590 21, 540 27, 500 25 Z"
                fill="url(#ribbonShineGrad)"
              />
              <path
                d="M500 18 C 540 20, 590 14, 660 17 C 780 22, 880 14, 1000 18 L 1000 44 C 880 40, 780 48, 660 43 C 590 46, 540 40, 500 42 Z"
                fill="url(#desatRight)"
              />
            </g>
          </g>

          <!-- Kilatan potong di titik tengah -->
          <circle
            data-snip-glow
            cx="500"
            cy="30"
            r="18"
            fill="url(#snipGlowGrad)"
            opacity="0"
          />
          <line
            data-snip-flash
            x1="486"
            y1="8"
            x2="514"
            y2="52"
            stroke="#f5eaff"
            stroke-width="2.5"
            stroke-linecap="round"
            opacity="0"
          />
        </svg>

        <!-- Simpul bow menempel di batang (top menyesuaikan tinggi batang h-10) -->
        <!-- Wrapper posisi tetap; SVG di dalamnya dianimasikan scale/glow secara terpisah -->
        <div
          ref="bowWrapRef"
          class="pointer-events-none absolute left-1/2 top-5 -translate-x-1/2 -translate-y-1/2"
          aria-hidden="true"
        >
          <svg
            ref="bowSvgRef"
            viewBox="0 0 200 168"
            class="block h-34 w-40 origin-center overflow-visible sm:h-42 sm:w-50"
            aria-hidden="true"
          >
          <defs>
            <!-- Gradien kelopak kiri (dari terang ke gelap ke arah bawah) -->
            <linearGradient id="loopLeftGrad" x1="0" y1="0" x2="0.4" y2="1">
              <stop offset="0%" stop-color="#d8b4fe" />
              <stop offset="35%" stop-color="#a855f7" />
              <stop offset="70%" stop-color="#7e22ce" />
              <stop offset="100%" stop-color="#4c1d95" />
            </linearGradient>
            <!-- Gradien kelopak kanan -->
            <linearGradient id="loopRightGrad" x1="1" y1="0" x2="0.6" y2="1">
              <stop offset="0%" stop-color="#e9d5ff" />
              <stop offset="30%" stop-color="#c084fc" />
              <stop offset="65%" stop-color="#7e22ce" />
              <stop offset="100%" stop-color="#3b0764" />
            </linearGradient>
            <!-- Gradien ekor -->
            <linearGradient id="tailGrad" x1="0" y1="0" x2="0.3" y2="1">
              <stop offset="0%" stop-color="#a855f7" />
              <stop offset="100%" stop-color="#4c1d95" />
            </linearGradient>
            <!-- Gradien simpul -->
            <linearGradient id="knotGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#a78bfa" />
              <stop offset="50%" stop-color="#6d28d9" />
              <stop offset="100%" stop-color="#3b0764" />
            </linearGradient>
            <!-- Highlighter satin -->
            <linearGradient id="satinShine" x1="0" y1="0" x2="1" y2="0">
              <stop offset="0%" stop-color="#ffffff" stop-opacity="0" />
              <stop offset="45%" stop-color="#ffffff" stop-opacity="0.55" />
              <stop offset="100%" stop-color="#ffffff" stop-opacity="0" />
            </linearGradient>
            <!-- Bayangan dalam kelopak -->
            <radialGradient id="loopShadow" cx="0.5" cy="0.9" r="0.7">
              <stop offset="0%" stop-color="#2e1065" stop-opacity="0.55" />
              <stop offset="100%" stop-color="#2e1065" stop-opacity="0" />
            </radialGradient>
          </defs>

          <g data-bow>
            <!-- ===== EKOR (di belakang kelopak) ===== -->
            <!-- Ekor kiri: lebih panjang, melengkung keluar, ujung bertakik V dalam -->
            <g data-bow-tail-left>
              <path
                d="M94 88 C 72 104, 50 128, 32 150 L 46 150 L 58 128 L 70 150 L 90 150 C 88 122, 98 104, 104 94 Z"
                fill="url(#tailGrad)"
                stroke="#2e1065"
                stroke-opacity="0.35"
                stroke-width="1.1"
                stroke-linejoin="round"
              />
              <!-- Lipatan tengah ekor -->
              <path d="M90 98 C 76 116, 60 134, 50 148" fill="none" stroke="#2e1065" stroke-opacity="0.35" stroke-width="1" />
              <!-- Sorot satin ekor -->
              <path d="M98 96 C 82 110, 68 132, 58 148 L 66 148 C 76 130, 90 112, 102 98 Z" fill="url(#satinShine)" opacity="0.5" />
            </g>

            <!-- Ekor kanan: lebih pendek, lebih tegak, ujung bertakik V dalam -->
            <g data-bow-tail-right>
              <path
                d="M106 88 C 118 106, 126 128, 132 150 L 144 150 L 140 130 L 152 150 L 168 150 C 158 128, 136 104, 96 94 Z"
                fill="url(#tailGrad)"
                stroke="#2e1065"
                stroke-opacity="0.35"
                stroke-width="1.1"
                stroke-linejoin="round"
              />
              <path d="M110 98 C 120 116, 128 134, 134 148" fill="none" stroke="#2e1065" stroke-opacity="0.35" stroke-width="1" />
              <path d="M104 96 C 114 112, 124 132, 132 148 L 140 148 C 132 130, 118 110, 100 98 Z" fill="url(#satinShine)" opacity="0.45" />
            </g>

            <!-- ===== KELOPAK KIRI ===== -->
            <g data-bow-loop-left>
              <!-- Bentuk utama kelopak -->
              <path
                d="M100 82 C 74 48, 34 38, 24 60 C 16 80, 44 104, 80 98 C 92 96, 99 90, 100 82 Z"
                fill="url(#loopLeftGrad)"
                stroke="#2e1065"
                stroke-opacity="0.3"
                stroke-width="1.2"
              />
              <!-- Bayangan dalam lipatan kelopak -->
              <path d="M100 82 C 78 62, 46 54, 34 66 C 52 70, 78 76, 96 88 Z" fill="url(#loopShadow)" />
              <!-- Lipatan kain inner (inner fold) -->
              <path
                d="M100 82 C 80 58, 48 52, 38 68 C 48 80, 74 88, 96 92 Z"
                fill="none"
                stroke="#3b0764"
                stroke-opacity="0.35"
                stroke-width="1.1"
              />
              <!-- Sorot satin atas kelopak -->
              <path d="M96 78 C 76 52, 44 46, 32 60 C 46 54, 74 60, 94 80 Z" fill="url(#satinShine)" opacity="0.75" />
              <!-- Ujung kilau -->
              <ellipse cx="34" cy="58" rx="10" ry="5" fill="#ffffff" opacity="0.18" transform="rotate(-24 34 58)" />
            </g>

            <!-- ===== KELOPAK KANAN ===== -->
            <g data-bow-loop-right>
              <path
                d="M100 82 C 126 48, 166 38, 176 60 C 184 80, 156 104, 120 98 C 108 96, 101 90, 100 82 Z"
                fill="url(#loopRightGrad)"
                stroke="#2e1065"
                stroke-opacity="0.3"
                stroke-width="1.2"
              />
              <path d="M100 82 C 122 62, 154 54, 166 66 C 148 70, 122 76, 104 88 Z" fill="url(#loopShadow)" />
              <path
                d="M100 82 C 120 58, 152 52, 162 68 C 152 80, 126 88, 104 92 Z"
                fill="none"
                stroke="#3b0764"
                stroke-opacity="0.35"
                stroke-width="1.1"
              />
              <path d="M104 78 C 124 52, 156 46, 168 60 C 154 54, 126 60, 106 80 Z" fill="url(#satinShine)" opacity="0.75" />
              <ellipse cx="166" cy="58" rx="10" ry="5" fill="#ffffff" opacity="0.18" transform="rotate(24 166 58)" />
            </g>

            <!-- ===== SIMPUL TENGAH ===== -->
            <g data-bow-knot>
              <!-- Badan simpul -->
              <path
                d="M87 68 C 87 62, 113 62, 113 68 L 113 92 C 113 98, 87 98, 87 92 Z"
                fill="url(#knotGrad)"
                stroke="#2e1065"
                stroke-opacity="0.45"
                stroke-width="1.2"
              />
              <!-- Pita silang melingkar -->
              <path d="M90 74 C 98 79, 102 79, 110 74" fill="none" stroke="#2e1065" stroke-opacity="0.45" stroke-width="2" />
              <path d="M90 84 C 98 89, 102 89, 110 84" fill="none" stroke="#2e1065" stroke-opacity="0.35" stroke-width="1.6" />
            </g>
          </g>
          </svg>
        </div>

        <!-- Percikan ungu saat pita dipotong -->
        <div class="pointer-events-none absolute left-1/2 top-5 -translate-x-1/2 -translate-y-1/2" aria-hidden="true">
          <span
            v-for="n in 14"
            :key="n"
            data-spark
            class="absolute left-0 top-0 block h-1.5 w-1.5 rounded-full bg-fuchsia-300 opacity-0 shadow-[0_0_8px_rgba(232,121,249,0.9)]"
          ></span>
        </div>
      </div>
    </button>

    <!-- Overlay fade ke hitam -->
    <div
      ref="overlayRef"
      class="pointer-events-none fixed inset-0 z-100 bg-black opacity-0"
      aria-hidden="true"
    ></div>
  </div>
</template>
