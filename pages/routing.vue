<template>
  <div>
    <h1>Roteamento no Nuxt</h1>
    
    <nav>
      <NuxtLink to="/">← Voltar</NuxtLink>
    </nav>

    <section>
      <h2>No Vue tradicional:</h2>
      <pre>
// router/index.js
import { createRouter } from 'vue-router'
import Home from '@/views/Home.vue'
import About from '@/views/About.vue'

const routes = [
  { path: '/', component: Home },
  { path: '/about', component: About }
]

export default createRouter({
  history: createWebHistory(),
  routes
})
      </pre>
    </section>

    <section>
      <h2>No Nuxt:</h2>
      <pre>
pages/
  index.vue        → /
  routing.vue      → /routing
  about.vue        → /about
  user/
    [id].vue       → /user/:id
    profile.vue    → /user/profile
      </pre>
      <p>Roteamento automático baseado na estrutura de arquivos!</p>
    </section>

    <div>
      <h3>Exemplo de rota dinâmica:</h3>
      <NuxtLink to="/user/123">Ver usuário 123</NuxtLink>
    </div>
  </div>
</template>

<style scoped>
pre {
  background: #f8f8f8;
  padding: 15px;
  border-radius: 5px;
  overflow-x: auto;
}

section {
  margin: 30px 0;
}

nav a {
  color: #00dc82;
  text-decoration: none;
}
</style>
