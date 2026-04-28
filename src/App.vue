<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import RandomPicker from './components/RandomPicker.vue'
import ScoreBoard from './components/ScoreBoard.vue'
import Timer from './components/Timer.vue'
import ExamSystem from './components/ExamSystem.vue'

const tabs = [
  { id: 'picker', name: '隨機抽籤機' },
  { id: 'score', name: '小組記分板' },
  { id: 'timer', name: '報告計時器' },
  { id: 'exam', name: '測驗系統' }
]

const currentTab = ref('picker')

// 全局滑鼠點擊水波紋特效
const createClickEffect = (e) => {
  const cursor = document.createElement('div')
  cursor.className = 'click-effect'
  cursor.style.left = `${e.clientX}px`
  cursor.style.top = `${e.clientY}px`
  document.body.appendChild(cursor)
  setTimeout(() => cursor.remove(), 500)
}

onMounted(() => document.addEventListener('click', createClickEffect))
onUnmounted(() => document.removeEventListener('click', createClickEffect))
</script>

<template>
  <div class="app-container">
    <header class="header">
      <h1>🎓 課堂互動工具箱</h1>
      <nav class="nav-tabs">
        <button 
          v-for="tab in tabs" 
          :key="tab.id"
          :class="['tab-btn', { active: currentTab === tab.id }]"
          @click="currentTab = tab.id"
        >
          {{ tab.name }}
        </button>
      </nav>
    </header>

    <main class="main-content">
      <transition name="fade" mode="out-in">
        <RandomPicker v-if="currentTab === 'picker'" />
        <ScoreBoard v-else-if="currentTab === 'score'" />
        <Timer v-else-if="currentTab === 'timer'" />
        <ExamSystem v-else-if="currentTab === 'exam'" />
      </transition>
    </main>
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #0b1121; /* 深色科技背景 */
  color: #e2e8f0;
}

h1, h2, h3, h4, h5, h6 {
  color: #f8fafc; /* 強制所有標題預設為亮白色 */
}

.card h2 {
  text-align: center;
  color: #e0f2fe;
  text-shadow: 0 0 10px rgba(224, 242, 254, 0.3);
  margin-top: 0;
  margin-bottom: 25px;
  padding-bottom: 15px;
  border-bottom: 1px solid #334155; /* 增加科技感的分隔線 */
}

.app-container {
  max-width: 1400px; /* 加大最大寬度以適應大螢幕 */
  width: 95%; /* 在各式螢幕上自適應 */
  margin: 0 auto;
  padding: 30px 20px;
}

.header {
  text-align: center;
  margin-bottom: 30px;
}

.header h1 {
  color: #38bdf8;
  text-shadow: 0 0 15px rgba(56, 189, 248, 0.5);
  font-size: 2.2rem;
}

.nav-tabs {
  display: flex;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
}

.tab-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  background-color: #1e293b;
  color: #94a3b8;
  border: 1px solid #334155;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s;
  box-shadow: 0 4px 6px rgba(0,0,0,0.3);
}

.tab-btn.active, .tab-btn:hover {
  background-color: rgba(14, 165, 233, 0.2);
  color: white;
  border-color: #38bdf8;
  box-shadow: 0 0 15px rgba(56, 189, 248, 0.4), inset 0 0 10px rgba(56, 189, 248, 0.2);
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}

/* 科技感點擊特效 */
.click-effect {
  position: fixed;
  width: 20px;
  height: 20px;
  border: 2px solid #38bdf8;
  border-radius: 50%;
  pointer-events: none;
  transform: translate(-50%, -50%);
  animation: click-ripple 0.5s ease-out forwards;
  z-index: 9999;
  box-shadow: 0 0 10px #38bdf8;
}
@keyframes click-ripple {
  0% { width: 0; height: 0; opacity: 1; }
  100% { width: 60px; height: 60px; opacity: 0; border-width: 1px; }
}

@media (max-width: 600px) {
  .app-container { padding: 15px 10px; }
  .header h1 { font-size: 1.8rem; }
  .tab-btn { font-size: 14px; padding: 8px 12px; flex: 1 1 40%; text-align: center; }
}
</style>
