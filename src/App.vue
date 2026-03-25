<script setup lang="ts">
import AppNav from '@/components/AppNav.vue'
</script>

<template>
  <div class="layout">
    <AppNav />
    <main class="main">
      <RouterView />
    </main>
  </div>
</template>

<style scoped>
.layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--bg);
  color: var(--text);
}

.main {
  flex: 1;
  padding: 2rem 1.5rem 3rem;
  max-width: 960px;
  margin: 0 auto;
  width: 100%;
}
</style>
