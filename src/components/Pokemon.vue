<script setup>
import axios from 'axios';
import { ref, computed, watch } from 'vue';
import { RouterLink } from 'vue-router';

const pokemons = ref([])
const allPokemons = ref([]) // Guardamos todos los pokemons para búsqueda
const searchQuery = ref('')
const loading = ref(true)

// Variables de paginación
const currentPage = ref(1)
const itemsPerPage = ref(20) // Pokemons por página
const totalPages = ref(0)

const getData = async() => {
    try{
        loading.value = true
        // Obtenemos más pokemons para tener suficiente para paginar
        const data = await axios.get('https://pokeapi.co/api/v2/pokemon/?limit=150&offset=0')
        allPokemons.value = data.data.results
        pokemons.value = allPokemons.value
        totalPages.value = Math.ceil(allPokemons.value.length / itemsPerPage.value)
        loading.value = false
    }catch(error){
        console.log(error)
        loading.value = false
    }
}

// Computed property para filtrar pokemons
const filteredPokemons = computed(() => {
    if (!searchQuery.value) {
        return allPokemons.value
    }
    
    return allPokemons.value.filter(pokemon => 
        pokemon.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
        pokemon.url.split('/')[6].includes(searchQuery.value)
    )
})

// Computed property para obtener los pokemons de la página actual
const paginatedPokemons = computed(() => {
    const start = (currentPage.value - 1) * itemsPerPage.value
    const end = start + itemsPerPage.value
    return filteredPokemons.value.slice(start, end)
})

// Watch para resetear la página cuando se busca
watch(searchQuery, () => {
    currentPage.value = 1
    totalPages.value = Math.ceil(filteredPokemons.value.length / itemsPerPage.value)
})

// Watch para actualizar totalPages cuando cambia filteredPokemons
watch(filteredPokemons, (newVal) => {
    totalPages.value = Math.ceil(newVal.length / itemsPerPage.value)
    if (currentPage.value > totalPages.value) {
        currentPage.value = totalPages.value || 1
    }
})

// Métodos de paginación
const nextPage = () => {
    if (currentPage.value < totalPages.value) {
        currentPage.value++
        window.scrollTo({ top: 0, behavior: 'smooth' })
    }
}

const prevPage = () => {
    if (currentPage.value > 1) {
        currentPage.value--
        window.scrollTo({ top: 0, behavior: 'smooth' })
    }
}

const goToPage = (page) => {
    currentPage.value = page
    window.scrollTo({ top: 0, behavior: 'smooth' })
}

getData()
</script>

<template>
    <div class="min-h-screen bg-gradient-to-br from-[#667eea] to-[#764ba2] p-5">
        <h1 class="text-center text-white text-5xl md:text-6xl font-black [text-shadow:3px_3px_0_rgba(0,0,0,0.2)] mb-8 font-sans">
            Pokédex
        </h1>
        
        <!-- Barra de búsqueda -->
        <div class="max-w-2xl mx-auto mb-8">
            <div class="relative w-full">
                <input 
                    type="text" 
                    v-model="searchQuery" 
                    placeholder="Buscar Pokémon por nombre o número..."
                    class="w-full py-4 px-6 pl-14 text-lg rounded-full bg-white shadow-lg focus:outline-none focus:shadow-2xl focus:scale-[1.02] transition-all duration-300 placeholder:text-gray-400"
                />
                <span class="absolute left-5 top-1/2 -translate-y-1/2 text-xl opacity-60">🔍</span>
            </div>
            <div v-if="!loading" class="text-center mt-2.5 text-white text-sm [text-shadow:1px_1px_2px_rgba(0,0,0,0.3)]">
                Mostrando {{ filteredPokemons.length }} de {{ allPokemons.length }} Pokémon
                <span v-if="filteredPokemons.length > itemsPerPage" class="ml-2.5 text-[#ffd700]">
                    | Página {{ currentPage }} de {{ totalPages }}
                </span>
            </div>
        </div>

        <!-- Loading spinner -->
        <div v-if="loading" class="text-center py-12 text-white">
            <div class="w-12 h-12 border-4 border-white/30 border-t-white rounded-full animate-spin mx-auto mb-5"></div>
            <p>Cargando Pokémon...</p>
        </div>

        <!-- Grid de Pokémon -->
        <div v-else class="grid grid-cols-[repeat(auto-fill,minmax(200px,1fr))] gap-5 max-w-7xl mx-auto mb-8">
            <div 
                v-for="pokemon in paginatedPokemons" 
                :key="pokemon.name" 
                class="bg-white rounded-xl p-4 shadow-lg hover:-translate-y-1 hover:shadow-2xl transition-all duration-300 animate-[fadeIn_0.5s_ease] group"
            >
                <router-link :to="`/pokemon/${pokemon.name}`" class="no-underline text-gray-800 flex flex-col items-center gap-2.5">
                    <div class="text-sm text-gray-600 font-bold">#{{ pokemon.url.split('/')[6] }}</div>
                    <div class="text-xl capitalize font-bold text-gray-800">{{ pokemon.name }}</div>
                    <div class="text-2xl text-[#667eea] group-hover:translate-x-1 transition-transform duration-300">→</div>
                </router-link>
            </div>
        </div>

        <!-- Controles de paginación -->
        <div v-if="!loading && filteredPokemons.length > itemsPerPage" class="flex justify-center items-center gap-5 my-8 flex-wrap">
            <button 
                @click="prevPage" 
                :disabled="currentPage === 1"
                class="px-5 py-2.5 rounded-lg bg-white text-[#667eea] font-bold cursor-pointer disabled:opacity-50 disabled:cursor-not-allowed hover:bg-gray-100 hover:-translate-y-0.5 hover:shadow-lg transition-all duration-300 shadow-md"
            >
                ← Anterior
            </button>
            
            <div class="flex gap-1 flex-wrap justify-center">
                <button 
                    v-for="page in totalPages" 
                    :key="page"
                    @click="goToPage(page)"
                    :class="[
                        'w-10 h-10 rounded-lg font-bold transition-all duration-300 shadow-md',
                        currentPage === page 
                            ? 'bg-[#667eea] text-white shadow-[0_4px_10px_rgba(102,126,234,0.4)]' 
                            : 'bg-white text-[#667eea] hover:bg-gray-100 hover:-translate-y-0.5'
                    ]"
                    v-show="
                        page === 1 || 
                        page === totalPages || 
                        (page >= currentPage - 2 && page <= currentPage + 2)
                    "
                >
                    {{ page }}
                </button>
            </div>
            
            <button 
                @click="nextPage" 
                :disabled="currentPage === totalPages"
                class="px-5 py-2.5 rounded-lg bg-white text-[#667eea] font-bold cursor-pointer disabled:opacity-50 disabled:cursor-not-allowed hover:bg-gray-100 hover:-translate-y-0.5 hover:shadow-lg transition-all duration-300 shadow-md"
            >
                Siguiente →
            </button>
        </div>

        <!-- Selector de items por página -->
        <div v-if="!loading && filteredPokemons.length > 0" class="flex justify-center items-center gap-2.5 my-5 text-white text-sm">
            <label>Pokémons por página:</label>
            <select 
                v-model="itemsPerPage" 
                @change="currentPage = 1"
                class="px-2.5 py-1 rounded border-none bg-white text-[#667eea] font-bold cursor-pointer outline-none hover:bg-gray-100"
            >
                <option value="10">10</option>
                <option value="20">20</option>
                <option value="30">30</option>
                <option value="50">50</option>
                <option value="100">100</option>
            </select>
        </div>

        <!-- Mensaje cuando no hay resultados -->
        <div v-if="!loading && filteredPokemons.length === 0" class="text-center py-12 text-white bg-white/10 rounded-xl max-w-md mx-auto">
            <p>No se encontraron Pokémon para "{{ searchQuery }}"</p>
            <button 
                @click="searchQuery = ''" 
                class="mt-4 px-5 py-2.5 bg-white border-none rounded-3xl text-[#764ba2] font-bold cursor-pointer hover:scale-105 hover:shadow-lg transition-all duration-300"
            >
                Limpiar búsqueda
            </button>
        </div>
    </div>
</template>

<style>
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes slideIn {
    from {
        opacity: 0;
        transform: scale(0.9);
    }
    to {
        opacity: 1;
        transform: scale(1);
    }
}

.pokemon-card {
    animation: slideIn 0.3s ease;
}
</style>