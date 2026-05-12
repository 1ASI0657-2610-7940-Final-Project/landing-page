<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{ marketplaceLink: string }>()
const query = ref('')

const onSubmit = () => {
  const term = encodeURIComponent(query.value.trim())
  const url = term ? `${props.marketplaceLink}?q=${term}` : props.marketplaceLink
  window.location.href = url
}
</script>

<template>
  <section class="section search-section">
    <div class="container search-wrap">
      <h2>What do you need help with?</h2>
      <form class="search-form" @submit.prevent="onSubmit">
        <label for="landing-search" class="sr-only">Search services</label>
        <input id="landing-search" v-model="query" type="text" placeholder="Search services" aria-label="Search services" />
        <button class="btn btn-primary btn-sm" type="submit">Search</button>
      </form>
    </div>
  </section>
</template>
