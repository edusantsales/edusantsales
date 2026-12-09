# Product Brief — Eduardo Sant'Ana Sales Personal Portfolio

> **Status:** Draft  
> **Version:** 1.0  
> **Date:** 2026-12-09  
> **Audience:** Recruiters, Product Teams, Potential Clients, and Engineering Collaborators

---

## 1. Overview and Value Proposition

This project treats a personal portfolio as a **digital product**, built around one core question: *"How long does a recruiter spend on your portfolio?"*

Because visitors—recruiters, product teams, and potential clients in Brazil and internationally—have only a few seconds to evaluate a candidate or partner, the product goal is to communicate **Eduardo Sant'Ana Sales's** positioning immediately upon landing:
- **Who:** Mobile Software Engineer (Flutter & iOS) & AI-Driven Engineer.
- **Value Proposition:** Helping companies eliminate release delays, high crash rates, and technical debt through robust architecture and AI-accelerated engineering.
- **Product Discipline:** Define target audiences, test conversion paths, document architectural and product decisions, and measure real engagement and conversion results.

---

## 2. Architecture and Tech Stack (MVP)

- **Frontend:** Static **HTML + Tailwind CSS + Three.js** (no heavy SPA/SSR framework such as Next.js, Astro, or Flutter Web).
- **Repository Structure:** Site source code lives in `web/` so it does not interfere with the root `README.md` used for the GitHub profile.
- **Build & Deploy:** Automated **GitHub Actions** workflow running a lightweight static build (Tailwind CLI / lightweight bundler for purged CSS and tree-shaken Three.js) and deploying to **GitHub Pages**.
- **Domain:** Default GitHub Pages URL in MVP, with `CNAME` support ready for a custom domain in Phase 2.
- **CV Request Form Backend:** Static form service (**Web3Forms** or **Formspree** free tier) with zero backend maintenance—delivering recruiter/client request details by email so Eduardo can reply with the CV.
- **Analytics:** **PostHog (free tier)** loaded asynchronously via JS snippet to measure time on page, section scroll depth, case study opens, and CTA/form conversion funnels.

---

## 3. Visual Identity and Design Style

- **Aesthetic Direction:** **Interactive editorial experience** combining strong typography and scannable hierarchy with **motion design/graphics** and **3D elements powered by Three.js**.
- **Theme Support:** Automatic **Dark / Light mode** respecting OS preference (`prefers-color-scheme`) paired with a manual toggle.
- **Content Presentation:** Immersive, interactive presentation of engineering metrics, career experiences, and case studies while preserving instant readability.

---

## 4. Functional Requirements (MVP)

1. **Bilingual Support (PT-BR / EN):**
   - Automatic browser language detection on initial load.
   - Manual language toggle in the top navigation.
2. **Single-Page Scannable Layout:**
   - **Hero (< 5s clarity):** Clear role positioning (Mobile Software Engineer Flutter & iOS + AI-Driven Engineer), core value proposition, and primary CTAs.
   - **Impact & Experience:** Concise overview of career experience and measurable engineering impact.
   - **Portfolio (3–4 High-Impact Cases):** Real deliveries across Flutter, iOS, Architecture, and AI-Driven Engineering (anonymized where NDA applies), structured as *Problem → Solution/Architecture → Measurable Impact*, with an expandable/short detail view (modal or short dedicated view) for deeper reading.
   - **Contact & CV Request:**
     - Priority direct CTAs: **LinkedIn** and **E-mail (`mailto:`)**.
     - **CV Request Form** with fields: Name (required), Email (required), Company / Role / Project (optional), and Message (optional).
3. **Product Telemetry (PostHog):**
   - Track pageviews, section scroll depth, case study detail opens, LinkedIn / `mailto:` CTA clicks, and CV request form submissions.

---

## 5. Edge Cases and Critical Business Rules

- **Performance & Progressive Enhancement:** First Contentful Paint (FCP) < 1s; Hero copy and CTAs render immediately while Three.js loads asynchronously after initial paint.
- **Mobile, Low-Power Devices & Accessibility:** Provide a simplified/lightweight 3D fallback on mobile or constrained devices, and fully respect `prefers-reduced-motion`.
- **NDA Compliance:** Sensitive client or company details in case studies must be anonymized while preserving architectural rigor and real metrics.
- **Form Resilience:** Client-side validation, built-in spam protection (honeypot/service-level), and a graceful error state offering a direct `mailto:` fallback if the static form service fails or hits rate limits.
- **Repository Isolation:** Build scripts, source files, and generated assets stay isolated inside `web/` (and the GitHub Pages deployment artifact/branch) without modifying or cluttering the root GitHub profile `README.md`.

---

## 6. Evolution Roadmap (Phase 2)

- Automated immediate CV PDF email delivery (e.g., serverless function + Resend) if request volume justifies it.
- Custom domain setup (e.g., `edusantsales.dev`) via `CNAME` and DNS.
- A/B testing of Hero copy and CTA placement informed by PostHog funnel data, plus additional interactive case studies or technical articles.

---

## 7. MVP Acceptance Criteria

- [ ] First Contentful Paint (FCP) < 1s on desktop and mobile; Hero text and CTAs are immediately visible before 3D assets finish loading.
- [ ] Bilingual (PT-BR / EN) experience works with automatic browser language detection and manual header toggle.
- [ ] Dark and Light modes follow `prefers-color-scheme` automatically and can be switched manually.
- [ ] Three.js 3D/motion layer loads asynchronously as progressive enhancement, degrades gracefully on mobile/low-power devices, and respects `prefers-reduced-motion`.
- [ ] Portfolio displays 3–4 NDA-compliant case studies in *Problem → Solution → Impact* format with expandable/short detail views.
- [ ] Contact section provides working **LinkedIn** and **`mailto:`** CTAs plus a **CV Request Form** (Name, Email, optional Company/Role/Project, optional Message) integrated with Web3Forms or Formspree and a `mailto:` error fallback.
- [ ] PostHog (free tier) loads asynchronously and records scroll depth, case opens, CTA clicks, and form submissions.
- [ ] GitHub Actions builds the static bundle from `web/` and deploys automatically to GitHub Pages without affecting the root `README.md`.
