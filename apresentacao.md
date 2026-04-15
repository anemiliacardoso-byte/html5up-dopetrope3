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
13. [Como estudar este projeto](#13-como-estudar-este-projeto)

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
- Logo + navegacao no header
- Banner hero com slogan
- Secao intro com 3 colunas (icones + texto)
- Grelha de 6 produtos em destaque
- Secao de novidades com 2 artigos
- Footer com 3 colunas

### colecao.html — Colecao
- Layout 2 colunas: produtos (8/12) + sidebar (4/12)
- 8 produtos organizados em 2 colecoes (OI + PV)
- Seletor de cor CSS-only (radio button hack)
- Sidebar com accordion HTML5 nativo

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

Aplicado no `custom.css` (seccao 1):
```css
h1, h2, h3, h4, h5, h6 {
    font-family: 'Cormorant Garamond', Georgia, serif;
}
body, p, li, input, textarea {
    font-family: 'Josefin Sans', sans-serif;
}
#nav a {
    text-transform: uppercase;
    letter-spacing: 0.08em;
}
```

**Cormorant Garamond:** fonte serif elegante para titulos — adequada para marca vintage  
**Josefin Sans:** sans-serif geometrica para texto e menus — legivel e moderna  
**Contraste serif/sans-serif:** hierarquia visual clara entre titulos e texto

---

## 6. Paleta de cores

| Nome | Hexadecimal | Uso |
|------|-------------|-----|
| Navy | `#1e3a6e` | Header, botoes, links, preco |
| Navy claro | `#2a4d8f` | Hover de botoes e links |
| Creme | `#f7f4ef` | Fundo do #main |
| Dourado | `#c9a84c` | Subtitulo do banner, detalhe |
| Footer | `#1a1a2e` | Fundo do rodape |
| Texto | `#252122` | Cor base do texto |

Alteracoes feitas no `custom.css` (seccao 2):
```css
#header { background-color: #1e3a6e; }   /* era vermelho no template */
#main   { background-color: #f7f4ef; }   /* era cinza claro */
#footer { background-color: #1a1a2e; }   /* era claro no template */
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
| `<label for="">` | contactos.html | Etiqueta ligada ao campo |
| `<ul>, <li>` | Todas as paginas | Listas nao ordenadas |
| `<strong>` | sobre.html | Texto com importancia semantica |
| `<details>, <summary>` | colecao.html | Accordion HTML5 nativo |

---

## 9. Efeitos hover

Adicionados no `custom.css` (seccao 3):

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
    background-color: #2a4d8f;  /* navy mais claro */
}
```

**Hover nos links do menu:**
```css
#nav > ul > li > a:hover {
    background-color: #2a4d8f;
}
```

**Hover nas bolinhas de cor:**
```css
.cor-dot:hover {
    transform: scale(1.2);  /* bolinha cresce */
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

**PASSO 2 — HTML: 3 imagens sobrepostas**
```html
<div class="img-wrapper">
    <img class="img-azul" src="...azul.png" alt="..." />
    <img class="img-verde" src="...verde.png" alt="..." />
    <img class="img-rosa"  src="...rosa.png" alt="..." />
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

/* As 3 imagens ficam sobrepostas */
.img-wrapper img { position: absolute; inset: 0; opacity: 0; }
.img-azul { opacity: 1; }  /* azul visivel por omissao */

/* Quando o verde for selecionado: */
#p1-verde:checked ~ .img-wrapper .img-verde { opacity: 1; }
#p1-verde:checked ~ .img-wrapper .img-azul  { opacity: 0; }
```

**O operador ~** (sibling combinator) = "seleciona o elemento que e irmao e vem depois"  
**REGRA:** os radio inputs tem de estar ANTES do .img-wrapper no HTML.

---

## 11. Accordion da sidebar

Na sidebar da colecao, usamos `<details>` e `<summary>` — elementos HTML5 nativos:

```html
<details open>               <!-- "open" = comeca aberto -->
    <summary>Outono/Inverno</summary>
    <ul>
        <li>Camisola ML s/ Capuz</li>
        ...
    </ul>
</details>
```

- Clicar no `<summary>` expande/colapsa automaticamente
- Sem JavaScript — o browser faz tudo
- `open` = atributo que indica que comeca expandido

Estilizado no `custom.css` (seccao 4).

---

## 12. Requisitos cumpridos

| Requisito | Cumprido | Onde |
|-----------|----------|------|
| HTML5 semantico | Sim | Todas as paginas |
| CSS externo | Sim | custom.css + main.css |
| Estrutura multipagina com navegacao | Sim | 4 paginas ligadas |
| Flexbox no menu e layout | Sim | nav, grid de colunas |
| Conteudos proprios (texto + imagens) | Sim | Todas as paginas |
| Alteracao de cores | Sim | custom.css seccao 2 |
| Tipografia definida | Sim | custom.css seccao 1 |
| Elementos HTML variados | Sim | Ver tabela secao 8 |
| Hover effects | Sim | custom.css seccao 3 |
| Colunas (multi-coluna) | Sim | col-4, col-6, col-8 |
| Sem Bootstrap/Tailwind | Sim | CSS puro |

---

## 13. Como estudar este projeto

**Para perceber o que foi alterado:**  
Abre `assets/css/custom.css` — esta tudo comentado e dividido em 5 seccoes.

**Para perceber a ordem de construcao:**  
Vê o historico do git:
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

**Para a apresentacao, pratica estas perguntas:**
- "O que e o main.css e o custom.css?"
- "Porque usas 2 ficheiros CSS em vez de um?"
- "O que e Flexbox e onde usas?"
- "Como funciona o hover nos cards?"
- "O que faz o `<details>/<summary>`?"
- "Como troca a imagem ao clicar na bolinha?" (a pergunta dificil)

---

*Trabalho realizado para TP2 de Multimédia | ESTG/IPVC 2025/2026*
