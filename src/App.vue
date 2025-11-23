<template>
  <div class="min-vh-100 bg-light">
    <header class="bg-primary text-white py-4 shadow">
      <div class="container">
        <h1 class="display-4 fw-bold mb-0">
          <i class="bi bi-shop"></i>
          Catálogo de Productos
        </h1>
        <p class="lead mb-0">Explora nuestra colección de tecnología</p>
      </div>
    </header>

    <main class="container py-5">
      <CatalogoProductos />
    </main>
  </div>
</template>

<script setup>
import CatalogoProductos from './components/CatalogoProductos.vue'
</script>
