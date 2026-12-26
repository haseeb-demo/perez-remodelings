<script setup lang="ts">
/**
 * Perez Remodelings - Professional Handyman & Remodeling Services
 * Built for Nuxt 4 with Nuxt UI & Tailwind CSS v4.
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || null)

// 2. SEO & Metadata
const businessName = computed(() => b.value?.title || 'Perez Remodelings')
const category = computed(() => b.value?.category || 'Handyman & Remodeling')
const city = 'Fresno' // Inferred from 559 area code and timezone
const seoTitle = computed(() => `${businessName.value} | ${category.value} in ${city}`)
const seoDesc = computed(() => {
  const categories = safeArray(b.value?.categories).slice(0, 5).join(', ')
  return `Professional ${category.value} in ${city}. Specialized in ${categories}. Quality home improvements and repairs. Call ${b.value?.phone || ''} for a quote.`
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDesc.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

// 3. Schema.org Structured Data
import { defineLocalBusiness, useSchemaOrg } from '#imports'

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      addressLocality: city,
      addressRegion: 'CA',
      addressCountry: 'US'
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: b.value?.phone || undefined,
    image: b.value?.thumbnail || undefined,
  })
])

// 4. Utility Functions
function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

// 5. Reactive State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// 6. Contact Form Logic
const handleContact = () => {
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )

  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'perezremodelings@gmail.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// 7. Data Derived Values
const categories = computed(() => safeArray(b.value?.categories))
const phone = computed(() => cleanString(b.value?.phone))
const hasImages = computed(() => safeArray(b.value?.images).length > 0 || !!b.value?.thumbnail)
const heroImage = "https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&q=80&w=1600"

// Nav Links
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews', hide: !b.value?.review_count },
  { name: 'Contact', href: '#contact' }
].filter(l => !l.hide)

</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink) [--brand:#1e40af] [--brand-dark:#1e3a8a] [--brand-soft:#eff6ff] [--brand-ink:#1e40af]">
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 border border-(--brand) rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" size="sm" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 -mr-2 text-slate-600 hover:text-slate-900 focus:outline-hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl md:hidden">
          <div class="p-4 space-y-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-900">
              {{ link.name }}
            </a>
            <UButton v-if="phone" :to="`tel:${phone}`" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white">
              Call {{ phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[80vh] flex items-center py-16 overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage"
            alt="Handyman performing home remodeling"
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-r from-slate-950/80 via-slate-950/40 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 w-full">
          <div class="max-w-2xl">
            <UBadge v-if="category" class="mb-4 bg-(--brand-soft) text-(--brand-ink) border-none px-3 py-1 text-xs font-bold uppercase tracking-wider">
              {{ category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-white leading-tight text-balance mb-6">
              Expert Home Remodeling & Handyman Services
            </h1>
            <p class="text-lg md:text-xl text-slate-200 mb-8 text-pretty">
              Quality craftsmanship for your home. From drywall and painting to complete interior renovations, we handle every detail with professional care.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 font-bold rounded-lg shadow-lg">
                Get a Free Quote
              </UButton>
              <UButton v-if="phone" :to="`tel:${phone}`" size="xl" variant="outline" class="bg-white/10 hover:bg-white/20 text-white border-white/30 px-8 py-4 font-bold rounded-lg backdrop-blur-sm">
                Call {{ phone }}
              </UButton>
            </div>
            
            <div class="mt-12 flex items-center gap-6">
              <div class="flex flex-col">
                <span class="text-white font-bold text-2xl">10+</span>
                <span class="text-slate-300 text-sm">Services Offered</span>
              </div>
              <div class="w-px h-10 bg-white/20"></div>
              <div class="flex flex-col">
                <span class="text-white font-bold text-2xl">Fresno</span>
                <span class="text-slate-300 text-sm">Service Area</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Quick Info / Highlights -->
      <section class="bg-slate-50 py-12 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-check-circle-2" class="size-8 text-(--brand-ink) mb-3" />
              <h3 class="font-bold text-slate-900">Licensed Professional</h3>
              <p class="text-sm text-slate-500">Experienced contractor</p>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-home" class="size-8 text-(--brand-ink) mb-3" />
              <h3 class="font-bold text-slate-900">Interior Design</h3>
              <p class="text-sm text-slate-500">Personalized spaces</p>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-wrench" class="size-8 text-(--brand-ink) mb-3" />
              <h3 class="font-bold text-slate-900">Full Service</h3>
              <p class="text-sm text-slate-500">From repair to remodel</p>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-clock" class="size-8 text-(--brand-ink) mb-3" />
              <h3 class="font-bold text-slate-900">Timely Delivery</h3>
              <p class="text-sm text-slate-500">Reliable scheduling</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <div class="relative group">
                <div class="absolute -inset-4 bg-(--brand-soft) rounded-2xl transform rotate-3 transition-transform group-hover:rotate-1"></div>
                <img 
                  :src="b?.thumbnail || 'https://images.unsplash.com/photo-1504148455328-4972bbf6d78c?auto=format&fit=crop&q=80&w=800'"
                  alt="Quality workmanship"
                  class="relative rounded-xl shadow-2xl w-full aspect-[4/3] object-cover"
                  loading="lazy"
                  decoding="async"
                />
              </div>
            </div>
            <div class="lg:w-1/2">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">About Perez Remodelings</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Transforming Houses into Homes</h3>
              <div class="space-y-4 text-slate-600 text-lg">
                <p>
                  At Perez Remodelings, we believe that your home should be your sanctuary. With a diverse background in general contracting and interior design, we bring a unique perspective to every project we undertake.
                </p>
                <p>
                  Whether you need a simple fix, a fresh coat of paint, or a complete room renovation, our team is dedicated to providing high-quality workmanship and exceptional service to our neighbors in Fresno and the surrounding areas.
                </p>
                <ul class="space-y-2 mt-6">
                  <li v-for="attr in ['Attention to detail', 'Clean & organized workspace', 'Premium materials', 'Competitive pricing']" :key="attr" class="flex items-center gap-2">
                    <UIcon name="i-lucide-check" class="text-(--brand-ink) size-5 shrink-0" />
                    <span>{{ attr }}</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Our Expertise</h2>
            <h3 class="text-3xl md:text-5xl font-bold mb-6">Comprehensive Home Services</h3>
            <p class="text-slate-400 text-lg">
              We offer a wide range of specialized services to cover all your home improvement needs.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="cat in categories" :key="cat" class="bg-white/5 border border-white/10 p-8 rounded-2xl hover:bg-white/10 transition-colors group">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-hammer" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h4 class="text-xl font-bold mb-3">{{ cat }}</h4>
              <p class="text-slate-400">
                Professional {{ cat.toLowerCase() }} services tailored to your specific requirements and budget.
              </p>
            </div>
          </div>
          
          <div class="mt-16 text-center">
            <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-8">
              Inquire About a Service
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="hasImages" class="py-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Our Work</h2>
              <h3 class="text-3xl font-bold text-slate-900">Project Showcase</h3>
            </div>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div v-if="b?.thumbnail" class="aspect-square overflow-hidden rounded-xl">
              <img :src="b.thumbnail" alt="Remodeling work" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" />
            </div>
            <div v-for="(img, idx) in safeArray(b?.images).slice(0, 7)" :key="idx" class="aspect-square overflow-hidden rounded-xl">
              <img :src="img" alt="Remodeling work" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" />
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Mid Page -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-7xl mx-auto px-4 text-center">
          <h2 class="text-3xl md:text-5xl font-bold text-white mb-8 text-balance">
            Ready to start your next project?
          </h2>
          <p class="text-white/80 text-xl mb-10 max-w-2xl mx-auto">
            Contact us today for a free, no-obligation consultation and estimate.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton href="#contact" size="xl" class="bg-white text-(--brand-ink) hover:bg-slate-100 font-bold px-10 py-4">
              Get Started
            </UButton>
            <UButton v-if="phone" :to="`tel:${phone}`" size="xl" variant="outline" class="text-white border-white/30 hover:bg-white/10 font-bold px-10 py-4">
              Call {{ phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Info -->
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Contact Us</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8 text-pretty">Let's Discuss Your Project</h3>
              
              <div class="space-y-8">
                <div v-if="phone" class="flex gap-4">
                  <div class="size-12 rounded-full bg-white shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-500 uppercase tracking-wide font-bold">Call Us</p>
                    <a :href="`tel:${phone}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 rounded-full bg-white shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-500 uppercase tracking-wide font-bold">Service Area</p>
                    <p class="text-xl font-bold text-slate-900">{{ city }}, California</p>
                  </div>
                </div>

                <div class="p-8 bg-white rounded-2xl shadow-sm border border-slate-100">
                  <h4 class="font-bold text-slate-900 mb-4 flex items-center gap-2">
                    <UIcon name="i-lucide-clock" class="text-(--brand-ink)" />
                    Business Hours
                  </h4>
                  <ul class="space-y-2 text-slate-600">
                    <li v-for="day in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']" :key="day" class="flex justify-between items-center py-1 border-b border-slate-50 last:border-0" :class="{ 'text-(--brand-ink) font-bold': todayDay === day }">
                      <span>{{ day }}</span>
                      <span>{{ b?.open_hours?.[day] || 'By Appointment' }}</span>
                    </li>
                  </ul>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-slate-100">
              <form v-if="formStatus !== 'success'" @submit.prevent="handleContact" class="space-y-6">
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      v-model="contactForm.name"
                      type="text" id="name" required
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                      placeholder="John Doe"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      v-model="contactForm.email"
                      type="email" id="email" required
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="tel" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    v-model="contactForm.phone"
                    type="tel" id="tel"
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                    placeholder="(559) 000-0000"
                  />
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Project Details *</label>
                  <textarea 
                    v-model="contactForm.message"
                    id="message" required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"
                    placeholder="Tell us about your remodeling needs..."
                  ></textarea>
                </div>

                <p class="text-xs text-slate-500 italic">
                  This form opens your email app with your message ready to send.
                </p>

                <UButton 
                  type="submit" 
                  block size="xl" 
                  :disabled="formStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-md transition-transform active:scale-[0.98]"
                >
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin mr-2" />
                  Send Project Inquiry
                </UButton>
              </form>

              <!-- Success State -->
              <div v-else class="text-center py-12 space-y-6" aria-live="polite">
                <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check-circle" class="size-12" />
                </div>
                <h4 class="text-2xl font-bold text-slate-900">Email Ready to Send!</h4>
                <p class="text-slate-600 text-lg max-w-sm mx-auto">
                  Your email application should have opened. If it did not, please contact us directly at <br>
                  <a :href="`mailto:${b?.emails?.[0] || 'perezremodelings@gmail.com'}`" class="text-(--brand-ink) font-bold underline">{{ b?.emails?.[0] || 'perezremodelings@gmail.com' }}</a>
                </p>
                <UButton @click="formStatus = 'idle'" variant="soft" class="text-slate-500 font-bold">
                  Back to Form
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Section -->
      <section v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="h-[400px] w-full bg-slate-100 grayscale hover:grayscale-0 transition-all duration-700">
        <iframe
          width="100%"
          height="100%"
          frameborder="0"
          style="border:0"
          :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.latitude},${b.longitude || b.longtitude}&zoom=14`"
          loading="lazy"
          allowfullscreen
        ></iframe>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white py-16">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="lg:col-span-1">
            <h4 class="text-xl font-bold mb-6">{{ businessName }}</h4>
            <p class="text-slate-400 mb-6 leading-relaxed">
              Professional remodeling and handyman services in {{ city }}, CA. Dedicated to quality, reliability, and beautiful home transformations.
            </p>
            <div v-if="phone" class="flex items-center gap-3 text-slate-300">
              <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
              <a :href="`tel:${phone}`" class="hover:text-white">{{ phone }}</a>
            </div>
          </div>

          <div>
            <h5 class="font-bold text-sm uppercase tracking-widest text-slate-500 mb-6">Navigation</h5>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-400 hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div class="lg:col-span-2">
            <h5 class="font-bold text-sm uppercase tracking-widest text-slate-500 mb-6">Expertise</h5>
            <div class="flex flex-wrap gap-2">
              <UBadge v-for="cat in categories" :key="cat" variant="outline" class="border-white/10 text-slate-400 rounded-full px-3 py-1">
                {{ cat }}
              </UBadge>
            </div>
          </div>
        </div>

        <div class="pt-12 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-sm">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-6 text-sm text-slate-500">
            <span>Handyman Services Fresno, CA</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 p-3 z-50 shadow-[0_-4px_20px_rgba(0,0,0,0.1)] pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-(--brand) text-white font-bold py-3 rounded-xl justify-center">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </UButton>
        <UButton href="#contact" size="xl" variant="soft" class="bg-(--brand-soft) text-(--brand-ink) font-bold py-3 rounded-xl justify-center">
          <UIcon name="i-lucide-mail" class="size-5" />
          Inquire
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom theme variables and smooth scroll offsets */
:root {
  scroll-behavior: smooth;
}

.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Ensure focus states are always visible */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 4px;
}

/* Mobile tap highlights */
button, a {
  -webkit-tap-highlight-color: transparent;
}

/* Aspect ratio utility for older browsers if needed */
.aspect-square {
  aspect-ratio: 1 / 1;
}

.aspect-\[4\/3\] {
  aspect-ratio: 4 / 3;
}
</style>
