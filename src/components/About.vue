<script setup lang="ts">
import { onMounted } from 'vue'
import { createIcons, icons } from 'lucide'

onMounted(() => {
    createIcons({
        icons,
    })
})
</script>

<template>
    <section id="sobre-mi" class="bg-black text-white py-24 px-6">
        <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            <div class="relative flex justify-center">
                <div class="absolute w-80 h-80 bg-cyan-500/20 rounded-full blur-3xl"></div>
                <div data-aos="fade-left" class="relative bg-gray-900 border border-gray-800 rounded-3xl p-4">
                    <img src="../../public/img/login 1.png" alt="about" class="rounded-2xl w-full max-w-md" />
                </div>
            </div>
            <div>
                <div data-aos="fade-right" class="inline-flex items-center gap-2 bg-gray-900 border border-gray-800 px-4 py-2 rounded-full mb-8">
                    <i data-lucide="user"></i>
                    <span class="text-gray-300 text-sm">
                        Sobre mí
                    </span>
                </div>
                <h2 class="text-4xl md:text-5xl font-bold leading-tight mb-8">
                    Construyendo experiencias web modernas
                </h2>
                <p class="text-gray-400 leading-relaxed text-lg mb-6">
                    Soy desarrollador Full Stack enfocado en crear
                    aplicaciones modernas, escalables y profesionales.
                </p>
                <p class="text-gray-400 leading-relaxed text-lg mb-10">
                    Trabajo principalmente con Vue.js, React, TypeScript,
                    Laravel, FastAPI, Express.js desarrollando sistemas reales
                    con frontend y backend completo.
                </p>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div data-aos="zoom-in" class="bg-gray-900 border border-gray-800 rounded-2xl p-5 hover:border-cyan-400 transition">
                        <div
                            class="w-12 h-12 rounded-xl bg-black border border-gray-700 flex items-center justify-center mb-4">
                            <i data-lucide="monitor"></i>
                        </div>
                        <h3 class="font-semibold text-lg mb-2">
                            Frontend
                        </h3>
                        <p class="text-gray-400 text-sm">
                            Interfaces modernas y responsivas.
                        </p>
                    </div>
                    <div data-aos="zoom-in" class="bg-gray-900 border border-gray-800 rounded-2xl p-5 hover:border-purple-400 transition">
                        <div
                            class="w-12 h-12 rounded-xl bg-black border border-gray-700 flex items-center justify-center mb-4">
                            <i data-lucide="server"></i>
                        </div>
                        <h3 class="font-semibold text-lg mb-2">
                            Backend
                        </h3>
                        <p class="text-gray-400 text-sm">
                            APIs robustas y sistemas escalables.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>