# Vue CLI Sliding Puzzle Game

A complete sliding puzzle game you can push to GitHub and deploy.

## Features

* 4x4 sliding puzzle
* Shuffle button
* Move counter
* Timer
* Win detection
* Responsive layout
* Clean Vue CLI structure

---

# 1. Create the Vue Project

Run:

```bash
vue create sliding-puzzle-game
```

Choose:

```bash
Vue 3
Babel
Router (optional)
Linter (optional)
```

Then:

```bash
cd sliding-puzzle-game
npm install
```

---

# 2. Replace `src/App.vue`

```vue
<template>
  <div class="app">
    <div class="game-container">
      <h1>Sliding Puzzle</h1>

      <div class="difficulty-selector">
        <button
          :class="{ active: difficulty === 'easy' }"
          @click="changeDifficulty('easy')"
        >
          Easy
        </button>

        <button
          :class="{ active: difficulty === 'medium' }"
          @click="changeDifficulty('medium')"
        >
          Medium
        </button>

        <button
          :class="{ active: difficulty === 'hard' }"
          @click="changeDifficulty('hard')"
        >
          Difficult
        </button>
      </div>

      <div class="stats">
        <div>Moves: {{ moves }}</div>
        <div>Time: {{ timer }}s</div>
      </div>

      <div
        class="board"
        :style="{
          gridTemplateColumns: `repeat(${gridSize}, 1fr)`
        }"
      >
        <div
          v-for="(tile, index) in tiles"
          :key="index"
          class="tile"
          :class="{
            empty: tile === null,
            movable: canMove(index)
          }"
          @click="moveTile(index)"
        >
          {{ tile }}
        </div>
      </div>

      <div class="buttons">
        <button @click="shuffleTiles">Shuffle</button>
        <button @click="resetGame">Reset</button>
      </div>

      <div v-if="won" class="win-message">
        🎉 You solved the puzzle!
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',

  data() {
    return {
      difficulty: 'easy',
      gridSize: 3,
      tiles: [],
      moves: 0,
      timer: 0,
      interval: null,
      won: false,
    }
  },

  mounted() {
    this.resetGame()
  },

  beforeUnmount() {
    clearInterval(this.interval)
  },

  methods: {
    changeDifficulty(level) {
      this.difficulty = level

      if (level === 'easy') {
        this.gridSize = 3
      } else if (level === 'medium') {
        this.gridSize = 4
      } else {
        this.gridSize = 5
      }

      this.resetGame()
    },

    generateTiles() {
      const totalTiles = this.gridSize * this.gridSize

      this.tiles = []

      for (let i = 1; i < totalTiles; i++) {
        this.tiles.push(i)
      }

      this.tiles.push(null)
    },

    resetGame() {
      clearInterval(this.interval)

      this.generateTiles()

      this.moves = 0
      this.timer = 0
      this.won = false

      this.startTimer()
      this.shuffleTiles()
    },

    startTimer() {
      this.interval = setInterval(() => {
        if (!this.won) {
          this.timer++
        }
      }, 1000)
    },

    shuffleTiles() {
      for (let i = this.tiles.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1))
        ;[this.tiles[i], this.tiles[j]] = [this.tiles[j], this.tiles[i]]
      }

      if (!this.isSolvable()) {
        this.shuffleTiles()
      }
    },

    isSolvable() {
      const arr = this.tiles.filter((n) => n !== null)
      let inversions = 0

      for (let i = 0; i < arr.length; i++) {
        for (let j = i + 1; j < arr.length; j++) {
          if (arr[i] > arr[j]) inversions++
        }
      }

      return inversions % 2 === 0
    },

    moveTile(index) {
      if (this.won) return

      const emptyIndex = this.tiles.indexOf(null)

      if (!this.canMove(index)) return

      ;[this.tiles[index], this.tiles[emptyIndex]] = [
        this.tiles[emptyIndex],
        this.tiles[index],
      ]

      this.moves++
      this.checkWin()
    },

    canMove(index) {
      const emptyIndex = this.tiles.indexOf(null)

      const row = Math.floor(index / this.gridSize)
      const col = index % this.gridSize

      const emptyRow = Math.floor(emptyIndex / this.gridSize)
      const emptyCol = emptyIndex % this.gridSize

      return (
        (row === emptyRow && Math.abs(col - emptyCol) === 1) ||
        (col === emptyCol && Math.abs(row - emptyRow) === 1)
      )
    },

    checkWin() {
      const winningTiles = []

      for (let i = 1; i < this.gridSize * this.gridSize; i++) {
        winningTiles.push(i)
      }

      winningTiles.push(null)

      const isWinner = this.tiles.every(
        (tile, index) => tile === winningTiles[index]
      )

      if (isWinner) {
        this.won = true
        clearInterval(this.interval)
      }
    },
  },
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: linear-gradient(135deg, #0f172a, #1e293b);
}

.app {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.game-container {
  background: white;
  padding: 30px;
  border-radius: 20px;
  text-align: center;
  width: 520px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

h1 {
  margin-bottom: 20px;
  color: #1e293b;
}

.difficulty-selector {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 20px;
}

.difficulty-selector button {
  background: #cbd5e1;
  color: #0f172a;
}

.difficulty-selector button.active {
  background: #2563eb;
  color: white;
}

.stats {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
  font-weight: bold;
}

.board {
  display: grid;
  gap: 10px;
  margin-bottom: 20px;
}

.tile {
  height: 80px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #2563eb;
  color: white;
  font-size: 24px;
  font-weight: bold;
  border-radius: 12px;
  cursor: pointer;
  transition: 0.2s;
}

.tile:hover {
  transform: scale(1.05);
}

.tile.empty {
  background: #cbd5e1;
  cursor: default;
}

.tile.movable {
  background: #16a34a;
}

.buttons {
  display: flex;
  gap: 10px;
  justify-content: center;
}

button {
  padding: 12px 20px;
  border: none;
  border-radius: 10px;
  background: #1e293b;
  color: white;
  font-weight: bold;
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  opacity: 0.9;
}

.win-message {
  margin-top: 20px;
  font-size: 22px;
  color: #16a34a;
  font-weight: bold;
}

@media (max-width: 600px) {
  .game-container {
    width: 100%;
    padding: 20px;
  }

  .tile {
    height: 60px;
    font-size: 18px;
  }

  .difficulty-selector {
    flex-direction: column;
  }
}
</style>
```

---

# 3. Run the Project

```bash
npm run serve
```

Open:

```bash
http://localhost:8080
```

---

# 4. Build for Production

```bash
npm run build
```

---

# 5. Push to GitHub

```bash
git init
git add .
git commit -m "Initial puzzle game"
git branch -M main
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

---

# 6. Deploy Free

You can deploy easily on:

* Netlify
* Vercel
* GitHub Pages

---

# Bonus Ideas

You can improve the game by adding:

* Difficulty levels
* Sound effects
* Leaderboard
* Dark/light mode
* Image puzzle mode
* Multiplayer timer races
* Mobile swipe support
* Local storage high scores
