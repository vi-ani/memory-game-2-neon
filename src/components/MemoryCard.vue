<template>
  <div
    class="card"
    :class="{ hidden: isMatched }"
    @click="handleClick"
  >
    <div class="card-inner" :class="{ flipped: isFlipped || isMatched }">
      <div class="card-front"></div>
      <div class="card-back">
        <slot></slot>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MemoryCard',
  props: {
    isFlipped: Boolean,
    isMatched: Boolean
  },
  methods: {
    handleClick() {
      if (!this.isFlipped && !this.isMatched) {
        this.$emit('flip');
      }
    }
  }
}
</script>

<style scoped>
.card {
  width: 100px;
  height: 100px;
  perspective: 1000px;
  cursor: pointer;
  user-select: none;
}
.card-inner {
  width: 100%;
  height: 100%;
  transition: transform 0.6s;
  transform-style: preserve-3d;
  position: relative;
}
.card-inner.flipped {
  transform: rotateY(180deg);
}
.card-front,
.card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 2.4em;
  border-radius: 10px;
  border: 2px solid #00ffe7;
  box-shadow: 0 0 8px #00ffe7;
  transition: background-color 0.3s ease;
}
.card-front {
  background-color: #111;
}
.card-back {
  background-color: #222;
  transform: rotateY(180deg);
}
/* Исчезновение при совпадении */
.hidden {
  animation: fadeOut 0.5s forwards;
  pointer-events: none;
}
@keyframes fadeOut {
  0% {
    opacity: 1;
    transform: scale(1);
  }
  100% {
    opacity: 0;
    transform: scale(0.5);
  }
}
</style>
