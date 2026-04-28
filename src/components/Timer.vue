<script setup>
import { ref, computed } from 'vue'

const timeLeft = ref(300) // 預設 5 分鐘
const isRunning = ref(false)
const isTimeUp = ref(false)
const customMinutes = ref(15) // 自訂時間預設值
const customSeconds = ref(0)  // 自訂秒數預設值
let timerInterval = null

const formattedTime = computed(() => {
  const m = Math.floor(timeLeft.value / 60).toString().padStart(2, '0')
  const s = (timeLeft.value % 60).toString().padStart(2, '0')
  return `${m}:${s}`
})

const setTime = (minutes, seconds = 0) => {
  pause()
  timeLeft.value = minutes * 60 + seconds
  isTimeUp.value = false
}

const setCustomTime = () => {
  const mins = parseInt(customMinutes.value) || 0
  const secs = parseInt(customSeconds.value) || 0
  if (mins >= 0 && secs >= 0 && (mins > 0 || secs > 0)) {
    setTime(mins, secs)
  }
}

const start = () => {
  if (isRunning.value || timeLeft.value <= 0) return
  isRunning.value = true
  isTimeUp.value = false
  
  timerInterval = setInterval(() => {
    if (timeLeft.value > 0) {
      timeLeft.value--
    } else {
      pause()
      isTimeUp.value = true
      playAlarm()
    }
  }, 1000)
}

const pause = () => {
  isRunning.value = false
  clearInterval(timerInterval)
}

const playAlarm = () => {
  // 這裡可加入音效播放邏輯，例如：new Audio('/alarm.mp3').play()
}
</script>

<template>
  <div class="card" :class="{ 'time-up-bg': isTimeUp }">
    <h2>⏳ 小組報告計時器</h2>
    
    <div class="presets">
      <button @click="setTime(3)" class="btn outline">3 分鐘</button>
      <button @click="setTime(5)" class="btn outline">5 分鐘</button>
      <button @click="setTime(10)" class="btn outline">10 分鐘</button>
      <div class="custom-time">
        <input type="number" v-model="customMinutes" min="0" class="time-input" title="分" placeholder="分" />
        <span class="colon">:</span>
        <input type="number" v-model="customSeconds" min="0" max="59" class="time-input" title="秒" placeholder="秒" />
        <button @click="setCustomTime" class="btn outline">自訂</button>
      </div>
    </div>

    <div class="timer-display" :class="{ 'blink': isTimeUp }">
      {{ formattedTime }}
    </div>

    <div class="controls">
      <button v-if="!isRunning" @click="start" class="btn primary">▶ 開始</button>
      <button v-else @click="pause" class="btn warn">⏸ 暫停</button>
      <button @click="setTime(5)" class="btn secondary">🔄 重置</button>
    </div>
  </div>
</template>

<style scoped>
.card { background: #111827; padding: 30px; border-radius: 12px; box-shadow: 0 0 20px rgba(0,0,0,0.5); border: 1px solid #1f2937; text-align: center; transition: all 0.3s; }
.time-up-bg { background-color: rgba(239, 68, 68, 0.1); border-color: #ef4444; box-shadow: 0 0 30px rgba(239, 68, 68, 0.3); }
.presets { display: flex; justify-content: center; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 40px; }
.custom-time { display: flex; align-items: center; gap: 5px; }
.time-input { width: 50px; padding: 8px; background: #1f2937; color: #fff; border: 1px solid #374151; border-radius: 8px; font-size: 1rem; text-align: center; outline: none; transition: 0.3s; }
.time-input:focus { border-color: #38bdf8; box-shadow: 0 0 10px rgba(56, 189, 248, 0.3); }
.colon { font-size: 1.2rem; font-weight: bold; color: #94a3b8; }
.timer-display { font-size: 9rem; font-weight: bold; font-variant-numeric: tabular-nums; color: #38bdf8; text-shadow: 0 0 25px rgba(56,189,248,0.6); margin-bottom: 50px; line-height: 1; }

.controls { display: flex; justify-content: center; gap: 15px; }
.btn { padding: 12px 24px; border: none; border-radius: 8px; font-size: 1.1rem; cursor: pointer; font-weight: bold; transition: all 0.3s; text-shadow: 0 0 5px currentColor; }
.btn.outline { background: transparent; border: 1px solid #475569; color: #cbd5e1; }
.btn.outline:hover { border-color: #38bdf8; color: #38bdf8; box-shadow: inset 0 0 10px rgba(56,189,248,0.2); }
.btn.primary { background: rgba(16, 185, 129, 0.2); color: #10b981; border: 1px solid #10b981; box-shadow: 0 0 10px rgba(16,185,129,0.2); }
.btn.primary:hover { background: #10b981; color: white; box-shadow: 0 0 20px rgba(16,185,129,0.6); }
.btn.warn { background: rgba(245, 158, 11, 0.2); color: #f59e0b; border: 1px solid #f59e0b; }
.btn.warn:hover { background: #f59e0b; color: white; box-shadow: 0 0 20px rgba(245,158,11,0.6); }
.btn.secondary { background: #1e293b; color: #cbd5e1; border: 1px solid #475569; }
.btn.secondary:hover { border-color: #94a3b8; }

/* 時間到閃爍效果 */
.blink { animation: flash 1s infinite alternate; color: #ef4444; text-shadow: 0 0 30px rgba(239, 68, 68, 0.8); }
@keyframes flash {
  0% { opacity: 1; }
  100% { opacity: 0.2; }
}

@media (max-width: 600px) { 
  .timer-display { font-size: 22vw; margin-bottom: 30px; } 
  .presets { flex-direction: column; align-items: stretch; margin-bottom: 25px; } 
  .presets .btn { width: 100%; }
  .custom-time { justify-content: center; margin-top: 10px; }
  .controls { flex-direction: column; width: 100%; }
  .controls .btn { width: 100%; }
}
</style>