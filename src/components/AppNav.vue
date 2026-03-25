<script setup lang="ts">
import { RouterLink } from 'vue-router'
</script>

<template>
  <header class="nav">
    <span class="brand">Vue + Vite</span>
    <nav class="links">
      <RouterLink class="link" active-class="link--active" to="/">首页</RouterLink>
      <RouterLink class="link" active-class="link--active" to="/about">关于</RouterLink>
    </nav>
  </header>
</template>

<style scoped>
.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.875rem 1.5rem;
  border-bottom: 1px solid var(--border);
  background: color-mix(in srgb, var(--surface) 92%, transparent);
  backdrop-filter: blur(10px);
}

.brand {
  font-weight: 600;
  letter-spacing: -0.02em;
}

.links {
  display: flex;
  gap: 0.25rem;
}

.link {
  padding: 0.4rem 0.75rem;
  border-radius: 8px;
  color: var(--muted);
  text-decoration: none;
  font-size: 0.9375rem;
  transition: color 0.15s ease, background 0.15s ease;
}

.link:hover {
  color: var(--text);
  background: color-mix(in srgb, var(--accent) 12%, transparent);
}

.link--active {
  color: var(--accent);
  background: color-mix(in srgb, var(--accent) 16%, transparent);
}
</style>
