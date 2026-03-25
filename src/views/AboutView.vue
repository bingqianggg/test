<template>
  <section class="about">
    <h1>关于</h1>
    <p>
      栈：<strong>Vue 3</strong>（<code>&lt;script setup&gt;</code>）+
      <strong>Vite</strong> +
      <strong>TypeScript</strong> +
      <strong>Vue Router</strong> +
      <strong>Pinia</strong>。
    </p>
    <p>
      与在终端运行 <code>npm create vue@latest</code> 勾选 Router / Pinia / TS 得到的项目结构等价，只是这里在不依赖网络脚手架的情况下直接生成文件，方便离线或网络不稳定时使用。
    </p>
  </section>
</template>

<style scoped>
.about {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-width: 40rem;
}

h1 {
  margin: 0;
  font-size: clamp(1.75rem, 3vw, 2.25rem);
}

p {
  margin: 0;
  line-height: 1.65;
  color: color-mix(in srgb, var(--text) 85%, var(--muted));
}

code {
  font-size: 0.9em;
  padding: 0.1rem 0.35rem;
  border-radius: 6px;
  background: var(--surface);
  border: 1px solid var(--border);
}
</style>
