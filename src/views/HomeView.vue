<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const counter = useCounterStore()
const { count, doubled } = storeToRefs(counter)
</script>

<template>
  <section class="hero">
    <p class="eyebrow">组合式 API · Pinia · Vue Router</p>
    <h1>欢迎</h1>
    <p class="lead">这是与官方脚手架同栈的最小示例，装好依赖后执行 <code>npm run dev</code> 即可。</p>

    <div class="card">
      <p class="label">演示：全局计数</p>
      <div class="row">
        <button type="button" class="btn" @click="counter.increment()">+1</button>
        <button type="button" class="btn btn--ghost" @click="counter.reset()">重置</button>
      </div>
      <dl class="stats">
        <div>
          <dt>count</dt>
          <dd>{{ count }}</dd>
        </div>
        <div>
          <dt>doubled</dt>
          <dd>{{ doubled }}</dd>
        </div>
      </dl>
    </div>
  </section>
</template>

<style scoped>
.hero {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.eyebrow {
  margin: 0;
  font-size: 0.8125rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--muted);
}

h1 {
  margin: 0;
  font-size: clamp(2rem, 4vw, 2.75rem);
  letter-spacing: -0.03em;
}

.lead {
  margin: 0;
  max-width: 42rem;
  line-height: 1.65;
  color: color-mix(in srgb, var(--text) 78%, var(--muted));
}

.lead code {
  font-size: 0.9em;
  padding: 0.15rem 0.45rem;
  border-radius: 6px;
  background: var(--surface);
  border: 1px solid var(--border);
}

.card {
  margin-top: 0.5rem;
  padding: 1.25rem 1.35rem;
  border-radius: 14px;
  background: var(--surface);
  border: 1px solid var(--border);
  box-shadow: 0 12px 40px color-mix(in srgb, #000 18%, transparent);
}

.label {
  margin: 0 0 0.75rem;
  font-size: 0.875rem;
  color: var(--muted);
}

.row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.btn {
  cursor: pointer;
  border: none;
  border-radius: 10px;
  padding: 0.5rem 1rem;
  font-size: 0.9375rem;
  font-weight: 500;
  color: #0b1220;
  background: var(--accent);
  transition: filter 0.15s ease, transform 0.1s ease;
}

.btn:hover {
  filter: brightness(1.05);
}

.btn:active {
  transform: translateY(1px);
}

.btn--ghost {
  color: var(--text);
  background: transparent;
  border: 1px solid var(--border);
}

.btn--ghost:hover {
  filter: none;
  background: color-mix(in srgb, var(--accent) 10%, transparent);
}

.stats {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
  gap: 1rem;
  margin: 1rem 0 0;
}

.stats dt {
  margin: 0 0 0.25rem;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--muted);
}

.stats dd {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}
</style>
