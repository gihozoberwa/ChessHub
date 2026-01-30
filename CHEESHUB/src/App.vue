<template>
  <div class="layout">
    <Sidebar />

    <div class="main">
      <GameInfo />
      <ChessBoard />
    </div>
  </div>
</template>

<script setup>
import Sidebar from './components/sidebar.vue'
import ChessBoard from './components/ChessBoard.vue'
import GameInfo from './components/GameInfo.vue'
</script>

<style scoped>
.layout {
  display: flex;
  height: 100vh;
  background: linear-gradient(135deg, #0f172a, #020617);
  color: white;
}

.main {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 20px;
}
</style>
