<template>
  <section class="tetris">
    <div class="board">
      <div
        v-for="(row, rowIndex) in viewGrid"
        :key="`row-${rowIndex}`"
        class="board-row"
      >
        <div
          v-for="(cell, colIndex) in row"
          :key="`cell-${rowIndex}-${colIndex}`"
          class="cell"
          :class="cell ? `cell-filled cell-${cell}` : 'cell-empty'"
        ></div>
      </div>
    </div>
    <aside class="panel">
      <h2 class="panel-title">Tetris</h2>
      <div class="panel-stat">
        <span>Score</span>
        <strong>{{ score }}</strong>
      </div>
      <div class="panel-stat">
        <span>Lines</span>
        <strong>{{ lines }}</strong>
      </div>
      <div class="panel-stat">
        <span>Level</span>
        <strong>{{ level }}</strong>
      </div>
      <p class="panel-note">
        Controls: ← → move, ↑ rotate, ↓ soft drop, Space hard drop.
      </p>
      <p class="panel-note">
        Rotation uses a simple wall-kick (shift ±1 cell). Tight spots may fail to
        rotate.
      </p>
    </aside>
  </section>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue';

type Cell = 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7;

type Point = {
  x: number;
  y: number;
};

type Piece = {
  shape: Cell[][];
  position: Point;
  type: Cell;
};

const BOARD_WIDTH = 10;
const BOARD_HEIGHT = 20;
const BASE_TICK_MS = 600;
const MIN_TICK_MS = 120;
const LINES_PER_LEVEL = 10;

const SCORE_TABLE: Record<number, number> = {
  1: 100,
  2: 300,
  3: 500,
  4: 800,
};

const SHAPES: Array<{ type: Cell; shape: Cell[][] }> = [
  { type: 1, shape: [[1, 1, 1, 1]] }, // I
  { type: 2, shape: [[2, 2], [2, 2]] }, // O
  { type: 3, shape: [[0, 3, 0], [3, 3, 3]] }, // T
  { type: 4, shape: [[0, 4, 4], [4, 4, 0]] }, // S
  { type: 5, shape: [[5, 5, 0], [0, 5, 5]] }, // Z
  { type: 6, shape: [[6, 0, 0], [6, 6, 6]] }, // J
  { type: 7, shape: [[0, 0, 7], [7, 7, 7]] }, // L
];

const board = ref<Cell[][]>(createBoard());
const activePiece = ref<Piece>(spawnPiece());
const tickHandle = ref<number | null>(null);
const score = ref(0);
const lines = ref(0);
const level = ref(1);

const viewGrid = computed(() => {
  const grid = board.value.map((row) => [...row]);
  const { shape, position } = activePiece.value;

  shape.forEach((row, rowIndex) => {
    row.forEach((cell, colIndex) => {
      if (!cell) return;
      const y = position.y + rowIndex;
      const x = position.x + colIndex;
      if (y >= 0 && y < BOARD_HEIGHT && x >= 0 && x < BOARD_WIDTH) {
        grid[y][x] = cell;
      }
    });
  });

  return grid;
});

function createBoard(): Cell[][] {
  return Array.from({ length: BOARD_HEIGHT }, () =>
    Array.from({ length: BOARD_WIDTH }, () => 0),
  );
}

function spawnPiece(): Piece {
  const { type, shape } = SHAPES[Math.floor(Math.random() * SHAPES.length)];

  return {
    shape,
    position: {
      x: Math.floor((BOARD_WIDTH - shape[0].length) / 2),
      y: -1,
    },
    type,
  };
}

function canMove(piece: Piece, deltaX: number, deltaY: number): boolean {
  const { shape, position } = piece;

  return shape.every((row, rowIndex) =>
    row.every((cell, colIndex) => {
      if (!cell) return true;
      const nextX = position.x + colIndex + deltaX;
      const nextY = position.y + rowIndex + deltaY;

      if (nextX < 0 || nextX >= BOARD_WIDTH || nextY >= BOARD_HEIGHT) {
        return false;
      }
      if (nextY < 0) {
        return true;
      }
      return board.value[nextY][nextX] === 0;
    }),
  );
}

function lockPiece(): void {
  const { shape, position } = activePiece.value;

  shape.forEach((row, rowIndex) => {
    row.forEach((cell, colIndex) => {
      if (!cell) return;
      const y = position.y + rowIndex;
      const x = position.x + colIndex;
      if (y >= 0 && y < BOARD_HEIGHT && x >= 0 && x < BOARD_WIDTH) {
        board.value[y][x] = cell;
      }
    });
  });
}

function movePiece(deltaX: number, deltaY: number): boolean {
  if (!canMove(activePiece.value, deltaX, deltaY)) {
    return false;
  }

  activePiece.value = {
    ...activePiece.value,
    position: {
      x: activePiece.value.position.x + deltaX,
      y: activePiece.value.position.y + deltaY,
    },
  };
  return true;
}

function rotateMatrix(shape: Cell[][]): Cell[][] {
  return shape[0].map((_, index) => shape.map((row) => row[index]).reverse());
}

function rotatePiece(): void {
  const rotated = rotateMatrix(activePiece.value.shape);
  const attempts = [0, -1, 1];
  const current = activePiece.value;

  for (const offset of attempts) {
    const candidate = {
      ...current,
      shape: rotated,
      position: {
        x: current.position.x + offset,
        y: current.position.y,
      },
    };

    if (canMove(candidate, 0, 0)) {
      activePiece.value = candidate;
      return;
    }
  }
}

function clearLines(): number {
  let cleared = 0;
  const newBoard = board.value.filter((row) => {
    const isFull = row.every((cell) => cell !== 0);
    if (isFull) cleared += 1;
    return !isFull;
  });

  while (newBoard.length < BOARD_HEIGHT) {
    newBoard.unshift(Array.from({ length: BOARD_WIDTH }, () => 0));
  }

  board.value = newBoard;
  return cleared;
}

function handleLock(): void {
  lockPiece();
  const cleared = clearLines();
  if (cleared > 0) {
    score.value += (SCORE_TABLE[cleared] ?? cleared * 50) * level.value;
    lines.value += cleared;
    level.value = Math.floor(lines.value / LINES_PER_LEVEL) + 1;
    resetTick();
  }
  activePiece.value = spawnPiece();
}

function tick(): void {
  if (!movePiece(0, 1)) {
    handleLock();
  }
}

function hardDrop(): void {
  while (movePiece(0, 1)) {
    // keep dropping until blocked
  }
  handleLock();
}

function getTickMs(): number {
  return Math.max(MIN_TICK_MS, BASE_TICK_MS - (level.value - 1) * 50);
}

function resetTick(): void {
  if (tickHandle.value !== null) {
    window.clearInterval(tickHandle.value);
  }
  tickHandle.value = window.setInterval(tick, getTickMs());
}

function onKeyDown(event: KeyboardEvent): void {
  switch (event.code) {
    case 'ArrowLeft':
      movePiece(-1, 0);
      break;
    case 'ArrowRight':
      movePiece(1, 0);
      break;
    case 'ArrowDown':
      movePiece(0, 1);
      break;
    case 'ArrowUp':
      rotatePiece();
      break;
    case 'Space':
      event.preventDefault();
      hardDrop();
      break;
    default:
      break;
  }
}

onMounted(() => {
  resetTick();
  window.addEventListener('keydown', onKeyDown);
});

onBeforeUnmount(() => {
  if (tickHandle.value !== null) {
    window.clearInterval(tickHandle.value);
  }
  window.removeEventListener('keydown', onKeyDown);
});
</script>

<style scoped>
.tetris {
  display: flex;
  justify-content: center;
  gap: 24px;
  padding: 24px;
}

.board {
  display: grid;
  grid-template-rows: repeat(20, 1fr);
  gap: 2px;
  background: #1f2937;
  padding: 6px;
  border-radius: 10px;
}

.board-row {
  display: grid;
  grid-template-columns: repeat(10, 1fr);
  gap: 2px;
}

.cell {
  width: 22px;
  height: 22px;
  border-radius: 4px;
}

.cell-empty {
  background: #0f172a;
}

.cell-filled {
  background: #38bdf8;
}

.cell-1 {
  background: #38bdf8;
}

.cell-2 {
  background: #facc15;
}

.cell-3 {
  background: #a855f7;
}

.cell-4 {
  background: #22c55e;
}

.cell-5 {
  background: #ef4444;
}

.cell-6 {
  background: #3b82f6;
}

.cell-7 {
  background: #f97316;
}

.panel {
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-width: 180px;
  padding: 12px 16px;
  background: #0f172a;
  border-radius: 12px;
  color: #e2e8f0;
  border: 1px solid #1e293b;
}

.panel-title {
  margin: 0;
  font-size: 18px;
}

.panel-stat {
  display: flex;
  justify-content: space-between;
  font-size: 14px;
}

.panel-note {
  margin: 0;
  font-size: 12px;
  color: #94a3b8;
}
</style>
