# Brainstorm Log — Personal Portfolio Product Brief (`PRODUCT.md`)

**Date:** 2026-12-09
**Topic:** Personal Portfolio Website for Eduardo Sant'Ana Sales

---

## Round 1

### Q1: Idioma do site
**Question:** Considerando o foco em recrutadores, times de produto e possíveis clientes (tanto no Brasil quanto em vagas/projetos internacionais), devemos lançar o MVP bilíngue (**PT-BR e EN**) com alternância simples no topo e detecção automática do idioma do navegador?
**Recommended:** Sim, lançar bilíngue (PT-BR / EN) desde o MVP, mantendo o conteúdo enxuto para que a manutenção seja leve e o alcance cubra tanto o mercado brasileiro quanto o internacional.
**Answer:** Sim.

### Q2: CTA principal e canais de contato
**Question:** Para eliminar atrito quando um recrutador ou cliente decide falar com você em poucos segundos, devemos priorizar **LinkedIn + E-mail (com cópia em 1 clique) + acesso rápido ao CV**, deixando formulários de contato ou agendamento (Calendly) fora do MVP?
**Recommended:** Sim, priorizar LinkedIn, E-mail (com botão de copiar) e CV direto no topo e no rodapé, sem formulário com backend no MVP para manter conversão rápida e zero manutenção.
**Answer:** Sim, priorizar LinkedIn, E-mail (com botão usando mailto), mas ter um formulário com nome; email; empresa, vaga ou projeto (opcional); mensagem (opcional) para solicitar o currículo por email.

### Q3: Estrutura de navegação do MVP
**Question:** Pensando na pergunta *"Quanto tempo um recrutador passa no seu portfólio?"*, devemos estruturar o MVP como uma **landing page única (single-page) altamente escaneável** — Hero com proposta de valor em 5 segundos, Prova de Impacto/Experiências, Portfólio (cases com métricas e detalhes expansíveis ou páginas curtas) e Contato — em vez de um site multi-página extenso?
**Recommended:** Sim, single-page escaneável como experiência principal, com abertura de detalhes dos cases (modal/página dedicada curta) apenas para quem quiser se aprofundar.
**Answer:** Sim.

### Q4: Stack técnica do MVP
**Question:** Como velocidade de carregamento (< 1s) é crítica para quem tem pouco tempo, devemos construir o site como um **site estático moderno com Astro + Tailwind CSS** (zero JS desnecessário, ótimo SEO e fácil evolução), em vez de Flutter Web ou Next.js completo?
**Recommended:** Sim, usar Astro + Tailwind CSS para máxima performance, SEO nativo e simplicidade de deploy.
**Answer:** Não, site em HTML + Tailwind CSS para máxima performance, SEO nativo e simplicidade de deploy no GitHub Pages.

### Q5: Hospedagem e organização no repositório
**Question:** Este repositório (`edusantsales`) já contém o `README.md` do seu perfil do GitHub e uma pasta `web/` com `curriculum-vitae.html`. Devemos hospedar o site na **Vercel ou Cloudflare Pages** (ou GitHub Pages) mantendo o código do site em uma pasta dedicada (ex.: `web/` ou `site/`) para não interferir no `README.md` do perfil?
**Recommended:** Sim, manter o código do site em uma pasta dedicada no repositório e publicar via GitHub Pages ou Vercel/Cloudflare Pages (com domínio próprio se você já tiver um, ou URL padrão no MVP).
**Answer:** Sim, via GitHub Pages.

### Q6: Medição de resultados (Analytics)
**Question:** Já que vamos tratar o portfólio como um produto e medir o resultado (tempo de permanência, profundidade de leitura e cliques nos CTAs), devemos incluir no MVP uma ferramenta leve e focada em eventos de conversão — como **PostHog (free tier)** ou **Cloudflare Web Analytics + eventos customizados**?
**Recommended:** Sim, usar PostHog (ou Plausible/Umami) no MVP para medir tempo de leitura, scroll por seção e taxa de clique nos CTAs (LinkedIn, E-mail, CV e Cases).
**Answer:** Usar o que for mais simples e gratuito para implementar, que funcione em página hospedada via GitHub Pages.

### Q7: Direção visual inicial
**Question:** Para transmitir senioridade em Mobile (Flutter & iOS) e Engenharia orientada por IA, devemos seguir uma estética **minimalista editorial com suporte a Dark e Light mode** (respeitando a preferência do sistema, com foco em tipografia forte, alto contraste e zero poluição visual)?
**Recommended:** Sim, estética minimalista editorial com Dark/Light mode automático (com toggle manual) para destacar métricas, experiência e cases sem distrações.
**Answer:** Não, gostaria de uma experiência editorial interativa, explorando de motion design/graphics, 3D com three.js, dark/light mode automático (com toggle manual), destaque de métricas, experiências e cases de forma imersiva e interativa.

---

## Round 2

### Q8: Funcionamento do formulário de solicitação de CV no GitHub Pages
**Question:** Como o GitHub Pages hospeda apenas arquivos estáticos (sem backend), devemos integrar o formulário de solicitação de currículo com um serviço gratuito de formulários estáticos como **Web3Forms ou Formspree (free tier)** — onde você recebe os dados do recrutador/cliente por e-mail para enviar o CV (sem precisar manter servidor no MVP)?
**Recommended:** Sim, usar Web3Forms ou Formspree (free tier) no MVP pela simplicidade e custo zero, deixando automação de envio imediato de PDF (via serverless/Resend) para a Fase 2 se houver demanda.
**Answer:** Sim.

### Q9: Estrutura de arquivos e deploy no GitHub Pages
**Question:** Podemos organizar o site dentro da pasta `web/` (que já existe no repositório) e usar um **GitHub Actions simples com build estático (Tailwind CLI / bundler leve)** para gerar o HTML/CSS/JS otimizado e publicar automaticamente no GitHub Pages — garantindo CSS enxuto e Three.js otimizado sem depender de CDNs pesadas?
**Recommended:** Sim, manter o código-fonte em `web/` e fazer deploy automático via GitHub Actions para o GitHub Pages com build otimizado.
**Answer:** Sim.

### Q10: Performance vs. Imersão 3D (Three.js) e acessibilidade
**Question:** Como o objetivo é comunicar seu valor em poucos segundos (inclusive para recrutadores abrindo o link no celular), devemos adotar **carregamento progressivo** na camada 3D/motion — renderizando o texto e CTAs do Hero instantaneamente, carregando o Three.js de forma assíncrona, simplificando efeitos em dispositivos móveis/fracos e respeitando `prefers-reduced-motion`?
**Recommended:** Sim, priorizar carregamento instantâneo do conteúdo principal (< 1s) com Three.js em progressive enhancement e fallback leve para mobile e `prefers-reduced-motion`.
**Answer:** Sim.

### Q11: Escopo dos cases no Portfólio (MVP)
**Question:** Para manter a página escaneável e focada em resultado, devemos destacar **3 a 4 cases de alto impacto** no MVP (combinando entregas reais de Flutter, iOS, Arquitetura e AI-Driven Engineering — anonimizadas quando houver NDA — no formato *Problema → Solução → Impacto/Métricas*)?
**Recommended:** Sim, focar em 3 a 4 cases fortes com métricas claras no MVP, priorizando qualidade e prova de impacto em vez de volume.
**Answer:** Sim.

### Q12: Ferramenta de Analytics para o MVP
**Question:** Entre as opções gratuitas que funcionam com 1 script no GitHub Pages, devemos adotar **PostHog (free tier)** no MVP para medir tempo de permanência, profundidade de scroll por seção e funil de cliques nos CTAs (LinkedIn, E-mail, Cases e Formulário de CV)?
**Recommended:** Sim, usar PostHog (free tier) com eventos simples de scroll e clique nos CTAs para tratar o portfólio como produto desde o dia 1.
**Answer:** User asked for comparison between PostHog and Cloudflare Web Analytics (deferred to Round 3).

### Q13: Domínio de publicação
**Question:** No MVP, devemos publicar na URL padrão do GitHub Pages (com suporte pronto para `CNAME`) e deixar a configuração de domínio próprio (ex.: `edusantsales.dev`) como opcional/Fase 2, caso você ainda não tenha um domínio comprado?
**Recommended:** Sim, publicar na URL padrão do GitHub Pages no MVP (e configurar domínio próprio apenas se você já tiver um disponível agora).
**Answer:** Sim.

---

## Round 3

### Q12 (Clarification & Confirmation): Escolha da ferramenta de Analytics (MVP)
**Question:** Considerando a diferença entre Cloudflare Web Analytics (leve, sem cookies, apenas tráfego/Core Web Vitals) e PostHog (free tier até 1M eventos/mês, suporta eventos customizados de funil), devemos usar o **PostHog (free tier)** no MVP para ter métricas reais de conversão e funil (cliques nos CTAs, cases e formulário), carregando o script de forma assíncrona?
**Recommended:** Sim, usar o **PostHog (free tier)** no MVP para ter métricas reais de conversão e funil (não só pageviews), carregando o script de forma assíncrona.
**Answer:** Sim (confirming shared understanding).
