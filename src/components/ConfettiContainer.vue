<template>
  <div id="confetti-container">
    <div 
      v-for="confetti in confettiList" 
      :key="confetti.id"
      class="confetti"
      :style="confetti.style"
    ></div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const confettiList = ref([])
let confettiId = 0

const createConfetti = () => {
  confettiList.value = []
  
  for (let i = 0; i < 100; i++) {
    const confetti = {
      id: confettiId++,
      style: {
        left: Math.random() * 100 + '%',
        animationDelay: Math.random() * 2 + 's',
        animationDuration: (Math.random() * 2 + 2) + 's'
      }
    }
    confettiList.value.push(confetti)
  }
}

onMounted(() => {
  createConfetti()
})

onUnmounted(() => {
  confettiList.value = []
})
</script>

<style scoped>
#confetti-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 999;
}

.confetti {
  position: absolute;
  width: 10px;
  height: 10px;
  background: #ff6b6b;
  animation: confetti-fall 3s linear forwards;
}

.confetti:nth-child(2n) {
  background: #4ecdc4;
}

.confetti:nth-child(3n) {
  background: #45b7d1;
}

.confetti:nth-child(4n) {
  background: #96ceb4;
}

.confetti:nth-child(5n) {
  background: #feca57;
}

.confetti:nth-child(6n) {
  background: #ff9ff3;
}

.confetti:nth-child(7n) {
  background: #54a0ff;
}

.confetti:nth-child(8n) {
  background: #5f27cd;
}

@keyframes confetti-fall {
  0% {
    transform: translateY(-10px) rotate(0deg);
    opacity: 1;
  }
  100% {
    transform: translateY(100vh) rotate(720deg);
    opacity: 0;
  }
}
</style> 