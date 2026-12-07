<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Defensive helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Ali Dental Care Clinic')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 317 2850150')
const bizAddress = computed(() => cleanString(b.value?.address) || '31-B Allah Wala Town Sector 31 B Korangi, Karachi, Pakistan')
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizRating = computed(() => safeNumber(b.value?.review_rating) || 5)
const bizReviewCount = computed(() => safeNumber(b.value?.review_count) || 1)
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail))

const categoriesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  return cats.length > 0 ? cats : [bizCategory.value]
})

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object' && !Array.isArray(oh)) {
    return oh as Record<string, string[]>
  }
  return {
    Monday: ['6–10:30 PM'],
    Tuesday: ['6–10:30 PM'],
    Wednesday: ['6–10:30 PM'],
    Thursday: ['6–10:30 PM'],
    Friday: ['6–10:30 PM'],
    Saturday: ['6–10:30 PM'],
    Sunday: ['6–10:30 PM']
  }
})

const allReviews = computed(() => {
  const u1 = safeArray(b.value?.user_reviews)
  const u2 = safeArray(b.value?.user_reviews_extended)
  const map = new Map()
  for (const r of [...u1, ...u2]) {
    if (r && typeof r === 'object') {
      const rev = r as Record<string, any>
      const id = rev.review_id || rev.Name || Math.random()
      if (!map.has(id)) map.set(id, rev)
    }
  }
  return Array.from(map.values())
})

const latitude = computed(() => safeNumber(b.value?.latitude) || 24.825630699999998)
const longitude = computed(() => safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude) || 67.1072129)

const mapQuery = computed(() => {
  const addr = bizAddress.value
  if (addr) return encodeURIComponent(addr)
  return `${latitude.value},${longitude.value}`
})

const mapEmbedUrl = computed(() => {
  return `https://www.google.com/maps/embed/v1/place?key=&q=${mapQuery.value}`
})

const mapDirectionsUrl = computed(() => {
  const addr = bizAddress.value
  if (addr) return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
  return `https://www.google.com/maps/search/?api=1&query=${latitude.value},${longitude.value}`
})

// SEO
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  description: `Professional dental care services at ${bizTitle.value} in ${bizCity.value}. Gentle treatments, expert care, and trusted local service. Book your visit today.`,
  ogTitle: `${bizTitle.value} | ${bizCategory.value}`,
  ogDescription: `Professional dental care services at ${bizTitle.value} in ${bizCity.value}. Book your visit today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value} | ${bizCategory.value}`,
  twitterDescription: `Professional dental care services at ${bizTitle.value} in ${bizCity.value}.`
})

// Mandatory OG Images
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

useSchemaOrg([
  defineWebPage({
    name: bizTitle.value
  }),
  defineWebSite({
    name: bizTitle.value
  }),
  defineLocalBusiness({
    name: bizTitle.value,
    image: bizThumbnail.value || undefined,
    telephone: bizPhone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || bizAddress.value,
      addressLocality: bizCity.value,
      addressRegion: cleanString(b.value?.complete_address?.state) || undefined,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    },
    priceRange: cleanString(b.value?.price_range) || undefined
  })
])

// Mobile menu state
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Today day checking client-side
const todayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

const handleContactSubmit = () => {
  if (formWebsite.value) {
    // honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = cleanString(formName.value)
  const email = cleanString(formEmail.value)
  const message = cleanString(formMessage.value)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill out all required fields.'
    return
  }

  // Basic email check
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const recipient = cleanString(b.value?.emails?.[0]) || 'contact@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open email client automatically.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div v-if="bizThumbnail" class="size-10 rounded-xl overflow-hidden bg-zinc-100 shrink-0 border border-zinc-200">
            <img :src="bizThumbnail" alt="" class="size-full object-cover" referrerpolicy="no-referrer" @error="(e: Event) => ((e.target as HTMLElement).style.display = 'none')" />
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-lg tracking-tight text-zinc-900 group-hover:text-(--brand) transition-colors line-clamp-1">
              {{ bizTitle }}
            </span>
            <span class="text-xs text-zinc-500 font-medium">
              {{ bizCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-900 bg-zinc-100 hover:bg-zinc-200 px-4 py-2.5 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center font-semibold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl shadow-xs transition-colors">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="closeMobileMenu">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="closeMobileMenu">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="closeMobileMenu">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="closeMobileMenu">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="closeMobileMenu">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="closeMobileMenu">FAQ</a>
        <div class="pt-2 flex flex-col gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 font-semibold text-zinc-900 bg-zinc-100 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center font-semibold text-white bg-(--brand) py-3 rounded-xl shadow-xs" @click="closeMobileMenu">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32 bg-linear-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Verified Local Care</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-zinc-900 text-balance">
                {{ bizTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 font-normal leading-relaxed text-pretty">
                Professional and gentle dental care in {{ bizCity }}. Dedicated to ensuring your comfort and providing exceptional oral health services.
              </p>

              <!-- Rating / Meta badges -->
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <div v-if="bizRating" class="flex items-center gap-1.5 bg-white px-3.5 py-2 rounded-xl border border-zinc-200 shadow-xs">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="font-bold text-zinc-900 text-sm ml-1">{{ bizRating.toFixed(1) }}</span>
                  <span class="text-zinc-400 text-sm">({{ bizReviewCount }} review{{ bizReviewCount === 1 ? '' : 's' }})</span>
                </div>
                <div v-if="bizAddress" class="flex items-center gap-2 text-zinc-600 text-sm bg-white px-3.5 py-2 rounded-xl border border-zinc-200 shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span class="line-clamp-1">{{ bizAddress }}</span>
                </div>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a href="#contact" class="inline-flex items-center justify-center font-semibold text-base text-white bg-(--brand) hover:bg-(--brand-dark) px-8 py-3.5 rounded-xl shadow-md transition-all">
                  Book an Appointment
                </a>
                <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center gap-2 font-semibold text-base text-zinc-800 bg-white hover:bg-zinc-50 border border-zinc-300 px-8 py-3.5 rounded-xl shadow-xs transition-all">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call Us Now</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-zinc-100 border border-zinc-200">
                  <img
                    v-if="bizThumbnail"
                    :src="bizThumbnail"
                    alt="{{ bizTitle }}"
                    class="size-full object-cover"
                    fetchpriority="high"
                    loading="eager"
                    referrerpolicy="no-referrer"
                    @error="(e: Event) => ((e.target as HTMLElement).style.display = 'none')"
                  />
                  <div v-else class="size-full flex flex-col items-center justify-center p-8 bg-zinc-50 text-zinc-400">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand) opacity-70 mb-3" />
                    <span class="font-medium text-sm text-zinc-600">{{ bizCategory }}</span>
                  </div>
                </div>
                <!-- Floating badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-lg border border-zinc-100 hidden sm:flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-heart-pulse" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Gentle & Considerate</p>
                    <p class="text-sm font-bold text-zinc-900">Patient-Centric Care</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="border-y border-zinc-100 bg-zinc-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 bg-white rounded-xl border border-zinc-200/60 shadow-xs">
              <div class="text-zinc-400 mb-1 flex justify-center">
                <UIcon name="i-lucide-star" class="size-5 text-amber-500 fill-amber-500" />
              </div>
              <p class="text-2xl font-bold text-zinc-900">{{ bizRating.toFixed(1) }} / 5.0</p>
              <p class="text-xs text-zinc-500 mt-1 font-medium">Verified Patient Rating</p>
            </div>
            <div class="p-4 bg-white rounded-xl border border-zinc-200/60 shadow-xs">
              <div class="text-zinc-400 mb-1 flex justify-center">
                <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
              </div>
              <p class="text-2xl font-bold text-zinc-900">Evening Hours</p>
              <p class="text-xs text-zinc-500 mt-1 font-medium">Open 6:00 PM – 10:30 PM</p>
            </div>
            <div class="p-4 bg-white rounded-xl border border-zinc-200/60 shadow-xs">
              <div class="text-zinc-400 mb-1 flex justify-center">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
              </div>
              <p class="text-2xl font-bold text-zinc-900">{{ bizCity }}</p>
              <p class="text-xs text-zinc-500 mt-1 font-medium">Convenient Location</p>
            </div>
            <div class="p-4 bg-white rounded-xl border border-zinc-200/60 shadow-xs">
              <div class="text-zinc-400 mb-1 flex justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-5 text-(--brand)" />
              </div>
              <p class="text-2xl font-bold text-zinc-900">Expert Care</p>
              <p class="text-xs text-zinc-500 mt-1 font-medium">Professional & Gentle</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to your dental health and radiant smile.
              </h2>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                Located in {{ bizCity }}, {{ bizTitle }} provides dependable dental treatments tailored to your oral care requirements. Patients consistently praise our gentle approach, professionalism, and high standard of service.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Professional Dental Services</h3>
                    <p class="text-sm text-zinc-500">Experienced dental care focused on your comfort and long-term health.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Gentle & Considerate Treatment</h3>
                    <p class="text-sm text-zinc-500">Patient-first philosophy designed to put you at ease during every visit.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Accessible Evening Hours</h3>
                    <p class="text-sm text-zinc-500">Convenient daily scheduling from 6:00 PM to 10:30 PM to fit your busy routine.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200">
              <h3 class="text-xl font-bold text-zinc-900 mb-6">Clinic Overview</h3>
              <div class="space-y-4 text-sm">
                <div class="flex justify-between py-3 border-b border-zinc-200">
                  <span class="text-zinc-500 font-medium">Primary Specialty</span>
                  <span class="font-semibold text-zinc-900">{{ bizCategory }}</span>
                </div>
                <div class="flex justify-between py-3 border-b border-zinc-200">
                  <span class="text-zinc-500 font-medium">City & Location</span>
                  <span class="font-semibold text-zinc-900 text-right">{{ bizAddress }}</span>
                </div>
                <div class="flex justify-between py-3 border-b border-zinc-200">
                  <span class="text-zinc-500 font-medium">Contact Phone</span>
                  <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="font-semibold text-(--brand) hover:underline">{{ bizPhone }}</a>
                  <span v-else class="text-zinc-400">Not specified</span>
                </div>
                <div class="flex justify-between py-3">
                  <span class="text-zinc-500 font-medium">Patient Satisfaction</span>
                  <span class="font-semibold text-zinc-900">5.0 / 5.0 (Verified Review)</span>
                </div>
              </div>
              <div class="mt-8">
                <a href="#contact" class="block w-full text-center font-semibold text-white bg-zinc-900 hover:bg-zinc-800 py-3 rounded-xl transition-colors">
                  Schedule Your Consultation
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-zinc-50/50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Dental Care Services</h2>
            <p class="text-zinc-600">Professional dental treatments provided with care and attention to detail.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Dentistry</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Comprehensive dental check-ups, routine oral exams, preventative cleanings, and maintenance to keep your teeth healthy.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Restorative Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Professional restorative treatments focused on restoring oral function, comfort, and natural aesthetics.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Gentle Patient Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Considerate and gentle care designed to ensure patients feel comfortable, respected, and fully supported.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Why Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Experienced, gentle, and trusted dental care.
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Patients consistently recommend our practice for its professionalism, gentle demeanor, and commitment to high-quality dental treatment.
              </p>
              <div class="space-y-4">
                <div class="flex items-center gap-3">
                  <div class="size-5 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-zinc-800 font-medium">Highly professional dental practitioner</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-5 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-zinc-800 font-medium">Gentle and considerate chairside manner</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-5 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-zinc-800 font-medium">Evening scheduling for your convenience</span>
                </div>
              </div>
            </div>

            <div class="bg-zinc-900 text-white p-8 sm:p-10 rounded-3xl space-y-6 shadow-xl">
              <div class="flex items-center gap-2 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
              </div>
              <blockquote class="text-lg sm:text-xl font-medium leading-relaxed text-zinc-100">
                "I highly recommend doctor, she is very professional and an excellent dentist! She has been very gentle and considerate. Totally professional like there services..."
              </blockquote>
              <div class="pt-2 border-t border-zinc-800 flex items-center justify-between">
                <div>
                  <p class="font-bold">Abdul Qadir</p>
                  <p class="text-xs text-zinc-400">Verified Google Review</p>
                </div>
                <span class="text-xs text-emerald-400 font-semibold bg-emerald-950 px-2.5 py-1 rounded-md">5.0 Rating</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
            Ready to experience professional dental care?
          </h2>
          <p class="text-cyan-100 max-w-2xl mx-auto text-lg">
            Contact us today to schedule your visit or enquire about our dental services in {{ bizCity }}.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a href="#contact" class="font-semibold text-(--brand) bg-white hover:bg-zinc-100 px-8 py-3.5 rounded-xl shadow-md transition-colors">
              Book Appointment
            </a>
            <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="font-semibold text-white bg-cyan-700 hover:bg-cyan-800 border border-cyan-500 px-8 py-3.5 rounded-xl transition-colors">
              Call {{ bizPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-zinc-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Patient Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Selected reviews</h2>
            <p class="text-zinc-600">Read what our patients have to say about their experience at {{ bizTitle }}.</p>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in allReviews" :key="rev.review_id || idx" class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-zinc-400">{{ rev.When || 'Recent' }}</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ cleanString(rev.text_original || rev.Description) }}"
                </p>
              </div>
              <div class="flex items-center gap-3 pt-4 border-t border-zinc-100">
                <UAvatar
                  v-if="rev.ProfilePicture"
                  :src="cleanString(rev.ProfilePicture)"
                  :alt="cleanString(rev.Name) || 'Patient'"
                  size="sm"
                />
                <div v-else class="size-8 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold text-xs flex items-center justify-center">
                  {{ (cleanString(rev.Name) || 'P').charAt(0) }}
                </div>
                <div>
                  <p class="font-semibold text-sm text-zinc-900">{{ cleanString(rev.Name) || 'Verified Patient' }}</p>
                  <p class="text-xs text-zinc-400">Google Review</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500 py-12">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Opening Hours -->
            <div class="lg:col-span-6 space-y-6">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Schedule</span>
              <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Opening Hours</h2>
              <p class="text-zinc-600 text-sm">We are open daily to serve your dental needs. Check our daily schedule below.</p>

              <div class="bg-zinc-50 rounded-2xl p-6 border border-zinc-200 space-y-3">
                <div
                  v-for="(hoursList, dayName) in openHours"
                  :key="dayName"
                  class="flex items-center justify-between py-2.5 border-b border-zinc-200/60 last:border-0 text-sm"
                  :class="{ 'font-bold text-(--brand)': dayName === todayName }"
                >
                  <span class="text-zinc-700 flex items-center gap-2">
                    <span v-if="dayName === todayName" class="size-2 rounded-full bg-(--brand)"></span>
                    {{ dayName }} <span v-if="dayName === todayName" class="text-xs font-normal text-zinc-500">(Today)</span>
                  </span>
                  <span class="text-zinc-900 font-medium">
                    {{ Array.isArray(hoursList) ? hoursList.join(', ') : hoursList }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Location & Map -->
            <div id="location" class="lg:col-span-6 space-y-6">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Find Us</span>
              <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Clinic Location</h2>
              <p class="text-zinc-600 text-sm">Visit our clinic in {{ bizCity }}. Get directions or contact us directly.</p>

              <div class="bg-zinc-50 rounded-2xl p-6 border border-zinc-200 space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <p class="font-semibold text-zinc-900">Address</p>
                    <p class="text-sm text-zinc-600 mt-0.5">{{ bizAddress }}</p>
                  </div>
                </div>
                <div v-if="bizPhone" class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                  <div>
                    <p class="font-semibold text-zinc-900">Phone</p>
                    <a :href="`tel:${bizPhone}`" class="text-sm text-(--brand) hover:underline mt-0.5 block">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="pt-2">
                  <a
                    :href="mapDirectionsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center justify-center gap-2 w-full font-semibold text-sm text-white bg-zinc-900 hover:bg-zinc-800 py-3 rounded-xl transition-colors shadow-xs"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-zinc-50/50 border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Frequently Asked Questions</h2>
            <p class="text-zinc-600">Find answers to common questions about our dental clinic.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                We are open every day of the week from Monday to Sunday, from 6:00 PM to 10:30 PM.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                Our clinic is located at {{ bizAddress }}. You can easily find directions using our maps link on the page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                You can easily contact us by phone at {{ bizPhone || 'our listed number' }} or use the contact form on this page to send an enquiry directly.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-zinc-200 shadow-xs">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What dental services do you provide?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                We provide professional dental care services including routine check-ups, restorative treatments, and gentle patient care.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Contact Form Section -->
      <section id="contact" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Left Column: Info -->
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Contact Us</h2>
              <p class="text-zinc-600 leading-relaxed">
                Have questions or want to book an appointment? Reach out to us via phone or send a message using the form.
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="bizPhone" class="flex items-center gap-4 bg-zinc-50 p-4 rounded-2xl border border-zinc-200">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Phone</p>
                    <a :href="`tel:${bizPhone}`" class="font-semibold text-zinc-900 hover:text-(--brand)">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 bg-zinc-50 p-4 rounded-2xl border border-zinc-200">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Address</p>
                    <p class="font-semibold text-zinc-900 text-sm">{{ bizAddress }}</p>
                  </div>
                </div>

                <div class="flex items-center gap-4 bg-zinc-50 p-4 rounded-2xl border border-zinc-200">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500 font-medium">Daily Hours</p>
                    <p class="font-semibold text-zinc-900 text-sm">6:00 PM – 10:30 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Column: Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200 shadow-xl">
              <h3 class="text-2xl font-bold text-zinc-900 mb-2">Send an Enquiry</h3>
              <p class="text-zinc-600 text-sm mb-6">Fill out the form below to prepare your message.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="formWebsite" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold text-zinc-700 mb-1.5">Your Name <span class="text-red-500">*</span></label>
                  <input
                    id="name"
                    v-model="formName"
                    type="text"
                    required
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Enter your name"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-zinc-900 text-sm"
                  />
                </div>

                <div>
                  <label for="email" class="block text-sm font-semibold text-zinc-700 mb-1.5">Email Address <span class="text-red-500">*</span></label>
                  <input
                    id="email"
                    v-model="formEmail"
                    type="email"
                    required
                    maxlength="254"
                    autocomplete="email"
                    placeholder="your.email@example.com"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-zinc-900 text-sm"
                  />
                </div>

                <div>
                  <label for="phone" class="block text-sm font-semibold text-zinc-700 mb-1.5">Phone Number (Optional)</label>
                  <input
                    id="phone"
                    v-model="formPhone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..."
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-zinc-900 text-sm"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-zinc-700 mb-1.5">Message <span class="text-red-500">*</span></label>
                  <textarea
                    id="message"
                    v-model="formMessage"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="How can we help you?"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-zinc-900 text-sm"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-3 bg-red-50 text-red-700 text-sm rounded-xl font-medium" aria-live="polite">
                  {{ formErrorMessage }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 text-emerald-800 text-sm rounded-xl font-medium space-y-1" aria-live="polite">
                  <p class="font-bold">Your email app should have opened.</p>
                  <p class="text-xs">If it did not, contact us directly at <span class="underline">contact@example.com</span> or call {{ bizPhone }}.</p>
                </div>

                <div>
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full flex items-center justify-center font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) py-3.5 rounded-xl shadow-md transition-colors cursor-pointer disabled:opacity-50"
                  >
                    <span>Send Message via Email App</span>
                  </button>
                  <p class="text-xs text-zinc-400 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 pt-16 pb-24 lg:pb-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-zinc-800">
          <div class="space-y-4">
            <span class="text-white font-bold text-lg tracking-tight">{{ bizTitle }}</span>
            <p class="text-sm leading-relaxed text-zinc-400">
              Professional and gentle dental care services in {{ bizCity }}. Dedicated to your oral health.
            </p>
          </div>

          <div class="space-y-3">
            <p class="text-white font-semibold text-sm">Quick Links</p>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <p class="text-white font-semibold text-sm">Contact Info</p>
            <ul class="space-y-2 text-sm">
              <li v-if="bizPhone"><a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a></li>
              <li class="line-clamp-2">{{ bizAddress }}</li>
            </ul>
          </div>

          <div class="space-y-3">
            <p class="text-white font-semibold text-sm">Hours</p>
            <p class="text-sm">Monday – Sunday<br />6:00 PM – 10:30 PM</p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <p class="mt-2 sm:mt-0">Professional Healthcare Services</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 flex items-center gap-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <a
        v-if="bizPhone"
        :href="`tel:${bizPhone}`"
        class="flex-1 flex items-center justify-center gap-2 font-semibold text-sm text-zinc-900 bg-zinc-100 hover:bg-zinc-200 py-3 rounded-xl transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a
        href="#contact"
        class="flex-1 flex items-center justify-center gap-2 font-semibold text-sm text-white bg-(--brand) hover:bg-(--brand-dark) py-3 rounded-xl shadow-sm transition-colors"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
