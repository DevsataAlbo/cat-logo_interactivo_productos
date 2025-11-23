<template>
  <div>
    <!-- Carrito de compras -->
    <div v-if="carrito.length > 0" class="alert alert-success mb-4 d-flex justify-content-between align-items-center">
      <div>
        <i class="bi bi-cart-check-fill me-2"></i>
        <strong>Carrito:</strong> {{ carrito.length }} producto(s)
      </div>
      <button class="btn btn-sm btn-outline-success" @click="verCarrito">
        Ver carrito
      </button>
    </div>

    <!-- Grid de productos -->
    <div v-if="!productoSeleccionado" class="row g-4">
      <div
        v-for="producto in productos"
        :key="producto.id"
        class="col-12 col-md-6 col-lg-4">
        <TarjetaProducto
          :id="producto.id"
          :nombre="producto.nombre"
          :precio="producto.precio"
          :imagen="producto.imagen"
          :stock="producto.stock"
          :descripcion="producto.descripcion"
          @agregar-al-carrito="agregarAlCarrito"
          @ver-detalle="mostrarDetalle">
          <!-- Slot personalizado para etiquetas especiales -->
          <template v-if="producto.oferta">
            <div class="badge bg-danger">
              <i class="bi bi-tag-fill"></i> OFERTA
            </div>
          </template>
          <template v-else-if="producto.recomendado">
            <div class="badge bg-warning text-dark">
              <i class="bi bi-star-fill"></i> RECOMENDADO
            </div>
          </template>
        </TarjetaProducto>
      </div>
    </div>

    <!-- Componente dinámico: Detalle del producto -->
    <component
      :is="componenteActivo"
      v-if="productoSeleccionado"
      :producto="productoSeleccionado"
      @cerrar="cerrarDetalle"
      @agregar-al-carrito="agregarAlCarrito" />
  </div>
</template>

<script setup>
import { ref, shallowRef } from 'vue'
import TarjetaProducto from './TarjetaProducto.vue'
import DetalleProducto from './DetalleProducto.vue'

// Datos de productos
const productos = ref([
  {
    id: 1,
    nombre: 'Laptop HP Pavilion',
    precio: 899.99,
    imagen: 'https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=400',
    stock: 5,
    descripcion: 'Laptop potente con procesador Intel Core i7, 16GB RAM y SSD de 512GB',
    oferta: true,
    recomendado: false
  },
  {
    id: 2,
    nombre: 'Mouse Logitech MX Master',
    precio: 99.99,
    imagen: 'https://images.unsplash.com/photo-1527864550417-7fd91fc51a46?w=400',
    stock: 0,
    descripcion: 'Mouse ergonómico inalámbrico con sensor de alta precisión',
    oferta: false,
    recomendado: false
  },
  {
    id: 3,
    nombre: 'Teclado Mecánico RGB',
    precio: 149.99,
    imagen: 'https://images.unsplash.com/photo-1587829741301-dc798b83add3?w=400',
    stock: 12,
    descripcion: 'Teclado mecánico con switches Cherry MX, iluminación RGB personalizable',
    oferta: false,
    recomendado: true
  },
  {
    id: 4,
    nombre: 'Monitor 4K 27 pulgadas',
    precio: 499.99,
    imagen: 'https://images.unsplash.com/photo-1527443224154-c4a3942d3acf?w=400',
    stock: 8,
    descripcion: 'Monitor profesional 4K con HDR, ideal para diseño y edición',
    oferta: true,
    recomendado: true
  },
  {
    id: 5,
    nombre: 'Webcam HD 1080p',
    precio: 79.99,
    imagen: 'https://images.unsplash.com/photo-1587825140708-dfaf72ae4b04?w=400',
    stock: 15,
    descripcion: 'Cámara web Full HD con micrófono integrado y enfoque automático',
    oferta: false,
    recomendado: false
  },
  {
    id: 6,
    nombre: 'Auriculares Sony WH-1000XM4',
    precio: 349.99,
    imagen: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400',
    stock: 0,
    descripcion: 'Auriculares premium con cancelación de ruido activa y sonido de alta calidad',
    oferta: false,
    recomendado: true
  }
])

// Estado del carrito
const carrito = ref([])

// Componente dinámico
const componenteActivo = shallowRef(null)
const productoSeleccionado = ref(null)

// Agregar al carrito
const agregarAlCarrito = (id) => {
  const producto = productos.value.find(p => p.id === id)
  if (producto && producto.stock > 0) {
    carrito.value.push(producto)
    console.log(`Producto agregado al carrito: ${producto.nombre}`)
  } else {
    alert('Producto sin stock disponible')
  }
}

// Mostrar detalle del producto
const mostrarDetalle = (id) => {
  productoSeleccionado.value = productos.value.find(p => p.id === id)
  componenteActivo.value = DetalleProducto
}

// Cerrar detalle
const cerrarDetalle = () => {
  productoSeleccionado.value = null
  componenteActivo.value = null
}

// Ver carrito
const verCarrito = () => {
  const nombres = carrito.value.map(p => p.nombre).join(', ')
  alert(`Productos en el carrito:\n${nombres}`)
}
</script>
