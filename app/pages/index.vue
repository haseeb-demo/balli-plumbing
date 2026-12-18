<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite,
  defineOgImage 
} from '#imports'

/**
 * Technical Setup & Page Metadata
 */
definePageMeta({
  colorMode: 'light'
})

// Data Fetching from local API
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source with defensive normalization
const b = computed(() => {
  const data = rawData.value || {}
  
  const clean = (val: any) => (typeof val === 'string' ? val.trim() : '')
  const isOk = (val: any) => val && val !== 'N/A' && val !== ''

  return {
    title: clean(data.title) || 'Balli Plumbing',
    category: clean(data.category) || 'Plumber',
    description: clean(data.description),
    phone: clean(data.phone),
    address: clean(data.address),
    city: clean(data.complete_address?.city) || 'Chalmette',
    state: clean(data.complete_address?.state) || 'LA',
    zip: clean(data.complete_address?.postal_code),
    lat: Number.isFinite(data.latitude) ? data.latitude : null,
    lng: Number.isFinite(data.longitude) ? data.longitude : (Number.isFinite(data.longtitude) ? data.longtitude : null),
    rating: data.review_rating || 0,
    reviewCount: data.review_count || 0,
    thumbnail: data.thumbnail || '',
    images: Array.isArray(data.images) ? data.images.map(i => i.image).filter(Boolean) : [],
    hours: data.open_hours || {},
    reviews: Array.isArray(data.user_reviews) ? data.user_reviews : [],
    about: Array.isArray(data.about) ? data.about : [],
    website: clean(data.web_site),
    timezone: clean(data.timezone) || 'America/Chicago'
  }
})

// Client-side states
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const now = new Date()
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
    todayDay.value = formatter.format(now)
  } catch {
    todayDay.value = days[new Date().getDay()]
  }
})

// SEO & Meta
const pageTitle = `${b.value.title} | Professional Plumbing in ${b.value.city}, ${b.value.state}`
const pageDesc = `Looking for a reliable plumber in ${b.value.city}? ${b.value.title} offers professional repair services, prompt response times, and fair pricing. Highly rated local plumbing experts.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Structured Data
useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'Dentist', // Closest common, but using custom if needed
    name: b.value.title,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressRegion: b.value.state,
      postalCode: b.value.zip,
      addressCountry: 'US'
    },
    geo: b.value.lat ? { latitude: b.value.lat, longitude: b.value.lng } : undefined,
    telephone: b.value.phone,
    priceRange: '$$',
    aggregateRating: b.value.reviewCount > 0 ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

/**
 * Logic Helpers
 */
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleContact = () => {
  if (form.value.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:balliplumbing@gmail.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

const services = [
  { title: 'Emergency Repairs', desc: 'Fast, reliable plumbing repairs for leaks, bursts, and clogged drains when you need it most.', icon: 'i-lucide-droplet' },
  { title: 'Commercial Services', desc: 'Full-scale plumbing solutions for gyms, restaurants, and retail spaces across St. Bernard Parish.', icon: 'i-lucide-building-2' },
  { title: 'Residential Plumbing', desc: 'From faucet installations to complete bathroom plumbing updates, we treat your home with care.', icon: 'i-lucide-home' },
  { title: 'Pipe Maintenance', desc: 'Preventative inspections and maintenance to ensure your plumbing systems run efficiently.', icon: 'i-lucide-settings' }
]

const faqs = [
  { q: 'Do you offer same-day service?', a: 'Yes, we are known for our prompt response times and frequently get a technician out the same day you call.' },
  { q: 'What areas do you serve?', a: `We are based in ${b.value.city} and proudly serve the surrounding communities in St. Bernard Parish and the Greater New Orleans area.` },
  { q: 'Do you handle commercial plumbing?', a: 'Absolutely. We have extensive experience working with local businesses, including gyms and restaurants, to keep their facilities running.' },
  { q: 'How can I get a quote?', a: 'The best way to get a fair and accurate price is to call us directly at (504) 309-6311 so we can discuss your specific needs.' }
]

const stockPlumbingHero = "https://images.unsplash.com/photo-1584622650111-993a426fbf0a?q=80&w=2070&auto=format&fit=crop"
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-teal-100 selection:text-teal-900">
    
    <!-- BRAND COLORS -->
    <div class="hidden" style="--brand: #0f172a; --brand-dark: #1e293b; --brand-soft: #f1f5f9; --brand-ink: #0d9488;"></div>

    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 bg-teal-600 text-white px-4 py-2 rounded-md z-50">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <div class="flex-shrink-0 flex items-center gap-2">
            <div class="size-10 bg-slate-900 rounded-lg flex items-center justify-center">
              <UIcon name="i-lucide-wrench" class="size-6 text-teal-400" />
            </div>
            <span class="text-xl font-bold tracking-tight text-slate-900 uppercase">{{ b.title }}</span>
          </div>
          
          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-semibold text-slate-600 hover:text-teal-600 transition-colors uppercase tracking-wider">
              {{ link.label }}
            </a>
          </nav>

          <div class="hidden md:block">
            <a :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 px-5 py-2.5 bg-slate-900 text-white text-sm font-bold rounded-full hover:bg-slate-800 transition-all shadow-md">
              <UIcon name="i-lucide-phone" class="size-4" />
              {{ b.phone }}
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <button @click="toggleMenu" class="md:hidden p-2 text-slate-600 hover:text-slate-900" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu" class="block px-3 py-4 text-base font-bold text-slate-700 hover:bg-slate-50 rounded-lg">
              {{ link.label }}
            </a>
            <div class="pt-4 px-3">
              <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 w-full py-4 bg-teal-600 text-white rounded-xl font-bold">
                <UIcon name="i-lucide-phone" class="size-5" />
                Call {{ b.phone }}
              </a>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="z-10">
              <div v-if="b.rating" class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-700 text-xs font-bold uppercase tracking-widest mb-6">
                <UIcon name="i-lucide-star" class="size-3 fill-current" />
                {{ b.rating }} Rating from {{ b.reviewCount }} Customers
              </div>
              <h1 class="text-5xl lg:text-7xl font-black text-slate-900 leading-[1.1] mb-8 text-balance">
                Reliable Plumbing for <span class="text-teal-600">Chalmette</span> Homes & Businesses.
              </h1>
              <p class="text-xl text-slate-600 mb-10 max-w-xl leading-relaxed text-pretty">
                Prompt, professional service that gets the job done right the first time. From emergency repairs to commercial plumbing, Balli Plumbing is your local trusted partner.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <a :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-8 py-4 bg-slate-900 text-white font-bold rounded-xl hover:bg-slate-800 transition-transform active:scale-95 shadow-xl shadow-slate-200">
                  Call {{ b.phone }}
                </a>
                <a href="#contact" class="inline-flex items-center justify-center px-8 py-4 border-2 border-slate-200 text-slate-700 font-bold rounded-xl hover:border-teal-600 hover:text-teal-600 transition-all">
                  Send an Enquiry
                </a>
              </div>
              <div class="mt-12 flex items-center gap-8 grayscale opacity-50">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-shield-check" class="size-5" />
                  <span class="text-xs font-bold uppercase tracking-tighter">Licensed & Insured</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5" />
                  <span class="text-xs font-bold uppercase tracking-tighter">Prompt Service</span>
                </div>
              </div>
            </div>
            <div class="relative lg:block">
              <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl relative z-10">
                <img 
                  :src="b.thumbnail || stockPlumbingHero" 
                  alt="Plumbing service in Chalmette" 
                  class="w-full h-full object-cover"
                  referrerpolicy="no-referrer"
                  fetchpriority="high"
                  loading="eager"
                  width="600"
                  height="600"
                  @error="(e: any) => e.target.style.display='none'"
                />
              </div>
              <!-- Decorative elements -->
              <div class="absolute -top-12 -right-12 size-64 bg-teal-100 rounded-full blur-3xl opacity-50 -z-0"></div>
              <div class="absolute -bottom-12 -left-12 size-48 bg-slate-100 rounded-full blur-3xl opacity-50 -z-0"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-black text-slate-900 mb-1">4.6/5</div>
              <div class="text-xs font-bold text-slate-500 uppercase tracking-widest">Average Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-black text-slate-900 mb-1">Same Day</div>
              <div class="text-xs font-bold text-slate-500 uppercase tracking-widest">Typical Response</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-black text-slate-900 mb-1">St. Bernard</div>
              <div class="text-xs font-bold text-slate-500 uppercase tracking-widest">Locally Owned</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-black text-slate-900 mb-1">Fair</div>
              <div class="text-xs font-bold text-slate-500 uppercase tracking-widest">Reasonable Pricing</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-24 items-center">
            <div class="order-2 lg:order-1 grid grid-cols-2 gap-4">
              <div v-for="(img, idx) in b.images.slice(0, 4)" :key="idx" class="aspect-[4/5] rounded-2xl overflow-hidden bg-slate-100 shadow-lg" :class="idx % 2 !== 0 ? 'mt-8' : ''">
                <img :src="img" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
              </div>
              <div v-if="b.images.length === 0" class="col-span-2 aspect-video rounded-3xl bg-slate-100 flex items-center justify-center">
                 <UIcon name="i-lucide-wrench" class="size-20 text-slate-200" />
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-sm font-bold text-teal-600 uppercase tracking-[0.2em] mb-6">Expertise & Trust</h2>
              <h3 class="text-4xl font-black text-slate-900 mb-8 leading-tight">Expert Plumbing Solutions with a Personal Touch.</h3>
              <p class="text-lg text-slate-600 mb-6 leading-relaxed">
                Balli Plumbing is a locally owned and operated plumbing company based in Chalmette, Louisiana. Led by Johnny, our team is dedicated to providing St. Bernard Parish with honest, high-quality plumbing work at reasonable prices.
              </p>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                Whether you're a homeowner dealing with a persistent leak or a small business owner like a gym or restaurant in need of urgent repairs, we understand that plumbing issues can disrupt your day. That's why we prioritize speed and clear communication, often getting to your door the same day you call.
              </p>
              <ul class="space-y-4 mb-10">
                <li v-for="attr in b.about[0]?.options.filter(o => o.enabled)" :key="attr.name" class="flex items-center gap-3 text-slate-800 font-semibold">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-500" />
                  {{ attr.name }}
                </li>
                <li class="flex items-center gap-3 text-slate-800 font-semibold">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-500" />
                  St. Bernard Parish Resident Experts
                </li>
              </ul>
              <a href="#services" class="text-teal-600 font-bold hover:underline inline-flex items-center gap-2">
                Learn more about our services
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 lg:py-32 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_top_right,_var(--tw-gradient-stops))] from-slate-800 via-slate-900 to-slate-900 opacity-50"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-2xl mb-20">
            <h2 class="text-teal-400 font-bold uppercase tracking-[0.2em] mb-6">Our Services</h2>
            <h3 class="text-4xl lg:text-5xl font-black mb-8 leading-tight">Complete Plumbing Care for Every Situation.</h3>
            <p class="text-slate-400 text-lg leading-relaxed">
              We specialize in diagnosing problems quickly and implementing long-lasting solutions. No job is too small or too complex for our experienced team.
            </p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" class="p-8 rounded-3xl bg-white/5 border border-white/10 backdrop-blur-sm hover:bg-white/10 transition-colors group">
              <div class="size-14 rounded-2xl bg-teal-500/10 flex items-center justify-center mb-8 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-7 text-teal-400" />
              </div>
              <h4 class="text-xl font-bold mb-4">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-20 p-12 rounded-3xl bg-linear-to-r from-teal-600 to-teal-500 flex flex-col md:flex-row items-center justify-between gap-8 shadow-2xl shadow-teal-900/40">
            <div>
              <div class="text-3xl font-black mb-2">Need a Plumber Right Away?</div>
              <p class="text-teal-50 text-lg">Call us now and we'll see if we can get to you today.</p>
            </div>
            <a :href="`tel:${b.phone}`" class="px-8 py-4 bg-white text-teal-700 font-black rounded-xl hover:bg-teal-50 transition-colors shadow-lg shadow-teal-700/20 active:scale-95">
              Call (504) 309-6311
            </a>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Reviews -->
      <section id="reviews" class="py-24 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-sm font-bold text-teal-600 uppercase tracking-[0.2em] mb-6">Customer Experience</h2>
            <h3 class="text-4xl font-black text-slate-900 mb-8 leading-tight">Real Feedback from the Chalmette Community.</h3>
            <p class="text-lg text-slate-600">
              Our reputation is built on reliability. Here is what your neighbors and local business owners are saying about Balli Plumbing.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 mb-20">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="p-8 rounded-3xl border border-slate-100 bg-white shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" :ui="{ rounded: 'rounded-full' }" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400 font-bold uppercase tracking-wider">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex gap-1 mb-4 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= (review.Rating || 5) ? 'fill-current' : 'text-slate-200'" />
              </div>
              <p class="text-slate-600 leading-relaxed italic line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>

          <!-- Why Choose Points -->
          <div class="grid md:grid-cols-3 gap-12 border-t border-slate-100 pt-20">
            <div class="flex gap-6">
              <div class="shrink-0 size-12 rounded-xl bg-slate-50 flex items-center justify-center">
                <UIcon name="i-lucide-zap" class="size-6 text-slate-900" />
              </div>
              <div>
                <h5 class="text-xl font-bold mb-3">Prompt & Professional</h5>
                <p class="text-slate-600">Reviewers like Randy Bowers highlight that we are prompt and get the job done right the first time.</p>
              </div>
            </div>
            <div class="flex gap-6">
              <div class="shrink-0 size-12 rounded-xl bg-slate-50 flex items-center justify-center">
                <UIcon name="i-lucide-coins" class="size-6 text-slate-900" />
              </div>
              <div>
                <h5 class="text-xl font-bold mb-3">Fair Pricing</h5>
                <p class="text-slate-600">Victoria Gautreaux and others mention our reasonable prices and fair quotes for quality work.</p>
              </div>
            </div>
            <div class="flex gap-6">
              <div class="shrink-0 size-12 rounded-xl bg-slate-50 flex items-center justify-center">
                <UIcon name="i-lucide-phone-call" class="size-6 text-slate-900" />
              </div>
              <div>
                <h5 class="text-xl font-bold mb-3">Same Day Service</h5>
                <p class="text-slate-600">Will Bowling confirms we respond quickly and can often visit your home or business the same day.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6">
          <h3 class="text-3xl font-black text-center text-slate-900 mb-12">Frequently Asked Questions</h3>
          <div class="space-y-4">
            <UAccordion :items="faqs.map(f => ({ label: f.q, content: f.a }))" multiple :ui="{ wrapper: 'divide-y-0', item: { padding: 'px-6 pb-6' }, button: { padding: 'p-6', base: 'font-bold text-lg text-slate-900 hover:bg-white rounded-xl transition-colors', color: 'gray' } }">
              <template #default="{ item, open }">
                <button class="flex items-center justify-between w-full p-6 font-bold text-lg text-slate-900 bg-white rounded-xl mb-2 text-left">
                  <span>{{ item.label }}</span>
                  <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5 text-teal-600" />
                </button>
              </template>
              <template #item="{ item }">
                <div class="px-6 pb-6 text-slate-600 leading-relaxed text-lg">
                  {{ item.content }}
                </div>
              </template>
            </UAccordion>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-sm font-bold text-teal-600 uppercase tracking-[0.2em] mb-6">Our Location</h2>
              <h3 class="text-4xl font-black text-slate-900 mb-8 leading-tight">Serving Chalmette & St. Bernard Parish.</h3>
              
              <div class="space-y-8 mb-10">
                <div class="flex items-start gap-6">
                  <div class="shrink-0 size-12 rounded-xl bg-slate-50 flex items-center justify-center text-slate-900">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-lg font-bold text-slate-900 mb-1">Office Address</div>
                    <p class="text-slate-600">{{ b.address }}<br />{{ b.city }}, {{ b.state }} {{ b.zip }}</p>
                  </div>
                </div>
                <div class="flex items-start gap-6">
                  <div class="shrink-0 size-12 rounded-xl bg-slate-50 flex items-center justify-center text-slate-900">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <div class="text-lg font-bold text-slate-900 mb-1">Opening Hours</div>
                    <div v-if="todayDay" class="flex items-center gap-2 mb-2">
                       <UBadge color="teal" variant="soft" size="sm">Today ({{ todayDay }})</UBadge>
                       <span class="text-sm font-bold">{{ b.hours[todayDay]?.[0] || 'Closed' }}</span>
                    </div>
                    <ul class="text-sm text-slate-500 space-y-1">
                      <li v-for="(range, day) in b.hours" :key="day" :class="{ 'text-slate-900 font-bold': day === todayDay }" class="flex justify-between max-w-[200px]">
                        <span>{{ day }}</span>
                        <span>{{ range[0] || 'Closed' }}</span>
                      </li>
                    </ul>
                  </div>
                </div>
              </div>

              <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-3 px-8 py-4 bg-slate-900 text-white font-bold rounded-xl hover:bg-slate-800 transition-colors shadow-lg">
                <UIcon name="i-lucide-navigation" class="size-5" />
                Get Directions
              </a>
            </div>

            <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl border-8 border-white">
              <iframe
                v-if="b.lat && b.lng"
                class="w-full h-full grayscale opacity-90"
                frameborder="0"
                scrolling="no"
                marginheight="0"
                marginwidth="0"
                loading="lazy"
                :src="`https://maps.google.com/maps?q=${b.lat},${b.lng}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
              ></iframe>
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center">
                <UIcon name="i-lucide-map" class="size-20 text-slate-200" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 lg:py-32 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-24">
            <div>
              <h2 class="text-teal-400 font-bold uppercase tracking-[0.2em] mb-6">Contact Us</h2>
              <h3 class="text-4xl lg:text-5xl font-black mb-10 leading-tight">Ready to Resolve Your Plumbing Issues?</h3>
              <p class="text-slate-400 text-lg mb-12 leading-relaxed">
                Whether it's a minor leak or a major commercial project, we're here to help. Send us a message or give us a call to schedule your service.
              </p>
              
              <div class="space-y-6">
                <a :href="`tel:${b.phone}`" class="flex items-center gap-6 p-6 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors group">
                  <div class="size-14 rounded-xl bg-teal-500/20 flex items-center justify-center group-hover:scale-110 transition-transform">
                    <UIcon name="i-lucide-phone" class="size-7 text-teal-400" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Call Anytime</div>
                    <div class="text-2xl font-black">{{ b.phone }}</div>
                  </div>
                </a>
                <div class="flex items-center gap-6 p-6 rounded-2xl bg-white/5 border border-white/10">
                  <div class="size-14 rounded-xl bg-teal-500/20 flex items-center justify-center">
                    <UIcon name="i-lucide-mail" class="size-7 text-teal-400" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Email Support</div>
                    <div class="text-xl font-bold">balliplumbing@gmail.com</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 lg:p-12 text-slate-900 shadow-2xl relative overflow-hidden">
               <!-- Honeypot -->
              <div class="hidden" aria-hidden="true">
                <label for="website">Don't fill this out</label>
                <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
              </div>

              <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center py-12">
                <div class="size-20 rounded-full bg-teal-100 flex items-center justify-center mb-8">
                  <UIcon name="i-lucide-check" class="size-10 text-teal-600" />
                </div>
                <h4 class="text-3xl font-black mb-4">Message Ready!</h4>
                <p class="text-slate-600 mb-8">Your email application should have opened. If not, please send your details directly to balliplumbing@gmail.com.</p>
                <button @click="formStatus = 'idle'" class="text-teal-600 font-bold hover:underline">Send another message</button>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6">
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" required type="text" maxlength="100" class="w-full px-5 py-4 bg-slate-50 border-2 border-slate-100 rounded-xl focus:border-teal-500 focus:outline-hidden transition-colors" placeholder="John Doe" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" required type="email" maxlength="254" class="w-full px-5 py-4 bg-slate-50 border-2 border-slate-100 rounded-xl focus:border-teal-500 focus:outline-hidden transition-colors" placeholder="john@example.com" />
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" class="w-full px-5 py-4 bg-slate-50 border-2 border-slate-100 rounded-xl focus:border-teal-500 focus:outline-hidden transition-colors" placeholder="(504) 000-0000" />
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="message" v-model="form.message" required maxlength="2000" rows="5" class="w-full px-5 py-4 bg-slate-50 border-2 border-slate-100 rounded-xl focus:border-teal-500 focus:outline-hidden transition-colors resize-none" placeholder="How can we help you today?"></textarea>
                </div>
                
                <p class="text-xs text-slate-400">
                  By clicking send, your email application will open with your enquiry prepared.
                </p>

                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full py-5 bg-teal-600 text-white font-black rounded-xl hover:bg-teal-700 transition-all shadow-lg shadow-teal-100 disabled:opacity-50 flex items-center justify-center gap-3"
                >
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                  <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry' }}</span>
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-500 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-white/5">
          <div class="col-span-1 lg:col-span-2">
            <div class="flex items-center gap-2 mb-8">
              <UIcon name="i-lucide-wrench" class="size-6 text-teal-500" />
              <span class="text-xl font-black text-white tracking-tight uppercase">{{ b.title }}</span>
            </div>
            <p class="max-w-sm text-slate-400 leading-relaxed mb-8">
              Expert plumbing services in Chalmette, St. Bernard Parish. Reliable, fair, and family-owned. Dedicated to keeping our local community and businesses flowing smoothly.
            </p>
            <div class="flex gap-4">
              <a :href="b.link" target="_blank" rel="noopener noreferrer" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-teal-500 hover:text-white transition-all" aria-label="Google Maps">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
            </div>
          </div>
          <div>
            <div class="font-bold text-white uppercase tracking-widest text-sm mb-8">Quick Links</div>
            <ul class="space-y-4 font-semibold">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-teal-500 transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <div class="font-bold text-white uppercase tracking-widest text-sm mb-8">Contact</div>
            <div class="space-y-4 text-sm font-semibold">
              <div class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-teal-500" />
                <span>{{ b.address }}<br />{{ b.city }}, {{ b.state }}</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-teal-500" />
                <a :href="`tel:${b.phone}`" class="hover:text-teal-500">{{ b.phone }}</a>
              </div>
            </div>
          </div>
        </div>
        <div class="pt-10 flex flex-col md:flex-row items-center justify-between gap-6 text-xs uppercase font-bold tracking-[0.2em]">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 p-4 z-40 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.1)]">
      <div class="flex gap-3">
        <a :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 py-4 bg-slate-900 text-white rounded-xl font-bold">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Us
        </a>
        <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" rel="noopener noreferrer" class="flex-1 flex items-center justify-center gap-2 py-4 border-2 border-slate-100 text-slate-900 rounded-xl font-bold">
          <UIcon name="i-lucide-map-pin" class="size-5" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0f172a;
  --brand-dark: #1e293b;
  --brand-soft: #f1f5f9;
  --brand-ink: #0d9488;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

main > section {
  animation: fadeIn 0.8s ease-out forwards;
}

@media (prefers-reduced-motion: reduce) {
  main > section {
    animation: none;
  }
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
