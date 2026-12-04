<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Zakia's",
  category: "Wedding venue",
  address: "4 Main Margalla Rd, NPF E 11/4 E-11, Islamabad, Pakistan",
  phone: "+92 335 0308228",
  review_count: 3047,
  review_rating: 4.1,
  reviews_per_rating: {
    "1": 180,
    "2": 133,
    "3": 442,
    "4": 707,
    "5": 1585
  },
  latitude: 33.692982,
  longitude: 72.9848123,
  about: [
    { name: "Wheelchair accessible entrance", enabled: true },
    { name: "Wheelchair accessible parking lot", enabled: true },
    { name: "Wheelchair accessible restroom", enabled: true }
  ],
  user_reviews: [
    {
      Name: "Ahmed Ismail",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXkBaWywqh4UowdlJi79Ja0tdKeH2bm2MCIGmpTH9LDUlhJz0Z1=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had a valima recently and Mr Mujtuba really did an amazing job. It's been a pleasure having our event there. From Decor to Food, everything was splendid. Everyone loved it. Highly recommended",
      published_at: "2026-11-01T13:21:36.398091Z"
    },
    {
      Name: "Aon Raza Zaidi",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWYF-XRKdovwHZgEBsNlRTTaMAlad3OQ5gO5w2HhaYoAamcUOs79Q=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Hello, I recently had the pleasure of hosting an event at Afzal Zakia and would like to share my review.\nWe initially met Mr. Mujhtaba for basic discussions, and he provided a complete tour of the venue. He offered us the most economical package for our event. While such pricing can sometimes raise concerns about mismanagement especially given mixed previous Google reviews our experience was surprisingly positive.\nThe food was excellent, and the decor truly stole the limelight. Guests loved both the stage setup and the cuisine. The serving staff was sufficient and managed the event smoothly.\nOverall, the experience was outstanding, and I highly recommend Afzal Zakia for anyone seeking a venue for upcoming events.",
      published_at: "2026-01-16T06:21:22.673319Z"
    },
    {
      Name: "alez nain",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUcfkzBTML_VWT7baPNanuIxJ9C_yHsH_5jZUOTedj0sLWML9U=s120-c-rp-mo-ba12-br100",
      Rating: 4,
      Description: "It was good, hall was big, food was tasty, they have variety of food , perfect decor for all type or wedding functions, washrooms were in very bad conditions though.",
      published_at: "2025-02-24T14:45:33.686503Z"
    }
  ]
}

const theme = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const isMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Zakia's is a wedding venue located at ${business.address}. Rated ${business.review_rating} stars by our guests.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: business.address,
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

const formatDate = (isoDate: string) => {
  return new Date(isoDate).toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900" :style="theme">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-zinc-100">
      <nav class="mx-auto max-w-7xl px-4 h-16 flex items-center justify-between">
        <span class="font-bold text-lg">{{ business.title }}</span>
        
        <div class="hidden md:flex items-center gap-6">
          <a href="#about" class="text-sm hover:text-(--brand-ink)">About</a>
          <a href="#reviews" class="text-sm hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm hover:text-(--brand-ink)">Contact</a>
          <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="px-4 py-2 bg-(--brand) text-white text-sm rounded-sm hover:bg-(--brand-dark) transition-colors">Call Now</a>
        </div>

        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu" aria-controls="mobile-menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden border-t border-zinc-100 bg-white p-4 flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <section class="mx-auto max-w-7xl px-4 py-16 md:py-24">
        <h1 class="text-4xl md:text-6xl font-serif font-bold tracking-tight mb-6">{{ business.title }}</h1>
        <p class="text-xl text-zinc-600 mb-8 max-w-2xl">A premiere {{ business.category.toLowerCase() }} in Islamabad, dedicated to creating memorable events.</p>
        <div class="flex flex-wrap gap-4">
          <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="px-6 py-3 bg-(--brand) text-white font-medium rounded-sm hover:bg-(--brand-dark) transition-colors">Call Now</a>
          <a href="#visit" class="px-6 py-3 bg-zinc-100 font-medium rounded-sm hover:bg-zinc-200 transition-colors">Get Directions</a>
        </div>
        <div class="mt-8 flex items-center gap-2 text-sm text-zinc-500">
          <div class="flex text-(--brand)">
            <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= Math.round(business.review_rating) ? 'fill-current' : 'text-zinc-300'" />
          </div>
          <span>{{ business.review_rating }} ({{ business.review_count }} reviews)</span>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-16">
        <div class="mx-auto max-w-7xl px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-serif font-bold mb-6">About Us</h2>
            <p class="text-zinc-700 leading-relaxed">
              {{ business.title }} is a highly-regarded {{ business.category.toLowerCase() }} providing comprehensive event services in the heart of Islamabad. 
              Reviewers frequently praise the venue's decor and food quality, making it a popular choice for weddings and special occasions.
            </p>
            <ul class="mt-6 grid gap-2">
              <li v-for="attr in business.about" :key="attr.name" class="flex items-center gap-2 text-sm">
                <UIcon name="i-lucide-check" class="text-(--brand)" /> {{ attr.name }}
              </li>
            </ul>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-16 mx-auto max-w-7xl px-4">
        <h2 class="text-3xl font-serif font-bold mb-12">Selected reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.user_reviews" :key="review.Name" class="border border-zinc-100 p-6 rounded-sm bg-white">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
              <div>
                <p class="font-bold text-sm">{{ review.Name }}</p>
                <p class="text-xs text-zinc-500">{{ formatDate(review.published_at) }}</p>
              </div>
            </div>
            <div class="flex mb-2">
              <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= review.Rating ? 'text-(--brand) fill-current' : 'text-zinc-300'" class="size-4" />
            </div>
            <p class="text-sm text-zinc-700 leading-relaxed whitespace-pre-line">{{ review.Description }}</p>
          </div>
        </div>
      </section>

      <section id="visit" class="py-16 bg-zinc-50">
        <div class="mx-auto max-w-7xl px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-serif font-bold mb-8">Visit Us</h2>
            <div class="space-y-4">
              <p class="flex items-start gap-3"><UIcon name="i-lucide-map-pin" class="mt-1" /> {{ business.address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ business.phone }}</p>
            </div>
          </div>
          <div class="h-64 md:h-full w-full rounded-sm overflow-hidden border border-zinc-200">
            <iframe 
              width="100%" height="100%" frameborder="0" style="border:0"
              :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`" 
              loading="lazy" referrerpolicy="no-referrer-when-downgrade" :title="`Map for ${business.title}`"
            ></iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-zinc-100 py-8 text-center text-zinc-500 text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>
