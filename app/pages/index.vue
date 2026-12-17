<template>
  <div class="container">
    <h1 class="title">Счётчики</h1>
    <div class="counters">
      <CounterButton v-for="n in 5" :key="n" />
    </div>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.counters {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  border: 1px solid #444;
  padding: 1rem;
  border-radius: 8px;
}

.counters > * {
  border: 1px solid #888;
  border-radius: 6px;
}
</style>
