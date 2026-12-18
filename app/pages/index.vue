<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Configuration ---
const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value || {})

definePageMeta({ colorMode: 'light' })

// --- SEO & Metadata ---
const title = computed(() => `${b.value?.title || 'Balli Plumbing'} | Plumber in Chalmette`)
const description = computed(() => `Balli Plumbing provides professional and prompt plumbing repair services in Chalmette, LA. Known for reliable, same-day solutions.`)

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value,
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// --- Helper Functions ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (result.toLowerCase() === 'n/a') ? '' : result
}

const businessName = computed(() => cleanString(b.value?.title) || 'Balli Plumbing')
const fullAddress = computed(() => b.value?.complete_address ? 
  `${b.value.complete_address.street}, ${b.value.complete_address.city}, ${b.value.complete_address.state}` : 'Chalmette, LA')

// --- Form State ---
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function submitForm() {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@balliplumbing.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="bg-white text-stone-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #064e3b">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#top" class="text-2xl font-bold text-stone-950">{{ businessName }}</a>
        <div class="hidden md:flex items-center gap-8 font-medium text-stone-700">
          <a href="#about">About</a>
          <a href="#reviews">Reviews</a>
          <a href="#contact" class="px-5 py-2 bg-(--brand) text-white rounded-full hover:bg-(--brand-dark) transition">Contact Us</a>
        </div>
      </nav>
    </header>

    <main id="top">
      <section class="py-20 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <UBadge color="teal" variant="subtle" class="mb-4">Professional Plumbing Services</UBadge>
          <h1 class="text-5xl md:text-6xl font-extrabold text-stone-950 mb-6 text-balance">Reliable Plumbing Repairs in Chalmette</h1>
          <p class="text-xl text-stone-600 mb-10 text-pretty">Prompt, professional service for your home or business. We get the job done right the first time.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton size="xl" :label="`Call ${b?.phone || 'Us'}`" icon="i-lucide-phone" :to="`tel:${b?.phone?.replace(/\D/g, '')}`" />
            <UButton size="xl" variant="outline" label="Get Directions" icon="i-lucide-map-pin" to="#contact" />
          </div>
        </div>
      </section>

      <section id="about" class="py-20 max-w-5xl mx-auto px-4">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Expert Plumbing Solutions</h2>
            <p class="text-stone-600 mb-4 leading-relaxed">At Balli Plumbing, we specialize in comprehensive repair services to keep your residential or commercial properties running smoothly. Whether you're facing an emergency or need routine maintenance, our team is dedicated to providing efficient, lasting solutions.</p>
            <p class="text-stone-600 leading-relaxed">Customers frequently mention our prompt response times and fair pricing. We take pride in serving the Chalmette community with honesty and technical expertise.</p>
          </div>
          <div class="grid grid-cols-2 gap-4">
            <img v-for="(img, i) in b?.images?.slice(0, 4)" :key="i" :src="img.image" :alt="img.title" class="rounded-2xl shadow-md w-full h-48 object-cover" loading="lazy" />
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 bg-stone-50">
        <div class="max-w-5xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-10 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-3 gap-6">
            <div v-for="rev in b?.user_reviews?.slice(0, 6)" :key="rev.review_id" class="bg-white p-6 rounded-2xl border border-stone-100 shadow-sm">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <p class="font-semibold text-sm">{{ rev.Name }}</p>
                  <p class="text-amber-500 text-xs">★ {{ rev.Rating }}.0</p>
                </div>
              </div>
              <p class="text-stone-600 text-sm italic line-clamp-4">"{{ rev.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-5xl mx-auto px-4">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Let's Get Started</h2>
            <p class="text-stone-600 mb-8">Need plumbing assistance? We're here to help. Reach out via phone or use the form to send us a message directly.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ fullAddress }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-stone-50 p-8 rounded-2xl border border-stone-200">
            <input type="hidden" v-model="form.website" tabindex="-1" aria-hidden="true" />
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required rows="4" class="w-full p-2 border rounded-md"></textarea>
              </div>
              <button type="submit" :disabled="status === 'sending'" class="w-full py-3 bg-(--brand) text-white rounded-lg hover:bg-(--brand-dark) transition">Send Enquiry</button>
              <p class="text-xs text-stone-500 text-center">This form opens your email app with your message ready to send.</p>
              <p v-if="status === 'success'" class="text-sm text-(--brand) font-medium text-center">Your email app should have opened.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 bg-stone-950 text-stone-400 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
      <p class="mt-2">Professional Plumbing Services in {{ b?.complete_address?.city || 'Chalmette' }}</p>
    </footer>
  </div>
</template>

<style>
  html { scroll-behavior: smooth; }
  body { margin: 0; font-family: ui-sans-serif, system-ui, sans-serif; }
</style>
