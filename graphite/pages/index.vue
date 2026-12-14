<template>
  <div class="graphite-dashboard">
    <UPageHeader :title="t('admin.menu_dashboard')" />
    <ThemePanel :title="t('theme.graphite.hello')" :text="t('theme.graphite.text')" />
    <ExtensionSlot name="dashboard" />
  </div>
</template>

<script setup lang="ts">
const { t } = useI18n()
</script>

<style scoped>
.graphite-dashboard {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
</style>
