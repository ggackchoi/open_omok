<template>
  <div class="screen">
    <h1>오목 게임</h1>
    <div class="selection-buttons">
      <button @click="$emit('start-ai-game')" class="game-btn">
        AI와 게임
      </button>
      <button @click="$emit('start-friend-game')" class="game-btn">
        친구와 게임
      </button>
    </div>
  </div>
</template>

<script setup>
defineEmits(['start-ai-game', 'start-friend-game'])
</script>

<style scoped>
.screen {
  text-align: center;
}

h1 {
  color: #333;
  font-size: 3rem;
  margin-bottom: 40px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
}

.selection-buttons {
  display: flex;
  flex-direction: column;
  gap: 20px;
  max-width: 300px;
  margin: 0 auto;
}

.game-btn {
  background: linear-gradient(45deg, #667eea, #764ba2);
  color: white;
  border: none;
  padding: 20px 40px;
  font-size: 1.2rem;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.game-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
}

@media (max-width: 768px) {
  h1 {
    font-size: 2rem;
  }
}
</style> 