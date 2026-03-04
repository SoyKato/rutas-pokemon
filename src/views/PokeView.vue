<script setup>
import axios from 'axios'
import { useRoute, useRouter } from 'vue-router';
import { ref } from 'vue';

const route = useRoute()
const router = useRouter()
const pokemonData = ref(null)
const pokemonSpecies = ref(null)
const weaknesses = ref([])
const moves = ref([])

const back = () => {
    router.push('/pokemon')
}

const getData = async () => {
    try {
        const { data } = await axios.get(`https://pokeapi.co/api/v2/pokemon/${route.params.name}`)
        pokemonData.value = data
        console.log(data);
        
        const speciesResponse = await axios.get(data.species.url)
        pokemonSpecies.value = speciesResponse.data
        
        moves.value = data.moves.slice(0, 4).map(m => m.move.name)
        
        await getWeaknesses(data.types)
        
    } catch (error) {
        console.log(error);
    }
}

const getWeaknesses = async (types) => {
    try {
        const typeUrls = types.map(t => t.type.url)
        const typeResponses = await Promise.all(typeUrls.map(url => axios.get(url)))
        
        const allWeaknesses = new Set()
        
        typeResponses.forEach(response => {
            const damageRelations = response.data.damage_relations
            damageRelations.double_damage_from.forEach(type => {
                allWeaknesses.add(type.name)
            })
        })
        
        weaknesses.value = Array.from(allWeaknesses)
    } catch (error) {
        console.log(error)
    }
}

getData()
</script>

<template>
    <div v-if="pokemonData" class="min-h-screen bg-gradient-to-br from-[#1e3c72] to-[#2a5298] flex flex-col items-center p-8">
        <button 
            @click="back" 
            class="self-start mb-8 px-6 py-3 bg-white rounded-lg font-bold text-lg shadow-md hover:bg-gray-100 hover:-translate-x-1 transition-all duration-300"
        >
            ← Volver a la lista
        </button>
        
        <div class="w-full max-w-4xl bg-[#dc0a2d] rounded-[30px_30px_20px_20px] p-6 shadow-[0_20px_0_#7e051b,0_30px_40px_rgba(0,0,0,0.4)]">
            <!-- Panel Superior con LEDs -->
            <div class="flex justify-between items-center mb-6 px-2">
                <div class="flex gap-3">
                    <div class="w-5 h-5 rounded-full bg-[#3a6ea5] shadow-[0_0_10px_#3a6ea5]"></div>
                    <div class="w-5 h-5 rounded-full bg-[#ff4444] shadow-[0_0_10px_#ff4444]"></div>
                    <div class="w-5 h-5 rounded-full bg-[#ffbb33] shadow-[0_0_10px_#ffbb33]"></div>
                    <div class="w-5 h-5 rounded-full bg-[#00C851] shadow-[0_0_10px_#00C851]"></div>
                </div>
                <div class="grid grid-cols-3 gap-1 w-15">
                    <span v-for="n in 9" :key="n" class="w-3 h-3 bg-[#4a4a4a] rounded-sm"></span>
                </div>
            </div>

            <!-- Cuerpo principal de la Pokédex -->
            <div class="grid grid-cols-1 lg:grid-cols-[1.2fr_0.8fr] gap-6 mb-6">
                <!-- Panel Izquierdo - Pantalla principal -->
                <div class="flex flex-col gap-5">
                    <div class="bg-[#2d3a4a] rounded-2xl p-5 border-4 border-[#1a232f] shadow-inner">
                        <div class="flex justify-between mb-5 text-[#4ec0b4] font-mono text-lg">
                            <span class="bg-[#1a232f] px-3 py-1 rounded-full">POKÉDEX</span>
                            <span class="bg-[#1a232f] px-3 py-1 rounded-full">PRO 2024</span>
                        </div>
                        
                        <div class="bg-[#98cb98] rounded-xl p-6 border-4 border-[#5a9e5a]">
                            <div class="bg-gradient-to-br from-[#7ab07a] to-[#5a9e5a] rounded-xl p-5 mb-5 flex justify-center items-center">
                                <img 
                                    :src="pokemonData.sprites.other['official-artwork'].front_default" 
                                    :alt="pokemonData.name"
                                    class="w-64 h-64 object-contain image-rendering-pixelated drop-shadow-lg"
                                >
                            </div>
                            
                            <div class="flex justify-between items-center bg-gray-100 p-4 rounded-lg">
                                <div class="bg-[#2d3a4a] text-[#4ec0b4] px-4 py-2 rounded-full font-bold text-xl font-mono">
                                    #{{ pokemonSpecies?.pokedex_numbers[0]?.entry_number.toString().padStart(3, '0') || '???' }}
                                </div>
                                <h2 class="text-3xl capitalize text-[#2d3a4a] m-0">{{ pokemonData.name }}</h2>
                            </div>
                        </div>
                        
                        <div class="flex gap-2 mt-4 justify-center">
                            <div v-for="n in 3" :key="n" class="w-2.5 h-2.5 bg-[#4ec0b4] rounded-full opacity-50"></div>
                        </div>
                    </div>

                    <!-- Pantalla secundaria para tipos y debilidades -->
                    <div class="bg-[#2d3a4a] rounded-xl p-5 border-4 border-[#1a232f] grid grid-cols-2 gap-4">
                        <div class="bg-[#1a232f] p-4 rounded-lg">
                            <h3 class="text-[#4ec0b4] text-sm mb-2 text-center font-mono">TIPO</h3>
                            <div class="flex flex-wrap gap-1 justify-center">
                                <span 
                                    v-for="type in pokemonData.types" 
                                    :key="type.type.name" 
                                    :class="[`bg-${type.type.name}`, 'px-3 py-1.5 rounded-full text-white text-sm font-bold shadow-sm']"
                                >
                                    {{ type.type.name.toUpperCase() }}
                                </span>
                            </div>
                        </div>
                        
                        <div class="bg-[#1a232f] p-4 rounded-lg">
                            <h3 class="text-[#4ec0b4] text-sm mb-2 text-center font-mono">DEBILIDAD</h3>
                            <div class="flex flex-wrap gap-1 justify-center">
                                <span 
                                    v-for="weakness in weaknesses" 
                                    :key="weakness" 
                                    :class="[`bg-${weakness}`, 'px-2 py-1 rounded-full text-white text-xs font-bold shadow-sm']"
                                >
                                    {{ weakness.toUpperCase() }}
                                </span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Panel Derecho - Movimientos y controles -->
                <div class="flex flex-col gap-5">
                    <div class="bg-[#2d3a4a] rounded-2xl p-5 border-4 border-[#1a232f] flex-1">
                        <h3 class="text-[#4ec0b4] text-center text-xl mb-5 font-mono bg-[#1a232f] py-2 rounded-full">
                            MOVIMIENTOS
                        </h3>
                        <div class="flex flex-col gap-3">
                            <div 
                                v-for="(move, index) in moves" 
                                :key="move" 
                                class="bg-[#1a232f] p-3 rounded-lg flex justify-between items-center text-[#4ec0b4] font-mono border-l-4 border-[#4ec0b4]"
                            >
                                <span class="font-bold text-lg text-[#98cb98]">
                                    {{ (index + 1).toString().padStart(2, '0') }}
                                </span>
                                <span class="flex-1 ml-4 capitalize text-lg">
                                    {{ move.replace('-', ' ') }}
                                </span>
                                <span class="bg-[#4ec0b4] text-[#1a232f] px-2 py-1 rounded-lg font-bold text-sm">
                                    PP
                                </span>
                            </div>
                        </div>
                    </div>

                    <!-- Panel de control -->
                    <div class="bg-[#1a232f] rounded-2xl p-6 flex flex-col md:flex-row justify-between items-center gap-5">
                        <div class="relative w-30 h-30">
                            <div class="absolute top-0 left-[42.5px] w-9 h-9 bg-[#4a4a4a] rounded-t-lg"></div>
                            <div class="absolute bottom-0 left-[42.5px] w-9 h-9 bg-[#4a4a4a] rounded-b-lg"></div>
                            <div class="absolute left-0 top-[42.5px] w-9 h-9 bg-[#4a4a4a] rounded-l-lg"></div>
                            <div class="absolute right-0 top-[42.5px] w-9 h-9 bg-[#4a4a4a] rounded-r-lg"></div>
                            <div class="absolute top-[42.5px] left-[42.5px] w-9 h-9 bg-[#333] rounded-lg"></div>
                        </div>
                        
                        <div class="flex gap-5">
                            <div class="w-12 h-12 rounded-full bg-[#3a6ea5] shadow-[0_5px_0_#1d3f5e]"></div>
                            <div class="w-12 h-12 rounded-full bg-[#e33535] shadow-[0_5px_0_#9e2020]"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Panel Inferior -->
            <div class="flex justify-between items-center px-8 pt-5">
                <div class="w-4 h-4 bg-[#4ec0b4] rounded-full shadow-[0_0_10px_#4ec0b4]"></div>
                <div class="w-24 h-7 bg-[#1a232f] rounded-2xl relative overflow-hidden">
                    <div class="absolute inset-1 bg-[repeating-linear-gradient(90deg,#4a4a4a,#4a4a4a_4px,#2d3a4a_4px,#2d3a4a_8px)] rounded-lg"></div>
                </div>
            </div>
        </div>
    </div>
</template>

<style>
/* Colores de tipos para Tailwind */
.bg-normal { background-color: #A8A878; }
.bg-fire { background-color: #F08030; }
.bg-water { background-color: #6890F0; }
.bg-electric { background-color: #F8D030; }
.bg-grass { background-color: #78C850; }
.bg-ice { background-color: #98D8D8; }
.bg-fighting { background-color: #C03028; }
.bg-poison { background-color: #A040A0; }
.bg-ground { background-color: #E0C068; }
.bg-flying { background-color: #A890F0; }
.bg-psychic { background-color: #F85888; }
.bg-bug { background-color: #A8B820; }
.bg-rock { background-color: #B8A038; }
.bg-ghost { background-color: #705898; }
.bg-dragon { background-color: #7038F8; }
.bg-dark { background-color: #705848; }
.bg-steel { background-color: #B8B8D0; }
.bg-fairy { background-color: #EE99AC; }

.image-rendering-pixelated {
    image-rendering: pixelated;
}
</style>