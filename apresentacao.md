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
11. [Accordion da sidebar](#11-accordion-da-sidebar)
12. [Requisitos cumpridos](#12-requisitos-cumpridos)
13. [Guia de estudo — commits a ver e perguntas a praticar](#13-guia-de-estudo)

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
|   |   └-- fontawesome-all.min.css
|   └-- js/                  ← scripts do template (NAO modificados)
|
└-- images/
    |-- pic01.jpg a pic10.jpg  ← placeholders do template
    └-- imag_finais/           ← imagens reais dos produtos
```

**Ponto fundamental:**  
`main.css` = template original intacto  
`custom.css` = tudo o que foi alterado/criado

**Porque dois ficheiros CSS?**  
Se pusessemos tudo no `main.css`, era impossivel distinguir o que era original
e o que fizemos nos. Com dois ficheiros, basta abrir o `custom.css` para ver
exatamente o nosso trabalho.

---

## 4. Paginas do site

### index.html — Home
- Header branco com borda navy + logo em Cormorant Garamond
- Banner hero: fundo navy escuro (#0d1b3e), slogan italico, subtitulo dourado
- Secao intro com 3 colunas de icones (Flexbox)
- Grelha de 6 produtos em destaque (col-4, responsiva)
- Secao de 2 novidades (col-6)
- Footer azul escuro com 3 colunas

### colecao.html — Colecao
- Layout 2 colunas: produtos (col-8) + sidebar (col-4)
- 8 produtos em 2 colecoes (OI + PV)
- Seletor de cor CSS-only em todos os produtos (radio button hack)
- Sidebar com accordion HTML5 nativo (`<details>/<summary>`)

### sobre.html — Sobre
- Layout sem sidebar (largura total — classe `no-sidebar`)
- Historia da marca, valores, materiais

### contactos.html — Contactos
- Formulario de contacto com validacao nativa do browser
- Informacoes de contacto

---

## 5. Tipografia

Importado no `<head>` de todas as paginas via Google Fonts:
- **Cormorant Garamond** — serif elegante para titulos
- **Josefin Sans** — sans-serif geometrica para texto e menus

```css
/* custom.css — seccao 1 */
h1, h2, h3, h4, h5, h6 {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-weight: 600;
}

body, input, textarea, select {
    font-family: 'Josefin Sans', 'Source Sans Pro', sans-serif !important;
    font-size: 13.5pt;
    line-height: 1.8em;
}
```

**Contraste serif/sans-serif:** hierarquia visual clara entre titulos e texto  
**`!important`:** necessario para ter prioridade sobre a fonte do template (Source Sans Pro)

---

## 6. Paleta de cores

| Nome | Hexadecimal | Uso |
|------|-------------|-----|
| Navy | `#1e3a6e` | Borda do header, nav ativo, links, preco |
| Navy hover | `#2a4d8f` | Hover de botoes |
| Navy banner | `#0d1b3e` | Fundo do banner hero |
| Creme | `#f7f4ef` | Fundo do #main |
| Dourado | `#c9a84c` | Subtitulo do banner, titulos do footer |
| Footer | `#1a1a2e` | Fundo do rodape |

Alteracoes no `custom.css` (seccoes 3 a 8):
```css
#header  { border-bottom: solid 2px #1e3a6e; }  /* borda navy, fundo branco */
#banner  { background-color: #0d1b3e; }          /* hero navy escuro */
#main    { background-color: #f7f4ef; }          /* creme */
#footer  { background: #1a1a2e; }                /* azul muito escuro */
```

---

## 7. Layout e Flexbox

O template usa um sistema de grid de 12 colunas baseado em Flexbox.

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

**Onde usamos:**
- Menu de navegacao
- 3 colunas da intro (Home)
- Grelha de produtos (Home e Colecao)
- Layout colecao.html: col-8 produtos + col-4 sidebar
- Footer com 3 colunas

---

## 8. Elementos HTML usados

| Elemento | Onde | Para que serve |
|----------|------|----------------|
| `<section>` | Todas as paginas | Agrupamento semantico |
| `<article>` | sobre.html, contactos.html | Conteudo independente |
| `<nav>` | Todas as paginas | Navegacao principal |
| `<header>` | Dentro de section/article | Cabecalho de secao |
| `<footer>` | Todas as paginas | Rodape da pagina e dos cards |
| `<h1>` a `<h3>` | Todas as paginas | Hierarquia de titulos |
| `<p>` | Todas as paginas | Paragrafos de texto |
| `<a href>` | Todas as paginas | Hiperligacoes |
| `<a href="mailto:">` | contactos.html, footer | Link de email |
| `<img alt="">` | Todas as paginas | Imagens acessiveis |
| `<form>` | contactos.html | Formulario de contacto |
| `<input type="text">` | contactos.html | Campo de texto |
| `<input type="email">` | contactos.html | Campo email (validacao automatica) |
| `<textarea>` | contactos.html | Caixa de texto multi-linha |
| `<input type="submit">` | contactos.html | Botao de envio |
| `<input type="reset">` | contactos.html | Botao de limpar |
| `<label for="">` | colecao.html, contactos.html | Etiqueta associada a campo |
| `<input type="radio">` | colecao.html | Seletor de cor (CSS-only) |
| `<ul>, <li>` | Todas as paginas | Listas |
| `<strong>` | sobre.html | Texto com importancia semantica |
| `<details>, <summary>` | colecao.html | Accordion HTML5 nativo |

---

## 9. Efeitos hover

Adicionados no `custom.css` (seccao 10 — HOVER):

**Cards de produto — sobem ao hover:**
```css
.box {
    transition: transform 0.25s ease, box-shadow 0.25s ease;
    /* transition: animacao suave de 250 milissegundos */
}
.box:hover {
    transform: translateY(-5px);
    /* translateY(-5px) = move 5 pixels para cima */
    box-shadow: 0 8px 24px rgba(30, 58, 110, 0.15);
    /* sombra navy a 15% de opacidade */
}
```

**Botoes — ficam mais claros:**
```css
.button:hover { background: #2a4d8f !important; }
```

**Menu — fundo bege ao hover:**
```css
#nav > ul > li:hover > a { background: #f0ede6; }
```

**Bolinhas de cor — crescem ao hover:**
```css
.cor-dot:hover { opacity: 0.82; transform: scale(1.1); }
```

---

## 10. Funcionalidade avancada: seletor de cor

Na pagina `colecao.html`, cada produto tem um seletor de cor que troca a imagem
sem usar JavaScript — apenas HTML e CSS.

**Tecnica:** Radio Button Hack

### PASSO 1 — HTML: radio inputs invisiveis
```html
<input type="radio" name="cor-p1" id="p1-azul" class="cor-r" checked>
<input type="radio" name="cor-p1" id="p1-verde" class="cor-r">
<input type="radio" name="cor-p1" id="p1-rosa"  class="cor-r">
```
- `type="radio"`: so um pode estar selecionado de cada vez (mesmo `name`)
- `class="cor-r"`: vamos esconder com CSS (`display:none`)
- `checked`: azul e a cor por omissao

### PASSO 2 — HTML: wrapper com 3 imagens sobrepostas
```html
<div class="produto-slider">
    <div class="img-wrapper">
        <img class="img-azul" src="...azul.png" alt="..." />
        <img class="img-verde" src="...verde.png" alt="..." />
        <img class="img-rosa"  src="...rosa.png"  alt="..." />
    </div>
    ...
</div>
```

### PASSO 3 — HTML: bolinhas clicaveis (labels)
```html
<div class="cor-dots">
    <label for="p1-azul"  class="cor-dot cdot-azul"></label>
    <label for="p1-verde" class="cor-dot cdot-verde"></label>
    <label for="p1-rosa"  class="cor-dot cdot-rosa"></label>
</div>
```
`for="p1-verde"` liga a bolinha ao radio `id="p1-verde"` — clicar na bolinha
e o mesmo que clicar diretamente no radio.

### CSS: como a troca acontece
```css
/* Esconder os radios */
.cor-r { display: none; }

/* Estado inicial */
.img-azul  { opacity: 1; }   /* visivel */
.img-verde { opacity: 0; }   /* oculto */
.img-rosa  { opacity: 0; }   /* oculto */

/* Quando o verde e selecionado: */
#p1-verde:checked ~ .produto-slider .img-verde { opacity: 1; }
#p1-verde:checked ~ .produto-slider .img-azul  { opacity: 0; }
```

**O operador ~** (sibling combinator) = seleciona o elemento que e irmao
e vem a seguir no HTML.

**Regra obrigatoria:** os radio inputs tem de estar ANTES do `.produto-slider`
no HTML para o `~` funcionar.

---

## 11. Accordion da sidebar

Na sidebar da colecao, usamos `<details>` e `<summary>` — elementos HTML5 nativos:

```html
<details class="filter-group" open>
    <summary class="filter-title">Outono/Inverno</summary>
    <ul class="filter-list">
        <li>Camisola ML s/ Capuz</li>
        <li>Camisola ML c/ Capuz</li>
        <li>Calcas Fato de Treino</li>
    </ul>
</details>
```

- Clicar no `<summary>` expande/colapsa automaticamente — sem JavaScript
- O atributo `open` faz o accordion comecar expandido
- CSS adiciona uma seta ▾ que roda ao abrir/fechar:

```css
.filter-title::after { content: '▾'; }
.filter-group[open] .filter-title::after { transform: rotate(180deg); }
```

---

## 12. Requisitos cumpridos

| Requisito | Cumprido | Onde |
|-----------|----------|------|
| HTML5 semantico | Sim | Todas as paginas |
| CSS externo separado | Sim | custom.css + main.css |
| Website multipagina com navegacao | Sim | 4 paginas ligadas |
| Flexbox para layout | Sim | nav, grid, footer |
| Conteudos proprios (texto + imagens) | Sim | Todas as paginas |
| Cores personalizadas | Sim | custom.css seccoes 3-8 |
| Tipografia definida | Sim | custom.css seccao 1 |
| Elementos HTML variados | Sim | Ver tabela seccao 8 |
| Efeitos hover | Sim | custom.css seccao 10 |
| Layout multi-coluna | Sim | col-4, col-6, col-8 |
| Sem Bootstrap/Tailwind | Sim | CSS puro |

---

## 13. Guia de estudo

### Commits a ver no historico

Para ver o historico: `git log --oneline`

| Commits | O que estudar |
|---------|---------------|
| 1 a 3 | Setup inicial — estrutura de pastas, main.css e custom.css vazios |
| 4 a 6 | Como o template funciona antes de qualquer alteracao |
| 7 a 9 | Tipografia: como se importa Google Fonts e onde se aplica no CSS |
| 10 a 12 | Cores: o que muda no header, banner, main, footer |
| 13 a 17 | index.html: secao a secao — banner, intro, destaques, novidades, footer |
| 18 a 21 | sobre.html e contactos.html: layout no-sidebar, formulario, semantica |
| 22 a 24 | colecao.html: estrutura base, sidebar, accordion |
| 25 a 26 | Seletor de cor: HTML dos radios e imagens sobrepostas |
| 27 a 28 | Seletor de cor: CSS com sibling combinator ~ |

**Como ver um commit especifico:**
```
git show <hash-do-commit>
```
(o hash e o codigo curto que aparece no `git log --oneline`, ex: `9f8806f`)

---

### Perguntas a praticar em voz alta

**Sobre a estrutura:**
- "O que e o `main.css` e o `custom.css`? Porque tens dois ficheiros?"
- "O que e o template Dopetrope e o que alteraste nele?"

**Sobre Flexbox:**
- "O que e Flexbox e onde usas no site?"
- "O que faz `class="col-4 col-6-medium col-12-small"`?"

**Sobre CSS:**
- "Como funciona o hover nos cards de produto?"
- "O que e a propriedade `transition` e para que serve?"
- "O que e `!important` e porque o usas nos botoes?"

**Sobre HTML semantico:**
- "O que e um elemento semantico? Da exemplos no teu site."
- "Qual a diferenca entre `<section>` e `<article>`?"
- "Para que serve o atributo `alt` nas imagens?"

**Sobre o seletor de cor (a pergunta dificil):**
- "Como troca a imagem ao clicar na bolinha de cor?"
- "Para que serve o `for` no `<label>`?"
- "O que e o operador `~` em CSS?"
- "Porque os radio inputs tem de estar antes do `.produto-slider`?"

**Sobre o accordion:**
- "O que faz o elemento `<details>` em HTML?"
- "O que e o `<summary>` e porque e clicavel?"
- "Precisas de JavaScript para o accordion funcionar? Porquê?"

---

*Trabalho realizado para TP2 de Multimédia | ESTG/IPVC 2025/2026*
