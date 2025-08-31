<template>
  <div class="screen">
    <h2>AI와 게임</h2>
    <div class="settings-container">
      <h3>선공을 선택하세요:</h3>
      <div class="turn-buttons">
        <button @click="$emit('player-first')" class="turn-btn">
          플레이어 선공
        </button>
        <button @click="$emit('ai-first')" class="turn-btn">
          AI 선공
        </button>
      </div>
      <button @click="$emit('back')" class="back-btn">뒤로 가기</button>
    </div>
  </div>
</template>

<script setup>
defineEmits(['player-first', 'ai-first', 'back'])
</script>

<style scoped>
.screen {
  text-align: center;
}

h2 {
  color: #333;
  font-size: 2.5rem;
  margin-bottom: 30px;
}

h3 {
  color: #555;
  font-size: 1.5rem;
  margin-bottom: 20px;
}

.settings-container {
  max-width: 400px;
  margin: 0 auto;
}

.turn-buttons {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 30px;
}

.turn-btn {
  background: linear-gradient(45deg, #4CAF50, #45a049);
  color: white;
  border: none;
  padding: 15px 30px;
  font-size: 1.1rem;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.turn-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.back-btn {
  background: #666;
  color: white;
  border: none;
  padding: 10px 20px;
  font-size: 1rem;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.back-btn:hover {
  background: #555;
}

@media (max-width: 768px) {
  h2 {
    font-size: 1.8rem;
  }
}
</style> 