# 🎮 Rock Paper Scissors

Um jogo clássico de Pedra, Papel e Tesoura desenvolvido como projeto de estudo para aprofundar meus conhecimentos em **Vue 3** com **TypeScript**. Este projeto demonstra a aplicação prática dos principais conceitos da Composition API e reatividade do Vue.

## 📚 Sobre o Projeto

Este projeto foi criado com o objetivo de consolidar meu aprendizado em Vue 3, explorando os recursos modernos do framework e TypeScript. Através de uma aplicação simples mas completa, pude praticar conceitos fundamentais como reatividade, computed properties, lifecycle hooks e tipagem estática.

## 🚀 Tecnologias Utilizadas

- **Vue 3** - Framework JavaScript progressivo
- **TypeScript** - Superset JavaScript com tipagem estática
- **Vite** - Build tool moderna e rápida
- **Tailwind CSS** - Framework CSS utility-first
- **Composition API** - Abordagem moderna do Vue usando `<script setup>`

## 💡 Conceitos Aprendidos e Aplicados

### Reatividade com `ref`

Utilizei `ref` para criar variáveis reativas que atualizam automaticamente a interface quando seus valores mudam:

- Contadores de vitórias, derrotas e empates
- Escolha do jogador e do computador
- Veredito da rodada

```typescript
const wins = ref<number>(0)
const losses = ref<number>(0)
const draws = ref<number>(0)
const choice = ref<string | null>(null)
```

### Propriedades Computadas com `computed`

Implementei uma propriedade computada para calcular a porcentagem de vitórias de forma reativa, atualizando automaticamente sempre que os valores de vitórias, derrotas ou empates mudam:

```typescript
const winPercentage = computed<number>(() => {
  const total = wins.value + losses.value + draws.value
  return total > 0 ? (wins.value / total) * 100 : 0
})
```

### Lifecycle Hooks com `onMounted`

Apliquei o hook `onMounted` para:

- Carregar dados salvos do `localStorage` ao iniciar a aplicação
- Configurar event listeners para atalhos de teclado (1, 2, 3 para escolher e R para resetar)

### TypeScript e Tipagem

Todo o código foi desenvolvido com TypeScript, garantindo:

- Type safety em todas as funções e variáveis
- Melhor autocomplete e detecção de erros em tempo de desenvolvimento
- Código mais robusto e manutenível

### Composition API com `<script setup>`

Utilizei a sintaxe moderna `<script setup>`, que oferece:

- Código mais limpo e conciso
- Melhor performance (menos overhead)
- Importações automáticas de componentes

### Componentes Reutilizáveis

Criei componentes Vue modulares:

- `ProgressBar` - Barra de progresso visual para a taxa de vitórias
- Ícones customizados (Rock, Paper, Scissors) como componentes Vue

### Persistência de Dados

Implementei salvamento automático no `localStorage` para manter o histórico de partidas mesmo após fechar o navegador.

## 🎯 Funcionalidades

- ✅ Jogo completo de Pedra, Papel e Tesoura
- ✅ Contador de vitórias, derrotas e empates
- ✅ Cálculo automático da taxa de vitórias
- ✅ Barra de progresso visual
- ✅ Persistência de dados no localStorage
- ✅ Atalhos de teclado:
  - `1` - Escolher Pedra
  - `2` - Escolher Papel
  - `3` - Escolher Tesoura
  - `R` - Resetar rodada
- ✅ Interface responsiva com Tailwind CSS
- ✅ Animações e transições suaves

## 🛠️ Como Executar

### Pré-requisitos

- Node.js (versão ^20.19.0 || >=22.12.0)

### Instalação

```bash
# Clone o repositório
git clone https://github.com/emersonart/rock-paper-scissors.git

# Entre no diretório
cd rock-paper-scissors

# Instale as dependências
npm install
```

### Desenvolvimento

```bash
# Inicie o servidor de desenvolvimento
npm run dev
```

### Build para Produção

```bash
# Gere o build de produção
npm run build

# Visualize o build localmente
npm run preview
```

### Outros Comandos

```bash
# Verificar tipos TypeScript
npm run type-check

# Executar linter
npm run lint

# Formatar código
npm run format
```

## 📁 Estrutura do Projeto

```
rock-paper-scissors/
├── src/
│   ├── components/
│   │   ├── icons/
│   │   │   ├── RockIcon.vue
│   │   │   ├── PaperIcon.vue
│   │   │   └── ScissorsIcon.vue
│   │   └── ProgressBar.vue
│   ├── assets/
│   │   └── css/
│   │       └── main.css
│   ├── App.vue
│   └── main.ts
├── public/
├── package.json
└── README.md
```

## 🎓 O Que Aprendi

Este projeto me permitiu consolidar conhecimentos fundamentais em Vue 3:

1. **Reatividade**: Compreendi como o sistema de reatividade do Vue funciona através de `ref` e como ele atualiza automaticamente a interface
2. **Computed Properties**: Aprendi a criar valores derivados que são calculados automaticamente quando suas dependências mudam
3. **Lifecycle Hooks**: Pratiquei o uso de `onMounted` para executar código no momento certo do ciclo de vida do componente
4. **TypeScript**: Apliquei tipagem estática para tornar o código mais seguro e manutenível
5. **Composition API**: Explorei a sintaxe moderna do Vue 3 com `<script setup>`
6. **Componentização**: Aprendi a criar e reutilizar componentes Vue de forma eficiente
7. **Persistência**: Implementei salvamento de dados no navegador usando localStorage

## 📝 Licença

Este projeto é de código aberto e está disponível para fins educacionais.
