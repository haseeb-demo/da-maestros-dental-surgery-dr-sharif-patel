<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'Da Maestros - Dental Surgery | Dr Sharif Patel',
  category: 'Dental clinic',
  address: 'M-25, Corniche Residence, opposite Bilawal House, Block 2 Clifton, Karachi, 75500, Pakistan',
  phone: '+92 336 3786684',
  review_count: 26,
  review_rating: 4.7,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdAWCTfmAq1dejtrk1SUDZSWn1JxEGRDYhrhmyADrKi07InQb0vnm6BSDCPJUj9MksBdAm0yn_skQJaCQ2xll1PHixbNS1KLAyJyDX3fjVKxrYrWctF4n2TeDitcHyg1bpsD8O_Yw=w426-h240-k-no',
  latitude: 24.813671799999998,
  longitude: 67.0191158,
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'Block 2 Clifton',
    street: 'M-25, Apartments, Corniche Residence, opposite Bilawal House',
    city: 'Karachi',
    postal_code: '75500',
    country: 'PK'
  },
  open_hours: {
    Monday: ['12–9 PM'],
    Tuesday: ['12–9 PM'],
    Wednesday: ['12–9 PM'],
    Thursday: ['12–9 PM'],
    Friday: ['12–9 PM'],
    Saturday: ['12–9 PM'],
    Sunday: ['Closed']
  },
  user_reviews: [
    {
      Name: 'Rafeeq Patel',
      Rating: 5,
      Description: 'Dr. Sarif Patel is a skilled and friendly dentist. Our whole family trusts her for dental care. He is polite, helpful, and her clinic is always clean and welcoming. Highly recommended',
      published_at: '2025-07-27T10:25:14.696468Z'
    },
    {
      Name: 'faizan ctcexp',
      Rating: 5,
      Description: 'I would like to share my experience...\n\nIve got totally painless treatment from here and completely satisfy ,\n\nBefore here I have visited one so called dentist near my area who not only make me suffer also charge me so much and didnt even know how to give anaesthesia the procedure was so painful I cant explain in words. After a month I came here and started my treatment I was expecting the same pain will start but to my surprise when my treatment got finished I didnt felt any such pain then I realized that they very unprofessionals.\n\nThank you so much really appreciate your dedication towards your profession I will recommend your service to my family, relatives and friends as well.\nMay Allah pak reward you with his blessings ☺️',
      published_at: '2022-10-12T17:11:02.255835Z'
    },
    {
      Name: 'Muhammad Jibran',
      Rating: 5,
      Description: 'It was awesome experience, highly recommend painless treatment!',
      published_at: '2026-01-10T20:40:49.428035Z'
    },
    {
      Name: 'Shameer Ali Khan',
      Rating: 5,
      Description: 'Good knowledgeable doctor knows his work',
      published_at: '2026-01-23T05:47:09.116094Z'
    },
    {
      Name: 'yousuf goya',
      Rating: 5,
      Description: 'Good work dr sharif patel',
      published_at: '2026-03-07T16:00:29.236404Z'
    }
  ]
})

const title = computed(() => b.value?.title || 'Da Maestros - Dental Surgery')
const category = computed(() => b.value?.category || 'Dental clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const borough = computed(() => b.value?.complete_address?.borough || 'Clifton')

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: 'Professional and painless dental care in Clifton, Karachi. Led by Dr Sharif Patel with patient-focused treatments, clean facilities, and exceptional clinical standards.',
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: 'Professional and painless dental care in Clifton, Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value}`,
  twitterDescription: 'Professional and painless dental care in Clifton, Karachi.'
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
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: tz
    })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

const todaysHours = computed(() => {
  if (!todayName.value || !b.value?.open_hours) return null
  return b.value.open_hours[todayName.value] || null
})

const cleanPhone = computed(() => {
  return b.value?.phone ? b.value.phone.replace(/\s+/g, '') : ''
})

const reviewsList = computed(() => {
  const list = b.value?.user_reviews
  if (!Array.isArray(list)) return []
  return list.filter(r => r && typeof r.Description === 'string' && r.Description.trim().length > 0)
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been received.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please complete all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formMessage.value = 'Input exceeds maximum allowed character limits.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  
  const recipientEmail = 'drsharifpatel@gmail.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone.trim() || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = 'Your email application should have opened. If it did not, please contact us directly via phone or email.'
  } catch {
    formStatus.value = 'error'
    formMessage.value = 'Could not open email application automatically. Please contact us directly.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800 focus:shadow-md">
      Skip to main content
    </a>

    <!-- Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-zinc-900 font-semibold text-lg tracking-tight">
          <span class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl shadow-xs">
            DM
          </span>
          <span class="max-w-[260px] sm:max-w-md truncate leading-tight">
            {{ b?.title || 'Da Maestros Dental' }}
          </span>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Treatments</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden sm:flex items-center gap-3">
          <a 
            v-if="cleanPhone" 
            :href="`tel:${cleanPhone}`" 
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl border border-zinc-200 text-zinc-700 font-medium text-sm hover:bg-zinc-50 transition-colors"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            <span>{{ b?.phone }}</span>
          </a>
          <a 
            href="#contact" 
            class="inline-flex items-center justify-center px-5 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-all"
          >
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-xl text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-zinc-200 shadow-lg px-6 py-6 flex flex-col gap-4 text-zinc-700 font-medium"
      >
        <a href="#about" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Treatments</a>
        <a href="#reviews" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a 
            v-if="cleanPhone" 
            :href="`tel:${cleanPhone}`" 
            class="flex items-center justify-center gap-2 py-3 rounded-xl border border-zinc-200 text-zinc-900 font-semibold"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand)" />
            <span>{{ b?.phone }}</span>
          </a>
          <a 
            href="#contact" 
            class="flex items-center justify-center py-3 rounded-xl bg-(--brand) text-white font-semibold shadow-xs"
            @click="mobileMenuOpen = false"
          >
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-20 md:pb-28 overflow-hidden bg-(--brand-soft)/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              <div v-if="b?.review_rating" class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-50 border border-amber-200 text-amber-900 text-xs font-semibold mb-6 shadow-xs">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <span>{{ b.review_rating }} / 5.0 Rating ({{ b.review_count || 26 }} patient reviews)</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance leading-tight mb-6">
                Painless, Expert Dental Care in <span class="text-(--brand)">{{ borough }}</span>, {{ city }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 text-pretty leading-relaxed mb-8 max-w-2xl">
                Welcome to {{ b?.title || 'Da Maestros Dental Surgery' }}. Led by Dr. Sharif Patel, we provide top-tier clinical dental care in a pristine, welcoming, and patient-centered environment.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 w-full sm:w-auto">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-sm transition-all"
                >
                  Book Your Visit
                </a>
                <a 
                  href="#services" 
                  class="inline-flex items-center justify-center px-8 py-4 rounded-xl border border-zinc-300 bg-white hover:bg-zinc-50 text-zinc-800 font-semibold text-base transition-all"
                >
                  Explore Treatments
                </a>
              </div>

              <div class="mt-10 grid grid-cols-2 sm:grid-cols-3 gap-6 pt-8 border-t border-zinc-200/60 w-full text-zinc-600 text-sm">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="block font-semibold text-zinc-900">Painless Care</span>
                    <span>Gentle procedures</span>
                  </div>
                </div>
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="block font-semibold text-zinc-900">Pristine Clinic</span>
                    <span>Clean & welcoming</span>
                  </div>
                </div>
                <div class="col-span-2 sm:col-span-1 flex items-center gap-3">
                  <div class="w-10 h-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="block font-semibold text-zinc-900">Prime Location</span>
                    <span>{{ borough }}</span>
                  </div>
                </div>
              </div>

            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl overflow-hidden shadow-xl border border-zinc-200/80 bg-zinc-100 aspect-4/3">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Da Maestros Dental Surgery clinic environment" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-teal-900 text-teal-50">
                  <UIcon name="i-lucide-stethoscope" class="w-16 h-16 mb-3 text-teal-300" />
                  <span class="font-bold text-xl text-center">{{ b?.title }}</span>
                </div>
                <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent flex items-end p-6">
                  <div class="text-white">
                    <span class="inline-block px-2.5 py-1 rounded-md bg-white/20 backdrop-blur-md text-xs font-medium mb-1">
                      {{ b?.category || 'Dental Clinic' }}
                    </span>
                    <p class="text-sm font-medium text-zinc-100">{{ b?.complete_address?.street || 'Clifton, Karachi' }}</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="flex flex-col items-center justify-center p-2">
              <span class="text-2xl sm:text-3xl font-bold text-zinc-900 mb-1">4.7 / 5.0</span>
              <span class="text-xs sm:text-sm text-zinc-500 font-medium">Google Patient Rating</span>
            </div>
            <div class="flex flex-col items-center justify-center p-2 border-l border-zinc-100">
              <span class="text-2xl sm:text-3xl font-bold text-zinc-900 mb-1">26+</span>
              <span class="text-xs sm:text-sm text-zinc-500 font-medium">Verified Reviews</span>
            </div>
            <div class="flex flex-col items-center justify-center p-2 border-l border-zinc-100">
              <span class="text-2xl sm:text-3xl font-bold text-zinc-900 mb-1">Daily</span>
              <span class="text-xs sm:text-sm text-zinc-500 font-medium">Open Mon – Sat (12 PM – 9 PM)</span>
            </div>
            <div class="flex flex-col items-center justify-center p-2 border-l border-zinc-100">
              <span class="text-2xl sm:text-3xl font-bold text-zinc-900 mb-1">Clifton</span>
              <span class="text-xs sm:text-sm text-zinc-500 font-medium">Opposite Bilawal House</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6">
              <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider mb-3 block">Professional Practice</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight mb-6">
                Exceptional dental care rooted in precision, hygiene, and genuine patient comfort.
              </h2>
              <p class="text-zinc-600 text-lg leading-relaxed mb-6">
                At {{ b?.title || 'Da Maestros Dental Surgery' }}, patients consistently highlight Dr. Sharif Patel's knowledgeable approach, helpful demeanor, and ability to deliver entirely painless procedures. Whether you require routine oral examinations, restorative work, or specialized care, our clinic provides a welcoming environment equipped to handle your family's dental needs.
              </p>
              <p class="text-zinc-600 text-base leading-relaxed mb-8">
                Located conveniently in Block 2 Clifton, opposite Bilawal House in Karachi, we prioritize clinical excellence and transparent care. Patients trust our dedication to professionalism and our meticulous standard of hygiene.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-zinc-50 border border-zinc-100">
                  <div class="p-2 rounded-lg bg-teal-100 text-(--brand) mt-0.5">
                    <UIcon name="i-lucide-check-circle" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 mb-1">Painless Procedures</h3>
                    <p class="text-sm text-zinc-500">Advanced techniques designed for comfortable treatment.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-zinc-50 border border-zinc-100">
                  <div class="p-2 rounded-lg bg-teal-100 text-(--brand) mt-0.5">
                    <UIcon name="i-lucide-check-circle" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 mb-1">Family Trusted</h3>
                    <p class="text-sm text-zinc-500">Long-term dental health partner for local families.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-zinc-50 border border-zinc-200/80 rounded-3xl p-8 sm:p-10 shadow-xs">
                <h3 class="text-xl font-bold text-zinc-900 mb-6 flex items-center gap-3">
                  <UIcon name="i-lucide-info" class="w-6 h-6 text-(--brand)" />
                  <span>Practice Overview</span>
                </h3>

                <ul class="space-y-5 text-zinc-700 divide-y divide-zinc-200/60">
                  <li class="pt-4 first:pt-0 flex items-start justify-between gap-4">
                    <span class="font-medium text-zinc-500">Lead Practitioner</span>
                    <span class="font-semibold text-zinc-900 text-right">Dr. Sharif Patel</span>
                  </li>
                  <li class="pt-4 flex items-start justify-between gap-4">
                    <span class="font-medium text-zinc-500">Primary Specialty</span>
                    <span class="font-semibold text-zinc-900 text-right">Dental Surgery & Clinical Care</span>
                  </li>
                  <li class="pt-4 flex items-start justify-between gap-4">
                    <span class="font-medium text-zinc-500">Location</span>
                    <span class="font-semibold text-zinc-900 text-right">{{ b?.complete_address?.borough }}, {{ city }}</span>
                  </li>
                  <li class="pt-4 flex items-start justify-between gap-4">
                    <span class="font-medium text-zinc-500">Contact Number</span>
                    <a v-if="cleanPhone" :href="`tel:${cleanPhone}`" class="font-semibold text-(--brand) hover:underline text-right">
                      {{ b?.phone }}
                    </a>
                    <span v-else class="font-semibold text-zinc-900 text-right">Available on request</span>
                  </li>
                  <li class="pt-4 flex items-start justify-between gap-4">
                    <span class="font-medium text-zinc-500">Operating Days</span>
                    <span class="font-semibold text-zinc-900 text-right">Monday – Saturday</span>
                  </li>
                </ul>

                <div class="mt-8 pt-6 border-t border-zinc-200 flex items-center justify-between">
                  <span class="text-sm text-zinc-500">Ready to consult?</span>
                  <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:underline">
                    <span>Send an Enquiry</span>
                    <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider mb-3 block">Clinical Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight mb-4">
              Comprehensive Dental Care Services
            </h2>
            <p class="text-lg text-zinc-600">
              Professional dental surgical treatments delivered with utmost care, modern standards, and complete patient transparency.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white rounded-3xl p-8 border border-zinc-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="w-14 h-14 rounded-2xl bg-teal-50 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-stethoscope" class="w-7 h-7" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">General Dental Surgery</h3>
                <p class="text-zinc-600 text-base leading-relaxed mb-6">
                  Routine checkups, diagnostic examinations, and restorative surgical care tailored to preserve your natural smile and oral health.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100 flex items-center justify-between text-sm font-medium text-(--brand)">
                <span>Expert Consultation</span>
                <UIcon name="i-lucide-check" class="w-4 h-4" />
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 border border-zinc-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="w-14 h-14 rounded-2xl bg-teal-50 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="w-7 h-7" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Painless Treatments</h3>
                <p class="text-zinc-600 text-base leading-relaxed mb-6">
                  Specialized patient care focused on comfortable local anaesthesia administration and stress-free clinical procedures.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100 flex items-center justify-between text-sm font-medium text-(--brand)">
                <span>Gentle Approach</span>
                <UIcon name="i-lucide-check" class="w-4 h-4" />
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 border border-zinc-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="w-14 h-14 rounded-2xl bg-teal-50 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkle" class="w-7 h-7" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Oral Hygiene & Care</h3>
                <p class="text-zinc-600 text-base leading-relaxed mb-6">
                  Comprehensive guidance, clean clinic environment, and preventative maintenance to keep your teeth and gums healthy.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100 flex items-center justify-between text-sm font-medium text-(--brand)">
                <span>Pristine Standards</span>
                <UIcon name="i-lucide-check" class="w-4 h-4" />
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5">
              <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider mb-3 block">Patient Confidence</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight mb-6">
                Why families across Karachi trust Dr. Sharif Patel
              </h2>
              <p class="text-zinc-600 text-lg leading-relaxed mb-8">
                Our patients consistently highlight our dedication to painless procedures, professional expertise, and a welcoming clinic atmosphere.
              </p>
              <a 
                href="#contact" 
                class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-all"
              >
                Schedule a Consultation
              </a>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60">
                <div class="w-10 h-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center font-bold mb-4">
                  <UIcon name="i-lucide-user-check" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900 mb-2">Skilled & Knowledgeable</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Patients note Dr. Sharif's thorough knowledge and mastery of dental procedures.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60">
                <div class="w-10 h-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center font-bold mb-4">
                  <UIcon name="i-lucide-heart-handshake" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900 mb-2">Friendly & Polite</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  A comforting, helpful attitude that immediately puts anxious patients at ease.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60">
                <div class="w-10 h-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center font-bold mb-4">
                  <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900 mb-2">Immaculate Hygiene</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  A consistently clean, orderly, and welcoming clinic environment for every visitor.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60">
                <div class="w-10 h-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center font-bold mb-4">
                  <UIcon name="i-lucide-clock" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900 mb-2">Convenient Hours</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Open six days a week from 12 PM to 9 PM to accommodate your busy schedule.
                </p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center text-white">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight mb-4">
            Experience gentle, professional dental care today
          </h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto mb-8">
            Book your appointment with Dr. Sharif Patel at Da Maestros Dental Surgery in Clifton, Karachi.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <a 
              href="#contact" 
              class="w-full sm:w-auto px-8 py-4 rounded-xl bg-white text-teal-900 font-semibold hover:bg-teal-50 transition-all shadow-sm"
            >
              Book Appointment
            </a>
            <a 
              v-if="cleanPhone" 
              :href="`tel:${cleanPhone}`" 
              class="w-full sm:w-auto px-8 py-4 rounded-xl border border-white/30 text-white font-semibold hover:bg-white/10 transition-all"
            >
              Call {{ b?.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider mb-3 block">Patient Feedback</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
                Selected reviews from verified patients
              </h2>
            </div>
            <div class="flex items-center gap-3 bg-white px-6 py-4 rounded-2xl border border-zinc-200 shadow-xs">
              <div class="flex items-center text-amber-500">
                <UIcon name="i-lucide-star" class="w-6 h-6 fill-amber-400" />
              </div>
              <div>
                <span class="block text-2xl font-bold text-zinc-900 leading-none">4.7 / 5.0</span>
                <span class="text-xs text-zinc-500 font-medium mt-1 block">Based on 26 Google reviews</span>
              </div>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(review, index) in reviewsList.slice(0, 6)" 
              :key="review.review_id || index"
              class="bg-white rounded-3xl p-8 border border-zinc-200/80 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center gap-1 text-amber-400 mb-4">
                  <UIcon v-for="s in (review.Rating || 5)" :key="s" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <p class="text-zinc-700 text-base leading-relaxed italic mb-6">
                  "{{ review.Description }}"
                </p>
              </div>

              <div class="pt-4 border-t border-zinc-100 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center text-sm">
                    {{ review.Name ? review.Name.charAt(0).toUpperCase() : 'P' }}
                  </div>
                  <div>
                    <span class="block font-semibold text-zinc-900 text-sm">{{ review.Name || 'Verified Patient' }}</span>
                    <span class="text-xs text-zinc-400">Google Review</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-zinc-500">
            Reviews are currently loading or unavailable.
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5">
              <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider mb-3 block">Timing & Schedule</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight mb-6">
                Clinic Operating Hours
              </h2>
              <p class="text-zinc-600 text-lg leading-relaxed mb-8">
                We are open six days a week to provide reliable dental care. Check our weekly schedule below or contact us to verify appointment slots.
              </p>

              <div v-if="todaysHours" class="p-5 rounded-2xl bg-teal-50 border border-teal-100 flex items-center gap-4 text-teal-900">
                <div class="p-3 rounded-xl bg-teal-200 text-teal-900">
                  <UIcon name="i-lucide-clock" class="w-6 h-6" />
                </div>
                <div>
                  <span class="block text-xs font-semibold uppercase tracking-wider opacity-75">Today is {{ todayName }}</span>
                  <span class="text-lg font-bold">Hours: {{ Array.isArray(todaysHours) ? todaysHours.join(', ') : todaysHours }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-zinc-50 border border-zinc-200/80 rounded-3xl p-8 sm:p-10 shadow-xs">
                <ul class="space-y-4 divide-y divide-zinc-200/60">
                  <li 
                    v-for="(hours, day) in (b?.open_hours || {})" 
                    :key="day"
                    class="pt-4 first:pt-0 flex items-center justify-between text-base"
                    :class="{ 'font-bold text-(--brand)': day === todayName }"
                  >
                    <span class="text-zinc-700">{{ day }}</span>
                    <span :class="Array.isArray(hours) && hours.includes('Closed') ? 'text-zinc-400' : 'text-zinc-900'">
                      {{ Array.isArray(hours) ? hours.join(', ') : hours }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider mb-3 block">Find Our Clinic</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight mb-4">
              Conveniently located in Clifton
            </h2>
            <p class="text-lg text-zinc-600">
              {{ b?.address || 'M-25, Corniche Residence, opposite Bilawal House, Block 2 Clifton, Karachi' }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            
            <div class="lg:col-span-5 bg-white p-8 rounded-3xl border border-zinc-200/80 shadow-xs space-y-6">
              <div class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-2xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-zinc-900 text-lg mb-1">Address</h3>
                  <p class="text-zinc-600 text-sm leading-relaxed">
                    {{ b?.complete_address?.street || 'M-25, Corniche Residence, opposite Bilawal House' }}<br>
                    {{ borough }}, {{ city }} {{ b?.complete_address?.postal_code || '75500' }}
                  </p>
                </div>
              </div>

              <div v-if="cleanPhone" class="flex items-start gap-4 pt-4 border-t border-zinc-100">
                <div class="w-12 h-12 rounded-2xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-zinc-900 text-lg mb-1">Phone</h3>
                  <a :href="`tel:${cleanPhone}`" class="text-(--brand) font-semibold text-sm hover:underline">
                    {{ b?.phone }}
                  </a>
                </div>
              </div>

              <div class="pt-4 border-t border-zinc-100">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || 'Da Maestros Dental Surgery Clifton Karachi')}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full flex items-center justify-center gap-2 py-3.5 rounded-xl bg-zinc-900 hover:bg-zinc-800 text-white font-medium text-sm transition-all"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[450px] rounded-3xl overflow-hidden border border-zinc-200/80 shadow-xs bg-zinc-200">
              <iframe
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=16&output=embed`"
                title="Clinic Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-zinc-500 font-medium">
                Map coordinates unavailable
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider mb-3 block">Got Questions?</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight mb-4">
              Frequently Asked Questions
            </h2>
            <p class="text-lg text-zinc-600">
              Everything you need to know about visiting Da Maestros Dental Surgery.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/80 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-lg">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-base leading-relaxed">
                The clinic is located at M-25, Apartments, Corniche Residence, opposite Bilawal House in Block 2 Clifton, Karachi (Postal Code: 75500).
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/80 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-lg">
                <span>What are the operating hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-base leading-relaxed">
                We are open Monday through Saturday from 12:00 PM to 9:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/80 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-lg">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-base leading-relaxed">
                You can easily reach us via phone at +92 336 3786684 or fill out the appointment contact form on this page to send a direct message.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl border border-zinc-200/80 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-lg">
                <span>Are the dental procedures painless?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-base leading-relaxed">
                Yes! Multiple verified patient reviews specifically highlight Dr. Sharif Patel's expertise in providing comfortable, painless treatments and gentle local anaesthesia administration.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-(--brand) font-semibold text-sm uppercase tracking-wider mb-3 block">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight mb-4">
              Book Your Visit or Send an Enquiry
            </h2>
            <p class="text-lg text-zinc-600">
              Contact Dr. Sharif Patel's team directly or submit your message below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Contact Details -->
            <div class="lg:col-span-5 bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-xs space-y-8">
              <h3 class="text-xl font-bold text-zinc-900">Contact Information</h3>
              
              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-zinc-900 text-base">Location</h4>
                    <p class="text-zinc-600 text-sm mt-1 leading-relaxed">
                      {{ b?.address || 'M-25, Corniche Residence, opposite Bilawal House, Block 2 Clifton, Karachi' }}
                    </p>
                  </div>
                </div>

                <div v-if="cleanPhone" class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-zinc-900 text-base">Phone</h4>
                    <a :href="`tel:${cleanPhone}`" class="text-(--brand) font-semibold text-sm mt-1 block hover:underline">
                      {{ b?.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-zinc-900 text-base">Hours</h4>
                    <p class="text-zinc-600 text-sm mt-1">
                      Mon – Sat: 12:00 PM – 9:00 PM<br>Sunday: Closed
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-xs">
              <h3 class="text-xl font-bold text-zinc-900 mb-6">Send a Message</h3>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input type="text" id="website-field" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div>
                    <label for="contact-name" class="block text-sm font-semibold text-zinc-700 mb-2">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your full name" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-zinc-900 placeholder:text-zinc-400 text-sm"
                    />
                  </div>

                  <div>
                    <label for="contact-email" class="block text-sm font-semibold text-zinc-700 mb-2">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      type="email" 
                      id="contact-email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-zinc-900 placeholder:text-zinc-400 text-sm"
                    />
                  </div>
                </div>

                <div>
                  <label for="contact-phone" class="block text-sm font-semibold text-zinc-700 mb-2">
                    Phone Number (Optional)
                  </label>
                  <input 
                    type="tel" 
                    id="contact-phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 0000000" 
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-zinc-900 placeholder:text-zinc-400 text-sm"
                  />
                </div>

                <div>
                  <label for="contact-message" class="block text-sm font-semibold text-zinc-700 mb-2">
                    Message / Appointment Request <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="contact-message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Describe your dental inquiry or preferred appointment time..." 
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-zinc-900 placeholder:text-zinc-400 text-sm"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full sm:w-auto px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-xs transition-all flex items-center justify-center gap-2"
                  >
                    <UIcon name="i-lucide-send" class="w-4 h-4" />
                    <span>Send Message via Email App</span>
                  </button>
                  <p class="text-xs text-zinc-500 mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-900 border border-teal-200 text-sm font-medium" aria-live="polite">
                  {{ formMessage }}
                </div>
                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-900 border border-red-200 text-sm font-medium" aria-live="polite">
                  {{ formMessage }}
                </div>

              </form>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 mb-12">
          
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3 text-white font-semibold text-lg">
              <span class="w-10 h-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-xl shadow-xs">
                DM
              </span>
              <span>{{ b?.title || 'Da Maestros Dental Surgery' }}</span>
            </div>
            <p class="text-zinc-400 text-sm leading-relaxed max-w-sm">
              Professional dental surgery and painless clinical care led by Dr. Sharif Patel in Clifton, Karachi.
            </p>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Treatments</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Operating Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Contact</h4>
            <p class="text-sm leading-relaxed">
              {{ b?.address || 'Block 2 Clifton, Karachi' }}
            </p>
            <p v-if="cleanPhone" class="text-sm">
              <a :href="`tel:${cleanPhone}`" class="text-teal-400 hover:underline font-medium">
                {{ b?.phone }}
              </a>
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-zinc-500">
          <p>© {{ new Date().getFullYear() }} {{ b?.title || 'Da Maestros Dental Surgery' }}. All rights reserved.</p>
          <p>Led by Dr. Sharif Patel</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 z-30 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a 
        v-if="cleanPhone" 
        :href="`tel:${cleanPhone}`" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl border border-zinc-200 bg-zinc-50 text-zinc-900 font-semibold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
