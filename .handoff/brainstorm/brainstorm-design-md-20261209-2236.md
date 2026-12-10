# Brainstorm — DESIGN.md (Portfólio Eduardo Sant'Ana Sales)

> Data: 2026-12-09 22:36
> Base: PRODUCT.md (v1.0, Draft)
> Contexto inicial do usuário: experiência editorial interativa, site cinematográfico com narrativa/storytelling, motion design/graphics, 3D com three.js, dark/light automático com toggle manual, destaque imersivo de métricas, experiências e cases.

## Round 1

### Q1: Conceito narrativo
Portfólio como filme em 3 atos, com o scroll como câmera e o fio "da fricção à entrega".
**Recommended:** Sim. Ato I (problema e posicionamento), Ato II (prova: métricas e experiência), Ato III (cases e contato).
**Answer:** Sim.

### Q2: Sensações
Precisão técnica, confiança e encantamento cinematográfico, nessa ordem.
**Recommended:** Sim. Clareza nunca é sacrificada por efeito.
**Answer:** Sim.

### Q3: Referências negativas
1. Portfólio template de dev. 2. Dashboard corporativo cinza. 3. Estética crypto/neon gamer. 4. Efeitos 3D decorativos que escondem conteúdo ou travam o scroll. 5. Visual "IA genérico" (gradiente roxo-azul, glassmorphism em tudo, emoji como ícone).
**Recommended:** Manter os cinco.
**Answer:** Todos, ajustando o item 4 para "Efeitos que travam o scroll".

### Q4: Referências positivas
The Pudding e NYT (scrollytelling editorial), Linear e Stripe (rigor tipográfico), Active Theory e Lusion (3D e motion). Só os atributos, sem cópia.
**Recommended:** Usar como base.
**Answer:** Usar essas como base.

### Q5: Modelo de scroll
Cenas pinned com animação guiada pelo progresso, sem scroll-jacking. Scroll nativo e teclado preservados, com índice de atos visível.
**Recommended:** Sim.
**Answer:** Sim.

### Q6: Dark e light
Uma identidade em duas iluminações. Dark = sala de cinema (tema de referência). Light = estúdio de dia (papel editorial). Mesmo acento e tipografia, e só os papéis semânticos mudam. Ambos em WCAG AA.
**Recommended:** Sim.
**Answer:** Sim.

## Round 2

### Q7: Paleta e acento
Metáfora da luz do projetor. Dark: ink quase preto com tom frio. Light: papel off-white quente. Acento único em âmbar (variante mais escura no light para texto AA). Sem roxo, ciano neon ou gradientes "IA". Cores de status discretas, só no formulário.
**Recommended:** Sim.
**Answer:** Sim.

### Q8: Tipografia
Instrument Serif (display), Geist ou Inter Tight (texto e UI), Geist Mono (métricas e rótulos técnicos). Self-hosted, woff2, subset latino, `font-display: swap`, preload só da fonte do hero.
**Recommended:** Sim: Instrument Serif, Geist e Geist Mono.
**Answer:** Sim.

### Q9: Objeto 3D do hero
Malha de fragmentos geométricos low-poly instanciados, dispersos no início e organizados em arquitetura em camadas conforme o scroll. Parallax suave no ponteiro. Sem modelos pesados. Fallback estático em SVG/CSS no mobile ou com movimento reduzido.
**Recommended:** Sim.
**Answer:** Sim.

### Q10: Métricas
Números grandes que contam até o valor ao entrar em cena, linha de contexto, sparkline ou barra "antes → depois" e detalhe de medição no hover/tap. Só valores reais, com NDA anonimizado. O documento usa placeholders até o usuário fornecer os números.
**Recommended:** Sim.
**Answer:** Sim.

### Q11: Experiência profissional
Timeline vertical em capítulos. Empresa e período sticky à esquerda, papéis e conquistas à direita, linha de progresso âmbar, capítulos expansíveis com stack e impacto. Sem 3D extra por capítulo.
**Recommended:** Sim.
**Answer:** Sim.

### Q12: Cases imersivos
Pôsteres na listagem, que abrem em tela cheia com transição de elemento compartilhado. Três cenas (Problema → Solução/Arquitetura → Impacto), diagrama de arquitetura animado, deep link por hash, `Esc` para fechar, focus trap e retorno do foco ao pôster.
**Recommended:** Sim.
**Answer:** Sim.

### Q13: Som e háptico
Nenhum som e nenhum háptico, registrado como decisão explícita.
**Recommended:** Sim.
**Answer:** Sim.

## Round 3

### Q14: Navegação e índice de atos
Barra superior mínima (marca, índice de atos, toggles de idioma e tema) que encolhe ao rolar. Trilho vertical de progresso "Ato I/II/III" no desktop e sheet acionada por botão no mobile.
**Recommended:** Sim.
**Answer:** Sim.

### Q15: Toggles de tema e idioma
Tema tri-estado (Auto → Claro → Escuro), começando em Auto, com persistência em `localStorage`. Troca com reveal suave (View Transitions, com fallback fade) e instantânea com movimento reduzido. Idioma segmentado PT | EN, com detecção do navegador na primeira visita e persistência. Ambos acessíveis por teclado, com rótulos.
**Recommended:** Sim.
**Answer:** Sim.

### Q16: Hero
Headline serif gigante com o posicionamento (Mobile Software Engineer — Flutter & iOS + AI-Driven Engineer), linha de valor (release delays, crashes, dívida técnica), CTA primário "Solicitar CV" (âmbar), secundário "Ver cases", LinkedIn e e-mail como links discretos. Texto e CTAs renderizam antes do 3D.
**Recommended:** Sim.
**Answer:** Sim.

### Q17: Modo leve
Ativado por `pointer: coarse`, baixa memória/CPU e `prefers-reduced-motion`. Pôster estático SVG/CSS, sem cenas pinned com WebGL e com animações de entrada leves em CSS. Three.js pausa com aba oculta ou canvas fora da tela. Controle manual "Reduzir efeitos" no rodapé.
**Recommended:** Sim.
**Answer:** Sim.

### Q18: Cena final e formulário de CV
Contato como "cena final". CTAs de LinkedIn e `mailto:` grandes primeiro, formulário de CV abaixo (labels visíveis, validação inline, honeypot). Sucesso com check que se desenha. Erro do serviço com `mailto:` direto e dados preservados.
**Recommended:** Sim.
**Answer:** Sim.

### Q19: Voz e microcopy
Primeira pessoa, técnica, confiante, humor seco. Vocabulário de cinema só nos rótulos de ato e cena (Ato I, Cena 02), nunca em botões e erros. Palavras proibidas: apaixonado, ninja, rockstar, guru, sinergia, passionate, synergy. Paridade PT-BR e EN, sem tradução literal.
**Recommended:** Sim.
**Answer:** Sim.

### Q20: Fatos de marca
Nome: Eduardo Sant'Ana Sales. Handle: `edusantsales`. Sem foto no hero. Retrato pequeno e opcional na cena final. Proposta original: monograma "ES" em serif.
**Recommended:** Sim, com monograma "ES" em serif.
**Answer:** Sim, mas no lugar do monograma usar `edusantsales` (wordmark em serif).

### Q21: Idioma do documento
DESIGN.md em inglês, com exemplos de microcopy em PT-BR e EN.
**Recommended:** Sim.
**Answer:** Sim.

## Confirmação
Frontier vazio. Usuário confirmou o entendimento compartilhado ("confirmado"). Geração do DESIGN.md aguarda autorização explícita (`gerar DESIGN.md` ou `criar design`).
