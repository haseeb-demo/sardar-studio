<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Sardar Studio",
  category: "Event planner",
  categories: ["Event planner", "Photography service", "Video production service", "Wedding photographer"],
  address: "Mein, British Homes Markeet, Islamabad, 46000, Pakistan",
  phone: "+92 333 5745722",
  review_count: 25,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 1, "5": 24 },
  latitude: 33.6191187,
  longitude: 72.9954979,
  place_id: "ChIJu3RP23yV3zgRRHyPmkYEHPU",
  link: "https://www.google.com/maps/place/Sardar+Studio/data=!4m7!3m6!1s0x38df957cdb4f74bb:0xf51c04469a8f7c44!8m2!3d33.6191187!4d72.9954979!16s%2Fg%2F11f7821ff4!19sChIJu3RP23yV3zgRRHyPmkYEHPU?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcrE0z2LVW-SHr5eYIgM-Z6q5m8LXyCBbHfUzzzNctELynavbEyD2Kxfu5x5XfvGDFHH1FvPjKgFFo2yYBZN1fIiTZIvcAuxUKaAuAU1aUiZs5roPZ0BFRZdT0_v5aVyq0LiLeV5Q=w1200-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    Friday: ["9 PM–10:25 PM"],
    Monday: ["9 PM–10:25 PM"],
    Saturday: ["11:30 AM–10 PM"],
    Sunday: ["7:30 AM–10 PM"],
    Thursday: ["9 PM–10:25 PM"],
    Tuesday: ["9 PM–10:25 PM"],
    Wednesday: ["9 PM–10:25 PM"]
  },
  about: [
    { name: "Wheelchair accessible entrance", enabled: true },
    { name: "Wheelchair accessible parking lot", enabled: true }
  ],
  user_reviews: [
    { Name: "Kais Bangash", Rating: 5, text_original: "Excellent graphics and video editor.", published_at: "2026-08-29T18:36:19.542713Z" },
    { Name: "Adnan Ali Gondal", Rating: 5, text_original: "Best photography at all", published_at: "2026-09-02T14:44:22.080307Z" },
    { Name: "Fazal Ghafoor", Rating: 4, text_original: "Best photo grapher and good experience", published_at: "2024-05-21T05:55:57.444983Z" },
    { Name: "Attii Movies", Rating: 5, text_original: "It's too good", published_at: "2024-12-09T04:43:01.099816Z" },
    { Name: "༺ⲘɄجɌƗⲘ༻", Rating: 5, text_original: "Great work", published_at: "2025-03-02T16:37:54.333131Z" }
  ]
}

const theme = {
  brand: '#0ea5e9', // Sky blue for a professional photography studio
  brandDark: '#0284c7',
  brandSoft: '#f0f9ff',
  brandInk: '#0369a1'
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Sardar Studio in Islamabad offers professional photography, video production, and event planning services. 5-star rated event and wedding photographers.`
})

useHead({ htmlAttrs: { lang: 'en', class: 'scroll-smooth' } })

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const todayHighlight = ref('')

onMounted(() => {
  const day = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  todayHighlight.value = day
})

const sections = [
  { id: 'about', label: 'About' },
  { id: 'services', label: 'Services' },
  { id: 'reviews', label: 'Reviews' },
  { id: 'contact', label: 'Contact' }
]

const formatRating = (val: number) => Math.round(val * 10) / 10
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900" :style="{ '--brand': theme.brand, '--brand-dark': theme.brandDark, '--brand-soft': theme.brandSoft, '--brand-ink': theme.brandInk }">
    <a href="#main" class="sr-only focus:not-sr-only fixed top-4 left-4 z-50 bg-(--brand) text-white px-4 py-2">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-zinc-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <span class="font-bold text-xl tracking-tight">{{ business.title }}</span>
        <div class="hidden md:flex items-center gap-6">
          <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink)">{{ s.label }}</a>
          <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="px-4 py-2 bg-(--brand) text-white rounded-md text-sm font-semibold hover:bg-(--brand-dark) transition-colors">Call Now</a>
        </div>
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden border-t border-zinc-100 bg-white p-4 flex flex-col gap-4">
        <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="text-lg font-medium" @click="isMenuOpen = false">{{ s.label }}</a>
      </div>
    </header>

    <main id="main">
      <section class="relative py-16 sm:py-24 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-4xl sm:text-5xl font-bold text-zinc-950 tracking-tight leading-tight">{{ business.title }}</h1>
            <p class="mt-6 text-xl text-zinc-700 leading-relaxed">Professional photography, video production, and event planning services in Islamabad. Creating timeless memories with a 5-star touch.</p>
            <div class="mt-8 flex flex-wrap gap-4">
              <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="px-8 py-3 bg-(--brand) text-white rounded-lg font-semibold hover:bg-(--brand-dark) transition-colors">Call {{ business.phone }}</a>
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="px-8 py-3 border border-zinc-300 rounded-lg font-semibold hover:bg-zinc-50 transition-colors">Get Directions</a>
            </div>
            <div class="mt-8 flex items-center gap-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" />
              </div>
              <span class="font-semibold">{{ formatRating(business.review_rating) }}</span>
              <span class="text-zinc-500">· {{ business.review_count }} reviews</span>
            </div>
          </div>
          <div class="h-96 md:h-[500px] bg-zinc-200 rounded-2xl overflow-hidden shadow-lg">
            <img :src="business.thumbnail" :alt="`${business.title} – ${business.category}`" class="w-full h-full object-cover" loading="eager" fetchpriority="high" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <section id="about" class="py-16 scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold">About Us</h2>
          <p class="mt-6 text-lg text-zinc-700">Sardar Studio is a premier photography and event planning service in Islamabad. We specialize in capturing life's most precious moments with an artistic and professional approach. From high-quality video production to complete event coverage, our team ensures excellence in every shot.</p>
          <ul class="mt-8 flex flex-wrap justify-center gap-4">
            <li v-for="attr in business.about[0].options" :key="attr.name" class="px-4 py-2 bg-zinc-100 rounded-full text-sm font-medium flex items-center gap-2">
              <UIcon name="i-lucide-check" class="text-(--brand-ink)" />
              {{ attr.name }}
            </li>
          </ul>
        </div>
      </section>

      <section id="services" class="py-16 bg-zinc-50 scroll-mt-24">
        <div class="max-w-5xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-center">Our Services</h2>
          <div class="mt-12 grid sm:grid-cols-2 gap-8">
            <div v-for="cat in business.categories" :key="cat" class="bg-white p-6 rounded-xl border border-zinc-100 shadow-sm">
              <div class="size-12 rounded-lg bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mb-4">
                <UIcon name="i-lucide-camera" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold">{{ cat }}</h3>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-16 scroll-mt-24">
        <div class="max-w-5xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-center">Selected Reviews</h2>
          <div class="mt-12 grid md:grid-cols-2 gap-8">
            <div v-for="rev in business.user_reviews" :key="rev.published_at" class="bg-white p-6 rounded-xl border border-zinc-100">
              <div class="flex items-center gap-4 mb-4">
                <div class="size-10 rounded-full bg-zinc-200 flex items-center justify-center font-bold text-sm">
                  {{ rev.Name.charAt(0) }}
                </div>
                <div>
                  <p class="font-semibold">{{ rev.Name }}</p>
                  <p class="text-xs text-zinc-500">{{ new Date(rev.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) }}</p>
                </div>
              </div>
              <p class="text-zinc-700 whitespace-pre-line leading-relaxed italic">"{{ rev.text_original }}"</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-16 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold">Contact Us</h2>
          <div class="mt-12 space-y-6">
            <div class="flex flex-col items-center gap-2">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
              <p>{{ business.address }}</p>
            </div>
            <div class="flex flex-col items-center gap-2">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
              <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="font-semibold hover:text-(--brand-ink)">{{ business.phone }}</a>
            </div>
          </div>
          <div class="mt-12 h-64 w-full rounded-xl overflow-hidden shadow-md">
            <iframe
              :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
              class="w-full h-full border-0"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              :title="`Map showing ${business.title}`"
            />
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-zinc-950 text-zinc-400 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="text-white font-bold mb-4">{{ business.title }}</p>
        <p class="text-sm">© {{ new Date().getFullYear() }} All rights reserved.</p>
        <p class="mt-4 text-xs">Based in Islamabad, {{ business.address }}</p>
      </div>
    </footer>
  </div>
</template>
