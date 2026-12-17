<template>
  <form class="fake-form" @submit="fakeSubmit">
    <UInput name="name" v-model="name" placeholder="Имя" />
    <UButton type="submit" label="Отправить" />
  </form>
</template>

<script setup lang="ts">
const name = ref("");

function fakeSubmit(e: Event) {
  e.preventDefault();
  console.log(name.value);
}
</script>

<style scoped>
.fake-form {
  display: flex;
  gap: 0.5rem;
}
</style>
