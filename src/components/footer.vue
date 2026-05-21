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

    <footer class="bg-black border-t border-gray-800 py-10 px-6 text-gray-400">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-6">
            <div>
                <h2 class="text-2xl font-bold text-white mb-2">
                    Byron.dev
                </h2>
                <p>
                    Full Stack Developer
                </p>

            </div>
            <div class="flex items-center gap-6">
                <a href="#" class="hover:text-white transition">
                    <i data-lucide="computer"></i>
                </a>
                <a href="https://www.linkedin.com/in/byron-xavier-casa-casa-464b89335/" class="hover:text-white transition">
                    <i data-lucide="user-star"></i>
                </a>
                <a href="#" class="hover:text-white transition">
                    <i data-lucide="mail"></i>
                </a>
            </div>

        </div>

    </footer>

</template>