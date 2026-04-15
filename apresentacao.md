# AC Camisolas — Guia de Apresentacao
### TP2 | Multimédia | ESTG/IPVC | Licenciatura em Design do Produto 2025/2026

---

## Indice

1. [O Projeto](#1-o-projeto)
2. [Template escolhido](#2-template-escolhido)
3. [Estrutura de ficheiros](#3-estrutura-de-ficheiros)
4. [Paginas do site](#4-paginas-do-site)
5. [Tipografia](#5-tipografia)
6. [Paleta de cores](#6-paleta-de-cores)
7. [Layout e Flexbox](#7-layout-e-flexbox)
8. [Elementos HTML usados](#8-elementos-html-usados)
9. [Efeitos hover](#9-efeitos-hover)
10. [Funcionalidade avancada: seletor de cor](#10-funcionalidade-avancada-seletor-de-cor)
11. [Galeria de vistas (produto 1)](#11-galeria-de-vistas-produto-1)
12. [Filtros CSS-only](#12-filtros-css-only)
13. [Accordion da sidebar](#13-accordion-da-sidebar)
14. [Requisitos cumpridos](#14-requisitos-cumpridos)
15. [Como estudar este projeto](#15-como-estudar-este-projeto)

---

## 1. O Projeto

**Nome:** AC Camisolas  
**Tipo:** Loja online de vestuario com estetica vintage  
**Opcao escolhida:** A — Website multipagina  
**Paginas:** Home | Colecao | Sobre | Contactos

**O que e o site?**  
Um website de apresentacao de uma marca ficticia de camisolas vintage.
Permite ver os produtos, conhecer a marca e entrar em contacto.

---

## 2. Template escolhido

**Template:** Dopetrope by HTML5 UP  
**URL:** https://html5up.net/dopetrope  
**Licenca:** Creative Commons Attribution 3.0 (gratuito para uso pessoal e comercial)

**Porque este template?**
- Layout em grid de colunas flexivel (baseado em Flexbox)
- Estrutura multi-pagina ja separada em ficheiros distintos
- Sem Bootstrap ou outros frameworks — CSS puro
- Tem todas as variantes de layout necessarias (homepage, sidebar, sem sidebar)

---

## 3. Estrutura de ficheiros

```
html5up-dopetrope3/
|
|-- index.html          → pagina Home
|-- colecao.html        → pagina Colecao (produtos)
|-- sobre.html          → pagina Sobre
|-- contactos.html      → pagina Contactos
|
|-- assets/
|   |-- css/
|   |   |-- main.css         ← template original (NAO modificado)
|   |   |-- custom.css       ← TODOS os nossos estilos (o que fizemos)
|   |   └-- fontawesome-all.min.css  ← icones
|   └-- js/                  ← scripts do template (NAO modificados)
|
└-- images/
    |-- pic01.jpg a pic10.jpg  ← placeholders do template
    └-- imag_finais/           ← imagens reais dos produtos
        |-- camisola-c_azul.png, _verde.png, _rosa.png
        |-- camisala_azul.png, ...
        └-- (mais imagens de produto)
```

**Ponto fundamental para a apresentacao:**  
`main.css` = template original intacto  
`custom.css` = tudo o que foi alterado/criado (e aqui que a stora vai olhar)

---

## 4. Paginas do site

### index.html — Home
- Logo + navegacao no header (fundo branco, borda navy)
- Banner hero com slogan em italico e subtitulo dourado
- Secao intro com 3 colunas (icones + texto)
- Grelha de 6 produtos em destaque
- Secao de novidades com 2 artigos
- Footer com 3 colunas (fundo azul escuro)

### colecao.html — Colecao
- Radio inputs de filtro ANTES do container (para CSS ~ funcionar)
- Layout 2 colunas: produtos (8/12) + sidebar (4/12)
- 8 produtos em 2 colecoes (OI + PV) com classes de categoria
- Produto 1: galeria de 3 vistas (frente/lateral/costas) + seletor de cor
- Produtos 2-8: seletor de cor CSS-only (radio button hack)
- Sidebar com botoes de filtro + accordion HTML5 nativo

### sobre.html — Sobre
- Layout sem sidebar (largura total)
- Texto da historia da marca
- Subseccoes: Valores e Materiais

### contactos.html — Contactos
- Formulario de contacto (nome, email, assunto, mensagem)
- Informacoes de contacto (morada + telefone)

---

## 5. Tipografia

Adicionado no `<head>` de todas as paginas:
```html
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:...
            &family=Josefin+Sans:...&display=swap" rel="stylesheet" />
```

Aplicado no `custom.css` (seccao 1 — TIPOGRAFIA):
```css
/* Titulos: Cormorant Garamond (serif elegante) */
h1, h2, h3, h4, h5, h6 {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-weight: 600;
}

/* Corpo de texto: Josefin Sans (geometrica, moderna) */
body, input, textarea, select {
    font-family: 'Josefin Sans', 'Source Sans Pro', sans-serif !important;
    font-size: 13.5pt;
    line-height: 1.8em;
}

/* Menu: uppercase com espacamento entre letras */
#nav > ul > li > a {
    text-transform: uppercase;
    letter-spacing: 0.12em;
}
```

**Cormorant Garamond:** fonte serif elegante para titulos — adequada para marca vintage  
**Josefin Sans:** sans-serif geometrica para texto e menus — legivel e moderna  
**Contraste serif/sans-serif:** hierarquia visual clara entre titulos e texto

---

## 6. Paleta de cores

| Nome | Hexadecimal | Uso |
|------|-------------|-----|
| Navy | `#1e3a6e` | Borda header, nav ativo, links, preco |
| Navy hover | `#2a4d8f` | Hover de botoes e links |
| Navy escuro | `#0d1b3e` | Fundo do banner hero |
| Creme | `#f7f4ef` | Fundo do #main |
| Dourado | `#c9a84c` | Subtitulo do banner, footer h2 |
| Footer | `#1a1a2e` | Fundo do rodape |
| Texto | `#5d5d5d` | Cor base do texto |

Alteracoes feitas no `custom.css` (seccao 3-8):
```css
#header { border-bottom: solid 2px #1e3a6e; }  /* borda navy, fundo branco */
#banner { background-color: #0d1b3e; }          /* hero navy escuro */
#main   { background-color: #f7f4ef; }          /* creme */
#footer { background: #1a1a2e; }                /* azul muito escuro */
```

---

## 7. Layout e Flexbox

O template usa um sistema de grid de 12 colunas baseado em Flexbox.

**Como funciona:**
```html
<div class="row">          <!-- contentor flexbox (display:flex) -->
    <div class="col-4">    <!-- 4/12 = 1/3 da largura -->
    <div class="col-8">    <!-- 8/12 = 2/3 da largura -->
    <div class="col-12">   <!-- 12/12 = largura total -->
</div>
```

**Layout responsivo:**
```html
<div class="col-4 col-6-medium col-12-small">
```
- Ecra grande: 3 colunas (col-4)
- Tablet: 2 colunas (col-6-medium)
- Telemovel: 1 coluna (col-12-small)

**Onde usamos Flexbox:**
- Menu de navegacao (#nav)
- Secao intro da Home (3 colunas iguais)
- Grelha de produtos (3 colunas / 2 colunas / 1 coluna responsivo)
- Layout colecao.html (col-8 produtos + col-4 sidebar)
- Footer (3 colunas iguais)

---

## 8. Elementos HTML usados

| Elemento | Onde | Para que serve |
|----------|------|----------------|
| `<section>` | Todas as paginas | Agrupamento semantico de conteudo |
| `<article>` | sobre.html, contactos.html | Conteudo independente e completo |
| `<nav>` | Todas as paginas | Navegacao principal |
| `<header>` | Dentro de section/article | Cabecalho da secao |
| `<footer>` | Todas as paginas | Rodape da pagina e dos cards |
| `<h1>-<h3>` | Todas as paginas | Hierarquia de titulos |
| `<p>` | Todas as paginas | Paragrafos de texto |
| `<a href>` | Todas as paginas | Hiperligacoes internas e externas |
| `<a href="mailto:">` | contactos.html, footer | Link de email |
| `<img alt="">` | Todas as paginas | Imagens com descricao alternativa |
| `<form>` | contactos.html | Formulario de contacto |
| `<input type="text">` | contactos.html | Campo de texto |
| `<input type="email">` | contactos.html | Campo de email (com validacao) |
| `<textarea>` | contactos.html | Caixa de texto multi-linha |
| `<input type="submit">` | contactos.html | Botao de envio |
| `<input type="reset">` | contactos.html | Botao de limpar |
| `<label for="">` | colecao.html, contactos.html | Etiqueta ligada ao campo |
| `<input type="radio">` | colecao.html | Seletor de cor e filtros (CSS-only) |
| `<ul>, <li>` | Todas as paginas | Listas nao ordenadas |
| `<strong>` | sobre.html | Texto com importancia semantica |
| `<details>, <summary>` | colecao.html | Accordion HTML5 nativo |

---

## 9. Efeitos hover

Adicionados no `custom.css` (seccao 10 — HOVER):

**Hover nos cards de produto:**
```css
.box {
    transition: transform 0.25s ease, box-shadow 0.25s ease;
}
.box:hover {
    transform: translateY(-5px);     /* sobe 5px */
    box-shadow: 0 8px 24px rgba(30, 58, 110, 0.15);  /* sombra navy */
}
```

**Hover nos botoes:**
```css
.button:hover {
    background: #2a4d8f !important;  /* navy mais claro */
}
```

**Hover nos links do menu:**
```css
#nav > ul > li:hover > a {
    background: #f0ede6;  /* bege quente */
}
```

**Hover nas bolinhas de cor:**
```css
.cor-dot:hover {
    opacity: 0.82;
    transform: scale(1.1);  /* bolinha cresce */
}
```

---

## 10. Funcionalidade avancada: seletor de cor

Na pagina `colecao.html`, cada produto tem um seletor de cor que troca a imagem
sem usar JavaScript — apenas HTML e CSS.

**Tecnica:** Radio Button Hack

**PASSO 1 — HTML: radio inputs invisiveis**
```html
<input type="radio" name="cor-p1" id="p1-azul" class="cor-r" checked>
<input type="radio" name="cor-p1" id="p1-verde" class="cor-r">
<input type="radio" name="cor-p1" id="p1-rosa"  class="cor-r">
```
- `type="radio"` = so um pode estar selecionado de cada vez
- `name="cor-p1"` = agrupa os 3 (p1 = produto 1)
- `class="cor-r"` = vamos esconder com CSS (`display:none`)

**PASSO 2 — HTML: wrapper + 3 imagens sobrepostas**
```html
<div class="produto-slider">
    <div class="img-wrapper">
        <img class="img-azul" src="...azul.png" alt="..." />
        <img class="img-verde" src="...verde.png" alt="..." />
        <img class="img-rosa"  src="...rosa.png"  alt="..." />
    </div>
    <div class="cor-dots">...</div>
</div>
```

**PASSO 3 — HTML: bolinhas clicaveis**
```html
<div class="cor-dots">
    <label for="p1-azul"  class="cor-dot cdot-azul"></label>
    <label for="p1-verde" class="cor-dot cdot-verde"></label>
    <label for="p1-rosa"  class="cor-dot cdot-rosa"></label>
</div>
```
`for="p1-verde"` liga a bolinha ao radio `id="p1-verde"`.

**CSS: como a troca acontece**
```css
/* Esconder os radios */
.cor-r { display: none; }

/* Estado inicial: azul visivel, verde e rosa ocultos */
.img-azul  { opacity: 1; }
.img-verde { opacity: 0; }
.img-rosa  { opacity: 0; }

/* Quando o verde for selecionado: */
#p1-verde:checked ~ .produto-slider .img-verde { opacity: 1; }
#p1-verde:checked ~ .produto-slider .img-azul  { opacity: 0; }
```

**O operador ~** (sibling combinator) = "seleciona o elemento que e irmao e vem depois"  
**REGRA:** os radio inputs tem de estar ANTES do .produto-slider no HTML.

**Porque nao usar JavaScript?**  
E um exercicio de HTML/CSS puro. Demonstra que CSS consegue interatividade
sem precisar de programacao JavaScript.

---

## 11. Galeria de vistas (produto 1)

O produto 1 (Camisola ML s/ Capuz) tem uma galeria adicional com 3 vistas:
frente, lateral e costas. Funciona com a mesma tecnica de radio hack.

```html
<!-- Radios de vista (ANTES do .produto-slider) -->
<input type="radio" name="vista-p1" id="p1-v1" class="vista-r" checked>
<input type="radio" name="vista-p1" id="p1-v2" class="vista-r">
<input type="radio" name="vista-p1" id="p1-v3" class="vista-r">

<!-- Setas: labels ligadas aos radios de vista -->
<label for="p1-v2" class="seta-p1 seta-next sp1-v1-next">&#8250;</label>

<!-- Slides sobrepostos -->
<div class="slide-p1 sp1-v1">...</div>
<div class="slide-p1 sp1-v2">...</div>
<div class="slide-p1 sp1-v3">...</div>
```

CSS que controla qual slide esta visivel:
```css
.slide-p1 { position: absolute; inset: 0; display: none; }
#p1-v1:checked ~ .produto-slider .sp1-v1 { display: block; }
#p1-v2:checked ~ .produto-slider .sp1-v2 { display: block; }
```

---

## 12. Filtros CSS-only

Na colecao, os botoes de filtro na sidebar escondem/mostram produtos
sem JavaScript. Radio inputs ficam ANTES do `.container` em `#main`.

```html
<section id="main">
    <!-- Radios ANTES do container -->
    <input type="radio" name="filtro" id="f-todos" class="filtro-r" checked>
    <input type="radio" name="filtro" id="f-oi"    class="filtro-r">
    ...
    <div class="container">
        ...
        <div class="col-6 col-12-small produto cat-oi cat-homem">
```

CSS que filtra:
```css
.filtro-r { display: none; }
/* :not(.cat-oi) = produtos que NAO sao da categoria OI */
#f-oi:checked ~ .container .produto:not(.cat-oi) { display: none; }
```

Os botoes de filtro sao labels ligadas aos radios por `for/id`.

---

## 13. Accordion da sidebar

Na sidebar da colecao, usamos `<details>` e `<summary>` com classes proprias:

```html
<details class="filter-group" open>
    <summary class="filter-title">Outono/Inverno</summary>
    <ul class="filter-list">
        <li>Camisola ML s/ Capuz</li>
        ...
    </ul>
</details>
```

- Clicar no `<summary>` expande/colapsa automaticamente
- Sem JavaScript — o browser faz tudo
- `open` = atributo que indica que comeca expandido
- CSS adiciona seta ▾ que roda ao abrir/fechar

```css
.filter-title::after { content: '▾'; }
.filter-group[open] .filter-title::after { transform: rotate(180deg); }
```

---

## 14. Requisitos cumpridos

| Requisito | Cumprido | Onde |
|-----------|----------|------|
| HTML5 semantico | Sim | Todas as paginas |
| CSS externo | Sim | custom.css + main.css |
| Estrutura multipagina com navegacao | Sim | 4 paginas ligadas |
| Flexbox no menu e layout | Sim | nav, grid de colunas |
| Conteudos proprios (texto + imagens) | Sim | Todas as paginas |
| Alteracao de cores | Sim | custom.css seccoes 3-8 |
| Tipografia definida | Sim | custom.css seccao 1 |
| Elementos HTML variados | Sim | Ver tabela secao 8 |
| Hover effects | Sim | custom.css seccao 10 |
| Colunas (multi-coluna) | Sim | col-4, col-6, col-8 |
| Sem Bootstrap/Tailwind | Sim | CSS puro |
| Interatividade HTML/CSS | Sim | seletor de cor, filtros, accordion |

---

## 15. Como estudar este projeto

**Para perceber o que foi alterado:**  
Abre `assets/css/custom.css` — esta tudo comentado e dividido em 14 seccoes.

**Para perceber a ordem de construcao:**  
Ve o historico do git:
```
git log --oneline
```

**Os commits mais importantes para explicar:**
- Commits 1-6: estrutura base e setup
- Commits 7-12: tipografia e cores (CSS)
- Commits 13-17: conteudo da Home
- Commits 18-21: componentes CSS e outras paginas
- Commits 22-26: colecao.html estatica
- Commits 27-28: seletor de cor (a parte avancada)
- Commit 29: apresentacao.md
- Commit 30: correcoes visuais finais

**Para a apresentacao, pratica estas perguntas:**
- "O que e o main.css e o custom.css?"
- "Porque usas 2 ficheiros CSS em vez de um?"
- "O que e Flexbox e onde usas?"
- "Como funciona o hover nos cards?"
- "O que faz o `<details>/<summary>`?"
- "Como troca a imagem ao clicar na bolinha?" (a pergunta dificil)
- "Porque os radio inputs estao antes do .container em #main?"
- "O que e o operador ~ em CSS?"

**Resposta para a pergunta sobre os 2 ficheiros CSS:**  
`main.css` = template original intacto (para mostrar que respeitas o trabalho original).  
`custom.css` = tudo o que fizeste tu (para a stora ver claramente o que fizeste).  
Se pusesses tudo junto no main.css, era impossivel distinguir o que era original e o que tu fizeste.

---

*Trabalho realizado para TP2 de Multimédia | ESTG/IPVC 2025/2026*
