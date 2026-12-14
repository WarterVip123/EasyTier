<script setup lang="ts">
/**
 * EasyTier 安卓开屏页
 * 布局：顶部账户信息（无开关） + 正中圆形电源开关 + 底部「更多配置」
 * 连接动作由父组件注入，复用现有 handleMobileVpnTileAction('start')，
 * 它会自动连接配置文件里的第一个网络并启动 VPN。
 */
const props = defineProps<{
  networkName: string
  connected: boolean
  busy?: boolean
}>()

const emit = defineEmits<{
  (e: 'toggle'): void
  (e: 'more'): void
}>()
</script>

<template>
  <div class="launch-screen">
    <div class="ls-statusbar">
      <span>{{ '--:--' }}</span>
      <span class="ls-right">
        <span class="ls-signal" />
        <span class="ls-battery" />
      </span>
    </div>

    <div class="ls-account">
      <div class="ls-info">
        <div class="ls-name">{{ props.networkName || '我的网络' }}</div>
        <div class="ls-state">{{ props.connected ? '已连接' : '未连接' }}</div>
      </div>
      <div class="ls-avatar">
        <span class="pi pi-user" />
      </div>
    </div>

    <div class="ls-hero">
      <button
        class="ls-power"
        :class="{ on: props.connected }"
        type="button"
        :disabled="props.busy"
        aria-label="连接或断开网络"
        @click="emit('toggle')"
      >
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round">
          <path d="M12 3v9" />
          <path d="M6.4 6.4a8 8 0 1 0 11.2 0" />
        </svg>
      </button>
      <h1 class="ls-title">{{ props.connected ? '已连接' : '未连接' }}</h1>
      <p class="ls-desc">
        点按中间开关，连接 <b>{{ props.networkName || '我的网络' }}</b> 中的第一个网络。
      </p>
    </div>

    <div class="ls-actions">
      <button class="ls-more" type="button" @click="emit('more')">更多配置</button>
    </div>
  </div>
</template>

<style scoped>
.launch-screen {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: #000;
  color: #fff;
  display: flex;
  flex-direction: column;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "PingFang SC", "Microsoft YaHei", sans-serif;
}

.ls-statusbar {
  height: 44px;
  padding: 12px 28px 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 15px;
  font-weight: 600;
}
.ls-right { display: flex; align-items: center; gap: 8px; }
.ls-signal { width: 17px; height: 12px; background: #fff; clip-path: polygon(0 100%, 25% 100%, 25% 60%, 50% 60%, 50% 30%, 75% 30%, 75% 0, 100% 0, 100% 100%); }
.ls-battery { width: 22px; height: 11px; border: 1.5px solid #fff; border-radius: 3px; position: relative; }
.ls-battery::before { content: ""; position: absolute; inset: 1.5px; width: 70%; background: #fff; border-radius: 1px; }

.ls-account {
  display: flex;
  align-items: center;
  padding: 18px 24px 20px;
  gap: 16px;
}
.ls-info { flex: 1; min-width: 0; }
.ls-name { font-size: 20px; font-weight: 600; line-height: 1.25; }
.ls-state { font-size: 15px; color: #8b8b90; margin-top: 3px; }
.ls-avatar {
  width: 34px; height: 34px; border-radius: 50%;
  background: #2c2c30; display: flex; align-items: center; justify-content: center; flex: none;
}
.ls-avatar .pi { color: #d8d8dc; font-size: 18px; }

.ls-hero {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 0 40px 80px;
  text-align: center;
}
.ls-power {
  width: 132px; height: 132px;
  border-radius: 50%;
  background: #2c2c30;
  border: none;
  cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  margin-bottom: 38px;
  transition: background .3s, box-shadow .3s, transform .1s;
}
.ls-power:active { transform: scale(.96); }
.ls-power:disabled { opacity: .6; }
.ls-power svg { width: 60px; height: 60px; stroke: #b8b8bd; transition: stroke .3s; }
.ls-power.on { background: #4a63d8; box-shadow: 0 0 0 8px rgba(74,99,216,.22), 0 0 46px rgba(74,99,216,.35); }
.ls-power.on svg { stroke: #fff; }
.ls-title { font-size: 34px; font-weight: 700; letter-spacing: .3px; margin-bottom: 18px; }
.ls-desc { font-size: 20px; line-height: 1.45; color: #c8c8cd; }
.ls-desc b { color: #fff; font-weight: 700; }

.ls-actions { padding: 0 32px 46px; }
.ls-more {
  width: 100%;
  height: 52px;
  border-radius: 999px;
  background: transparent;
  color: #b9c4ff;
  border: 1.5px solid #3a4a86;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: transform .1s, background .2s;
}
.ls-more:active { transform: scale(.98); background: #1a1f38; }
</style>
