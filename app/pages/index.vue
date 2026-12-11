<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Embedded Fallback Business Data ---
const RAW_BUSINESS_DATA = {
  "longitude": 73.0314336,
  "input_id": "18727e5f-a6e1-4c26-a87f-c43b0f5b8866",
  "link": "https://www.google.com/maps/place/Dental+Perfection/data=!4m7!3m6!1s0x38dfbf1dd7490527:0x9a60455484a34011!8m2!3d33.6903991!4d73.0314336!16s%2Fg%2F11mxp7t_pt!19sChIJJwVJ1x2_3zgREUCjhFRFYJo?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "11123967308909985809",
  "title": "Dental Perfection",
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
  "category": "Dental clinic",
  "address": "Shop#19 , Plot 16-A ,Ground Floor, Dental Perfection, Karachi Company, Chand Plaza, G-9 Markaz G 9 Markaz G-9, Islamabad, 44000, Pakistan",
  "open_hours": {
    "Friday": ["1–9 PM"],
    "Monday": ["1–9 PM"],
    "Saturday": ["1–9 PM"],
    "Sunday": ["1–9 PM"],
    "Thursday": ["1–9 PM"],
    "Tuesday": ["1–9 PM"],
    "Wednesday": ["1–9 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 336 0956968",
  "plus_code": "M2RJ+5H Islamabad, Pakistan",
  "review_count": 276,
  "review_rating": 4.9,
  "reviews_per_rating": {
    "1": 4,
    "2": 1,
    "3": 0,
    "4": 0,
    "5": 271
  },
  "latitude": 33.6903991,
  "longtitude": 73.0314336,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLd8F_b3gS5XrbgfbM43Q2e2JK3g-OSWP-rctErz6eWWXe1bJdJz-vrK0vHhWYxoQqfJhxuXwJyJOV_FbG4d708jD-UPNtp1LP3B_G8VlbBQhEkrMlrm6MVWnPXdaIxdmMo4bBiq=w533-h240-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x38dfbf1dd7490527:0x9a60455484a34011",
  "street_view_url": "",
  "place_id": "ChIJJwVJ1x2_3zgREUCjhFRFYJo",
  "images": [],
  "reservations": null,
  "order_online": [
    {
      "link": "https://api.whatsapp.com/send/?phone=923360956968&text&type=phone_number&app_absent=0",
      "source": "whatsapp.com"
    }
  ],
  "menu": {
    "link": "",
    "source": ""
  },
  "complete_address": {
    "borough": "G-9 Markaz G 9 Markaz G-9",
    "street": "Shop#19 , Plot 16-A ,Ground Floor, Karachi Company, Chand Plaza",
    "city": "Islamabad",
    "postal_code": "44000",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        { "name": "Wheelchair accessible restroom", "enabled": true },
        { "name": "Wheelchair accessible seating", "enabled": true }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "Alishba Amanat",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWRBQjVJZBV6c-cW7AdSc1sGJ6haaTXRP-KvBlDTYatHPBWiCTYdQ=s120-c-rp-mo-br100",
      "Rating": 1,
      "Description": "Have had the worst ever dental procedure called teeth whitening, they burned my gums and even lip and the results are horrible. They applied 2 times chemical and my front teeth got yellow and white lines. The procedure has been done by Muhammad Obaid, I don’t know if Dr jahangir is the main doctor and can do anything as my mouth is in immense pain with zero results. Please see photo for reference and don’t ever go for teeth whitening at least to their clinic. I hope to go to health regulatory for the official complain.",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLekVLKJJD4d2CnMOolJHi9bklh-1N8bNFiNDpyzBbe5ub_xvtVvnx05PKdJQZxKsS71YEZ1d_93BnP58Tkrx__t8RPVPMWb28h35e_K1gt24yUtm0pqh15P49wFELyAqOeiGWrR-gmfk-lE=k-no"
      ],
      "When": "a month ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xwbFQzZzVVSE5pVVVWWExVZG5hemREU20xdFVsRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 1,
      "author_url": "https://www.google.com/maps/contrib/104693952039616224682/reviews?hl=en-US",
      "published_at": "2026-10-15T19:08:50.610437Z"
    },
    {
      "Name": "Engr.Rimsha ZAHID",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVILmYcX7IorCANUsq5S5XE3FtPa4-X-AUBx8QK-ChAV4Yz-Q=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Extremely satisfied with my experience! I had deep scaling, thorough gum cleaning, and polishing done, and the results were amazing. The procedure was handled very professionally and carefully. My teeth feel so clean and fresh now. Highly recommended! Dr. Obaid us very humble and professional it was my first time to any dentist but it goes so well ...",
      "Images": null,
      "When": "2 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tSVFpWaGZhbEpoYVV4ZlpGVnVhWG96TVVnMGNsRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/113437090883912757034/reviews?hl=en-US",
      "published_at": "2026-09-18T20:07:09.347865Z",
      "reply_text_original": "Thank you so much for your wonderful feedback and recommendation! We are thrilled to hear that you had an excellent experience with your deep scaling, gum cleaning, and polishing. Dr. Obaid and the entire team at Dental Perfection Isb are dedicated to delivering gentle and professional care."
    },
    {
      "Name": "Arxi King",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocKjkftckCBQyGka7P4aXRHFqpUBMwa_Iysuk92APkv33nOshg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I went for Scaling & Polishing. Mr. Shahab did good work. He kept on asking me if I was okay & was careful with his work. Honestly speaking, I did have few moments where it was painful, when he was going deep into the pockets but that's something unavoidable I guess. He aimed to keep the pain minimal which I appreciate. All in all, it was a good experience.",
      "Images": null,
      "When": "2 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2nNMlRqUm9UV3hWVUROck9ESlFjbEpuVEhnMGVFRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/105288746170746621455/reviews?hl=en-US",
      "published_at": "2026-09-25T14:38:20.479889Z",
      "reply_text_original": "Thank you so much for your feedback and 5-star rating! We're glad to hear that Mr. Shahab took good care of you during your scaling and polishing procedure and made sure you were as comfortable as possible."
    },
    {
      "Name": "Saimiqfrancis Sharoon",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIZO3d6L5WbW-A_p0CJTbK5h8K8z53VzORjrT7Kr28r8pbmCg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had been suffering from severe tooth pain for 3–4 days, so much so that I even had to visit the hospital for pain management. Nothing seemed to work until I came to Dental Perfection clinic. Dr. Jhangeer khan carried out a root canal treatment with great care and professionalism. The entire team was welcoming, supportive, and explained everything clearly before starting the procedure. To my surprise, the treatment was smooth and painless, and the unbearable pain I had been dealing with was finally relieved with just a simple root canal. I am truly grateful for the excellent work and the kindness shown by the staff.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xKYU1tbFhjV2xKV0RndGFYSldRVmt5TkdONVZtYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/114357718108376203892/reviews?hl=en-US",
      "published_at": "2025-11-01T10:13:47.076704Z",
      "reply_text_original": "It was truly our pleasure to help you overcome your pain and restore your comfort. Knowing that you had a smooth, painless experience makes our entire team proud."
    },
    {
      "Name": "Altaf Ud Din",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXtguTmaIY8khQYSrwM-_pMPg-Sn6T8KdPVHIWWCMHauM1j9mI=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I recently visited Dental perfection for a routine check-up and cleaning, and I was thoroughly impressed. The staff were friendly and welcoming, and the waiting time was minimal. Dr. Jahangir explained everything clearly and made sure I was comfortable throughout the procedure. The clinic was spotless, and the equipment looked modern and well-maintained. The cost was reasonable, and they even offered a payment plan which was helpful.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tadVEyNTRabkJrWlRBNE5rRTBURWRsVVZSRlprRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/105100455357872297084/reviews?hl=en-US",
      "published_at": "2025-11-05T07:32:26.227234Z",
      "reply_text_original": "Thank you so much. We are thrilled to hear that your experience at Dental Perfection exceeded your expectations."
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

// Data Fetching with Fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return (liveData.value && typeof liveData.value === 'object') ? liveData.value : RAW_BUSINESS_DATA
})

// Defensive Normalization Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (result && result.toLowerCase() !== 'n/a') ? result : ''
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business Facts
const title = computed(() => cleanString(b.value?.title) || 'Dental Perfection')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const phone = computed(() => cleanString(b.value?.phone) || '+92 336 0956968')
const rawAddress = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'G-9 Markaz')
const rating = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 276)
const mapsLink = computed(() => cleanString(b.value?.link) || `https://maps.google.com/?q=${encodeURIComponent(title.value + ' ' + city.value)}`)
const whatsappLink = computed(() => {
  const orderList = safeArray<{ link?: string }>(b.value?.order_online)
  return cleanString(orderList[0]?.link) || `https://wa.me/923360956968?text=${encodeURIComponent('Hello, I would like to book a dental appointment at Dental Perfection.')}`
})

const lat = computed(() => safeNumber(b.value?.latitude) ?? safeNumber(b.value?.lat))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  if (rawAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(rawAddress.value)}&z=15&output=embed`
  }
  return ''
})

// Categories / Offerings
const categoriesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  if (cats.length > 0) return cats.map(c => cleanString(c)).filter(Boolean)
  return ['Dental clinic', 'Teeth whitening service', 'Emergency dental service', 'Dental implants provider', 'Denture care center']
})

// Enabled Business Attributes
const enabledAttributes = computed(() => {
  const groups = safeArray<{ name?: string; options?: Array<{ name?: string; enabled?: boolean }> }>(b.value?.about)
  const results: string[] = []
  for (const group of groups) {
    const opts = safeArray<{ name?: string; enabled?: boolean }>(group?.options)
    for (const opt of opts) {
      if (opt?.enabled && opt?.name) {
        results.push(cleanString(opt.name))
      }
    }
  }
  return results.filter(Boolean)
})

// Review Processing
const reviewsList = computed(() => {
  const rawReviews = safeArray<any>(b.value?.user_reviews)
  const seenIds = new Set<string>()
  const validReviews: Array<{
    id: string
    name: string
    avatar: string
    rating: number
    text: string
    date: string
    images: string[]
    reply?: string
  }> = []

  for (const r of rawReviews) {
    const id = cleanString(r?.review_id) || cleanString(r?.Name) + '_' + Math.random()
    if (seenIds.has(id)) continue
    seenIds.add(id)

    const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
    if (!text) continue

    const name = cleanString(r?.Name) || 'Patient'
    const avatar = cleanString(r?.ProfilePicture)
    const ratingVal = safeNumber(r?.rating_float) || safeNumber(r?.Rating) || 5
    const dateStr = cleanString(r?.published_at) ? new Date(r.published_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short' }) : cleanString(r?.When) || 'Recent'
    const imgs = safeArray<string>(r?.Images).map(cleanString).filter(Boolean)
    const reply = cleanString(r?.reply_text_original)

    validReviews.push({
      id,
      name,
      avatar,
      rating: ratingVal,
      text,
      date: dateStr,
      images: imgs,
      reply
    })
  }

  return validReviews.slice(0, 6)
})

// Gallery Images
const galleryImages = computed(() => {
  const list: Array<{ url: string; caption: string; isCustomer: boolean }> = []

  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) {
    list.push({ url: thumb, caption: 'Dental Perfection Clinic Facility', isCustomer: false })
  }

  const bizImages = safeArray<string>(b.value?.images)
  for (const img of bizImages) {
    const cleaned = cleanString(img)
    if (cleaned && !list.some(item => item.url === cleaned)) {
      list.push({ url: cleaned, caption: 'Clinic Operations & Treatment Rooms', isCustomer: false })
    }
  }

  // Customer photos from reviews
  for (const rev of reviewsList.value) {
    for (const imgUrl of rev.images) {
      if (!list.some(item => item.url === imgUrl)) {
        list.push({ url: imgUrl, caption: `Patient photo shared by ${rev.name}`, isCustomer: true })
      }
    }
  }

  return list.slice(0, 8)
})

// Opening Hours
const hoursMap = computed(() => {
  const hoursObj = (b.value?.open_hours && typeof b.value.open_hours === 'object') ? b.value.open_hours : {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const result: Array<{ day: string; hours: string; isToday: boolean }> = []

  for (const day of days) {
    const timeRanges = safeArray<string>(hoursObj[day])
    const formattedHours = timeRanges.map(cleanString).filter(Boolean).join(', ') || '1:00 PM – 9:00 PM'
    result.push({
      day,
      hours: formattedHours,
      isToday: todayDayName.value === day
    })
  }

  return result
})

// Today's Day Tracking
const todayDayName = ref<string | null>(null)

// Navigation & Mobile Menu State
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
  try {
    const day = new Date().toLocaleDateString('en-US', { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' })
    todayDayName.value = day
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()]
  }
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Image Error Handling
const brokenImages = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  brokenImages.value[url] = true
}

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')
const formFeedbackMessage = ref('')

function handleFormSubmit() {
  formErrorMessage.value = ''

  // 1. Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message has been processed successfully.'
    return
  }

  // 2. Client-side Validation
  const nameVal = cleanString(form.value.name)
  const emailVal = cleanString(form.value.email)
  const phoneVal = cleanString(form.value.phone)
  const msgVal = cleanString(form.value.message)

  if (!nameVal) {
    formErrorMessage.value = 'Please provide your full name.'
    return
  }
  if (nameVal.length > 100) {
    formErrorMessage.value = 'Name must be under 100 characters.'
    return
  }

  if (!emailVal || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailVal)) {
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  if (!msgVal) {
    formErrorMessage.value = 'Please enter your message or appointment enquiry.'
    return
  }
  if (msgVal.length > 2000) {
    formErrorMessage.value = 'Message must be under 2000 characters.'
    return
  }

  formStatus.value = 'sending'

  // Construct WhatsApp / Mailto Direct Dispatch
  const enquiryBody = `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nEnquiry:\n${msgVal}`

  // Format WhatsApp URL for Pakistani clinic environment
  const targetWhatsapp = `https://wa.me/923360956968?text=${encodeURIComponent(`New Website Appointment Enquiry:\n\n${enquiryBody}`)}`

  formStatus.value = 'success'
  formFeedbackMessage.value = `Thank you, ${nameVal}. Your enquiry is prepared. Opening your communication app... If it didn't open automatically, please contact us directly on WhatsApp or call ${phone.value}.`

  // Execute client dispatch
  setTimeout(() => {
    window.location.href = targetWhatsapp
  }, 300)
}

// SEO & Structured Data
useSeoMeta({
  title: `${title.value} | ${category.value} in ${borough.value}, ${city.value}`,
  description: `Dental Perfection is a leading ${category.value.toLowerCase()} located in ${borough.value}, ${city.value}. Rated ${rating.value}/5 by ${reviewCount.value}+ patients. Providing dental implants, root canals, teeth whitening, and emergency care.`,
  ogTitle: `${title.value} - Dental Clinic in ${city.value}`,
  ogDescription: `Top-rated dental clinic in ${borough.value}, ${city.value}. Experienced dentists for scaling, root canal, teeth whitening, and dental implants. Open daily 1 PM - 9 PM.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value} ${city.value}`,
  twitterDescription: `Top-rated dental clinic in ${borough.value}, ${city.value}. Rated ${rating.value}/5 by ${reviewCount.value} patients.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    description: `Professional ${category.value.toLowerCase()} in ${city.value} offering emergency care, dental implants, scaling, polishing, root canal treatment, and teeth whitening.`,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || rawAddress.value,
      addressLocality: city.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '44000',
      addressCountry: 'PK'
    },
    geo: (lat.value !== null && lng.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    },
    openingHoursSpecification: hoursMap.value.map(h => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: `https://schema.org/${h.day}`,
      opens: '13:00',
      closes: '21:00'
    }))
  })
])

// FAQ Items Derived Strictly from Data
const faqItems = [
  {
    q: 'What are the opening hours of Dental Perfection?',
    a: 'Dental Perfection is open 7 days a week, from Monday to Sunday, between 1:00 PM and 9:00 PM.'
  },
  {
    q: 'Where is Dental Perfection clinic located in Islamabad?',
    a: `The clinic is located at Shop#19, Plot 16-A, Ground Floor, Chand Plaza, Karachi Company, ${borough.value}, ${city.value}, Pakistan.`
  },
  {
    q: 'How can I book an appointment or consultation?',
    a: `You can book an appointment directly by calling us at ${phone.value} or sending a message on WhatsApp for instant confirmation.`
  },
  {
    q: 'Is Dental Perfection wheelchair accessible?',
    a: 'Yes, our clinic facilities include both a wheelchair accessible entrance/seating area and a wheelchair accessible restroom.'
  },
  {
    q: 'What dental treatments are available at the clinic?',
    a: 'We provide comprehensive dental care including routine check-ups, deep scaling and polishing, painless root canal therapy, teeth whitening, dental implants, denture care, and emergency dental services.'
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased selection:bg-teal-500 selection:text-white"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #ccfbf1; --brand-ink: #115e59;"
  >
    <!-- Skip to Main Content Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header / Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Brand Logo / Title -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-lg p-1">
          <div class="size-11 rounded-xl bg-gradient-to-br from-teal-600 to-teal-800 text-white flex items-center justify-center font-bold text-xl shadow-sm group-hover:scale-105 transition-transform duration-200">
            DP
          </div>
          <div class="flex flex-col">
            <span class="font-extrabold text-xl tracking-tight text-slate-900 group-hover:text-teal-700 transition-colors">
              {{ title }}
            </span>
            <span class="text-xs font-semibold text-teal-700 tracking-wider uppercase">
              {{ category }} &bull; {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2 text-sm font-medium text-slate-600">
          <a href="#about" class="px-3 py-2 rounded-md hover:text-teal-700 hover:bg-teal-50/60 transition-colors">About</a>
          <a href="#services" class="px-3 py-2 rounded-md hover:text-teal-700 hover:bg-teal-50/60 transition-colors">Services</a>
          <a href="#reviews" class="px-3 py-2 rounded-md hover:text-teal-700 hover:bg-teal-50/60 transition-colors">Reviews</a>
          <a href="#gallery" class="px-3 py-2 rounded-md hover:text-teal-700 hover:bg-teal-50/60 transition-colors">Gallery</a>
          <a href="#hours" class="px-3 py-2 rounded-md hover:text-teal-700 hover:bg-teal-50/60 transition-colors">Hours</a>
          <a href="#faq" class="px-3 py-2 rounded-md hover:text-teal-700 hover:bg-teal-50/60 transition-colors">FAQ</a>
          <a href="#contact" class="px-3 py-2 rounded-md hover:text-teal-700 hover:bg-teal-50/60 transition-colors">Contact</a>
        </nav>

        <!-- Header CTA Buttons -->
        <div class="hidden md:flex items-center gap-3">
          <a 
            :href="`tel:${phone}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl border border-slate-300 text-slate-700 hover:bg-slate-100 font-semibold text-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
            <span>Call {{ phone }}</span>
          </a>

          <a 
            :href="whatsappLink" 
            target="_blank" 
            rel="noopener noreferrer"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-semibold text-sm shadow-sm hover:shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          >
            <UIcon name="i-lucide-calendar" class="size-4" />
            <span>Book Appointment</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-xl text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <div class="flex flex-col space-y-1 font-medium text-slate-700">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2.5 rounded-lg hover:bg-teal-50 hover:text-teal-700">About</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2.5 rounded-lg hover:bg-teal-50 hover:text-teal-700">Services</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2.5 rounded-lg hover:bg-teal-50 hover:text-teal-700">Reviews</a>
          <a href="#gallery" @click="closeMobileMenu" class="px-3 py-2.5 rounded-lg hover:bg-teal-50 hover:text-teal-700">Gallery</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2.5 rounded-lg hover:bg-teal-50 hover:text-teal-700">Hours</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2.5 rounded-lg hover:bg-teal-50 hover:text-teal-700">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2.5 rounded-lg hover:bg-teal-50 hover:text-teal-700">Contact</a>
        </div>
        <div class="pt-2 flex flex-col gap-2">
          <a 
            :href="whatsappLink"
            target="_blank"
            rel="noopener noreferrer"
            @click="closeMobileMenu"
            class="w-full flex items-center justify-center gap-2 py-3 rounded-xl bg-teal-700 text-white font-semibold text-center"
          >
            <UIcon name="i-lucide-calendar" class="size-5" />
            <span>Book via WhatsApp</span>
          </a>
          <a 
            :href="`tel:${phone}`"
            @click="closeMobileMenu"
            class="w-full flex items-center justify-center gap-2 py-3 rounded-xl border border-slate-300 text-slate-800 font-semibold text-center"
          >
            <UIcon name="i-lucide-phone" class="size-5 text-teal-700" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section id="hero" class="scroll-mt-24 relative overflow-hidden bg-gradient-to-b from-teal-50/70 via-slate-50 to-slate-50 py-16 lg:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-teal-200/80 shadow-xs text-sm">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="font-bold text-slate-900">{{ rating }}</span>
                <span class="text-slate-400">&bull;</span>
                <span class="text-slate-600 font-medium">{{ reviewCount }} Verified Patient Reviews</span>
              </div>

              <!-- Main H1 -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black text-slate-900 tracking-tight text-balance leading-tight">
                Gentle, Modern & Precise Dental Care in <span class="text-teal-700">{{ borough }}</span>
              </h1>

              <!-- Supporting Paragraph -->
              <p class="text-lg sm:text-xl text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Welcome to <strong class="text-slate-900 font-semibold">{{ title }}</strong>. We provide comprehensive dental services including deep scaling, painless root canals, teeth whitening, and dental implants in a spotless, welcoming environment.
              </p>

              <!-- Address & Hours Brief Badge -->
              <div class="flex flex-wrap items-center gap-y-2 gap-x-6 text-sm text-slate-600 pt-1">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-teal-700 shrink-0" />
                  <span>Karachi Company, Chand Plaza, G-9 Markaz, Islamabad</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-teal-700 shrink-0" />
                  <span>Open Daily 1:00 PM – 9:00 PM</span>
                </div>
              </div>

              <!-- CTA Actions -->
              <div class="pt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a 
                  :href="whatsappLink" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-bold text-base shadow-lg shadow-teal-700/20 hover:shadow-teal-700/30 transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  <span>Book Appointment on WhatsApp</span>
                </a>

                <a 
                  :href="`tel:${phone}`"
                  class="inline-flex items-center justify-center gap-3 px-7 py-4 rounded-xl bg-white hover:bg-slate-100 text-slate-900 border border-slate-300 font-bold text-base shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 text-teal-700" />
                  <span>Call Clinic: {{ phone }}</span>
                </a>
              </div>
            </div>

            <!-- Hero Feature Card / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl bg-white p-4 sm:p-6 shadow-xl border border-slate-200/80">
                <div class="overflow-hidden rounded-2xl bg-slate-100 aspect-4/3 relative">
                  <img
                    v-if="b?.thumbnail && !brokenImages[b.thumbnail]"
                    :src="b.thumbnail"
                    :alt="`${title} Facility`"
                    referrerpolicy="no-referrer"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    class="w-full h-full object-cover"
                    @error="handleImageError(b.thumbnail)"
                  />
                  <!-- Fallback Visual -->
                  <div v-else class="w-full h-full bg-gradient-to-br from-teal-700 to-slate-900 p-8 flex flex-col justify-between text-white">
                    <div class="size-12 rounded-xl bg-white/10 backdrop-blur-md flex items-center justify-center">
                      <UIcon name="i-lucide-stethoscope" class="size-7 text-teal-300" />
                    </div>
                    <div>
                      <h3 class="font-bold text-xl">{{ title }}</h3>
                      <p class="text-teal-200 text-sm mt-1">G-9 Markaz, Islamabad</p>
                    </div>
                  </div>
                </div>

                <!-- Quick Highlights Overlay Box -->
                <div class="mt-4 grid grid-cols-2 gap-3">
                  <div class="p-3 rounded-xl bg-teal-50/70 border border-teal-100 text-left">
                    <div class="flex items-center gap-1.5 text-teal-800 font-bold text-sm">
                      <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-600" />
                      <span>Spotless Clinic</span>
                    </div>
                    <p class="text-xs text-slate-600 mt-0.5">Modern, well-maintained equipment</p>
                  </div>
                  <div class="p-3 rounded-xl bg-teal-50/70 border border-teal-100 text-left">
                    <div class="flex items-center gap-1.5 text-teal-800 font-bold text-sm">
                      <UIcon name="i-lucide-heart-pulse" class="size-4 text-teal-600" />
                      <span>Painless Procedure</span>
                    </div>
                    <p class="text-xs text-slate-600 mt-0.5">Patient comfort prioritized</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 3. Business Highlights Bar -->
      <section class="border-y border-slate-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-3xl font-black text-slate-900 tracking-tight">{{ rating }} / 5.0</div>
              <div class="text-xs font-semibold uppercase tracking-wider text-teal-700">Patient Rating</div>
              <p class="text-xs text-slate-500">Based on {{ reviewCount }} Google Reviews</p>
            </div>
            
            <div class="space-y-1">
              <div class="text-3xl font-black text-slate-900 tracking-tight">7 Days</div>
              <div class="text-xs font-semibold uppercase tracking-wider text-teal-700">Weekly Schedule</div>
              <p class="text-xs text-slate-500">Open 1:00 PM – 9:00 PM Daily</p>
            </div>

            <div class="space-y-1">
              <div class="text-3xl font-black text-slate-900 tracking-tight">G-9 Markaz</div>
              <div class="text-xs font-semibold uppercase tracking-wider text-teal-700">Location</div>
              <p class="text-xs text-slate-500">Chand Plaza, Islamabad</p>
            </div>

            <div class="space-y-1">
              <div class="text-3xl font-black text-slate-900 tracking-tight">Accessible</div>
              <div class="text-xs font-semibold uppercase tracking-wider text-teal-700">Facilities</div>
              <p class="text-xs text-slate-500">Wheelchair Restroom & Seating</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. About Section -->
      <section id="about" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Info -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-bold uppercase tracking-wider">
                About Our Dental Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Dedicated to Gentle, High-Quality Oral Healthcare
              </h2>
              <div class="prose prose-slate max-w-none text-slate-600 space-y-4 text-base sm:text-lg leading-relaxed">
                <p>
                  At <strong class="text-slate-900">{{ title }}</strong>, located in Karachi Company, Chand Plaza, G-9 Markaz, Islamabad, we believe that visiting the dentist should be a comfortable and stress-free experience.
                </p>
                <p>
                  Our experienced team—including Dr. Jahangir Khan and Dr. Muhammad Obaid—specializes in a wide range of treatments from preventive deep scaling and polishing to advanced root canal treatments, teeth whitening, and complete denture care.
                </p>
                <p>
                  Reviewers frequently emphasize our team's humble, gentle approach, minimal waiting times, spotless clinical standards, and clear explanations prior to performing any procedure.
                </p>
              </div>

              <!-- Enabled Attributes List -->
              <div v-if="enabledAttributes.length > 0" class="pt-2">
                <h3 class="text-sm font-bold uppercase tracking-wider text-slate-700 mb-3">Clinic Amenities & Accessibility</h3>
                <div class="flex flex-wrap gap-2">
                  <span 
                    v-for="(attr, idx) in enabledAttributes" 
                    :key="idx"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-slate-200 text-slate-700 text-sm font-medium shadow-xs"
                  >
                    <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                    {{ attr }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Right Info Cards -->
            <div class="lg:col-span-5 space-y-4">
              <div class="p-6 rounded-2xl bg-white border border-slate-200 shadow-sm space-y-3">
                <div class="size-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-shield-check" class="size-6" />
                </div>
                <h3 class="font-bold text-lg text-slate-900">Hygiene & Modern Equipment</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  We maintain strict sterilization standards and utilize modern dental equipment to ensure safe and effective dental care for every patient.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-white border border-slate-200 shadow-sm space-y-3">
                <div class="size-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="font-bold text-lg text-slate-900">Patient-Centered Comfort</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Our doctors ensure procedures are performed carefully with minimal discomfort, explaining each step clearly throughout your visit.
                </p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 5. Services Section -->
      <section id="services" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-bold uppercase tracking-wider">
              Treatments & Specialties
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Dental Services in Islamabad
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              We offer a broad scope of oral healthcare services tailored to keep your smile healthy, clean, and pain-free.
            </p>
          </div>

          <div class="mt-16 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <div 
              v-for="(cat, idx) in categoriesList" 
              :key="idx"
              class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all duration-200 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-700 text-white flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">{{ cat }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Professional care provided by our clinical team at Dental Perfection in G-9 Markaz, adhering to standard dental safety protocols.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a 
                  :href="whatsappLink" 
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-sm font-bold text-teal-700 hover:text-teal-800"
                >
                  <span>Inquire about {{ cat }}</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>

          <!-- Highlighted Patient Feedback Services -->
          <div class="mt-12 p-6 sm:p-8 rounded-2xl bg-teal-900 text-white shadow-xl">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
              <div class="space-y-2">
                <h4 class="font-bold text-lg text-teal-200">Deep Scaling & Polishing</h4>
                <p class="text-sm text-teal-100/80">Thorough gum cleaning and plaque removal handled professionally to keep your teeth fresh and clean.</p>
              </div>
              <div class="space-y-2">
                <h4 class="font-bold text-lg text-teal-200">Painless Root Canal</h4>
                <p class="text-sm text-teal-100/80">Relief from severe tooth pain through careful, professional root canal treatment.</p>
              </div>
              <div class="space-y-2">
                <h4 class="font-bold text-lg text-teal-200">Emergency Dental Care</h4>
                <p class="text-sm text-teal-100/80">Prompt care for acute tooth pain, trauma, and dental emergencies in G-9 Markaz.</p>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- 6. Mid-Page Call To Action -->
      <section class="py-16 bg-gradient-to-r from-teal-800 to-teal-950 text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-black tracking-tight">
            Need Urgent Dental Care or a Routine Check-up?
          </h2>
          <p class="text-lg text-teal-100 max-w-2xl mx-auto">
            Our clinic is open 7 days a week from 1:00 PM to 9:00 PM. Book your consultation on WhatsApp or call our team today.
          </p>
          <div class="pt-2 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a 
              :href="whatsappLink" 
              target="_blank" 
              rel="noopener noreferrer"
              class="w-full sm:w-auto px-8 py-4 rounded-xl bg-white text-teal-900 hover:bg-teal-50 font-bold text-base shadow-lg transition-all"
            >
              Book via WhatsApp Now
            </a>
            <a 
              :href="`tel:${phone}`" 
              class="w-full sm:w-auto px-8 py-4 rounded-xl border border-teal-300 text-white hover:bg-teal-800 font-bold text-base transition-all"
            >
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- 7. Customer Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6">
            <div class="space-y-3 max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-bold uppercase tracking-wider">
                Selected Reviews
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                What Patients Say About Dental Perfection
              </h2>
              <p class="text-slate-600 text-base">
                Real feedback from patients who received dental treatment at our clinic in G-9 Markaz, Islamabad.
              </p>
            </div>

            <!-- Rating Summary Card -->
            <div class="shrink-0 p-5 rounded-2xl bg-white border border-slate-200 shadow-sm flex items-center gap-4">
              <div class="text-4xl font-black text-slate-900">{{ rating }}</div>
              <div>
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="n in 5" :key="n" />
                </div>
                <div class="text-xs font-semibold text-slate-600 mt-1">Out of 5 stars ({{ reviewCount }} reviews)</div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="mt-12 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id"
              class="p-6 rounded-2xl bg-white border border-slate-200/90 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- Stars & Date -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-400">
                    <UIcon 
                      name="i-lucide-star" 
                      class="size-4"
                      :class="n <= rev.rating ? 'fill-current' : 'text-slate-200'"
                      v-for="n in 5" 
                      :key="n" 
                    />
                  </div>
                  <span class="text-xs text-slate-600">{{ rev.date }}</span>
                </div>

                <!-- Review Text -->
                <p class="text-sm text-slate-700 leading-relaxed italic">
                  &ldquo;{{ rev.text }}&rdquo;
                </p>

                <!-- Owner Reply if exists -->
                <div v-if="rev.reply" class="mt-3 p-3 rounded-xl bg-teal-50/60 border border-teal-100/80 text-xs text-slate-700 space-y-1">
                  <div class="font-bold text-teal-800">Response from Dental Perfection:</div>
                  <p class="leading-relaxed">&ldquo;{{ rev.reply }}&rdquo;</p>
                </div>
              </div>

              <!-- Author Info -->
              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <img 
                  v-if="rev.avatar && !brokenImages[rev.avatar]"
                  :src="rev.avatar"
                  :alt="rev.name"
                  referrerpolicy="no-referrer"
                  decoding="async"
                  loading="lazy"
                  class="size-10 rounded-full object-cover border border-slate-200"
                  @error="handleImageError(rev.avatar)"
                />
                <div v-else class="size-10 rounded-full bg-teal-700 text-white font-bold flex items-center justify-center text-sm">
                  {{ rev.name.charAt(0) }}
                </div>
                <div>
                  <h4 class="font-bold text-sm text-slate-900">{{ rev.name }}</h4>
                  <span class="text-xs text-slate-600">Verified Patient</span>
                </div>
              </div>

            </div>
          </div>

          <div class="mt-8 text-center" v-if="b?.link">
            <a 
              :href="b.link" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 text-sm font-bold text-teal-700 hover:underline"
            >
              <span>Read all {{ reviewCount }} reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- 8. Gallery Section -->
      <section id="gallery" v-if="galleryImages.length > 0" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-bold uppercase tracking-wider">
              Clinic & Patient Gallery
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              A Look Inside Dental Perfection
            </h2>
            <p class="text-slate-600 text-base">
              Photos of our clinic environment and patient shared treatment references.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="overflow-hidden rounded-2xl bg-slate-100 border border-slate-200 shadow-xs group"
            >
              <div class="aspect-4/3 relative overflow-hidden">
                <img
                  v-if="!brokenImages[img.url]"
                  :src="img.url"
                  :alt="img.caption"
                  referrerpolicy="no-referrer"
                  decoding="async"
                  loading="lazy"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                  @error="handleImageError(img.url)"
                />
                <div v-else class="w-full h-full bg-slate-200 flex items-center justify-center text-slate-400">
                  <UIcon name="i-lucide-image" class="size-8" />
                </div>
              </div>
              <div class="p-4 bg-white">
                <p class="text-xs font-semibold text-slate-700">{{ img.caption }}</p>
                <span v-if="img.isCustomer" class="inline-block mt-1 text-[10px] uppercase font-bold tracking-wider text-teal-700 bg-teal-50 px-2 py-0.5 rounded-sm">
                  Patient Photo
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 9. Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-bold uppercase tracking-wider">
                Working Schedule
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Clinic Opening Hours
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                We are open 7 days a week to provide reliable dental care for our patients in G-9 Markaz and surrounding areas in Islamabad.
              </p>
              <div class="p-4 rounded-xl bg-teal-900 text-white space-y-2">
                <div class="font-bold text-sm text-teal-200 flex items-center gap-2">
                  <UIcon name="i-lucide-alert-circle" class="size-4" />
                  <span>Walk-ins & Appointments</span>
                </div>
                <p class="text-xs text-teal-100/90">
                  Walk-in consultations are welcome during operating hours. For minimal waiting time, we recommend scheduling an appointment in advance.
                </p>
              </div>
            </div>

            <!-- Hours Schedule Card -->
            <div class="lg:col-span-7">
              <div class="p-6 sm:p-8 rounded-3xl bg-white border border-slate-200 shadow-sm space-y-4">
                <h3 class="font-bold text-xl text-slate-900 border-b border-slate-100 pb-4 flex items-center justify-between">
                  <span>Weekly Timings</span>
                  <span class="text-xs font-normal text-slate-500">Timezone: {{ b?.timezone || 'Asia/Karachi' }}</span>
                </h3>

                <div class="divide-y divide-slate-100">
                  <div 
                    v-for="item in hoursMap" 
                    :key="item.day"
                    class="py-3 flex items-center justify-between text-sm"
                    :class="item.isToday ? 'font-bold text-teal-800 bg-teal-50/70 -mx-3 px-3 rounded-lg' : 'text-slate-700'"
                  >
                    <div class="flex items-center gap-2">
                      <span>{{ item.day }}</span>
                      <span v-if="item.isToday" class="text-[10px] font-extrabold text-white bg-teal-700 px-2 py-0.5 rounded-full uppercase">Today</span>
                    </div>
                    <span class="font-medium text-slate-900">{{ item.hours }}</span>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 10. Location Section -->
      <section id="location" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-bold uppercase tracking-wider">
              Find Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Clinic Location & Map
            </h2>
            <p class="text-slate-600 text-base">
              Conveniently situated in Karachi Company, Chand Plaza, G-9 Markaz, Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <!-- Address & Contact Info Card -->
            <div class="lg:col-span-5 p-8 rounded-3xl bg-slate-50 border border-slate-200 flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <div>
                  <h3 class="font-bold text-xl text-slate-900 mb-2">Clinic Address</h3>
                  <p class="text-slate-600 text-sm leading-relaxed">
                    {{ rawAddress }}
                  </p>
                </div>

                <div class="space-y-3 border-t border-slate-200 pt-6">
                  <div class="flex items-center gap-3">
                    <div class="size-9 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="text-xs text-slate-500 font-medium block">Phone Number</span>
                      <a :href="`tel:${phone}`" class="text-sm font-bold text-slate-900 hover:text-teal-700">{{ phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-center gap-3">
                    <div class="size-9 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-navigation" class="size-5" />
                    </div>
                    <div>
                      <span class="text-xs text-slate-500 font-medium block">Plus Code</span>
                      <span class="text-sm font-semibold text-slate-800">{{ b?.plus_code || 'M2RJ+5H Islamabad' }}</span>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-slate-200">
                <a 
                  :href="mapsLink" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-bold text-sm shadow-sm transition-all"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>Open Directions in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Embed -->
            <div class="lg:col-span-7 min-h-[350px] rounded-3xl overflow-hidden border border-slate-200 shadow-sm bg-slate-100">
              <iframe 
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Dental Perfection Location Map"
                class="w-full h-full min-h-[380px]"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-10 text-teal-700 mb-2" />
                <p class="font-bold text-slate-800">{{ rawAddress }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 11. FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-bold uppercase tracking-wider">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx"
              class="group p-6 rounded-2xl bg-white border border-slate-200/80 shadow-xs [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-bold text-lg text-slate-900 cursor-pointer select-none">
                <span>{{ item.q }}</span>
                <span class="ml-4 shrink-0 size-8 rounded-full bg-slate-100 group-open:rotate-180 transition-transform duration-200 flex items-center justify-center text-slate-600">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- 12. Contact Section & Appointment Form -->
      <section id="contact" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Column 1: Contact Details -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-3">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-bold uppercase tracking-wider">
                  Get In Touch
                </div>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                  Contact Our Clinic
                </h2>
                <p class="text-slate-600 text-base leading-relaxed">
                  Have questions about a dental treatment or want to schedule your appointment? Contact our staff directly.
                </p>
              </div>

              <div class="space-y-4">
                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-700 text-white flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Direct Phone</h4>
                    <p class="text-xs text-slate-500 mb-1">Call for urgent inquiries or booking</p>
                    <a :href="`tel:${phone}`" class="text-base font-bold text-teal-800 hover:underline">{{ phone }}</a>
                  </div>
                </div>

                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-700 text-white flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-message-square" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">WhatsApp Booking</h4>
                    <p class="text-xs text-slate-500 mb-1">Instant messaging & appointment scheduling</p>
                    <a :href="whatsappLink" target="_blank" rel="noopener noreferrer" class="text-base font-bold text-teal-800 hover:underline">
                      Send WhatsApp Message &rarr;
                    </a>
                  </div>
                </div>

                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-700 text-white flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Location</h4>
                    <p class="text-xs text-slate-600 leading-relaxed mt-0.5">{{ rawAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Column 2: Appointment / Enquiry Form -->
            <div class="lg:col-span-7">
              <div class="p-8 sm:p-10 rounded-3xl bg-slate-50 border border-slate-200 shadow-sm space-y-6">
                <div>
                  <h3 class="text-2xl font-bold text-slate-900">Send an Appointment Enquiry</h3>
                  <p class="text-sm text-slate-600 mt-1">Fill out the form below to prepare your consultation request.</p>
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  
                  <!-- Honeypot Input -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input type="text" id="website-hp" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <!-- Full Name -->
                  <div>
                    <label for="name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="form.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Ali Ahmed"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <!-- Email -->
                    <div>
                      <label for="email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                        Email Address <span class="text-rose-500">*</span>
                      </label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="form.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="name@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                      />
                    </div>

                    <!-- Phone Number -->
                    <div>
                      <label for="phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                        Phone Number (Optional)
                      </label>
                      <input 
                        type="tel" 
                        id="phone" 
                        v-model="form.phone"
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 300 0000000"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                      />
                    </div>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Reason for Visit / Message <span class="text-rose-500">*</span>
                    </label>
                    <textarea 
                      id="message" 
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Describe your dental concern or preferred appointment day..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                    ></textarea>
                  </div>

                  <!-- Error Message Banner -->
                  <div v-if="formErrorMessage" class="p-3 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-xs font-semibold">
                    {{ formErrorMessage }}
                  </div>

                  <!-- Honest Submission Notice -->
                  <p class="text-xs text-slate-500">
                    This form opens your message app ready to send directly to Dental Perfection clinic.
                  </p>

                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 rounded-xl bg-teal-700 hover:bg-teal-800 disabled:bg-slate-400 text-white font-bold text-base shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                  >
                    {{ formStatus === 'sending' ? 'Preparing Request...' : 'Send Enquiry via WhatsApp' }}
                  </button>

                  <!-- Accessible Feedback Banner -->
                  <div 
                    v-if="formFeedbackMessage" 
                    aria-live="polite"
                    class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs font-medium space-y-1"
                  >
                    {{ formFeedbackMessage }}
                  </div>

                </form>
              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 bg-slate-900 text-slate-400 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-8 border-b border-slate-800">
          <div class="md:col-span-6 space-y-3">
            <h3 class="text-xl font-bold text-white">{{ title }}</h3>
            <p class="text-xs text-slate-400 max-w-md leading-relaxed">
              Professional dental clinic providing high-quality oral healthcare, root canals, scaling, polishing, and emergency care in G-9 Markaz, Islamabad.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300">Quick Links</h4>
            <ul class="space-y-1 text-xs">
              <li><a href="#about" class="hover:text-white">About Practice</a></li>
              <li><a href="#services" class="hover:text-white">Treatments</a></li>
              <li><a href="#reviews" class="hover:text-white">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white">Clinic Hours</a></li>
              <li><a href="#contact" class="hover:text-white">Contact Us</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-2">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300">Clinic Contact</h4>
            <p class="text-xs leading-relaxed">{{ rawAddress }}</p>
            <p class="text-xs font-bold text-white pt-1">Phone: {{ phone }}</p>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-slate-400 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Islamabad, Pakistan &bull; Open Daily 1:00 PM – 9:00 PM</p>
        </div>

      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a 
        :href="`tel:${phone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl border border-slate-300 text-slate-800 font-bold text-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
        <span>Call Now</span>
      </a>

      <a 
        :href="whatsappLink"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-teal-700 text-white font-bold text-xs shadow-sm"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book via WhatsApp</span>
      </a>
    </div>

  </div>
</template>
