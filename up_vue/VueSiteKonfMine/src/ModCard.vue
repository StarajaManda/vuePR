<template>
  <div class="card" @click="$emit('open', mod)">
    <div class="card-img">📦</div>
    <div class="card-body">
      <span class="badge">{{ mod.category }}</span>
      <h3>{{ mod.title }}</h3>
      <div class="card-footer">
        <span>v{{ mod.version }}</span>
        <span>⬇ {{ mod.downloads }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps(['mod']); // Принимаем объект мода от родителя
</script>

<style scoped>
/* scoped значит стили работают только внутри этого файла */
.card { background: var(--white); border-radius: 12px; overflow: hidden; cursor: pointer; box-shadow: 0 4px 6px rgba(0,0,0,0.05); transition: transform 0.2s; }
.card:hover { transform: translateY(-5px); }
.card-img { height: 140px; background: #e5e7eb; display: flex; align-items: center; justify-content: center; font-size: 3rem; }
.card-body { padding: 15px; }
.badge { font-size: 10px; background: var(--primary); color: white; padding: 2px 8px; border-radius: 4px; text-transform: uppercase; }
.card-footer { display: flex; justify-content: space-between; margin-top: 10px; font-size: 12px; color: #666; }
</style>