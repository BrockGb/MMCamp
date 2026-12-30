# MM Camp 2027 — Landing page de patrocínio

Landing page estática de página única para captação de patrocinadores do **MM Camp**, camp de vôlei idealizado por **Michelle e Monique Pavão** — Praia Clube, Uberlândia (MG), 15 e 16 de maio de 2027.

Todo o conteúdo, a identidade e as imagens vêm do único anexo recebido: `Charles_ MM Camp Sponsorship Kit.pdf` (21 páginas). O projeto foi construído do zero, sem reaproveitar código, textos, cores, fontes, pessoas ou imagens de projetos anteriores.

> **Escopo:** o PDF anexado não é o material de uma nova atleta; é o **kit de patrocínio do MM Camp**, com as gêmeas Michelle e Monique Pavão. A página foi construída como landing page de patrocínio do camp, fiel ao kit. Essa decisão está registrada em `PENDENCIAS.md`.

---

## 1. Visão geral

- **Formato:** um único `index.html` com CSS e JavaScript inline. Sem framework, sem build, sem dependências externas em runtime.
- **Idioma:** `pt-BR`.
- **Estrutura:** 14 blocos na ordem solicitada — header fixo, hero, marquee, manifesto, pilares, galeria infinita, “Dentro do Camp”, “O Camp”, liderança, cotas, FAQ, CTA final, footer e CTA fixa mobile + lightbox.
- **Conversão:** todos os CTAs de patrocínio abrem o e-mail `contato@merakicamps.com.br` com assunto pré-preenchido (`mailto:`). Não há backend, formulário ou pixel de terceiros.
- **Peso da página (sem previews e sem a prancha-fonte do logo):** aproximadamente **1,6 MB** em runtime — `index.html` 127 KB (≈27 KB com gzip), imagens 1.328 KB (758 KB de imagens de conteúdo + 569 KB das 19 fotos da galeria) e fontes 151 KB.
- **Sem vídeo:** o kit não traz vídeo; o bloco “Dentro do Camp” usa um carrossel de fotos 9:16 com três slides do próprio kit + link para o Instagram `@mmcamp.volei`.

---

## 2. Direção de arte

**Conceito:** *“Pôster esportivo editorial: o clima de quadra do kit MM Camp vira blocos de arquibancada, tipografia condensada gigante e recortes em movimento sobre malha lilás, com dourado de pódio como acento de conquista.”*

O que isso significa na prática:

- **Malha lilás/creme** como base clara e **roxo profundo** como base editorial; **berry** e **ouro** funcionam como acentos de ação e conquista.
- **Blocos “placar/ticket”** com cantos arredondados, sombra dura deslocada e etiquetas rotacionadas (datas, edição, 60 atletas).
- **Listras diagonais de quadra** e **halftone de pontos** como texturas gráficas discretas, nunca como preenchimento decorativo aleatório.
- **Tipografia condensada em escala de pôster** (títulos em caixa alta, itálico berry/ouro nas palavras-chave).
- **Recortes de atletas em movimento** sobre painéis gráficos; fotos documentais (jogos, seleção, bastidores) em cartões com moldura arredondada.
- **Moldura de “quadra”**: molduras quadradas arredondadas rotacionadas, presentes no painel do hero e no CTA final.
- **Sem os elementos proibidos do projeto antigo:** nenhuma cor `#f4167c`, `#4b16e8`, `#f9cfe4`, `#e6dcfd`, `#17122a`, `#f8f6fa`; nenhum gradiente rosa→roxo antigo; nenhuma fonte Anton, Playfair Display, Space Mono, Poppins ou Manrope; nenhum círculo gradiente atrás de atleta, “X”, arcos concêntricos, números-fantasma 01–08, pílulas gradientes ou blobs/glows; nenhum texto, pessoa, logo, foto ou componente do projeto anterior.

### 2.1 Paleta e tokens

| Token | Hex | Uso principal |
|---|---|---|
| `--orchid` | `#8556A4` | Roxo institucional do kit, detalhes e gradientes |
| `--orchid-ink` | `#6B3E8C` | Textos de apoio sobre lilás (contraste 6,75:1) |
| `--orchid-deep` | `#591B7B` | Gradiente escuro e blocos de contraste |
| `--berry` | `#D91A80` | Botão primário, acento de ação (branco sobre berry 4,76:1) |
| `--berry-ink` | `#B0156E` | Ênfase em texto sobre lilás (5,72:1) |
| `--magenta` | `#C81E86` | Gradientes e detalhes |
| `--plum` | `#2B1238` | Texto principal e fundos escuros |
| `--plum-2` | `#3A1355` | Superfícies escuras secundárias |
| `--lilac` | `#F4ECF6` | Fundo de seções claras alternadas |
| `--lilac-2` | `#E9DAEE` | Bordas e superfícies auxiliares |
| `--cream` | `#FFF7FB` | Fundo base e texto sobre escuro |
| `--lilac-mid` | `#D9A7DF` | Acentos ilustrativos |
| `--blush` | `#FCD7EB` | Acentos ilustrativos |
| `--gold` | `#F7D46B` | Conquista, CTA final, detalhes (11,70:1 sobre plum) |
| `--gold-soft` | `#FBE7AE` | Acento suave |

**Gradientes principais (do kit):**

```css
--grad-cover: linear-gradient(180deg, #8556A4 0%, #B36BA9 52%, #F072A9 100%);
--grad-dark:  linear-gradient(135deg, #591B7B 0%, #7F2A8F 52%, #B9218C 100%);
--grad-cta:   linear-gradient(118deg, #2B1238 0%, #591B7B 36%, #8556A4 66%, #D91A80 100%);
```

Contrastes verificados: branco sobre orchid 5,43:1; branco sobre berry 4,76:1; `berry-ink` sobre lilás 5,72:1; `orchid-ink` sobre lilás 6,75:1; ouro sobre plum 11,70:1.

### 2.2 Tipografia

O kit usa Anton (barrada pelas regras do projeto). A substituição manteve o tom condensado de pôster esportivo com três famílias self-hosted, todas em `assets/fonts/` (WOFF2, subset latin, via `@fontsource`):

| Família | Pesos/estilos | Papel |
|---|---|---|
| **Barlow Condensed** | 700, 800, 800 itálico, 900 | Títulos, números, labels de botão, marcações |
| **Arimo** | 400, 400 itálico, 700 | Texto corrido, leads, listas, FAQ |
| **IBM Plex Sans** | 600 | Eyebrows, navegação e micro-labels em caixa alta |

- `font-display: swap` em todas as faces.
- Preload das duas fontes críticas (`barlow-condensed-800-normal` e `arimo-400-normal`) e da imagem LCP do hero.
- Fallbacks locais: `Arial Narrow`/`Impact` para display; `Arial`/`Helvetica` para corpo.

---

## 3. Estrutura da página (14 blocos)

| # | Bloco | ID / elemento | Conteúdo e comportamento |
|---|---|---|---|
| 01 | Header fixo | `.site-header#topo` | Logo `MM Camp`, navegação (Manifesto, Pilares, Na quadra, O Camp, Liderança, Cotas, FAQ), CTA em pílula “Quero patrocinar” e botão hambúrguer ≤960 px. Fica com fundo blur + linha inferior após 24 px de rolagem. Em ≤620 px o CTA do header dá lugar à barra fixa inferior. |
| 02 | Hero | `#inicio` | `min-height: 100svh`, duas colunas. Label de data/cidade, H1 “Duas gêmeas. Um propósito.”, subtítulo em duas linhas com destaque, lead, dois CTAs (“Ver cotas de patrocínio” e “Como chegar” → Google Maps) e linha de prova “Campeãs da Superliga 25/26 · Praia Clube, Uberlândia (MG)”. Recorte da atleta em WebP com `fetchpriority="high"`, sem lazy. |
| 03 | Marquee | `.marquee` | Cinco frases em faixa berry, rolagem CSS infinita de 34 s; 52 s com `prefers-reduced-motion`. Grupo duplicado com `aria-hidden="true"`. |
| 04 | Manifesto | `#manifesto` | Palavra gigante “LEGADO” em contorno ao fundo (decorativa), duas colunas no desktop: copy + citação do kit à esquerda, mosaico de 4 imagens à direita. Abaixo de 1200 px o mosaico desce para baixo do texto; em ≤620 px vira grade 2×2. |
| 05 | Pilares | `#pilares` | Três cartões com imagem, número, kicker, título e lista: Pilar técnico (“Fundamento e tática”), Pilar de conexão (“A experiência de quem viveu”) e Pilar de propósito (“Formação que fica” — ver decisão editorial em `PENDENCIAS.md`). |
| 06 | Galeria infinita | `#na-quadra` | 19 imagens únicas em proporção 4:5, faixa roxa escura, rolagem infinita de 104 s; pausa em `:hover` e `:focus-within`; grupo duplicado com `aria-hidden` e `tabindex="-1"`. Lightbox com contador, legenda, setas, fechamento por Esc/clique fora/botão, trava de rolagem e devolução de foco. Com movimento reduzido, a faixa vira rolagem horizontal manual (sem duplicata). |
| 07 | Dentro do Camp | `#dentro-do-camp` | Bloco escuro em gradiente com a programação real de sábado e domingo (5 blocos), mais carrossel vertical 9:16 com 3 fotos do kit, contador, legenda, setas, dots, avanço automático de 5,2 s (pausa em hover/foco/aba oculta) e CTA “Ver mais no Instagram”. **Fallback de vídeo:** o kit não tem vídeo. |
| 08 | O Camp | `#o-camp` | Foto ilustrativa de túnel de arena (`espaco.webp`), selo “1ª edição · 2027”, etiqueta “Praia Clube — Uberlândia (MG) · 15 e 16 de maio de 2027” e ficha técnica com local/data, público, capacidade, formato, realização e visão de expansão. |
| 09 | Liderança | `#lideranca` | Duas carreiras (Michelle e Monique) com foto, tags, biografia e fatos-chave; faixa escura “Juntas pela Seleção” com 2013, José Roberto Guimarães, Exército Brasileiro (2010), títulos militares e os 7 títulos pela Seleção; 4 números de audiência (201,6 mil+ seguidores combinados no Instagram, 21,8 mil no TikTok, 300 mil+ contas/mês, +200 matérias). |
| 10 | Cotas | `#cotas` | Chips de condições comerciais, 5 motivos para patrocinar, card Ouro em destaque (gradiente, full-width), cards Bronze e Prata lado a lado, notas de rodapé do kit e CTAs `mailto:` com assunto por cota. |
| 11 | FAQ | `#faq` | Acordeão de 4 perguntas; apenas uma aberta por vez, primeira aberta por padrão; animação `grid-template-rows: 0fr → 1fr` em 0,35 s; ícone “+” gira 45°; `aria-expanded`, `aria-controls` e `inert` nos painéis fechados. |
| 12 | CTA final | `#contato` | Faixa full-width no gradiente de CTA, headline “Um novo capítulo, junto com você.”, texto, botões “Falar com a equipe” (`mailto:`) e “Rever as cotas” (`#cotas`), linha de metadados (cotas desde R$ 1.500 · patrocínio, apoio e permuta sob consulta · Praia Clube 2027). |
| 13 | Footer | `#rodape` | Logo em cartão creme, assinatura “O vôlei forma. O legado fica.”, texto sobre o camp, navegação, contatos, redes das atletas e do camp, créditos de realização e linha de direitos. |
| 14 | CTA fixa mobile + lightbox | `.mobile-cta`, `#lightbox` | Barra fixa inferior até 620 px com “Cotas desde R$ 1.500 / por edição” e botão “Quero patrocinar”; em ≤380 px o texto é ocultado e o botão ocupa a largura. Lightbox em `role="dialog"` com armadilha de foco. |

**Ordem da navegação:** Manifesto → Pilares → Na quadra → O Camp → Liderança → Cotas → FAQ, acompanhando a ordem das seções na página.

---

## 4. Dados extraídos do kit (página a página)

| Pág. | Conteúdo do kit | Onde entrou na página |
|---|---|---|
| 1 | Capa / identidade visual MM Camp | Paleta, logo, direção de arte |
| 2 | “Duas histórias, um propósito” | Conceito do H1 e do OG image |
| 3 | Irmãs gêmeas, nascidas no Rio de Janeiro; vôlei aos 12 anos; base do Fluminense | Manifesto, Liderança |
| 4 | Profissionalismo aos 17; Monique pelo Macaé Sports, Michelle pelo Rexona-Ades | Cards de Liderança |
| 5 | Trajetória de Monique; títulos pelo Rexona/Sesc; clubes; hoje Dentil Praia Clube, campeã da Superliga 25/26 | Card de Monique |
| 6 | Trajetória de Michelle; 4 temporadas no Rexona; clubes; 8 temporadas no Praia Clube, 10+ títulos estaduais, Supercopa, 4º no Mundial de Clubes 2018, Paulista pelo Osasco; hoje campeã e MVP da Final 25/26 | Card de Michelle |
| 7 | 2013, convite para a Seleção com José Roberto Guimarães | Faixa “Juntas pela Seleção” |
| 8 | 2010, Terceiro Sargento do Exército; Michelle pentacampeã Mundial Militar (2010–2016), Monique tricampeã (2010–2012); 7 títulos pela Seleção principal | Faixa “Juntas pela Seleção” |
| 9 | Mais de 20 anos de carreira; nova missão de compartilhar conhecimento e experiências | Manifesto, CTA final |
| 10 | “Nasce o MM Camp”; local e data, público 12–18 anos, até 60 atletas / 2 grupos de até 30, sábado e domingo manhã e tarde sem pernoite, realização | Hero, O Camp, FAQ, pilar 03, JSON-LD |
| 11 | “Um legado que continua em quadra…” | Citação do Manifesto, palavra “LEGADO” ao fundo |
| 12 | Pilares técnico e de conexão com listas de entregas e frase de apoio | Pilares 01 e 02 |
| 13 | Programação de sábado e domingo; modelo replicável; expansão RJ/SP/BH; calendário trimestral/semestral | Dentro do Camp, O Camp, pilar 03 |
| 14 | Audiência: 201,6 mil+ seguidores combinados no Instagram (@monique_pavao 95,1 mil; @michelle_pavao 106,5 mil); 21,8 mil no TikTok @gemeasdovolei; 300 mil+ contas alcançadas/mês | Bloco de audiência na Liderança |
| 15 | +200 matérias juntas na carreira | Bloco de audiência |
| 16 | 5 motivos para patrocinar | Seção Cotas (“Por que patrocinar”) |
| 17 | **Cotas com valores por edição:** Bronze R$ 1.500 (Apoio, até 4 marcas), Prata R$ 4.000 (Parceiro, até 2 marcas), Ouro R$ 8.000 (Master, exclusiva 1 marca por edição), entregas detalhadas e nota de pacote de 2 edições com 15% de desconto / permuta sob consulta | Cards de cotas, chips, FAQ, JSON-LD `Offers` |
| 18 | “Vamos marcar uma reunião?”; e-mail, site e Instagram | CTA final, footer, CTAs `mailto:` |
| 19 | Foto de encerramento das atletas | Acervo de imagens (galeria/manifesto) |
| 20 | Assinatura visual MM Camp + logos realizadores | Logo recriado em WebP, footer, favicon, OG image |
| 21 | **Segunda versão de cotas:** sem valores e com entregas diferentes; nota “Cotas e condições comerciais a definir conforme o perfil de cada parceiro” | Apenas a nota foi incorporada; a tabela conflita com a p. 17 e foi registrada em `PENDENCIAS.md` |

### 4.1 Oferta adotada (p. 17)

| Cota | Posição | Valor / edição | Marcas | Entregas |
|---|---|---|---|---|
| **Bronze** | Apoio | **R$ 1.500** | até 4 marcas | 1 story por atleta no dia do evento; menção no post coletivo de agradecimento aos parceiros; opção de logo na camiseta e no backdrop + materiais oficiais; produto no kit do atleta + sampling; relatório de resultados |
| **Prata** | Parceiro | **R$ 4.000** | até 2 marcas | 1 reels em collab com bastidores do camp; 2 stories por atleta; logo na camiseta do camp; logo no backdrop e nos materiais oficiais; estação de ativação da marca no evento; produto no kit do atleta + sampling; uso do conteúdo por 60 dias + relatório |
| **Ouro** | Master | **R$ 8.000** | exclusiva, 1 marca por edição | Naming “MM Camp by [Marca]”; exclusividade de categoria; 3 posts em collab (anúncio, reels e carrossel); 4 stories por atleta (antes, durante e depois); logo na frente do uniforme + destaque no backdrop; entrega da premiação do torneio pela marca; produto no kit do atleta + sampling; 2 vagas cortesia no camp; uso do conteúdo por 120 dias, prioridade de renovação e relatório completo |

Notas do kit incorporadas ao bloco e ao rodapé de cotas:

- `*Pacote de 2 edições com 15% de desconto. Apoio em permuta de produtos e serviços sob consulta.` (p. 17)
- `*Cotas e condições comerciais a definir conforme o perfil de cada parceiro.` (p. 21)

---

## 5. Decisões editoriais e conflitos

1. **Escopo do anexo.** O PDF é o kit de patrocínio do MM Camp (Michelle & Monique), não o material de “outra atleta”. A página segue o kit; qualquer pedido de página individual de atleta exigiria outro briefing/material.
2. **Conflito de cotas (p. 17 × p. 21).** Foram usados os valores e as entregas da p. 17, por serem a única tabela com preços, papéis comerciais (Apoio/Parceiro/Master) e maior detalhamento. A nota da p. 21 foi mantida. A divergência está detalhada em `PENDENCIAS.md` e precisa de validação comercial antes de publicar.
3. **E-mail corrigido.** O kit (p. 18) imprime `contato@merakicamps.com.brr` (erro de digitação). A página usa `contato@merakicamps.com.br`. Confirmar a caixa ativa.
4. **Sem vídeo no kit.** O bloco “Dentro do Camp” foi entregue como carrossel de fotos 9:16 com três slides do kit e CTA para o Instagram. Não há `<video>` nem iframe fictício.
5. **Substituição de fonte.** Anton (proibida) → Barlow Condensed; texto → Arimo; micro-labels → IBM Plex Sans. Todas self-hosted.
6. **Terceiro pilar editorial.** O kit lista dois pilares (p. 12). O terceiro cartão, “Formação que fica”, foi sintetizado exclusivamente com fatos da p. 10 e da p. 13 (faixa etária, capacidade, formato, modelo replicável e calendário) para manter a grade de três cartões e reforçar o propósito. Validar ou substituir em `PENDENCIAS.md`.
7. **“LEGADO” ao fundo do Manifesto.** O recurso de número-fantasma foi proibido; no lugar, a palavra “LEGADO” em contorno funciona como marca d'água editorial, derivada da frase da p. 11.
8. **H1 e OG image.** O H1 usa “Duas gêmeas. Um propósito.” (síntese de “Duas histórias, um propósito” + posicionamento das gêmeas). O OG image usa a chamada “Duas gêmeas. Um legado em quadra.”, alinhada à p. 11. Aprovar o texto com a marca.
9. **Links e redes.** O kit traz apenas o Instagram `@mmcamp.volei`, o site `merakicamps.com.br` e o e-mail. Os links de Instagram das atletas (`@michelle_pavao`, `@monique_pavao`), TikTok (`@gemeasdovolei`) e Google Maps foram inferidos/montados a partir dos dados do kit — ver `PENDENCIAS.md`.
10. **URL canônica.** Foi assumida `https://merakicamps.com.br/mm-camp/` para `canonical`, `og:url`, `og:image` e JSON-LD. Ajustar se o caminho de publicação for outro.
11. **Imagens.** Todas as fotos vêm do kit, recortadas/reformatadas em WebP (4:5 na galeria; 720×450 nos pilares; 640×800 na liderança; 450×800 no carrossel 9:16; 560/389/459/560 px no mosaico do Manifesto). O logo foi isolado da prancha de encerramento do kit (fundo removido, contorno branco reconstruído) e exportado em WebP. A prancha original do logo está em `assets/img/_originais/logo-gradiente.png` e não é carregada pela página.
12. **Correções de texto.** Pequenos erros de digitação do kit foram normalizados na redação (ex.: “experiênicas” → “experiências”, p. 9; espaçamentos e pontuação). Nomes próprios, números, títulos e datas foram preservados.

---

## 6. Interações e acessibilidade

- **Header:** `position: fixed`; estado `.is-stuck` após 24 px com `backdrop-filter: blur(16px)`, fundo creme translúcido e borda inferior; links somem em ≤960 px e dão lugar ao painel mobile (fundo creme sólido) com foco e fechamento por clique fora.
- **Botões-pílula:** hover/foco com `translate(-2px,-2px)` e sombra dura de `4px 4px 0`; seta desloca 3 px; estado `:active` retorna à origem.
- **Cartões:** elevação de 7–8 px no hover (pilares, líderes, imagens da galeria, planos).
- **Revelação no scroll:** `body.js .rv` inicia com `opacity: 0` e `translateY(26px)`; `IntersectionObserver` com `threshold: 0.16`, `rootMargin: '0px 0px -8% 0px'`, transição de 0,7 s em `cubic-bezier(.2,.8,.2,1)` e atrasos `data-d="1"` a `"4"` (0,09 s a 0,36 s). Sem JS ou com movimento reduzido, tudo fica visível.
- **Marquee:** CSS puro com grupo duplicado; 34 s no fluxo normal e 52 s em `prefers-reduced-motion`.
- **Galeria:** `aria-label` em cada botão, `alt` descritivo nas 19 imagens originais, duplicata com `alt=""`, `aria-hidden="true"` e `tabindex="-1"`; lightbox com foco preso, setas ←/→, Esc, clique no backdrop, botão de fechar 46×46 px, contador ao vivo (`aria-live="polite"`), trava de rolagem em `html`/`body` e retorno do foco ao item acionador.
- **Carrossel 9:16:** região `role="group"` com `aria-roledescription="carrossel"`, botões de 44×44 px, dots com `aria-current`, legenda em `aria-live="polite"`, pausa em hover/foco/visibilidade oculta, sem avanço automático com movimento reduzido.
- **FAQ:** `<button>` dentro de `<h3>`, `aria-expanded`, `aria-controls`, `role="region"`, `inert` nos fechados, um item aberto por vez; sem JS o CSS de fallback abre todas as respostas.
- **Navegação:** `scroll-behavior: smooth`, `scroll-margin-top: 92px` em seções e âncoras, link “Pular para o conteúdo”, foco visível com contraste (berry no claro, ouro no escuro).
- **Movimento reduzido:** transições e animações decorativas neutralizadas; marquee continua em 52 s; galeria vira rolagem horizontal manual; revelação e carrossel 9:16 não animam automaticamente.
- **Toque:** botões e controles com alvo mínimo de 44 px; barra fixa mobile com `padding-bottom` no `body` para não cobrir o conteúdo.

---

## 7. Responsividade

| Faixa | Comportamento |
|---|---|
| **≥1201 px** | Layout desktop completo: container 1180 px, hero em 2 colunas, manifesto copy + mosaico lado a lado, pilares 3 colunas, cotas Ouro full-width + Bronze/Prata em 2 colunas. |
| **≤1200 px** | Mosaico do Manifesto desce para baixo do texto em 4 colunas com `object-fit: contain`; ajustes de grade. |
| **≤960 px** | Navegação desktop oculta; botão hambúrguer e painel mobile; CTA do header permanece visível até 620 px. |
| **≤768 px** | Grids passam a 1–2 colunas; hero empilhado com arte centralizada; cards de liderança e cotas empilhados. |
| **≤620 px** | CTA do header oculto; barra fixa inferior “Quero patrocinar”; hero com subtítulo em bloco; títulos e espaçamentos reduzidos; mosaico 2×2. |
| **≤380 px** | Barra fixa compacta: texto oculto e botão em largura total. |

- Gutter fluido: `clamp(20px, 5vw, 48px)`.
- Padding vertical de seção: `clamp(70px, 9vw, 120px)`.
- Largura máxima de conteúdo: `1180px`.
- Larguras testadas sem rolagem horizontal: **1440, 1200, 1024, 768, 390 e 360 px**.
- `html { scrollbar-gutter: stable; overflow-x: clip }` evita salto de layout entre páginas com e sem barra de rolagem.

---

## 8. SEO, performance e assets

- **Título (42 caracteres):** `MM Camp 2027 | Cotas de patrocínio — vôlei`.
- **Meta description (153 caracteres):** “Michelle e Monique Pavão realizam o MM Camp em Uberlândia, em maio de 2027. Conheça as cotas de patrocínio e coloque sua marca nessa formação de atletas.”
- **Canonical:** `https://merakicamps.com.br/mm-camp/`.
- **Open Graph / Twitter:** `og:type=website`, `og:locale=pt_BR`, `og:site_name`, `og:url`, `og:title`, `og:description`, `og:image` 1200×630, `og:image:alt`, `twitter:card=summary_large_image`, `twitter:title`, `twitter:description`, `twitter:image`, `twitter:image:alt`.
- **Dados estruturados JSON-LD:** `@graph` com `SportsEvent` (nome, descrição, `startDate` 2027-05-15, `endDate` 2027-05-16, local Praia Clube/Uberlândia, organizador, `offers` Bronze/Prata/Ouro em BRL) e `FAQPage` com as 4 perguntas e respostas idênticas às visíveis na página.
- **HTML semântico:** `header`, `nav`, `main`, `section` com `aria-labelledby`, `footer`; um único `<h1>` e nove `<h2>` (um por seção); hierarquia de headings corrigida (sem saltos).
- **Imagens:** todas com `width`/`height` explícitos conferidos contra as dimensões reais; herói com `fetchpriority="high"` e sem lazy; demais com `loading="lazy"` e `decoding="async"` (exceto logo e imagem LCP). 19 fotos de galeria em WebP 440×550; fotos de conteúdo em WebP; logo em WebP com transparência.
- **Preloads:** fontes críticas e imagem do hero; nenhum CSS/JS externo; nenhum terceiro bloqueando renderização.
- **Ícones e OG:** `favicon.png` 512×512, `apple-touch-icon.png` 180×180, `og-image.jpg` 1200×630 (≈140 KB), todos gerados a partir da identidade do kit.
- **Tema:** `theme-color` `#8556A4`, `color-scheme: light`, `robots: index, follow, max-image-preview:large`.

---

## 9. Arquivos entregues

```text
mm-camp/
├── index.html                      # página completa (CSS + JS inline)
├── favicon.png                     # 512×512
├── apple-touch-icon.png            # 180×180
├── og-image.jpg                    # 1200×630
├── README.md
├── PENDENCIAS.md
├── assets/
│   ├── fonts/
│   │   ├── arimo-latin-400-normal.woff2
│   │   ├── arimo-latin-400-italic.woff2
│   │   ├── arimo-latin-700-normal.woff2
│   │   ├── barlow-condensed-latin-700-normal.woff2
│   │   ├── barlow-condensed-latin-800-normal.woff2
│   │   ├── barlow-condensed-latin-800-italic.woff2
│   │   ├── barlow-condensed-latin-900-normal.woff2
│   │   └── ibm-plex-sans-latin-600-normal.woff2
│   └── img/
│       ├── hero-atleta.webp        # recorte 692×935
│       ├── manifesto-01..04.webp   # mosaico do Manifesto
│       ├── pilar-01..03.webp       # 720×450
│       ├── espaco.webp             # 1000×750
│       ├── lideranca-01..02.webp   # 640×800
│       ├── camp-slide-01..03.webp  # 450×800
│       ├── logo.webp               # logo completo com transparência
│       ├── logo-mark.webp          # marca MM CAMP
│       ├── galeria/galeria-01..19.webp  # 440×550 (4:5)
│       └── _originais/logo-gradiente.png  # prancha original do kit (não carregada)
└── preview/
    ├── desktop-1440-hero.jpg
    ├── desktop-1440-full.jpg
    ├── tablet-768-full.jpg
    ├── mobile-390-hero.jpg
    ├── mobile-390-full.jpg
    ├── mobile-360-hero.jpg
    ├── lightbox.jpg
    └── lighthouse/
        ├── mobile.json
        └── desktop.json
```

**Observações sobre os previews:** `desktop-1440-full.jpg` e `tablet-768-full.jpg` foram capturados com todas as imagens lazy carregadas e os elementos `.rv` revelados. `mobile-390-full.jpg` foi montado por costura de capturas de viewport (21 fatias), porque o screenshot `fullPage` do Chrome headless falha acima de ~16.384 px; é uma prévia fiel da página inteira. Os relatórios Lighthouse em `preview/lighthouse/` foram gerados contra o servidor local com gzip.

---

## 10. QA e resultados

### 10.1 Validação estática (`validate.mjs`, 54 verificações)

- **54 PASS / 0 FAIL**.
- UTF-8 sem BOM e round-trip válido; `lang="pt-BR"`.
- Title 42 caracteres; description 153 caracteres; canonical, OG e Twitter presentes; JSON-LD válido (`SportsEvent` + `FAQPage` com 4 perguntas).
- Ausência de todas as cores, fontes e copies proibidas do projeto antigo; ausência de `<video>`/`<iframe>`, `console.log` e `debugger`.
- 54 `<img>` com `src` (mais o placeholder da lightbox, sem `src`): todas com `alt`, `width`/`height`; herói com `fetchpriority="high"` e sem lazy; demais com lazy/async.
- 35 origens únicas de imagem: dimensões declaradas × reais conferidas, **0 divergências**.
- Todas as referências locais (fontes, imagens, ícones, OG) existem; âncoras internas apontam para IDs existentes; links `target="_blank"` com `rel="noopener noreferrer"`.
- Regras de interação verificadas no CSS: marquee 34 s/52 s, galeria 104 s, FAQ `0fr` + 0,35 s, hover `translate(-2px,-2px)`, `prefers-reduced-motion`, `scroll-margin-top: 92px`.
- `og-image.jpg` 1200×630 com 140 KB (faixa pedida: 100–200 KB); `favicon.png` 512×512; `apple-touch-icon.png` 180×180.

### 10.2 QA funcional em Chrome headless (Puppeteer)

- **Console:** 0 erros, 0 warnings, 0 requisições com falha em todos os viewports testados.
- **Sem rolagem horizontal** em 1440, 1200, 1024, 768, 390 e 360 px.
- **Imagens:** nenhuma quebrada; todas as 8 fontes carregadas (`document.fonts`).
- **Header:** `.is-stuck` após 24 px com `position: fixed`, blur e borda inferior.
- **Reveal:** antes do scroll `opacity: 0` / `translateY(26px)`; após entrar em viewport, classe `.in`, `opacity: 1`, `transform: none`, transição de 0,7 s com atraso por `data-d`.
- **FAQ:** abrir a 2ª fecha a 1ª; abrir a 4ª fecha as demais; reclicar fecha tudo; `aria-expanded` e `inert` coerentes; altura do painel aberto > 0.
- **Carrossel 9:16:** próxima/anterior trocam slide, contador, legenda e dot; avanço automático após 5,2 s confirmado; pausa em hover confirmada.
- **Galeria:** `animation-play-state: paused` em hover e em `focus-within`; `will-change: transform`; grupo duplicado com `aria-hidden="true"` e `tabindex="-1"`; lightbox abre, navega (com wrap), fecha por Esc, clique fora e botão; trava de rolagem aplicada; foco devolvido ao botão de origem; botão de fechar 46×46 px.
- **Menu mobile:** abre/fecha, `aria-expanded` atualizado, fecha ao clicar em link ou fora.
- **Movimento reduzido:** marquee em 52 s segue rolando; galeria vira rolagem horizontal manual sem duplicata; `.rv` visível; transições em 0 s; `scroll-behavior: auto`; carrossel 9:16 sem avanço automático.

### 10.3 Lighthouse 13.9.1 (build mobile padrão e preset desktop)

Servidor local com gzip, Chrome headless, sem throttling de rede adicional além do simulador padrão do Lighthouse mobile.

| Categoria | Mobile | Desktop |
|---|---|---|
| Performance | **94** | **100** |
| Acessibilidade | **100** | **100** |
| Boas práticas | **100** | **100** |
| SEO | **100** | **100** |

Métricas mobile: FCP 1,0 s · LCP 3,0 s · TBT 80 ms · CLS 0 · Speed Index 1,8 s.  
Métricas desktop: FCP 0,3 s · LCP 0,6 s · TBT 0 ms · CLS 0,008 · Speed Index 0,7 s.

Os números são de laboratório local; em produção variam com hospedagem, CDN, cache e compressão. O LCP mobile é dominado pela imagem do hero (recorte de 84 KB) e fica dentro da meta de ≥90 em todas as categorias.

### 10.4 Limitações do QA

- Não houve teste em dispositivos físicos nem em Safari/Firefox reais; a verificação foi feita em Chrome headless (motor Blink) com emulação de viewport e toque.
- Não foi possível testar o recebimento real dos e-mails `mailto:` nem a existência da caixa `contato@merakicamps.com.br`; os links foram apenas verificados estruturalmente.
- Lighthouse rodou em servidor local; não substitui uma medição de campo (CrUX) após publicação.

---

## 11. Como publicar

1. **Envie o conteúdo da pasta `mm-camp/`** para a hospedagem, preservando a estrutura relativa (`index.html`, `assets/`, `favicon.png`, `apple-touch-icon.png`, `og-image.jpg`). A pasta `preview/` não precisa ir para produção (opcionalmente, mantenha fora do diretório público).
2. **Caminho esperado:** `https://merakicamps.com.br/mm-camp/`. Se o caminho ou domínio for diferente, atualize no `<head>`:
   - `<link rel="canonical">`
   - `og:url` e `og:image` (URL absoluta)
   - `twitter:image`
   - URLs de `offers` no JSON-LD (`https://merakicamps.com.br/mm-camp/#cotas`)
3. **Configuração do servidor:** mantenha os tipos MIME para `.webp` (`image/webp`) e `.woff2` (`font/woff2`); ative compressão gzip/brotli para HTML/CSS/JS e cache longo para `/assets/`. As fontes são same-origin, com `crossorigin` no preload.
4. **Formulário/e-mail:** os CTAs abrem o cliente de e-mail padrão. Teste os links em desktop e celular e confirme que `contato@merakicamps.com.br` está ativa (ver `PENDENCIAS.md`).
5. **Validação pós-publicação:** rode Lighthouse sobre a URL final, confira o preview do link (OG image) em WhatsApp/LinkedIn/X e valide o JSON-LD no Rich Results Test do Google.
6. **Antes de divulgar:** resolva os itens da seção “Antes de publicar” de `PENDENCIAS.md` — em especial o conflito de cotas (p. 17 × p. 21), o e-mail e a URL canônica.

### 11.1 Como rodar localmente

Não há build. Basta abrir `index.html` no navegador (os caminhos são relativos e não há `fetch`). Para simular produção com cabeçalhos HTTP e compressão, sirva a pasta com qualquer servidor estático, por exemplo:

```bash
npx serve mm-camp
# ou
python -m http.server 8123 --directory mm-camp
```

### 11.2 Como editar

- **Cores e espaçamentos:** tokens em `:root` no início do `<style>`.
- **Textos:** diretamente no HTML, bloco a bloco (comentários `<!-- ============ NN · BLOCO ============ -->`).
- **Cotas e FAQ:** ao alterar valores, entregas ou perguntas, atualize também o JSON-LD no `<head>` e o texto do FAQ visível.
- **Galeria:** cada item tem `data-gal="0..18"`; a duplicata precisa espelhar os mesmos `data-gal`, com `aria-hidden="true"`, `tabindex="-1"` e `alt=""`.
- **OG image:** `og-image.jpg` é um arquivo estático de 1200×630; se o texto da campanha mudar, gere uma nova arte mantendo as dimensões e a faixa de peso.
- **Se trocar a URL:** faça uma busca por `merakicamps.com.br/mm-camp` no `index.html` e no JSON-LD.

---

## 12. Pendências

Todas as decisões que dependem de confirmação da marca/organização estão em **`PENDENCIAS.md`**, com prioridade, impacto e sugestão de correção. Resumo:

- Confirmar a tabela comercial oficial (p. 17 com valores × p. 21 sem valores).
- Confirmar `contato@merakicamps.com.br` (typo `.com.brr` no kit).
- Confirmar URL canônica/OG e caminho de publicação.
- Confirmar dados de data/local/“1ª edição”, links de redes inferidos e direitos de uso das imagens.
- Validar o 3º pilar editorial, o H1/OG headlines e a ausência de vídeo/WhatsApp/formulário no kit.
