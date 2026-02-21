<template>
  <div class="min-h-screen bg-pink-50 p-8 font-sans text-gray-700">
    <header class="text-center mb-10">
      <h1 class="text-4xl font-bold text-pink-400 drop-shadow-sm">
        ✨ Clima ✨
      </h1>
      <p class="text-purple-400 font-medium">Consulta el tiempo con estilo </p>
    </header>

    <div class="max-w-md mx-auto mb-12">
      <label class="block mb-2 text-sm font-bold text-purple-300 ml-2">Selecciona una ciudad:</label>
      <select
        v-model="ciudadSeleccionada"
        @change="obtenerClima"
        class="w-full p-4 rounded-2xl border-4 border-white bg-white shadow-lg text-gray-500 focus:outline-none focus:ring-4 focus:ring-pink-200 transition-all appearance-none cursor-pointer"
      >
        <option v-for="ciudad in ciudades" :key="ciudad.nombre" :value="ciudad">
          {{ ciudad.emoji }} {{ ciudad.nombre }}
        </option>
      </select>
    </div>

    <div v-if="datosClima" class="flex flex-wrap justify-center gap-8 animate-bounce-short">

      <div class="bg-blue-100 p-8 rounded-3xl shadow-xl w-64 border-b-8 border-blue-200 flex flex-col items-center">
        <span class="bg-blue-400 text-white px-4 py-1 rounded-full text-xs font-bold mb-4">HOY</span>
        <div class="text-5xl mb-4">☀️</div>
        <h2 class="text-2xl font-bold text-blue-500">{{ ciudadSeleccionada.nombre }}</h2>
        <p class="text-4xl font-black text-blue-600 mt-2">{{ datosClima.current.temperature_2m }}°C</p>
        <p class="text-blue-400 mt-2 font-medium">¡Día radiante!</p>
      </div>

      <div class="bg-purple-100 p-8 rounded-3xl shadow-xl w-64 border-b-8 border-purple-200 flex flex-col items-center">
        <span class="bg-purple-400 text-white px-4 py-1 rounded-full text-xs font-bold mb-4">MAÑANA</span>
        <div class="text-5xl mb-4">☁️</div>
        <h2 class="text-2xl font-bold text-purple-500">{{ ciudadSeleccionada.nombre }}</h2>
        <p class="text-4xl font-black text-purple-600 mt-2">{{ datosClima.daily.temperature_2m_max[1] }}°C</p>
        <p class="text-purple-400 mt-2 font-medium">Prepárate ✨</p>
      </div>

    </div>

    <div v-else class="text-center text-pink-300 text-xl font-bold">
      Cargando Temperatura... ✨
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

// Lista de ciudades para el dropdown
const ciudades = [
  { nombre: 'Santiago', lat: -33.45, lon: -70.66, emoji: '🏔️' },
  { nombre: 'Tokio', lat: 35.68, lon: 139.65, emoji: '🌸' },
  { nombre: 'París', lat: 48.85, lon: 2.35, emoji: '🗼' },
  { nombre: 'Nueva York', lat: 40.71, lon: -74.00, emoji: '🍎' },
  { nombre: 'Seúl', lat: 37.56, lon: 126.97, emoji: '🎀' }
];

const ciudadSeleccionada = ref(ciudades[0]);
const datosClima = ref(null);

// Función para consumir la API
const obtenerClima = async () => {
  datosClima.value = null; // Reset para efecto de carga
  const lat = ciudadSeleccionada.value.lat;
  const lon = ciudadSeleccionada.value.lon;

  try {
    const response = await fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m&daily=temperature_2m_max&timezone=auto`
    );
    datosClima.value = await response.json();
  } catch (error) {
    console.error("Error al buscar el clima:", error);
  }
};

onMounted(obtenerClima);
</script>

<style>
/* Un toque de animación kawaii */
.animate-bounce-short {
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
</style>
