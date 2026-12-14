<script setup lang="ts">
/** 左侧导航：品牌、书库/设置、底部账号卡。窄窗口自动收起为图标栏。 */
import { computed } from "vue";
import { useRoute, useRouter } from "vue-router";
import { useSessionStore } from "@/stores/session";
import AppIcon from "@/components/AppIcon.vue";

const route = useRoute();
const router = useRouter();
const session = useSessionStore();

const isLibraryArea = computed(
  () => route.name === "library" || route.name === "book-detail",
);

const serverHost = computed(() => {
  const url = session.serverUrl;
  if (!url) return "未连接服务器";
  return url.replace(/^https?:\/\//, "").replace(/\/$/, "");
});

const avatarText = computed(() => (session.username || "i").slice(0, 1).toUpperCase());

function go(name: "library" | "settings"): void {
  if (route.name === name) return;
  void router.push({ name });
}

async function logout(): Promise<void> {
  await session.logout();
  void router.push({ name: "login" });
}
</script>

<template>
  <aside class="sidebar">
    <div class="sidebar-brand">
      <img class="brand-logo" src="/favicon.ico" alt="" draggable="false" />
      <div class="brand-text">
        <strong>iNovel</strong>
        <span>小说阅读器</span>
      </div>
    </div>

    <nav class="side-nav" aria-label="主导航">
      <p class="nav-group-label">阅读</p>
      <button
        type="button"
        class="nav-item"
        :class="{ 'is-active': isLibraryArea }"
        @click="go('library')"
      >
        <AppIcon name="library" :size="18" />
        <span>书库</span>
      </button>

      <p class="nav-group-label">系统</p>
      <button
        type="button"
        class="nav-item"
        :class="{ 'is-active': route.name === 'settings' }"
        @click="go('settings')"
      >
        <AppIcon name="settings" :size="18" />
        <span>设置</span>
      </button>
    </nav>

    <div class="side-foot">
      <div class="user-chip">
        <span class="avatar">{{ avatarText }}</span>
        <div class="user-meta">
          <span class="user-name">{{ session.username || "未登录" }}</span>
          <span class="user-sub" :title="session.serverUrl">{{ serverHost }}</span>
        </div>
        <button type="button" class="logout-btn" title="退出登录" @click="logout">
          <AppIcon name="logout" :size="16" />
        </button>
      </div>
    </div>
  </aside>
</template>

<style scoped>
.sidebar {
  flex: none;
  width: var(--sidebar-w);
  height: 100%;
  display: flex;
  flex-direction: column;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
}

/* 品牌区兼作窗口拖动区域 */
.sidebar-brand {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 18px 16px 14px;
  -webkit-app-region: drag;
}

.brand-logo {
  width: 32px;
  height: 32px;
  border-radius: 9px;
  object-fit: contain;
  user-select: none;
}

.brand-text {
  display: flex;
  flex-direction: column;
  line-height: 1.2;
  min-width: 0;
}

.brand-text strong {
  font-size: 16px;
  font-weight: 750;
  letter-spacing: -0.01em;
}

.brand-text span {
  margin-top: 2px;
  font-size: 11px;
  color: var(--color-text-3);
}

.side-nav {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding: 6px 12px;
  overflow-y: auto;
}

.nav-group-label {
  margin: 14px 0 6px;
  padding: 0 10px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.04em;
  color: var(--color-text-3);
}

.nav-group-label:first-child {
  margin-top: 4px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
  height: 42px;
  padding: 0 12px;
  border: none;
  border-radius: var(--radius-md);
  background: transparent;
  color: var(--color-text-2);
  font-family: inherit;
  font-size: 14px;
  text-align: left;
  cursor: pointer;
  transition: background var(--duration) ease, color var(--duration) ease,
    box-shadow var(--duration) ease;
}

.nav-item:hover {
  background: var(--color-surface-2);
  color: var(--color-text);
}

/* Ting Reader 同款实心胶囊选中态 */
.nav-item.is-active {
  background: var(--color-accent);
  color: #fff;
  font-weight: 600;
  box-shadow: 0 6px 16px rgba(2, 132, 199, 0.28);
}

.side-foot {
  padding: 12px;
  border-top: 1px solid var(--color-border);
}

.user-chip {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 9px 10px;
  border-radius: var(--radius-md);
  background: var(--color-surface-2);
}

.avatar {
  flex: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: var(--color-accent-soft);
  color: var(--color-accent);
  font-size: 13px;
  font-weight: 700;
}

.user-meta {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  line-height: 1.25;
}

.user-name {
  font-size: 13px;
  font-weight: 600;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.user-sub {
  margin-top: 2px;
  font-size: 11px;
  color: var(--color-text-3);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.logout-btn {
  flex: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border: none;
  border-radius: var(--radius-sm);
  background: transparent;
  color: var(--color-text-3);
  cursor: pointer;
  transition: background var(--duration) ease, color var(--duration) ease;
}

.logout-btn:hover {
  background: var(--color-surface-3);
  color: var(--color-danger);
}

/* 窄窗口：收起为图标栏 */
@media (max-width: 900px) {
  .sidebar {
    width: 68px;
  }

  .sidebar-brand {
    justify-content: center;
    padding: 18px 8px 12px;
  }

  .brand-text,
  .nav-group-label,
  .user-meta {
    display: none;
  }

  .side-nav {
    padding: 6px 10px;
    align-items: stretch;
  }

  .nav-item {
    justify-content: center;
    padding: 0;
  }

  .side-foot {
    padding: 10px;
  }

  .user-chip {
    justify-content: center;
    padding: 8px 0;
  }

  .logout-btn {
    display: none;
  }
}
</style>
