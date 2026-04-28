<script setup>
import { ref, computed, watch, onMounted } from 'vue'

const groups = ref([
  { id: 1, name: '第一組', score: 0 },
  { id: 2, name: '第二組', score: 0 },
  { id: 3, name: '第三組', score: 0 }
])

const newGroupName = ref('')

// 讀取 Local Storage
onMounted(() => {
  const saved = localStorage.getItem('class_scores')
  if (saved) {
    groups.value = JSON.parse(saved)
  }
})

// 即時儲存至 Local Storage
watch(groups, (newVal) => {
  localStorage.setItem('class_scores', JSON.stringify(newVal))
}, { deep: true })

// 即時排序
const sortedGroups = computed(() => {
  return [...groups.value].sort((a, b) => b.score - a.score)
})

const addGroup = () => {
  if (newGroupName.value.trim()) {
    groups.value.push({
      id: Date.now(),
      name: newGroupName.value.trim(),
      score: 0
    })
    newGroupName.value = ''
  }
}

const updateScore = (group, points) => {
  group.score += points
}

const removeGroup = (id) => {
  if (confirm('確定要刪除此組別嗎？')) {
    groups.value = groups.value.filter(g => g.id !== id)
  }
}
</script>

<template>
  <div class="card">
    <h2>🏆 小組競賽記分板</h2>
    
    <div class="add-group">
      <input v-model="newGroupName" placeholder="新組別名稱" @keyup.enter="addGroup" />
      <button @click="addGroup" class="btn primary">新增組別</button>
    </div>

    <div class="scoreboard">
      <transition-group name="list" tag="div">
        <div v-for="(group, index) in sortedGroups" :key="group.id" class="group-row">
          <div class="rank">#{{ index + 1 }}</div>
          <div class="name">{{ group.name }}</div>
          <div class="score">
            <transition name="pop" mode="out-in">
              <span :key="group.score" class="score-val">{{ group.score }}</span>
            </transition>
            <span class="unit">分</span>
          </div>
          <div class="actions">
            <button @click="removeGroup(group.id)" class="btn score-btn danger">刪除</button>
            <button @click="updateScore(group, 5)" class="btn score-btn">+5</button>
            <button @click="updateScore(group, 1)" class="btn score-btn">+1</button>
            <button @click="updateScore(group, -1)" class="btn score-btn warn">-1</button>
            <button @click="group.score = 0" class="btn score-btn reset">歸零</button>
          </div>
        </div>
      </transition-group>
    </div>
  </div>
</template>

<style scoped>
.card { background: #111827; padding: 20px; border-radius: 12px; box-shadow: 0 0 20px rgba(0,0,0,0.5); border: 1px solid #1f2937; }
.add-group { display: flex; gap: 10px; margin-bottom: 20px; }
.add-group input { flex: 1; padding: 10px; background: #1f2937; color: #fff; border: 1px solid #374151; border-radius: 6px; outline: none; transition: 0.3s; }
.add-group input:focus { border-color: #10b981; box-shadow: 0 0 10px rgba(16,185,129,0.3); }
.btn { padding: 10px 20px; border: none; border-radius: 6px; cursor: pointer; font-weight: bold; transition: all 0.3s; }
.btn.primary { background: rgba(16, 185, 129, 0.2); color: #10b981; border: 1px solid #10b981; text-shadow: 0 0 5px currentColor; box-shadow: 0 0 10px rgba(16,185,129,0.2); }
.btn.primary:hover { background: #10b981; color: white; box-shadow: 0 0 20px rgba(16,185,129,0.6); }
.score-btn { padding: 6px 12px; background: #1e293b; color: #cbd5e1; border: 1px solid #334155; }
.score-btn:hover { background: #334155; border-color: #94a3b8; }
.score-btn.warn { background: rgba(245, 158, 11, 0.1); color: #f59e0b; border: 1px solid #f59e0b; }
.score-btn.warn:hover { background: #f59e0b; color: white; box-shadow: 0 0 10px rgba(245,158,11,0.5); }
.score-btn.reset { background: transparent; color: #64748b; border: 1px solid #475569; }
.score-btn.reset:hover { border-color: #94a3b8; color: #e2e8f0; }
.score-btn.danger { background: rgba(239, 68, 68, 0.1); color: #ef4444; border: 1px solid #ef4444; }
.score-btn.danger:hover { background: #ef4444; color: white; box-shadow: 0 0 10px rgba(239,68,68,0.5); }

.scoreboard { display: flex; flex-direction: column; gap: 10px; }
.group-row { display: flex; align-items: center; padding: 15px; background: #1f2937; border-radius: 8px; border-left: 4px solid #38bdf8; box-shadow: 0 4px 6px rgba(0,0,0,0.3); transition: transform 0.2s; }
.group-row:hover { transform: scale(1.01); box-shadow: 0 0 15px rgba(56, 189, 248, 0.2); }
.rank { font-size: 1.2rem; font-weight: bold; color: #64748b; width: 50px; }
.name { flex: 1; font-size: 1.2rem; font-weight: bold; }
.score { font-size: 1.8rem; font-weight: bold; color: #38bdf8; width: 120px; text-align: center; display: flex; justify-content: center; align-items: baseline; gap: 5px; text-shadow: 0 0 10px rgba(56,189,248,0.5); }
.score-val { display: inline-block; min-width: 40px; }
.unit { font-size: 1.2rem; color: #94a3b8; text-shadow: none; }
.actions { display: flex; gap: 5px; }

/* Vue Transition Group 效果 */
.list-move, /* 讓移動有動畫 */
.list-enter-active, .list-leave-active { transition: all 0.4s cubic-bezier(0.25, 0.8, 0.25, 1); }
.list-enter-from, .list-leave-to { opacity: 0; transform: translateX(30px); }
.list-leave-active { position: absolute; }

/* 分數變動的縮放感 */
.pop-enter-active {
  animation: pop-in 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
.pop-leave-active { display: none; } /* 直接隱藏舊數字，讓新數字瞬間放大 */
@keyframes pop-in {
  0% { transform: scale(0.3); opacity: 0; color: #10b981; }
  50% { transform: scale(1.4); color: #10b981; text-shadow: 0 0 20px #10b981; }
  100% { transform: scale(1); color: #38bdf8; }
}

@media (max-width: 600px) {
  .group-row { flex-wrap: wrap; padding: 10px; }
  .rank { width: 40px; font-size: 1rem; }
  .name { font-size: 1rem; }
  .score { font-size: 1.4rem; width: 100px; }
  .actions { width: 100%; justify-content: space-between; margin-top: 10px; }
  .score-btn { flex: 1; padding: 8px 0; font-size: 0.9rem; text-align: center; }
  .add-group { flex-direction: column; }
  .add-group .btn { width: 100%; }
}
</style>