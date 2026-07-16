<script setup>

defineProps({
  titulo: {
    type: String,
    required: true,
  },
  subtitulo: {
    type: String,
    default: '',
  },
})
</script>

<template>
  <header class="encabezado">
    <h1 class="encabezado__titulo">{{ titulo }}</h1>
    <p class="encabezado__subtitulo">{{ subtitulo }}</p>
  </header>
</template>

<style scoped>
.encabezado {
  background-color: #1d4ed8;
  color: #ffffff;
  padding: 24px 20px;
  border-radius: 10px;
  text-align: center;
  margin-bottom: 24px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
}

.encabezado__titulo {
  font-size: 1.8rem;
  margin-bottom: 6px;
}

.encabezado__subtitulo {
  font-size: 1rem;
  opacity: 0.9;
}
</style>
