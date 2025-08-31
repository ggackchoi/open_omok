<template>
  <div class="screen">
    <div class="game-header">
      <h2>{{ gameTitle }}</h2>
      <div class="game-info">
        <div>현재 차례: {{ currentPlayerText }}</div>
        <div>{{ gameStatus }}</div>
      </div>
      <button @click="$emit('restart')" class="restart-btn">새 게임</button>
    </div>
    
    <div class="game-board-container">
      <canvas 
        ref="canvasRef" 
        width="600" 
        height="600"
        @click="handleCanvasClick"
      ></canvas>
    </div>
    
    <div class="game-controls">
      <button @click="$emit('home')" class="home-btn">메인 메뉴</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, computed, inject } from 'vue'

// Props
const props = defineProps({
  gameMode: String,
  aiFirst: Boolean
})

// Emits
const emit = defineEmits(['restart', 'home'])

// 반응형 상태
const canvasRef = ref(null)
const board = ref(Array(15).fill().map(() => Array(15).fill(0)))
const currentPlayer = ref(1) // 1: 흑돌, 2: 백돌
const gameOver = ref(false)
const winner = ref(null)
const isDraw = ref(false)

// 이벤트 버스
const eventBus = inject('eventBus')

// 계산된 속성들
const gameTitle = computed(() => {
  return props.gameMode === 'ai' ? 'AI와 오목' : '친구와 오목'
})

const currentPlayerText = computed(() => {
  return currentPlayer.value === 1 ? '흑돌' : '백돌'
})

const gameStatus = computed(() => {
  if (gameOver.value) {
    if (winner.value) {
      const winnerText = winner.value === 1 ? '흑돌' : '백돌'
      return `${winnerText} 승리!`
    } else if (isDraw.value) {
      return '무승부!'
    }
  }
  return '게임 진행 중'
})

// 게임 로직
const boardSize = 15
const cellSize = 600 / (boardSize + 1)

const resetGame = () => {
  board.value = Array(boardSize).fill().map(() => Array(boardSize).fill(0))
  currentPlayer.value = 1
  gameOver.value = false
  winner.value = null
  isDraw.value = false
  drawBoard()
  
  if (props.gameMode === 'ai' && props.aiFirst) {
    setTimeout(() => {
      makeAIMove()
    }, 500)
  }
}

const drawBoard = () => {
  const canvas = canvasRef.value
  const ctx = canvas.getContext('2d')
  
  // 배경
  ctx.fillStyle = '#DEB887'
  ctx.fillRect(0, 0, canvas.width, canvas.height)
  
  // 격자 그리기
  ctx.strokeStyle = '#8B4513'
  ctx.lineWidth = 1
  
  for (let i = 0; i <= boardSize; i++) {
    // 세로선
    ctx.beginPath()
    ctx.moveTo(i * cellSize, 0)
    ctx.lineTo(i * cellSize, canvas.height)
    ctx.stroke()
    
    // 가로선
    ctx.beginPath()
    ctx.moveTo(0, i * cellSize)
    ctx.lineTo(canvas.width, i * cellSize)
    ctx.stroke()
  }
  
  // 기존 돌들 다시 그리기
  for (let i = 0; i < boardSize; i++) {
    for (let j = 0; j < boardSize; j++) {
      if (board.value[i][j] !== 0) {
        drawStone(i, j, board.value[i][j])
      }
    }
  }
}

const drawStone = (row, col, player) => {
  const canvas = canvasRef.value
  const ctx = canvas.getContext('2d')
  
  const x = col * cellSize
  const y = row * cellSize
  const radius = cellSize * 0.4
  
  ctx.beginPath()
  ctx.arc(x, y, radius, 0, 2 * Math.PI)
  
  if (player === 1) {
    // 흑돌
    ctx.fillStyle = '#000'
    ctx.fill()
    ctx.strokeStyle = '#333'
    ctx.lineWidth = 2
    ctx.stroke()
  } else {
    // 백돌
    ctx.fillStyle = '#fff'
    ctx.fill()
    ctx.strokeStyle = '#333'
    ctx.lineWidth = 2
    ctx.stroke()
  }
}

const handleCanvasClick = (e) => {
  if (gameOver.value) return
  
  // AI 모드에서 AI 차례가 아닐 때만 플레이어가 둘 수 있음
  if (props.gameMode === 'ai' && currentPlayer.value === 2) return
  
  const rect = canvasRef.value.getBoundingClientRect()
  const x = e.clientX - rect.left
  const y = e.clientY - rect.top
  
  // 격자점에 가장 가까운 위치 찾기
  const col = Math.round(x / cellSize)
  const row = Math.round(y / cellSize)
  
  if (col >= 0 && col < boardSize && row >= 0 && row < boardSize) {
    makeMove(row, col)
  }
}

const makeMove = (row, col) => {
  if (board.value[row][col] !== 0 || gameOver.value) return

  board.value[row][col] = currentPlayer.value
  drawStone(row, col, currentPlayer.value)

  if (checkWin(row, col, currentPlayer.value)) {
    gameOver.value = true
    winner.value = currentPlayer.value
    eventBus.emit('victory', { winner: winner.value, isDraw: false })
    return
  }

  if (checkDraw()) {
    gameOver.value = true
    isDraw.value = true
    eventBus.emit('victory', { winner: null, isDraw: true })
    return
  }

  currentPlayer.value = currentPlayer.value === 1 ? 2 : 1

  // AI 모드에서 AI 차례라면 AI가 둠
  if (props.gameMode === 'ai' && currentPlayer.value === 2 && !gameOver.value) {
    setTimeout(() => {
      makeAIMove()
    }, 500)
  }
}

const makeAIMove = () => {
  const move = getBestMove()
  if (move) {
    makeMove(move.row, move.col)
  }
}

const getBestMove = () => {
  // 간단한 AI: 랜덤하게 빈 자리에 둠
  const emptyCells = []
  for (let i = 0; i < boardSize; i++) {
    for (let j = 0; j < boardSize; j++) {
      if (board.value[i][j] === 0) {
        emptyCells.push({row: i, col: j})
      }
    }
  }
  
  if (emptyCells.length === 0) return null
  
  // 우선순위: 승리 가능한 수 > 방어해야 할 수 > 랜덤
  for (let cell of emptyCells) {
    // AI가 이길 수 있는 수가 있는지 확인
    board.value[cell.row][cell.col] = 2
    if (checkWin(cell.row, cell.col, 2)) {
      board.value[cell.row][cell.col] = 0
      return cell
    }
    board.value[cell.row][cell.col] = 0
  }
  
  for (let cell of emptyCells) {
    // 플레이어가 이길 수 있는 수를 막기
    board.value[cell.row][cell.col] = 1
    if (checkWin(cell.row, cell.col, 1)) {
      board.value[cell.row][cell.col] = 0
      return cell
    }
    board.value[cell.row][cell.col] = 0
  }
  
  // 중앙 근처 우선
  const center = Math.floor(boardSize / 2)
  const centerCells = emptyCells.filter(cell => 
    Math.abs(cell.row - center) <= 2 && Math.abs(cell.col - center) <= 2
  )
  
  if (centerCells.length > 0) {
    return centerCells[Math.floor(Math.random() * centerCells.length)]
  }
  
  return emptyCells[Math.floor(Math.random() * emptyCells.length)]
}

const checkWin = (row, col, player) => {
  const directions = [
    [0, 1],   // 가로
    [1, 0],   // 세로
    [1, 1],   // 대각선 ↘
    [1, -1]   // 대각선 ↙
  ]

  for (let [dr, dc] of directions) {
    let count = 1
    
    // 한 방향으로 확인
    for (let i = 1; i < 5; i++) {
      const newRow = row + dr * i
      const newCol = col + dc * i
      if (newRow < 0 || newRow >= boardSize || 
          newCol < 0 || newCol >= boardSize || 
          board.value[newRow][newCol] !== player) {
        break
      }
      count++
    }
    
    // 반대 방향으로 확인
    for (let i = 1; i < 5; i++) {
      const newRow = row - dr * i
      const newCol = col - dc * i
      if (newRow < 0 || newRow >= boardSize || 
          newCol < 0 || newCol >= boardSize || 
          board.value[newRow][newCol] !== player) {
        break
      }
      count++
    }
    
    if (count >= 5) return true
  }
  
  return false
}

const checkDraw = () => {
  for (let i = 0; i < boardSize; i++) {
    for (let j = 0; j < boardSize; j++) {
      if (board.value[i][j] === 0) return false
    }
  }
  return true
}

// 라이프사이클
onMounted(() => {
  drawBoard()
  if (props.gameMode === 'ai' && props.aiFirst) {
    setTimeout(() => {
      makeAIMove()
    }, 500)
  }
})

// Props 변경 감지
watch(() => props.gameMode, () => {
  resetGame()
})
</script>

<style scoped>
.screen {
  text-align: center;
}

.game-header {
  margin-bottom: 30px;
}

h2 {
  color: #333;
  font-size: 2.5rem;
  margin-bottom: 20px;
}

.game-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 20px 0;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 10px;
  font-size: 1.1rem;
  color: #333;
}

.restart-btn {
  background: linear-gradient(45deg, #ff6b6b, #ee5a52);
  color: white;
  border: none;
  padding: 10px 20px;
  font-size: 1rem;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.restart-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.game-board-container {
  display: flex;
  justify-content: center;
  margin: 30px 0;
}

canvas {
  background: #DEB887;
  border: 3px solid #8B4513;
  border-radius: 10px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  cursor: crosshair;
}

.game-controls {
  text-align: center;
  margin-top: 20px;
}

.home-btn {
  background: linear-gradient(45deg, #667eea, #764ba2);
  color: white;
  border: none;
  padding: 12px 25px;
  font-size: 1rem;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.home-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

@media (max-width: 768px) {
  h2 {
    font-size: 1.8rem;
  }
  
  canvas {
    width: 100%;
    max-width: 400px;
    height: auto;
  }
  
  .game-info {
    flex-direction: column;
    gap: 10px;
  }
}
</style> 