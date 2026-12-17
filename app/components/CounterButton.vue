<template>
  <UButton @click="counter++">{{ counter }}</UButton>
</template>

<script setup lang="ts">
const counter = ref(0);
</script>
