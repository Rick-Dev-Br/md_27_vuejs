<template>
  <div class="app" :class="{ 'dark-mode': darkMode }">
    <button @click="darkMode = !darkMode" class="btn btn-sm btn-dark mb-3">
      {{ darkMode ? '☀️ Light' : '🌙 Dark' }}
    </button>
    <Calculator />
  </div>
</template>

<script setup>
import Calculator from './components/Calculator.vue';
import { ref } from 'vue';

const darkMode = ref(false);
</script>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #f8f9fa;
  padding: 20px;
  transition: background-color 0.3s;
}
</style>

<style>
/* Adicione estas regras */
.dark-mode {
  background-color: #121212 !important;
  color: white;
}

.dark-mode .card,
.dark-mode .card-header,
.dark-mode .card-body {
  background-color: #1e1e1e;
  color: white;
}

/* Garante que o texto seja visível no modo claro */
.app {
  color: #212529; /* Cor escura do Bootstrap para texto */
}

/* Estilos específicos para labels */
.form-label {
  color: inherit; /* Herda a cor do contexto */
}

/* Estilos para o histórico */
.list-group-item {
  color: inherit;
  background-color: inherit;
}
</style>