<template>
  <div class="pagination-buttons">
    <button 
      v-for="game in games"
      :key="game.id"
      class="page-btn"
      :class="{ active: game.id === activeGameId }"
      @click="$emit('select-game', game.id)"
    >
      {{ game.name }}
    </button>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

defineProps({
  games: Array,
  activeGameId: String,
});

defineEmits(['select-game']);
</script>

<style scoped>
.pagination-buttons {
    display: flex;
    justify-content: center;
    gap: 15px;
    margin-bottom: 50px;
}

.page-btn {
    background-color: transparent;
    border: 2px solid #ff9900;
    color: #ff9900;
    padding: 10px 25px;
    font-size: 1rem;
    cursor: pointer;
    transition: all 0.3s ease;
    text-transform: uppercase;
}

.page-btn:hover {
    background-color: #ff9900;
    color: #1a1a1a;
}

.page-btn.active {
    background-color: #ff9900;
    color: #1a1a1a;
    transform: translateY(-3px);
    box-shadow: 0 5px 15px rgba(255, 153, 0, 0.4);
}
</style>