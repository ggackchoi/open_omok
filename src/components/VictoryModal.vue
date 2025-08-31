<template>
  <div class="modal">
    <div class="modal-content">
      <div class="modal-header">
        <h2>{{ modalTitle }}</h2>
      </div>
      <div class="modal-body">
        <p>{{ modalMessage }}</p>
        <div class="victory-buttons">
          <button @click="$emit('play-again')" class="modal-btn primary">
            다시 게임
          </button>
          <button @click="$emit('new-game')" class="modal-btn secondary">
            새 게임
          </button>
          <button @click="$emit('close')" class="modal-btn secondary">
            닫기
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

// Props
const props = defineProps({
  winner: Number,
  isDraw: Boolean
})

// Emits
defineEmits(['play-again', 'new-game', 'close'])

// 계산된 속성들
const modalTitle = computed(() => {
  if (props.isDraw) {
    return '🤝 무승부! 🤝'
  }
  const winnerText = props.winner === 1 ? '흑돌' : '백돌'
  return `🎉 ${winnerText} 승리! 🎉`
})

const modalMessage = computed(() => {
  if (props.isDraw) {
    return '게임이 무승부로 끝났습니다!'
  }
  const winnerText = props.winner === 1 ? '흑돌' : '백돌'
  return `${winnerText}이 승리했습니다! 축하합니다!`
})
</script>

<style scoped>
.modal {
  position: fixed;
  z-index: 1000;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(5px);
  animation: fadeIn 0.3s ease-in-out;
}

.modal-content {
  background: linear-gradient(135deg, #fff 0%, #f8f9fa 100%);
  margin: 15% auto;
  padding: 0;
  border-radius: 20px;
  width: 90%;
  max-width: 500px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: slideIn 0.4s ease-out;
  overflow: hidden;
}

.modal-header {
  background: linear-gradient(45deg, #667eea, #764ba2);
  color: white;
  padding: 30px;
  text-align: center;
}

.modal-header h2 {
  margin: 0;
  font-size: 2.5rem;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

.modal-body {
  padding: 40px;
  text-align: center;
}

.modal-body p {
  font-size: 1.3rem;
  color: #333;
  margin-bottom: 30px;
}

.victory-buttons {
  display: flex;
  flex-direction: column;
  gap: 15px;
  max-width: 300px;
  margin: 0 auto;
}

.modal-btn {
  border: none;
  padding: 15px 30px;
  font-size: 1.1rem;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: bold;
}

.modal-btn.primary {
  background: linear-gradient(45deg, #4CAF50, #45a049);
  color: white;
  box-shadow: 0 5px 15px rgba(76, 175, 80, 0.3);
}

.modal-btn.primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(76, 175, 80, 0.4);
}

.modal-btn.secondary {
  background: linear-gradient(45deg, #667eea, #764ba2);
  color: white;
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.3);
}

.modal-btn.secondary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideIn {
  from {
    transform: translateY(-50px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@media (max-width: 768px) {
  .modal-content {
    margin: 10% auto;
    width: 95%;
  }
  
  .modal-header h2 {
    font-size: 2rem;
  }
  
  .modal-body {
    padding: 30px 20px;
  }
  
  .victory-buttons {
    flex-direction: column;
  }
}
</style> 