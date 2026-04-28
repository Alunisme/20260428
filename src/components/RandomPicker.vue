<script setup>
import { ref } from 'vue'

const rawList = ref('小明\n小華\n小美\n大雄\n靜香')
const currentName = ref('準備抽籤')
const isDrawing = ref(false)
const excludeDrawn = ref(true)
const drawnList = ref([])
const seatCount = ref(30) // 預設座號尾數

const generateSeats = () => {
  const count = parseInt(seatCount.value)
  if (isNaN(count) || count <= 0) {
    alert('請輸入有效的座號尾數')
    return
  }
  const seats = []
  for (let i = 1; i <= count; i++) {
    seats.push(i.toString())
  }
  rawList.value = seats.join('\n')
}

let drawInterval = null

const startDraw = () => {
  let candidates = rawList.value.split('\n').map(n => n.trim()).filter(n => n)
  
  if (excludeDrawn.value) {
    candidates = candidates.filter(n => !drawnList.value.includes(n))
  }

  if (candidates.length === 0) {
    alert('名單已空！請重置名單或關閉不重複抽取。')
    return
  }

  isDrawing.value = true
  let counter = 0
  
  // 動態跳轉視覺效果
  drawInterval = setInterval(() => {
    currentName.value = candidates[Math.floor(Math.random() * candidates.length)]
    counter++
    
    if (counter > 20) {
      clearInterval(drawInterval)
      isDrawing.value = false
      const winner = candidates[Math.floor(Math.random() * candidates.length)]
      currentName.value = `🎉 ${winner} 🎉`
      if (excludeDrawn.value) drawnList.value.push(winner)
    }
  }, 50)
}

const reset = () => {
  drawnList.value = []
  currentName.value = '準備抽籤'
}
</script>

<template>
  <div class="card">
    <h2>🎲 隨機抽籤機</h2>
    <div class="picker-display">
      <h1 :class="{'drawing': isDrawing}">{{ currentName }}</h1>
    </div>
    
    <div class="controls">
      <button @click="startDraw" :disabled="isDrawing" class="btn primary">開始抽籤</button>
      <label>
        <input type="checkbox" v-model="excludeDrawn"> 抽中後排除 (不重複)
      </label>
    </div>

    <div class="settings">
      <div class="list-section">
        <div class="generator-controls">
          <input type="number" v-model="seatCount" min="1" placeholder="尾數" class="seat-input" title="輸入尾數快速產生座號" />
          <button @click="generateSeats" class="btn outline">快速產生座號</button>
        </div>
        <textarea v-model="rawList" rows="5" placeholder="輸入名單，每行一個名字"></textarea>
      </div>
      <div class="drawn-section">
        <div class="drawn-list-container">
          <label>已抽出名單：</label>
          <select v-if="drawnList.length > 0" class="drawn-select">
            <option disabled selected>查看抽籤紀錄 (共 {{ drawnList.length }} 筆)</option>
            <option v-for="(name, index) in drawnList" :key="index" value="">{{ index + 1 }}. {{ name }}</option>
          </select>
          <span v-else class="empty-text">無紀錄</span>
        </div>
        <button @click="reset" class="btn secondary">重置抽籤紀錄</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card { background: #111827; padding: 20px; border-radius: 12px; box-shadow: 0 0 20px rgba(0,0,0,0.5); border: 1px solid #1f2937; }
.picker-display { height: 200px; display: flex; align-items: center; justify-content: center; background: #1f2937; border-radius: 8px; margin-bottom: 20px; overflow: hidden; border: 1px solid #374151; box-shadow: inset 0 0 20px rgba(0,0,0,0.6); }
.picker-display h1 { font-size: 3rem; color: #38bdf8; transition: transform 0.1s; text-shadow: 0 0 15px rgba(56, 189, 248, 0.6); }
.drawing { 
  color: #ffb020 !important;
  text-shadow: 0 0 20px rgba(255, 176, 32, 0.8) !important;
  animation: roll-effect 0.08s infinite linear; 
}
@keyframes roll-effect {
  0% { transform: translateY(-20px) scale(1.1); opacity: 0.6; }
  50% { transform: translateY(0px) scale(1.2); opacity: 1; }
  100% { transform: translateY(20px) scale(1.1); opacity: 0.6; }
}
.controls { display: flex; gap: 15px; align-items: center; margin-bottom: 20px; }
.btn { padding: 10px 20px; border: none; border-radius: 6px; font-size: 16px; cursor: pointer; transition: all 0.3s; text-shadow: 0 0 5px currentColor; }
.btn.primary { background: rgba(14, 165, 233, 0.2); color: #38bdf8; border: 1px solid #38bdf8; box-shadow: 0 0 10px rgba(56, 189, 248, 0.3); }
.btn.primary:hover:not(:disabled) { background: #0ea5e9; color: white; box-shadow: 0 0 20px rgba(14, 165, 233, 0.6); }
.btn.primary:disabled { border-color: #475569; color: #64748b; box-shadow: none; cursor: not-allowed; }
.btn.secondary { background: #1e293b; color: #cbd5e1; border: 1px solid #475569; }
.btn.secondary:hover { background: #334155; border-color: #94a3b8; }
.btn.outline { background: transparent; border: 1px solid #475569; color: #cbd5e1; }
.btn.outline:hover { border-color: #38bdf8; color: #38bdf8; box-shadow: inset 0 0 10px rgba(56,189,248,0.2); }
.settings { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
textarea { width: 100%; box-sizing: border-box; padding: 10px; background: #1f2937; color: #e2e8f0; border: 1px solid #374151; border-radius: 6px; resize: vertical; flex: 1; outline: none; transition: 0.3s; }
textarea:focus { border-color: #38bdf8; box-shadow: 0 0 10px rgba(56,189,248,0.3); }

.generator-controls { display: flex; gap: 10px; margin-bottom: 10px; }
.seat-input { width: 80px; padding: 8px; background: #1f2937; color: #e2e8f0; border: 1px solid #374151; border-radius: 6px; font-size: 16px; outline: none; transition: 0.3s; }
.seat-input:focus { border-color: #38bdf8; box-shadow: 0 0 10px rgba(56,189,248,0.3); }
.list-section, .drawn-section { display: flex; flex-direction: column; }
.drawn-list-container { margin-bottom: 20px; }
.drawn-select { width: 100%; padding: 10px; border: 1px solid #374151; border-radius: 6px; margin-top: 5px; background: #1f2937; color: #e2e8f0; font-size: 16px; cursor: pointer; outline: none; transition: 0.3s; }
.drawn-select:focus { border-color: #38bdf8; box-shadow: 0 0 10px rgba(56,189,248,0.3); }
.empty-text { display: inline-block; margin-left: 10px; color: #64748b; }

@media (max-width: 600px) {
  .settings {
    grid-template-columns: 1fr;
  }
  .picker-display h1 { font-size: 2rem; }
  .controls { flex-direction: column; align-items: stretch; }
  .controls .btn { width: 100%; }
  .controls label { text-align: center; margin-top: 10px; display: block; }
  .generator-controls { flex-direction: column; }
  .seat-input { width: 100%; box-sizing: border-box; text-align: center; }
  .generator-controls .btn { width: 100%; }
}
</style>