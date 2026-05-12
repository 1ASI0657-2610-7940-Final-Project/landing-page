<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import LandingNavbar from './components/LandingNavbar.vue'
import LandingHero from './components/LandingHero.vue'
import LandingSearch from './components/LandingSearch.vue'
import CategoryGrid from './components/CategoryGrid.vue'
import HowItWorks from './components/HowItWorks.vue'
import ClientValueSection from './components/ClientValueSection.vue'
import FreelancerValueSection from './components/FreelancerValueSection.vue'
import FeatureGrid from './components/FeatureGrid.vue'
import TrustSection from './components/TrustSection.vue'
import LandingCTA from './components/LandingCTA.vue'
import LandingFooter from './components/LandingFooter.vue'

const fallbackCategories = ['Design', 'Programming', 'Writing', 'Marketing', 'Tutoring']
const categories = ref<string[]>([...fallbackCategories])

const mainAppUrl = computed(() => {
  const raw = import.meta.env.VITE_MAIN_APP_URL || 'http://localhost:5173'
  return raw.replace(/\/$/, '')
})

const links = computed(() => ({
  marketplace: `${mainAppUrl.value}/marketplace`,
  register: `${mainAppUrl.value}/register`,
  login: `${mainAppUrl.value}/login`,
  support: `${mainAppUrl.value}/support`
}))

onMounted(async () => {
  const apiBase = import.meta.env.VITE_MARKETPLACE_API_URL || 'http://localhost:8082/api/v1/marketplace'
  try {
    const response = await fetch(`${apiBase.replace(/\/$/, '')}/categories`)
    if (!response.ok) throw new Error('Failed categories request')
    const data = await response.json()
    const normalized = Array.isArray(data)
      ? data
          .map((item) => (typeof item === 'string' ? item : item?.name))
          .filter((item): item is string => typeof item === 'string' && item.trim().length > 0)
      : []

    if (normalized.length > 0) {
      categories.value = normalized.slice(0, 8)
    }
  } catch {
    categories.value = [...fallbackCategories]
  }
})
</script>

<template>
  <div class="landing-page">
    <LandingNavbar :links="links" />
    <main>
      <LandingHero :links="links" />
      <LandingSearch :marketplace-link="links.marketplace" />
      <CategoryGrid :categories="categories" :marketplace-link="links.marketplace" />
      <HowItWorks />
      <ClientValueSection />
      <FreelancerValueSection />
      <FeatureGrid />
      <TrustSection />
      <LandingCTA :links="links" />
    </main>
    <LandingFooter :links="links" />
  </div>
</template>
