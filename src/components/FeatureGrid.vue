<script setup lang="ts">
const features = [
  'Gig Marketplace',
  'Project Requests',
  'Freelancer Profiles',
  'Portfolio Storage',
  'Project Tracking',
  'Chat and Notifications',
  'Reviews',
  'Price Suggestions'
]
</script>

<template>
  <section class="section alt">
    <div class="container">
      <h2 class="section-title">Core Platform Features</h2>
      <div class="feature-grid">
        <article v-for="feature in features" :key="feature" class="feature-card">
          <h3>{{ feature }}</h3>
        </article>
      </div>
    </div>
  </section>
</template>
