<script setup lang="ts">
import { ref } from 'vue';

interface QnaItem {
  q: string;
  a: string;
}

const items: QnaItem[] = Array.from({ length: 6 }, (_, i) => ({
  q: `Lorem ipsum dolor sit amet ${i + 1}?`,
  a: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.',
}));

// Satu terbuka sekaligus (accordion). Default: semua tertutup.
const openIndex = ref<number | null>(null);

function toggle(i: number) {
  openIndex.value = openIndex.value === i ? null : i;
}
</script>

<template>
  <div class="qna-list" role="list">
    <div v-for="(item, i) in items" :key="i" class="qna-item" role="listitem">
      <button
        type="button"
        class="qna-button"
        :aria-expanded="openIndex === i"
        :aria-controls="`qna-panel-${i}`"
        @click="toggle(i)"
      >
        <span class="qna-question">{{ item.q }}</span>
        <span class="qna-icon" :class="{ open: openIndex === i }" aria-hidden="true">▾</span>
      </button>

      <div
        :id="`qna-panel-${i}`"
        class="qna-panel"
        :class="{ open: openIndex === i }"
        role="region"
      >
        <div class="qna-panel-inner">
          <p>{{ item.a }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.qna-list {
  width: 100%;
  max-width: 720px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  text-align: left;
}

.qna-item {
  border-radius: 0.9rem;
  background: rgba(248, 248, 255, 0.12);
  border: 1px solid rgba(248, 248, 255, 0.28);
  overflow: hidden;
  backdrop-filter: blur(4px);
}

.qna-button {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 1rem 1.25rem;
  background: transparent;
  border: 0;
  color: inherit;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  text-align: left;
}

.qna-button:hover {
  background: rgba(248, 248, 255, 0.08);
}

.qna-icon {
  transition: transform 0.3s ease;
  font-size: 0.9rem;
  opacity: 0.9;
}
.qna-icon.open {
  transform: rotate(180deg);
}

/* Animasi buka/tutup pakai grid-rows agar height auto tetap animasi. */
.qna-panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.3s ease;
}
.qna-panel.open {
  grid-template-rows: 1fr;
}

.qna-panel-inner {
  overflow: hidden;
}

.qna-panel-inner p {
  margin: 0;
  padding: 0 1.25rem 1.1rem;
  line-height: 1.65;
  opacity: 0.92;
}

@media (prefers-reduced-motion: reduce) {
  .qna-panel,
  .qna-icon {
    transition: none;
  }
}
</style>
