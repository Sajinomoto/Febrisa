// Section Musik: teks + tombol "See the lists" yang membuka modal playlist.
// Modal: cover + disc berputar (tengah), kontrol play/pause (bawah), daftar lagu (kanan).
<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue';

interface Track {
  title: string;
  artist: string;
  audio: string;
  cover: string;
}

const tracks: Track[] = [
  {
    title: 'Something About You',
    artist: 'Eyedress & Dent May',
    audio: '/music/songs/something-about-you.mp3',
    cover: '/music/covers/eyedress.jpeg',
  },
  {
    title: 'Valentine',
    artist: 'Laufey',
    audio: '/music/songs/valentine.mp3',
    cover: '/music/covers/laufey.png',
  },
  {
    title: 'I Wanna Be Yours',
    artist: 'Arctic Monkeys',
    audio: '/music/songs/i-wanna-be-yours.mp3',
    cover: '/music/covers/arctic-monkeys.jpeg',
  },
  {
    title: 'Arabella',
    artist: 'Arctic Monkeys',
    audio: '/music/songs/arabella.mp3',
    cover: '/music/covers/arctic-monkeys.jpeg',
  },
  {
    title: 'Say Yes To Heaven',
    artist: 'Lana Del Rey',
    audio: '/music/songs/say-yes-to-heaven.mp3',
    cover: '/music/covers/lana-del-rey.jpeg',
  },
];

const open = ref(false);
const current = ref(0);
const playing = ref(false);
const progress = ref(0); // 0..1
const duration = ref(0);
const currentTime = ref(0);
const audioRef = ref<HTMLAudioElement | null>(null);
// Teleport hanya dirender di klien (hindari hydration mismatch saat SSR).
const mounted = ref(false);

const track = computed(() => tracks[current.value]);

// Bintang latar disc: posisi & timing acak, bergerak perlahan ke kanan.
interface StarItem {
  left: number;
  top: number;
  size: number;
  dur: number;
  delay: number;
  drift: number;
}
const stars: StarItem[] = Array.from({ length: 70 }, () => ({
  left: Math.random() * 100,
  top: Math.random() * 100,
  size: Math.random() < 0.7 ? 2 : 3,
  dur: 2.2 + Math.random() * 2.6,
  delay: -Math.random() * 5,
  drift: 8 + Math.random() * 18,
}));

function fmt(s: number) {
  if (!isFinite(s)) return '0:00';
  const m = Math.floor(s / 60);
  const sec = Math.floor(s % 60);
  return m + ':' + String(sec).padStart(2, '0');
}

function openModal() {
  open.value = true;
  document.body.style.overflow = 'hidden';
  // Mulai putar lagu pertama saat modal dibuka (dipicu klik user).
  requestAnimationFrame(() => {
    const a = audioRef.value;
    if (!a) return;
    if (a.src !== new URL(track.value.audio, location.origin).href) {
      a.src = track.value.audio;
      a.load();
    }
    play();
  });
}
function closeModal() {
  open.value = false;
  document.body.style.overflow = '';
  // Musik tetap berlanjut -> mini player tampil selama belum di-pause.
}

// Mini player tampil saat modal ditutup & lagu sedang diputar.
const miniVisible = computed(() => !open.value && playing.value);

let fadeRaf = 0;
const FADE_MS = 3000;

function fadeIn(a: HTMLAudioElement) {
  if (fadeRaf) cancelAnimationFrame(fadeRaf);
  const start = performance.now();
  a.volume = 0;
  const step = (now: number) => {
    const t = Math.min(1, (now - start) / FADE_MS);
    a.volume = t; // 0 -> 1
    if (t < 1) fadeRaf = requestAnimationFrame(step);
    else fadeRaf = 0;
  };
  fadeRaf = requestAnimationFrame(step);
}

function play() {
  const a = audioRef.value;
  if (!a) return;
  // Pastikan src sesuai track.
  if (a.getAttribute('src') !== track.value.audio) {
    a.src = track.value.audio;
  }
  // Mulai fade dari volume 0 SEBELUM play agar tidak ada lonjakan.
  fadeIn(a);
  a.play()
    .then(() => {
      playing.value = true;
    })
    .catch(() => (playing.value = false));
}
function pause() {
  if (fadeRaf) {
    cancelAnimationFrame(fadeRaf);
    fadeRaf = 0;
  }
  audioRef.value?.pause();
  playing.value = false;
}
function togglePlay() {
  if (playing.value) pause();
  else play();
}

function selectTrack(i: number) {
  current.value = i;
  progress.value = 0;
  const a = audioRef.value;
  if (!a) return;
  a.src = tracks[i].audio;
  a.load();
  play();
}

function onTime() {
  const a = audioRef.value;
  if (!a) return;
  currentTime.value = a.currentTime;
  duration.value = a.duration || 0;
  progress.value = a.duration ? a.currentTime / a.duration : 0;
}
function seek(e: Event) {
  const a = audioRef.value;
  if (!a || !a.duration) return;
  const v = parseFloat((e.target as HTMLInputElement).value);
  a.currentTime = v * a.duration;
}
function onEnded() {
  // Lanjut ke lagu berikutnya.
  selectTrack((current.value + 1) % tracks.length);
}
function setPlayingState() {
  playing.value = !audioRef.value?.paused;
}

function onKey(e: KeyboardEvent) {
  if (e.key === 'Escape' && open.value) closeModal();
}
onMounted(() => {
  mounted.value = true;
  window.addEventListener('keydown', onKey);
});
onUnmounted(() => {
  window.removeEventListener('keydown', onKey);
  document.body.style.overflow = '';
  if (fadeRaf) cancelAnimationFrame(fadeRaf);
});
</script>

<template>
  <div class="ms-wrap">
    <div class="ms-hero">
      <img class="ms-vinyl" src="/vinyl.png" alt="" aria-hidden="true" />
      <p class="ms-lead">Playlist That Reminds Me Of You:</p>
      <p class="ms-sub">[ I recommend you to hear this playlist for better experience. ]</p>
      <button type="button" class="ms-btn" @click="openModal">
        <svg class="ms-btn-icon" viewBox="0 0 24 24" width="20" height="20" aria-hidden="true">
          <path
            d="M9 18V5l12-2v13"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
          <circle cx="6" cy="18" r="3" fill="currentColor" />
          <circle cx="18" cy="16" r="3" fill="currentColor" />
        </svg>
        <span>See the list</span>
      </button>
    </div>

    <audio
      ref="audioRef"
      :src="track.audio"
      preload="metadata"
      @timeupdate="onTime"
      @ended="onEnded"
      @play="setPlayingState"
      @pause="setPlayingState"
    ></audio>

    <Teleport v-if="mounted" to="body">
      <div>
      <div
        v-if="open"
        class="ms-overlay"
        role="dialog"
        aria-modal="true"
        aria-label="Daftar musik"
        @click.self="closeModal"
      >
        <div class="ms-modal">
          <button type="button" class="ms-close" aria-label="Tutup" @click="closeModal">✕</button>

          <!-- KIRI/TENGAH: cover + disc -->
          <div class="ms-stage">
            <div class="ms-disc-wrap">
              <div class="ms-stars" aria-hidden="true">
                <span
                  v-for="(st, si) in stars"
                  :key="si"
                  class="ms-star"
                  :style="{
                    left: st.left + '%',
                    top: st.top + '%',
                    width: st.size + 'px',
                    height: st.size + 'px',
                    '--tdur': st.dur + 's',
                    '--tdelay': st.delay + 's',
                    '--drift': st.drift + 'px',
                  }"
                ></span>
              </div>
              <div class="ms-disc" :class="{ spinning: playing }">
                <img class="ms-disc-art" :src="track.cover" :alt="track.title" />
                <span class="ms-disc-hole"></span>
              </div>
            </div>

            <div class="ms-now">
              <div class="ms-now-title">{{ track.title }}</div>
              <div class="ms-now-artist">{{ track.artist }}</div>
            </div>

            <!-- Kontrol play/pause + progress -->
            <div class="ms-controls">
              <button
                type="button"
                class="ms-play"
                :aria-label="playing ? 'Pause' : 'Play'"
                @click="togglePlay"
              >
                <svg v-if="!playing" viewBox="0 0 24 24" width="24" height="24" aria-hidden="true">
                  <path d="M8 5v14l11-7z" fill="currentColor" />
                </svg>
                <svg v-else viewBox="0 0 24 24" width="24" height="24" aria-hidden="true">
                  <path d="M6 5h4v14H6zM14 5h4v14h-4z" fill="currentColor" />
                </svg>
              </button>
              <div class="ms-progress">
                <span class="ms-time">{{ fmt(currentTime) }}</span>
                <input
                  class="ms-seek"
                  type="range"
                  min="0"
                  max="1"
                  step="0.001"
                  :value="progress"
                  @input="seek"
                />
                <span class="ms-time">{{ fmt(duration) }}</span>
              </div>
            </div>
          </div>

          <!-- KANAN: daftar lagu -->
          <ul class="ms-list">
            <li v-for="(t, i) in tracks" :key="i">
              <button
                type="button"
                class="ms-item"
                :class="{ active: i === current }"
                @click="selectTrack(i)"
              >
                <img class="ms-item-cover" :src="t.cover" :alt="t.title" />
                <span class="ms-item-meta">
                  <span class="ms-item-title">{{ t.title }}</span>
                  <span class="ms-item-artist">{{ t.artist }}</span>
                </span>
                <span v-if="i === current && playing" class="ms-eq" aria-hidden="true">
                  <i></i><i></i><i></i>
                </span>
              </button>
            </li>
          </ul>
        </div>
      </div>

      <!-- Mini player: tampil saat modal ditutup & lagu masih diputar -->
      <transition name="ms-mini">
        <div v-if="miniVisible" class="ms-mini" role="region" aria-label="Sedang diputar">
          <img class="ms-mini-cover" :src="track.cover" :alt="track.title" />
          <div class="ms-mini-meta">
            <span class="ms-mini-title">{{ track.title }}</span>
            <span class="ms-mini-artist">{{ track.artist }}</span>
          </div>
          <button
            type="button"
            class="ms-mini-btn"
            :aria-label="playing ? 'Pause' : 'Play'"
            @click="togglePlay"
          >
            <svg v-if="!playing" viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
              <path d="M8 5v14l11-7z" fill="currentColor" />
            </svg>
            <svg v-else viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
              <path d="M6 5h4v14H6zM14 5h4v14h-4z" fill="currentColor" />
            </svg>
          </button>
        </div>
      </transition>
      </div>
    </Teleport>
  </div>
</template>

<style scoped>
@font-face {
  font-family: 'Romance Delighter';
  src: url('/fonts/Romance Delighter.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
  font-display: swap;
}

.ms-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  font-family: system-ui, sans-serif;
  text-align: center;
}

/* Pembungkus teks + piringan hitam di belakangnya. */
.ms-hero {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  isolation: isolate;
  padding: 3rem 1rem;
}
/* Gambar vinyl asli (latar transparan) di belakang teks. */
.ms-vinyl {
  position: absolute;
  z-index: -1;
  top: -28%;
  width: min(64vw, 640px);
  height: auto;
  opacity: 0.62;
  filter: drop-shadow(0 30px 60px rgba(0, 0, 0, 0.5));
  animation: ms-spin 40s linear infinite;
  pointer-events: none;
  user-select: none;
}
.ms-lead {
  margin: 0;
  font-family: 'Romance Delighter', cursive, sans-serif;
  font-size: clamp(2.6rem, 8vw, 6rem);
  font-weight: normal;
  line-height: 1.08;
  letter-spacing: 0.01em;
  color: #f8f8ff;
  text-shadow: 0 6px 30px rgba(0, 0, 0, 0.4);
  max-width: 92vw;
  white-space: nowrap;
}
/* Subteks kecil di bawah judul. */
.ms-sub {
  margin: -1rem 0 0;
  font-family: system-ui, sans-serif;
  font-size: clamp(0.7rem, 1.4vw, 0.95rem);
  font-style: italic;
  letter-spacing: 0.02em;
  color: rgba(248, 248, 255, 0.82);
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.35);
}
.ms-lead::after {
  content: "";
  display: block;
  width: 3.5rem;
  height: 3px;
  margin: 1rem auto 0;
  border-radius: 2px;
  background: linear-gradient(90deg, rgba(248, 248, 255, 0) 0%, #e8ddf5 50%, rgba(248, 248, 255, 0) 100%);
}

/* Tombol: pill premium dengan gradien + ikon musik. */
.ms-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.95rem 2.2rem;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.35);
  background: linear-gradient(135deg, #b98be6 0%, #9966cc 55%, #7e4fae 100%);
  color: #fff;
  font: inherit;
  font-size: 1.02rem;
  font-weight: 700;
  letter-spacing: 0.03em;
  cursor: pointer;
  box-shadow:
    0 12px 30px rgba(90, 45, 140, 0.55),
    inset 0 1px 0 rgba(255, 255, 255, 0.4);
  transition:
    transform 0.15s ease,
    box-shadow 0.25s ease,
    filter 0.25s ease;
}
.ms-btn-icon {
  flex: none;
}
.ms-btn:hover {
  transform: translateY(-2px) scale(1.02);
  filter: brightness(1.06);
  box-shadow:
    0 18px 40px rgba(110, 60, 170, 0.6),
    inset 0 1px 0 rgba(255, 255, 255, 0.5);
}
.ms-btn:active {
  transform: translateY(0) scale(0.98);
}
.ms-btn:focus-visible {
  outline: 2px solid #e8ddf5;
  outline-offset: 3px;
}

/* Overlay + modal */
.ms-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.25rem;
  background: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(6px);
  animation: ms-fade 0.25s ease;
}
.ms-modal {
  position: relative;
  width: min(1240px, 97vw);
  max-height: 90vh;
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 1.6rem;
  padding: 1.8rem;
  border-radius: 24px;
  background: #05050a;
  box-shadow: 0 40px 90px rgba(0, 0, 0, 0.75);
  overflow: hidden;
  border: 1px solid rgba(248, 248, 255, 0.08);
  animation: ms-pop 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}
.ms-close {
  position: absolute;
  top: 0.7rem;
  right: 0.9rem;
  width: 2.2rem;
  height: 2.2rem;
  border: 0;
  border-radius: 50%;
  background: rgba(248, 248, 255, 0.1);
  color: #f8f8ff;
  font-size: 1rem;
  cursor: pointer;
}
.ms-close:hover {
  background: rgba(248, 248, 255, 0.22);
}

/* Stage: disc + kontrol */
.ms-stage {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1.2rem;
  min-width: 0;
}
/* Pembungkus disc + bintang kelap-kelip. */
.ms-disc-wrap {
  position: relative;
  display: grid;
  place-items: center;
  width: min(320px, 44vw);
  aspect-ratio: 1;
  overflow: visible;
}
.ms-stars {
  position: absolute;
  inset: -40%;
  pointer-events: none;
  z-index: 0;
}
.ms-star {
  position: absolute;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 0 6px rgba(255, 255, 255, 0.9);
  animation: ms-star-drift var(--tdur, 3s) ease-in-out var(--tdelay, 0s) infinite;
}
.ms-disc {
  position: relative;
  z-index: 1;
  width: 100%;
  aspect-ratio: 1;
  border-radius: 50%;
  background:
    repeating-radial-gradient(circle at 50% 50%, #050507 0 2px, #0c0b11 2px 4px);
  box-shadow:
    0 18px 40px rgba(0, 0, 0, 0.55),
    inset 0 0 30px rgba(0, 0, 0, 0.6);
  display: grid;
  place-items: center;
  animation: ms-spin 6s linear infinite;
  animation-play-state: paused;
}
.ms-disc.spinning {
  animation-play-state: running;
}
.ms-disc-art {
  width: 58%;
  height: 58%;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 0 0 0 6px #0d0a13;
}
.ms-disc-hole {
  position: absolute;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #0d0a13;
  box-shadow: 0 0 0 4px #1b1425;
}
.ms-now {
  text-align: center;
}
.ms-now-title {
  font-size: 1.15rem;
  font-weight: 700;
  color: #f8f8ff;
}
.ms-now-artist {
  font-size: 0.88rem;
  opacity: 0.7;
  color: #e8ddf5;
}

/* Kontrol */
.ms-controls {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 0.9rem;
}
.ms-play {
  flex: none;
  width: 3rem;
  height: 3rem;
  border-radius: 50%;
  border: 0;
  background: #9966cc;
  color: #fff;
  display: grid;
  place-items: center;
  cursor: pointer;
  box-shadow: 0 8px 22px rgba(153, 102, 204, 0.5);
  transition: transform 0.12s ease;
}
.ms-play:hover {
  transform: scale(1.06);
}
.ms-play:active {
  transform: scale(0.96);
}
.ms-progress {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  min-width: 0;
}
.ms-time {
  font-size: 0.72rem;
  opacity: 0.7;
  color: #e8ddf5;
  font-variant-numeric: tabular-nums;
}
.ms-seek {
  flex: 1;
  min-width: 0;
  accent-color: #c9a7ee;
  cursor: pointer;
}

/* Daftar lagu */
.ms-list {
  list-style: none;
  margin: 0;
  padding: 0.6rem;
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  overflow-y: auto;
  max-height: 100%;
  border-radius: 16px;
  background: #07060c;
  border: 1px solid rgba(248, 248, 255, 0.06);
}
.ms-item {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 0.8rem;
  padding: 0.55rem;
  border-radius: 12px;
  border: 0;
  background: transparent;
  color: #f8f8ff;
  font: inherit;
  text-align: left;
  cursor: pointer;
  transition: background 0.18s ease;
}
.ms-item:hover {
  background: rgba(248, 248, 255, 0.06);
}
.ms-item.active {
  background: rgba(153, 102, 204, 0.22);
}
.ms-item-cover {
  width: 44px;
  height: 44px;
  border-radius: 8px;
  object-fit: cover;
  flex: none;
}
.ms-item-meta {
  display: flex;
  flex-direction: column;
  min-width: 0;
  flex: 1;
}
.ms-item-title {
  font-size: 0.92rem;
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.ms-item-artist {
  font-size: 0.76rem;
  opacity: 0.65;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Equalizer kecil untuk lagu aktif */
.ms-eq {
  display: inline-flex;
  align-items: flex-end;
  gap: 2px;
  height: 14px;
}
.ms-eq i {
  width: 3px;
  background: #c9a7ee;
  border-radius: 2px;
  animation: ms-eq 0.7s ease-in-out infinite alternate;
}
.ms-eq i:nth-child(1) {
  height: 40%;
  animation-delay: 0s;
}
.ms-eq i:nth-child(2) {
  height: 100%;
  animation-delay: 0.2s;
}
.ms-eq i:nth-child(3) {
  height: 65%;
  animation-delay: 0.4s;
}

@keyframes ms-spin {
  to {
    transform: rotate(360deg);
  }
}
@keyframes ms-fade {
  from {
    opacity: 0;
  }
}
@keyframes ms-pop {
  from {
    opacity: 0;
    transform: scale(0.94) translateY(10px);
  }
}
@keyframes ms-eq {
  from {
    transform: scaleY(0.4);
  }
  to {
    transform: scaleY(1);
  }
}
/* Bintang bergerak perlahan ke kanan sambil berkedip. */
@keyframes ms-star-drift {
  0% {
    opacity: 0.2;
    transform: translateX(0) scale(0.7);
  }
  50% {
    opacity: 1;
    transform: translateX(calc(var(--drift, 12px) * 0.5)) scale(1.2);
  }
  100% {
    opacity: 0.2;
    transform: translateX(var(--drift, 12px)) scale(0.7);
  }
}

/* ===== Mini player (di atas viewport) ===== */
.ms-mini {
  position: fixed;
  top: 1rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10000;
  display: flex;
  align-items: center;
  gap: 0.65rem;
  padding: 0.5rem 0.7rem 0.5rem 0.5rem;
  border-radius: 999px;
  background: rgba(5, 5, 10, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: 0 14px 40px rgba(0, 0, 0, 0.55);
  backdrop-filter: blur(10px);
  max-width: min(92vw, 360px);
}
.ms-mini-cover {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
  flex: none;
  box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.08);
}
.ms-mini-meta {
  display: flex;
  flex-direction: column;
  min-width: 0;
  color: #f8f8ff;
}
.ms-mini-title {
  font-size: 0.84rem;
  font-weight: 600;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.ms-mini-artist {
  font-size: 0.7rem;
  opacity: 0.6;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.ms-mini-btn {
  flex: none;
  width: 2.2rem;
  height: 2.2rem;
  border-radius: 50%;
  border: 0;
  background: rgba(255, 255, 255, 0.12);
  color: #fff;
  display: grid;
  place-items: center;
  cursor: pointer;
  transition: background 0.18s ease;
}
.ms-mini-btn:hover {
  background: rgba(255, 255, 255, 0.22);
}
.ms-mini-enter-active,
.ms-mini-leave-active {
  transition:
    opacity 0.28s ease,
    transform 0.28s cubic-bezier(0.16, 1, 0.3, 1);
}
.ms-mini-enter-from,
.ms-mini-leave-to {
  opacity: 0;
  transform: translateX(-50%) translateY(-14px);
}

/* Responsif: daftar pindah ke bawah */
@media (max-width: 760px) {
  .ms-lead {
    white-space: normal;
    max-width: 94vw;
  }
  .ms-modal {
    grid-template-columns: 1fr;
    grid-template-rows: auto auto;
    overflow-x: hidden;
    overflow-y: auto;
  }
  .ms-list {
    border-left: 0;
    border-top: 1px solid rgba(248, 248, 255, 0.06);
    max-height: 40vh;
  }
  .ms-disc-wrap {
    width: min(240px, 60vw);
  }
}

@media (prefers-reduced-motion: reduce) {
  .ms-disc,
  .ms-eq i,
  .ms-star {
    animation: none;
  }
}
</style>
