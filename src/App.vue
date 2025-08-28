<template>
  <div id="app">
    <div class="glass-container">
      <h1 class="neon-title">Mälu Mäng</h1>
      <GameBoard />
    </div>
  </div>
</template>

<script>
import GameBoard from './components/GameBoard.vue'

export default {
  name: 'App',
  components: {
    GameBoard
  }
}
</script>

<style>
body {
  margin: 0;
  background-image: url('./assets/space.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
  color: #00ffe7;
  font-family: 'Orbitron', sans-serif;
}

#app {
  display: flex;
  flex-direction: column;
  align-items: center; /* по центру по горизонтали */
  min-height: 100vh;
  padding: 40px;
  box-sizing: border-box;
}

.glass-container {
  width: 90%;
  max-width: 500px;
  background-color: rgba(0, 0, 0, 0.55);
  border-radius: 16px;
  padding: 30px 20px;
  box-shadow: 0 0 20px rgba(0, 255, 231, 0.2);
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  display: flex;
  flex-direction: column;
  align-items: center;
}


.neon-title {
  font-size: 3rem;
  color: #00ffe7;
  text-shadow:
    0 0 3px #00ffe7,
    0 0 6px #00e6e6,
    0 0 10px #009999;
  font-weight: 600;
  margin-bottom: 20px;
}

</style>