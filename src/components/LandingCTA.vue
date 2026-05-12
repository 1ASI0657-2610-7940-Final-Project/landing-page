<script setup lang="ts">
defineProps<{ links: { marketplace: string; register: string } }>()
</script>

<template>
  <section class="section cta-section">
    <div class="container cta-block">
      <h2>Start your next project with student talent</h2>
      <div class="cta-row">
        <a class="btn btn-primary" :href="links.marketplace">Browse Services</a>
        <a class="btn btn-secondary" :href="links.register">Create Account</a>
      </div>
    </div>
  </section>
</template>
