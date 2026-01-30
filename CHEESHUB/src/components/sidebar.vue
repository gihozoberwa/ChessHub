<template>
  <aside class="sidebar">
    <h2 class="logo">♟️ GLORY ACADEMY</h2>

    <nav>
      <button class="active">Active Game</button>
      <button>Past Match</button>
      <button>Puzzles</button>
      <button>Practice</button>
    </nav>

    <div class="logout">⏻ Resign</div>
  </aside>
</template>

<style scoped>
.sidebar {
  width: 230px;
  background: #020617;
  padding: 20px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.logo {
  font-size: 16px;
  margin-bottom: 20px;
}

nav button {
  width: 100%;
  background: transparent;
  border: none;
  color: #94a3b8;
  padding: 12px;
  text-align: left;
  cursor: pointer;
  border-radius: 8px;
}

nav button.active {
  background: #2563eb;
  color: white;
}

.logout {
  color: #f87171;
  font-size: 14px;
}
</style>
