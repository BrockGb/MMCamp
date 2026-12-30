# Pendências — MM Camp 2027

A página está pronta, validada e sem erros de console. Este documento lista **o que depende de confirmação da marca/organização, o que não existia no kit e o que é decisão editorial**, com prioridade e impacto.

**Legenda de prioridade**

- **P0 — Antes de publicar:** pode gerar erro comercial, jurídico ou de contato.
- **P1 — Validar com a marca:** lacuna ou adaptação editorial que não quebra a página, mas precisa de aval.
- **P2 — Pós-publicação / opcional:** melhorias de operação, mídia e governança.

## Resumo executivo

| # | Pendência | Prioridade | Status |
|---|---|---|---|
| 1 | Tabela de cotas conflitante: p. 17 (com valores) × p. 21 (sem valores e entregas diferentes) | **P0** | Aberto — página adota a p. 17 |
| 2 | E-mail `contato@merakicamps.com.br`: kit imprime `.com.brr` | **P0** | Aberto — página usa `.com.br` |
| 3 | URL canônica/OG e caminho de publicação assumidos (`https://merakicamps.com.br/mm-camp/`) | **P0** | Aberto — confirmar caminho real |
| 4 | Data, local, “1ª edição” e endereço | **P0** | Aberto — dados do kit, sem endereço completo |
| 5 | Direitos de uso de imagem, créditos e LGPD (atletas, menores e marcas visíveis) | **P0** | Aberto — acervo veio do kit |
| 6 | Vídeo do “Dentro do Camp” não existe no kit | P1 | Aberto — entregue carrossel de fotos 9:16 |
| 7 | WhatsApp, telefone, formulário, ingresso ou loja não constam no kit | P1 | Aberto — somente `mailto:` e links do kit |
| 8 | Escopo: o anexo é o kit do MM Camp, não o material de “outra atleta” | P1 | Aberto — confirmar se o objetivo era este |
| 9 | 3º pilar (“Formação que fica”) é síntese editorial das p. 10 e 13 | P1 | Aberto — validar texto |
| 10 | Headlines adaptadas (H1, OG, CTA final, footer) e ano do copyright | P1 | Aberto — validar com a marca |
| 11 | URLs de redes sociais e Google Maps inferidas a partir dos handles | P1 | Aberto — testar perfis |
| 12 | Foto de “O Camp” é ilustrativa (túnel de arena do kit), não confirmada como Praia Clube | P1 | Aberto — trocar se houver foto oficial |
| 13 | Correções de digitação e normalizações de texto | P1 | Informativo — revisar |
| 14 | Números de audiência, títulos e “Superliga 25/26” são um retrato do kit | P1 | Aberto — confirmar data/base |
| 15 | Detalhe da programação de sábado à noite (fotos e autógrafos) | P1 | Aberto — confirmar |
| 16 | Publicação: compressão, cache, MIME, CSP, redirects e sitemap/robots | P2 | Recomendado |
| 17 | Sem analytics/pixels; se adicionar, prever banner e consentimento LGPD | P2 | Opcional |
| 18 | Testes manuais em dispositivos físicos, Safari/Firefox e leitor de tela | P2 | Recomendado |
| 19 | Validar JSON-LD e preview de link nas ferramentas oficiais após publicar | P2 | Recomendado |
| 20 | Revisão jurídica de naming, exclusividade de categoria e política de privacidade | P2 | Recomendado |

---

## P0 — Antes de publicar

### 1. Conflito entre as duas tabelas de cotas (p. 17 × p. 21)

O kit traz **duas versões de cotas**, com valores e entregas diferentes:

| Cota | p. 17 (adotada na página) | p. 21 (versão alternativa) |
|---|---|---|
| **Bronze** | **R$ 1.500 / edição** · Apoio · até 4 marcas · 1 story por atleta no dia do evento · menção no post coletivo de agradecimento aos parceiros · opção de logo na camiseta e no backdrop + materiais oficiais · produto no kit do atleta + sampling · relatório de resultados | **Sem preço** · “Múltiplas marcas” · 1 post em collab (feed) · 1 story nos perfis das atletas · sampling + distribuição de amostras grátis · presença no kit do atleta + logo em materiais oficiais |
| **Prata** | **R$ 4.000 / edição** · Parceiro · até 2 marcas · 1 reels em collab com bastidores do camp · 2 stories por atleta · logo na camiseta do camp · logo no backdrop e nos materiais oficiais · estação de ativação da marca no evento · produto no kit do atleta + sampling · uso do conteúdo por 60 dias + relatório | **Sem preço** · “Múltiplas marcas” · 2 posts em collab (feed) · 2 stories nos perfis das atletas · sampling + distribuição de amostras grátis · presença no kit do atleta + logo em materiais oficiais |
| **Ouro** | **R$ 8.000 / edição** · Master · exclusiva para 1 marca por edição · naming “MM Camp by [Marca]” · exclusividade de categoria · 3 posts em collab (anúncio, reels e carrossel) · 4 stories por atleta (antes, durante e depois) · logo na frente do uniforme + destaque no backdrop · entrega da premiação do torneio pela marca · produto no kit do atleta + sampling · 2 vagas cortesia no camp · uso do conteúdo por 120 dias, prioridade de renovação e relatório completo | **Sem preço** · “Cota de maior destaque” · naming “MM Camp by [Marca]” · 4 posts em collab (feed, reels ou carrossel) · 4 stories nos perfis das atletas · sampling + kit + exclusividade da cota |
| **Nota de rodapé** | `*Pacote de 2 edições com 15% de desconto. Apoio em permuta de produtos e serviços sob consulta.` | `*Cotas e condições comerciais a definir conforme o perfil de cada parceiro.` |

**O que a página faz hoje**

- Usa a tabela da **p. 17** nos cards `.plan--ouro`, `.plan--simple` (Bronze e Prata), nas FAQs 2 e 3 e nos `offers` do JSON-LD (R$ 1.500 / R$ 4.000 / R$ 8.000).
- Mantém as **duas notas de rodapé** no bloco `.cotas__notes`.
- Usa “Cotas desde R$ 1.500” na barra fixa mobile e no CTA final.
- A p. 21 não tem preços; a p. 17 é a única fonte com valores, papéis comerciais e entregas detalhadas. Por isso foi a base.

**Risco se não validar:** a página pode anunciar preço e entregas que a organização não quer publicar, ou prometer itens (estação de ativação, 2 vagas cortesia, relatório completo, 60/120 dias de uso de conteúdo) que não estão na versão vigente.

**Ação necessária:** o comercial/patrocinado deve confirmar qual tabela é a oficial. Se a p. 21 prevalecer, atualizar **todos** os pontos abaixo (busca por `R$`, `1.500`, `4.000`, `8.000`, `120 dias`, `60 dias`, `relatório`):

- Cards `.plan` em `#cotas` → remover preços, ajustar papéis e listas de entregas.
- Chips `.cotas__chips` → “Uso do conteúdo por 60 ou 120 dias” e “Relatório de resultados em todas as cotas” só valem para a p. 17.
- FAQ 2 e FAQ 3 e o `FAQPage` no JSON-LD.
- `offers` do `SportsEvent` no JSON-LD → remover ou atualizar valores.
- CTA final `.final-cta__meta` e barra `.mobile-cta` → “Cotas desde R$ 1.500 por edição” e “Cotas desde R$ 1.500”.
- Texto de `.cotas .section-head__side` → “Valores por edição…”.
- Se os valores não forem públicos, trocar por “Condições sob consulta” e retirar os números de todos esses pontos.

**Definir também:** a nota “Cotas e condições comerciais a definir conforme o perfil de cada parceiro” convive com preços fixos. Confirmar se os valores são tabelados ou se são ponto de partida para negociação.

---

### 2. E-mail da organização (typo no kit)

- O kit (p. 18) imprime **`contato@merakicamps.com.brr`** — com “r” duplicado no fim.
- A página usa **`contato@merakicamps.com.br`** em todos os CTAs, no FAQ e no footer.
- **Ação:** confirmar que a caixa `.com.br` existe, recebe mensagens e é a responsável comercial. Se o endereço correto for outro, substituir em todas as ocorrências de `mailto:` (7 variações de assunto), no footer e no FAQ 4.
- **Teste obrigatório:** abrir os botões “Quero patrocinar”, “Quero a cota Ouro/Prata/Bronze”, “Falar com a organização”, “Falar com a equipe” e o e-mail do footer em desktop e celular, conferindo assunto e destinatário.
- O QA local só verificou a estrutura dos links; não houve envio real de e-mail.

---

### 3. URL canônica, OG e caminho de publicação

Foi assumido o caminho **`https://merakicamps.com.br/mm-camp/`** para:

- `<link rel="canonical">`
- `og:url`
- `og:image` e `twitter:image` (`https://merakicamps.com.br/mm-camp/og-image.jpg`)
- `offers[].url` do JSON-LD (`https://merakicamps.com.br/mm-camp/#cotas`)

**Ação:** confirmar se a landing será publicada exatamente em `/mm-camp/` e se o domínio principal é `merakicamps.com.br` (com ou sem `www`). Se mudar, atualizar os pontos acima no `<head>`, no JSON-LD e no `README.md`. Confirmar também que o site linkado no footer (`https://merakicamps.com.br`) está correto.

---

### 4. Data, local, “1ª edição” e endereço

Dados usados, todos do kit:

- **Data:** 15 e 16 de maio de 2027 (sábado e domingo).
- **Local:** Praia Clube — Uberlândia (MG).
- **Formato:** 2 dias, 2 grupos de até 30, até 60 atletas por edição, manhã e tarde, sem pernoite.
- **Público:** atletas de 12 a 18 anos em formação.
- **Selo “1ª edição · 2027”:** inferido de “primeira edição” no FAQ e do posicionamento do kit; não há a palavra “1ª edição” na capa.
- **Endereço:** o kit **não traz rua, número, CEP nem link de ingresso**. O botão “Como chegar” usa uma busca genérica no Google Maps por “Praia Clube Uberlândia MG”.

**Ação:** confirmar datas, cidade, clube, caráter de primeira edição e, se possível, enviar endereço completo/ link oficial do local para trocar a busca genérica do Maps. Se algo mudar, atualizar hero, O Camp, FAQ 1, CTA final, footer, JSON-LD (`startDate`, `endDate`, `location`) e o texto do `og-image.jpg`.

---

### 5. Direitos de uso de imagem, créditos e LGPD

- Todas as fotos da página foram extraídas do PDF do kit (atletas, jogos, seleção, bastidores, recortes de uniforme MM Camp, túnel de arena). Não há banco de imagens externo.
- As imagens mostram **marcas de terceiros** (uniformes e ginásios do Praia Clube, Sesc Flamengo, Rexona, Exército, mídia etc.), além das próprias atletas.
- O acervo inclui pessoas que aparentam ser menores de idade em fotos de camp (atletas dos recortes MM Camp).
- O kit não informa fotógrafos, créditos ou autorizações.

**Ação:**

1. Confirmar que a organização/atletas têm autorização para uso comercial dessas imagens nesta landing page, incluindo aprovação de Michelle e Monique e dos realizadores (Meraki Volleyball Camps e Caan Sports).
2. Para imagens de atletas menores de idade, confirmar autorização de uso de imagem (responsáveis legais) e base legal LGPD aplicável.
3. Definir se haverá créditos de fotografia no footer ou em página própria; se sim, enviar a lista.
4. Se novas fotos/vídeos forem adicionados depois, arquivar as autorizações antes de publicar.
5. Os recortes genéricos de atletas do MM Camp **não** foram identificados como Michelle ou Monique nos textos alternativos, justamente para não atribuir identidade sem confirmação.

---

## P1 — Validar com a marca

### 6. Vídeo do “Dentro do Camp”

- O kit não contém vídeo; apenas fotos e a programação.
- O bloco `#dentro-do-camp` foi entregue como **carrossel de fotos 9:16** (3 slides com fotos do kit), contador “01/03”, legenda, setas de 44 px, dots, avanço automático de 5,2 s (pausa em hover/foco/aba oculta) e CTA “Ver mais no Instagram” → `@mmcamp.volei`.
- Não há `<video>`, iframe ou player falso.
- **Se existir vídeo oficial:** substituir o conteúdo de `#reel` por um player real (arquivo MP4/WebM com `poster`, `controls`, `playsinline`, sem autoplay com som, legendas e fallback para movimento reduzido) ou incorporar o Reels oficial. Atualizar o texto de `PENDENCIAS.md` e testar peso/LCP.

### 7. Canais de conversão ausentes no kit

O kit traz apenas:

- E-mail `contato@merakicamps.com.br`
- Site `merakicamps.com.br`
- Instagram `@mmcamp.volei`

**Não há no kit:** WhatsApp, telefone, formulário, link de inscrição, loja ou página de pagamento. Por isso, todos os CTAs de conversão são `mailto:` com assunto pré-preenchido por cota. Se a organização quiser:

- **WhatsApp:** adicionar botão/link com número oficial e mensagem pré-preenchida, mantendo o e-mail como alternativa.
- **Formulário de proposta:** criar endpoint/backend (ou serviço de formulário), validação, anti-spam, política de privacidade e aviso LGPD; testar entrega.
- **Inscrição de atletas / loja:** esta página é de patrocínio; precisa de outra jornada/página.

### 8. Escopo: kit do MM Camp × “outra atleta”

O único anexo recebido foi `Charles_ MM Camp Sponsorship Kit.pdf`, um kit de patrocínio do **MM Camp** com as gêmeas **Michelle e Monique Pavão**. Não há página de outra atleta, dados de outra atleta ou projeto anterior no material. A entrega foi construída como landing page de patrocínio do MM Camp, com 100% de identidade e conteúdo do kit.

**Ação:** se a expectativa original era uma página individual de atleta, confirmar o escopo e enviar o material correspondente; a página atual não deve ser tratada como página de atleta.

### 9. Terceiro pilar editorial (“Formação que fica”)

- O kit (p. 12) apresenta **dois pilares**: Pilar Técnico (“Fundamento e tática”) e Pilar de Conexão (“A experiência de quem viveu”).
- Para sustentar a grade de três cartões, foi criado o **Pilar de Propósito — “Formação que fica”**, usando somente fatos da p. 10 e da p. 13:
  - jovens atletas de 12 a 18 anos, em formação;
  - até 60 atletas por edição, em 2 grupos de até 30;
  - sábado e domingo, manhã e tarde, sem pernoite;
  - modelo replicável para Rio de Janeiro, São Paulo e Belo Horizonte;
  - calendário em construção: edições trimestrais ou semestrais.
- **Ação:** validar o título e os cinco bullets com a organização. Se preferirem manter apenas dois pilares, ajustar a grade `.pillars__grid` para 2 colunas no desktop e redistribuir os cartões; se houver um terceiro pilar oficial, enviar o texto.

### 10. Headlines adaptadas e ano do copyright

| Onde | Texto na página | Observação |
|---|---|---|
| H1 do hero | “Duas gêmeas. Um propósito.” | O kit (p. 2) diz “Duas histórias, um propósito”. A adaptação destaca as gêmeas, que são o eixo do camp. Validar. |
| OG image / `og:title` | “Duas gêmeas. Um legado em quadra.” | Frase de campanha do OG, derivada da p. 11. O `og:title` é “MM Camp 2027 | Duas gêmeas. Um propósito.”. |
| CTA final | “Um novo capítulo, junto com você.” | O kit (p. 18) traz “junto com vocês”. A página fala com a marca (“sua marca”), no singular; validar. |
| Footer | “O vôlei forma. O legado fica.” | Assinatura editorial derivada do Manifesto. Validar. |
| Copyright | “© 2026 MM Camp · Michelle & Monique Pavão · Meraki Volleyball Camps · Caan Sports” | 2026 é o ano atual; o evento é 2027. Ajustar se quiserem fixar o ano do evento ou usar intervalo. |
| Prova do hero | “Campeãs da Superliga 25/26 · Praia Clube, Uberlândia (MG)” | Vem das p. 5 e 6. Confirmar se a informação segue atual na data de publicação. |

### 11. URLs de redes sociais e Google Maps inferidas

Só o Instagram `@mmcamp.volei` aparece no kit (p. 18). As demais URLs foram montadas a partir dos handles citados no próprio kit (p. 14):

| Destino | URL usada | Origem |
|---|---|---|
| Instagram do camp | `https://www.instagram.com/mmcamp.volei/` | p. 18 |
| Instagram de Michelle | `https://www.instagram.com/michelle_pavao/` | handle `@michelle_pavao` (p. 14) |
| Instagram de Monique | `https://www.instagram.com/monique_pavao/` | handle `@monique_pavao` (p. 14) |
| TikTok das gêmeas | `https://www.tiktok.com/@gemeasdovolei` | handle `@gemeasdovolei` + “TikTok conjunto” (p. 14) |
| Como chegar | `https://www.google.com/maps/search/?api=1&query=Praia%20Clube%20Uberl%C3%A2ndia%20MG` | local citado no kit; busca genérica, sem endereço |

**Ação:** abrir cada link e confirmar que o perfil existe, está público e é o oficial. Se houver URL com parâmetro de campanha ou linktree oficial, substituir.

### 12. Foto de “O Camp” é ilustrativa

`assets/img/espaco.webp` é a foto de atletas entrando por um túnel iluminado em um ginásio, extraída do kit (usada também na galeria). Ela **não é uma foto confirmada do Praia Clube** nem do espaço exato do camp. O selo “1ª edição · 2027” e a etiqueta com local/data foram adicionados como recurso gráfico.

**Ação:** se houver foto oficial do Praia Clube/ginásio, substituir `espaco.webp` mantendo proporção 4:3 (1000×750) ou atualizar `width`/`height` e o CSS. Se a edição não for confirmadamente a primeira, remover o selo “1ª edição”.

### 13. Correções de digitação e normalizações

- p. 18: `contato@merakicamps.com.brr` → `contato@merakicamps.com.br` (ver item 2).
- p. 9: “experiênicas” → “experiências”.
- Ajustes de espaçamento, pontuação e caixa alta seguem o padrão editorial da página, sem alterar nomes, datas, números, títulos ou sentido.
- **Ação:** revisão final de texto pela organização, especialmente nomes de clubes, competições e cargos.

### 14. Números, títulos e dados das atletas

Os dados abaixo foram transcritos do kit e não foram atualizados em outras fontes:

- 201,6 mil+ seguidores combinados no Instagram — @monique_pavao (95,1 mil) e @michelle_pavao (106,5 mil).
- 21,8 mil no TikTok @gemeasdovolei.
- 300 mil+ contas alcançadas por mês, combinadas.
- +200 matérias juntas na carreira.
- Títulos: campeãs da Superliga 25/26; Michelle MVP da Final 25/26; Michelle pentacampeã Mundial Militar (2010–2016); Monique tricampeã (2010–2012); hexacampeã estadual, tetracampeã da Superliga, tetracampeã da Supercopa, tricampeã da Copa Brasil, tricampeã do Sul-Americano de Clubes e vice-campeã do Mundial de Clubes pelo Rexona/Sesc; 8 temporadas de Michelle no Praia Clube; 7 títulos pela Seleção principal.

**Ação:** o kit não informa a data de coleta desses números. Confirmar com as atletas/assessoria se seguem válidos na publicação e se desejam atualizar. Se mudarem, ajustar `.audience` e, no caso de títulos, bios, tags e faixa “Juntas pela Seleção”.

### 15. Programação de sábado à noite

- A p. 13 diz: “Bate-papo com as atletas e sessão de autógrafos”.
- A p. 12 menciona “Sessão de fotos e autógrafos” no Pilar de Conexão.
- A página mantém a programação da p. 13 (“Bate-papo com as atletas e sessão de autógrafos”) e inclui “Sessão de fotos e autógrafos” no Pilar de Conexão.
- **Ação:** confirmar se a sessão de fotos faz parte da noite de sábado, de outro momento, ou se deve constar apenas no pilar.

---

## P2 — Pós-publicação e melhorias opcionais

### 16. Configuração de produção

- **Compressão:** o HTML tem ~127 KB (≈27 KB com gzip); ativar gzip/brotli no servidor/CDN. Os relatórios Lighthouse locais usaram gzip.
- **Cache:** HTML com cache curto/`must-revalidate`; `/assets/` (imagens e fontes) com cache longo e versionamento se os arquivos mudarem.
- **MIME:** garantir `.webp` → `image/webp` e `.woff2` → `font/woff2`.
- **Protocolo:** HTTP/2 ou HTTP/3 e TLS; redirecionar `www` para o domínio canônico (ou vice-versa) de forma consistente com o canonical.
- **Cabeçalhos:** avaliar CSP, `X-Content-Type-Options: nosniff`, `Referrer-Policy` e `Permissions-Policy`. A página não usa scripts de terceiros, o que facilita uma CSP restritiva.
- **Sitemap/robots:** não foram criados arquivos `robots.txt` ou `sitemap.xml` específicos; se a hospedagem não gerar automaticamente, adicionar `sitemap.xml` com a URL canônica e referenciá-lo em `robots.txt`. A página tem `meta robots="index, follow, max-image-preview:large"`.

### 17. Analytics, pixels e LGPD

- A página não inclui Google Analytics, Meta Pixel, Tag Manager nem qualquer cookie.
- Se forem adicionados, prever **banner/consentimento de cookies**, política de privacidade e base legal LGPD, além de atualizar a CSP. Sem isso, a página permanece mais leve e com menos risco de conformidade.

### 18. Testes manuais recomendados

O QA foi feito em Chrome headless (Blink) com emulação. Antes/depois de publicar, testar:

- iPhone real (Safari iOS) e Android real (Chrome), incluindo a barra fixa inferior, o `100svh` do hero e o menu mobile.
- Firefox e Safari desktop atuais.
- Leitor de tela (NVDA ou VoiceOver): navegação por headings, acordeão, lightbox e carrossel 9:16.
- Zoom de 200% e modo de alto contraste.
- Teclado: Tab por todo o header, hero, galeria, FAQ, footer; setas na lightbox; Esc para fechar; foco devolvido ao item de origem.

### 19. Validação pós-publicação em ferramentas externas

- **Rich Results Test / Schema Markup Validator:** conferir `SportsEvent` + `FAQPage` com a URL final (os dados foram validados apenas por parse local de JSON).
- **Facebook Sharing Debugger, LinkedIn Post Inspector, X Card Validator:** conferir `og-image.jpg` e títulos após publicar; pode ser necessário forçar uma nova leitura (scrape) na primeira vez.
- **PageSpeed Insights / CrUX:** coletar dados de campo após tráfego real.
- Atualizar `preview/lighthouse/*.json` e as capturas de `preview/` se o HTML ou as imagens mudarem depois do deploy.

### 20. Revisão jurídica e comercial

- **Naming “MM Camp by [Marca]”:** confirmar disponibilidade de uso e como será exibido em materiais oficiais.
- **Exclusividade de categoria (Ouro):** definir quais categorias são conflitantes e como a exclusividade será contratada.
- **Termos de patrocínio:** o kit não traz contrato, política de cancelamento, reembolso ou condições de permuta; se forem necessários, publicar em documento próprio ou página de termos.
- **Política de privacidade:** obrigatória se forem coletados dados por formulário, WhatsApp/CRM ou analytics; hoje não há coleta na página.
- **Direitos de imagem:** ver item 5.

---

## Observações sobre o que já está resolvido

- Página responsiva sem rolagem horizontal em 1440, 1200, 1024, 768, 390 e 360 px.
- Console limpo, imagens sem quebra, 8 fontes carregadas.
- Lighthouse mobile: 94 / 100 / 100 / 100; desktop: 100 / 100 / 100 / 100 (Performance / Acessibilidade / Boas práticas / SEO), em servidor local com gzip.
- Validação estática: 54 PASS / 0 FAIL, incluindo ausência de todas as cores, fontes e copies proibidas do projeto antigo.
- Interações testadas: header fixo, menu mobile, reveal, FAQ, carrossel 9:16, galeria infinita com pausa, lightbox com foco/scroll lock, hover dos botões e `prefers-reduced-motion`.
- Estrutura sem build: publicar a pasta `mm-camp/` (sem a pasta `preview/`, que é opcional) preservando os caminhos relativos.
