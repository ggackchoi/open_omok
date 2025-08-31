<template>
  <div class="container">
    <!-- 게임 선택 화면 -->
    <GameSelection 
      v-if="currentScreen === 'selection'"
      @start-ai-game="showAISettings"
      @start-friend-game="startGame('friend')"
    />

    <!-- AI 게임 설정 화면 -->
    <AISettings 
      v-if="currentScreen === 'ai-settings'"
      @player-first="startGame('ai', false)"
      @ai-first="startGame('ai', true)"
      @back="currentScreen = 'selection'"
    />

    <!-- 게임 화면 -->
    <GameScreen 
      v-if="currentScreen === 'game'"
      :game-mode="gameMode"
      :ai-first="aiFirst"
      @restart="restartGame"
      @home="currentScreen = 'selection'"
    />

    <!-- 승리 모달 -->
    <VictoryModal 
      v-if="showModal"
      :winner="winner"
      :is-draw="isDraw"
      @play-again="handlePlayAgain"
      @new-game="handleNewGame"
      @close="showModal = false"
    />

    <!-- 축포 효과 컨테이너 -->
    <ConfettiContainer v-if="showConfetti" />
  </div>
</template>

<script setup>
import { ref, provide } from 'vue'
import GameSelection from './components/GameSelection.vue'
import AISettings from './components/AISettings.vue'
import GameScreen from './components/GameScreen.vue'
import VictoryModal from './components/VictoryModal.vue'
import ConfettiContainer from './components/ConfettiContainer.vue'

// 반응형 상태
const currentScreen = ref('selection')
const gameMode = ref(null)
const aiFirst = ref(false)
const showModal = ref(false)
const showConfetti = ref(false)
const winner = ref(null)
const isDraw = ref(false)

// 메서드들
const showAISettings = () => {
  currentScreen.value = 'ai-settings'
}

const startGame = (mode, aiFirstParam = false) => {
  gameMode.value = mode
  aiFirst.value = aiFirstParam
  currentScreen.value = 'game'
}

const restartGame = () => {
  // 게임 재시작 로직은 GameScreen 컴포넌트에서 처리
}

const handlePlayAgain = () => {
  showModal.value = false
  showConfetti.value = false
  // 게임 재시작
}

const handleNewGame = () => {
  showModal.value = false
  showConfetti.value = false
  currentScreen.value = 'selection'
}

// 전역 이벤트 버스 (간단한 구현)
const eventBus = {
  listeners: {},
  emit(event, data) {
    if (this.listeners[event]) {
      this.listeners[event].forEach(callback => callback(data))
    }
  },
  on(event, callback) {
    if (!this.listeners[event]) {
      this.listeners[event] = []
    }
    this.listeners[event].push(callback)
  }
}

// 전역으로 이벤트 버스 제공
provide('eventBus', eventBus)

// 승리 이벤트 리스너
eventBus.on('victory', (data) => {
  winner.value = data.winner
  isDraw.value = data.isDraw
  showModal.value = true
  showConfetti.value = true
  
  // 3초 후 축포 효과 제거
  setTimeout(() => {
    showConfetti.value = false
  }, 3000)
})
</script>

<style scoped>
.container {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  padding: 40px;
  max-width: 800px;
  width: 100%;
}
</style> 