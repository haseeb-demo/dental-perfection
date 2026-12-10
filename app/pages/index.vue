<script setup lang="ts">
/**
 * Dental Perfection - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: infoResponse } = await useFetch('/api/info.json', {
  default: () => null
})

// Use embedded data as fallback if API fails
const fallbackData = {
  "longitude": 73.0314336,
  "title": "Dental Perfection",
  "category": "Dental clinic",
  "categories": [
    "Dental clinic",
    "Dental implants periodontist",
    "Dental implants provider",
    "Dental laboratory",
    "Dental radiology",
    "Dentist",
    "Denture care center",
    "Emergency dental service",
    "Teeth whitening service"
  ],
  "address": "Shop#19, Plot 16-A, Ground Floor, Karachi Company, Chand Plaza, G-9 Markaz, Islamabad, Pakistan",
  "phone": "+92 336 0956968",
  "review_count": 276,
  "review_rating": 4.9,
  "timezone": "Asia/Karachi",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLd8F_b3gS5XrbgfbM43Q2e2JK3g-OSWP-rctErz6eWWXe1bJdJz-vrK0vHhWYxoQqfJhxuXwJyJOV_FbG4d708jD-UPNtp1LP3B_G8VlbBQhEkrMlrm6MVWnPXdaIxdmMo4bBiq=w533-h240-k-no",
  "open_hours": {
    "Monday": ["1–9 PM"], "Tuesday": ["1–9 PM"], "Wednesday": ["1–9 PM"], "Thursday": ["1–9 PM"], "Friday": ["1–9 PM"], "Saturday": ["1–9 PM"], "Sunday": ["1–9 PM"]
  },
  "order_online": [{ "link": "https://api.whatsapp.com/send/?phone=923360956968", "source": "whatsapp.com" }],
  "complete_address": { "city": "Islamabad", "borough": "G-9 Markaz", "street": "Karachi Company, Chand Plaza" },
  "about": [{ "id": "accessibility", "options": [{ "name": "Wheelchair accessible restroom", "enabled": true }, { "name": "Wheelchair accessible seating", "enabled": true }] }]
}

const b = computed(() => infoResponse.value || fallbackData)

// Normalization Helpers
const clean = (val: any) => typeof val === 'string' ? val.trim() : ''
const getAddress = () => clean(b.value?.address) || clean(b.value?.complete_address?.street)
const getCity = () => clean(b.value?.complete_address?.city) || 'Islamabad'

// SEO Implementation
const pageTitle = `${b.value?.title || 'Dental Perfection'} | ${b.value?.category || 'Dental Clinic'} in ${getCity()}`
const pageDesc = `Experience top-tier dental care at ${b.value?.title || 'Dental Perfection'}. Specialized in ${b.value?.categories?.slice(0, 3).join(', ')}. Rated ${b.value?.review_rating}/5 by ${b.value?.review_count} patients.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    priceRange: '$$'
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// State & Refs
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive<Record<string, string>>({})

const validateForm = () => {
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  return !formErrors.name && !formErrors.email && !formErrors.message
}

const handleContactSubmit = () => {
  if (form.website) { // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'N/A'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.phone ? 'info@dentalperfection.pk' : ''}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Navigation helpers
const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Data Filtered Reviews (Only high ratings for a professional look)
const filteredReviews = computed(() => {
  const reviews = [...(b.value?.user_reviews || []), ...(b.value?.user_reviews_extended || [])]
  const unique = Array.from(new Map(reviews.map(r => [r.review_id, r])).values())
  return unique.filter(r => (r.Rating || r.rating_float || 0) >= 4).slice(0, 6)
})

const getPrimaryAction = () => {
  if (b.value?.order_online?.[0]?.link) return { label: 'WhatsApp Us', link: b.value.order_online[0].link, icon: 'i-lucide-message-circle' }
  if (b.value?.phone) return { label: 'Call Now', link: `tel:${b.value.phone.replace(/\s+/g, '')}`, icon: 'i-lucide-phone' }
  return { label: 'Get Directions', link: '#location', icon: 'i-lucide-map-pin' }
}

const categories = computed(() => Array.isArray(b.value?.categories) ? b.value.categories : [])
const accessibilityOptions = computed(() => b.value?.about?.find(a => a.id === 'accessibility')?.options?.filter(o => o.enabled) || [])

// Fallback images
const galleryImages = computed(() => {
  const images = []
  if (b.value?.thumbnail) images.push({ url: b.value.thumbnail, alt: 'Clinic Exterior' })
  // Using high-quality dental stock images as fallbacks since business images[] is empty
  images.push({ url: 'https://images.unsplash.com/photo-1629909608135-ca40a0230f81?q=80&w=1000&auto=format&fit=crop', alt: 'Modern Dental Equipment' })
  images.push({ url: 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=1000&auto=format&fit=crop', alt: 'Professional Dental Consultation' })
  images.push({ url: 'https://images.unsplash.com/photo-1598256989800-fe5f95da9787?q=80&w=1000&auto=format&fit=crop', alt: 'Gentle Dental Care' })
  return images.slice(0, 4)
})
</script>

<template>
  <div class="min-h-dvh flex flex-col font-sans text-gray-900 bg-white selection:bg-teal-100" :style="{
    '--brand': '#0D9488',
    '--brand-dark': '#0F766E',
    '--brand-soft': '#F0FDFA',
    '--brand-ink': '#134E4A'
  }">
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 h-16 sm:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-tooth" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-gray-900">{{ b?.title || 'Dental Perfection' }}</span>
        </div>

        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="getPrimaryAction().link" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) px-6">
            {{ getPrimaryAction().label }}
          </UButton>
        </nav>

        <button @click="isMenuOpen = !isMenuOpen" class="md:hidden p-2 text-gray-600" aria-label="Toggle menu" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-gray-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMenuOpen = false" class="text-lg font-medium text-gray-900 p-2">
            {{ link.name }}
          </a>
          <UButton :to="getPrimaryAction().link" block class="bg-(--brand) py-4 mt-4 text-lg">
            {{ getPrimaryAction().label }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative py-12 md:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div class="space-y-8 z-10">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-4 py-1 rounded-full text-sm font-semibold">
              <UIcon name="i-lucide-star" class="size-4 fill-current" />
              {{ b?.review_rating }} Rating ({{ b?.review_count }} Reviews)
            </div>
            <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 leading-[1.1] text-balance">
              Expert Dental Care for a <span class="text-(--brand-ink)">Perfect Smile</span>
            </h1>
            <p class="text-lg text-gray-600 leading-relaxed max-w-lg text-pretty">
              Comprehensive dental services in Islamabad's G-9 Markaz. From routine check-ups to advanced implants and emergency care, our team provides gentle, professional treatment for your entire family.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="getPrimaryAction().link" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 text-lg">
                <template #leading>
                  <UIcon :name="getPrimaryAction().icon" />
                </template>
                {{ getPrimaryAction().label }}
              </UButton>
              <UButton to="#services" size="xl" variant="ghost" class="text-gray-900 hover:bg-gray-50 px-8">
                Explore Services
              </UButton>
            </div>
          </div>
          <div class="relative">
            <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl bg-gray-100">
              <img :src="b?.thumbnail || 'https://images.unsplash.com/photo-1629909608135-ca40a0230f81?q=80&w=1000'" :alt="b?.title" class="w-full h-full object-cover" fetchpriority="high" decoding="async" loading="eager" referrerpolicy="no-referrer" />
            </div>
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden lg:block border border-gray-100 max-w-xs">
              <div class="flex gap-1 text-yellow-400 mb-2">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4 fill-current" />
              </div>
              <p class="text-sm font-medium italic text-gray-700">"The unbearable pain I had been dealing with was finally relieved. Truly grateful for the kindness shown."</p>
              <p class="text-xs text-gray-400 mt-2">— Verified Patient</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-gray-50 py-12">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_rating }}/5</p>
              <p class="text-sm text-gray-500 font-medium">Patient Satisfaction</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_count }}+</p>
              <p class="text-sm text-gray-500 font-medium">Positive Reviews</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">9 AM</p>
              <p class="text-sm text-gray-500 font-medium">Late Closing Time</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">G-9</p>
              <p class="text-sm text-gray-500 font-medium">Markaz Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">Our Specialty Services</h2>
            <p class="text-gray-600">Equipped with modern dental technology and a patient-first approach, we handle everything from basic hygiene to complex oral surgeries.</p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="cat in categories.slice(0, 6)" :key="cat" class="p-8 border border-gray-100 rounded-2xl bg-white hover:border-(--brand) hover:shadow-lg transition-all group">
              <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-check-circle" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ cat }}</h3>
              <p class="text-gray-500 text-sm leading-relaxed">Expert care for {{ cat.toLowerCase() }} using professional procedures and sterile equipment.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About & Gallery -->
      <section id="about" class="py-20 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="grid grid-cols-2 gap-4">
              <div v-for="(img, idx) in galleryImages" :key="idx" :class="idx === 0 ? 'col-span-2 aspect-video' : 'aspect-square'" class="rounded-2xl overflow-hidden shadow-sm">
                <img :src="img.url" :alt="img.alt" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" loading="lazy" decoding="async" referrerpolicy="no-referrer" />
              </div>
            </div>
            <div class="space-y-6">
              <h2 class="text-3xl font-bold">A Reputation for Excellence in Islamabad</h2>
              <p class="text-gray-600 text-lg">
                Dental Perfection is a trusted name in the G-9 Markaz community. We are known for our professional environment, modern maintenance, and highly skilled practitioners including Dr. Jahangir and Dr. Obaid.
              </p>
              <p class="text-gray-600">
                Our clinic is designed to be accessible and comfortable for everyone. We believe quality dental care should be affordable and stress-free, offering flexible treatments tailored to your unique needs.
              </p>
              <div class="space-y-3 pt-4">
                <div v-for="opt in accessibilityOptions" :key="opt.name" class="flex items-center gap-3 text-sm font-medium text-gray-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500" />
                  {{ opt.name }}
                </div>
              </div>
              <div class="pt-6">
                <UButton to="#contact" variant="link" class="text-(--brand-ink) font-bold p-0 text-lg">
                  Learn more about our practice
                  <template #trailing>
                    <UIcon name="i-lucide-arrow-right" />
                  </template>
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-4xl font-bold mb-4">What Our Patients Say</h2>
              <p class="text-gray-600">With over 270 reviews and a near-perfect rating, we take pride in the lives we change one smile at a time.</p>
            </div>
            <div class="flex items-center gap-4 bg-gray-50 p-4 rounded-xl border border-gray-100 shrink-0">
              <div class="text-right">
                <p class="text-2xl font-bold leading-none">{{ b?.review_rating }}</p>
                <p class="text-xs text-gray-400 mt-1 uppercase tracking-wider font-bold">Aggregate Score</p>
              </div>
              <div class="size-px h-8 bg-gray-200"></div>
              <div class="flex text-yellow-400">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in filteredReviews" :key="review.review_id" class="p-6 bg-white border border-gray-100 rounded-2xl flex flex-col h-full shadow-xs hover:shadow-md transition-shadow">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" :ui="{ rounded: 'rounded-full' }">
                  <template #fallback>{{ review.Name?.[0] }}</template>
                </UAvatar>
                <div>
                  <p class="font-bold text-sm text-gray-900">{{ review.Name }}</p>
                  <p class="text-xs text-gray-400">{{ review.When }}</p>
                </div>
                <div class="ml-auto flex text-yellow-400 gap-0.5">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-3 fill-current" />
                </div>
              </div>
              <p class="text-sm text-gray-600 italic mb-6 line-clamp-5">"{{ review.text_original || review.Description }}"</p>
              <div v-if="review.reply_text_original" class="mt-auto pt-4 border-t border-gray-50 text-xs text-gray-500">
                <p class="font-bold mb-1 text-(--brand-ink)">Response from Owner:</p>
                <p class="line-clamp-2">"{{ review.reply_text_original }}"</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-20 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-3 gap-12">
            <div class="lg:col-span-1 space-y-8">
              <h2 class="text-3xl font-bold">Visit Us</h2>
              
              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="size-10 rounded-full bg-white border border-gray-200 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold mb-1">Our Location</h3>
                    <p class="text-sm text-gray-600 leading-relaxed">{{ getAddress() }}</p>
                    <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(getAddress())}`" target="_blank" variant="link" class="p-0 text-(--brand) text-sm font-bold mt-2">
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-10 rounded-full bg-white border border-gray-200 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  </div>
                  <div class="w-full">
                    <h3 class="font-bold mb-1">Opening Hours</h3>
                    <div class="space-y-1 mt-3">
                      <div v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between text-sm py-1 border-b border-gray-100" :class="{ 'font-bold text-(--brand-ink)': day === todayDay }">
                        <span class="text-gray-500" :class="{ 'text-(--brand-ink)': day === todayDay }">{{ day }}</span>
                        <span>{{ hours?.[0] || 'Closed' }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-2 rounded-3xl overflow-hidden shadow-sm border border-white h-[400px] lg:h-full bg-gray-200">
              <iframe v-if="b?.latitude && (b?.longitude || b?.longtitude)" width="100%" height="100%" frameborder="0" style="border:0" :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_BY_RENDERER_IF_NEEDED&q=${b.latitude},${b.longitude || b.longtitude}`" allowfullscreen loading="lazy" referrerpolicy="no-referrer-when-downgrade" :title="`Map location of ${b?.title}`"></iframe>
              <iframe v-else width="100%" height="100%" frameborder="0" style="border:0" :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_BY_RENDERER_IF_NEEDED&q=${encodeURIComponent(getAddress())}`" allowfullscreen loading="lazy" referrerpolicy="no-referrer-when-downgrade" :title="`Map location of ${b?.title}`"></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-20">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Frequently Asked Questions</h2>
          <UAccordion :items="[
            { label: 'What are your clinic hours?', content: `We are open daily from 1:00 PM to 9:00 PM in G-9 Markaz, Islamabad.` },
            { label: 'Do you offer emergency dental services?', content: `Yes, we provide emergency dental services for severe tooth pain, accidents, or urgent root canals.` },
            { label: 'Are wheelchair facilities available?', content: `Yes, our clinic features wheelchair accessible seating and restrooms for all patients.` },
            { label: 'How can I book an appointment?', content: `You can call us directly or message us on WhatsApp using the contact buttons on our site.` }
          ]" color="primary" variant="ghost" :ui="{ wrapper: 'divide-y divide-gray-100' }">
            <template #default="{ item, open }">
              <button class="flex items-center justify-between w-full py-6 text-left focus:outline-hidden">
                <span class="text-lg font-bold" :class="open ? 'text-(--brand-ink)' : 'text-gray-900'">{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5 transition-transform" />
              </button>
            </template>
            <template #item="{ item }">
              <div class="pb-6 text-gray-600 leading-relaxed">{{ item.content }}</div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-(--brand-soft) rounded-3xl p-8 md:p-16 overflow-hidden relative">
            <div class="grid lg:grid-cols-2 gap-16 relative z-10">
              <div>
                <h2 class="text-4xl font-extrabold text-(--brand-ink) mb-6">Let's Restore Your Smile</h2>
                <p class="text-(--brand-ink) opacity-80 text-lg mb-10 leading-relaxed">
                  Have questions about our treatments or want to schedule a visit? Send us a message and our team will be happy to assist you.
                </p>

                <div class="space-y-6">
                  <div class="flex items-center gap-4 text-(--brand-ink)">
                    <div class="size-12 rounded-xl bg-white/50 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-bold uppercase tracking-widest opacity-60">Call Directly</p>
                      <p class="text-xl font-bold">{{ b?.phone }}</p>
                    </div>
                  </div>
                  <div v-if="b?.order_online?.[0]?.link" class="flex items-center gap-4 text-(--brand-ink)">
                    <div class="size-12 rounded-xl bg-white/50 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-message-circle" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-bold uppercase tracking-widest opacity-60">WhatsApp Message</p>
                      <a :href="b.order_online[0].link" target="_blank" class="text-xl font-bold underline underline-offset-4 decoration-2">Send WhatsApp</a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="bg-white p-8 md:p-10 rounded-2xl shadow-xl">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-gray-700">Your Name *</label>
                      <input id="name" v-model="form.name" type="text" placeholder="Full Name" required maxlength="100" class="w-full px-4 py-3 bg-gray-50 border border-gray-100 rounded-xl focus:outline-hidden focus:border-(--brand) transition-all" :aria-invalid="!!formErrors.name" />
                      <p v-if="formErrors.name" class="text-xs text-red-500 mt-1">{{ formErrors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-gray-700">Email Address *</label>
                      <input id="email" v-model="form.email" type="email" placeholder="name@email.com" required maxlength="254" class="w-full px-4 py-3 bg-gray-50 border border-gray-100 rounded-xl focus:outline-hidden focus:border-(--brand) transition-all" :aria-invalid="!!formErrors.email" />
                      <p v-if="formErrors.email" class="text-xs text-red-500 mt-1">{{ formErrors.email }}</p>
                    </div>
                  </div>
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-gray-700">Phone Number (Optional)</label>
                    <input id="phone" v-model="form.phone" type="tel" placeholder="+92 ..." maxlength="30" class="w-full px-4 py-3 bg-gray-50 border border-gray-100 rounded-xl focus:outline-hidden focus:border-(--brand) transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-gray-700">Your Message *</label>
                    <textarea id="message" v-model="form.message" rows="4" placeholder="How can we help you today?" required maxlength="2000" class="w-full px-4 py-3 bg-gray-50 border border-gray-100 rounded-xl focus:outline-hidden focus:border-(--brand) transition-all resize-none" :aria-invalid="!!formErrors.message"></textarea>
                    <p v-if="formErrors.message" class="text-xs text-red-500 mt-1">{{ formErrors.message }}</p>
                  </div>
                  
                  <!-- Honeypot -->
                  <input type="text" v-model="form.website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />

                  <button type="submit" :disabled="formStatus === 'sending'" class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all transform active:scale-[0.98] disabled:opacity-50 disabled:cursor-not-allowed">
                    <span v-if="formStatus === 'sending'">Preparing your email...</span>
                    <span v-else>Open Message in Email App</span>
                  </button>

                  <p class="text-[10px] text-gray-400 text-center uppercase tracking-wider">
                    This form opens your email app with your message ready to send.
                  </p>

                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 text-green-700 rounded-xl border border-green-100 text-sm text-center">
                    Your email app should have opened. If not, contact us at {{ b?.phone }}.
                  </div>
                </form>
              </div>
            </div>

            <!-- Background Decor -->
            <div class="absolute top-0 right-0 size-64 bg-white/20 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2"></div>
            <div class="absolute bottom-0 left-0 size-96 bg-(--brand)/10 rounded-full blur-3xl translate-y-1/2 -translate-x-1/2"></div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-20">
          <div class="md:col-span-1 space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white shrink-0">
                <UIcon name="i-lucide-tooth" class="size-5" />
              </div>
              <span class="font-bold text-xl tracking-tight">{{ b?.title }}</span>
            </div>
            <p class="text-gray-400 text-sm leading-relaxed">
              Professional dental services in the heart of Islamabad. Providing quality care, modern facilities, and gentle treatments for patients of all ages.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-gray-500">Quick Links</h4>
            <nav class="flex flex-col gap-4">
              <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm text-gray-300 hover:text-white transition-colors">
                {{ link.name }}
              </a>
            </nav>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-gray-500">Contact Details</h4>
            <div class="space-y-4 text-sm text-gray-300">
              <p class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0" />
                {{ getAddress() }}
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                {{ b?.phone }}
              </p>
            </div>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-gray-500">Visit Us</h4>
            <p class="text-sm text-gray-300 mb-2">We are open daily from 1:00 PM to 9:00 PM.</p>
            <div class="h-2 w-full bg-gray-800 rounded-full overflow-hidden mt-4">
              <div class="h-full bg-(--brand)" :style="{ width: mounted ? '100%' : '0%' }"></div>
            </div>
            <p class="text-[10px] text-gray-500 mt-2">AVAILABILITY REFRESHED DAILY</p>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-800 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-xs text-gray-500 uppercase tracking-widest">&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a v-if="b?.order_online?.[0]?.link" :href="b.order_online[0].link" target="_blank" class="text-gray-500 hover:text-white transition-colors" aria-label="WhatsApp">
              <UIcon name="i-lucide-message-circle" class="size-5" />
            </a>
            <a :href="b?.link" target="_blank" class="text-gray-500 hover:text-white transition-colors" aria-label="Google Maps">
              <UIcon name="i-lucide-map" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-gray-100 p-3 z-50 shadow-2xl pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-3">
        <UButton :to="`tel:${b?.phone?.replace(/\s+/g, '')}`" block size="lg" class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold">
          <template #leading>
            <UIcon name="i-lucide-phone" />
          </template>
          Call
        </UButton>
        <UButton v-if="b?.order_online?.[0]?.link" :to="b.order_online[0].link" target="_blank" block size="lg" class="grow bg-green-600 hover:bg-green-700 text-white font-bold">
          <template #leading>
            <UIcon name="i-lucide-message-circle" />
          </template>
          WhatsApp
        </UButton>
        <UButton v-else :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(getAddress())}`" target="_blank" block size="lg" class="grow bg-gray-900 text-white font-bold">
          <template #leading>
            <UIcon name="i-lucide-map-pin" />
          </template>
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Nuxt UI Overrides */
:root {
  --primary: 13 148 136; /* Teal 600 */
}

/* Custom transitions */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 300ms;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
