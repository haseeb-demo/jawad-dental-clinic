<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Jawad Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 21 34934147')
const businessAddress = computed(() => cleanString(b.value?.address) || '437/C Ghazi Salahuddin Road, Karachi')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const businessRating = computed(() => safeNumber(b.value?.review_rating) || 4.8)
const businessReviewCount = computed(() => safeNumber(b.value?.review_count) || 11)

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Professional dental care services at ${businessTitle.value} located in ${businessCity.value}. Experienced dental care with a ${businessRating.value}-star rating from patients.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Professional dental care services at ${businessTitle.value} located in ${businessCity.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value}`,
  twitterDescription: `Professional dental care services at ${businessTitle.value} located in ${businessCity.value}.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    image: cleanString(b.value?.thumbnail),
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: businessCity.value,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNumber(b.value?.latitude) || 24.8838471,
      longitude: safeNumber(b.value?.longitude) || 67.081607
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: businessRating.value,
      reviewCount: businessReviewCount.value
    }
  })
])

const mobileMenuOpen = ref(false)

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' },
]

const currentDay = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return null
  return oh
})

const userReviews = computed(() => {
  const revs = safeArray(b.value?.user_reviews)
  return revs.filter(r => r && typeof r === 'object' && cleanString((r as any).Description || (r as any).text_original))
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill out all required fields correctly.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipient = cleanString(b.value?.emails?.[0]) || 'contact@jawaddental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formErrorMessage.value = ''
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open email client. Please contact us directly.'
  }
}

const mapEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lon = safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude)
  if (lat && lon) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = encodeURIComponent(businessAddress.value)
  return `https://maps.google.com/maps?q=${addr}&z=15&output=embed`
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 selection:bg-teal-100 selection:text-teal-900 font-sans antialiased" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #115e59;">
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-xl font-bold tracking-tight text-stone-900">
          <span class="size-10 rounded-xl bg-teal-700 text-white flex items-center justify-center shadow-xs">
            <UIcon name="i-lucide-activity" class="size-5" />
          </span>
          <span>{{ businessTitle }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-stone-600 hover:text-teal-700 transition-colors">
            {{ link.name }}
          </a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-teal-700 bg-teal-50 px-4 py-2.5 rounded-lg hover:bg-teal-100 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ businessPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          v-for="link in navLinks"
          :key="link.href"
          :href="link.href"
          class="block py-2 text-base font-medium text-stone-700 hover:text-teal-700"
          @click="mobileMenuOpen = false"
        >
          {{ link.name }}
        </a>
        <div class="pt-2">
          <a :href="`tel:${businessPhone}`" class="w-full inline-flex justify-center items-center gap-2 text-sm font-semibold text-white bg-teal-700 px-4 py-3 rounded-lg shadow-xs">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32 bg-stone-50 border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-teal-50 border border-teal-100 text-teal-800 text-xs font-semibold">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-700" />
                <span>Professional {{ businessCategory }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ businessTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-stone-600 text-pretty leading-relaxed">
                Dedicated dental care providing professional treatments in a comfortable and caring environment. Experience attentive service tailored to your dental health needs.
              </p>
              
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center gap-2 bg-teal-700 hover:bg-teal-800 text-white font-medium px-6 py-3.5 rounded-xl shadow-sm transition-colors">
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
                <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2 bg-white hover:bg-stone-100 text-stone-900 border border-stone-300 font-medium px-6 py-3.5 rounded-xl transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
                  <span>Call Now</span>
                </a>
              </div>

              <div v-if="businessRating" class="pt-6 border-t border-stone-200 flex items-center gap-4">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div>
                  <div class="text-sm font-bold text-stone-900">{{ businessRating }} out of 5 stars</div>
                  <div class="text-xs text-stone-500">Based on {{ businessReviewCount }} patient reviews</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-stone-200 aspect-4/3 lg:aspect-square">
                <img
                  v-if="b?.thumbnail"
                  :src="b.thumbnail"
                  :alt="businessTitle"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="absolute inset-0 flex flex-col items-center justify-center p-8 text-stone-400 bg-teal-900/5">
                  <UIcon name="i-lucide-activity" class="size-16 text-teal-700 mb-2" />
                  <span class="text-sm font-medium text-stone-600">{{ businessTitle }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-b border-stone-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-stone-100">
            <div class="px-2">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-500 mb-1">Specialty</div>
              <div class="text-base font-bold text-stone-900">{{ businessCategory }}</div>
            </div>
            <div class="px-2">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-500 mb-1">Patient Rating</div>
              <div class="text-base font-bold text-stone-900">{{ businessRating }} / 5.0</div>
            </div>
            <div class="px-2">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-500 mb-1">Location</div>
              <div class="text-base font-bold text-stone-900 truncate">{{ businessCity }}</div>
            </div>
            <div class="px-2">
              <div class="text-xs font-semibold uppercase tracking-wider text-stone-500 mb-1">Direct Line</div>
              <div class="text-base font-bold text-stone-900 truncate">{{ businessPhone || 'Available' }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold tracking-widest text-teal-700 uppercase">About Our Practice</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Committed to your dental health and comfortable care
            </p>
            <p class="text-lg text-stone-600 leading-relaxed pt-2">
              {{ businessTitle }} is dedicated to providing high-quality dental care in {{ businessCity }}. Patients frequently highlight the experienced and caring approach provided during treatments. Visit our clinic for reliable dental services in a professional and welcoming setting.
            </p>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-50 border-t border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mb-16">
            <h2 class="text-xs font-bold tracking-widest text-teal-700 uppercase mb-2">Our Care Focus</h2>
            <p class="text-3xl font-bold tracking-tight text-stone-900">Professional Dental Services</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Dental Consultations</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Comprehensive examination and expert guidance on your oral health requirements and preventative care.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">General Treatments</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Experienced dental procedures delivered with a caring approach to ensure patient comfort throughout.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Preventative Care</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Ongoing dental hygiene support designed to maintain a healthy smile and prevent future complications.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <h2 class="text-xs font-bold tracking-widest text-teal-700 uppercase">Why Patients Choose Us</h2>
              <p class="text-3xl font-bold tracking-tight text-stone-900">
                Experienced care centered around patient comfort
              </p>
              <p class="text-stone-600 leading-relaxed">
                Patient reviews highlight our professional approach, experienced practitioners, and welcoming environment. We prioritize clear communication and attentive treatment for every visitor.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-stone-900">Experienced Care</h4>
                    <p class="text-sm text-stone-600">Practitioners noted for experienced and caring patient interaction.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-stone-900">Consistent Quality</h4>
                    <p class="text-sm text-stone-600">Consistently rated highly by patients over many years of service.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-stone-900">Accessible Location</h4>
                    <p class="text-sm text-stone-600">Conveniently situated in {{ businessCity }} with regular operating hours.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-teal-900 text-white p-8 sm:p-12 rounded-3xl relative overflow-hidden shadow-xl">
              <div class="relative z-10 space-y-6">
                <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-white/10 text-teal-100 text-xs font-medium">
                  <UIcon name="i-lucide-star" class="size-3.5 fill-current text-amber-400" />
                  <span>Patient Satisfaction</span>
                </div>
                <blockquote class="text-xl sm:text-2xl font-medium leading-relaxed italic">
                  "Dr. Naveed is very experienced and caring person. Getting best dentist treatment here everytime."
                </blockquote>
                <div>
                  <div class="font-semibold">Patient Review</div>
                  <div class="text-xs text-teal-200">Verified Google Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-stone-50 border-t border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <h2 class="text-xs font-bold tracking-widest text-teal-700 uppercase mb-2">Patient Feedback</h2>
              <p class="text-3xl font-bold tracking-tight text-stone-900">Selected reviews</p>
            </div>
            <div class="flex items-center gap-4 bg-white p-4 rounded-2xl border border-stone-200 shadow-xs">
              <div class="text-3xl font-bold text-stone-900">{{ businessRating }}</div>
              <div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs text-stone-500 mt-0.5">Based on {{ businessReviewCount }} reviews</div>
              </div>
            </div>
          </div>

          <div v-if="userReviews.length" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in userReviews.slice(0, 6)" :key="review.review_id || index" class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between space-y-4">
              <div class="space-y-4">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100 flex items-center justify-between text-xs text-stone-500">
                <span class="font-semibold text-stone-900">{{ review.Name || 'Patient' }}</span>
                <span>{{ review.When || 'Recent' }}</span>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-stone-500 py-12">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
            <!-- Opening Hours -->
            <div class="space-y-6">
              <div>
                <h2 class="text-xs font-bold tracking-widest text-teal-700 uppercase mb-2">Schedule</h2>
                <p class="text-3xl font-bold tracking-tight text-stone-900">Opening Hours</p>
              </div>

              <div class="bg-stone-50 p-6 rounded-2xl border border-stone-200 divide-y divide-stone-200">
                <template v-if="openHours">
                  <div v-for="(times, day) in openHours" :key="day" class="py-3 flex items-center justify-between text-sm" :class="{ 'font-bold text-teal-900 bg-teal-50/50 px-2 rounded': currentDay === day }">
                    <span class="text-stone-700">{{ day }}</span>
                    <span class="text-stone-900">
                      <template v-if="Array.isArray(times)">
                        {{ times.join(', ') }}
                      </template>
                      <template v-else>
                        {{ times }}
                      </template>
                    </span>
                  </div>
                </template>
                <div v-else class="py-4 text-sm text-stone-600">
                  Hours available upon request. Please call for appointment timings.
                </div>
              </div>
            </div>

            <!-- Location & Contact Info -->
            <div id="location" class="space-y-6">
              <div>
                <h2 class="text-xs font-bold tracking-widest text-teal-700 uppercase mb-2">Visit Us</h2>
                <p class="text-3xl font-bold tracking-tight text-stone-900">Location & Contact</p>
              </div>

              <div class="bg-stone-50 p-6 rounded-2xl border border-stone-200 space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <div class="text-xs font-semibold text-stone-500 uppercase">Address</div>
                    <div class="text-sm font-medium text-stone-900 mt-0.5">{{ businessAddress }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <div class="text-xs font-semibold text-stone-500 uppercase">Phone</div>
                    <a :href="`tel:${businessPhone}`" class="text-sm font-medium text-teal-700 hover:underline mt-0.5 block">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-globe" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <div class="text-xs font-semibold text-stone-500 uppercase">Plus Code</div>
                    <div class="text-sm font-medium text-stone-900 mt-0.5">{{ b?.plus_code || 'Available' }}</div>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div class="rounded-2xl overflow-hidden border border-stone-200 h-64 bg-stone-100">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs font-bold tracking-widest text-teal-700 uppercase mb-2">Get in Touch</h2>
                <p class="text-3xl font-bold tracking-tight text-stone-900">Send an Enquiry</p>
              </div>
              <p class="text-stone-600 leading-relaxed">
                Have a question or wish to book an appointment? Reach out to us using the form or through our direct phone line. We are here to help with your dental care needs.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500">Call us directly</div>
                    <a :href="`tel:${businessPhone}`" class="font-semibold text-stone-900 hover:text-teal-700">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500">Visit clinic</div>
                    <div class="font-semibold text-stone-900">{{ businessCity }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-sm">
                <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                  <!-- Honeypot -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-medium text-stone-700">Full Name <span class="text-red-500">*</span></label>
                      <input
                        type="text"
                        id="name"
                        v-model="contactForm.name"
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-stone-900 text-sm"
                        placeholder="Your name"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-medium text-stone-700">Email Address <span class="text-red-500">*</span></label>
                      <input
                        type="email"
                        id="email"
                        v-model="contactForm.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-stone-900 text-sm"
                        placeholder="your@email.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-medium text-stone-700">Phone Number (Optional)</label>
                    <input
                      type="tel"
                      id="phone"
                      v-model="contactForm.phone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-stone-900 text-sm"
                      placeholder="Your phone number"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-medium text-stone-700">Message <span class="text-red-500">*</span></label>
                    <textarea
                      id="message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 text-stone-900 text-sm"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-800 text-sm" aria-live="polite">
                    Your email app should have opened with your message ready. If it did not, please contact us directly at <span class="font-semibold">{{ businessPhone }}</span>.
                  </div>

                  <div>
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-4 px-6 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-semibold shadow-sm transition-colors min-h-[44px] flex items-center justify-center gap-2 disabled:opacity-50"
                    >
                      <span>Send Message via Email App</span>
                      <UIcon name="i-lucide-send" class="size-4" />
                    </button>
                    <p class="text-xs text-stone-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3 text-white font-bold text-lg">
              <span class="size-8 rounded-lg bg-teal-600 text-white flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-4" />
              </span>
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Professional dental care services in {{ businessCity }}. Experienced treatments in a comfortable and caring environment.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li>{{ businessAddress }}</li>
              <li>
                <a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</div>
          <div>Professional {{ businessCategory }} in {{ businessCity }}.</div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a :href="`tel:${businessPhone}`" class="flex-1 flex items-center justify-center gap-2 bg-teal-700 text-white font-semibold py-3 px-4 rounded-xl shadow-xs text-sm">
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Clinic</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 bg-stone-100 text-stone-900 font-semibold py-3 px-4 rounded-xl border border-stone-300 text-sm">
        <UIcon name="i-lucide-mail" class="size-4 text-teal-700" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
