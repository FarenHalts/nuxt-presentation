<template>
  <div>
    <h1>Auto-imports de Composables</h1>
    
    <nav>
      <NuxtLink to="/">← Voltar</NuxtLink>
    </nav>

    <section>
      <h2>No Vue tradicional:</h2>
      <pre>
import { ref, computed } from 'vue'
import { useCounter } from '@/composables/useCounter'

export default {
  setup() {
    const { count, increment } = useCounter()
    return { count, increment }
  }
}
      </pre>
    </section>

    <section>
      <h2>No Nuxt:</h2>
      <pre>
&lt;script setup&gt;
// Tudo importado automaticamente!
const { count, increment, decrement, reset } = useCounter()
const { greeting, timeOfDay } = useGreeting('Lucas')
&lt;/script&gt;
      </pre>
    </section>

    <div>
      <h3>Demonstração prática:</h3>
      <p>{{ timeOfDay }}, {{ greeting }}</p>
      <p>Contador global: {{ count }}</p>
      <button @click="increment">+1</button>
      <button @click="decrement">-1</button>
      <button @click="reset">Reset</button>
    </div>
  </div>
</template>

<script setup>
const { count, increment, decrement, reset } = useCounter()
const { greeting, timeOfDay } = useGreeting('Lucas')
</script>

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

button {
  margin: 0 5px;
  padding: 8px 16px;
  background: #00dc82;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
</style>
