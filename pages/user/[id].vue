<template>
  <div>
    <h1>Usuário: {{ route.params.id }}</h1>
    
    <nav>
      <NuxtLink to="/routing">← Voltar para Roteamento</NuxtLink>
    </nav>

    <section>
      <h2>Rota Dinâmica</h2>
      <p>Este arquivo está em: <code>pages/user/[id].vue</code></p>
      <p>ID do usuário: <strong>{{ route.params.id }}</strong></p>
      <p>URL atual: {{ route.path }}</p>
    </section>

    <div>
      <h3>Navegar para outros usuários:</h3>
      <NuxtLink to="/user/456">Usuário 456</NuxtLink> |
      <NuxtLink to="/user/789">Usuário 789</NuxtLink>
    </div>
  </div>
</template>

<script setup>
const route = useRoute()
</script>

<style scoped>
nav a {
  color: #00dc82;
  text-decoration: none;
}

code {
  background: #f0f0f0;
  padding: 2px 6px;
  border-radius: 3px;
}

section {
  margin: 30px 0;
}
</style>
