<script setup lang="ts">
// Section Surat: amplop dengan animasi buka/tutup. Klik amplop -> modal surat.
// Tombol X menutup modal (fade) lalu amplop menutup.
import { onMounted, onUnmounted, ref } from 'vue';

const open = ref(false); // modal terbuka
const opening = ref(false); // animasi amplop sedang membuka
const closing = ref(false); // animasi amplop sedang menutup
const mounted = ref(false);

let closeTimer = 0;

function openLetter() {
  if (open.value || closing.value) return;
  opening.value = true;
  window.clearTimeout(closeTimer);
  // Setelah flap terangkat, tampilkan modal.
  closeTimer = window.setTimeout(() => {
    open.value = true;
    opening.value = false;
  }, 650);
}

function closeLetter() {
  // Modal hilang (fade-out via transition), lalu amplop menutup.
  open.value = false;
  closing.value = true;
  window.clearTimeout(closeTimer);
  closeTimer = window.setTimeout(() => {
    closing.value = false;
  }, 700);
}

function onKey(e: KeyboardEvent) {
  if (e.key === 'Escape' && open.value) closeLetter();
}

onMounted(() => {
  mounted.value = true;
  window.addEventListener('keydown', onKey);
});
onUnmounted(() => {
  window.removeEventListener('keydown', onKey);
  window.clearTimeout(closeTimer);
});
</script>

<template>
  <div class="ls-wrap">
    <p class="ls-title">A letter for you</p>

    <button
      type="button"
      class="mail"
      :class="{ opening, closing, open }"
      :aria-label="open ? 'Tutup surat' : 'Buka surat'"
      @click="openLetter"
    >
      <span class="mail-body"></span>
      <!-- Surat yang menyembul dari dalam amplop -->
      <span class="mail-paper">
        <span class="mail-paper-line"></span>
        <span class="mail-paper-line short"></span>
      </span>
      <!-- Lipatan atas (flap) -->
      <span class="mail-flap"></span>
      <span class="mail-shadow"></span>
    </button>

    <p class="ls-hint">Tap the letter to open</p>

    <Teleport v-if="mounted" to="body">
      <transition name="letter-modal">
        <div
          v-if="open"
          class="lm-overlay"
          role="dialog"
          aria-modal="true"
          aria-label="Isi surat"
          @click.self="closeLetter"
        >
          <div class="lm-panel">
            <button type="button" class="lm-close" aria-label="Tutup" @click="closeLetter">
              ✕
            </button>
            <div class="lm-inner">
              <p class="lm-body">
                I don't know where it started, but somehow I suddenly fell for you, maybe
                after we went to that beach together. Your beauty is truly captivating. You
                are as beautiful as a goddess. I love your black hair, I love your smile, I
                love your scent, and even more, I love your kindness: the way you always
                encourage me, the way you always reply to my messages so quickly, and the way
                you treat me.
              </p>
              <p class="lm-body">
                I know I'm not a perfect man, and I don't have anything to my name yet. I'm
                sorry if I hurt you sometimes. I'm sorry for my mistakes in the past, for not
                giving you enough attention, for lacking initiative, and for not introducing
                you to my family. I promise I will change and make things right. I will prove
                that these feelings are not a lie, that I truly like you from the bottom of my
                heart, and that I'm not like many other men out there. I will do everything I
                can for you. I will keep fighting until we are truly together, officially in
                the eyes of the world.
              </p>
              <p class="lm-body">
                I truly like you. I'm sorry if sometimes it seems like I don't like you. It's
                not like that. Sometimes I can't show my feelings on my face, and my smile
                isn't that good. I want to ask for your help, for the sake of our relationship.
                I want us to understand each other better. If anything ever disappoints you or
                makes you uncomfortable, please tell me directly. I'd rather know than have you
                keep it to yourself. I will also try to listen to you more, and I hope we can
                be open with each other, not only in happy times but also when there are
                problems.
              </p>
              <p class="lm-body">
                I also want to ask for one thing. If we ever face a problem someday, please
                don't immediately think about giving up. Give us a chance to work it out
                together. I would rather fight and learn with you than end everything. I want
                us to keep holding on to each other until the end.
              </p>
              <p class="lm-sign">I love you, Febrisa.</p>
            </div>
          </div>
        </div>
      </transition>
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

.ls-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.2rem;
  font-family: system-ui, sans-serif;
  text-align: center;
}
.ls-title {
  margin: 0;
  font-family: 'Romance Delighter', cursive, serif;
  font-size: clamp(2rem, 6vw, 4rem);
  color: #f8f8ff;
  text-shadow: 0 4px 24px rgba(40, 15, 70, 0.5);
  line-height: 1.1;
}
.ls-hint {
  margin: 0;
  font-size: 0.8rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: rgba(248, 248, 255, 0.7);
}

/* ===== Amplop ===== */
.mail {
  --w: 360px;
  --h: 236px;
  position: relative;
  width: var(--w);
  height: var(--h);
  border: 0;
  padding: 0;
  background: transparent;
  cursor: pointer;
  perspective: 900px;
  outline: none;
}
.mail:focus-visible {
  border-radius: 10px;
  box-shadow: 0 0 0 3px rgba(248, 248, 255, 0.5);
}
.mail:hover .mail-body {
  transform: translateY(-3px);
}

/* Badan amplop */
.mail-body {
  position: absolute;
  inset: 0;
  border-radius: 10px;
  background: linear-gradient(180deg, #ffffff 0%, #f2eefb 100%);
  box-shadow:
    inset 0 0 0 1px rgba(153, 102, 204, 0.18),
    0 20px 46px rgba(40, 15, 70, 0.4);
  transition: transform 0.25s ease;
  z-index: 2;
}
/* Garis lipatan kiri-kanan (segitiga) untuk kesan amplop */
.mail-body::before,
.mail-body::after {
  content: '';
  position: absolute;
  bottom: 0;
  width: 0;
  height: 0;
  border-style: solid;
}
.mail-body::before {
  left: 0;
  border-width: 0 0 calc(var(--h) * 0.62) calc(var(--w) * 0.5);
  border-color: transparent transparent rgba(153, 102, 204, 0.08) transparent;
}
.mail-body::after {
  right: 0;
  border-width: calc(var(--h) * 0.62) 0 0 calc(var(--w) * 0.5);
  border-color: transparent transparent transparent rgba(153, 102, 204, 0.12);
}

/* Kertas surat yang menyembul */
.mail-paper {
  position: absolute;
  left: 8%;
  right: 8%;
  bottom: 10%;
  height: 78%;
  border-radius: 6px;
  background: #fff;
  box-shadow: 0 -6px 16px rgba(90, 45, 140, 0.18);
  z-index: 1;
  transform: translateY(0) scale(0.98);
  transform-origin: bottom center;
  transition: transform 0.5s cubic-bezier(0.16, 1, 0.3, 1);
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 16px 14px;
  opacity: 0;
}
.mail-paper-line {
  height: 6px;
  border-radius: 3px;
  background: rgba(153, 102, 204, 0.28);
}
.mail-paper-line.short {
  width: 60%;
}
.mail.opening .mail-paper,
.mail.open .mail-paper {
  transform: translateY(-40%) scale(1);
  opacity: 1;
  z-index: 3;
}

/* Flap atas */
.mail-flap {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 52%;
  z-index: 4;
  background: linear-gradient(180deg, #ffffff 0%, #ece4fa 100%);
  clip-path: polygon(0 0, 100% 0, 50% 100%);
  transform-origin: top center;
  transform: rotateX(0deg);
  transition: transform 0.55s cubic-bezier(0.16, 1, 0.3, 1);
  border-radius: 10px 10px 0 0;
  backface-visibility: hidden;
  filter: drop-shadow(0 2px 3px rgba(90, 45, 140, 0.25));
}
.mail.opening .mail-flap,
.mail.open .mail-flap {
  transform: rotateX(180deg);
  z-index: 0;
}
/* Saat menutup, flap kembali (animasi terlihat) */
.mail.closing .mail-flap {
  transform: rotateX(0deg);
}

.mail-shadow {
  position: absolute;
  left: 10%;
  right: 10%;
  bottom: -14px;
  height: 18px;
  border-radius: 50%;
  background: rgba(25, 10, 45, 0.45);
  filter: blur(8px);
  z-index: 0;
}

/* ===== Modal surat ===== */
.lm-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.25rem;
  background: rgba(10, 4, 20, 0.7);
  backdrop-filter: blur(6px);
}
.lm-panel {
  position: relative;
  width: min(880px, 94vw);
  max-height: 90vh;
  border-radius: 20px;
  background: #faf6ff;
  box-shadow: 0 40px 90px rgba(0, 0, 0, 0.6);
  color: #3a2456;
  /* Bunga ornamen bisa keluar tepi → tidak memotong. */
  overflow: visible;
}
/* Kelopak kertas di dalam panel (sudut bulat & potong isi). */
.lm-inner {
  position: relative;
  z-index: 1;
  padding: 3rem 3rem 2.6rem;
  overflow-y: auto;
  max-height: 90vh;
  border-radius: 20px;
  font-family: 'Georgia', 'Times New Roman', serif;
  font-size: 1.05rem;
}
/* Ornamen bunga ungu di sudut-sudut panel. */
.lm-panel::before,
.lm-panel::after {
  content: '';
  position: absolute;
  width: 132px;
  height: 132px;
  pointer-events: none;
  z-index: 0;
  background-repeat: no-repeat;
  background-size: contain;
  opacity: 0.95;
}
.lm-panel::before {
  top: -58px;
  left: -62px;
  background-image: url('/flower-detail.svg');
}
.lm-panel::after {
  bottom: -58px;
  right: -62px;
  transform: rotate(26deg);
  background-image: url('/flower-detail.svg');
}
/* Gradien kertas lembut di dalam panel. */
.lm-inner::before {
  content: '';
  position: absolute;
  inset: 0;
  pointer-events: none;
  border-radius: 20px;
  background: radial-gradient(
    120% 60% at 50% 0%,
    rgba(201, 167, 238, 0.22),
    transparent 60%
  );
}
.lm-close {
  position: absolute;
  top: 0.7rem;
  right: 0.8rem;
  z-index: 2;
  width: 2.2rem;
  height: 2.2rem;
  border: 0;
  border-radius: 50%;
  background: rgba(153, 102, 204, 0.15);
  color: #6b4b96;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.18s ease;
}
.lm-close:hover {
  background: rgba(153, 102, 204, 0.3);
}
.lm-inner {
  padding: 3rem 3rem 2.6rem;
  overflow-y: auto;
  max-height: 90vh;
  font-family: 'Georgia', 'Times New Roman', serif;
  font-size: 1.05rem;
}
.lm-greeting {
  margin: 0 0 1rem;
  font-family: 'Romance Delighter', cursive, serif;
  font-size: 2.2rem;
  color: #7e4fae;
}
.lm-body {
  margin: 0 0 1rem;
  line-height: 1.75;
  font-size: 1rem;
  color: #45305f;
}
.lm-sign {
  margin: 1.6rem 0 0;
  text-align: right;
  font-family: 'Romance Delighter', cursive, serif;
  font-size: 1.6rem;
  color: #7e4fae;
}

/* Transisi modal */
.letter-modal-enter-active,
.letter-modal-leave-active {
  transition: opacity 0.45s ease;
}
.letter-modal-enter-active .lm-panel,
.letter-modal-leave-active .lm-panel {
  transition: transform 0.45s cubic-bezier(0.16, 1, 0.3, 1);
}
.letter-modal-enter-from,
.letter-modal-leave-to {
  opacity: 0;
}
.letter-modal-enter-from .lm-panel {
  transform: translateY(24px) scale(0.96);
}
.letter-modal-leave-to .lm-panel {
  transform: translateY(12px) scale(0.97);
}

@media (prefers-reduced-motion: reduce) {
  .mail-flap,
  .mail-paper,
  .mail-body,
  .lm-overlay,
  .lm-panel {
    transition: none !important;
  }
}
</style>
