<template>
  <section class="game-content">
    <h2>{{ game.title }}</h2>
    <p>{{ game.content }}</p>
  </section>
</template>

<script setup>
import { defineProps } from 'vue';

defineProps({
  game: Object,
});
</script>

<style scoped>
.game-content {
  min-height: 80vh;
  padding: 50px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  animation: fadeIn 0.8s ease-in-out;
}

.game-content:last-of-type {
  border-bottom: none;
}

.game-content h2 {
    font-size: 2.5rem;
    font-weight: 700;
    margin-bottom: 30px;
    text-transform: uppercase;
}

@keyframes fadeIn {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}
</style>