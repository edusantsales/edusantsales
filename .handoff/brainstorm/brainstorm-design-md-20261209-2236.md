# Brainstorm — DESIGN.md (Portfólio Eduardo Sant'Ana Sales) (Concept revision: "Live Build")

> Data: 2026-12-10 16:03
> Base: PRODUCT.md (v1.0, Draft) + log `brainstorm-design-md-20261209-2236.md` (Rounds 1–3)
> Motivo: o usuário rejeitou o conceito "Friction to Delivery" (filme em 3 atos, luz de projetor âmbar) por não comunicar engenheiro de software + AI-driven / AI product.
> Nova direção do usuário: portfólio de engenheiro de software com IA, montado ao vivo por um enxame de cursores que desenha, copia e encaixa cada bloco na frente de quem vê; com elementos do SDLC; sentimento de confiança, domínio técnico, profissionalismo e especialista.
> Mantido do log anterior (salvo contradição abaixo): bilíngue PT-BR/EN, tema Auto/Claro/Escuro com toggle, stack estática com Three.js assíncrono, FCP < 1s, hero legível em < 5s, modo leve e reduced-motion, cases Problem → Solution → Impact, formulário de CV com fallback mailto, sem som/háptico, voz em primeira pessoa técnica, DESIGN.md em inglês com exemplos PT-BR/EN.
> Substituído: conceito de filme, 3 atos, "cena final", acento âmbar, fragmentos 3D, serif Instrument Serif, wordmark serif (já trocado), vocabulário de cinema.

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

## Round 4

### Q22: Novo conceito central
"Live Build": o portfólio é montado ao vivo, na frente do visitante, por um enxame de agentes (cursores). O site é a prova do trabalho.
**Recommended:** Sim. Substitui o conceito de filme por completo.
**Answer:** Sim.

### Q23: Quem são os cursores
5–6 agentes com papéis do SDLC (Planner, Designer, Builder, Tester, Reviewer, Deployer), etiquetas estilo multiplayer do Figma, cor/forma própria. O cursor real do visitante nunca é substituído.
**Recommended:** Sim.
**Answer:** Sim.

### Q24: Verbos dos agentes
Desenhar (contorno tracejado/wireframe) → copiar (da fonte da verdade: token ou peça do design system) → encaixar (grid 8pt, guias de alinhamento, snap) → commit (bloco sólido).
**Recommended:** Sim.
**Answer:** Sim.

### Q25: Montagem sem atrasar o conteúdo
Texto do hero legível no primeiro paint. Agentes montam o sistema em volta nos primeiros 3–4 s. Demais seções montam uma única vez ao chegar. Em visitas seguintes na sessão, estado final direto. Botão "Pular montagem" e "Replay". Movimento reduzido ou modo leve nascem montados.
**Recommended:** Sim.
**Answer:** Sim.

### Q26: Interação com o enxame
Hover/tap em agente mostra a tarefa atual. Botão "Replay" por seção. Modo "Inspecionar" (estilo devtools) mostra grid, tokens e nomes de componente.
**Recommended:** Sim.
**Answer:** Sim.

### Q27: SDLC como espinha de navegação
Barra de pipeline sempre visível (Plan → Design → Build → Test → Review → Deploy → Operate). Mapeamento: Hero = Plan; Experiência = Build (git log); Cases = Design + Build + Test; Métricas = Operate (observabilidade); Contato = Deploy. Review = etapa em que agentes revisam o montado.
**Recommended:** Sim.
**Answer:** Sim.

### Q28: Sensações e anti-referências
Sensações: confiança → domínio técnico → profissionalismo → especialista (encantamento como consequência). Enxame orquestrado e silencioso. Anti-referências mantidas (template de dev, dashboard cinza, neon/crypto, efeitos que travam o scroll, visual "IA genérico") + novas: clichês de IA (cérebros brilhantes, ✨, balões de chat, robôs), cosplay de terminal (texto verde Matrix), caos de agentes (dezenas de cursores soltos).
**Recommended:** Sim.
**Answer:** Sim.

## Round 5

### Q29: Papel do Three.js
Pilha arquitetural isométrica em 3D no hero (UI → Domain → Data → Infra/CI), low-poly instanciado, montada pelos agentes camada por camada. Cursores em overlay SVG/DOM sobre âncoras projetadas. Fase do pipeline em hover acende a camada correspondente. 3D só no hero.
**Recommended:** Sim.
**Answer:** Sim.

### Q30: Paleta e acento
Prancheta de engenharia. Dark: grafite frio. Light: papel técnico branco-azulado com linhas azul-acinzentadas. Acento único vermelhão "signal" (humano/decisivo: CTA, commit, fase ativa). Agentes: etiqueta + glifo + tom frio dessaturado. Status de CI: verde (passou) e vermelho (falhou). Sem azul-roxo, neon ou verde-Matrix. Alternativa descartada: cobalto (genérico).
**Recommended:** Sim, vermelhão.
**Answer:** Sim.

### Q31: Tipografia
Geist (display e texto) + Geist Mono (etiquetas de agente, git log, métricas, código). Self-hosted, subset latino. Editorial técnico via escala, réguas finas, numeração de seção estilo RFC (`§ 03`) e display tight. Duas famílias para o FCP.
**Recommended:** Sim.
**Answer:** Sim.

### Q32: Superfície e forma
Desenho técnico: grid 8pt sutil revelável (durante montagem e Inspecionar), blocos desenhados como contorno tracejado com cantos de seleção, guias de alinhamento no acento, raios 0–8 px, réguas finas, profundidade por luminosidade e sombras discretas em camadas.
**Recommended:** Sim.
**Answer:** Sim.

### Q33: Experiência como git log
Cada papel é uma entrada de release (empresa, período, versão simbólica) com changelog em Conventional Commits (`feat`, `fix`, `perf`, `refactor`, `docs`) em Geist Mono. Sem hashes ou commits falsos; conteúdo fiel às conquistas reais.
**Recommended:** Sim.
**Answer:** Sim.

### Q34: Métricas como observabilidade (Operate)
Painéis com valor grande em mono, sparkline, selo "Antes → Depois" e chip de intervalo. Nada simula dados ao vivo: desenham uma vez e ficam estáticos, com "como foi medido".
**Recommended:** Sim.
**Answer:** Sim.

### Q35: Cases como PR e ADR
Overlay do case com Problema → Solução/Arquitetura → Impacto, diagrama montado ao vivo pelos agentes (nó por nó, com guias de snap), bloco "Decisões" no formato ADR (contexto, alternativas, trade-offs), etapas com tag de fase do SDLC.
**Recommended:** Sim.
**Answer:** Sim.

### Q36: Contato como Deploy
Formulário de CV com pipeline real de estados (validando → enviando → entregue). Sucesso: checks. Falha: etapa falha marcada, mailto como alternativa, dados preservados. Estados refletem o real, sem cenografia.
**Recommended:** Sim.
**Answer:** Sim.

## Round 6

### Q37: Níveis Full e Lite
Full (desktop, ponteiro fino, dispositivo capaz): 6 agentes + WebGL. Lite (`pointer: coarse`, pouca memória/CPU, reduced-motion ou "Reduzir efeitos"): nasce montado, sem agentes e sem WebGL, hero com pilha isométrica SVG estática, snap-in leve em CSS. Inspecionar funciona nos dois. Tooltips de agente só no Full. "Pular montagem" persiste.
**Recommended:** Sim.
**Answer:** Sim.

### Q38: Acessibilidade do enxame
Agentes, pilha 3D e animação de montagem são decorativos (`aria-hidden`). Todo o conteúdo está no DOM e na árvore de acessibilidade desde o início. Nenhum agente recebe foco. Painel "Build log" (lista de texto navegável por teclado com as tarefas dos agentes) é o equivalente acessível ao tooltip.
**Recommended:** Sim.
**Answer:** Sim.

### Q39: Wordmark
`edusantsales` em Geist 600 minúsculo, tracking levemente apertado, seguido de pequeno quadrado vermelhão estático (ponto de commit). Nada pisca.
**Recommended:** Sim.
**Answer:** Sim.

### Q40: Ordem da página × SDLC
Conflito: SDLC canônico (Plan → … → Deploy → Operate) × ordem do PRODUCT.md (Hero → Impacto/Experiência → Cases → Contato). Opção A (escolhida): SDLC como ciclo (Operate realimenta Plan), pipeline em loop e página na ordem Hero (Plan) → Métricas (Operate) → Experiência (Build) → Cases (Design·Build·Test·Review) → Contato (Deploy). Destaque da fase atual, sem barra de progresso linear. Opção B (descartada): ordem canônica com métricas após o contato.
**Recommended:** A.
**Answer:** Sim (A).

## Confirmação
Frontier vazio. Usuário confirmou o entendimento compartilhado ("confirmado"). Geração do DESIGN.md aguarda autorização explícita (`gerar DESIGN.md` ou `criar design`).
Pendências abertas a registrar no documento: métricas reais, conteúdo dos cases, conquistas para o changelog, e-mail, favicon/OG image, retrato opcional.
