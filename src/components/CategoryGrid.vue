<script setup lang="ts">
const props = defineProps<{ categories: string[]; marketplaceLink: string }>()

const categoryHref = (name: string) => `${props.marketplaceLink}?category=${encodeURIComponent(name)}`
</script>

<template>
  <section class="section">
    <div class="container">
      <h2 class="section-title">Explore Top Categories</h2>
      <div class="category-grid">
        <a v-for="category in categories" :key="category" class="category-card" :href="categoryHref(category)">
          <h3>{{ category }}</h3>
          <p>Browse {{ category.toLowerCase() }} services</p>
        </a>
      </div>
    </div>
  </section>
</template>
