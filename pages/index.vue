<template>
  <div>
    <h1>Demonstração Nuxt vs Vue</h1>
    
    <nav>
      <NuxtLink to="/">Home</NuxtLink> |
      <NuxtLink to="/routing">Roteamento</NuxtLink> |
      <NuxtLink to="/composables">Composables</NuxtLink> |
      <NuxtLink to="/ssr">SSR Demo</NuxtLink>
    </nav>

    <section>
      <h2>Por que Nuxt?</h2>
      <ul>
        <li>✅ Roteamento automático baseado em arquivos</li>
        <li>✅ SSR/SSG out of the box</li>
        <li>✅ Auto-imports de composables e utils</li>
        <li>✅ SEO otimizado</li>
        <li>✅ Estrutura de projeto padronizada</li>
      </ul>
    </section>

    <div>
      <p>Contador: {{ count }}</p>
      <button @click="increment">+</button>
      <button @click="decrement">-</button>
    </div>
  </div>
</template>

<script setup>
const count = ref(0)

function increment() {
  count.value++
}

function decrement() {
  count.value--
}
</script>

<style scoped>
nav {
  margin: 20px 0;
  padding: 20px;
  background: #f5f5f5;
}

nav a {
  margin: 0 10px;
  text-decoration: none;
  color: #00dc82;
}

section {
  margin: 30px 0;
}

button {
  margin: 0 5px;
  padding: 10px 20px;
  background: #00dc82;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
</style>
