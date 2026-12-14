<script setup lang="ts">
/** 内联 SVG 图标（零依赖），与 server 端 AppIcon 同风格。 */
const { name, size = 18 } = defineProps<{
  name: string;
  size?: number;
}>();

const paths: Record<string, string> = {
  library:
    "M4 5.5A1.5 1.5 0 0 1 5.5 4H9v16H5.5A1.5 1.5 0 0 1 4 18.5v-13ZM9 4h4.5A1.5 1.5 0 0 1 15 5.5V20H9V4Zm6 1.2 3.2-.7A1.5 1.5 0 0 1 20 6v12.2a1.5 1.5 0 0 1-1.1 1.45l-2.9.7V5.2Z",
  settings:
    "M12 15.2a3.2 3.2 0 1 0 0-6.4 3.2 3.2 0 0 0 0 6.4Zm7.1-2.1.1-.9-.1-.9 1.5-1.2-1.3-2.2-1.8.6a6.7 6.7 0 0 0-1.5-.9l-.3-1.9h-2.6l-.3 1.9c-.5.2-1 .5-1.5.9l-1.8-.6-1.3 2.2 1.5 1.2-.1.9.1.9-1.5 1.2 1.3 2.2 1.8-.6c.5.4 1 .7 1.5.9l.3 1.9h2.6l.3-1.9c.5-.2 1-.5 1.5-.9l1.8.6 1.3-2.2-1.5-1.2Z",
  search: "M17 17l3.5 3.5M10.5 18a7.5 7.5 0 1 1 0-15 7.5 7.5 0 0 1 0 15Z",
  refresh: "M19 8.5A7.5 7.5 0 1 0 19.2 15M19 4v4.5h-4.5",
  user: "M12 12a3.6 3.6 0 1 0 0-7.2 3.6 3.6 0 0 0 0 7.2Zm-7 7.2c.7-3.1 3.5-5 7-5s6.3 1.9 7 5",
  logout:
    "M15 8V6.5A1.5 1.5 0 0 0 13.5 5h-7A1.5 1.5 0 0 0 5 6.5v11A1.5 1.5 0 0 0 6.5 19h7a1.5 1.5 0 0 0 1.5-1.5V16M12 12h9m0 0-3-3m3 3-3 3",
  server:
    "M5 6.5A2.5 2.5 0 0 1 7.5 4h9A2.5 2.5 0 0 1 19 6.5v3a2.5 2.5 0 0 1-2.5 2.5h-9A2.5 2.5 0 0 1 5 9.5v-3Zm0 8A2.5 2.5 0 0 1 7.5 12h9a2.5 2.5 0 0 1 2.5 2.5v3a2.5 2.5 0 0 1-2.5 2.5h-9A2.5 2.5 0 0 1 5 17.5v-3ZM8 8h.01M8 16h.01",
  lock: "M7 10V8a5 5 0 0 1 10 0v2m-11 0h12a1 1 0 0 1 1 1v8a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1v-8a1 1 0 0 1 1-1Zm6 4v2",
  back: "M10 7l-5 5 5 5M5 12h14",
  clock: "M12 21a9 9 0 1 0 0-18 9 9 0 0 0 0 18Zm0-13v5l3.2 2",
  book: "M5 4.5h9.5A2.5 2.5 0 0 1 17 7v12.5H7.5A2.5 2.5 0 0 1 5 17V4.5Zm0 12.5a2.5 2.5 0 0 1 2.5-2.5H17M8.5 8h5M8.5 11h5",
  chevronLeft: "M14 6l-6 6 6 6",
  chevronRight: "M10 6l6 6-6 6",
};
</script>

<template>
  <svg
    class="app-icon"
    :width="size"
    :height="size"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="1.7"
    stroke-linecap="round"
    stroke-linejoin="round"
    aria-hidden="true"
  >
    <path :d="paths[name] || paths.book" />
  </svg>
</template>

<style scoped>
.app-icon {
  display: inline-block;
  flex-shrink: 0;
  vertical-align: -0.15em;
  color: inherit;
}
</style>
