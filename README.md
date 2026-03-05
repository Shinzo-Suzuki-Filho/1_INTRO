# Landing Page Premium - LUXE

Uma landing page premium moderna construída com SASS e SCSS, apresentando design elegante com tema escuro e dourado.

![Preview](https://img.shields.io/badge/Status-Concluído-green) ![SASS](https://img.shields.io/badge/SASS-v1.63.6-purple) ![SCSS](https://img.shields.io/badge/SCSS-v1.63.6-purple)

---

## 📋 Tasks

### Estrutura do Projeto

- [x] Criar arquivo HTML principal (`index.html`)
- [x] Criar arquivo SASS (`sass/style.sass`)
- [x] Criar arquivo SCSS (`scss/style.scss`)
- [x] Compilar arquivos para CSS
- [x] Criar documentação README

### Funcionalidades Implementadas

- [x] Header fixo com navegação
- [x] Efeito glassmorphism no header
- [x] Seção Hero com animação flutuante
- [x] Cards de features com hover effects
- [x] Seção de serviços com lista numerada
- [x] Seção CTA com formulário
- [x] Footer com links sociais
- [x] Design responsivo (mobile, tablet, desktop)
- [x] Animações CSS
- [x] Tipografia premium (Playfair Display + Poppins)

---

## 🚀 Walkthrough

### Pré-requisitos

- Node.js instalado
- Sass instalado globalmente

### Instalação do Sass

```bash
# Via npm
npm install -g sass

# Via yarn
yarn global add sass
```

### Executando o Projeto

1. **Clone o repositório ou navegue até a pasta:**

```bash
cd 1_INTRO
```

2. **Compile SASS para CSS:**

```bash
sass sass/style.sass css/style.css
```

3. **Compile SCSS para CSS (alternativo):**

```bash
sass scss/style.scss css/style.css
```

4. **Abra o arquivo HTML no navegador:**

```bash
# Windows
start index.html

# Mac
open index.html

# Linux
xdg-open index.html
```

---

## 📐 Implementation Plan

### 1. Estrutura HTML

```
index.html
├── Header (nav + logo + links)
├── Hero Section (título + descrição + CTA)
├── Features Section (cards)
├── Services Section (lista de serviços)
├── CTA Section (formulário)
└── Footer (links + social)
```

### 2. Variáveis SASS/SCSS

| Variável           | Valor   | Uso              |
| ------------------ | ------- | ---------------- |
| `$primary-color`   | #1a1a2e | Fundo principal  |
| `$secondary-color` | #16213e | Fundo secundário |
| `$accent-color`    | #c9a227 | Cor dourada      |
| `$accent-light`    | #e8d5a3 | Dourado claro    |
| `$text-dark`       | #0f0f1a | Texto escuro     |
| `$text-muted`      | #8a8a9a | Texto suave      |

### 3. Mixins Utilizados

```sass
// Centralizar elementos
@mixin flex-center
  display: flex
  justify-content: center
  align-items: center

// Container responsivo
@mixin container
  max-width: 1200px
  margin: 0 auto
  padding: 0 2rem

// Texto com gradiente dourado
@mixin gold-text
  background: $gradient-accent
  -webkit-background-clip: text
  -webkit-text-fill-color: transparent
```

### 4. Seções Implementadas

#### Header

- Logo com gradiente dourado
- Navegação com hover effect
- Botão CTA

#### Hero

- Título grande com clamp()
- Texto descritivo
- Dois botões (primário + secundário)
- Card animado com `float`

#### Features

- Grid responsivo
- Cards com hover effect
- Ícones com gradiente

#### Services

- Layout em duas colunas
- Lista numerada
- Imagem decorativa com animação

#### CTA

- Formulário de email
- Fundo com gradiente
- Elemento decorativo circular

#### Footer

- Três colunas
- Links de navegação
- Ícones sociais

---

## 📁 Arquivos

```
1_INTRO/
├── index.html          # Estrutura HTML
├── README.md           # Documentação
├── css/
│   └── style.css       # CSS compilado
├── sass/
│   └── style.sass      # Estilos SASS
└── scss/
    └── style.scss      # Estilos SCSS
```

---

## 🎨 Tecnologias

- **HTML5** - Semântica
- **SASS** - Sintaxe indentada
- **SCSS** - Sintaxe com chaves
- **CSS3** - Animações e transições
- **Google Fonts** - Playfair Display + Poppins

---

## 📱 Responsividade

| Breakpoint | Tamanho       | Layout        |
| ---------- | ------------- | ------------- |
| Mobile     | < 768px       | Coluna única  |
| Tablet     | 768px - 992px | Adaptativo    |
| Desktop    | > 992px       | Grid completo |

---

## ✨ Licença

Este projeto está sob a licença MIT. Feel free para usar e modificar!
