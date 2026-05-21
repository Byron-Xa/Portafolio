<script setup lang="ts">
import { onMounted } from 'vue'
import { createIcons, icons } from 'lucide'

const contact = {
    name: 'Tnlgo. Byron Xavier Casas',
    phone: '0998871749',
    message: 'Hola! vi tu portfolio y quiero hablar contigo sobre un proyecto.'
}

const abrirWhatapp = () => {
    const phone = contact.phone.substring(1)

    const url = `https://wa.me/+593${phone}?text=${encodeURIComponent(contact.message)}`

    window.open(url, '_blank')
}

onMounted(() => {
    createIcons({
        icons,
    })
})

</script>

<template>
    <section id="inicio" class="relative min-h-screen bg-black text-white flex items-center overflow-hidden">
        <div class="absolute top-0 left-0 w-[500px] h-[500px] bg-purple-500/20 rounded-full blur-3xl"></div>
        <div class="absolute bottom-0 right-0 w-[500px] h-[500px] bg-cyan-500/20 rounded-full blur-3xl"></div>
        <div class="relative z-10 max-w-7xl mx-auto px-6 grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            <div>
                <div data-aos="flip-up"
                    class="inline-flex items-center gap-2 border border-gray-800 bg-gray-900 px-4 py-2 rounded-full mb-8">
                    <i data-lucide="sparkles"></i>

                    <span class="text-sm text-gray-300">
                        Disponible para trabajar
                    </span>
                </div>

                <h1 data-aos="flip-up" class="text-5xl md:text-7xl font-black leading-tight mb-8">
                    Full Stack
                    <span class="bg-gradient-to-r from-purple-400 to-cyan-400 bg-clip-text text-transparent">
                        Developer
                    </span>
                </h1>

                <p class="text-gray-400 text-lg leading-relaxed max-w-2xl mb-10">
                    Desarrollo aplicaciones modernas, escalables y
                    profesionales utilizando Vue.js, React, TypeScript,
                    Laravel, Express.js, Codeigniter y FastAPI.
                </p>

                <div data-aos="zoom-in" class="flex flex-wrap gap-4 mb-14">

                    <a href="#proyectos"
                        class="bg-white text-black px-7 py-4 rounded-2xl font-semibold hover:scale-105 transition">
                        Ver Proyectos
                    </a>

                    <button @click="abrirWhatapp"
                        class="flex items-center gap-3 border border-green-500/40 bg-green-500/10 px-7 py-4 rounded-2xl hover:bg-green-500 hover:text-black transition">

                        <i data-lucide="message-circle"></i>

                        WhatsApp

                    </button>

                </div>

                <div data-aos="zoom-in" class="flex flex-wrap gap-10">

                    <div>
                        <h3 class="text-3xl font-bold">
                            +5
                        </h3>

                        <p class="text-gray-400">
                            Proyectos
                        </p>
                    </div>

                    <div>
                        <h3 class="text-3xl font-bold">
                            Full Stack
                        </h3>

                        <p class="text-gray-400">
                            Developer
                        </p>
                    </div>

                    <div>
                        <h3 class="text-3xl font-bold">
                            Vue + Express + MySQL
                        </h3>

                        <p class="text-gray-400">
                            Stack Principal
                        </p>
                    </div>

                </div>

            </div>
            <div data-aos="zoom-in" class="relative flex justify-center">
                <div class="absolute w-80 h-80 bg-purple-500/30 rounded-full blur-3xl"></div>
                <div class="relative bg-gray-900 border border-gray-800 rounded-3xl p-8 backdrop-blur-xl">
                    <img src="../../public/img/dashboard-1.png" alt="Byron Xavier Casas"
                        class="w-full h-full rounded-3xl object-cover">
                </div>
            </div>
        </div>
    </section>

</template>