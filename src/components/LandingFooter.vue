<script setup lang="ts">
defineProps<{ links: { marketplace: string; login: string; register: string; support: string } }>()
</script>

<template>
  <footer class="site-footer">
    <div class="container footer-grid">
      <div>
        <h3 class="brand">GigU</h3>
        <p>Connecting ambitious university students with clients who need high-quality freelance work.</p>
      </div>
      <div>
        <h4>Platform</h4>
        <a :href="links.marketplace">Marketplace</a>
      </div>
      <div>
        <h4>Account</h4>
        <a :href="links.login">Login</a>
        <a :href="links.register">Register</a>
      </div>
      <div>
        <h4>Support</h4>
        <a :href="links.support">Support</a>
      </div>
    </div>
    <div class="container footer-bottom">
      <span>© 2026 GigU Inc. All rights reserved.</span>
      <div class="footer-legal">
        <span>Terms</span>
        <span>Privacy</span>
      </div>
    </div>
  </footer>
</template>
