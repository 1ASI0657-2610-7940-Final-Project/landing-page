<script setup lang="ts">
defineProps<{ links: { marketplace: string; register: string } }>()
</script>

<template>
  <section class="hero section">
    <div class="container hero-grid">
      <div>
        <h1>Find student talent for your next project</h1>
        <p>
          GigU connects clients with university freelancers for design, programming, writing, marketing,
          tutoring, and more.
        </p>
        <div class="cta-row">
          <a class="btn btn-primary" :href="links.marketplace">Browse Services</a>
          <a class="btn btn-secondary" :href="links.register">Join as Freelancer</a>
        </div>
      </div>
      <div class="hero-preview" aria-hidden="true">
        <article class="preview-card">
          <p class="muted overline">Freelancer Profile</p>
          <h3>Sarah Jenkins</h3>
          <p class="muted">Computer Science, Senior</p>
          <h4>Full-Stack Web Development</h4>
          <p class="muted">4.9 (24 reviews)</p>
        </article>
        <article class="preview-card floating">
          <p class="muted overline">Active Project</p>
          <h4>Marketing Campaign Assets</h4>
          <div class="progress-track"><span class="progress-bar" /></div>
        </article>
      </div>
    </div>
  </section>
</template>
