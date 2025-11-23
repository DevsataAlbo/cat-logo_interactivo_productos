<template>
  <div class="detalle-producto-container">
    <div class="card shadow-lg">
      <div class="card-header bg-primary text-white d-flex justify-content-between align-items-center">
        <h3 class="mb-0">
          <i class="bi bi-info-circle-fill me-2"></i>
          Detalle del Producto
        </h3>
        <button class="btn btn-light btn-sm" @click="$emit('cerrar')">
          <i class="bi bi-x-lg"></i>
        </button>
      </div>

      <div class="card-body">
        <div class="row">
          <div class="col-md-5">
            <img :src="producto.imagen" :alt="producto.nombre" class="img-fluid rounded shadow-sm" />
            <div v-if="producto.stock === 0" class="alert alert-danger mt-3">
              <i class="bi bi-exclamation-triangle-fill me-2"></i>
              Producto agotado
            </div>
          </div>

          <div class="col-md-7">
            <h2 class="fw-bold mb-3">{{ producto.nombre }}</h2>

            <div class="mb-4">
              <span class="badge bg-info me-2">ID: {{ producto.id }}</span>
              <span
                class="badge"
                :class="producto.stock > 0 ? 'bg-success' : 'bg-danger'">
                {{ producto.stock > 0 ? `${producto.stock} disponibles` : 'Agotado' }}
              </span>
            </div>

            <p class="lead text-muted mb-4">{{ producto.descripcion }}</p>

            <div class="mb-4">
              <h3 class="text-primary fw-bold">${{ producto.precio }}</h3>
            </div>

            <div class="caracteristicas mb-4">
              <h5 class="fw-bold mb-3">Características:</h5>
              <ul class="list-unstyled">
                <li class="mb-2">
                  <i class="bi bi-check-circle-fill text-success me-2"></i>
                  Alta calidad garantizada
                </li>
                <li class="mb-2">
                  <i class="bi bi-check-circle-fill text-success me-2"></i>
                  Garantía de 1 año
                </li>
                <li class="mb-2">
                  <i class="bi bi-check-circle-fill text-success me-2"></i>
                  Envío gratuito en compras superiores a $200
                </li>
              </ul>
            </div>

            <div class="d-grid gap-2">
              <button
                class="btn btn-primary btn-lg"
                :disabled="producto.stock === 0"
                @click="agregarYCerrar">
                <i class="bi bi-cart-plus me-2"></i>
                Agregar al carrito
              </button>
              <button class="btn btn-outline-secondary" @click="$emit('cerrar')">
                Volver al catálogo
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  producto: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['cerrar', 'agregar-al-carrito'])

const agregarYCerrar = () => {
  emit('agregar-al-carrito', props.producto.id)
  emit('cerrar')
}
</script>

<style scoped>
.detalle-producto-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 20px;
  overflow-y: auto;
}

.card {
  max-width: 900px;
  width: 100%;
  margin: auto;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

img {
  max-height: 400px;
  object-fit: cover;
  width: 100%;
}

.caracteristicas li {
  font-size: 1rem;
}
</style>
