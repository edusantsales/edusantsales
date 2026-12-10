# Design DNA — edusantsales (Portfolio "Friction to Delivery")

> **Status:** Draft  
> **Version:** 1.0  
> **Date:** 2026-12-09  
> **Audience:** Designers, front-end engineers and AI agents building `web/`  
> **Mode:** both (Auto by OS preference + manual toggle). Dark is the reference theme.

> Source-of-truth for visual identity.
> Any person or AI reading this file creates screens with this personality without further questions.
> On conflict with another design source, this document wins.

**How to read:**
- Hex values appear **only in section 2** (shadow tint colors too). Components and screens speak only in **tokens**.
- Decision order on any screen: **usability → system → polish**.
- If undocumented, derive from the concept (1.2) and the golden rules (1.3).
- Tokens are CSS custom properties. Theme is set by `data-theme="light|dark"` on `<html>`; when absent, follow `prefers-color-scheme`. Tailwind maps to the same variables (no hardcoded colors in utilities).

---

## 1. Identity

### 1.1 Summary

| Field | Value |
|---|---|
| Product | Personal portfolio treated as a digital product — Eduardo Sant'Ana Sales |
| Platform | Web, single-page, static (HTML + Tailwind CSS + Three.js), hosted on GitHub Pages |
| Audience | Recruiters, product teams, potential clients and engineering collaborators (Brazil + international). They give it seconds, not minutes |
| Feelings (in priority order) | 1. Technical precision · 2. Confidence · 3. Cinematic enchantment |
| Never look like | Dev-template portfolio · Gray corporate dashboard · Crypto/neon gamer · Effects that lock the scroll · Generic "AI" look (purple-blue gradients, glass everywhere, emoji icons) |
| Mode | Both. One identity, two lightings: dark = "cinema room" (reference), light = "daytime studio" |
| References (attributes only, never copy) | The Pudding / NYT (editorial scrollytelling rhythm) · Linear / Stripe (typographic rigor) · Active Theory / Lusion (3D + motion choreography) |
| Languages | PT-BR and EN, equal quality, not literal translations |

### 1.2 Concept: "Friction to Delivery"

The portfolio is a **film in three acts** and the scroll is the camera. The thread: release delays, crashes and tech debt (**friction**) become clean, layered architecture (**delivery**). A single amber light, the projector beam, marks whatever matters on screen. Precision comes first (the visitor must believe the content), enchantment is the reward for those who explore.

| Act | PT-BR label | EN label | Scenes |
|---|---|---|---|
| I | Fricção | Friction | 01 Hero (positioning + value) |
| II | Prova | Proof | 02 Metrics · 03 Experience |
| III | Entrega | Delivery | 04 Cases · 05 Final cut (contact + CV request) |

The 3D object tells the same story: scattered fragments (Act I) align (Act II) and lock into a lit, layered structure (Act III).

### 1.3 Golden rules

1. **Content before spectacle.** Hero text and CTAs render before any 3D; no effect may delay or obscure reading.
2. **The visitor holds the camera.** Native scroll only. Pinned scenes are driven by scroll progress; never hijack, snap-lock or slow the scroll.
3. **One light source.** Amber (`accent.*`) appears only where something is active, lit or important: at most one amber focal point per viewport (hairline progress lines excluded).
4. **Numbers are evidence.** Every metric is real (NDA-anonymized) or visibly marked as a placeholder, and always carries context ("how measured").
5. **Same soul, two lightings, always a fallback.** Light and dark share type, accent and layout; every effect has a lite version and a reduced-motion version.

### 1.4 Information architecture

Single page, scannable, in this order:

| # | Block | Act | Purpose | Anchor / hash |
|---|---|---|---|---|
| — | Top bar | all | Wordmark, act index, language, theme, contextual CTA | — |
| 01 | Hero | I | Positioning in <5 s: who, value, CTAs | `#hero` |
| 02 | Metrics | II | Measurable engineering impact | `#impact` |
| 03 | Experience | II | Career chapters | `#experience` |
| 04 | Cases (3–4 posters) | III | Problem → Solution/Architecture → Impact, in full-screen view | `#cases`, `#case/<slug>` |
| 05 | Final cut | III | LinkedIn + `mailto:` first, then CV Request form | `#contact` |
| — | Footer | — | Copyright, "Reduce effects" switch | — |

Navigation: act rail (desktop ≥1024), sheet (mobile). Deep links are shareable; the browser Back button closes a case.

### 1.5 Voice and microcopy

Voice: first person, direct, technical, confident, with dry humor in small doses. Cinema vocabulary lives **only** in act/scene labels (`Ato I`, `Cena 02` / `Act I`, `Scene 02`); never in buttons, errors, form labels or alerts, which are always plain.

**Forbidden words:** passionate, ninja, rockstar, guru, synergy, "leverage" (as verb), "cutting-edge"; apaixonado, ninja, rockstar, guru, sinergia, "alavancar", "de ponta".

| Context | Write (PT-BR / EN) | Never write |
|---|---|---|
| Primary CTA | "Solicitar CV" / "Request CV" | "Clique aqui" / "Submit" |
| Secondary CTA | "Ver cases" / "See cases" | "Saiba mais" / "Learn more" |
| Hero value line | "Ajudo empresas a eliminar atrasos de release, altas taxas de crash e dívida técnica com arquitetura robusta e engenharia acelerada por IA." / "I help companies eliminate release delays, high crash rates and technical debt through robust architecture and AI-accelerated engineering." | "Apaixonado por tecnologia…" / "Passionate developer…" |
| Act label | "Ato II · Prova" / "Act II · Proof" | "Capítulo épico!" |
| Metric detail | "Medido em: {método}, {período}" / "Measured via: {method}, {period}" | "Resultados incríveis" / "Amazing results" |
| Field error | "Informe um e-mail válido, como nome@empresa.com." / "Enter a valid email, like name@company.com." | "Erro 422" / "Invalid input" |
| Service failure | "Não consegui enviar agora. Escreva direto para {email}: seus dados continuam aqui." / "I couldn't send this right now. Write me directly at {email}: your details are still here." | "Algo deu errado" / "Oops!" |
| Success | "Recebi seu pedido. Respondo com o CV em breve." / "Got your request. I'll reply with the CV soon." | "Sucesso!!!" |
| Empty case | "Case em breve" / "Case coming soon" | "Nada por aqui" |

### 1.6 Brand facts

- **Display name:** Eduardo Sant'Ana Sales. **Handle:** `edusantsales`.
- **Mark:** typographic wordmark `edusantsales` in Instrument Serif, lowercase, `type.display` family at 24 px in the top bar (letter-spacing −0.01em). No monogram, no illustrated logo.
- **Photo:** none in the hero (the 3D is the image). An optional small portrait may appear in the Final cut scene.
- **Positioning:** Mobile Software Engineer (Flutter & iOS) + AI-Driven Engineer.
- **Hosting/URL:** default GitHub Pages URL in MVP; custom domain in Phase 2.
- **Open items (do not invent):** real metric values and measurement methods · content of the 3–4 cases (NDA-safe) · contact email address (`{email}` placeholder) · favicon and Open Graph image (propose derivation from the wordmark, pending approval) · optional portrait.

---

## 2. Color System

### 2.1 Palette

One accent, a cool ink scale for the dark room, a warm paper scale for the daylight studio.

| Group | Token | Dark | Light | Role |
|---|---|---|---|---|
| Background | `bg.base` | `#0B0E14` | `#F6F1E7` | Page background |
| Background | `bg.surface` | `#11151D` | `#FBF8F2` | Cards, posters, form panel |
| Background | `bg.raised` | `#1A202B` | `#FFFFFF` | Hover/raised surfaces, menus, overlay header |
| Background | `bg.sunken` | `#070A0F` | `#ECE5D6` | Inset areas, disabled fills, skeleton |
| Text | `text.primary` | `#EDEFF3` | `#16130E` | Headlines, body |
| Text | `text.secondary` | `#A3ACBA` | `#4F4A40` | Supporting copy, captions |
| Text | `text.tertiary` | `#7C8697` | `#6B655A` | Labels, meta (see forbidden pairs) |
| Text | `text.disabled` | `#4B5565` | `#A79F8E` | Disabled only (exempt from AA) |
| Accent | `accent.fill` | `#FFB340` | `#FFB340` | Primary button fill, lit nodes |
| Accent | `accent.fill-hover` | `#FFC76A` | `#FFA726` | Primary hover |
| Accent | `accent.fill-pressed` | `#E69A1F` | `#E69A1F` | Primary pressed |
| Accent | `accent.on-fill` | `#16130E` | `#16130E` | Text/icons on accent fill |
| Accent | `accent.text` | `#FFB340` | `#8A4B00` | Accent used as text or link |
| Accent | `accent.edge` | `#FFB340` | `#B36A00` | Borders, bars, icons of accent meaning |
| Accent | `accent.glow` | `rgba(255,179,64,0.20)` | `rgba(179,106,0,0.16)` | Glow halos (lit elements only) |
| Border | `border.hairline` | `#232B38` | `#D9D0BE` | Editorial rules, card outlines (decorative) |
| Border | `border.control` | `#5A6578` | `#8A8374` | Inputs, secondary buttons, chips |
| Focus | `focus.ring` | `#FFB340` | `#8A4B00` | Keyboard focus ring |
| Status | `status.success` | `#6EE7B7` | `#1F6B4A` | Form success only |
| Status | `status.error` | `#FF7A7A` | `#B3261E` | Form error only |
| Data | `data.before` | `#5A6578` | `#8A8374` | "Before" bars, baseline |
| Data | `data.after` | `#FFB340` | `#B36A00` | "After" bars, sparklines |
| Scene (3D) | `scene.shard` | `#3A4558` | `#B9AF9A` | Unlit fragments |
| Scene (3D) | `scene.shard-lit` | `#FFB340` | `#B36A00` | Lit/assembled nodes |
| Scene (3D) | `scene.scrim` | `rgba(11,14,20,0.72)` | `rgba(246,241,231,0.78)` | Gradient behind text over canvas |
| Shadow | `shadow.tint` | `0,0,0` | `60,40,10` | RGB base of all shadows (alpha in 4.5) |

No `warning` or `info` status exists: the product has no flow that needs them. Add one only if a real flow appears.

### 2.2 Approved pairs and contrast (WCAG)

Ratios were computed from the hex values above (WCAG 2.x relative luminance).

| Foreground → Background | Dark | Light | Verdict |
|---|---|---|---|
| `text.primary` → `bg.base` | ≈16.9:1 | ≈16.5:1 | AAA, body and headlines |
| `text.secondary` → `bg.base` | ≈8.5:1 | ≈7.8:1 | AAA, supporting copy |
| `text.tertiary` → `bg.base` | ≈5.3:1 | ≈5.1:1 | AA, labels ≥12 px |
| `text.tertiary` → `bg.surface` | ≈5.0:1 | ≥4.6:1 | AA, labels |
| `accent.text` → `bg.base` | ≈10.9:1 | ≈6.0:1 | AA (light) / AAA (dark) |
| `accent.on-fill` → `accent.fill` | ≈10.9:1 | ≈10.4:1 | AAA, button label |
| `accent.on-fill` → `accent.fill-hover` / `-pressed` | ≥7.9:1 | ≥7.9:1 | AAA |
| `status.success` → `bg.base` | ≈12.8:1 | ≈5.7:1 | AA |
| `status.error` → `bg.base` | ≈7.7:1 | ≈5.8:1 | AA (always with icon + text) |
| `border.control` → `bg.base` | ≈3.3:1 | ≈3.3:1 | ≥3:1 for UI components |
| `focus.ring` → `bg.base` | ≈10.9:1 | ≈6.0:1 | ≥3:1 |
| `data.after` → `bg.base` | ≈10.9:1 | ≈3.7:1 | ≥3:1 for graphics |

**Forbidden pairs**

| Pair | Why |
|---|---|
| `text.tertiary` on `bg.raised` (dark, ≈4.4:1) | Fails AA for normal text |
| `accent.fill` as text or icon on `bg.base` (light, ≈1.6:1) | Use `accent.text` / `accent.edge` instead |
| `accent.fill` as the only boundary of a component on light | Pair with `accent.edge` or `border.control` |
| `text.disabled` for any readable content | Only for disabled controls |
| `status.*` or `accent.*` as the **only** carrier of meaning | Always add icon, text or shape (color blindness) |
| Any text directly over the canvas without `scene.scrim` | Worst-case shard luminance is unknown |
| `scene.shard*` for text or UI | Decorative only |

### 2.3 Usage rules

1. **Amber budget:** one focal amber per viewport (primary CTA, active act node, lit shard cluster or key metric). Never amber paragraphs, never amber backgrounds for sections.
2. **No gradients as decoration.** Allowed gradients: the `scene.scrim` behind text, and the lit-shard light falloff inside the 3D scene.
3. **Theme switching:** an inline `<head>` script reads `localStorage` (`theme: auto|light|dark`) and sets `data-theme` before first paint to avoid a flash. Auto follows `prefers-color-scheme`.
4. **Elevation in dark = lighter surface** (`bg.base` < `bg.surface` < `bg.raised`); in light = shadow plus a lighter or whiter surface.
5. **Status colors** exist only inside the CV form.
6. **Color scheme:** set `color-scheme` per theme so native controls and scrollbars follow.

---

## 3. Typography

| Family | Usage | Why |
|---|---|---|
| **Instrument Serif** (400, 400 italic) | Display: hero, scene titles, case titles, wordmark, accent emphasis in italic | Editorial voice and contrast with the technical sans |
| **Geist** (variable, 400/500/600) | Body, UI, buttons, forms | Neutral, precise, highly legible at small sizes |
| **Geist Mono** (400/500) | Metrics, act/scene labels, chips, code-like data | Tabular figures keep counters from jittering; signals technical rigor |

Delivery: self-hosted `woff2`, Latin subset (covers PT-BR accents and EN), `font-display: swap`, `preload` only the hero serif (and Geist if budget allows). Maximum three families. Fallback stacks: serif → `Georgia, serif`; sans → `system-ui, sans-serif`; mono → `ui-monospace, monospace`.

### 3.1 Scale tokens

Line-heights sit on a 4 px sub-grid (multiples of 4); fluid display sizes use ratios and are rounded to the nearest 4 px.

| Token | Family / weight | Size (desktop → mobile) | Line-height | Tracking | Use |
|---|---|---|---|---|---|
| `type.display.xl` | Serif 400 | `clamp(3.5rem, 2rem + 8vw, 8.5rem)` | 0.95 | −0.02em | Hero headline |
| `type.display.lg` | Serif 400 | `clamp(2.75rem, 1.5rem + 5vw, 5.5rem)` | 1.0 | −0.02em | Scene titles, final-cut links |
| `type.display.md` | Serif 400 | `clamp(2rem, 1.25rem + 3vw, 3.5rem)` | 1.08 | −0.01em | Case titles, statements |
| `type.metric.xl` | Mono 500 | `clamp(3rem, 1.5rem + 6vw, 6rem)` | 1.0 | −0.02em | Metric numbers (tabular) |
| `type.h3` | Sans 600 | 24 px | 32 | −0.01em | Subheads, chapter titles |
| `type.body.lg` | Sans 400 | 20 px (18 mobile) | 32 (28) | 0 | Lead paragraphs, value line |
| `type.body` | Sans 400 | 16 px | 24 | 0 | Default text |
| `type.body.sm` | Sans 400 | 14 px | 20 | 0 | Captions, helper text |
| `type.label` | Mono 500, uppercase | 12 px | 16 | 0.08em | Act/scene labels, chips, meta |
| `type.button` | Sans 600 | 16 px | 24 | 0 | Buttons |

### 3.2 Rules

- Minimum text size is 12 px, and only for `type.label`. Body never goes below 16 px (14 px for captions).
- Reading measure: 60–68 characters (`max-width: 68ch`). Display lines may be wider.
- Serif **italic** is the emphasis device (one phrase per headline); never bold the serif.
- Numbers in metrics, timelines and labels use Mono with `font-variant-numeric: tabular-nums`.
- Units next to a metric number use serif italic at 40% of the number size (for example `%`, `ms`, `×`).
- Never uppercase serif. Uppercase is reserved for `type.label`.
- PT-BR strings run ~15–20% longer than EN: containers must tolerate both without truncation.
- Locale: `lang` is updated on `<html>` when the language changes; numbers follow locale (`1.200` / `1,200`).
- Offline/no-JS: text is final and complete in the HTML; fonts fall back without layout shift (`size-adjust` on fallbacks).

---

## 4. Space, Grid, Shapes and Depth

### 4.1 Spacing (8pt)

| Token | px | Use |
|---|---|---|
| `space.0.5` | 4 | Micro-gaps (icon↔label) |
| `space.1` | 8 | Tight stacks |
| `space.1.5` | 12 | Chip/input vertical padding (micro only) |
| `space.2` | 16 | Default gap, mobile gutter |
| `space.3` | 24 | Card padding, grid gutter |
| `space.4` | 32 | Block spacing |
| `space.5` | 40 | — |
| `space.6` | 48 | Large block spacing, desktop side margin |
| `space.8` | 64 | Section inner spacing |
| `space.10` | 80 | Scene padding (mobile) |
| `space.12` | 96 | Scene padding (tablet) |
| `space.16` | 128 | Scene padding (desktop) |
| `space.20` | 160 | Hero/final-cut padding (wide) |

Half-steps (4, 12) are allowed only for micro-padding inside controls; layout uses multiples of 8.

### 4.2 Layout

- **Grid:** 12 columns, gutter `space.3` (24), content max-width 1280 px, reading column 680 px.
- **Side margins:** mobile 24 · tablet 32 · desktop 48 · wide 64.
- **Breakpoints:** `sm` 640 · `md` 768 · `lg` 1024 · `xl` 1280 · `2xl` 1536.
- **Scenes:** `min-height: 100svh`; vertical padding `space.10` → `space.16` by breakpoint.
- **Act rail:** fixed on the right at ≥`lg`; reserves a 64 px gutter so content never sits under it.
- **Editorial asymmetry:** cases use staggered 7+5 / 5+7 column pairs on desktop; single column on mobile. Metrics sit on hairline rules, not inside boxes.
- **Safe areas:** respect `env(safe-area-inset-*)` on mobile bars and sheets.
- **Top bar height:** 64 (desktop), 56 (mobile). Anchor scroll offset equals bar height + `space.2`.

### 4.3 Radii

| Token | px | Use |
|---|---|---|
| `radius.none` | 0 | Case overlay, rules, full-bleed scenes |
| `radius.xs` | 4 | Posters, chips' inner media, tooltips |
| `radius.md` | 8 | Buttons, inputs, sheet top corners (16 via `radius.lg`) |
| `radius.lg` | 16 | Mobile sheet, form panel |
| `radius.pill` | 999 | Segmented control, chips, switch |

Personality: mostly sharp and cinematic. Soft rounding is reserved for controls.

### 4.4 Borders

| Token | Spec | Use |
|---|---|---|
| `border.hairline` | 1 px `border.hairline` | Editorial rules, poster outlines, section dividers |
| `border.control` | 1 px `border.control` | Inputs, secondary buttons, chips |
| `border.accent` | 1 px `accent.edge` | Hover/active outlines, lit elements |
| `rule.progress` | 2 px `accent.edge` | Scroll progress lines (timeline, act rail) |
| `focus.ring` | 2 px `focus.ring` + 2 px offset (`bg.base`) | Every focusable element |

### 4.5 Depth

Depth comes from **light**, not from heavy shadow. Shadows are multilayered; alpha applies to `shadow.tint`.

| Token | Dark recipe | Light recipe | Use |
|---|---|---|---|
| `depth.0` | none | none | Page |
| `depth.1` | inset 0 1px 0 `white/0.04`; 0 1px 2px `shadow.tint/0.40` | 0 1px 2px `shadow.tint/0.08` | Cards, form panel |
| `depth.2` | inset 0 1px 0 `white/0.05`; 0 4px 8px `shadow.tint/0.35`; 0 12px 24px `shadow.tint/0.30` | 0 1px 2px `shadow.tint/0.06`; 0 8px 24px `shadow.tint/0.10` | Poster hover, menus |
| `depth.3` | 0 8px 16px `shadow.tint/0.40`; 0 32px 64px `shadow.tint/0.50` | 0 2px 4px `shadow.tint/0.06`; 0 16px 48px `shadow.tint/0.16` | Case overlay, sheet |
| `glow.accent` | 0 0 0 1px `accent.glow`; 0 0 32px `accent.glow` | same recipe with light `accent.glow` | Lit/active elements only (primary hover, active act node) |

- **Glass (backdrop blur 12 px)** is allowed in exactly two places: the top bar and the mobile sheet, to keep legibility over the canvas. Nowhere else.
- **Film grain:** optional static noise tile (≤2 KB, 4% opacity) over the dark hero only; never animated; off in lite mode.
- **Performance:** animate only `transform` and `opacity`. Shadows and glows change by crossfading layers, never by animating `box-shadow`. DPR cap for WebGL is 1.75. Instanced shards: ≤600 on desktop, 0 in lite mode (target, tune by profiling).

### 4.6 Iconography

- Outline icons from a single inline SVG sprite; 1.5 px stroke, 20 px (24 px for primary actions), `currentColor`, rounded joins.
- Required glyphs: arrow-up-right, arrow-right, close, menu, sun, moon, half-circle (auto), check (drawable), alert, chevron, external-link, download.
- No emoji, no icon fonts, no filled multicolor icons. Icon-only controls always have an accessible name.

---

## 5. Components

**Shared state grammar** (every interactive component declares all of these, or marks `n/a`):

| State | Rule |
|---|---|
| Default | Resting appearance |
| Hover | Only under `@media (hover: hover)`; never the only way to reach information |
| Pressed | Instant feedback (`dur.instant`), slight compress |
| Focus | `focus.ring` visible on keyboard focus (`:focus-visible`) |
| Disabled | `text.disabled` + `bg.sunken`, `aria-disabled`, no hover, no focus trap |
| Loading | Keep dimensions, spinner or skeleton, `aria-busy="true"` |
| Empty | Explain what is missing and what to do |

Touch target minimum: 44 × 44 px. Hit areas extend beyond the visual if needed.

### 5.1 Top bar

- **Anatomy:** wordmark · act index (3 mono labels: `I Fricção`, `II Prova`, `III Entrega`; desktop) · language switch · theme toggle · contextual CTA "Solicitar CV" (small primary) · menu button (mobile).
- **Behavior:** transparent over the hero; after 8 px scroll gains `bg.base` at 72% + blur + a bottom `border.hairline`; compacts from 64 to 56 px after hero leaves. The CTA appears only once the hero CTAs leave the viewport. The bar never hides on scroll.

| State | Spec |
|---|---|
| Default | Transparent, no border |
| Scrolled | Blur + hairline, `depth.0` |
| Link hover | Label to `text.primary`, 1 px `accent.edge` underline draws left→right (`dur.fast`) |
| Link active (current act) | `accent.text` label, underline held |
| Pressed | Label opacity 0.8 |
| Focus | `focus.ring` |
| Loading / Empty | `n/a` |

- **Accessibility:** `<header>` with `<nav aria-label>`; skip link "Pular para o conteúdo / Skip to content" is the first focusable element.

### 5.2 Act rail (desktop) and Act sheet (mobile)

- **Anatomy (rail):** three vertical nodes (Act I/II/III) joined by a hairline; scene ticks between nodes; the active node shows its mono label ("ATO II · PROVA / 02 / 03").
- **Behavior:** progress fills a `rule.progress` line as the scroll advances; clicking a node smooth-scrolls to the act (instant in reduced motion). Hidden while the case overlay is open. On mobile, a menu button opens a bottom/top sheet (`radius.lg`, `depth.3`, blur) listing acts and scenes; selecting closes it and scrolls.

| State | Spec |
|---|---|
| Default | Node: 8 px ring, `border.control` |
| Active | Node filled `accent.fill`, `glow.accent`, label visible |
| Hover | Node scales 1.25, label fades in (`dur.fast`) |
| Pressed | Scale 0.95 |
| Focus | `focus.ring` around node plus label |
| Disabled / Loading / Empty | `n/a` |

- **Accessibility:** `<nav aria-label="Progresso da história / Story progress">`, `aria-current="true"` on the active step; sheet is a dialog with focus trap, `Esc` closes, focus returns to the menu button.

### 5.3 Theme toggle and Language switch

- **Theme toggle:** 40 px icon button (44 on touch) cycling **Auto → Light → Dark → Auto**. Icon shows the current state (half-circle / sun / moon). The accessible name states state and action: "Tema: Automático. Alterar para Claro" / "Theme: Auto. Switch to Light".
- **Language switch:** segmented `PT | EN`, `radiogroup`; first visit follows the browser language; the choice persists.

| State | Theme toggle | Language switch |
|---|---|---|
| Default | `text.secondary` icon | Pill with `border.control`; active segment filled `bg.raised` + `text.primary` |
| Hover | Icon `text.primary`, `bg.raised` circle | Inactive segment label to `text.primary` |
| Pressed | Scale 0.92 | Scale 0.97 |
| Focus | `focus.ring` | `focus.ring` on the group segment |
| Loading | While the reveal runs: pointer events locked ≤ `dur.scene` | `n/a` |
| Disabled / Empty | `n/a` | `n/a` |

- **Behavior:** the theme change uses a circular clip-path reveal from the button (View Transitions API; fallback: 200 ms cross-fade; instant in reduced motion). Changing the language swaps text in place, keeping scroll position and `lang`.
- **Accessibility:** operable by keyboard (arrow keys inside the segmented control); `aria-live="polite"` announces the new theme/language state.

### 5.4 Buttons and links

| Variant | Spec |
|---|---|
| Primary | `accent.fill` background, `accent.on-fill` label, `radius.md`, `type.button`, heights: 40 sm / 48 md (default) / 56 lg; optional trailing arrow icon |
| Secondary | Transparent, `border.control`, `text.primary` |
| Tertiary (text link) | `text.primary` with 1 px underline offset 4 px; arrow-up-right for external |

| State | Primary | Secondary | Tertiary |
|---|---|---|---|
| Default | As above | As above | As above |
| Hover | `accent.fill-hover`, translateY(−1px), `glow.accent`, arrow shifts 4 px | `border.accent`, `bg.surface` | Underline becomes `accent.edge` and redraws left→right |
| Pressed | `accent.fill-pressed`, translateY(0), scale 0.98 (`dur.instant`) | Scale 0.98 | Opacity 0.8 |
| Focus | `focus.ring` | `focus.ring` | `focus.ring` |
| Disabled | `bg.sunken` + `text.disabled`, `aria-disabled` | Same | Same |
| Loading | Label stays, arrow replaced by 16 px spinner, width locked, `aria-busy` | Same | `n/a` |
| Empty | `n/a` | `n/a` | `n/a` |

- **Accessibility:** external links announce "(abre em nova aba / opens in new tab)"; buttons are real `<button>`/`<a>`; all CTAs carry `data-track` attributes for PostHog.

### 5.5 Hero scene (Scene 01)

- **Anatomy:** mono act label (`ATO I · FRICÇÃO`) → `type.display.xl` headline ("Mobile Software Engineer" + italic second line "Flutter & iOS + AI-Driven Engineer") → `type.body.lg` value line (max 56ch) → CTA row (primary "Solicitar CV", secondary "Ver cases") → discreet tertiary links (LinkedIn, e-mail) → scroll cue (hairline with a moving amber dot).
- **Layout:** copy left/top, canvas behind and right with `scene.scrim` under copy. Headline and CTAs are in the initial HTML and paint before JS.

| State | Spec |
|---|---|
| Default (pre-3D) | Copy + static SVG poster (same composition as the 3D) |
| Enhanced | Canvas fades in over the poster (`dur.slow`) after first paint and when idle |
| Lite / reduced | Poster remains; no pin, no parallax; scroll cue static |
| Loading | Poster is the loading state; never a spinner or blank |
| Empty | `n/a` |

- **Accessibility:** one `<h1>`; poster and canvas `aria-hidden="true"`; text contrast guaranteed by `scene.scrim`.

### 5.6 3D canvas (Three.js)

- **Subject:** instanced low-poly fragments. Act I: scattered and jittery; Act II: aligning to a grid with decreasing noise; Act III: locked into a layered lattice where nodes light up (`scene.shard-lit`) in sequence. Progress `p` (0→1) is derived from scroll across the three acts.
- **Interaction:** pointer parallax with max 4° rotation, damped (lerp 0.08). No drag, no zoom, no hijacking.
- **Loading:** Three.js loads asynchronously as a tree-shaken chunk after first paint.

| State | Spec |
|---|---|
| Loading | Poster visible |
| Running | Render loop active only while the canvas is in view and the tab is visible |
| Paused | Offscreen or hidden tab: loop stops, last frame retained |
| Lite | Mobile (`pointer: coarse`), low memory/CPU or reduced motion or "Reduce effects" on: poster only, WebGL never loaded |
| Error / no WebGL | Silent fallback to poster |

- **Accessibility:** decorative; no information exists only in 3D.

### 5.7 Metric (Scene 02)

- **Anatomy:** mono label → `type.metric.xl` value + serif-italic unit → one-line context (`type.body`) → mini chart (sparkline or before→after bars) → "How measured" disclosure.
- **Layout:** sits on a hairline rule, in 2–4 columns; no card boxes.
- **Behavior:** the value counts up once when entering view (`dur.epic`, `ease.out`); the sparkline draws (`dur.slow`). Before→after bars use `data.before` and `data.after`, each with a text value (never color alone). Placeholders are shown as `—` until real data exists.

| State | Spec |
|---|---|
| Default | Final value is already in the DOM; counter is progressive enhancement |
| In view | Count-up + chart draw, once per session |
| Hover / focus / tap | "How measured" detail opens inline (disclosure, `aria-expanded`), `border.accent` under the number |
| Pressed | `n/a` (the disclosure toggle uses the button grammar) |
| Loading | Skeleton on `bg.sunken` with a slow 1.6 s opacity pulse |
| Empty (placeholder) | `—`, label "Em breve / Soon", dashed `border.hairline`, no animation |
| Disabled | `n/a` |

- **Accessibility:** screen readers receive the final value (visually hidden text); the animated digits are `aria-hidden`; units are spelled out; charts have a text summary ("de 4,2% para 0,3%").

**Placeholder examples** (replace with real data, never publish as-is): `[Metric A] 00%` crash rate · `[Metric B] 00 days → 00` release cycle · `[Metric C] 00×` build time.

### 5.8 Experience timeline (Scene 03)

- **Anatomy:** left column (sticky, top offset `space.12`): company, period, location; right column: role, 2–4 achievements, stack chips, "Expand" toggle; a 2 px progress line (`rule.progress`) down the left edge.
- **Behavior:** the line fills as the scroll passes through each chapter; the active chapter's company text moves to `text.primary` while others sit at `text.secondary`. Expand opens extra detail (grid-rows 0fr→1fr, `dur.base`). Mobile: single column, company line sticky as a compact strip.

| State | Spec |
|---|---|
| Default | Collapsed |
| Active (in view) | Company and role at full emphasis, line segment amber |
| Hover | Chapter background `bg.surface`, toggle arrow nudges |
| Pressed | Toggle scales 0.97 |
| Focus | `focus.ring` on toggle |
| Expanded | Chevron rotates 180°, `aria-expanded="true"` |
| Loading / Disabled | `n/a` |
| Empty | "Experiência em atualização" card, non-interactive |

- **Accessibility:** a chronological `<ol>`; the toggle is a `<button aria-controls>`; sticky content remains readable when zoomed 200%.

### 5.9 Case poster (Scene 04, list)

- **Anatomy:** mono index ("CASE 01"), domain tag (Flutter / iOS / Architecture / AI-Driven), `type.display.md` title, one-line problem, headline metric (mono), generative vector artwork (architecture-like composition built with SVG/geometry; **no client screenshots**, NDA-safe), "Abrir case →" affordance.
- **Layout:** 4:5 ratio, `bg.surface`, `border.hairline`, `radius.xs`, staggered editorial grid.

| State | Spec |
|---|---|
| Default | `depth.1` |
| Hover (pointer) | translateY(−4px), `depth.2`, `border.accent`; artwork lines straighten (a mini-echo of the hero concept); "Abrir case →" slides in |
| Pressed | Scale 0.99 |
| Focus | `focus.ring`; affordance label visible |
| Loading | Artwork skeleton on `bg.sunken` with a slow opacity pulse |
| Disabled | `n/a` |
| Empty | "Case em breve" poster: dashed border, no hover, `aria-disabled` |

- **Mobile:** the affordance label is always visible (no hover).
- **Accessibility:** the whole poster is one `<a href="#case/<slug>">` with a descriptive name; artwork `aria-hidden`.

### 5.10 Case overlay (Scene 04, detail)

- **Anatomy:** header (case index, title, scene progress 1/2/3, close button with "Esc" hint) → **Scene 1 Problem** (statement in `type.display.md` plus 2–3 facts) → **Scene 2 Solution/Architecture** (animated SVG diagram; nodes draw in sequence; each node is focusable with a short description tooltip) → **Scene 3 Impact** (reuse of Metric component, stack chips, "Próximo case →" and "Voltar aos cases").
- **Behavior:** opens from the poster with a shared-element transition (FLIP, `dur.scene`, `ease.inout`); the page behind is locked and inert; the overlay scrolls internally (`overscroll-behavior: contain`); hash `#case/<slug>` allows a deep link and the browser Back button closes it; `Esc` closes; focus is trapped and returns to the originating poster.

| State | Spec |
|---|---|
| Opening | Poster expands to full screen, content fades in staggered (`dur.base`, 60 ms offset) |
| Open | `bg.base`, `radius.none`, `depth.3` not needed (full-bleed) |
| Closing | Reverse FLIP |
| Reduced / lite | Cross-fade 120 ms, no FLIP |
| Not found | Hash with an unknown slug: shows "Case não encontrado" plus a link to the list |
| Loading | Scene skeletons if content is lazy-loaded |
| Hover / Pressed / Focus | Close button follows 5.4 secondary; diagram nodes: hover `accent.edge` + tooltip; focus `focus.ring` |
| Empty | `n/a` (cases without content are posters in the empty state) |

- **Accessibility:** `role="dialog" aria-modal="true" aria-labelledby`; background `inert`; diagram has a text alternative (list of steps); all scenes readable without animation.

### 5.11 Final cut (Scene 05) and CV Request form

- **Anatomy:** mono label ("ATO III · CENA FINAL") → two large links in `type.display.lg` ("LinkedIn ↗", "{email} ↗") with an underline that draws left→right → optional small portrait → CV Request panel (`bg.surface`, `radius.lg`, `depth.1`).
- **Form fields:** Name (required), Email (required), Company / Role / Project (optional), Message (optional); submit button "Solicitar CV". Hidden honeypot field.
- **Field anatomy:** visible label above (`type.body.sm`, weight 500) → input (48 px tall, `radius.md`, `bg.surface`, `border.control`) → helper or error text below. Required fields use "(obrigatório)/(required)" in the label, not just an asterisk.

| State | Field | Form |
|---|---|---|
| Default | As above | Panel at rest |
| Hover | Border to `text.secondary` | — |
| Focus | Border `accent.edge` + `focus.ring` | — |
| Filled | Text `text.primary` | — |
| Error | Border `status.error` + alert icon + message below (`aria-invalid`, `aria-describedby`); validated inline on blur | Summary of errors is not needed for 2 required fields; focus moves to the first invalid field on submit |
| Disabled | `bg.sunken`, `text.disabled` | — |
| Loading | Read-only fields | Submit in loading state (5.4); pointer events locked |
| Success | — | Form replaced by a confirmation: check icon draws (`dur.slow`), headline "Recebi seu pedido.", focus moves to the heading |
| Service failure | Data preserved | `role="alert"` block: plain message + direct `mailto:` link with the content pre-filled; retry button stays |
| Empty | `n/a` | `n/a` |

- **Accessibility:** native `<form>`, labels bound to inputs, correct `autocomplete` and `type` attributes, honeypot with `aria-hidden`, `tabindex="-1"` and `autocomplete="off"`; status messages are never color-only.

### 5.12 Footer and "Reduce effects" switch

- **Anatomy:** copyright · short stack line · switch "Reduzir efeitos / Reduce effects" · link back to top.
- **Behavior:** the switch persists its value and enables lite mode immediately (poster, no parallax, no pinned WebGL, no counters). Its initial state mirrors `prefers-reduced-motion` and lite detection.

| State | Spec |
|---|---|
| Off / On | Pill track (`border.control` → `accent.fill`), thumb 16 px; label stays the same |
| Hover | Track border `text.secondary` |
| Pressed | Thumb widens 2 px |
| Focus | `focus.ring` |
| Disabled / Loading / Empty | `n/a` |

- **Accessibility:** `role="switch"`, `aria-checked`.

### 5.13 Composition example: one case's journey

Visitor reaches Act III → posters enter with a 60 ms stagger → focuses a poster (hover or keyboard) → `Enter` → FLIP opens overlay, hash becomes `#case/<slug>`, focus lands on the title → Scene 1 states the problem → Scene 2 draws the architecture node by node → Scene 3 counts the metrics once → `Esc` closes → focus returns to the poster, hash returns to `#cases`.

---

## 6. Microinteractions and Motion

### 6.1 Duration and curve tokens

| Token | Value | Use |
|---|---|---|
| `dur.instant` | 80 ms | Pressed feedback |
| `dur.fast` | 160 ms | Hover, underline, tooltips |
| `dur.base` | 240 ms | Disclosure, fades, chip/poster states |
| `dur.slow` | 400 ms | Chart draw, canvas fade-in, check draw |
| `dur.scene` | 700 ms | Overlay open/close, theme reveal (600–700) |
| `dur.epic` | 1200 ms | Metric count-up, hero intro |
| `ease.out` | `cubic-bezier(0.16, 1, 0.3, 1)` | Entrances, counters ("projector" expo-out) |
| `ease.inout` | `cubic-bezier(0.65, 0, 0.35, 1)` | Transforms, FLIP, theme reveal |
| `ease.in` | `cubic-bezier(0.7, 0, 0.84, 0)` | Exits |
| `ease.linear` | `linear` | Scroll-scrubbed animations only |

Scroll-linked effects use CSS scroll-driven animations (`animation-timeline`) where supported and `IntersectionObserver` + `requestAnimationFrame` otherwise. Animate only `transform` and `opacity` (plus `clip-path` for the theme reveal).

### 6.2 Choreographies

1. **Hero intro:** copy is visible immediately; after first paint, headline lines rise 16 px and fade in with 80 ms stagger (`dur.epic`, `ease.out`); the canvas fades in (`dur.slow`) after idle.
2. **Shard assembly (scroll-scrubbed, `ease.linear` on progress):** `p 0→0.35` scattered with jitter; `0.35→0.7` align to a grid and noise drops; `0.7→1` lock into layers and nodes light up one by one. Pointer parallax is additive and damped.
3. **Act transition:** the act label cross-fades; the act rail node fills (`dur.base`); the amber progress line continues. No full-screen wipes.
4. **Metric count-up:** once per session on entering view; value 0 → target (`dur.epic`, `ease.out`); the unit fades in at 60% of the count; the sparkline draws after (`dur.slow`).
5. **Timeline progress:** the 2 px line scrubs with scroll; the active chapter brightens (`dur.base`).
6. **Case open/close:** FLIP from poster rect to viewport (`dur.scene`, `ease.inout`); content staggers in; closing reverses and returns the focus ring to the poster.
7. **Architecture diagram:** nodes draw their strokes in order (`dur.slow` each, 120 ms offset), edges follow; lit nodes get `glow.accent`.
8. **Theme reveal:** circular clip-path from the toggle (`dur.scene`, `ease.inout`); fallback 200 ms cross-fade.
9. **Form success:** check stroke draws (`dur.slow`, `ease.out`); the panel height transitions smoothly (`dur.base`).
10. **CTA hover:** the glow layer cross-fades in (`dur.fast`); the arrow moves 4 px.

### 6.3 Sound and haptics

**None.** No audio and no vibration anywhere. A recruiter may open the site in an office; silence is part of the trust. This is an explicit product decision.

### 6.4 Reduced motion and lite mode

Active when `prefers-reduced-motion: reduce`, when the "Reduce effects" switch is on, or when lite mode is detected (`pointer: coarse`, low memory/CPU).

| Element | Reduced / lite version |
|---|---|
| Hero 3D | Static SVG poster; WebGL not loaded |
| Pinned scenes and scroll scrubbing | Off: scenes are normal flow; content visible from the start |
| Parallax | Off |
| Metric count-up | Off: the final value is shown immediately; charts are drawn |
| Reveals/entrances | Opacity only, ≤120 ms (no translate) |
| Theme reveal | Instant |
| Case overlay | 120 ms cross-fade, no FLIP |
| Scroll behavior | `scroll-behavior: auto` (instant anchors) |
| Film grain, glow animations | Off |

Lite mode keeps light CSS-only entrance fades. Three.js pauses when the canvas is offscreen or the tab is hidden, and the "Reduce effects" switch applies without reloading.

### 6.5 Trends: in and out

| In (with purpose) | Why |
|---|---|
| Scroll-driven storytelling | It is the concept: scroll = camera |
| Low-poly instanced WebGL | Tells the friction → architecture story cheaply |
| View Transitions (theme, case open) | Continuity without custom engines |
| Editorial serif + mono contrast | Gives personality and technical credibility |
| Backdrop blur on top bar and sheet only | Legibility over the canvas |
| Dark-first with a true light twin | Cinema atmosphere without excluding daylight users |

| Out | Why |
|---|---|
| Scroll-jacking, scroll snapping that fights the user | Violates golden rule 2 |
| Glassmorphism, aurora blobs, neon gradients | Generic "AI" look |
| Parallax layers on everything | Distraction and motion sickness |
| Custom cursors, cursor trails | Hurts usability and touch parity |
| Looping decorative animations | Competes with content; costs battery |
| Preloaders/splash screens | Contradict FCP < 1 s |

---

## 7. Anti-patterns

**Brand and layout**
- Never use the dev-template pattern: "Olá, eu sou…" hero, avatar, skill-bar lists, generic card grids.
- Never use a gray, boxed, widget-style dashboard layout; metrics sit on editorial rules.
- Never put client screenshots or logos under NDA in cases.
- Never treat acts as a decoration: act/scene labels must match the real structure of 1.2.

**Color**
- Never use purple, neon cyan, rainbow or purple-blue gradients.
- Never use amber for body text, section backgrounds or more than one focal point per viewport.
- Never rely on color alone for meaning (status, before/after, active node).
- Never use a forbidden pair from 2.2.

**Typography**
- Never add a fourth family; never bold the display serif; never uppercase the serif.
- Never size body below 16 px or labels below 12 px.
- Never use proportional digits for metrics.

**Motion and 3D**
- Never lock, slow, snap or hijack the scroll; never block input during animation (except the 700 ms theme reveal).
- Never let the 3D delay first paint, cover text without `scene.scrim`, or carry information that is not elsewhere.
- Never loop decorative motion; never animate layout properties or `box-shadow`.
- Never play sound or trigger vibration.

**Depth**
- Never use glass outside the top bar and the sheet; never stack heavy single drop shadows; never glow non-active elements.

**Copy**
- Never use the forbidden words (1.5), exclamation-driven enthusiasm, or cinema vocabulary on buttons or errors.
- Never publish a placeholder metric as if it were real; never invent numbers.

**Accessibility and performance**
- Never remove the focus ring; never hide information behind hover only.
- Never ship without the reduced-motion/lite path or the "Reduce effects" switch.
- Never gate hero copy or CTAs behind JS or the 3D chunk.
- Never exceed the performance targets: FCP < 1 s; Three.js loaded asynchronously.

---

## 8. New-screen checklist

- [ ] The screen belongs to an act and scene (1.2) and has a mono label that says so.
- [ ] Decision order respected: usability → system → polish.
- [ ] Only tokens used; zero raw hex or rgba outside section 2.
- [ ] Spacing on the 8pt grid (half-steps only for micro-padding); layout on the 12-col grid.
- [ ] Type uses scale tokens; body ≥16 px; measure ≤68ch; metrics in tabular Mono.
- [ ] Every text/background pair is in the approved list (2.2); no forbidden pair appears; text over canvas has `scene.scrim`.
- [ ] At most one amber focal point per viewport.
- [ ] Both themes inspected (Auto, Light, Dark) and both languages (PT-BR/EN) fit without truncation.
- [ ] Every interactive element declares default, hover (pointer-only), pressed, focus, disabled, loading and empty (or `n/a`).
- [ ] Touch targets ≥44 px; keyboard path complete; focus order logical; `:focus-visible` ring present.
- [ ] Heading hierarchy correct (one `<h1>`); landmarks present; decorative visuals `aria-hidden`.
- [ ] Motion uses `dur.*` and `ease.*` tokens, only `transform`/`opacity`; scroll is never hijacked.
- [ ] Reduced-motion and lite versions exist and were tested ("Reduce effects" on, `prefers-reduced-motion` on).
- [ ] Hero text and CTAs render without JS or the 3D chunk; FCP target held.
- [ ] No sound, no haptics.
- [ ] Metrics are real, anonymized for NDA, or visibly marked as placeholders; each has "how measured".
- [ ] Copy follows 1.5: no forbidden words, cinema vocabulary only in labels.
- [ ] Trackable interactions carry `data-track` (case opens, CTA clicks, form submit, scroll depth sections).
- [ ] Nothing here contradicts the product brief (`PRODUCT.md`); open items (1.6) are untouched or recorded.
