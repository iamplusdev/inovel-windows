<script setup lang="ts">
import { onMounted, ref } from "vue";
import { useRouter } from "vue-router";
import { bridge } from "@/api/bridge";
import { useSessionStore } from "@/stores/session";
import AppIcon from "@/components/AppIcon.vue";

const router = useRouter();
const session = useSessionStore();

const serverUrl = ref(session.serverUrl || "http://127.0.0.1:7311");
const username = ref(session.username || "");
const password = ref("");
const remember = ref(false);
const notice = ref("");
const noticeKind = ref<"info" | "error" | "ok">("info");
const loading = ref(false);
const testing = ref(false);
const version = ref("");

onMounted(async () => {
  version.value = await window.api.app.version();
  // 预填充已保存的凭据（密码为 DPAPI 加密存储，此处解密回填）
  try {
    const saved = await bridge.getSavedCredentials();
    if (saved.username) username.value = saved.username;
    if (saved.password) {
      password.value = saved.password;
      remember.value = true;
    }
  } catch {
    // 忽略读取失败
  }
});

function setNotice(text: string, kind: "info" | "error" | "ok" = "info") {
  notice.value = text;
  noticeKind.value = kind;
}

async function onTestConnection() {
  if (testing.value) return;
  testing.value = true;
  setNotice("正在连接服务器…");
  try {
    const result = await bridge.testConnection(serverUrl.value);
    setNotice(result.message, result.online ? (result.initialized === false ? "error" : "ok") : "error");
  } finally {
    testing.value = false;
  }
}

async function onConnect(event: Event) {
  event.preventDefault();
  if (loading.value) return;
  loading.value = true;
  setNotice("正在登录…");
  try {
    const result = await bridge.login(
      serverUrl.value,
      username.value,
      password.value,
      remember.value,
    );
    if (result.ok && result.serverUrl && result.username) {
      session.applyLogin(result.serverUrl, result.username);
      password.value = "";
      void router.push({ name: "library" });
    } else {
      setNotice(result.error || "登录失败", "error");
    }
  } finally {
    loading.value = false;
  }
}
</script>

<template>
  <div class="login-page">
    <form class="login-card" @submit="onConnect">
      <div class="brand">
        <img class="brand-mark" src="/favicon.ico" alt="" draggable="false" />
        <h1>iNovel</h1>
        <p class="brand-sub">连接你的私人小说服务器</p>
      </div>

      <label class="field">
        <span class="field-label">服务器地址</span>
        <span class="input-box">
          <AppIcon name="server" :size="17" />
          <input
            v-model="serverUrl"
            placeholder="http://192.168.1.100:7311"
            autocomplete="url"
          />
        </span>
      </label>
      <label class="field">
        <span class="field-label">用户名</span>
        <span class="input-box">
          <AppIcon name="user" :size="17" />
          <input v-model="username" placeholder="请输入用户名" autocomplete="username" />
        </span>
      </label>
      <label class="field">
        <span class="field-label">密码</span>
        <span class="input-box">
          <AppIcon name="lock" :size="17" />
          <input
            v-model="password"
            type="password"
            placeholder="请输入密码"
            autocomplete="current-password"
          />
        </span>
      </label>

      <label class="remember-row">
        <input v-model="remember" type="checkbox" />
        <span>记住密码</span>
        <span class="muted-xs remember-note">Windows DPAPI 加密存储</span>
      </label>

      <button type="submit" class="login-btn" :disabled="loading">
        {{ loading ? "登录中…" : "登录" }}
      </button>
      <button type="button" class="test-btn" :disabled="testing" @click="onTestConnection">
        {{ testing ? "测试中…" : "测试连接" }}
      </button>

      <p v-if="notice" class="notice muted-xs" :class="`is-${noticeKind}`">{{ notice }}</p>
      <p class="muted-xs footnote">
        内网地址可省略协议（默认 http://）；公网地址必须使用 https://。Token 与记住的密码均由
        Windows DPAPI 加密保存。
      </p>
      <p class="muted-xs version">v{{ version }}</p>
    </form>
  </div>
</template>

<style scoped>
.login-page {
  min-height: 100%;
  display: grid;
  place-items: center;
  padding: 32px;
  background:
    radial-gradient(720px 380px at 50% -8%, rgba(2, 132, 199, 0.1), transparent 70%),
    var(--color-bg);
}

.login-card {
  width: min(420px, 100%);
  padding: 34px 32px 26px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-xl);
  background: var(--color-surface);
  box-shadow: var(--shadow-lg);
}

.brand {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  margin-bottom: 10px;
  text-align: center;
}

.brand-mark {
  width: 58px;
  height: 58px;
  margin-bottom: 6px;
  border-radius: 16px;
  object-fit: contain;
  user-select: none;
  box-shadow: var(--shadow-md);
}

h1 {
  margin: 0;
  font-size: 24px;
  font-weight: 750;
  letter-spacing: -0.02em;
}

.brand-sub {
  margin: 0;
  font-size: 13px;
  color: var(--color-text-3);
}

.remember-row {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  color: var(--color-text-2);
  cursor: pointer;
  user-select: none;
}

.remember-row input {
  accent-color: var(--color-accent);
}

.remember-note {
  margin-left: auto;
}

.login-btn {
  height: 44px;
  border: none;
  border-radius: var(--radius-md);
  background: var(--color-accent);
  color: #fff;
  font-family: inherit;
  font-size: 14px;
  font-weight: 650;
  cursor: pointer;
  transition: background var(--duration) ease;
}

.login-btn:hover:not(:disabled) {
  background: var(--color-accent-hover);
}

.login-btn:disabled,
.test-btn:disabled {
  opacity: 0.6;
  cursor: default;
}

.test-btn {
  margin-top: -4px;
  border: none;
  background: transparent;
  color: var(--color-text-2);
  font-family: inherit;
  font-size: 13px;
  cursor: pointer;
}

.test-btn:hover:not(:disabled) {
  color: var(--color-accent);
}

.notice {
  margin: 0;
  text-align: center;
}

.notice.is-ok {
  color: var(--color-success);
}

.notice.is-error {
  color: var(--color-danger);
}

.notice.is-info {
  color: var(--color-text-3);
}

.footnote {
  margin: 6px 0 0;
  line-height: 1.65;
  text-align: center;
}

.version {
  margin: 0;
  text-align: center;
}
</style>
