<template>
  <div id="app" class="container">
    <header class="header">
      <h1 @click="currentPage = 'list'">BlockMods</h1>
      <nav>
        <button class="btn-primary">Войти</button>
      </nav>
    </header>

    <main>
      <div v-if="currentPage === 'list'">
        <div class="section-header">
          <h2>Все моды</h2>
          <span>Найдено: {{ mods.length }}</span>
        </div>
        <div class="mods-grid">
          <ModCard 
            v-for="mod in mods" 
            :key="mod.id" 
            :mod="mod" 
            @open="openMod"
          />
        </div>
      </div>

      <ModDetail 
        v-else-if="currentPage === 'detail'" 
        :mod="selectedMod" 
        @back="currentPage = 'list'"
      />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import ModCard from './ModCard.vue';
import ModDetail from './ModDetail.vue';

// Состояние: какая страница открыта
const currentPage = ref('list');
const selectedMod = ref(null);

// Демо-данные (имитация того, что было в Django)
const mods = ref([
  { id: 1, title: 'Super Tools', author: 'Admin', category: 'Инструменты', version: '1.2.0', downloads: 150, description: 'Лучшие инструменты для добычи ресурсов.' },
  { id: 2, title: 'Mega World', author: 'Steve', category: 'Генерация', version: '2.0.1', downloads: 890, description: 'Полная переработка биомов.' }
]);

const openMod = (mod) => {
  selectedMod.value = mod;
  currentPage.value = 'detail';
};
</script>

<style>
/* Глобальные и легкие стили */
:root {
  --primary: #1a9047;
  --bg: #f3f4f6;
  --white: #ffffff;
  --text: #374151;
}

body { font-family: 'Open Sans', sans-serif; background: var(--bg); color: var(--text); margin: 0; }
.container { max-width: 1000px; margin: 0 auto; padding: 20px; }
.header { display: flex; justify-content: space-between; align-items: center; padding: 20px 0; border-bottom: 2px solid #ddd; margin-bottom: 20px; }
.header h1 { color: var(--primary); cursor: pointer; margin: 0; }

.mods-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 20px; }
.btn-primary { background: var(--primary); color: white; border: none; padding: 10px 20px; border-radius: 8px; cursor: pointer; transition: 0.3s; }
.btn-primary:hover { opacity: 0.8; }
</style>