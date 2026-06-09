<template>
  <div class="app">
    <header class="app-header">
      <div class="logo"> ✨ </div>
      <div class="header-info">
        <h1>小夏 AI 助手</h1>
        <div class="status">
          <span class="dot"></span> 在线
        </div>
      </div>
    </header>
    <AiChat />
  </div>
</template>

<script setup>
import AiChat from './components/AiChat.vue'
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html,
body,
#app {
  width: 100%;
  height: 100%;
}

body {
  font-family:
    Inter,
    PingFang SC,
    Microsoft YaHei,
    sans-serif;

  background:
    radial-gradient(circle at top,
      #eef6ff,
      #f7f9fc 40%,
      #ffffff 100%);

  overflow: hidden;
}

.app {
  width: 100%;
  height: 100%;
  position: relative; /* 新增：确保header定位基准 */
}

/* 顶部栏核心样式（新增+优化） */
.app-header {
  position: fixed; /* 固定顶部 */
  top: 0;
  left: 0;
  right: 0;
  z-index: 999; /* 确保在最上层 */
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 0 20px;
  height: 72px; /* 固定高度，与AiChat的padding-top匹配 */
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  box-shadow: 0 2px 15px rgba(0, 0, 0, 0.03);
}

/* Logo美化 */
.logo {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  font-size: 18px;
  box-shadow: 0 4px 12px rgba(118, 75, 162, 0.2);
}

/* 标题区域 */
.header-info {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 4px;
}

.header-info h1 {
  font-size: 18px;
  font-weight: 600;
  color: #1f2937;
  line-height: 1;
}

/* 在线状态 */
.status {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: #6b7280;
}

/* 在线状态点动画 */
.status .dot {
  display: inline-block;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #22c55e;
  animation: pulse 2s infinite;
}

/* 呼吸动画 */
@keyframes pulse {
  0% { opacity: 1; }
  50% { opacity: 0.5; }
  100% { opacity: 1; }
}

/* 响应式适配 */
@media (max-width: 768px) {
  .app-header {
    height: 64px;
    padding: 0 16px;
  }
  .logo {
    width: 38px;
    height: 38px;
    font-size: 16px;
  }
  .header-info h1 {
    font-size: 16px;
  }
}
</style>