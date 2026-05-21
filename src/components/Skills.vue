<script setup lang="ts">
import { createIcons, icons } from 'lucide'
import { onMounted } from 'vue'

onMounted(() => {
    createIcons({
        icons,
    })
})

const skills = [
    {
        icon: 'monitor',
        title: 'Frontend',
        techs: ['Vue.js', 'React', 'TypeScript', 'TailwindCSS']
    },
    {
        icon: 'server',
        title: 'Backend',
        techs: ['Laravel', 'FastApi', 'Node.js', 'Express.js', 'Codeigniter']
    },
    {
        icon: 'database',
        title: 'Database',
        techs: ['MySQL', 'PostgreSQL', 'MariaDB']
    },
    {
        icon: 'computer',
        title: 'GitHub',
        techs: ['GitHub', 'GitLab', 'Git', 'Postman']
    }
]
</script>
<template>
    <section id="skills" class="bg-black text-white py-24 px-6">
        <div class="text-center mb-16">
            <div data-aos="fade-right" class="inline-flex items-center gap-2 bg-gray-900 border border-gray-800 px-4 py-2 rounded-full mb-8">
                    <i data-lucide="briefcase"></i>
                    <span class="text-gray-300 text-sm">
                        Skills
                    </span>
                </div>

            <p class="text-gray-400">
                Teconologías y Herramientas que utilizo para desarrollar mi trabajo
            </p>
        </div>
        <div class="max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-2 lg:grid-cols4 gap-8">
        <div class="absolute w-80 h-90 bg-purple-400/20 rounded-full blur-3xl"></div>
        <div class="absolute right-0 w-90 h-80 bg-cyan-500/20 rounded-full blur-3xl"></div>
            <div v-for="skill in skills" :key="skill.title" data-aos="zoom-in"
                class="bg-gray-900 border border-gray-800 rounded-2xl p-6 hover:-traslate-y-2 hover:border-white transition duration-300">
                <div class="w-14 h-14 rounded-xl bg-black border-gray-700 flex items-center justify-center mb-6">
                    <i :data-lucide="skill.icon"></i>
                </div>
                <h3 class="text-xl font-semibold mb-4"> {{ skill.title }} </h3>
                <div class="flex flex-wrap gap-2">
                    <span v-for="tech in skill.techs" :key="tech" class="bg-black border border-gray-700 px-3 py1 rounded-full text-sm text-gray-300">
                        {{ tech }}
                    </span>
                </div>
            </div>
        </div>
    </section>
</template>
<style scoped></style>