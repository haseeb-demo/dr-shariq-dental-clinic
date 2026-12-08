<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

const title = computed(() => b.value?.title || 'Dental Clinic')
const category = computed(() => b.value?.category || 'Dental Care')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const street = computed(() => b.value?.complete_address?.street || '')

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care services at ${title.value} in ${city.value}. Expert treatments for your oral health needs.`,
  ogTitle: `${title.value} | ${category.value} in ${city.value}`,
  ogDescription: `Professional dental care services at ${title.value} in ${city.value}. Expert treatments for your oral health needs.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Professional dental care services at ${title.value} in ${city.value}.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const isMenuOpen = ref(false)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'success'>('idle')

const submitEmail = () => {
  if (contactForm.value.website) return // Honeypot trap
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@shariqdental.com'}?subject=${encodeURIComponent('Enquiry via website')}&body=${encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)}`
  
  window.location.href = mailto
  formStatus.value = 'success'
}

const formatHours = (hours: string[] | undefined) => hours?.join(', ') || 'Closed'
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 p-4 bg-white border">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <span class="font-bold text-xl text-(--brand-ink)">{{ title }}</span>
        
        <nav class="hidden md:flex gap-6 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#hours" class="hover:text-(--brand)">Hours</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </nav>

        <UButton :to="`tel:${b?.phone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>
    </header>

    <main id="main">
      <section class="py-20 px-4 sm:px-6 text-center">
        <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight mb-6">Expert Dental Care in {{ city }}</h1>
        <p class="text-xl text-gray-600 max-w-2xl mx-auto mb-10">Professional, compassionate dental services for you and your family.</p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-6">About Us</h2>
          <p class="text-lg leading-relaxed text-gray-700">Providing quality dental treatments with modern facilities in the heart of {{ city }}. We are dedicated to ensuring a comfortable experience for every patient.</p>
        </div>
      </section>

      <section id="hours" class="py-20 px-4">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-10">Opening Hours</h2>
          <div class="grid sm:grid-cols-2 gap-4">
            <div v-for="(times, day) in b?.open_hours" :key="day" class="flex justify-between p-4 border rounded-lg">
              <span class="font-semibold">{{ day }}</span>
              <span class="text-gray-600">{{ formatHours(times) }}</span>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 bg-gray-50">
        <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="mb-8">Visit us at {{ street }}, {{ city }}.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
            </div>
          </div>

          <form @submit.prevent="submitEmail" class="space-y-4 bg-white p-6 rounded-xl border">
            <input type="hidden" name="website" v-model="contactForm.website" tabindex="-1" aria-hidden="true" />
            
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="contactForm.name" required class="w-full p-2 border rounded" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="contactForm.email" type="email" required class="w-full p-2 border rounded" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contactForm.message" required class="w-full p-2 border rounded h-32" />
            </div>
            
            <button type="submit" class="w-full p-3 bg-(--brand) text-white font-bold rounded hover:bg-(--brand-dark)">Send Enquiry</button>
            <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
            
            <div v-if="formStatus === 'success'" class="mt-4 p-4 bg-green-50 text-green-700 rounded text-sm">
              Your email app should have opened. If not, please email us directly.
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton href="#contact" class="flex-1 justify-center border border-(--brand) text-(--brand)">Enquire</UButton>
    </div>
  </div>
</template>

<style>
  html { scroll-behavior: smooth; }
</style>
