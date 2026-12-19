<script setup lang="ts">
/**
 * PEREZ REMODELINGS - Professional Home Improvement & Handyman Services
 * Built for Nuxt 4 / Vue 3 / Tailwind CSS v4
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || null)

// Helpers
const cleanString = (val: any) => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
const safeArray = (val: any) => Array.isArray(val) ? val : []
const isFiniteNum = (val: any) => typeof val === 'number' && Number.isFinite(val)

// Business Facts
const businessName = computed(() => b.value?.title || 'Perez Remodelings')
const phone = computed(() => b.value?.phone || '')
const phoneRaw = computed(() => phone.value.replace(/\D/g, ''))
const categories = computed(() => safeArray(b.value?.categories))
const primaryCategory = computed(() => b.value?.category || 'Handyman Services')
const hasCoordinates = computed(() => isFiniteNum(b.value?.latitude) && isFiniteNum(b.value?.longitude || b.value?.longtitude))
const lat = computed(() => b.value?.latitude)
const lng = computed(() => b.value?.longitude || b.value?.longtitude)

// 2. SEO & Meta
const description = computed(() => {
  const cats = categories.value.slice(0, 5).join(', ')
  return `Professional ${primaryCategory.value} in the Fresno area specializing in ${cats}. Quality home remodeling, repairs, and maintenance.`
})

useSeoMeta({
  title: `${businessName.value} | ${primaryCategory.value}`,
  description: description.value,
  ogTitle: `${businessName.value} | Professional Remodeling`,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value} | Professional Remodeling`,
  twitterDescription: description.value
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// 3. Mandatory OG Images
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

// 4. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    image: b.value?.thumbnail || undefined,
    telephone: phone.value || undefined,
    priceRange: '$$',
    address: {
      addressLocality: 'Fresno',
      addressRegion: 'CA',
      addressCountry: 'US'
    },
    geo: hasCoordinates.value ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined
  })
])

// 5. Reactive UI State
const isMenuOpen = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const todayWeekday = ref<string | null>(null)

const form = reactive({
  name: '',
  email: '',
  tel: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayWeekday.value = days[new Date().getDay()]
})

// 6. Navigation
const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Projects', to: '#gallery', condition: () => b.value?.thumbnail || b.value?.images?.length },
  { label: 'FAQ', to: '#faq' },
  { label: 'Contact', to: '#contact' }
].filter(link => link.condition ? link.condition() : true)

// 7. Handlers
const handleContact = () => {
  if (form.website) {
    contactStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.tel || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'perezremodelings@gmail.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 1000)
}

const closeMenu = () => { isMenuOpen.value = false }

// Page Meta
definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-screen font-sans text-slate-900 bg-white selection:bg-blue-100"
    style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 border border-slate-200 shadow-lg rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center shrink-0">
            <UIcon name="i-lucide-hammer" class="text-white size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <a :href="`tel:${phoneRaw}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-full text-sm font-semibold transition-all shadow-sm hover:shadow-md active:scale-95">
            Call Now
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors"
                aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full px-4 py-6 shadow-xl">
          <div class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="closeMenu"
               class="text-lg font-medium text-slate-700 hover:text-(--brand) py-2">
              {{ link.label }}
            </a>
            <hr class="border-slate-100" />
            <a :href="`tel:${phoneRaw}`" class="bg-(--brand) text-white text-center py-4 rounded-xl font-bold shadow-lg">
              Call Now: {{ phone }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center gap-12 lg:gap-20">
          <div class="flex-1 text-center md:text-left">
            <UBadge color="blue" variant="soft" class="mb-6 px-3 py-1 text-sm font-semibold uppercase tracking-wider">
              Expert Home Remodeling
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-black text-slate-900 tracking-tight leading-[1.1] mb-6 text-balance">
              Quality Craftsmanship for Your <span class="text-(--brand-ink)">Dream Home</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 leading-relaxed max-w-2xl text-pretty">
              Perez Remodelings provides professional {{ primaryCategory.toLowerCase() }} and home renovation services. 
              From precision tile work to full-scale interior transformations, we bring reliability and expertise to every project in Fresno and beyond.
            </p>
            <div class="flex flex-col sm:flex-row items-center gap-4 justify-center md:justify-start">
              <a href="#contact" class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl font-bold text-lg transition-all shadow-xl hover:shadow-(--brand)/25 flex items-center justify-center gap-2">
                Get a Free Estimate
                <UIcon name="i-lucide-arrow-right" class="size-5" />
              </a>
              <a :href="`tel:${phoneRaw}`" class="w-full sm:w-auto bg-white border-2 border-slate-200 hover:border-(--brand) px-8 py-4 rounded-xl font-bold text-lg text-slate-700 hover:text-(--brand) transition-all flex items-center justify-center gap-2">
                <UIcon name="i-lucide-phone" class="size-5" />
                {{ phone }}
              </a>
            </div>
          </div>
          
          <div class="flex-1 w-full relative">
            <div class="aspect-[4/5] md:aspect-square rounded-3xl overflow-hidden shadow-2xl relative z-10">
              <img v-if="b?.thumbnail" 
                   :src="b.thumbnail" 
                   :alt="`${businessName} project showcase`"
                   class="w-full h-full object-cover"
                   fetchpriority="high"
                   loading="eager"
                   referrerpolicy="no-referrer"
                   @error="(e: any) => e.target.style.display='none'" />
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center text-slate-300">
                <UIcon name="i-lucide-image" class="size-20" />
              </div>
            </div>
            <!-- Decorative Elements -->
            <div class="absolute -top-6 -right-6 size-32 bg-(--brand-soft) rounded-full -z-0 opacity-50 blur-3xl"></div>
            <div class="absolute -bottom-10 -left-10 size-64 bg-amber-100 rounded-full -z-0 opacity-40 blur-3xl"></div>
          </div>
        </div>
      </section>

      <!-- Highlights Grid -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-check-circle" class="size-6" />
              </div>
              <div>
                <p class="text-sm text-slate-500 font-medium">Quality</p>
                <p class="font-bold text-slate-900">Guaranteed</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-sm text-slate-500 font-medium">Service Area</p>
                <p class="font-bold text-slate-900">Fresno, CA</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-tool" class="size-6" />
              </div>
              <div>
                <p class="text-sm text-slate-500 font-medium">Categories</p>
                <p class="font-bold text-slate-900">Multi-Specialist</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <p class="text-sm text-slate-500 font-medium">Response</p>
                <p class="font-bold text-slate-900">Quick Estimates</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 tracking-tight">Your Trusted Local <span class="text-(--brand-ink)">Remodeling Expert</span></h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                At {{ businessName }}, we understand that your home is your most valuable asset. That's why we approach every project—large or small—with the same level of dedication, precision, and professional integrity. 
              </p>
              <p class="text-lg text-slate-600 leading-relaxed">
                Whether you're looking to refresh your interior with a professional paint job, update your flooring with hardwood or tile, or ensure your home is protected with expert roofing, our team is equipped to deliver exceptional results that exceed expectations.
              </p>
              <div class="grid grid-cols-2 gap-4 pt-4">
                <div class="p-4 bg-(--brand-soft) rounded-2xl border border-(--brand)/10">
                  <p class="text-2xl font-black text-(--brand-ink)">10+</p>
                  <p class="text-sm font-semibold text-slate-600">Services Provided</p>
                </div>
                <div class="p-4 bg-amber-50 rounded-2xl border border-amber-200/50">
                  <p class="text-2xl font-black text-amber-600">100%</p>
                  <p class="text-sm font-semibold text-slate-600">Reliable Service</p>
                </div>
              </div>
            </div>
            <div class="bg-slate-100 rounded-3xl p-8 lg:p-12 border border-slate-200">
              <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                <UIcon name="i-lucide-shield-check" class="text-(--brand-ink)" />
                Core Values
              </h3>
              <ul class="space-y-6">
                <li class="flex gap-4">
                  <div class="size-8 rounded-full bg-(--brand-ink) text-white flex items-center justify-center shrink-0 font-bold">1</div>
                  <div>
                    <h4 class="font-bold text-slate-900">Attention to Detail</h4>
                    <p class="text-slate-600 text-sm">We believe that the smallest details make the biggest difference in home remodeling.</p>
                  </div>
                </li>
                <li class="flex gap-4">
                  <div class="size-8 rounded-full bg-(--brand-ink) text-white flex items-center justify-center shrink-0 font-bold">2</div>
                  <div>
                    <h4 class="font-bold text-slate-900">Honest Pricing</h4>
                    <p class="text-slate-600 text-sm">Transparent estimates and fair competitive pricing for all renovation work.</p>
                  </div>
                </li>
                <li class="flex gap-4">
                  <div class="size-8 rounded-full bg-(--brand-ink) text-white flex items-center justify-center shrink-0 font-bold">3</div>
                  <div>
                    <h4 class="font-bold text-slate-900">Local Expertise</h4>
                    <p class="text-slate-600 text-sm">Proudly serving the Central Valley community with specialized local knowledge.</p>
                  </div>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Grid -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-5xl font-bold mb-6 tracking-tight">Our Professional Services</h2>
            <p class="text-slate-400 max-w-2xl mx-auto text-lg">
              We offer a comprehensive range of home improvement solutions tailored to your specific needs and budget.
            </p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(cat, idx) in categories" :key="idx" 
                 class="group p-8 bg-slate-800/50 rounded-3xl border border-slate-700 hover:border-(--brand) transition-all hover:-translate-y-1">
              <div class="size-12 bg-slate-700 group-hover:bg-(--brand) rounded-xl flex items-center justify-center mb-6 transition-colors">
                <UIcon name="i-lucide-wrench" class="size-6 text-slate-300 group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ cat }}</h3>
              <p class="text-slate-400 text-sm leading-relaxed">
                Expert {{ cat.toLowerCase() }} focused on durability and aesthetic excellence. We use high-quality materials to ensure lasting results for your home.
              </p>
            </div>
          </div>

          <div class="mt-16 text-center">
            <p class="text-slate-500 italic mb-8">Need something specific that isn't listed?</p>
            <a href="#contact" class="inline-flex items-center gap-2 text-white hover:text-(--brand-soft) font-bold text-lg border-b-2 border-white/20 pb-1 hover:border-(--brand-soft) transition-all">
              Inquire About Custom Projects
              <UIcon name="i-lucide-chevron-right" />
            </a>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 relative bg-(--brand) overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <div class="absolute top-0 left-0 w-full h-full bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:20px_20px]"></div>
        </div>
        <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
          <h2 class="text-3xl md:text-5xl font-bold text-white mb-8 tracking-tight">Ready to start your next project?</h2>
          <p class="text-blue-100 text-xl mb-12">Get in touch today for a professional consultation and free estimate.</p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-6">
            <a :href="`tel:${phoneRaw}`" class="w-full sm:w-auto bg-white text-(--brand) px-10 py-5 rounded-2xl font-black text-xl shadow-2xl hover:bg-blue-50 transition-all active:scale-95 flex items-center justify-center gap-3">
              <UIcon name="i-lucide-phone-call" />
              Call Now
            </a>
            <a href="#contact" class="w-full sm:w-auto border-2 border-white/30 text-white px-10 py-5 rounded-2xl font-black text-xl hover:bg-white/10 transition-all flex items-center justify-center">
              Message Us
            </a>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-slate-600">Common questions about our services and process.</p>
          </div>
          
          <div class="space-y-4">
            <details class="group border border-slate-200 rounded-2xl overflow-hidden [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer bg-white hover:bg-slate-50 transition-colors">
                <span class="font-bold text-slate-900">What services do you specialize in?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed">
                We specialize in a wide array of remodeling services including {{ categories.join(', ').toLowerCase() }}. Whether it's a minor repair or a significant renovation, we have the skills to handle it.
              </div>
            </details>

            <details class="group border border-slate-200 rounded-2xl overflow-hidden [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer bg-white hover:bg-slate-50 transition-colors">
                <span class="font-bold text-slate-900">Do you offer free estimates?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed">
                Yes! We provide professional estimates for all projects. Give us a call at {{ phone }} to discuss your project requirements.
              </div>
            </details>

            <details class="group border border-slate-200 rounded-2xl overflow-hidden [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer bg-white hover:bg-slate-50 transition-colors">
                <span class="font-bold text-slate-900">What areas do you serve?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed">
                We are based in the Central Valley area and primarily serve clients in Fresno and surrounding neighborhoods.
              </div>
            </details>

            <details class="group border border-slate-200 rounded-2xl overflow-hidden [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer bg-white hover:bg-slate-50 transition-colors">
                <span class="font-bold text-slate-900">What are your payment methods?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed">
                Please contact us directly to discuss payment options and project financing details.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Map & Contact Info -->
      <section v-if="hasCoordinates" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-3xl overflow-hidden shadow-xl border border-slate-200 grid md:grid-cols-3">
            <div class="p-10 bg-slate-900 text-white flex flex-col justify-between">
              <div>
                <h3 class="text-2xl font-bold mb-8 tracking-tight">Location & Reach</h3>
                <div class="space-y-8">
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-soft) shrink-0" />
                    <div>
                      <p class="font-bold mb-1">Service Area</p>
                      <p class="text-slate-400 text-sm">Fresno, CA and Central Valley</p>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-soft) shrink-0" />
                    <div>
                      <p class="font-bold mb-1">Phone Number</p>
                      <a :href="`tel:${phoneRaw}`" class="text-slate-400 hover:text-white transition-colors">{{ phone }}</a>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand-soft) shrink-0" />
                    <div>
                      <p class="font-bold mb-1">Business Hours</p>
                      <p class="text-slate-400 text-sm">Contact for availability</p>
                    </div>
                  </div>
                </div>
              </div>
              
              <div class="pt-8 border-t border-slate-800">
                <a :href="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`" 
                   target="_blank" rel="noopener noreferrer"
                   class="inline-flex items-center gap-2 text-(--brand-soft) font-bold hover:underline">
                  Get Directions
                  <UIcon name="i-lucide-external-link" />
                </a>
              </div>
            </div>
            
            <div class="md:col-span-2 h-[400px] md:h-auto min-h-[400px]">
              <iframe
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps?q=${lat},${lng}&hl=en&z=14&output=embed`"
                allowfullscreen
                loading="lazy">
              </iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 scroll-mt-24 relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-4xl mx-auto">
            <div class="bg-white rounded-4xl p-8 md:p-16 border border-slate-200 shadow-2xl">
              <div class="text-center mb-12">
                <h2 class="text-3xl md:text-5xl font-black text-slate-900 mb-4">Send a Message</h2>
                <p class="text-slate-600 text-lg">Tell us about your project and we'll get back to you soon.</p>
              </div>

              <form v-if="contactStatus !== 'success'" @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input v-model="form.website" id="website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-bold text-slate-700">Your Name *</label>
                    <input v-model="form.name" type="text" id="name" required maxlength="100"
                           class="w-full px-5 py-4 bg-slate-50 border-2 border-slate-100 rounded-xl focus:border-(--brand) focus:bg-white outline-hidden transition-all placeholder:text-slate-400"
                           placeholder="Full Name" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-slate-700">Email Address *</label>
                    <input v-model="form.email" type="email" id="email" required maxlength="254"
                           class="w-full px-5 py-4 bg-slate-50 border-2 border-slate-100 rounded-xl focus:border-(--brand) focus:bg-white outline-hidden transition-all placeholder:text-slate-400"
                           placeholder="your@email.com" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="tel" class="block text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input v-model="form.tel" type="tel" id="tel" maxlength="30"
                         class="w-full px-5 py-4 bg-slate-50 border-2 border-slate-100 rounded-xl focus:border-(--brand) focus:bg-white outline-hidden transition-all placeholder:text-slate-400"
                         placeholder="(555) 000-0000" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-slate-700">Tell us about your project *</label>
                  <textarea v-model="form.message" id="message" required rows="5" maxlength="2000"
                            class="w-full px-5 py-4 bg-slate-50 border-2 border-slate-100 rounded-xl focus:border-(--brand) focus:bg-white outline-hidden transition-all placeholder:text-slate-400"
                            placeholder="Describe what you're looking for..."></textarea>
                </div>

                <div class="pt-4">
                  <button type="submit" :disabled="contactStatus === 'sending'"
                          class="w-full bg-(--brand) hover:bg-(--brand-dark) disabled:bg-slate-400 text-white py-5 rounded-2xl font-black text-xl transition-all shadow-xl hover:shadow-(--brand)/30 flex items-center justify-center gap-3 active:scale-[0.98]">
                    <UIcon v-if="contactStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin" />
                    <span>Send Message</span>
                  </button>
                  <p class="mt-4 text-center text-sm text-slate-500">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>

              <!-- Success Feedback -->
              <div v-else class="text-center py-12 space-y-6">
                <div class="size-24 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-8 animate-bounce">
                  <UIcon name="i-lucide-check" class="size-12" />
                </div>
                <h3 class="text-3xl font-bold text-slate-900">Email App Opened!</h3>
                <p class="text-slate-600 text-lg max-w-md mx-auto">
                  Your default email application should have opened. Please click "Send" to finish sending your message to us.
                </p>
                <div class="pt-6">
                  <button @click="contactStatus = 'idle'" class="text-(--brand) font-bold hover:underline">
                    Send another message
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-hammer" class="text-white size-5" />
              </div>
              <span class="text-2xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 max-w-md leading-relaxed mb-8">
              Professional remodeling and handyman services dedicated to improving homes across the Fresno area. Reliable, skilled, and detail-oriented.
            </p>
            <div class="flex gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" 
                 class="size-10 rounded-full bg-slate-800 flex items-center justify-center hover:bg-(--brand) transition-colors"
                 aria-label="Google Maps">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <h4 class="text-lg font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-slate-400 hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-lg font-bold mb-6">Contact</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3 text-slate-400">
                <UIcon name="i-lucide-phone" class="size-5 mt-0.5 shrink-0" />
                <a :href="`tel:${phoneRaw}`" class="hover:text-white transition-colors">{{ phone }}</a>
              </li>
              <li class="flex items-start gap-3 text-slate-400">
                <UIcon name="i-lucide-map-pin" class="size-5 mt-0.5 shrink-0" />
                <span>Serving Fresno, CA & Surrounding Areas</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <p>Quality Home Remodeling</p>
            <p>Professional Handyman</p>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="phone" class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] z-[60] flex gap-4">
      <a :href="`tel:${phoneRaw}`" 
         class="flex-1 bg-(--brand) text-white py-4 rounded-xl font-bold flex items-center justify-center gap-2 shadow-lg">
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Now
      </a>
      <a v-if="hasCoordinates" :href="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`"
         class="flex-1 bg-slate-100 text-slate-900 py-4 rounded-xl font-bold flex items-center justify-center gap-2 border border-slate-200">
        <UIcon name="i-lucide-navigation" class="size-5" />
        Directions
      </a>
    </div>
  </div>
</template>

<style>
/* Custom Layout Fixes */
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Ensure no horizontal overflow */
html, body {
  overflow-x: hidden;
}

/* Custom Scroll Margin for Navigation */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Smooth Focus Rings */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 4px;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>

</template>
