# Brainstorm: plan-setup

**Topic:** Bootstrap `AGENTS.md` and `.gitignore`
**Date:** 2026-12-09 17:33

## Round 1

### Q1: Stack do projeto
**Question:** Detectei que o repositório atualmente contém apenas `README.md`, `web/curriculum-vitae.html` e `docs/linkedin/` (sem marcadores de Flutter, Node, Swift ou Python). Devemos tratar este projeto como um repositório estático/de documentação, aplicando apenas as seções universais no `.gitignore`?
**Recommended:** Sim, tratar como repositório estático/de documentação (apenas seções universais: OS, IDEs, Secrets e Logs).
**Answer:** Levar em consideração que na pasta `web` vai ter arquivos html, css e js.

### Q2: Template do `AGENTS.md`
**Question:** Como `./AGENTS.md` ainda não existe na raiz, devemos criá-lo mantendo o template padrão (`references/AGENTS.md`, com todas as 14 seções e a tabela de status `plan-*`) literalmente sem alterações?
**Recommended:** Sim, criar `./AGENTS.md` verbatim a partir do template padrão.
**Answer:** (Implicitly confirmed in Round 2)

### Q3: Regras extras no `.gitignore`
**Question:** O `./.gitignore` atual tem apenas `.DS_Store`. Além de preservar `.DS_Store` e adicionar as seções universais (OS, IDEs, Secrets e Logs), devemos manter o `.gitignore` sem entradas extras específicas deste repositório?
**Recommended:** Sim, manter apenas `.DS_Store` + seções universais (OS, IDEs, Secrets e Logs), sem entradas extras.
**Answer:** (Implicitly confirmed in Round 2)

## Round 2

### Q4: Tooling da pasta `web/`
**Question:** Os arquivos HTML, CSS e JS em `web/` serão estáticos puros (sem bundler/Node/npm), exigindo apenas as seções universais (OS, IDEs, Secrets e Logs) no `.gitignore`?
**Recommended:** Sim, HTML/CSS/JS estáticos puros (apenas seções universais no `.gitignore`).
**Answer:** sim

### Q5: Confirmação de `AGENTS.md`, `.gitignore` e entendimento compartilhado
**Question:** Podemos confirmar a criação de `./AGENTS.md` verbatim a partir do template padrão (todas as 14 seções + tabela de status `plan-*`) e o merge incremental de `./.gitignore` sem regras extras além das seções universais, fechando nosso entendimento compartilhado para executar o setup?
**Recommended:** Sim, entendimento compartilhado confirmado — pode salvar o log do brainstorm e gerar `./AGENTS.md` e `./.gitignore`.
**Answer:** sim

## Settled Summary
- **Stack:** Repositório estático/documentação com HTML, CSS e JS puros em `web/`.
- **`./AGENTS.md`:** Criar verbatim a partir de `references/AGENTS.md` (todas as 14 seções + tabela de status `plan-*`).
- **`./.gitignore`:** Merge incremental preservando `.DS_Store` e adicionando apenas as seções universais (OS, IDEs, Secrets e Logs), sem duplicações.
