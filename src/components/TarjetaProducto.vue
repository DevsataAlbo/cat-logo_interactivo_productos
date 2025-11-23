<template>
  <div class="card h-100 shadow-sm tarjeta-producto" :class="claseStock">
    <div class="position-relative">
      <img :src="imagen" class="card-img-top" :alt="nombre" />
      <div v-if="stock === 0" class="sin-stock-overlay">
        <span class="badge bg-dark">SIN STOCK</span>
      </div>
    </div>

    <div class="card-body d-flex flex-column">
      <h5 class="card-title fw-bold">{{ nombre }}</h5>
      <p class="card-text text-muted flex-grow-1">{{ descripcion }}</p>

      <div class="mb-3">
        <div class="d-flex justify-content-between align-items-center mb-2">
          <span class="h4 mb-0 text-primary">${{ precio }}</span>
          <span class="badge" :style="estiloStock">
            {{ stock > 0 ? `Stock: ${stock}` : 'Agotado' }}
          </span>
        </div>
      </div>

      <!-- Slot para contenido personalizado -->
      <div class="mb-3">
        <slot></slot>
      </div>

      <div class="d-grid gap-2">
        <button
          class="btn btn-primary"
          :disabled="stock === 0"
          @click="emitirAgregarCarrito">
          <i class="bi bi-cart-plus"></i>
          Agregar al carrito
        </button>
        <button class="btn btn-outline-secondary btn-sm" @click="emitirVerDetalle">
          <i class="bi bi-eye"></i>
          Ver detalle
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, onBeforeMount, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  id: {
    type: Number,
    required: true
  },
  nombre: {
    type: String,
    required: true
  },
  precio: {
    type: Number,
    required: true
  },
  imagen: {
    type: String,
    required: true
  },
  stock: {
    type: Number,
    required: true,
    default: 0
  },
  descripcion: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['agregar-al-carrito', 'ver-detalle'])

// Estilos dinámicos según stock
const claseStock = computed(() => ({
  'border-success': props.stock > 10,
  'border-warning': props.stock > 0 && props.stock <= 10,
  'border-danger': props.stock === 0,
  'opacity-75': props.stock === 0
}))

const estiloStock = computed(() => ({
  backgroundColor: props.stock > 10 ? '#198754' : props.stock > 0 ? '#ffc107' : '#dc3545',
  color: props.stock > 0 && props.stock <= 10 ? '#000' : '#fff'
}))

// Emitir eventos
const emitirAgregarCarrito = () => {
  emit('agregar-al-carrito', props.id)
}

const emitirVerDetalle = () => {
  emit('ver-detalle', props.id)
}

// Ciclo de vida: onBeforeMount (equivalente a created en Options API)
onBeforeMount(() => {
  console.log(`[CICLO DE VIDA] onBeforeMount - TarjetaProducto "${props.nombre}" está por ser montada`)
})

// Ciclo de vida: onMounted
onMounted(() => {
  console.log(`[CICLO DE VIDA] onMounted - TarjetaProducto "${props.nombre}" ha sido montada correctamente`)
})

// Ciclo de vida: onUnmounted (equivalente a destroyed en Options API)
onUnmounted(() => {
  console.log(`[CICLO DE VIDA] onUnmounted - TarjetaProducto "${props.nombre}" ha sido destruida`)
})
</script>

<style scoped>
.tarjeta-producto {
  transition: all 0.3s ease;
  border-width: 2px;
}

.tarjeta-producto:hover {
  transform: translateY(-5px);
  box-shadow: 0 0.5rem 1.5rem rgba(0, 0, 0, 0.15) !important;
}

.card-img-top {
  height: 200px;
  object-fit: cover;
}

.sin-stock-overlay {
  position: absolute;
  top: 10px;
  right: 10px;
}

.card-title {
  color: #2c3e50;
  font-size: 1.1rem;
}

.card-text {
  font-size: 0.9rem;
  line-height: 1.5;
}

.btn:disabled {
  cursor: not-allowed;
}
</style>
