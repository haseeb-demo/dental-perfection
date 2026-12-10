
<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 73.0314336,
  latitude: 33.6903991,
  title: 'Dental Perfection',
  categories: [
    'Dental clinic',
    'Dental implants periodontist',
    'Dental implants provider',
    'Dental laboratory',
    'Dental radiology',
    'Dentist',
    'Denture care center',
    'Emergency dental service',
    'Teeth whitening service'
  ],
  category: 'Dental clinic',
  address: 'Shop#19 , Plot 16-A ,Ground Floor, Dental Perfection, Karachi Company, Chand Plaza, G-9 Markaz G 9 Markaz G-9, Islamabad, 44000, Pakistan',
  open_hours: {
    Friday: ['1–9 PM'],
    Monday: ['1–9 PM'],
    Saturday: ['1–9 PM'],
    Sunday: ['1–9 PM'],
    Thursday: ['1–9 PM'],
    Tuesday: ['1–9 PM'],
    Wednesday: ['1–9 PM']
  },
  web_site: '',
  phone: '+92 336 0956968',
  plus_code: 'M2RJ+5H Islamabad, Pakistan',
  review_count: 276,
  review_rating: 4.9,
  reviews_per_rating: { '1': 4, '2': 1, '3': 0, '4': 0, '5': 271 },
  thumbnail: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=1200&q=80',
  images: [
    'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&w=800&q=80',
    'https://images.unsplash.com/photo-1629909615184-74f495363b67?auto=format&fit=crop&w=800&q=80',
    'https://images.unsplash.com/photo-1598256989800-fe5f95da9787?auto=format&fit=crop&w=800&q=80'
  ],
  order_online: [{ link: 'https://api.whatsapp.com/send/?phone=923360956968&text&type=phone_number&app_absent=0', source: 'whatsapp.com' }],
  complete_address: {
    borough: 'G-9 Markaz G-9',
    street: 'Shop#19 , Plot 16-A ,Ground Floor, Karachi Company, Chand Plaza',
    city: 'Islamabad',
    postal_code: '44000',
    country: 'PK'
  },
  about: [
    { id: 'accessibility', name: 'Accessibility', options: [{ name: 'Wheelchair accessible restroom', enabled: true }, { name: 'Wheelchair accessible seating', enabled: true }] }
  ],
  user_reviews: [
    {
      Name: 'Engr.Rimsha ZAHID',
      Rating: 5,
      Description: 'Extremely satisfied with my experience! I had deep scaling, thorough gum cleaning, and polishing done, and the results were amazing. The procedure was handled very professionally and carefully.',
      When: '2 months ago',
      published_at: '2026-09-18T20:07:09.347865Z'
    },
    {
      Name: 'Arxi King',
      Rating: 5,
      Description: 'I went for Scaling & Polishing. Mr. Shahab did good work. He kept on asking me if I was okay & was careful with his work. Highly recommended!',
      When: '2 months ago',
      published_at: '2026-09-25T14:38:20.479889Z'
    },
    {
      Name: 'Saimiqfrancis Sharoon',
      Rating: 5,
      Description: 'I had been suffering from severe tooth pain for 3-4 days. Dr. Jhangeer khan carried out a root canal treatment with great care and professionalism. Smooth and painless.',
      When: 'a year ago',
      published_at: '2025-11-01T10:13:47.076704Z'
    },
    {
      Name: 'Altaf Ud Din',
      Rating: 5,
      Description: 'I recently visited for a routine check-up and cleaning, and I was thoroughly impressed. The staff were friendly and welcoming, and the waiting time was minimal.',
      When: 'a year ago',
      published_at: '2025-11-05T07:32:26.227234Z'
    }
  ]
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

const title = computed(() => {
  const name = b.value?.title || 'Dental Perfection'
  const cat = b.value?.category || 'Dental Clinic'
  const city = b.value?.complete_address?.city || 'Islamabad'
  return `${name} | ${cat} in ${city}`
})

const description = computed(() => {
  return b.value?.description || `Professional dental care, implants, endodontics, and preventive treatments at ${b.value?.title || 'Dental Perfection'} in ${b.value?.complete_address?.city || 'Islamabad'}. Book your appointment today.`
})

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title,
  twitterDescription: description
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mobile menu state
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Today highlighting logic
const currentDay = ref<string>('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDay.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()]
  }
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleContactSubmit = () => {
  formError.value = ''
  
  // Check honeypot
  if (form.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const phone = form.value.phone.trim()
  const message = form.value.message.trim()

  if (!name) {
    formError.value = 'Please enter your name.'
    formStatus.value = 'error'
    return
  }
  if (name.length > 100) {
    formError.value = 'Name must be under 100 characters.'
    formStatus.value = 'error'
    return
  }

  if (!email || !email.includes('@') || !email.includes('.')) {
    formError.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (email.length > 254) {
    formError.value = 'Email must be under 254 characters.'
    formStatus.value = 'error'
    return
  }

  if (phone && phone.length > 30) {
    formError.value = 'Phone number is too long.'
    formStatus.value = 'error'
    return
  }

  if (!message) {
    formError.value = 'Please enter a message.'
    formStatus.value = 'error'
    return
  }
  if (message.length > 2000) {
    formError.value = 'Message must be under 2000 characters.'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const businessEmail = (b.value?.emails && b.value.emails[0]) ? b.value.emails[0] : 'info@dentalperfection.pk'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  setTimeout(() => {
    formStatus.value = 'success'
    window.location.href = `mailto:${businessEmail}?subject=${subject}&body=${body}`
  }, 400)
}

// Helpers
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

const formatAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  const parts = [addr.street, addr.borough, addr.city, addr.postal_code].filter(Boolean)
  return parts.join(', ')
})

const mapQuery = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `${lat},${lon}`
  }
  return encodeURIComponent(formatAddress.value || b.value?.title || 'Dental Clinic')
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(formatAddress.value)}&z=15&output=embed`
})

const mapDirectionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(formatAddress.value)}`
})

const categoriesList = computed(() => {
  if (Array.isArray(b.value?.categories)) {
    return b.value.categories.filter(Boolean)
  }
  return b.value?.category ? [b.value.category] : []
})

const validImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    for (const img of b.value.images) {
      if (img && typeof img === 'string') imgs.push(img)
    }
  }
  return Array.from(new Set(imgs)).slice(0, 9)
})

const validReviews = computed(() => {
  if (!Array.isArray(b.value?.user_reviews)) return []
  const map = new Map()
  for (const r of b.value.user_reviews) {
    const text = cleanString(r.text_original || r.Description || r.text_translated)
    if (text && r.Name) {
      map.set(r.review_id || r.Name + text, {
        name: cleanString(r.Name),
        rating: Number(r.Rating) || 5,
        text,
        when: cleanString(r.When || r.published_at),
        picture: cleanString(r.ProfilePicture)
      })
    }
  }
  return Array.from(map.values()).slice(0, 6)
})

const enabledAccessibility = computed(() => {
  if (!Array.isArray(b.value?.about)) return []
  const accGroup = b.value.about.find(g => g.id === 'accessibility')
  if (!accGroup || !Array.isArray(accGroup.options)) return []
  return accGroup.options.filter(o => o.enabled).map(o => o.name)
})

const orderOnlineLink = computed(() => {
  if (Array.isArray(b.value?.order_online) && b.value.order_online.length > 0) {
    return b.value.order_online[0]?.link || ''
  }
  return ''
})

const hoursEntries = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return []
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return daysOrder.map(day => {
    const val = (oh as Record<string, any>)[day]
    let times = 'Closed'
    if (Array.isArray(val) && val.length > 0) {
      times = val.join(', ')
    } else if (typeof val === 'string' && val.trim()) {
      times = val.trim()
    }
    return { day, times }
  })
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-11 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) font-bold text-xl transition-transform group-hover:scale-105">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="font-bold text-lg sm:text-xl tracking-tight block text-stone-900">{{ b?.title || 'Dental Perfection' }}</span>
            <span class="text-xs text-stone-500 font-medium block">{{ b?.category || 'Dental Clinic' }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden sm:flex items-center gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl border border-stone-200 text-sm font-semibold text-stone-700 hover:bg-stone-50 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a v-if="orderOnlineLink" :href="orderOnlineLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) shadow-xs transition-all">
            <UIcon name="i-lucide-calendar-check" class="size-4" />
            <span>Book Appointment</span>
          </a>
          <a v-else href="#contact" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) shadow-xs transition-all">
            <UIcon name="i-lucide-mail" class="size-4" />
            <span>Enquire Now</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          class="md:hidden p-2.5 rounded-xl text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          @click="toggleMobileMenu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <nav class="flex flex-col space-y-3 text-base font-medium text-stone-700">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-stone-50">About</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-stone-50">Services</a>
          <a href="#gallery" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-stone-50">Gallery</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-stone-50">Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-stone-50">Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-stone-50">Location</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-stone-50">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-lg hover:bg-stone-50">Contact</a>
        </nav>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl border border-stone-200 text-sm font-semibold text-stone-700">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a v-if="orderOnlineLink" :href="orderOnlineLink" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark)">
            <UIcon name="i-lucide-calendar-check" class="size-4" />
            <span>Book Appointment</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-20 md:pb-32 overflow-hidden bg-gradient-to-b from-stone-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand) text-xs sm:text-sm font-semibold">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>{{ b?.category || 'Professional Dental Clinic' }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-stone-900 text-balance">
                {{ b?.title || 'Dental Perfection' }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Providing specialized dental implants, periodontal care, root canal treatments, and advanced restorative procedures in a comfortable, professional environment.
              </p>

              <!-- Ratings Badge -->
              <div v-if="b?.review_rating" class="flex flex-wrap items-center gap-4 pt-2">
                <div class="flex items-center gap-1.5 bg-amber-50 border border-amber-200/60 px-3 py-1.5 rounded-xl">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-sm font-bold text-stone-800">{{ b.review_rating }}</span>
                  <span class="text-xs text-stone-500">({{ b.review_count || 0 }} reviews)</span>
                </div>
                <div v-if="b?.complete_address?.city" class="flex items-center gap-1.5 text-sm text-stone-600">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ b.complete_address.city }}</span>
                </div>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a 
                  v-if="orderOnlineLink" 
                  :href="orderOnlineLink" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl bg-(--brand) text-white font-semibold shadow-md hover:bg-(--brand-dark) transition-all text-base"
                >
                  <UIcon name="i-lucide-calendar-check" class="size-5" />
                  <span>Book an Appointment</span>
                </a>
                <a 
                  v-if="b?.phone" 
                  :href="`tel:${b.phone}`" 
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl bg-white border border-stone-300 text-stone-800 font-semibold hover:bg-stone-50 transition-all text-base shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call {{ b.phone }}</span>
                </a>
                <a 
                  v-if="!orderOnlineLink && !b?.phone" 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl bg-(--brand) text-white font-semibold shadow-md hover:bg-(--brand-dark) transition-all text-base"
                >
                  <UIcon name="i-lucide-mail" class="size-5" />
                  <span>Send Enquiry</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl overflow-hidden shadow-2xl border border-stone-200/80 bg-stone-100 aspect-4/3 sm:aspect-square">
                <img 
                  :src="b?.thumbnail || 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=1200&q=80'" 
                  alt="Dental clinic treatment room" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: Event) => { (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&w=800&q=80' }"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/50 via-transparent to-transparent flex items-end p-6">
                  <div class="text-white space-y-1">
                    <p class="font-bold text-lg">State-of-the-Art Dental Care</p>
                    <p class="text-xs text-stone-200">Professional equipment and experienced practitioners</p>
                  </div>
                </div>
              </div>
              <!-- Decorative element -->
              <div class="absolute -bottom-6 -left-6 size-32 bg-(--brand-soft) rounded-3xl -z-10 blur-xl"></div>
              <div class="absolute -top-6 -right-6 size-32 bg-sky-100 rounded-3xl -z-10 blur-xl"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-stone-200 bg-stone-50/80 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-white border border-stone-200/60 shadow-xs">
              <div class="inline-flex size-10 rounded-xl bg-(--brand-soft) text-(--brand) items-center justify-center mb-2">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <p class="text-2xl font-extrabold text-stone-900">{{ b?.review_rating || '4.9' }} / 5.0</p>
              <p class="text-xs text-stone-500 font-medium mt-1">Based on {{ b?.review_count || 276 }} Patient Reviews</p>
            </div>
            
            <div class="p-4 rounded-2xl bg-white border border-stone-200/60 shadow-xs">
              <div class="inline-flex size-10 rounded-xl bg-emerald-50 text-emerald-600 items-center justify-center mb-2">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <p class="text-2xl font-extrabold text-stone-900">Open Daily</p>
              <p class="text-xs text-stone-500 font-medium mt-1">1:00 PM – 9:00 PM</p>
            </div>

            <div class="p-4 rounded-2xl bg-white border border-stone-200/60 shadow-xs">
              <div class="inline-flex size-10 rounded-xl bg-indigo-50 text-indigo-600 items-center justify-center mb-2">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <p class="text-xl font-extrabold text-stone-900 truncate">{{ b?.complete_address?.city || 'Islamabad' }}</p>
              <p class="text-xs text-stone-500 font-medium mt-1 truncate">{{ b?.complete_address?.borough || 'G-9 Markaz' }}</p>
            </div>

            <div class="p-4 rounded-2xl bg-white border border-stone-200/60 shadow-xs">
              <div class="inline-flex size-10 rounded-xl bg-rose-50 text-rose-600 items-center justify-center mb-2">
                <UIcon name="i-lucide-heart-pulse" class="size-5" />
              </div>
              <p class="text-2xl font-extrabold text-stone-900">Expert Care</p>
              <p class="text-xs text-stone-500 font-medium mt-1">Advanced Procedures</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-stone-900 tracking-tight">
                Committed to Gentle, Professional, and Quality Dental Care
              </h2>
              <p class="text-base sm:text-lg text-stone-600 leading-relaxed">
                Located in the heart of {{ b?.complete_address?.city || 'Islamabad' }} at {{ b?.complete_address?.street || 'G-9 Markaz' }}, {{ b?.title || 'Dental Perfection' }} offers comprehensive dental services tailored to your oral health needs. From routine check-ups and cleanings to complex root canal treatments, implants, and periodontal care, our clinical team prioritizes patient comfort and meticulous clinical standards.
              </p>

              <!-- Accessibility Attributes -->
              <div v-if="enabledAccessibility.length > 0" class="pt-2 space-y-3">
                <p class="text-sm font-semibold text-stone-900">Clinic Amenities & Accessibility:</p>
                <div class="flex flex-wrap gap-2">
                  <span v-for="opt in enabledAccessibility" :key="opt" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-stone-100 text-stone-700 text-xs font-medium">
                    <UIcon name="i-lucide-check" class="size-3.5 text-(--brand)" />
                    <span>{{ opt }}</span>
                  </span>
                </div>
              </div>

              <div class="pt-4 flex items-center gap-4">
                <a href="#contact" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
                  <span>Get in Touch</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-square bg-stone-100">
                    <img 
                      src="https://images.unsplash.com/photo-1598256989800-fe5f95da9787?auto=format&fit=crop&w=600&q=80" 
                      alt="Dental equipment" 
                      class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                  </div>
                  <div class="p-6 rounded-2xl bg-(--brand-soft) border border-sky-100 space-y-2">
                    <p class="font-extrabold text-2xl text-(--brand)">270+</p>
                    <p class="text-xs text-stone-600 font-medium">Satisfied Patient Reviews on Google Maps</p>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="p-6 rounded-2xl bg-stone-900 text-white space-y-2">
                    <p class="font-extrabold text-2xl text-amber-400">4.9 ★</p>
                    <p class="text-xs text-stone-300 font-medium">Consistently rated for gentle and professional procedures</p>
                  </div>
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-square bg-stone-100">
                    <img 
                      src="https://images.unsplash.com/photo-1629909615184-74f495363b67?auto=format&fit=crop&w=600&q=80" 
                      alt="Consultation room" 
                      class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 md:py-28 bg-stone-50/60 border-t border-stone-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">Our Specializations</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-stone-900 tracking-tight">Professional Dental Services</h2>
            <p class="text-base sm:text-lg text-stone-600">
              We offer a wide range of specialized dental treatments delivered with precision, care, and modern clinical equipment.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(cat, idx) in categoriesList" :key="cat" class="bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between space-y-4">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon :name="idx % 2 === 0 ? 'i-lucide-activity' : 'i-lucide-smile'" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-stone-900 mb-2">{{ cat }}</h3>
                <p class="text-sm text-stone-600 leading-relaxed">
                  Expertly provided treatment procedure focusing on patient comfort, durability, and top-tier clinical hygiene standards.
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-(--brand)">Available at clinic</span>
                <a v-if="orderOnlineLink" :href="orderOnlineLink" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-stone-700 hover:text-(--brand) inline-flex items-center gap-1">
                  <span>Book</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="validImages.length >= 3" id="gallery" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">Clinic Visuals</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-stone-900 tracking-tight">Explore Our Facility</h2>
            <p class="text-base sm:text-lg text-stone-600">
              Take a look inside our clean, modern dental practice equipped for your comfort and safety.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in validImages" :key="idx" class="rounded-2xl overflow-hidden shadow-sm border border-stone-200/80 aspect-4/3 bg-stone-100 group">
              <img 
                :src="img" 
                :alt="`${b?.title || 'Dental clinic'} photo ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="(e: Event) => { (e.target as HTMLElement).closest('.rounded-2xl')?.remove() }"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-sky-950 text-sky-400 text-xs font-bold uppercase tracking-wider">Why Patients Trust Us</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
                Excellence in Every Dental Procedure
              </h2>
              <p class="text-stone-300 text-base leading-relaxed">
                With a 4.9-star rating across hundreds of verified patient reviews, {{ b?.title || 'Dental Perfection' }} is dedicated to providing honest, pain-managed, and professional dental care.
              </p>
              <div class="pt-2">
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call Us Today</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-stone-800/80 border border-stone-700/60 space-y-3">
                <div class="size-10 rounded-xl bg-sky-950 text-sky-400 flex items-center justify-center">
                  <UIcon name="i-lucide-shield-check" class="size-5" />
                </div>
                <h3 class="font-bold text-lg text-white">Experienced Practitioners</h3>
                <p class="text-sm text-stone-300">
                  Procedures performed with great care and professionalism, as highlighted by our patients.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-800/80 border border-stone-700/60 space-y-3">
                <div class="size-10 rounded-xl bg-sky-950 text-sky-400 flex items-center justify-center">
                  <UIcon name="i-lucide-heart" class="size-5" />
                </div>
                <h3 class="font-bold text-lg text-white">Pain-Managed Approach</h3>
                <p class="text-sm text-stone-300">
                  Our clinicians aim to keep discomfort to an absolute minimum during deep cleaning and root canals.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-800/80 border border-stone-700/60 space-y-3">
                <div class="size-10 rounded-xl bg-sky-950 text-sky-400 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-5" />
                </div>
                <h3 class="font-bold text-lg text-white">Spotless Clinic</h3>
                <p class="text-sm text-stone-300">
                  Modern, well-maintained equipment and a clean environment ensuring the highest safety standards.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-800/80 border border-stone-700/60 space-y-3">
                <div class="size-10 rounded-xl bg-sky-950 text-sky-400 flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-bold text-lg text-white">Flexible Hours</h3>
                <p class="text-sm text-stone-300">
                  Open 7 days a week from 1:00 PM to 9:00 PM to accommodate your busy schedule.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-sky-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl font-extrabold text-stone-900 tracking-tight">Ready to Restore Your Smile?</h2>
          <p class="text-stone-600 max-w-2xl mx-auto text-base">
            Book an appointment today with {{ b?.title || 'Dental Perfection' }} in {{ b?.complete_address?.city || 'Islamabad' }}.
          </p>
          <div class="flex flex-wrap justify-center gap-4">
            <a v-if="orderOnlineLink" :href="orderOnlineLink" target="_blank" rel="noopener noreferrer" class="px-7 py-3.5 rounded-xl bg-(--brand) text-white font-semibold shadow-md hover:bg-(--brand-dark) transition-colors">
              Book via WhatsApp
            </a>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-7 py-3.5 rounded-xl bg-white border border-stone-300 text-stone-800 font-semibold hover:bg-stone-50 transition-colors shadow-xs">
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">Patient Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-stone-900 tracking-tight">Selected Reviews</h2>
              <p class="text-base text-stone-600">Read what our patients have to say about their experience with us.</p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-4 bg-stone-50 border border-stone-200/80 p-4 rounded-2xl">
              <div class="text-3xl font-extrabold text-stone-900">{{ b.review_rating }}</div>
              <div>
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-xs text-stone-500 font-medium mt-0.5">Overall rating from {{ b?.review_count || 276 }} reviews</p>
              </div>
            </div>
          </div>

          <div v-if="validReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(rev, idx) in validReviews" :key="idx" class="bg-stone-50 p-6 rounded-2xl border border-stone-200/80 flex flex-col justify-between space-y-4 shadow-xs">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-stone-400 font-medium">{{ rev.when }}</span>
                </div>
                <p class="text-sm text-stone-700 leading-relaxed italic">"{{ rev.text }}"</p>
              </div>
              <div class="pt-4 border-t border-stone-200/60 flex items-center gap-3">
                <div class="size-9 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-sm">
                  {{ rev.name.charAt(0).toUpperCase() }}
                </div>
                <div>
                  <p class="text-sm font-bold text-stone-900">{{ rev.name }}</p>
                  <p class="text-xs text-stone-500">Verified Google Reviewer</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-stone-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-stone-50/60 border-t border-stone-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-stone-900 tracking-tight">Opening Hours</h2>
            <p class="text-base text-stone-600">We are open 7 days a week to serve your dental needs.</p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200/80 shadow-xs overflow-hidden">
            <div class="divide-y divide-stone-100">
              <div 
                v-for="entry in hoursEntries" 
                :key="entry.day" 
                class="flex items-center justify-between px-6 py-4 text-sm"
                :class="{ 'bg-(--brand-soft) font-bold text-(--brand)': currentDay === entry.day }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-stone-900 font-medium">{{ entry.day }}</span>
                  <span v-if="currentDay === entry.day" class="text-[10px] uppercase tracking-wider px-2 py-0.5 rounded-full bg-(--brand) text-white">Today</span>
                </div>
                <span class="text-stone-600">{{ entry.times }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="formatAddress" id="location" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-stone-900 tracking-tight">Our Location</h2>
            <p class="text-base text-stone-600">{{ formatAddress }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-stone-50 p-8 rounded-2xl border border-stone-200/80">
              <div class="flex items-start gap-4">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <div>
                  <h3 class="font-bold text-stone-900 text-lg">Address</h3>
                  <p class="text-stone-600 text-sm mt-1 leading-relaxed">{{ formatAddress }}</p>
                </div>
              </div>

              <div v-if="b?.phone" class="flex items-start gap-4">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-phone" class="size-5" />
                </div>
                <div>
                  <h3 class="font-bold text-stone-900 text-lg">Phone</h3>
                  <a :href="`tel:${b.phone}`" class="text-(--brand) text-sm font-semibold mt-1 block hover:underline">{{ b.phone }}</a>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-navigation" class="size-5" />
                </div>
                <div>
                  <h3 class="font-bold text-stone-900 text-lg">Directions</h3>
                  <a :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-(--brand) text-sm font-semibold mt-1 hover:underline">
                    <span>Open in Google Maps</span>
                    <UIcon name="i-lucide-external-link" class="size-3.5" />
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] rounded-2xl overflow-hidden border border-stone-200/80 shadow-xs">
              <iframe 
                :src="mapEmbedUrl" 
                class="w-full h-full border-0" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Map Location"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-stone-50/60 border-t border-stone-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-stone-900 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-base text-stone-600">Find answers to common questions about our dental clinic.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-stone-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-bold text-stone-900 cursor-pointer list-none">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                We are open 7 days a week (Monday through Sunday) from 1:00 PM to 9:00 PM.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-bold text-stone-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                You can easily book an appointment by contacting us via phone at {{ b?.phone || '+92 336 0956968' }} or through our WhatsApp booking link.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-bold text-stone-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                Our clinic is located at {{ formatAddress }}.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-bold text-stone-900 cursor-pointer list-none">
                <span>What services do you provide?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                We provide dental implants, periodontal care, root canal treatments, scaling and polishing, teeth whitening, dentures, and emergency dental services.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand) text-xs font-bold uppercase tracking-wider">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-stone-900 tracking-tight">Contact Us</h2>
            <p class="text-base text-stone-600">Reach out to us for appointments, inquiries, or emergency dental support.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200/80 space-y-6 shadow-xs">
                <h3 class="text-xl font-bold text-stone-900">Clinic Information</h3>

                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Phone Number</p>
                    <a :href="`tel:${b.phone}`" class="text-sm font-bold text-stone-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="formatAddress" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Address</p>
                    <p class="text-sm font-bold text-stone-900">{{ formatAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Hours</p>
                    <p class="text-sm font-bold text-stone-900">Mon – Sun: 1:00 PM – 9:00 PM</p>
                  </div>
                </div>

                <div v-if="orderOnlineLink" class="pt-4 border-t border-stone-200/60">
                  <a :href="orderOnlineLink" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-emerald-600 text-white font-semibold text-sm hover:bg-emerald-700 transition-colors shadow-xs">
                    <UIcon name="i-lucide-message-circle" class="size-4" />
                    <span>Chat on WhatsApp</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="lg:col-span-7 bg-stone-50 p-8 rounded-2xl border border-stone-200/80 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div>
                  <h3 class="text-xl font-bold text-stone-900 mb-1">Send Us a Message</h3>
                  <p class="text-xs text-stone-500">Fill out the form below to open your email application with your inquiry ready.</p>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-input">Website</label>
                  <input id="website-input" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formError" class="p-3 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-xs font-medium" aria-live="polite">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm font-medium space-y-1" aria-live="polite">
                  <p class="font-bold">Email client opened successfully!</p>
                  <p class="text-xs">If your email app did not open automatically, contact us directly at <span class="font-semibold">info@dentalperfection.pk</span> or call <span class="font-semibold">{{ b?.phone }}</span>.</p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div class="space-y-1.5">
                    <label for="contact-name" class="block text-xs font-bold uppercase tracking-wider text-stone-700">Name <span class="text-rose-500">*</span></label>
                    <input 
                      id="contact-name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Your full name"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>
                  <div class="space-y-1.5">
                    <label for="contact-email" class="block text-xs font-bold uppercase tracking-wider text-stone-700">Email <span class="text-rose-500">*</span></label>
                    <input 
                      id="contact-email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your.email@example.com"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="contact-phone" class="block text-xs font-bold uppercase tracking-wider text-stone-700">Phone Number (Optional)</label>
                  <input 
                    id="contact-phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 0000000"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="contact-message" class="block text-xs font-bold uppercase tracking-wider text-stone-700">Message <span class="text-rose-500">*</span></label>
                  <textarea 
                    id="contact-message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="How can we help you with your dental care?"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                  ></textarea>
                </div>

                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full py-4 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) shadow-md transition-all disabled:opacity-50 min-h-[44px]"
                >
                  {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                </button>

                <p class="text-center text-xs text-stone-500">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-white border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-sky-950 text-sky-400 flex items-center justify-center font-bold text-lg">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <span class="font-bold text-lg tracking-tight">{{ b?.title || 'Dental Perfection' }}</span>
            </div>
            <p class="text-stone-400 text-sm leading-relaxed">
              Professional dental clinic offering implants, periodontics, root canals, and restorative treatments in {{ b?.complete_address?.city || 'Islamabad' }}.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="font-bold text-sm uppercase tracking-wider text-stone-300">Quick Links</h3>
            <ul class="space-y-2 text-sm text-stone-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="font-bold text-sm uppercase tracking-wider text-stone-300">Services</h3>
            <ul class="space-y-2 text-sm text-stone-400">
              <li v-for="cat in categoriesList.slice(0, 4)" :key="cat">{{ cat }}</li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="font-bold text-sm uppercase tracking-wider text-stone-300">Contact</h3>
            <ul class="space-y-2 text-sm text-stone-400">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a></li>
              <li v-if="formatAddress">{{ formatAddress }}</li>
              <li>Open Daily: 1:00 PM – 9:00 PM</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Perfection' }}. All rights reserved.</p>
          <p>Professional healthcare services provided with care.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl border border-stone-300 text-stone-800 font-semibold text-sm bg-white shadow-xs">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call</span>
      </a>
      <a v-if="orderOnlineLink" :href="orderOnlineLink" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs">
        <UIcon name="i-lucide-calendar-check" class="size-4" />
        <span>Book</span>
      </a>
      <a v-else href="#contact" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs">
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
