<template>
  <UInput v-model="text" placeholder="Введите текст..." @input="() => console.log(text)" />
</template>

<script setup lang="ts">
const text = ref("");
</script>
