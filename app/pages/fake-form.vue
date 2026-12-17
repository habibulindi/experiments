<template>
  <div class="container">
    <h1 class="title">Формы</h1>
    <div class="forms">
      <FakeForm v-for="n in 5" :key="n" />
    </div>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.forms {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  border: 1px solid #444;
  padding: 1rem;
  border-radius: 8px;
}
</style>
