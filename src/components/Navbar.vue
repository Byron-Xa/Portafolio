<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { createIcons, icons } from 'lucide'

const isOpen = ref(false)
const isScrolled = ref(false)

onMounted(() => {
    createIcons({
        icons,
    })
    window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
    window.removeEventListener('scroll', handleScroll)
})

const NavLinks = [
    {
        name: 'Inicio',
        href: '#inicio',
        icon: 'house'
    },
    {
        name: 'Sobre mí',
        href: '#sobre-mi',
        icon: 'user'
    },
    {
        name: 'Skills',
        href: '#skills',
        icon: 'briefcase'
    },
    {
        name: 'Proyectos',
        href: '#proyectos',
        icon: 'folder-kanban'
    },
    {
        name: 'Contacto',
        href: '#contacto',
        icon: 'mail'
    }

]

const handleScroll = () => {
    isScrolled.value = window.scrollY > 50
}

const toggleMenu = () => {
    isOpen.value = !isOpen.value
}
const closeMenu = () => {
    isOpen.value = false
}
</script>

<template>
    <nav :class="[
        'fixed z-50 transition-all duration-500',
        isScrolled
            ? 'top-5 left-1/2 -translate-x-1/2 w-[95%] max-w-7xl bg-black/80 backdrop-blur-xl border border-gray-800 rounded-2xl shadow-2xl'
            : 'top-0 left-0 w-full bg-transparent'
    ]">
        <div class="max-w-7xl mx-auto flex items-center justify-between px-6 py-4">
            <h1 class="text-2xl font-bold text-white">
                Byron.dev
            </h1>
            <ul class="hidden md:flex items-center gap-8 text-gray-300">
                <li v-for="link in NavLinks" :key="link.name">
                    <a :href="link.href" @click="closeMenu"
                        class="flex items-center gap-2 hover:text-white transition duration-300 relative group">
                        <i :data-lucide="link.icon"></i>
                        {{ link.name }}
                        <span
                            class="absolute -bottom-2 left-0 w-0 h-[2px] bg-white transition-all duration-300 group-hover:w-full"></span>
                    </a>
                </li>
            </ul>

            <button @click="toggleMenu" class="md:hidden text-white">
                <i data-lucide="menu"></i>
            </button>

        </div>
        <div v-if="isOpen" class="md:hidden border-t border-gray-800 px-6 py-4 bg-black">
            <ul class="flex flex-col gap-6 text-gray-300">
                <li v-for="link in NavLinks" :key="link.name">
                    <a :href="link.href" class="flex items-center gap-3 hover:text-white transition duration-300">
                        <i :data-lucide="link.icon"></i>
                        {{ link.name }}
                    </a>
                </li>
            </ul>
        </div>
    </nav>
</template>

<style scoped></style>