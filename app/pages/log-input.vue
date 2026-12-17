<template>
  <div class="container">
    <h1 class="title">Поле ввода с логом</h1>
    <div class="inputs">
      <LogInput v-for="n in 5" :key="n" />
    </div>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.inputs {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  border: 1px solid #444;
  padding: 1rem;
  border-radius: 8px;
}
</style>
