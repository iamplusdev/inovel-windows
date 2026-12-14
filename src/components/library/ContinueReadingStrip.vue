<script setup lang="ts">
/** 继续阅读：单行横滑（箭头 + 滚轮），无滚动条 */
import { nextTick, onMounted, onUnmounted, ref, watch } from "vue";
import type { BookListItem } from "@/types/api";
import { fmtReadAt } from "@/utils/format";
import AppIcon from "@/components/AppIcon.vue";

const props = defineProps<{ books: BookListItem[] }>();

const emit = defineEmits<{
  open: [book: BookListItem];
  resume: [book: BookListItem];
}>();

const rowRef = ref<HTMLElement | null>(null);
const canLeft = ref(false);
const canRight = ref(false);
let observer: ResizeObserver | null = null;

function updateArrows(): void {
  const el = rowRef.value;
  if (!el) return;
  canLeft.value = el.scrollLeft > 4;
  canRight.value = el.scrollLeft < el.scrollWidth - el.clientWidth - 4;
}

function slide(dir: number): void {
  const el = rowRef.value;
  if (!el) return;
  el.scrollBy({ left: dir * el.clientWidth * 0.8, behavior: "smooth" });
}

/** 纵向滚轮转横向；滑到边缘时放行页面滚动 */
function onWheel(e: WheelEvent): void {
  const el = rowRef.value;
  if (!el) return;
  const d = Math.abs(e.deltaX) > Math.abs(e.deltaY) ? e.deltaX : e.deltaY;
  if (d === 0) return;
  const atLeft = el.scrollLeft <= 0 && d < 0;
  const atRight = el.scrollLeft >= el.scrollWidth - el.clientWidth - 1 && d > 0;
  if (atLeft || atRight) return;
  e.preventDefault();
  el.scrollLeft += d;
  updateArrows();
}

/** 继续阅读卡的章节标签：无记录返回空串 */
function chapterLabel(book: BookListItem): string {
  const idx = book.read_chapter_index ?? -1;
  if (idx < 0) return "";
  return `第 ${idx + 1}/${book.chapter_count ?? "?"} 章 · `;
}

watch(
  () => props.books,
  () => {
    void nextTick(updateArrows);
  },
);

onMounted(() => {
  observer = new ResizeObserver(updateArrows);
  if (rowRef.value) observer.observe(rowRef.value);
  window.addEventListener("resize", updateArrows);
  void nextTick(updateArrows);
});

onUnmounted(() => {
  observer?.disconnect();
  observer = null;
  window.removeEventListener("resize", updateArrows);
});
</script>

<template>
  <section class="page-card continue-card">
    <h2 class="section-title">
      <span class="title-icon"><AppIcon name="clock" :size="16" /></span>
      继续阅读
    </h2>
    <div class="continue-strip">
      <button
        v-if="canLeft"
        type="button"
        class="strip-arrow left"
        aria-label="向左滑动"
        @click="slide(-1)"
      >
        <AppIcon name="chevronLeft" :size="16" />
      </button>
      <div ref="rowRef" class="continue-row" @wheel="onWheel" @scroll="updateArrows">
        <div
          v-for="book in books"
          :key="book.id"
          class="continue-item"
          role="button"
          tabindex="0"
          @click="emit('open', book)"
          @keydown.enter.self.prevent="emit('open', book)"
          @keydown.space.self.prevent="emit('open', book)"
        >
          <span class="continue-cover">
            <img
              v-if="book.cover_thumb_url"
              :src="book.cover_thumb_url"
              :alt="book.name"
              loading="lazy"
              draggable="false"
            />
            <span v-else class="cover-fallback">{{ book.name.slice(0, 2) }}</span>
          </span>
          <span class="continue-body">
            <span class="continue-name">{{ book.name }}</span>
            <span class="continue-meta">
              {{ chapterLabel(book) }}{{ book.read_percent ?? 0 }}% · {{ fmtReadAt(book.read_at) }}
            </span>
            <span class="mini-progress">
              <span class="mini-progress-bar" :style="{ width: `${book.read_percent ?? 0}%` }" />
            </span>
          </span>
          <button
            type="button"
            class="continue-resume"
            title="直接打开阅读器"
            @click.stop="emit('resume', book)"
          >
            继续
          </button>
        </div>
      </div>
      <button
        v-if="canRight"
        type="button"
        class="strip-arrow right"
        aria-label="向右滑动"
        @click="slide(1)"
      >
        <AppIcon name="chevronRight" :size="16" />
      </button>
    </div>
  </section>
</template>

<style scoped>
.section-title .title-icon {
  display: inline-flex;
  color: var(--color-accent);
}

.continue-strip {
  position: relative;
}

.continue-row {
  display: flex;
  gap: 12px;
  overflow-x: auto;
  padding: 2px 2px 6px;
  scrollbar-width: none;
  -ms-overflow-style: none;
}

.continue-row::-webkit-scrollbar {
  display: none;
}

.continue-item {
  flex: none;
  width: 258px;
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 10px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  background: var(--color-surface);
  cursor: pointer;
  text-align: left;
  font-family: inherit;
  transition: border-color var(--duration) ease, box-shadow var(--duration) ease,
    transform var(--duration) ease;
}

.continue-item:hover,
.continue-item:focus-visible {
  border-color: rgba(2, 132, 199, 0.35);
  box-shadow: var(--shadow-md);
  transform: translateY(-1px);
  outline: none;
}

.continue-cover {
  flex: none;
  width: 44px;
  height: 58px;
  border-radius: var(--radius-sm);
  overflow: hidden;
  background: linear-gradient(135deg, #38bdf8, #0284c7);
}

.continue-cover img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  user-select: none;
}

.cover-fallback {
  display: grid;
  place-items: center;
  width: 100%;
  height: 100%;
  color: #fff;
  font-size: 14px;
  font-weight: 700;
}

.continue-body {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

/* 卡片内的直达按钮：拦截冒泡，单击卡片仍进详情 */
.continue-resume {
  flex: none;
  padding: 4px 11px;
  border: none;
  border-radius: var(--radius-full);
  background: var(--color-accent-soft);
  color: var(--color-accent);
  font-family: inherit;
  font-size: 11px;
  font-weight: 600;
  line-height: 1.5;
  cursor: pointer;
  transition: background var(--duration) ease, color var(--duration) ease;
}

.continue-resume:hover {
  background: var(--color-accent);
  color: #fff;
}

/* 左右悬浮箭头 */
.strip-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 32px;
  height: 32px;
  border: 1px solid var(--color-border);
  border-radius: 50%;
  background: var(--color-surface);
  color: var(--color-text-2);
  cursor: pointer;
  z-index: 5;
  display: grid;
  place-items: center;
  box-shadow: var(--shadow-md);
  transition: border-color var(--duration) ease, color var(--duration) ease;
}

.strip-arrow:hover {
  border-color: var(--color-accent);
  color: var(--color-accent);
}

.strip-arrow.left {
  left: -10px;
}

.strip-arrow.right {
  right: -10px;
}

.continue-name {
  min-width: 0;
  font-size: 13px;
  font-weight: 600;
  color: var(--color-text);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.continue-meta {
  font-size: 11px;
  color: var(--color-text-3);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.mini-progress {
  height: 3px;
  margin-top: 2px;
  border-radius: 2px;
  background: var(--color-surface-3);
  overflow: hidden;
}

.mini-progress-bar {
  display: block;
  height: 100%;
  border-radius: 2px;
  background: var(--color-accent);
}
</style>
