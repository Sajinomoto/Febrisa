<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue';
import gsap from 'gsap';
import PurpleRibbon from '@/components/PurpleRibbon.vue';

// Target: 5 Desember pukul 00:00:00.
// Seluruh hari 5 Desember dianggap "selesai"; rollover tahun depan baru
// dilakukan setelah tanggal tersebut berakhir.
function getTargetDate(): Date {
  const now = new Date();
  const year = now.getFullYear();
  const todayTarget = new Date(year, 11, 5, 0, 0, 0); // Bulan 11 = Desember
  const endOfReachedDay = new Date(year, 11, 6, 0, 0, 0); // awal 6 Desember

  // Masih dalam hari target (sepanjang 5 Desember) → kembalikan target tahun ini
  // agar countdown bernilai nol dan mode selesai aktif.
  if (now.getTime() >= todayTarget.getTime() && now.getTime() < endOfReachedDay.getTime()) {
    return todayTarget;
  }

  // Setelah hari target berakhir → siapkan target tahun depan.
  if (now.getTime() >= endOfReachedDay.getTime()) {
    return new Date(year + 1, 11, 5, 0, 0, 0);
  }

  return todayTarget;
}

const days = ref(0);
const hours = ref(0);
const minutes = ref(0);
const seconds = ref(0);
const isReached = ref(false);
let timerId: number | null = null;

// Debug/testing: paksa mode selesai lewat URL, mis. `/?finished=1`.
// Catatan: hanya untuk pengujian, aman dibiarkan karena tidak mengubah
// perilaku normal. Bisa dihapus sebelum deploy akhir bila diinginkan.
let forceFinished = false;

function updateCountdown() {
  if (forceFinished) {
    days.value = 0;
    hours.value = 0;
    minutes.value = 0;
    seconds.value = 0;
    isReached.value = true;
    return;
  }

  const target = getTargetDate();
  const now = new Date();
  const diff = target.getTime() - now.getTime();

  if (diff <= 0) {
    days.value = 0;
    hours.value = 0;
    minutes.value = 0;
    seconds.value = 0;
    isReached.value = true;
    return;
  }

  isReached.value = false;

  const totalSeconds = Math.floor(diff / 1000);
  const totalMinutes = Math.floor(totalSeconds / 60);
  const totalHours = Math.floor(totalMinutes / 60);

  days.value = Math.floor(totalHours / 24);
  hours.value = totalHours % 24;
  minutes.value = totalMinutes % 60;
  seconds.value = totalSeconds % 60;
}

// Particle burst saat countdown diklik
interface BurstParticle {
  id: number;
  x: number;
  y: number;
  size: number;
  color: string;
  rotation: number;
  scale: number;
}

const countdownWrapperRef = ref<HTMLElement | null>(null);
const burstParticles = ref<BurstParticle[]>([]);
let burstCounter = 0;

const burstColors = [
  '#f472b6', // pink-400
  '#ec4899', // pink-500
  '#db2777', // pink-600
  '#f9a8d4', // pink-300
  '#fb7185', // rose-400
  '#fda4af', // rose-300
  '#e879f9', // fuchsia-400
];

function handleClick(event: MouseEvent) {
  if (!countdownWrapperRef.value) return;

  // 1. Animasi mengecil lalu membesar kembali (bounce / pulse effect)
  gsap.killTweensOf(countdownWrapperRef.value);
  gsap.timeline()
    .to(countdownWrapperRef.value, {
      scale: 0.82,
      duration: 0.12,
      ease: 'power2.in',
    })
    .to(countdownWrapperRef.value, {
      scale: 1.08,
      duration: 0.22,
      ease: 'back.out(2.5)',
    })
    .to(countdownWrapperRef.value, {
      scale: 1,
      duration: 0.2,
      ease: 'power2.out',
    });

  // 2. Spawn ledakan partikel love di sekitar posisi klik / wrapper
  const rect = countdownWrapperRef.value.getBoundingClientRect();
  const centerX = event.clientX - rect.left;
  const centerY = event.clientY - rect.top;

  const count = 16;
  const newParticles: BurstParticle[] = [];

  for (let i = 0; i < count; i++) {
    const id = ++burstCounter;
    const p: BurstParticle = {
      id,
      x: centerX,
      y: centerY,
      size: 16 + Math.random() * 16,
      color: burstColors[Math.floor(Math.random() * burstColors.length)],
      rotation: (Math.random() - 0.5) * 60,
      scale: 0.2,
    };
    newParticles.push(p);
  }

  burstParticles.value.push(...newParticles);

  requestAnimationFrame(() => {
    newParticles.forEach((p) => {
      const el = document.getElementById(`burst-love-${p.id}`);
      if (!el) return;

      const angle = Math.random() * Math.PI * 2;
      const distance = 80 + Math.random() * 140;
      const targetX = p.x + Math.cos(angle) * distance;
      const targetY = p.y + Math.sin(angle) * distance - 20;

      gsap.to(el, {
        left: targetX,
        top: targetY,
        scale: 1.2,
        rotation: (Math.random() - 0.5) * 180,
        opacity: 1,
        duration: 0.35,
        ease: 'power2.out',
        onComplete: () => {
          gsap.to(el, {
            top: targetY + 30,
            scale: 0,
            opacity: 0,
            duration: 0.55,
            ease: 'power2.in',
            onComplete: () => {
              burstParticles.value = burstParticles.value.filter((item) => item.id !== p.id);
            },
          });
        },
      });
    });
  });
}

onMounted(() => {
  const params = new URLSearchParams(window.location.search);
  // Aktif bila parameter ada, kecuali eksplisit `finished=0` atau `finished=false`.
  // Jadi `?finished=1`, `?finished=true`, maupun `?finished=` (kosong) semuanya aktif.
  if (params.has('finished')) {
    const value = (params.get('finished') ?? '').toLowerCase();
    forceFinished = value !== '0' && value !== 'false';
  }

  updateCountdown();
  timerId = window.setInterval(updateCountdown, 1000);
});

onBeforeUnmount(() => {
  if (timerId !== null) clearInterval(timerId);
});
</script>

<template>
  <div class="relative z-10 flex min-h-screen flex-col items-center justify-center px-4 select-none">
    <!-- Clickable Interactive Countdown Container -->
    <div
      ref="countdownWrapperRef"
      @click="handleClick"
      class="relative text-center cursor-pointer transition-transform group py-4 px-6 rounded-3xl"
    >
      <!-- Partikel Love Burst Overlay -->
      <div class="pointer-events-none absolute inset-0 overflow-visible">
        <div
          v-for="p in burstParticles"
          :id="`burst-love-${p.id}`"
          :key="p.id"
          class="absolute -translate-x-1/2 -translate-y-1/2 opacity-0 pointer-events-none"
          :style="{
            left: `${p.x}px`,
            top: `${p.y}px`,
            width: `${p.size}px`,
            height: `${p.size}px`,
          }"
        >
          <svg
            viewBox="0 0 24 24"
            class="w-full h-full drop-shadow-sm"
            :style="{ fill: p.color }"
          >
            <path
              d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"
            />
          </svg>
        </div>
      </div>

      <p
        class="font-romance text-3xl sm:text-4xl md:text-5xl tracking-wide text-pink-400 drop-shadow-sm mb-2 transition-colors duration-200 group-hover:text-pink-500"
      >
        For my lovely girl, Febri Santi Wulandari
      </p>

      <!-- Teks Countdown -->
      <h1
        class="font-romance text-3xl sm:text-5xl md:text-7xl tracking-wider text-pink-400 drop-shadow-sm transition-colors duration-200 group-hover:text-pink-500 active:scale-95"
      >
        {{ days }}-Hari, {{ hours }}-jam, {{ minutes }}-menit, {{ seconds }}-detik
      </h1>

      <!-- Kalimat Pesan (Ukuran text-lg) -->
      <p
        class="font-onigiri mt-10 sm:mt-14 text-lg font-semibold text-pink-400 tracking-wide drop-shadow-xs transition-colors duration-200 group-hover:text-pink-500"
      >
        {{ isReached ? 'Silahkan dibuka!' : 'Mohon ditunggu yaa sayangkuuuu :D' }}
      </p>
    </div>

    <!-- Pita ungu pembuka, hanya muncul saat countdown habis -->
    <div v-if="isReached" class="mt-8 w-screen max-w-none px-0">
      <PurpleRibbon href="/isi" />
    </div>
  </div>
</template>
