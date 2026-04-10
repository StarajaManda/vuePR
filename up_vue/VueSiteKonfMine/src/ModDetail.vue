<template>
  <div class="detail-page">
    <button @click="$emit('back')" class="btn-back">← Назад</button>
    <div class="detail-header">
      <div class="large-icon">📦</div>
      <div class="info">
        <h1>{{ mod.title }}</h1>
        <p>Автор: <strong>{{ mod.author }}</strong> | Категория: {{ mod.category }}</p>
        <button class="btn-primary">Скачать файл ({{ mod.version }})</button>
      </div>
    </div>
    <div class="description">
      <h3>Описание</h3>
      <p>{{ mod.description }}</p>
    </div>
  </div>
</template>

<script setup>
defineProps(['mod']);
</script>

<style scoped>
.detail-page { background: var(--white); padding: 30px; border-radius: 15px; }
.btn-back { background: none; border: none; color: var(--primary); cursor: pointer; margin-bottom: 20px; font-weight: bold; }
.detail-header { display: flex; gap: 30px; align-items: center; border-bottom: 1px solid #eee; padding-bottom: 20px; }
.large-icon { font-size: 5rem; background: #f9fafb; padding: 20px; border-radius: 12px; }
.description { margin-top: 20px; line-height: 1.6; }
</style>