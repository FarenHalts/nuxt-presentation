# Nuxt vs Vue

## 🎯 Principais Diferenças e Vantagens

### 1. Roteamento Automático
**Vue tradicional:**
- Configuração manual no router/index.js
- Definir rotas uma por uma
- Importar componentes manualmente

**Nuxt:**
- Sistema baseado em arquivos
- pages/index.vue → /
- pages/about.vue → /about
- pages/user/[id].vue → /user/:id
- Zero configuração necessária

### 2. Server-Side Rendering (SSR)
**Vue SPA:**
- HTML inicial vazio
- JavaScript carrega depois
- SEO limitado
- Loading inicial lento

**Nuxt SSR:**
- Conteúdo renderizado no servidor
- HTML completo desde o início
- SEO otimizado
- Performance melhor
- Hidratação automática

### 3. Auto-imports
**Vue tradicional:**
```js
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import MyComponent from '@/components/MyComponent.vue'
```

**Nuxt:**
```js
// Nada! Tudo importado automaticamente:
// ref, computed, useRouter, useRoute, etc.
// Composables da pasta composables/
// Componentes da pasta components/
```

### 4. Estrutura de Projeto Padronizada
**Vue:** Flexível demais, cada projeto diferente
**Nuxt:** Convenções claras e consistentes

```
pages/          → Roteamento automático
components/     → Auto-import de componentes
composables/    → Auto-import de composables
assets/         → Assets processados
static/         → Arquivos estáticos
middleware/     → Middleware de rotas
plugins/        → Plugins do app
```

### 5. Performance e Otimizações
- **Code splitting automático** por página
- **Tree shaking otimizado**
- **Lazy loading** de componentes
- **Image optimization** built-in
- **Bundle analysis** integrado

### 6. Modes de Renderização
- **SSR** (Server-Side Rendering)
- **SPA** (Single Page Application)
- **SSG** (Static Site Generation)
- **ISR** (Incremental Static Regeneration)

## 🚀 Comandos Principais

```bash
npm run dev      # Desenvolvimento
npm run build    # Build para produção
npm run generate # Gerar site estático
npm run preview  # Preview do build
```

## 💡 Quando Usar Nuxt

### ✅ Ideal para:
- Sites que precisam de SEO
- E-commerce
- Blogs e sites de conteúdo
- Landing pages
- Aplicações corporativas
- Projetos que crescem rapidamente

### ❌ Talvez não seja ideal para:
- Apps muito simples
- Dashboards internos sem SEO
- Protótipos rápidos
- Apps mobile-first

## 🎤 Pontos para Falar na Apresentação

1. **"Com Nuxt, não precisamos mais configurar roteamento"**
   - Mostrar a estrutura de pastas
   - Demonstrar rota dinâmica

2. **"SEO vem de graça com SSR"**
   - Explicar diferença entre SPA e SSR
   - Mostrar HTML renderizado

3. **"Produtividade aumenta com auto-imports"**
   - Não precisar importar ref, computed, etc.
   - Composables automáticos

4. **"Padrões de projeto consistentes"**
   - Time inteiro segue mesma estrutura
   - Onboarding mais rápido

5. **"Performance otimizada por padrão"**
   - Code splitting automático
   - Otimizações built-in

## 🔥 Demonstração Prática

1. **Mostrar estrutura de pastas** → Roteamento automático
2. **Navegar entre páginas** → NuxtLink vs router-link
3. **Mostrar código dos composables** → Auto-imports
4. **View source da página SSR** → HTML renderizado
5. **npm run generate** → Site estático

## 📊 Comparação Rápida

| Aspecto | Vue | Nuxt |
|---------|-----|------|
| Roteamento | Manual | Automático |
| SSR | Configuração complexa | Built-in |
| SEO | Limitado (SPA) | Otimizado |
| Imports | Manuais | Automáticos |
| Estrutura | Flexível | Padronizada |
| Performance | Manual | Otimizada |
| Learning Curve | Baixa | Média |

## 🎯 Conclusão

**Nuxt é Vue com superpoderes:**
- Acelera desenvolvimento
- Padroniza projetos
- Melhora SEO e performance
- Reduz boilerplate
- Facilita manutenção

**ROI positivo porque:**
- Time mais produtivo
- Menos bugs de configuração
- Onboarding mais rápido
- Código mais consistente
- Performance melhor sem esforço extra
