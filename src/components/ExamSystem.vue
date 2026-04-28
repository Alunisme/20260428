<script setup>
import { ref, computed } from 'vue'
import questionsData from './questions.json'

// 直接從同層資料夾匯入題庫 (Vite 支援直接解析 JSON)
const questions = ref(questionsData)

const userAnswers = ref({})
const submitted = ref(false)
const score = ref(0)

// 新增：測驗狀態與學生資料
const isStarted = ref(false)
const isSubmitting = ref(false)
const studentInfo = ref({
  name: '',
  seatNumber: '',
  studentId: ''
})

// 檢查是否可開始作答
const canStart = computed(() => {
  return studentInfo.value.name.trim() && 
         String(studentInfo.value.seatNumber).trim() && 
         studentInfo.value.studentId.trim()
})

// 初始化作答資料，確保複選題綁定為陣列
const initAnswers = () => {
  const initial = {}
  questions.value.forEach(q => {
    if (q.type === 'multiple') {
      initial[q.id] = [] // 複選題必須是空陣列，否則 Vue 會當成布林值引發全選 Bug
    } else if (q.type === 'fill') {
      initial[q.id] = ''
    } else {
      initial[q.id] = null
    }
  })
  userAnswers.value = initial
}

const startExam = () => {
  if (canStart.value) {
    initAnswers()
    isStarted.value = true
  }
}

const retakeExam = () => {
  initAnswers()
  submitted.value = false
  score.value = 0
}

// 判斷單題是否正確
const isCorrect = (q) => {
  const uAns = userAnswers.value[q.id]
  if (q.type === 'multiple') {
    return Array.isArray(uAns) && uAns.length === q.answer.length && uAns.every(val => q.answer.includes(val))
  }
  if (q.type === 'fill') {
    return String(uAns || '').trim().toLowerCase() === String(q.answer).toLowerCase()
  }
  return uAns === q.answer
}

// 取得解答文字
const getAnswerText = (q) => {
  if (q.type === 'multiple') return q.answer.map(i => q.options[i]).join(', ')
  if (q.type === 'fill') return q.answer
  return q.options[q.answer]
}

// 檢查是否所有題目都已作答
const isAllAnswered = computed(() => {
  return questions.value.length > 0 && questions.value.every(q => {
    const ans = userAnswers.value[q.id]
    if (ans === undefined || ans === null) return false
    if (q.type === 'multiple' && Array.isArray(ans) && ans.length === 0) return false
    if (q.type === 'fill' && String(ans).trim() === '') return false
    return true
  })
})

const submitExam = async () => {
  let correctCount = 0
  
  questions.value.forEach((q) => {
    if (isCorrect(q)) correctCount++
  })
  
  score.value = Math.round((correctCount / questions.value.length) * 100)
  submitted.value = true
  isSubmitting.value = true

  // 傳送資料至 Google Sheets
  const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbyniJl6Eb2dD6lH6GSQth5XQkVN1QTifLwViJ3nKY-LwtYaguAlg6jRWwfglEB_GAYWOQ/exec' // 💡 替換為您的 Apps Script URL
  
  try {
    await fetch(GOOGLE_SCRIPT_URL, {
      method: 'POST',
      mode: 'no-cors', // 避免跨網域 CORS 問題
      headers: {
        'Content-Type': 'text/plain;charset=utf-8',
      },
      body: JSON.stringify({
        name: studentInfo.value.name,
        seatNumber: studentInfo.value.seatNumber,
        studentId: studentInfo.value.studentId,
        score: score.value,
        timestamp: new Date().toLocaleString()
      })
    })
  } catch (error) {
    console.error('成績上傳失敗:', error)
  }
  
  isSubmitting.value = false
}
</script>

<template>
  <div class="card exam-container">
    <div class="exam-header">
      <h2>📝 課堂即時測驗</h2>
      <a href="https://docs.google.com/spreadsheets/d/1KortoSBMhN63lo6muTODh5ooLQgf8Pvyfpr9drN9h6o/edit?usp=sharing" target="_blank" rel="noopener noreferrer" class="btn outline sheet-link-btn">
        📊 查看成績總表
      </a>
    </div>

    <!-- 學生資料填寫區 -->
    <div v-if="!isStarted" class="student-info-form">
      <div class="info-box">
        <h3>📋 測驗前請先填寫資料</h3>
        <div class="form-group">
          <label>姓名</label>
          <input v-model="studentInfo.name" type="text" placeholder="請輸入姓名" />
        </div>
        <div class="form-group">
          <label>座號</label>
          <input v-model="studentInfo.seatNumber" type="number" min="1" placeholder="請輸入座號" />
        </div>
        <div class="form-group">
          <label>學號</label>
          <input v-model="studentInfo.studentId" type="text" placeholder="請輸入學號" />
        </div>
        <button @click="startExam" :disabled="!canStart" class="btn primary start-btn">進入測驗</button>
      </div>
    </div>

    <!-- 測驗區 -->
    <div v-else class="exam-content">
      <div v-if="submitted" class="result-box">
        <h3>測驗結果：{{ score }} 分</h3>
        <p v-if="score === 100">🎉 太棒了！全對！</p>
        <p v-else>💡 看看下面解析，再接再厲！</p>
        <button @click="retakeExam" class="btn outline mt-3">🔄 重新作答</button>
      </div>

      <div v-for="(q, qIndex) in questions" :key="q.id" class="question-block">
        <h4>Q{{ qIndex + 1 }}: {{ q.text }} 
          <span class="badge">{{ q.type === 'multiple' ? '複選' : q.type === 'fill' ? '填充' : q.type === 'boolean' ? '是非' : '單選' }}</span>
        </h4>
        
        <div class="options">
          <template v-if="q.type === 'fill'">
            <input type="text" v-model="userAnswers[q.id]" :disabled="submitted" class="fill-in-input" placeholder="請輸入答案" />
          </template>
          <template v-else>
            <label v-for="(opt, optIndex) in q.options" :key="optIndex" class="option-label">
              <input 
                v-if="q.type === 'multiple'" 
                type="checkbox" 
                :value="optIndex" 
                v-model="userAnswers[q.id]"
                :disabled="submitted"
              >
              <input 
                v-else 
                type="radio" 
                :name="'q_' + q.id" 
                :value="optIndex" 
                v-model="userAnswers[q.id]"
                :disabled="submitted"
              >
              {{ opt }}
            </label>
          </template>
        </div>

        <transition name="fade">
          <div v-if="submitted" class="explanation" :class="{ 'correct': isCorrect(q) }">
            <strong>解答：</strong> {{ getAnswerText(q) }}<br>
            <p class="mt-2">{{ q.explanation }}</p>
          </div>
        </transition>
      </div>

      <button 
        v-if="!submitted" 
        @click="submitExam" 
        class="btn primary submit-btn"
        :disabled="!isAllAnswered || isSubmitting"
      >
        {{ isSubmitting ? '⏳ 成績上傳中...' : (isAllAnswered ? '交卷並看結果' : '📝 請完成所有題目後交卷') }}
      </button>
    </div>
  </div>
</template>

<style scoped>
.card { background: #111827; padding: 30px; border-radius: 12px; box-shadow: 0 0 20px rgba(0,0,0,0.5); border: 1px solid #1f2937; }

.exam-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  /* The following styles override the global h2 styles from App.vue */
  border-bottom: 1px solid #334155;
  padding-bottom: 15px;
  margin-bottom: 25px;
}
.exam-header h2 {
  margin: 0;
  padding: 0;
  border-bottom: none;
  text-align: left;
}
.info-box { background: #1f2937; padding: 30px; border-radius: 8px; max-width: 400px; margin: 0 auto; text-align: center; border: 1px solid #374151; box-shadow: 0 0 15px rgba(0,0,0,0.4); }
.form-group { margin-bottom: 15px; text-align: left; }
.form-group label { display: block; margin-bottom: 5px; font-weight: bold; color: #94a3b8; }
.form-group input { width: 100%; box-sizing: border-box; padding: 10px; background: #111827; color: #fff; border: 1px solid #374151; border-radius: 6px; font-size: 1rem; outline: none; transition: 0.3s; }
.form-group input:focus { border-color: #38bdf8; box-shadow: 0 0 10px rgba(56, 189, 248, 0.3); }
.start-btn { width: 100%; margin-top: 15px; padding: 12px; font-size: 1.1rem; background: rgba(14, 165, 233, 0.2); color: #38bdf8; border: 1px solid #38bdf8; box-shadow: 0 0 10px rgba(14, 165, 233, 0.2); transition: 0.3s; cursor: pointer; border-radius: 8px; font-weight: bold; }
.start-btn:hover:not(:disabled) { background: #0ea5e9; color: white; box-shadow: 0 0 20px rgba(14, 165, 233, 0.6); }
.start-btn:disabled { background: transparent; color: #475569; border-color: #475569; box-shadow: none; cursor: not-allowed; }
.btn.outline { background: transparent; border: 1px solid #475569; color: #cbd5e1; padding: 8px 16px; border-radius: 6px; cursor: pointer; font-weight: bold; transition: 0.3s; }
.btn.outline:hover { border-color: #38bdf8; color: #38bdf8; box-shadow: inset 0 0 10px rgba(56,189,248,0.2); }
.sheet-link-btn {
  padding: 6px 12px;
  font-size: 0.9rem;
}
.mt-3 { margin-top: 15px; }
.result-box { background: rgba(14, 165, 233, 0.1); color: #38bdf8; padding: 20px; border-radius: 8px; text-align: center; margin-bottom: 20px; border: 2px dashed #0ea5e9; text-shadow: 0 0 10px rgba(14,165,233,0.3); }
.question-block { margin-bottom: 30px; padding-bottom: 20px; border-bottom: 1px solid #334155; }
.badge { font-size: 0.8rem; background: #1e293b; padding: 4px 8px; border-radius: 12px; color: #94a3b8; margin-left: 10px; vertical-align: middle; border: 1px solid #334155; }
.options { display: flex; flex-direction: column; gap: 10px; margin-top: 15px; }
.option-label { display: flex; align-items: center; gap: 10px; cursor: pointer; padding: 10px; border-radius: 6px; transition: all 0.3s; background: #1f2937; border: 1px solid transparent; }
.option-label:hover { background: #334155; border-color: #475569; }
.fill-in-input { width: 100%; box-sizing: border-box; padding: 12px; background: #111827; color: #fff; border: 1px solid #374151; border-radius: 6px; font-size: 1.1rem; outline: none; transition: 0.3s; }
.fill-in-input:focus { border-color: #38bdf8; box-shadow: 0 0 10px rgba(56, 189, 248, 0.3); }
.explanation { margin-top: 15px; padding: 15px; background: rgba(239, 68, 68, 0.1); border-left: 4px solid #ef4444; border-radius: 4px; font-size: 0.95rem; color: #fca5a5; }
.explanation.correct { background: rgba(16, 185, 129, 0.1); border-left-color: #10b981; color: #6ee7b7; }
.submit-btn { width: 100%; padding: 15px; font-size: 1.2rem; background: rgba(14, 165, 233, 0.2); color: #38bdf8; border: 1px solid #38bdf8; box-shadow: 0 0 10px rgba(14, 165, 233, 0.2); border-radius: 8px; cursor: pointer; font-weight: bold; transition: 0.3s; text-shadow: 0 0 5px currentColor; }
.submit-btn:hover:not(:disabled) { background: #0ea5e9; color: white; box-shadow: 0 0 20px rgba(14, 165, 233, 0.6); }
.submit-btn:disabled { background: transparent; color: #475569; border-color: #475569; box-shadow: none; cursor: not-allowed; }
.mt-2 { margin-top: 8px; }

@media (max-width: 600px) {
  .card { padding: 15px; }
  .info-box { padding: 20px 15px; }
  .option-label { padding: 12px; font-size: 1.1rem; }
  .exam-header { flex-direction: column; gap: 15px; align-items: stretch; }
  .exam-header h2 { text-align: center; }
  .sheet-link-btn { text-align: center; }
}
</style>