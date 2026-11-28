<template>
  <div class="game-wrapper">
    <!-- 스크린 리더 상태 발표 (a11y) -->
    <div class="sr-only" role="status" aria-live="polite">{{ srAnnouncement }}</div>
    <header class="game-header">
      <div class="header-left"><span class="level-badge">Round {{ round }}</span></div>
      <div class="header-center">
        <div class="timer" :class="{ urgent: timeLeft <= 10 }">
          <svg viewBox="0 0 40 40" class="timer-ring">
            <circle cx="20" cy="20" r="17" fill="none" stroke="#eee" stroke-width="3" />
            <circle cx="20" cy="20" r="17" fill="none"
              :stroke="timeLeft <= 10 ? '#ef4444' : '#4D9BC6'"
              stroke-width="3"
              stroke-linecap="round"
              :stroke-dasharray="timerCircumference"
              :stroke-dashoffset="timerCircumference * (1 - timeLeft / timeLimit)"
              style="transition: stroke-dashoffset 0.25s linear;"
              transform="rotate(-90 20 20)"
            />
          </svg>
          <span class="timer-text">{{ timeLeft }}s</span>
        </div>
      </div>
      <div class="header-right">
        <span class="best-score">🏆 {{ bestScore }}</span>
      </div>
    </header>

    <main class="game-main">
      <div class="color-question">
        <div class="color-word" :style="{ color: displayColor }">{{ displayText }}</div>
        <div class="color-hint">글자의 <strong>색상</strong>을 선택하세요!</div>
      </div>
      <div class="color-options">
        <button
          v-for="(opt, i) in options"
          :key="i"
          class="color-btn"
          :style="{ background: opt.hex }"
          :aria-label="opt.name"
          @click="selectAnswer(opt)"
        >
          <span v-if="showLabels" class="color-label">{{ opt.name }}</span>
        </button>
      </div>
      <Transition name="pop">
        <div v-if="feedback" class="feedback" :class="feedback">{{ feedback === 'correct' ? '✅ 정답!' : '❌ 틀림!' }}</div>
      </Transition>
      <div v-if="gameState === 'idle'" class="intro-overlay" @click="startGame">
        <div class="intro-title">컬러 매치</div>
        <p class="intro-desc">글자의 의미가 아니라 <strong>글자의 색상</strong>을 보고 같은 색 버튼을 누르세요.
          연속 정답 시 콤보 보너스가 붙습니다.</p>
        <p class="intro-tap">탭하여 시작</p>
      </div>
    </main>

    <footer class="game-footer">
      <div class="score-display">
        <span class="score-label">SCORE</span>
        <span class="score-value">{{ score }}</span>
      </div>
      <div class="combo" v-if="combo > 1">🔥 x{{ combo }}</div>
      <button v-if="gameState === 'idle'" class="btn-start" @click="startGame">시작!</button>
      <button v-if="gameState === 'done'" class="btn-start" @click="startGame">다시하기</button>
      <button v-if="gameState === 'done'" class="btn-share" @click="$emit('share')">📤 공유</button>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { addScore, getBestScore } from '../lib/leaderboard'
import { shuffle } from '../lib/utils'
import { hapticSuccess, hapticTick, haptic } from '../lib/haptics'

const emit = defineEmits(['score', 'share'])

const srAnnouncement = computed(() => {
  if (gameState.value === 'done') return `게임 종료. 최종 점수 ${score.value}점.`
  if (gameState.value === 'playing') return `${round.value}라운드 진행 중. 점수 ${score.value}점.`
  return '컬러 매치 게임. 시작 버튼을 눌러 플레이하세요.'
})

const COLORS = [
  { name: '빨강', hex: '#DC2626' },
  { name: '파랑', hex: '#2563EB' },
  { name: '초록', hex: '#16A34A' },
  { name: '노랑', hex: '#EAB308' },
  { name: '보라', hex: '#7C3AED' },
  { name: '주황', hex: '#EA580C' },
]

const gameState = ref('idle')
const round = ref(0)
const score = ref(0)
const combo = ref(0)
const timeLeft = ref(30)
const timeLimit = ref(30)
const feedback = ref(null)
const bestScore = ref(getBestScore('color-match'))
const timerCircumference = 2 * Math.PI * 17

const displayText = ref('')
const displayColor = ref('')
const correctHex = ref('')
const options = ref([])
const showLabels = computed(() => round.value < 12)

let timerInterval = null
let gameStartTime = 0
let feedbackTimeout = null
let hiddenAt = 0

// 탭 숨김(앱 전환) 시 타이머 보정 — 숨겨진 동안 시간이 흘러 손해 보지 않도록 시작 시각을 뒤로 밀기
function handleVisibility() {
  if (document.hidden) {
    hiddenAt = Date.now()
  } else {
    const gap = Date.now() - hiddenAt
    if (gap > 0 && hiddenAt > 0 && gameState.value === 'playing') {
      gameStartTime += gap
    }
    hiddenAt = 0
  }
}

// 데스크톱 키보드 지원 — 1~4번 키로 답 선택, Enter/Space로 시작·재시작
function onKeydown(e) {
  if (gameState.value !== 'playing') {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault()
      startGame()
    }
    return
  }
  const idx = ['1', '2', '3', '4'].indexOf(e.key)
  if (idx >= 0 && options.value[idx]) selectAnswer(options.value[idx])
}
onMounted(() => {
  document.addEventListener('keydown', onKeydown)
  document.addEventListener('visibilitychange', handleVisibility)
})

function generateRound() {
  const textColor = COLORS[Math.floor(Math.random() * COLORS.length)]
  let textWord
  do {
    textWord = COLORS[Math.floor(Math.random() * COLORS.length)]
  } while (textWord.name === textColor.name)

  displayText.value = textWord.name
  displayColor.value = textColor.hex
  correctHex.value = textColor.hex

  // 보기 생성: 정답 + 3개 오답 (Fisher-Yates 셔플)
  const wrongColors = COLORS.filter(c => c.hex !== textColor.hex)
  const shuffledWrong = shuffle(wrongColors).slice(0, 3)
  options.value = shuffle([...shuffledWrong, textColor])
}

function startGame() {
  gameState.value = 'playing'
  score.value = 0
  combo.value = 0
  round.value = 0
  timeLeft.value = 30
  timeLimit.value = 30

  clearInterval(timerInterval)
  gameStartTime = Date.now()
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - gameStartTime) / 1000)
    timeLeft.value = Math.max(0, timeLimit.value - elapsed)
    if (timeLeft.value <= 0) endGame()
  }, 250)

  nextRound()
}

function nextRound() {
  feedback.value = null
  round.value++
  generateRound()
}

function selectAnswer(opt) {
  if (gameState.value !== 'playing') return
  if (feedback.value) return // 피드백 표시 중 중복 클릭 방지
  hapticTick()

  if (opt.hex === correctHex.value) {
    combo.value++
    score.value += 10 * combo.value
    feedback.value = 'correct'
    haptic([10, 30, 10]) // 정답 햅틱 패턴
    // 콤보 5의 배수마다 5초 연장 (트렌드: 인터미턴트 리워드)
    if (combo.value > 0 && combo.value % 5 === 0) {
      timeLeft.value += 5
      timeLimit.value += 5
    }
  } else {
    combo.value = 0
    feedback.value = 'wrong'
  }

  clearTimeout(feedbackTimeout)
  // 정답은 짧은 피드백으로 빠른 템포 유지, 오답은 실수 인지 시간 확보
  const delay = opt.hex === correctHex.value ? 250 : 450
  feedbackTimeout = setTimeout(() => {
    feedback.value = null
    if (gameState.value === 'playing') nextRound()
  }, delay)
}

function endGame() {
  clearInterval(timerInterval)
  timerInterval = null
  clearTimeout(feedbackTimeout)
  gameState.value = 'done'
  hapticSuccess()
  feedback.value = null
  addScore({ gameId: 'color-match', score: score.value, name: '나', detail: `${round.value}rounds` })
  if (score.value > bestScore.value) bestScore.value = score.value
  emit('score', { score: score.value, detail: { rounds: round.value } })
}

onUnmounted(() => {
  clearInterval(timerInterval)
  clearTimeout(feedbackTimeout)
  document.removeEventListener('keydown', onKeydown)
  document.removeEventListener('visibilitychange', handleVisibility)
})
</script>

<style scoped>
.game-wrapper { display: flex; flex-direction: column; height: 100%; user-select: none; -webkit-user-select: none; touch-action: none; overscroll-behavior: none; -webkit-tap-highlight-color: transparent; }
.game-header { display: flex; justify-content: space-between; align-items: center; padding: 12px 20px; border-bottom: 1px solid #eee; flex-shrink: 0; }
.header-left { display: flex; align-items: center; gap: 10px; }
.level-badge { background: #1B355A; color: #fff; font-size: 12px; font-weight: 700; padding: 4px 10px; border-radius: 12px; }
.timer { position: relative; width: 40px; height: 40px; display: flex; align-items: center; justify-content: center; }
.timer-ring { position: absolute; width: 40px; height: 40px; }
.timer-text { font-size: 13px; font-weight: 700; color: #333; }
.timer.urgent .timer-text { color: #ef4444; animation: pulse-urgent 0.6s ease-in-out infinite; }
@keyframes pulse-urgent {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.15); }
}
@media (prefers-reduced-motion: reduce) {
  .timer.urgent .timer-text { animation: none; }
}
.best-score { font-size: 13px; color: #666; }
.game-main { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 20px; position: relative; }
.color-question { text-align: center; margin-bottom: 32px; }
.color-word { font-size: 48px; font-weight: 700; margin-bottom: 12px; }
.color-hint { font-size: 14px; color: #888; }
.color-options { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; width: 100%; max-width: 320px; }
.color-btn { aspect-ratio: 1.6; border: none; border-radius: 16px; cursor: pointer; transition: transform 0.1s; box-shadow: 0 2px 8px rgba(0,0,0,0.1); display: flex; align-items: flex-end; justify-content: center; padding-bottom: 8px; }
.color-label { font-size: 12px; font-weight: 700; color: rgba(255,255,255,0.85); text-shadow: 0 1px 3px rgba(0,0,0,0.3); }
.color-btn:active { transform: scale(0.92); }
.intro-overlay { position: absolute; inset: 0; background: rgba(255,255,255,0.92); z-index: 5; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; padding: 24px; border-radius: 12px; }
.intro-title { font-size: 28px; font-weight: 800; color: #4D9BC6; margin-bottom: 12px; }
.intro-desc { font-size: 14px; color: #555; line-height: 1.6; }
.intro-tap { margin-top: 16px; font-size: 13px; font-weight: 700; color: #4D9BC6; animation: tap-blink 1.4s ease-in-out infinite; }
@keyframes tap-blink { 0%, 100% { opacity: 1; } 50% { opacity: 0.35; } }
@media (prefers-reduced-motion: reduce) { .intro-tap { animation: none; } }
.feedback { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); font-size: 32px; font-weight: 700; z-index: 10; }
.feedback.correct { color: #16A34A; }
.feedback.wrong { color: #DC2626; }
.game-footer { display: flex; justify-content: space-between; align-items: center; padding: 16px 20px; border-top: 1px solid #eee; flex-shrink: 0; gap: 8px; }
.score-display { display: flex; flex-direction: column; }
.score-label { font-size: 11px; color: #999; font-weight: 600; letter-spacing: 1px; }
.score-value { font-size: 24px; font-weight: 700; color: #1B355A; }
.combo { font-size: 16px; font-weight: 700; color: #DC2626; }
.btn-start { background: linear-gradient(135deg, #4D9BC6, #3A8AB5); color: #fff; border: none; padding: 12px 28px; border-radius: 14px; font-size: 15px; font-weight: 700; cursor: pointer; transition: transform 0.1s; box-shadow: 0 4px 12px rgba(77, 155, 198, 0.3); }
.btn-start:active { transform: scale(0.95); }
.btn-share { background: #1B355A; color: #fff; border: none; padding: 12px 20px; border-radius: 14px; font-size: 14px; font-weight: 600; cursor: pointer; transition: transform 0.1s; }
.btn-share:active { transform: scale(0.95); }
.pop-enter-active { transition: all 0.2s ease-out; }
.pop-leave-active { transition: all 0.15s ease-in; }
.pop-enter-from { transform: translate(-50%, -50%) scale(0.5); opacity: 0; }
.pop-leave-to { transform: translate(-50%, -50%) scale(1.2); opacity: 0; }
</style>
