<template>
  <div class="board-wrapper">
    <div class="board">
      <div
        v-for="i in 64"
        :key="i"
        :class="['square', getColor(i - 1)]"
      ></div>
    </div>

    <div class="bottom">
      <div class="player">
        <img src="https://i.pravatar.cc/40" />
        <span>You</span>
      </div>

      <div class="timer">05:42</div>
    </div>
  </div>
</template>

<script setup>
const getColor = (i) =>
  (Math.floor(i / 8) + i) % 2 === 0 ? 'light' : 'dark'
</script>

<style scoped>
.board-wrapper {
  background: #1e293b;
  padding: 20px;
  border-radius: 16px;
}

.board {
  display: grid;
  grid-template-columns: repeat(8, 65px);
  grid-template-rows: repeat(8, 65px);
  border: 6px solid #7c4a1e;
  border-radius: 10px;
}

.square.light {
  background: #f3e8d2;
}

.square.dark {
  background: #7c4a1e;
}

.bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 15px;
}

.player {
  display: flex;
  align-items: center;
  gap: 8px;
}

.player img {
  border-radius: 50%;
}

.timer {
  background: #2563eb;
  padding: 8px 14px;
  border-radius: 10px;
  font-weight: bold;
}
</style>
