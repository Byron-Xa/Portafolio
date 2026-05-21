<script setup lang="ts">
import { createIcons, icons } from 'lucide'
import { onMounted } from 'vue'

onMounted(() => {
    createIcons({
        icons,
    })
})

const projects = [
    {
        title: 'Sistema de Invetario y ventas',
        description: 'Sistema de Invetario y ventas con control de productos, categorias, clientes, pedidos, facturas y movimientos',
        image: '.../../public/img/dashboard-1.png',
        github: 'https://github.com/Byron-Xa/Proyect',
        demo: 'https://invetarioproyect.netlify.app/',
        techs: ['Vue.js', 'Express.js', 'MySql', 'TailwindCSS']
    },
    {
        title: 'Sistema Academico',
        description: 'Plataforma académica con gestión de alumnos, notas y reportes PDF',
        image: 'https://i.imgur.com/0j5q9jU.png',
        github: 'https://github.com/Byron-Xa/Academic-System',
        techs: ['Vue.js', 'Codeigniter', 'MariaDB', 'TailwindCSS']
    }
]
</script>
<template>
    <section id="proyectos" class="bg-black text-white py-24 px-6">
        <div data-aos="fade-up" class="text-center mb-20">
            <h2 class="text-4-xl font-bold mb-4">Proyectos</h2>
            <p class="text-gray-400">Algunos de mis proyectos</p>
        </div>
        <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-10">
            <div class="absolute w-90 h-100 bg-cyan-400/20 rounded-full blur-3xl"></div>
            <div class="absolute right-0 w-100 h-90 bg-purple-500/20 rounded-full blur-3xl"></div>
            <div v-for="project in projects" :key="project.title" data-aos="zoom-in"
                class="group bg-gray-900 border-grayy-800 rounded-3xl overflow-hidden hover:border-gray-600 transition duration-300">
                <div class="overflow-hidden">
                    <img :src="project.image" :alt="project.title"
                        class="w-full h-64 object-cover group-hover:scale-110 transition duration-500" />
                </div>

                <div class="p-6">
                    <h3 class="text-2xl font-bold mb-4">{{ project.title }}</h3>
                    <p class="text-gray-400 mb-6 leading-relaxed">{{ project.description }}</p>
                </div>
                <div class="flex flex-wrap gap-3 mb-8">
                    <span v-for="tech in project.techs" :key="tech">{{ tech }}</span>
                </div>
                <div class="flex gap-4">
                    <a :href="project.github"
                        class="flex items-center gap-2 bg-white text-black px-5 py-3 rounded-xl font-semibold hover:scale-105 transition">
                        <i data-lucide="computer"></i>
                        Ver proyecto
                    </a>
                    <a :href="project.demo"
                        class="flex items-center gap-2 bg-white text-black px-5 py-3 rounded-xl font-semibold hover:scale-105 transition">
                        <i data-lucide="monitor"></i>
                        Ver demo
                    </a>
                </div>
            </div>
        </div>
    </section>
</template>
<style scoped></style>