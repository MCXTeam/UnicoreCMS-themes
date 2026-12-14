<template>
  <UPanel :title="title">
    <p class="theme-panel__text">{{ text }}</p>
  </UPanel>
</template>

<script setup lang="ts">
defineProps<{ title: string; text: string }>()
</script>

<style scoped>
.theme-panel__text {
  margin: 0;
  color: var(--u-ink-2);
}
</style>
