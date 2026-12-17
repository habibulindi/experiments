<template>
  <div class="container">
    <h1 class="title">Переключатели</h1>
    <div class="toggles">
      <ToggleMessage v-for="n in 5" :key="n" />
    </div>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.toggles {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  border: 1px solid #444;
  padding: 1rem;
  border-radius: 8px;
}

.toggles > * {
  border: 1px solid #888;
  border-radius: 6px;
  padding: 1rem;
}
</style>
