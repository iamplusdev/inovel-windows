<script setup lang="ts">
/** 无边框窗口顶条：左侧拖动区域 + 右侧最小化/最大化/关闭。 */
function minimize(): void {
  void window.api.window.minimize();
}

function maximize(): void {
  void window.api.window.maximize();
}

function close(): void {
  void window.api.window.close();
}
</script>

<template>
  <header class="window-bar">
    <div class="drag-region" />
    <div class="window-actions">
      <button type="button" class="win-btn" title="最小化" @click="minimize">
        <svg width="10" height="10" viewBox="0 0 10 10" aria-hidden="true">
          <path d="M0 5h10" stroke="currentColor" stroke-width="1" />
        </svg>
      </button>
      <button type="button" class="win-btn" title="最大化" @click="maximize">
        <svg width="10" height="10" viewBox="0 0 10 10" aria-hidden="true">
          <rect x="0.5" y="0.5" width="9" height="9" rx="1" fill="none" stroke="currentColor" />
        </svg>
      </button>
      <button type="button" class="win-btn is-close" title="关闭" @click="close">
        <svg width="10" height="10" viewBox="0 0 10 10" aria-hidden="true">
          <path d="M0.5 0.5l9 9M9.5 0.5l-9 9" stroke="currentColor" stroke-width="1" />
        </svg>
      </button>
    </div>
  </header>
</template>

<style scoped>
.window-bar {
  flex: none;
  height: 34px;
  display: flex;
  align-items: stretch;
}

.drag-region {
  flex: 1;
  -webkit-app-region: drag;
}

.window-actions {
  display: flex;
  align-items: center;
  gap: 2px;
  padding-right: 6px;
  -webkit-app-region: no-drag;
}

.win-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 26px;
  border: none;
  border-radius: var(--radius-sm);
  background: transparent;
  color: var(--color-text-2);
  cursor: pointer;
  transition: background var(--duration) ease, color var(--duration) ease;
}

.win-btn:hover {
  background: var(--color-surface-2);
  color: var(--color-text);
}

.win-btn.is-close:hover {
  background: #e5484d;
  color: #fff;
}
</style>
