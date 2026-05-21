<script setup lang="ts">
import { onMounted, ref, reactive } from 'vue'
import { createIcons, icons } from 'lucide'

const loading = ref(false)
const success = ref(false)


onMounted(() => {
    createIcons({
        icons,
    })
})

const form = reactive({
    name: '',
    email: '',
    message: ''
})

const sendForm = async () => {
    loading.value = true
    try {
        const response = await fetch('https://formspree.io/f/xdajgpra', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(form)
        })
        if (response.ok) {
            success.value = true
            form.name = ''
            form.email = ''
            form.message = ''
        }
    } catch (error) {
        console.error(error)
    } finally {
        loading.value = false
    }
}
</script>

<template>

    <section id="contacto" class="bg-black text-white py-24 px-6">
        <div class="max-w-6xl mx-auto">
            <div class="text-center mb-20">
                <div data-aos="fade-right" class="inline-flex items-center gap-2 bg-gray-900 border border-gray-800 px-4 py-2 rounded-full mb-6">
                    <i data-lucide="mail"></i>
                    <span class="text-sm text-gray-300">
                        Contacto
                    </span>
                </div>
                <h2 class="text-4xl md:text-5xl font-bold mb-6">
                    Trabajemos juntos
                </h2>
                <p class="text-gray-400 max-w-2xl mx-auto text-lg">
                    ¿Tienes un proyecto, una oportunidad laboral
                    o una idea? Puedes contactarme.
                </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-10">
                <div class="absolute w-80 h-90 bg-purple-400/20 rounded-full blur-3xl"></div>
                <div class="absolute right-0 w-90 h-80 bg-cyan-500/20 rounded-full blur-3xl"></div>
                <div data-aos="zoom-in" class="bg-gray-900 border border-gray-800 rounded-3xl p-8">
                    <h3 class="text-2xl font-bold mb-8">
                        Información de contacto
                    </h3>
                    <div class="flex items-center gap-4 mb-6">
                        <div
                            class="w-14 h-14 rounded-2xl bg-black border border-gray-700 flex items-center justify-center">
                            <i data-lucide="mail"></i>
                        </div>
                        <div>
                            <p class="text-gray-400 text-sm">
                                Email
                            </p>
                            <p class="font-semibold">
                                sanchezbyron988@gmail.com
                            </p>
                        </div>
                    </div>
                    <div class="flex items-center gap-4 mb-6">
                        <div
                            class="w-14 h-14 rounded-2xl bg-black border border-gray-700 flex items-center justify-center">
                            <i data-lucide="computer"></i>
                        </div>
                        <div>
                            <p class="text-gray-400 text-sm">
                                GitHub
                            </p>
                            <p class="font-semibold">
                                https://github.com/Byron-Xa
                            </p>
                        </div>

                    </div>
                    <div class="flex items-center gap-4">
                        <div class="w-14 h-14 rounded-2xl bg-black border border-gray-700 flex items-center justify-center">
                            <i data-lucide="user-star"></i>
                        </div>

                        <div>
                            <p class="text-gray-400 text-sm">
                                LinkedIn
                            </p>

                            <p class="font-semibold">
                                https://www.linkedin.com/in/byron-xavier-casa-casa-464b89335/
                            </p>
                        </div>

                    </div>

                </div>
                <div data-aos="zoom-in" class="bg-gray-900 border border-gray-800 rounded-3xl p-8">
                    <form @submit.prevent="sendForm" class="space-y-6">
                        <div>
                            <label class="block mb-2 text-sm text-gray-400">
                                Nombre
                            </label>
                            <input v-model="form.name" type="text" placeholder="Tu nombre" class="w-full bg-black border border-gray-700 rounded-2xl px-5 py-4 outline-none focus:border-cyan-400 transition" />
                        </div>
                        <div>
                            <label class="block mb-2 text-sm text-gray-400">
                                Email
                            </label>
                            <input v-model="form.email" type="email" placeholder="correo@email.com" class="w-full bg-black border border-gray-700 rounded-2xl px-5 py-4 outline-none focus:border-cyan-400 transition" />
                        </div>
                        <div>
                            <label class="block mb-2 text-sm text-gray-400">
                                Mensaje
                            </label>
                            <textarea v-model="form.message" rows="5" placeholder="Escribe tu mensaje..." class="w-full bg-black border border-gray-700 rounded-2xl px-5 py-4 outline-none focus:border-cyan-400 transition resize-none"></textarea>
                        </div>
                        <button :disabled="loading"
                            class="w-full bg-white text-black py-4 rounded-2xl font-semibold hover:scale-[1.02] transition">
                            {{ loading ? 'Enviando...' : 'Enviar mensaje' }}
                        </button>
                        <p v-if="success" class="text-green-400 text-sm">
                            ¡Gracias por tu mensaje!
                        </p>
                    </form>
                </div>
            </div>
        </div>
    </section>
</template>