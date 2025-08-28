<template>
  <div class="game-board">
  

    <div class="grid">
      <MemoryCard
        v-for="(card, index) in cards"
        :key="card.id"
        :isFlipped="card.isFlipped"
        :isMatched="card.isMatched"
        @flip="handleCardFlip(index)"
      >
        {{ card.icon }}
      </MemoryCard>
    </div>
    <div class="info">
      <p>Käigud: {{ moves }}</p>
      <p>Aeg: {{ time }} sekundit</p>
    </div>

    <div v-if="allMatched" class="stats">
      <p>Mäng lõpetatud {{ moves }} käiguga!</p>
      <p>Aeg: {{ time }} sekundit</p>
      <button @click="resetGame">Alusta uuesti</button>
    </div>
  </div>
</template>

<script>
import MemoryCard from './MemoryCard.vue'

const icons = ['🐶', '🐱', '🐭', '🐹', '🦊', '🐻', '🐼', '🐨']

export default {
  components: { MemoryCard },
  data() {
    return {
      cards: [],
      flippedIndices: [],
      moves: 0,
      time: 0,
      timer: null
    }
  },
  computed: {
    allMatched() {
      return this.cards.length && this.cards.every(c => c.isMatched)
    }
  },
  watch: {
    allMatched(newVal) {
      if (newVal) {
        clearInterval(this.timer)
      }
    }
  },
  created() {
    this.resetGame()
  },
  methods: {
    resetGame() {
      this.moves = 0
      this.time = 0
      clearInterval(this.timer)
      this.cards = this.shuffleCards(
        [...icons, ...icons].map((icon, i) => ({
          id: i,
          icon,
          isFlipped: false,
          isMatched: false
        }))
      )
      this.flippedIndices = []
      this.timer = setInterval(() => {
        this.time++
      }, 1000)
    },
    shuffleCards(array) {
      for (let i = array.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1))
        ;[array[i], array[j]] = [array[j], array[i]]
      }
      return array
    },
    handleCardFlip(index) {
      const card = this.cards[index]
      if (card.isFlipped || card.isMatched || this.flippedIndices.length >= 2) return

      card.isFlipped = true
      this.flippedIndices.push(index)

      if (this.flippedIndices.length === 2) {
        this.moves++
        const [i1, i2] = this.flippedIndices
        const card1 = this.cards[i1]
        const card2 = this.cards[i2]

        if (card1.icon === card2.icon) {
          setTimeout(() => {
            card1.isMatched = card2.isMatched = true
            this.flippedIndices = []
          }, 500)
        } else {
          setTimeout(() => {
            card1.isFlipped = card2.isFlipped = false
            this.flippedIndices = []
          }, 500)
        }
      }
    }
  }
}
</script>

<style scoped>
.game-board {
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #00ffe7;
}
.grid {
  display: grid;
  grid-template-columns: repeat(4, 100px);
  grid-gap: 15px;
  justify-content: center;
  margin-top: 20px;
}
.stats {
  margin-top: 30px;
  font-size: 1.2em;
  text-align: center;
}
button {
  padding: 8px 16px;
  margin-top: 10px;
  background-color: transparent;
  color: #00ffe7;
  border: 2px solid #00ffe7;
  border-radius: 6px;
  cursor: pointer;
  text-shadow: 0 0 5px #00ffe7;
}
button:hover {
  background-color: #00ffe720;
}
.info {
  display: flex;
  justify-content: center;
  gap: 30px;
  font-size: 1.2em;
  margin-bottom: 10px;
}
</style>
