<script setup lang="ts">
import { ref, computed } from 'vue'

type Player = 'X' | 'O' | null

// Game state
const board = ref<Player[]>(Array(9).fill(null))
const xIsNext = ref(true)
const winner = ref<Player>(null)
const winningLine = ref<number[] | null>(null)
const isDraw = ref(false)

// PUBLIC_INTERFACE
function restartGame(): void {
  /** Reset the game to initial state. */
  board.value = Array(9).fill(null)
  xIsNext.value = true
  winner.value = null
  winningLine.value = null
  isDraw.value = false
}

// Compute current player
const currentPlayer = computed<Player>(() => (xIsNext.value ? 'X' : 'O'))

// PUBLIC_INTERFACE
function handleCellClick(index: number): void {
  /** Handle a click on a board cell. Ignores clicks if game is over or cell is occupied. */
  if (winner.value || board.value[index]) return

  board.value[index] = currentPlayer.value
  evaluateGame()
  if (!winner.value) {
    xIsNext.value = !xIsNext.value
  }
}

// Check lines for a winner
const lines: number[][] = [
  [0, 1, 2],
  [3, 4, 5],
  [6, 7, 8],
  [0, 3, 6],
  [1, 4, 7],
  [2, 5, 8],
  [0, 4, 8],
  [2, 4, 6],
]

// PUBLIC_INTERFACE
function evaluateGame(): void {
  /** Determine if current board has a winner or a draw and update state. */
  for (const [a, b, c] of lines) {
    const va = board.value[a]
    if (va && va === board.value[b] && va === board.value[c]) {
      winner.value = va
      winningLine.value = [a, b, c]
      isDraw.value = false
      return
    }
  }
  if (board.value.every((c) => c !== null)) {
    isDraw.value = true
  }
}

// Derived UI status message
const iconFor = (p: Player): string => {
  // Map players to chess icons: X -> Knight, O -> Queen
  if (p === 'X') return '♞'
  if (p === 'O') return '♛'
  return ''
}

const statusMessage = computed<string>(() => {
  if (winner.value) return `Winner: ${iconFor(winner.value)}`
  if (isDraw.value) return 'Draw!'
  return `Turn: ${iconFor(currentPlayer.value)}`
})
</script>

<template>
  <div class="page">
    <div class="container">
      <header class="game-header">
        <h1 class="title">Tic Tac Toe</h1>
        <p class="subtitle">Local two-player game</p>
      </header>

      <section class="status-wrap" :class="{ win: winner, draw: isDraw }" aria-live="polite">
        <div class="status-chip">
          <span v-if="winner" class="dot dot-win" aria-hidden="true"></span>
          <span v-else-if="isDraw" class="dot dot-draw" aria-hidden="true"></span>
          <span v-else class="dot dot-turn" aria-hidden="true"></span>
          <span class="status-text">{{ statusMessage }}</span>
        </div>
      </section>

      <section class="board" role="grid" aria-label="Tic Tac Toe board">
        <button
          v-for="(cell, i) in board"
          :key="i"
          class="cell"
          :class="{
            filled: !!cell,
            x: cell === 'X',
            o: cell === 'O',
            win: winningLine && winningLine.includes(i)
          }"
          role="gridcell"
          :aria-label="cell ? 'Cell ' + (i + 1) + ' ' + cell : 'Empty cell ' + (i + 1)"
          :disabled="!!winner || !!cell"
          @click="handleCellClick(i)"
        >
          <!-- Render chess icons for X (knight) and O (queen) -->
          <span class="mark" :data-mark="cell">
            <template v-if="cell === 'X'">♞</template>
            <template v-else-if="cell === 'O'">♛</template>
            <template v-else></template>
          </span>
        </button>
      </section>

      <section class="actions">
        <button class="btn primary" @click="restartGame" aria-label="Restart game">
          Restart
        </button>
      </section>

      <footer class="footnote">
        <small>Ocean Professional theme</small>
      </footer>
    </div>
  </div>
</template>

<style scoped>
/* Theme tokens - Ocean Professional */
:root {
  --primary: #2563EB; /* blue */
  --secondary: #F59E0B; /* amber */
  --error: #EF4444; /* red */
  --bg: #f9fafb; /* background */
  --surface: #ffffff;
  --text: #111827;
  --shadow-sm: 0 1px 2px rgba(17, 24, 39, 0.06);
  --shadow-md: 0 6px 16px rgba(2, 6, 23, 0.08);
  --radius: 14px;
  --radius-cell: 12px;
  --grad: linear-gradient(135deg, rgba(37, 99, 235, 0.08), rgba(249, 250, 251, 1));
}

.page {
  min-height: 100vh;
  background: var(--bg);
  display: grid;
  place-items: center;
  padding: 24px;
  color: var(--text);
}

.container {
  width: 100%;
  max-width: 560px;
  background: var(--surface);
  border-radius: var(--radius);
  box-shadow: var(--shadow-md);
  padding: 28px 24px;
  position: relative;
  overflow: hidden;
  isolation: isolate;
}

.container::before {
  content: "";
  position: absolute;
  inset: -20% -10% auto -10%;
  height: 40%;
  background: var(--grad);
  filter: blur(0.5px);
  z-index: -1;
}

/* Header */
.game-header {
  text-align: center;
  margin-bottom: 18px;
}

.title {
  font-size: 28px;
  font-weight: 700;
  letter-spacing: 0.3px;
  color: var(--text);
}

.subtitle {
  margin-top: 4px;
  color: #374151;
  opacity: 0.8;
  font-size: 14px;
}

/* Status */
.status-wrap {
  display: flex;
  justify-content: center;
  margin: 8px 0 18px;
}

.status-chip {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  background: #fff;
  border: 1px solid rgba(17, 24, 39, 0.08);
  border-radius: 999px;
  box-shadow: var(--shadow-sm);
  transition: transform 200ms ease, box-shadow 200ms ease, border-color 200ms ease;
}

.status-wrap.win .status-chip {
  border-color: rgba(37, 99, 235, 0.25);
  box-shadow: 0 8px 22px rgba(37, 99, 235, 0.15);
}

.status-wrap.draw .status-chip {
  border-color: rgba(245, 158, 11, 0.25);
  box-shadow: 0 8px 22px rgba(245, 158, 11, 0.15);
}

.status-chip:hover {
  transform: translateY(-1px);
  box-shadow: 0 10px 24px rgba(2, 6, 23, 0.1);
}

.status-text {
  font-weight: 600;
  letter-spacing: 0.2px;
}

/* Status dots */
.dot {
  width: 10px;
  height: 10px;
  border-radius: 999px;
  display: inline-block;
  box-shadow: 0 0 0 4px rgba(0,0,0,0.03) inset;
}

.dot-turn { background: var(--primary); }
.dot-win { background: var(--primary); }
.dot-draw { background: var(--secondary); }

/* Board */
.board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
  padding: 12px;
  border-radius: 16px;
  background: linear-gradient(180deg, rgba(37, 99, 235, 0.06), rgba(249, 250, 251, 0.9));
  box-shadow: var(--shadow-sm);
}

.cell {
  position: relative;
  aspect-ratio: 1 / 1;
  border: none;
  border-radius: var(--radius-cell);
  background: #fff;
  cursor: pointer;
  box-shadow: var(--shadow-sm);
  display: grid;
  place-items: center;
  transition: transform 180ms ease, box-shadow 180ms ease, background-color 180ms ease, opacity 180ms ease;
  outline: 0;
}

.cell:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 22px rgba(2, 6, 23, 0.12);
}

.cell:disabled {
  cursor: default;
  opacity: 0.95;
}

.cell.filled:hover {
  transform: none;
  box-shadow: var(--shadow-sm);
}

.cell.win {
  background: linear-gradient(180deg, rgba(37, 99, 235, 0.08), #fff);
  box-shadow: 0 10px 26px rgba(37, 99, 235, 0.18);
}

.mark {
  /* Larger base size for better chess icon readability */
  font-size: 48px;
  line-height: 1;
  letter-spacing: 0.5px;
  color: var(--text);
  transform: translateZ(0);
  transition: color 160ms ease, transform 160ms ease, text-shadow 160ms ease, opacity 160ms ease;
  text-shadow: 0 1px 0 rgba(17,24,39,0.04);
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

/* Make sure icons don't shift baseline */
.mark::before,
.mark::after {
  vertical-align: middle;
}

/* Accent colors for X and O (knight and queen) */
.cell.x .mark {
  color: var(--primary);
  text-shadow: 0 6px 18px rgba(37, 99, 235, 0.25);
}
.cell.o .mark {
  color: var(--secondary);
  text-shadow: 0 6px 18px rgba(245, 158, 11, 0.25);
}

/* Slightly larger on wider screens for clarity */
@media (min-width: 640px) {
  .mark {
    font-size: 56px;
  }
}

/* Actions */
.actions {
  display: flex;
  justify-content: center;
  margin-top: 20px;
}

.btn {
  appearance: none;
  border: none;
  border-radius: 999px;
  padding: 12px 22px;
  font-weight: 700;
  letter-spacing: 0.2px;
  cursor: pointer;
  transition: transform 180ms ease, box-shadow 180ms ease, background-color 180ms ease, color 180ms ease, opacity 180ms ease;
  box-shadow: var(--shadow-sm);
}

.btn.primary {
  background: var(--primary);
  color: #fff;
}

.btn.primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 28px rgba(37, 99, 235, 0.25);
}

.btn.primary:active {
  transform: translateY(0);
  box-shadow: 0 8px 20px rgba(37, 99, 235, 0.2);
}

/* Footer */
.footnote {
  margin-top: 14px;
  text-align: center;
  color: #4b5563;
  opacity: 0.85;
}

/* Responsive tweaks */
@media (min-width: 640px) {
  .mark {
    font-size: 52px;
  }
}
</style>
