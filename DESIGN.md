# Design DNA — edusantsales (Portfolio "Live Build")

> **Status:** Draft  
> **Version:** 2.0 (supersedes the "Friction to Delivery" draft)  
> **Date:** 2026-12-10  
> **Audience:** Designers, front-end engineers and AI agents building `web/`  
> **Mode:** both (Auto by OS preference + manual toggle). Dark is the reference theme.

> Source-of-truth for visual identity.
> Any person or AI reading this file creates screens with this personality without further questions.
> On conflict with another design source, this document wins.

**How to read:**
- Hex values appear **only in section 2** (shadow tints and highlights too). Components and screens speak only in **tokens**.
- Decision order on any screen: **usability → system → polish**.
- If undocumented, derive from the concept (1.2) and the golden rules (1.3).
- Tokens are CSS custom properties. Theme is set by `data-theme="light|dark"` on `<html>`; when absent, follow `prefers-color-scheme`. Tailwind maps to the same variables (no hardcoded colors in utilities).

---

## 1. Identity

### 1.1 Summary

| Field | Value |
|---|---|
| Product | Personal portfolio treated as a digital product — Eduardo Sant'Ana Sales, Mobile Software Engineer (Flutter & iOS) + AI-Driven Engineer |
| Platform | Web, single page, static (HTML + Tailwind CSS + Three.js), hosted on GitHub Pages |
| Audience | Recruiters, product teams, potential clients and engineering collaborators (Brazil + international). They give it seconds, not minutes |
| Feelings (priority order) | 1. Trust · 2. Technical mastery · 3. Professionalism · 4. Expertise. Enchantment is a consequence, never a goal |
| Never look like | Dev-template portfolio · Gray corporate dashboard · Crypto/neon · Effects that lock the scroll · Generic "AI" look (purple-blue gradients, glass everywhere, emoji icons) · AI clichés (glowing brains, ✨ sparkles, chat bubbles, robots) · Terminal cosplay (green Matrix text) · Agent chaos (dozens of loose cursors) |
| Mode | Both. One identity in two lightings: dark = graphite workbench (reference), light = technical drafting paper |
| References (attributes only, never copy) | The Pudding / NYT (editorial rhythm) · Linear / Stripe (typographic rigor) · Active Theory / Lusion (3D and motion choreography) · Figma multiplayer cursors (agent labels) |
| Languages | PT-BR and EN, equal quality, not literal translations |

### 1.2 Concept: "Live Build"

The portfolio of an AI-driven software engineer is **assembled live, in front of the visitor, by a swarm of agents shown as cursors**. They draw, copy and snap every block into place. The site is the proof of the work: *"I direct AI agents to ship real software."*

- **Agents:** six labeled cursors, one per SDLC role: `planner`, `designer`, `builder`, `tester`, `reviewer`, `deployer`. They are orchestrated and silent, never playful. The visitor's real cursor is never replaced or imitated.
- **Block lifecycle:** **draw** (dashed wireframe) → **copy** (from the source of truth: a token or design-system piece) → **snap** (8pt grid, alignment guides) → **commit** (solid block).
- **SDLC as a loop:** `Plan → Design → Build → Test → Review → Deploy → Operate`, with *Operate* feeding back into *Plan*. The pipeline is the navigation; it shows the current phase, never a linear progress bar.

| # | Section | SDLC phase(s) | Treatment |
|---|---|---|---|
| 01 | Hero | Plan | The brief: positioning and value |
| 02 | Impact (metrics) | Operate | Observability panels |
| 03 | Experience | Build | Release changelog (Conventional Commits) |
| 04 | Cases | Design · Build · Test · Review | PR + ADR, architecture built live |
| 05 | Contact + CV request | Deploy | Form as a real deploy pipeline |

The hero 3D is an **isometric architecture stack** (`UI → Domain → Data → Infra/CI`) that the agents assemble layer by layer.

### 1.3 Golden rules

1. **Content before spectacle.** Hero text and CTAs are readable at first paint. The build never hides, delays or shifts content.
2. **Orchestrated, never chaotic.** At most 3 agents move at once; each agent does one task at a time; every motion has a purpose visible in the Build log.
3. **The visitor holds the camera and the cursor.** Native scroll and native cursor always. Agents never intercept pointer events, never take focus, never pause over text.
4. **Nothing is faked.** No simulated live data, no invented commits or hashes, no decorative pipeline states. Every status shown reflects real state; every number is real (NDA-anonymized) or a visible placeholder.
5. **Same soul, two lightings, two tiers.** Light and dark share type, accent and layout. *Full* tier = agents + WebGL; *Lite* tier = born assembled, no agents, no WebGL. Every effect has a Lite and a reduced-motion version.

### 1.4 Information architecture

Single page, in this order (SDLC cycle: Operate feeds Plan, so proof follows the hero):

| # | Block | SDLC | Purpose | Anchor / hash |
|---|---|---|---|---|
| — | Top bar | all | Wordmark, pipeline, tools, contextual CTA | — |
| 01 | Hero | Plan | Positioning in <5 s: who, value, CTAs | `#plan` |
| 02 | Impact | Operate | Measurable engineering impact | `#operate` |
| 03 | Experience | Build | Career as release changelog | `#build` |
| 04 | Cases (3–4 posters) | Design · Build · Test · Review | Problem → Solution → Impact in a full-screen view | `#cases`, `#case/<slug>` |
| 05 | Contact | Deploy | LinkedIn + `mailto:` first, then CV request form | `#deploy` |
| — | Footer | — | Copyright, "Reduce effects" switch | — |

Section headers use RFC-style numbering: `§ 02 · OPERATE`. Phase names stay in English in both languages (industry vocabulary); descriptive text is translated. Deep links are shareable; the browser Back button closes a case.

### 1.5 Voice and microcopy

Voice: first person, direct, technical, confident, with dry humor in small doses. Engineering vocabulary (phases, commit prefixes, "Build log") lives in **labels and section headers**; buttons, forms, errors and alerts are always plain language.

**Forbidden words:** passionate, ninja, rockstar, guru, synergy, leverage (verb), cutting-edge, AI-powered, revolutionary, game-changing, seamless, magic, supercharge, unlock; apaixonado, ninja, rockstar, guru, sinergia, alavancar, de ponta, revolucionário, mágico, turbinar.

| Context | Write (PT-BR / EN) | Never write |
|---|---|---|
| Primary CTA | "Solicitar CV" / "Request CV" | "Clique aqui" / "Submit" |
| Secondary CTA | "Ver cases" / "See cases" | "Saiba mais" / "Learn more" |
| Hero value line | "Ajudo empresas a eliminar atrasos de release, altas taxas de crash e dívida técnica com arquitetura robusta e engenharia acelerada por IA." / "I help companies eliminate release delays, high crash rates and technical debt through robust architecture and AI-accelerated engineering." | "Apaixonado por tecnologia…" / "Passionate developer…" |
| Build status | "Montando 07/12 blocos" → "Build concluído" / "Building 07/12 blocks" → "Build complete" | "A IA está criando mágica…" |
| Skip / Replay | "Pular montagem" · "Refazer montagem" / "Skip build" · "Replay build" | "Assistir de novo!" |
| Metric detail | "Medido em: {método}, {período}" / "Measured via: {method}, {period}" | "Resultados incríveis" |
| Field error | "Informe um e-mail válido, como nome@empresa.com." / "Enter a valid email, like name@company.com." | "Erro 422" / "Invalid input" |
| Deploy steps | "Validando" · "Enviando" · "Entregue" / "Validating" · "Sending" · "Delivered" | "Deploying to prod 🚀" |
| Service failure | "Não consegui enviar agora. Escreva direto para {email}: seus dados continuam aqui." / "I couldn't send this right now. Write me directly at {email}: your details are still here." | "Algo deu errado" / "Oops!" |
| Success | "Recebi seu pedido. Respondo com o CV em breve." / "Got your request. I'll reply with the CV soon." | "Sucesso!!!" |
| Empty case | "Case em breve" / "Case coming soon" | "Nada por aqui" |

### 1.6 Brand facts

- **Display name:** Eduardo Sant'Ana Sales. **Handle:** `edusantsales`.
- **Wordmark:** `edusantsales` in Geist 600, lowercase, tracking −0.02em, followed by a small static square in `accent.fill` (the "commit dot"), sized 0.25em. Nothing blinks. No monogram, no illustrated logo.
- **Photo:** none in the hero (the 3D is the image). An optional small portrait may appear in the Deploy section.
- **Positioning:** Mobile Software Engineer (Flutter & iOS) + AI-Driven Engineer.
- **Hosting/URL:** default GitHub Pages URL in MVP; custom domain in Phase 2.
- **Open items (do not invent):** real metric values and measurement methods · content of the 3–4 cases (NDA-safe) · achievements for the experience changelog · contact email address (`{email}` placeholder) · favicon and Open Graph image (propose derivation from the wordmark, pending approval) · optional portrait.

---

## 2. Color System

### 2.1 Palette

Cool graphite for the workbench, technical paper for daylight, one **signal vermilion** accent for what is human and decisive (CTA, commit, active phase). Agents are told apart by label and glyph first, tone second.

| Group | Token | Dark | Light | Role |
|---|---|---|---|---|
| Background | `bg.base` | `#0D1014` | `#F4F6F9` | Page background |
| Background | `bg.surface` | `#14181E` | `#FBFCFD` | Cards, panels, form |
| Background | `bg.raised` | `#1C222A` | `#FFFFFF` | Menus, sheet, overlay header, tooltips |
| Background | `bg.sunken` | `#090B0E` | `#E8ECF1` | Inset areas, disabled fills, skeleton |
| Text | `text.primary` | `#ECEFF4` | `#0F141B` | Headlines, body |
| Text | `text.secondary` | `#A7B0BD` | `#46505E` | Supporting copy |
| Text | `text.tertiary` | `#7F8A99` | `#5F6978` | Labels, meta |
| Text | `text.disabled` | `#4A5463` | `#A3ACB8` | Disabled only (exempt from AA) |
| Accent | `accent.fill` | `#FF5A36` | `#FF5A36` | Primary button, wordmark dot, lit nodes |
| Accent | `accent.fill-hover` | `#FF7552` | `#F04A25` | Primary hover |
| Accent | `accent.fill-pressed` | `#E04420` | `#E04420` | Primary pressed |
| Accent | `accent.on-fill` | `#0D1014` | `#0D1014` | Text/icons on accent fill |
| Accent | `accent.text` | `#FF5A36` | `#B8321A` | Accent as text or link |
| Accent | `accent.edge` | `#FF5A36` | `#B8321A` | Guides, selection corners, active borders, bars |
| Accent | `accent.glow` | `rgba(255,90,54,0.22)` | `rgba(184,50,26,0.14)` | Halo of the active phase and primary hover only |
| Border | `border.hairline` | `#262D37` | `#DDE2E9` | Editorial rules, outlines (decorative) |
| Border | `border.control` | `#5B6676` | `#7B8797` | Inputs, secondary buttons, draft outlines |
| Grid | `grid.dot` | `#232A34` | `#D3D9E1` | Ambient 24 px dot grid, Inspect minor lines |
| Focus | `focus.ring` | `#FF5A36` | `#B8321A` | Keyboard focus ring |
| Status | `status.success` | `#3DD68C` | `#14683F` | "Passed", delivered, committed |
| Status | `status.error` | `#FF7A93` | `#B0123C` | "Failed", validation error (cool crimson, never confused with the accent) |
| Status | `status.pending` | `#7F8A99` | `#5F6978` | Waiting / running steps (same as `text.tertiary`) |
| Data | `data.before` | `#5B6676` | `#7B8797` | "Before" bars, baseline |
| Data | `data.after` | `#FF5A36` | `#B8321A` | "After" bars, sparklines |
| Agent | `agent.planner` | `#8DB2DB` | `#8DB2DB` | Steel blue |
| Agent | `agent.designer` | `#7FCBC4` | `#7FCBC4` | Teal |
| Agent | `agent.builder` | `#A3C98F` | `#A3C98F` | Sage |
| Agent | `agent.tester` | `#D1CC8E` | `#D1CC8E` | Olive sand |
| Agent | `agent.reviewer` | `#B9C2CF` | `#B9C2CF` | Cool silver |
| Agent | `agent.deployer` | `#CDB0A8` | `#CDB0A8` | Dusty taupe |
| Agent | `agent.label-text` | `#0D1014` | `#0D1014` | Text on agent chips |
| Agent | `agent.outline` | `#0D1014` | `#0F141B` | 1 px outline separating cursor/chip from the page |
| Scene (3D) | `scene.slab` | `#1C222A` | `#FFFFFF` | Isometric layer fill |
| Scene (3D) | `scene.edge` | `#3A4452` | `#AEB8C6` | Layer edges, unlit |
| Scene (3D) | `scene.slab-lit` | `#FF5A36` | `#FF5A36` | Lit layer or module |
| Scene (3D) | `scene.scrim` | `rgba(13,16,20,0.78)` | `rgba(244,246,249,0.82)` | Gradient behind text over canvas |
| Depth | `depth.highlight` | `rgba(255,255,255,0.05)` | `rgba(255,255,255,0.80)` | Top inner highlight on surfaces |
| Depth | `shadow.tint` | `0,0,0` | `15,20,27` | RGB base of every shadow (alpha in 4.5) |

Agent hues sit in a narrow luminance band on purpose: none competes with the accent. There is no `warning` or `info` status: no flow needs them.

### 2.2 Approved pairs and contrast (WCAG)

Ratios were computed from the hex values above (WCAG 2.x relative luminance). Recheck with a tool when tokens reach code.

| Foreground → Background | Dark | Light | Verdict |
|---|---|---|---|
| `text.primary` → `bg.base` | ≈16.5:1 | ≈17.1:1 | AAA |
| `text.secondary` → `bg.base` | ≈8.7:1 | ≈7.6:1 | AAA |
| `text.tertiary` → `bg.base` / `bg.surface` / `bg.raised` | ≈5.5 / 5.1 / 4.6:1 | ≈5.1:1 (≥4.6 on `bg.sunken`) | AA, labels ≥12 px |
| `accent.text` → `bg.base` | ≈6.1:1 | ≈5.5:1 | AA |
| `accent.text` → `bg.surface` / `bg.raised` | ≈5.7 / 5.2:1 | ≥5.0:1 | AA |
| `accent.on-fill` → `accent.fill` | ≈6.1:1 | ≈6.1:1 | AA, button labels |
| `accent.on-fill` → `accent.fill-hover` | ≥6.1:1 | ≈5.2:1 | AA |
| `accent.on-fill` → `accent.fill-pressed` | ≈4.6:1 | ≈4.6:1 | AA (minimum; keep labels 16 px / 600) |
| `status.success` → `bg.base` | ≈10.2:1 | ≈6.3:1 | AA |
| `status.error` → `bg.base` | ≈7.7:1 | ≈6.5:1 | AA (always with icon + text) |
| `border.control` → `bg.base` / `bg.surface` | ≈3.3 / 3.1:1 | ≥3.3:1 | ≥3:1 for UI components |
| `focus.ring` → `bg.base` | ≈6.1:1 | ≈5.5:1 | ≥3:1 |
| `data.after` → `bg.base` | ≈6.1:1 | ≈5.5:1 | ≥3:1 for graphics |
| `agent.label-text` → any `agent.*` | ≥8:1 | ≥8:1 | AAA, chip labels |

**Forbidden pairs**

| Pair | Why |
|---|---|
| `border.control` on `bg.raised` (dark, ≈2.8:1) | Below 3:1 for controls; place inputs on `bg.surface` or `bg.base` |
| `accent.fill` as text on `bg.base` (light, ≈2.9:1) | Use `accent.text` |
| `accent.fill` as the only boundary of a component on light | Add a 1 px `accent.edge` border |
| `text.disabled` for any readable content | Disabled controls only |
| `status.*`, `accent.*` or `agent.*` as the only carrier of meaning | Always add icon, text, glyph or shape |
| Any text directly over the canvas without `scene.scrim` | Worst-case slab luminance is unknown |
| `scene.*` and `grid.dot` for text or UI | Decorative only |
| `status.error` as a brand/emphasis color | Reserved for failed states |

### 2.3 Usage rules

1. **Accent budget:** one accent focal per viewport (primary CTA, active phase node or key metric). Guides and selection corners are transient, so they do not count. Never accent paragraphs or section backgrounds.
2. **Agents never use the accent.** They use `agent.*`; the accent belongs to the human and the decisive.
3. **No gradients as decoration.** Allowed: `scene.scrim`, and the lit-slab falloff inside the 3D scene.
4. **Theme switching:** an inline `<head>` script reads `localStorage` (`theme: auto|light|dark`) and sets `data-theme` before first paint. Auto follows `prefers-color-scheme`.
5. **Elevation in dark = lighter surface** (`bg.base` < `bg.surface` < `bg.raised`); in light = hairline + soft shadow.
6. **Status colors** appear only in CI-like states: Test/Review/Deploy pipelines, the form, the build status chip.
7. Set `color-scheme` per theme so native controls and scrollbars follow.

---

## 3. Typography

| Family | Usage | Why |
|---|---|---|
| **Geist** (variable, 400/500/600) | Display, body, UI, buttons | Sharp, neutral, engineering-grade; huge and tight it becomes the editorial voice |
| **Geist Mono** (400/500) | Agent labels, section indices, git log, metrics, chips, code | Tabular figures; signals technical rigor |

Delivery: self-hosted `woff2`, Latin subset (covers PT-BR accents and EN), `font-display: swap`, `preload` only Geist (display weights). Two families keep the FCP target. Fallback stacks: `system-ui, sans-serif` and `ui-monospace, monospace` with `size-adjust` to avoid layout shift.

### 3.1 Scale tokens

Line-heights sit on a 4 px sub-grid; fluid display sizes use ratios rounded to the nearest 4 px.

| Token | Family / weight | Size (desktop → mobile) | Line-height | Tracking | Use |
|---|---|---|---|---|---|
| `type.display.xl` | Geist 600 | `clamp(3.25rem, 1.75rem + 7.5vw, 8rem)` | 1.0 | −0.04em | Hero headline |
| `type.display.lg` | Geist 600 | `clamp(2.5rem, 1.25rem + 5vw, 5rem)` | 1.0 | −0.035em | Section titles, Deploy links |
| `type.display.md` | Geist 600 | `clamp(1.875rem, 1.25rem + 2.5vw, 3rem)` | 1.1 | −0.03em | Case titles, statements |
| `type.metric.xl` | Mono 500 | `clamp(2.75rem, 1.5rem + 5vw, 5rem)` | 1.0 | −0.03em | Metric values (tabular) |
| `type.h3` | Geist 600 | 24 px | 32 | −0.01em | Subheads |
| `type.body.lg` | Geist 400 | 20 px (18 mobile) | 32 (28) | 0 | Lead paragraphs, value line |
| `type.body` | Geist 400 | 16 px | 24 | 0 | Default text |
| `type.body.sm` | Geist 400 | 14 px | 20 | 0 | Captions, helper text |
| `type.label` | Mono 500, uppercase | 12 px | 16 | 0.06em | `§ 02 · OPERATE`, agent chips, meta |
| `type.code` | Mono 400 | 14 px | 20 | 0 | Changelog, ADR snippets, tooltips |
| `type.button` | Geist 600 | 16 px | 24 | 0 | Buttons |

### 3.2 Rules

- Minimum text size 12 px, only for `type.label`. Body never below 16 px (14 px captions and code).
- Reading measure: 60–68 characters (`max-width: 68ch`). Display may run wider.
- Editorial feel comes from scale, hairline rules, `§` numbering and tight display, never from a serif or italics.
- Numbers in metrics, git log, labels and the build counter use Mono with `font-variant-numeric: tabular-nums`.
- Units next to a metric value use Geist 500 at 40% of the number size.
- Uppercase is reserved for `type.label`.
- PT-BR strings run 15–20% longer than EN: containers must tolerate both without truncation.
- `lang` on `<html>` follows the selected language; numbers follow locale (`1.200` / `1,200`).
- No-JS: text is final and complete in the HTML; fonts degrade without layout shift.

---

## 4. Space, Grid, Shapes and Depth

### 4.1 Spacing (8pt)

| Token | px | Use |
|---|---|---|
| `space.0.5` | 4 | Micro-gaps (icon↔label) |
| `space.1` | 8 | Tight stacks |
| `space.1.5` | 12 | Chip/input vertical padding (micro only) |
| `space.2` | 16 | Default gap, mobile gutter |
| `space.3` | 24 | Card padding, grid gutter, ambient grid cell |
| `space.4` | 32 | Block spacing |
| `space.5` | 40 | — |
| `space.6` | 48 | Large block spacing, desktop margin |
| `space.8` | 64 | Section inner spacing |
| `space.10` | 80 | Section padding (mobile) |
| `space.12` | 96 | Section padding (tablet) |
| `space.16` | 128 | Section padding (desktop) |
| `space.20` | 160 | Hero padding (wide) |

Half-steps (4, 12) are allowed only for micro-padding inside controls; layout uses multiples of 8. **Every block snaps to the 8 px grid**; this is also what the agents visibly do.

### 4.2 Layout

- **Grid:** 12 columns, gutter `space.3` (24), content max-width 1280 px, reading column 680 px.
- **Ambient grid:** a `grid.dot` dot every 24 px on `bg.base`, static, always visible at low contrast. **Inspect** adds 8 px minor lines and the column overlay.
- **Side margins:** mobile 24 · tablet 32 · desktop 48 · wide 64.
- **Breakpoints:** `sm` 640 · `md` 768 · `lg` 1024 · `xl` 1280 · `2xl` 1536.
- **Sections:** `min-height: 100svh` for the hero; others by content. Vertical padding `space.10` → `space.16`.
- **Top bar:** 64 px (desktop), 56 px (mobile). Anchor offset = bar height + `space.2`.
- **Asymmetry:** cases use staggered 7+5 / 5+7 column pairs on desktop; metrics are 2–3 panels per row; experience is a two-column changelog.
- **Safe areas:** respect `env(safe-area-inset-*)` on bars and sheets.
- **Layout is reserved up front:** blocks occupy their final box before being "built" (no CLS).

### 4.3 Radii

| Token | px | Use |
|---|---|---|
| `radius.none` | 0 | Case overlay, rules, full-bleed |
| `radius.xs` | 2 | Agent chips, code tags |
| `radius.sm` | 4 | Posters, panels, tooltips |
| `radius.md` | 8 | Buttons, inputs, form panel, sheet |
| `radius.pill` | 999 | Switch track, segmented language control only |

### 4.4 Borders

| Token | Spec | Use |
|---|---|---|
| `border.hairline` | 1 px `border.hairline` | Editorial rules, panel outlines, dividers |
| `border.control` | 1 px `border.control` | Inputs, secondary buttons, chips |
| `border.draft` | 1 px dashed `border.control` | Blocks in draw/copy state |
| `border.accent` | 1 px `accent.edge` | Hover/active outlines, snapped blocks |
| `rule.phase` | 2 px `accent.edge` | Active phase underline |
| `guide.line` | 1 px `accent.edge` (alpha 0.7) | Alignment guides during snap |
| `handle.corner` | 6 × 6 px square, `bg.base` fill, 1 px `accent.edge` | Selection corners on blocks being built |
| `focus.ring` | 2 px `focus.ring` + 2 px offset (`bg.base`) | Every focusable element |

### 4.5 Depth

Depth comes from **luminance and hairlines**; shadows are layered and discreet. Alpha applies to `shadow.tint`.

| Token | Dark recipe | Light recipe | Use |
|---|---|---|---|
| `depth.0` | none | none | Page |
| `depth.1` | inset 0 1px 0 `depth.highlight`; 0 1px 2px `shadow.tint/0.40` | 0 1px 2px `shadow.tint/0.06`; inset 0 1px 0 `depth.highlight` | Panels, form |
| `depth.2` | inset 0 1px 0 `depth.highlight`; 0 4px 8px `shadow.tint/0.35`; 0 12px 24px `shadow.tint/0.30` | 0 1px 2px `shadow.tint/0.05`; 0 8px 24px `shadow.tint/0.09` | Poster hover, tooltips, menus |
| `depth.3` | 0 8px 16px `shadow.tint/0.40`; 0 32px 64px `shadow.tint/0.50` | 0 2px 4px `shadow.tint/0.06`; 0 16px 48px `shadow.tint/0.14` | Sheet, Build log drawer |
| `glow.accent` | 0 0 0 1px `accent.glow`; 0 0 24px `accent.glow` | same recipe, light `accent.glow` | Active phase node, primary hover only |

- **Glass (backdrop blur 12 px)** is allowed in exactly two places: the top bar and the mobile pipeline sheet.
- **Agent cursors** carry no shadow, only a 1 px `agent.outline`.
- **Performance:** animate only `transform`, `opacity` and (for the theme reveal) `clip-path`; stroke-dash for drawn outlines. Shadows and glows change by crossfading layers, never by animating `box-shadow`. WebGL DPR cap 1.75.

### 4.6 Iconography

- Outline icons from one inline SVG sprite; 1.5 px stroke, 20 px (24 px for primary actions), `currentColor`, square caps and mitered joins (technical-drawing feel).
- Required glyphs: arrow-up-right, arrow-right, close, menu, sun, moon, half-circle (auto), check (drawable), alert, chevron, loop (return arrow), grid, log, replay, skip, external-link, download.
- Agent glyphs (12 px, geometric, in chips): `planner` ◇ · `designer` ○ · `builder` □ · `tester` △ · `reviewer` ◁ · `deployer` ▷.
- No emoji, no icon fonts, no sparkles, no robot or brain icons. Icon-only controls always have an accessible name.

---

## 5. Components

**Shared state grammar** (every interactive component declares all of these, or marks `n/a`):

| State | Rule |
|---|---|
| Default | Resting appearance |
| Hover | Only under `@media (hover: hover)`; never the only way to reach information |
| Pressed | Instant feedback (`dur.instant`), slight compress |
| Focus | `focus.ring` on `:focus-visible` |
| Disabled | `text.disabled` + `bg.sunken`, `aria-disabled` |
| Loading | Keep dimensions, spinner or skeleton, `aria-busy="true"` |
| Empty | Explain what is missing and what to do |

Touch target minimum: 44 × 44 px. No single-key shortcuts (WCAG 2.1.4); all tools are buttons.

### 5.1 Top bar and wordmark

- **Anatomy:** wordmark · pipeline (5.2, desktop ≥1024) · tools: Build log, Inspect, language switch, theme toggle · contextual CTA "Solicitar CV" (small primary) · compact phase chip + menu (below 1024).
- **Behavior:** transparent over the hero; after 8 px scroll gains `bg.base` at 72% + blur + a bottom hairline. The CTA appears only after the hero CTAs leave the viewport. The bar never hides on scroll.

| State | Spec |
|---|---|
| Default | Transparent, no border |
| Scrolled | Blur + hairline, `depth.0` |
| Link hover | Label to `text.primary`, 1 px underline draws left→right (`dur.fast`) |
| Pressed | Label opacity 0.8 |
| Focus | `focus.ring` |
| Loading / Empty | `n/a` |

- **Accessibility:** `<header>` with `<nav aria-label>`; "Pular para o conteúdo / Skip to content" is the first focusable element.

### 5.2 SDLC pipeline (navigation)

- **Anatomy:** seven nodes on a horizontal track — `Plan · Design · Build · Test · Review · Deploy · Operate` — each node a 8 px ring + `type.label` text; a thin **return path** curves back from Operate to Plan (loop icon at its midpoint) to show the cycle.
- **Section ↔ phase map:** Hero → Plan · Impact → Operate · Experience → Build · Cases → Design, Build, Test, Review · Contact → Deploy. In a case overlay, the scene highlights its phases (6.2 #8).
- **Behavior:** shows the **current phase(s)** only; no progress fill, no "completed" checks (the SDLC is a loop). Clicking a node scrolls to its section (Design/Test/Review go to `#cases`). Hovering a node lights the matching slab in the hero stack (5.6). Agents *park* beside their own phase node when idle; *Operate* has none.
- **Compact (<1024):** a chip `PLAN · 1/7` opens a sheet (`radius.md`, `depth.3`, blur) listing the nodes as a vertical loop with section links.

| State | Spec |
|---|---|
| Idle | Ring `border.control`, label `text.tertiary` |
| Current | Node filled `accent.fill`, `glow.accent`, label `text.primary`, `rule.phase` underline |
| Hover | Ring `border.accent`, tooltip with the section name, matching slab lights |
| Pressed | Node scale 0.9 |
| Focus | `focus.ring` around node + label |
| Disabled / Loading / Empty | `n/a` |

- **Accessibility:** `<nav aria-label="Ciclo de desenvolvimento / Development cycle">`, `aria-current="true"` on current phases; sheet is a dialog (focus trap, `Esc`, focus returns to the chip).

### 5.3 Theme toggle and Language switch

- **Theme toggle:** 40 px icon button (44 on touch) cycling **Auto → Light → Dark**. Icon shows the current state (half-circle / sun / moon). Accessible name states state and action: "Tema: Automático. Alterar para Claro" / "Theme: Auto. Switch to Light".
- **Language switch:** segmented `PT | EN` (`radiogroup`); first visit follows the browser; the choice persists.

| State | Theme toggle | Language switch |
|---|---|---|
| Default | `text.secondary` icon | Pill with `border.control`; active segment `bg.raised` + `text.primary` |
| Hover | Icon `text.primary`, `bg.raised` square | Inactive label to `text.primary` |
| Pressed | Scale 0.92 | Scale 0.97 |
| Focus | `focus.ring` | `focus.ring` on the segment |
| Loading | During the reveal, pointer events locked ≤ `dur.scene` | `n/a` |
| Disabled / Empty | `n/a` | `n/a` |

- **Behavior:** the theme change uses a circular clip-path reveal from the button (View Transitions API; fallback 200 ms cross-fade; instant in reduced motion). Language swaps text in place, keeping scroll position.
- **Accessibility:** arrow keys move within the segmented control; `aria-live="polite"` announces the new state.

### 5.4 Buttons and links

| Variant | Spec |
|---|---|
| Primary | `accent.fill`, `accent.on-fill` label, `radius.md`, `type.button`; 40 sm / 48 md (default) / 56 lg; in light a 1 px `accent.edge` border; optional trailing arrow |
| Secondary | Transparent, `border.control`, `text.primary` |
| Tertiary (text link) | `text.primary`, 1 px underline offset 4 px; arrow-up-right for external |

| State | Primary | Secondary | Tertiary |
|---|---|---|---|
| Hover | `accent.fill-hover`, translateY(−1px), `glow.accent`, arrow +4 px | `border.accent`, `bg.surface` | Underline `accent.edge`, redraws left→right |
| Pressed | `accent.fill-pressed`, scale 0.98 (`dur.instant`) | Scale 0.98 | Opacity 0.8 |
| Focus | `focus.ring` | `focus.ring` | `focus.ring` |
| Disabled | `bg.sunken` + `text.disabled`, `aria-disabled` | Same | Same |
| Loading | Label stays, arrow → 16 px spinner, width locked, `aria-busy` | Same | `n/a` |
| Empty | `n/a` | `n/a` | `n/a` |

- External links announce "(abre em nova aba / opens in new tab)". Trackable elements carry `data-track`.

### 5.5 Hero (Scene 01 · Plan)

- **Anatomy:** label `§ 01 · PLAN` → headline `type.display.xl` ("Mobile Software Engineer") → second line `type.display.md` in `text.secondary` ("Flutter & iOS + AI-Driven Engineer") → value line `type.body.lg` (max 56ch) → CTA row (primary "Solicitar CV", secondary "Ver cases") → tertiary links (LinkedIn, e-mail) → **build status chip** (5.9).
- **Layout:** copy left, isometric stack right/behind with `scene.scrim` under copy. Headline, value line and CTAs are in the initial HTML and paint before JS.

| State | Spec |
|---|---|
| Default (pre-3D) | Copy + static SVG isometric poster (same composition as the 3D) |
| Enhanced (Full) | Canvas fades in over the poster (`dur.slow`) after first paint and idle; agents begin building the surrounding system |
| Lite / reduced | Poster remains; page is born assembled |
| Loading | The poster *is* the loading state; never a spinner or blank |
| Empty | `n/a` |

- **Accessibility:** one `<h1>`; poster and canvas `aria-hidden`; text contrast guaranteed by `scene.scrim`.

### 5.6 Isometric stack (Three.js)

- **Subject:** four isometric slabs — `UI`, `Domain`, `Data`, `Infra/CI` — each a layer of low-poly instanced modules (≈24 per layer; tune by profiling), built bottom-up by the agents. Rendered with `scene.slab` fills and `scene.edge` edges; **lit** modules use `scene.slab-lit`.
- **Phase → layer lighting** (on pipeline hover or current phase): Plan → outline of the whole stack · Design → UI + Domain · Build → all slabs fill in sequence · Test → Domain + Data · Review → all edges brighten · Deploy → Infra/CI · Operate → Infra/CI + Data.
- **Interaction:** pointer parallax up to 4° (damped lerp 0.08); no drag or zoom. The agents' overlay anchors follow projected module positions each frame.
- **Loading:** Three.js loads as a tree-shaken async chunk after first paint.

| State | Spec |
|---|---|
| Loading | Poster visible |
| Running | Render loop active only while visible (IntersectionObserver) and the tab is visible |
| Paused | Offscreen or hidden tab: loop stops, last frame retained |
| Lite | Poster only; WebGL never loaded |
| Error / no WebGL | Silent fallback to poster |

- **Accessibility:** decorative; no information lives only in 3D.

### 5.7 Agent cursor (swarm)

- **Anatomy:** an arrow cursor in `agent.*` with `agent.outline`, plus a label chip (`radius.xs`, `type.label`, `agent.label-text`) holding the glyph and the role name (`builder`).
- **Roster:** `planner ◇` (Plan, parks at Plan) · `designer ○` (Design) · `builder □` (Build) · `tester △` (Test) · `reviewer ◁` (Review) · `deployer ▷` (Deploy). *Operate* has no agent.
- **Rules:** Full tier only. At most 3 agents move at once; one task per agent. Agents move along curved paths (`dur` 600–1100 ms, `ease.glide`), never straight lines, and **never pause over text**. They park beside their phase node or at block edges. Agents live in a fixed overlay (`pointer-events: none`) and never take focus.
- **Task tooltip:** proximity-based (pointer within 24 px of an agent) — no pointer events on agents. Shows `type.code` text such as `builder → Metric/Panel · snap 8pt` in a `bg.raised` tooltip (`depth.2`).

| State | Spec |
|---|---|
| Parked | At the phase node, chip visible, 70% opacity |
| Moving | Full opacity, subtle 2 px trailing guide in the agent hue (alpha 0.4) |
| Working | Pauses on a block edge; chip shows the verb (`drawing` / `copying` / `snapping`) |
| Proximity hover | Tooltip appears (`dur.fast`) |
| Disabled / Loading | `n/a` |
| Empty | No agents in Lite or reduced motion; Build log (5.9) still describes the build |

- **Accessibility:** `aria-hidden`; the Build log is the accessible equivalent.

### 5.8 Block build lifecycle

Every block (panel, poster, entry, form, diagram node) passes through these states. Content and layout are reserved and in the DOM from the start.

| State | Visual | Duration |
|---|---|---|
| `ghost` | Reserved space; text shown as `text.tertiary` at low weight (no blank holes) | — |
| `drawing` | `border.draft` outline strokes in; `handle.corner` squares appear | `dur.slow` |
| `copying` | A ghost copy travels from the **source-of-truth tag** (a mono chip like `Card/Metric` or `color.accent`) to the target | `dur.base` + travel |
| `snapping` | Block moves to the 8 px grid; `guide.line` guides flash; no overshoot | `dur.base` |
| `committed` | Outline → solid surface, corners and guides vanish, text to final contrast; the status chip counter advances | `dur.fast` |
| `replaying` | Returns to `ghost` and runs again (user-triggered) | — |
| `skipped` | Jumps straight to `committed` | `dur.instant` |

- **Budget:** ≈1.2 s per block; hero system ≤ 4 s; each later section ≤ 3.5 s from the moment 25% of it is visible.
- **Fast-scroll rule:** if the visitor scrolls past a section quickly, its blocks fast-forward to `committed`. The build never makes anyone wait.
- **Once per section per session.** Revisits show the committed state.

### 5.9 Build controls: Skip, Replay, Inspect, Build log, status chip

| Control | Anatomy and behavior |
|---|---|
| **Skip build** | Small secondary button bottom-left during the first build ("Pular montagem"); commits everything, persists the choice in `localStorage`, then disappears |
| **Replay** | Icon + label ("Refazer montagem") in each section header (right aligned); replays that section only |
| **Inspect** | Toggle in the top bar. On: adds 8 px minor lines, column overlay, component name tags (`Card/Metric · space.3`) and token chips (`color.accent`) over blocks; labels also appear for the focused element. Works in Full and Lite |
| **Build log** | Button in the top bar opens a non-modal drawer (`depth.3`, `radius.md`) with a keyboard-navigable text list of what actually ran: `00:03 builder · committed Metric/Panel (snap 8pt)`. It also records "build skipped" and "lite tier, no agents". Real events only |
| **Build status chip** | In the hero: `type.label` + 8 px dot. `Montando 07/12` (accent dot) → `Build concluído` (`status.success` + check). Shows `Build concluído` immediately in Lite. Counts real blocks |

| State (all controls) | Spec |
|---|---|
| Default | Secondary/icon-button grammar (5.4) |
| Hover / Pressed / Focus | As 5.4 |
| Active (Inspect on, drawer open) | `aria-pressed` / `aria-expanded` true; border `accent.edge` |
| Disabled | While a build is already replaying, Replay is `aria-disabled` |
| Loading / Empty | Build log empty state: "Nenhum evento ainda / No events yet" |

- **Accessibility:** all are real buttons; the drawer is a labeled region (`aria-controls`, `aria-expanded`), not a live region (it must not announce spam).

### 5.10 Metric panel (Operate)

- **Anatomy:** label `type.label` → value `type.metric.xl` + unit → one-line context (`type.body`) → sparkline or before→after bars → selo "Antes → Depois" with `status.*` only if a real result → range chip (`type.label`, e.g., `JAN–JUN`) → "How measured" disclosure.
- **Layout:** `bg.surface` panel, `border.hairline`, `radius.sm`, `depth.1`, 2–3 per row.
- **Behavior:** the value is **committed** by the builder agent; the sparkline strokes in once (`dur.slow`) and stays static. **No count-up, no ticking, no live simulation.** Before→after bars use `data.before` / `data.after` with text values (never color alone).

| State | Spec |
|---|---|
| Default (committed) | Final value in the DOM, chart drawn |
| Building | Block lifecycle (5.8) |
| Hover / focus / tap | "How measured" opens inline (`aria-expanded`), `border.accent` on the panel |
| Pressed | The disclosure toggle follows 5.4 |
| Loading | Skeleton on `bg.sunken` with a slow 1.6 s opacity pulse |
| Empty (placeholder) | `—`, label "Em breve / Soon", `border.draft` dashed, no animation |
| Disabled | `n/a` |

- **Accessibility:** screen readers get the final value as text; the chart has a text summary ("de 4,2% para 0,3%"); units spelled out.
- **Placeholder examples** (replace with real data; never publish as is): `[Metric A] 00%` crash rate · `[Metric B] 00 days → 00` release cycle · `[Metric C] 00×` build time.

### 5.11 Experience entry (Build)

- **Anatomy:** two columns. Left (sticky, top offset `space.12`): company, period, symbolic version (`v3.0`). Right: role, changelog lines in `type.code` with Conventional Commit prefixes (`feat`, `fix`, `perf`, `refactor`, `docs`), stack chips, expand toggle. A `rule.phase` line runs down the left edge.
- **Content rule:** lines come only from real achievements supplied by the owner. **No invented hashes, commits or dates.** Prefixes are neutral (no color coding).

| State | Spec |
|---|---|
| Default | Collapsed (first 3 lines visible) |
| Building | Block lifecycle (5.8) |
| Active (in view) | Company at `text.primary`, line segment `accent.edge` |
| Hover | Entry on `bg.surface`, toggle chevron nudges |
| Pressed | Toggle scale 0.97 |
| Focus | `focus.ring` on the toggle |
| Expanded | Chevron rotates 180°, `aria-expanded="true"` (grid-rows 0fr→1fr, `dur.base`) |
| Loading / Disabled | `n/a` |
| Empty | "Histórico em atualização / History updating" card, non-interactive |

- **Mobile:** single column; company line sticks as a compact strip.
- **Accessibility:** chronological `<ol>`; toggle is a `<button aria-controls>`; readable at 200% zoom.

### 5.12 Case poster (list)

- **Anatomy:** mono index (`CASE 01`), domain tags (Flutter / iOS / Architecture / AI-Driven), `type.display.md` title, one-line problem, headline metric (mono), generative vector artwork (SVG composition of architecture-like nodes and lines; **no client screenshots**, NDA-safe), "Abrir case →" affordance.
- **Layout:** 4:5 ratio, `bg.surface`, `border.hairline`, `radius.sm`, staggered editorial grid.

| State | Spec |
|---|---|
| Default | `depth.1` |
| Building | Block lifecycle (5.8) |
| Hover (pointer) | translateY(−4px), `depth.2`, `border.accent`; artwork nodes snap into alignment (a mini-echo of the hero concept); affordance slides in |
| Pressed | Scale 0.99 |
| Focus | `focus.ring`; affordance visible |
| Loading | Artwork skeleton on `bg.sunken`, slow opacity pulse |
| Disabled | `n/a` |
| Empty | "Case em breve" poster: `border.draft`, no hover, `aria-disabled` |

- **Mobile:** the affordance label is always visible.
- **Accessibility:** one `<a href="#case/<slug>">` per poster with a descriptive name; artwork `aria-hidden`.

### 5.13 Case overlay (PR + ADR)

- **Anatomy:** header (case index, title, phase tags in view, close button with "Esc" hint) → **S1 Problem** `[Plan]` (statement in `type.display.md` + 2–3 facts) → **S2 Solution / Architecture** `[Design · Build]` (animated SVG diagram built live) → **S3 Decisions** `[Review]` (ADR block: context, alternatives, trade-offs, decision) → **S4 Impact** `[Test]` (metric panels, stack chips, "Próximo case →", "Voltar aos cases").
- **Live diagram:** on opening, `designer` and `builder` agents run the block lifecycle node by node (draw → copy from component tags → snap with guides → commit); edges follow. Lite: committed diagram.
- **Behavior:** shared-element transition from the poster (FLIP); the page behind is locked and `inert`; the overlay scrolls internally (`overscroll-behavior: contain`); hash `#case/<slug>` gives a deep link and Back closes it; `Esc` closes; focus is trapped and returns to the originating poster.

| State | Spec |
|---|---|
| Opening | Poster expands to full screen (`dur.scene`, `ease.inout`); content staggers in (`dur.base`, 60 ms offset) |
| Open | `bg.base`, `radius.none` |
| Closing | Reverse FLIP |
| Reduced / Lite | 120 ms cross-fade, no FLIP, diagram committed |
| Not found | Unknown slug: "Case não encontrado" + link to the list |
| Hover / Pressed / Focus | Close button follows 5.4 secondary; diagram nodes: hover `border.accent` + tooltip; focus `focus.ring` |
| Loading | Scene skeletons if content is lazy-loaded |
| Empty | `n/a` (cases without content are posters in the empty state) |

- **Accessibility:** `role="dialog" aria-modal="true" aria-labelledby`; background `inert`; the diagram has a text alternative (ordered list of steps); every scene is readable without animation.

### 5.14 Deploy (Contact) and CV Request form

- **Anatomy:** label `§ 05 · DEPLOY` → two large links in `type.display.lg` ("LinkedIn ↗", "{email} ↗") with an underline that draws left→right → optional small portrait → CV Request panel (`bg.surface`, `radius.md`, `depth.1`).
- **Fields:** Name (required), Email (required), Company / Role / Project (optional), Message (optional); submit "Solicitar CV". Hidden honeypot field.
- **Field anatomy:** visible label above (`type.body.sm`, 500) → input (48 px tall, `radius.md`, `bg.surface`, `border.control`) → helper or error text. Required fields say "(obrigatório)/(required)" in the label, not just an asterisk.
- **Deploy pipeline (real states):** on submit, a three-step status row `Validando → Enviando → Entregue` appears under the button. Each step is `status.pending` until it actually completes, then `status.success` + check; a failure marks **that** step with `status.error` + alert icon.

| State | Field | Form |
|---|---|---|
| Default | As above | Panel at rest |
| Hover | Border to `text.secondary` | — |
| Focus | Border `accent.edge` + `focus.ring` | — |
| Filled | `text.primary` | — |
| Error | Border `status.error` + alert icon + message (`aria-invalid`, `aria-describedby`); validated inline on blur | On submit, focus moves to the first invalid field |
| Disabled | `bg.sunken`, `text.disabled` | — |
| Loading | Read-only fields | Submit in loading state; steps advance as real events occur |
| Success | — | All three steps checked; panel replaced by a confirmation heading ("Recebi seu pedido."), focus moves to it; the check strokes in (`dur.slow`) |
| Service failure | Data preserved | Failing step marked; `role="alert"` block with plain message + direct `mailto:` link pre-filled; retry stays |
| Empty | `n/a` | `n/a` |

- **Accessibility:** native `<form>`, labels bound to inputs, correct `type` and `autocomplete`; honeypot `aria-hidden`, `tabindex="-1"`; steps are text, not color alone; the step status is announced via `aria-live="polite"`.

### 5.15 Footer and "Reduce effects" switch

- **Anatomy:** copyright · short stack line · switch "Reduzir efeitos / Reduce effects" · link back to top.
- **Behavior:** the switch persists and forces the **Lite tier** immediately (no agents, no WebGL, no pinned effects). Its initial state mirrors `prefers-reduced-motion` and device detection.

| State | Spec |
|---|---|
| Off / On | Pill track (`border.control` → `accent.fill`), 16 px thumb |
| Hover | Track border `text.secondary` |
| Pressed | Thumb widens 2 px |
| Focus | `focus.ring` |
| Disabled / Loading / Empty | `n/a` |

- **Accessibility:** `role="switch"`, `aria-checked`.

### 5.16 Composition example: opening a case

Visitor reaches `§ 04 · CASES` → the section arrives at 25% visibility → `designer` and `builder` run the lifecycle on the posters (≈3 s) → the visitor focuses a poster → `Enter` → FLIP opens the overlay, hash becomes `#case/<slug>`, focus lands on the title, the pipeline highlights Plan → S1 states the problem → S2: agents draw the architecture node by node while the hero's `Infra/CI`-style slab logic stays idle → S3 shows the ADR → S4 commits the metric panels → `Esc` closes, focus returns to the poster, hash returns to `#cases`. The Build log records each step.

---

## 6. Microinteractions and Motion

### 6.1 Duration and curve tokens

| Token | Value | Use |
|---|---|---|
| `dur.instant` | 80 ms | Pressed feedback, skip |
| `dur.fast` | 160 ms | Hover, underline, tooltips, commit |
| `dur.base` | 240 ms | Disclosure, snap, fades |
| `dur.slow` | 400 ms | Outline draw, chart draw, canvas fade-in, check draw |
| `dur.scene` | 600 ms | Overlay open/close, theme reveal |
| `dur.epic` | 1000 ms | Hero intro, stack assembly steps |
| `ease.out` | `cubic-bezier(0.16, 1, 0.3, 1)` | Entrances, snap |
| `ease.inout` | `cubic-bezier(0.65, 0, 0.35, 1)` | FLIP, theme reveal |
| `ease.glide` | `cubic-bezier(0.45, 0, 0.15, 1)` | Agent travel paths |
| `ease.in` | `cubic-bezier(0.7, 0, 0.84, 0)` | Exits |
| `ease.linear` | `linear` | Scroll-scrubbed progress only |

Prefer CSS scroll-driven animations (`animation-timeline`) where supported, `IntersectionObserver` + `requestAnimationFrame` otherwise. Animate only `transform`, `opacity`, stroke-dash and (theme reveal) `clip-path`.

### 6.2 Choreographies

1. **First load (Full):** copy is visible at first paint; after idle the canvas fades in (`dur.slow`); `planner` and `designer` draw the hero system (grid, panels, pipeline), `builder` assembles the stack from `Infra/CI` up; the status chip counts real blocks; complete in ≤4 s.
2. **Agent travel:** curved path along `ease.glide`, 600–1100 ms; never crosses text zones when avoidable; max 3 moving at once.
3. **Block lifecycle:** draw → copy → snap → commit (5.8).
4. **Section arrival:** build starts at 25% visibility; fast scroll fast-forwards to committed; once per section per session.
5. **Pipeline change:** the previous node's glow fades out (`dur.fast`), the new node fills (`dur.base`), the `rule.phase` underline slides between them (`ease.out`).
6. **Stack assembly:** slabs rise from the base layer, modules appear and align as the agents commit; on pipeline hover the matching slab brightens (`dur.fast`).
7. **Metric panel:** committed by `builder`; the sparkline strokes in once (`dur.slow`); no count-up.
8. **Case overlay:** FLIP (`dur.scene`); phase tags light in order S1 Plan → S2 Design + Build → S3 Review → S4 Test as scenes enter; the diagram builds live.
9. **Deploy pipeline:** steps change only on real events; the check strokes in (`dur.slow`); on failure, the failed step shakes 2 px once (`dur.base`) and the `mailto:` block rises in.
10. **Theme reveal:** circular clip-path from the toggle (`dur.scene`, `ease.inout`); fallback 200 ms cross-fade.
11. **Replay:** the section returns to `ghost` (`dur.fast`) and runs choreography 4 again.
12. **Inspect on/off:** grid lines and name tags fade in (`dur.base`); name tags never move content.

### 6.3 Sound and haptics

**None.** No audio and no vibration anywhere. A recruiter may open the site in an office; silence is part of the trust. This is an explicit product decision.

### 6.4 Reduced motion and Lite tier

Active when `prefers-reduced-motion: reduce`, when "Reduce effects" is on, or when Lite is detected (`pointer: coarse`, low memory/CPU).

| Element | Reduced / Lite version |
|---|---|
| Agents | Not rendered; Build log still available |
| Hero 3D | Static SVG isometric poster; WebGL never loaded |
| Build lifecycle | Page is born **committed**; Lite adds a CSS-only snap-in per section (8 px translate + fade, `dur.base`, once); reduced-motion uses opacity ≤120 ms, no translate |
| Pipeline | Same; phase highlight is instant |
| Inspect | Available (cheap) |
| Agent tooltips | Full tier only |
| Stack parallax / hover lighting | Off |
| Case overlay | 120 ms cross-fade, no FLIP |
| Theme reveal | Instant |
| Sparklines / checks | Drawn, no animation |
| Scroll behavior | `scroll-behavior: auto` |

"Skip build" persists the choice; the Build log notes the tier. The Three.js loop pauses offscreen or when the tab is hidden.

### 6.5 Trends: in and out

| In (with purpose) | Why |
|---|---|
| Agent cursors with role labels | It is the concept: a visible AI-driven workflow |
| Dashed wireframe → snap-to-grid → commit | Makes system rigor tangible |
| Isometric low-poly stack | Architecture as image |
| SDLC pipeline as loop | Shows process maturity |
| View Transitions (theme, case open) | Continuity without custom engines |
| Backdrop blur on top bar and sheet only | Legibility over the canvas |
| Dark-first with a true light twin | Workbench atmosphere without excluding daylight users |

| Out | Why |
|---|---|
| Scroll-jacking, scroll-snap fights | Violates golden rule 3 |
| Glassmorphism elsewhere, aurora blobs, neon gradients | Generic "AI" look |
| Glowing brains, ✨, robots, chat bubbles | AI cliché |
| Matrix-style green text, typing terminals | Terminal cosplay |
| Count-up and fake live tickers | Violates "nothing is faked" |
| Custom replacement cursors for the visitor | Hurts usability |
| Looping decorative animation | Competes with content; costs battery |
| Preloaders and splash screens | Contradict FCP < 1 s |

---

## 7. Anti-patterns

**Brand and layout**
- Never use the dev-template pattern ("Olá, eu sou…" hero, avatar, skill-bar lists, generic card grids).
- Never use a gray, boxed, widget-style corporate dashboard; panels are hairline-defined and editorial.
- Never show client screenshots, logos or details under NDA.
- Never map content to a phase that does not fit it (see 1.2 table).

**AI and agent behavior**
- Never use AI clichés: glowing brains, ✨ icons, chat bubbles, robot mascots, "thinking…" dots.
- Never show more than 3 moving agents, give an agent text to read, or let an agent pause over text.
- Never let agents intercept pointer events, take focus, or replace the visitor's cursor.
- Never present decorative output as real: no fake logs, hashes, commits, metrics, latencies or status.

**Color**
- Never use purple, purple-blue gradients, neon cyan or terminal green as identity.
- Never use the accent for agents, body text or section backgrounds; never more than one accent focal per viewport.
- Never use `status.error` as an emphasis color.
- Never rely on color alone for meaning; never use a forbidden pair from 2.2.

**Typography**
- Never add a third family or a serif; never use uppercase outside `type.label`.
- Never size body below 16 px or labels below 12 px; never use proportional digits for metrics.

**Motion and 3D**
- Never lock, slow, snap or hijack the scroll.
- Never let the build delay first paint, hide text behind a blank, or shift layout.
- Never loop decorative motion; never count up or tick numbers; never animate layout properties or `box-shadow`.
- Never play sound or trigger vibration.

**Depth**
- Never use glass outside the top bar and the pipeline sheet; never stack heavy single drop shadows; never glow non-active elements.

**Copy**
- Never use the forbidden words (1.5), hype, or exclamation-driven enthusiasm.
- Never use engineering jargon on buttons, forms or errors; never publish a placeholder metric as if it were real.

**Accessibility and performance**
- Never remove the focus ring; never hide information behind hover only; never add single-key shortcuts.
- Never ship without the Lite and reduced-motion paths or the "Reduce effects" switch.
- Never gate hero copy or CTAs behind JS or the 3D chunk.
- Never exceed the targets: FCP < 1 s; Three.js loaded asynchronously.

---

## 8. New-screen checklist

- [ ] The screen belongs to a section and SDLC phase (1.2) and carries a `§ NN · PHASE` label.
- [ ] Decision order respected: usability → system → polish.
- [ ] Only tokens used; zero raw hex or rgba outside section 2.
- [ ] Spacing on the 8pt grid (half-steps only for micro-padding); every block snaps to 8 px; layout on the 12-column grid.
- [ ] Type uses scale tokens; body ≥16 px; measure ≤68ch; metrics in tabular Mono; no serif.
- [ ] Every text/background pair is in the approved list (2.2); no forbidden pair; text over canvas has `scene.scrim`.
- [ ] At most one accent focal point per viewport; agents never use the accent.
- [ ] Both themes (Auto, Light, Dark) and both languages (PT-BR/EN) inspected without truncation.
- [ ] Every interactive element declares default, hover (pointer-only), pressed, focus, disabled, loading and empty (or `n/a`).
- [ ] New blocks implement the build lifecycle (5.8) with reserved layout, a `ghost` state with readable text, and a fast-forward path.
- [ ] Agents are decorative (`aria-hidden`); content is in the DOM and accessibility tree from the start; events are recorded in the Build log.
- [ ] Touch targets ≥44 px; keyboard path complete; focus order logical; `:focus-visible` ring present; no single-key shortcuts.
- [ ] Heading hierarchy correct (one `<h1>`); landmarks present.
- [ ] Motion uses `dur.*` and `ease.*` tokens, only `transform`/`opacity`/stroke-dash/`clip-path`; the scroll is never hijacked.
- [ ] Lite and reduced-motion versions exist and were tested ("Reduce effects" on, `prefers-reduced-motion` on, coarse pointer).
- [ ] Hero text and CTAs render without JS or the 3D chunk; FCP target held.
- [ ] Nothing is faked: all numbers real or visible placeholders; all pipeline and status states reflect real events.
- [ ] Copy follows 1.5: no forbidden words; engineering vocabulary only in labels and headers.
- [ ] Trackable interactions carry `data-track` (case opens, CTA clicks, form submit, section scroll depth).
- [ ] Nothing here contradicts `PRODUCT.md`; open items (1.6) are untouched or recorded.
