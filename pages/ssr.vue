<template>
  <div>
    <h1>Server-Side Rendering (SSR)</h1>
    
    <nav>
      <NuxtLink to="/">← Voltar</NuxtLink>
    </nav>

    <section>
      <h2>Dados de demonstração:</h2>
      <div>
        <h3>Post: {{ post.title }}</h3>
        <p>{{ post.body }}</p>
        <small>ID: {{ post.id }} | User ID: {{ post.userId }}</small>
      </div>
    </section>

    <section>
      <h2>Informações do servidor:</h2>
      <ul>
        <li>Renderizado em: {{ renderTime }}</li>
        <li>Servidor: {{ isServer ? 'Sim' : 'Cliente' }}</li>
        <li>Timestamp: {{ timestamp }}</li>
      </ul>
    </section>

    <section>
      <h2>Vantagens do SSR:</h2>
      <ul>
        <li>✅ SEO otimizado (conteúdo no HTML inicial)</li>
        <li>✅ Melhor performance inicial</li>
        <li>✅ Dados pré-carregados no servidor</li>
        <li>✅ Hidratação automática no cliente</li>
      </ul>
    </section>

    <section>
      <h2>No Vue tradicional (SPA):</h2>
      <pre>
// HTML inicial está vazio
&lt;div id="app">&lt;/div>

// JavaScript carrega depois
// SEO ruim, loading inicial lento
      </pre>
    </section>

    <section>
      <h2>Com Nuxt (SSR):</h2>
      <pre>
// HTML já vem preenchido do servidor
&lt;div&gt;
  &lt;h1&gt;Conteúdo já renderizado&lt;/h1&gt;
  &lt;p&gt;Dados já estão aqui!&lt;/p&gt;
&lt;/div&gt;
      </pre>
    </section>
  </div>
</template>

<script setup>
const renderTime = new Date().toLocaleString('pt-BR')
const isServer = process.server
const timestamp = Date.now()

const post = {
  id: 1,
  title: 'Demonstração SSR no Nuxt',
  body: 'Este conteúdo foi renderizado no servidor e já está disponível no HTML inicial, melhorando SEO e performance.',
  userId: 1
}
</script>

<style scoped>
section {
  margin: 30px 0;
  padding: 20px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
}

nav a {
  color: #00dc82;
  text-decoration: none;
}

pre {
  background: #f8f8f8;
  padding: 15px;
  border-radius: 5px;
  overflow-x: auto;
}

small {
  color: #666;
}
</style>
