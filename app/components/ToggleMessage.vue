<template>
  <div class="toggle-block">
    <UButton
      :label="isOn ? 'Выключить' : 'Включить'"
      :color="isOn ? 'primary' : 'neutral'"
      @click="isOn = !isOn"
    />
    <p v-if="isOn">Сообщение видно!</p>
    <p v-else>Сообщение скрыто.</p>
  </div>
</template>

<script setup lang="ts">
const isOn = ref(false);
</script>

<style scoped>
.toggle-block {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  align-items: flex-start;
}
</style>
