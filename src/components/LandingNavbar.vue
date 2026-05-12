<script setup lang="ts">
import giguLogo from '../assets/GigU_Typo.png'

defineProps<{ links: { marketplace: string; login: string; register: string } }>()
</script>

<template>
  <header class="site-header">
    <div class="container nav-wrap">
      <a class="brand" href="/" aria-label="GigU home">
        <img :src="giguLogo" alt="GigU" class="brand-logo" />
      </a>
      <nav class="nav-links" aria-label="Main navigation">
        <a :href="links.marketplace">Marketplace</a>
        <a :href="links.login">Login</a>
        <a class="btn btn-primary btn-sm" :href="links.register">Register</a>
      </nav>
    </div>
  </header>
</template>
