<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
const clean = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const hasContent = (val: unknown) => clean(val).length > 0 && clean(val).toLowerCase() !== 'n/a'
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? val as T[] : [])

// Derived Data
const businessName = computed(() => b.value?.title || 'National Law Associates')
const category = computed(() => b.value?.category || 'Law Firm')
const city = computed(() => b.value?.complete_address?.city || 'Lahore')
const fullAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city, addr.postal_code, addr.country]
    .filter(Boolean)
    .join(', ')
})

// SEO
useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Professional legal services at ${businessName.value}. Providing expert legal counsel in ${city.value}. Contact us for your legal needs.`,
  ogTitle: `${businessName.value} | ${category.value}`,
  ogDescription: `Professional legal services in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// UI State
const mobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via website`)
  const body = encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage: ${contactForm.value.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@nationallawassociates.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold text-slate-900 tracking-tight">{{ businessName }}</div>
        
        <div class="hidden md:flex gap-8 items-center font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="px-5 py-2.5 bg-(--brand) text-white rounded-md hover:bg-(--brand-dark) transition">Contact Us</a>
        </div>

        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-expanded="false" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Hero -->
    <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 md:py-32 grid md:grid-cols-2 gap-12 items-center">
      <div>
        <h1 class="text-5xl md:text-6xl font-extrabold text-slate-950 tracking-tight mb-6">Expert Legal Counsel in {{ city }}</h1>
        <p class="text-xl text-slate-600 mb-8 leading-relaxed">Providing professional legal services tailored to your needs. Trust our experience to navigate complex legal landscapes.</p>
        <div class="flex gap-4">
          <a href="#contact" class="px-8 py-4 bg-(--brand) text-white rounded-md font-semibold hover:bg-(--brand-dark) transition">Book Consultation</a>
          <a :href="`tel:${b?.phone}`" class="px-8 py-4 bg-slate-100 text-slate-900 rounded-md font-semibold hover:bg-slate-200 transition">Call Now</a>
        </div>
      </div>
      <div class="bg-slate-100 aspect-[4/3] rounded-2xl overflow-hidden shadow-xl">
        <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="businessName" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
      </div>
    </section>

    <!-- About -->
    <section id="about" class="bg-(--brand-soft) py-24">
      <div class="max-w-4xl mx-auto px-4 text-center">
        <h2 class="text-3xl font-bold mb-8">Professional Representation</h2>
        <p class="text-lg text-slate-700 mb-6 leading-relaxed">Located in the heart of {{ city }}, National Law Associates is committed to providing top-tier legal support. Our team brings years of expertise to assist clients with complex legal matters, ensuring your rights are protected with diligence and precision.</p>
        <p class="text-lg text-slate-700 leading-relaxed">We pride ourselves on our client-focused approach, clear communication, and unwavering commitment to achieving favorable results. Whether you are seeking criminal defense or corporate consultation, we are here to guide you.</p>
      </div>
    </section>

    <!-- Highlights -->
    <section class="max-w-7xl mx-auto px-4 py-16 grid grid-cols-2 md:grid-cols-4 gap-8">
      <div class="text-center">
        <div class="text-4xl font-bold mb-2">{{ b?.review_rating || '5.0' }}</div>
        <div class="text-slate-600">Client Rating</div>
      </div>
      <div class="text-center">
        <div class="text-4xl font-bold mb-2">{{ b?.review_count || 0 }}</div>
        <div class="text-slate-600">Verified Reviews</div>
      </div>
      <div class="text-center">
        <div class="text-4xl font-bold mb-2">Law Firm</div>
        <div class="text-slate-600">Category</div>
      </div>
      <div class="text-center">
        <div class="text-4xl font-bold mb-2">Lahore</div>
        <div class="text-slate-600">Located in</div>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="py-24 max-w-7xl mx-auto px-4">
      <h2 class="text-3xl font-bold mb-12 text-center">Selected Client Reviews</h2>
      <div class="grid md:grid-cols-3 gap-8">
        <div v-for="rev in safeArray(b?.user_reviews).slice(0, 3)" :key="rev.review_id" class="p-6 border border-slate-200 rounded-xl hover:shadow-md transition">
          <div class="flex items-center gap-4 mb-4">
            <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
            <div>
              <div class="font-semibold">{{ rev.Name }}</div>
              <div class="flex text-(--brand)">
                <UIcon v-for="i in rev.Rating" :key="i" name="i-lucide-star" class="size-4" />
              </div>
            </div>
          </div>
          <p class="text-slate-600 italic">"{{ rev.text_original || rev.Description }}"</p>
        </div>
      </div>
    </section>

    <!-- Contact Form -->
    <section id="contact" class="py-24 bg-slate-50">
      <div class="max-w-3xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8 text-center">Get in Touch</h2>
        <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
          <div class="grid md:grid-cols-2 gap-6 mb-6">
            <div>
              <label class="block text-sm font-medium mb-2" for="name">Name</label>
              <input v-model="contactForm.name" id="name" required class="w-full p-3 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-2" for="email">Email</label>
              <input v-model="contactForm.email" id="email" type="email" required class="w-full p-3 border rounded-md" />
            </div>
          </div>
          <div class="mb-6">
            <label class="block text-sm font-medium mb-2" for="message">Message</label>
            <textarea v-model="contactForm.message" id="message" required rows="4" class="w-full p-3 border rounded-md"></textarea>
          </div>
          <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
          <button type="submit" class="w-full py-4 bg-(--brand) text-white rounded-md font-bold">Send Enquiry</button>
          <p class="text-xs text-slate-500 mt-4 text-center">This form opens your email app with your message ready to send.</p>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 bg-slate-900 text-slate-400">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <div class="font-bold text-white text-lg mb-4">{{ businessName }}</div>
        <p class="mb-8">Professional legal associates dedicated to serving the {{ city }} community.</p>
        <p class="text-sm">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-slate-200 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 flex justify-center items-center py-3 bg-(--brand) text-white rounded-lg font-bold">Call</a>
      <a :href="b?.link || '#'" class="flex-1 flex justify-center items-center py-3 bg-slate-100 text-slate-900 rounded-lg font-bold">Directions</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
