# Architecture: Nuxt UI Migration & Quantum-Atomic Refactor

## Executive Summary
This document establishes the strategic and technical blueprint for transitioning **xophz.com** from bespoke cyber-glassmorphism to **Nuxt UI**. The goal is twofold:
1. Strip away visual "AI slop" (canvas particle network simulations, drifting blurred neon orbs, excessive box-shadows) in favor of a crisp, high-density, production-grade developer platform aesthetic.
2. Enforce absolute compliance with the Quantum Engineering Directives (`.agents/rules/coding-standards.md`) and [Atomic Design Disciplines](/posts/tech/atomic-design-is-a-discipline).

---

## 1. Architectural Alignment & Boundaries

### 1.1 Atomic Tier Hierarchy
* **Atoms (`components/atoms/`)**: The only tier permitted to touch raw HTML or base Nuxt UI primitives (`UButton`, `UCard`, `UBadge`, `UAvatar`).
* **Molecules (`components/molecules/`)**: Crystalline directory capsules grouping atoms. Max 100 lines per file.
* **Organisms (`components/organisms/`)**: Complex functional blocks combining molecules and atoms.
* **Templates / Layouts (`layouts/`)**: Structural layouts providing named slots (`#header`, `#default`, `#footer`). Zero raw DOM elements.
* **Views (`pages/`)**: High-level declarative Table-of-Contents views (10 to 20 lines) that inject route state into templates.

### 1.2 The Crystalline Molecule Capsule Specification
Every molecule and organism follows the rigid capsule layout:
```text
m-<feature>-card/
├── m-<feature>-card.vue          (< 100 lines: declarative layout & bindings)
├── m-<feature>-card.controller.ts (pure reactive state & 2-stage booleans)
├── _m-<feature>-card.scss         (scoped or tokenized styling)
├── types.d.ts                     (domain Props & Emits)
└── index.ts                       (clean public entrypoint)
```

---

## 2. Nuxt UI Integration Strategy

### 2.1 Dependency Alignment
* Install `@nuxt/ui` and `@nuxt/icon`.
* Align Tailwind CSS configurations to eliminate preflight or CSS specificity clashes.
* Import stylesheets via central entrypoint:
  ```css
  @import "tailwindcss";
  @import "@nuxt/ui";
  ```

### 2.2 Color & Token Mapping
* Primary: `violet` (preserving identity without exaggerated glow)
* Neutral: `zinc` or `slate` (high-contrast dark mode foundation)
* Eliminate arbitrary RGB drop shadows (`rgba(139, 92, 246, 0.4)`); rely exclusively on Nuxt UI semantic border and background tokens.

---

## 3. Layout & Shell Decomposition

### 3.1 Legacy Shell vs. Nuxt UI Shell
* **Current `app.vue`**: 249 lines containing bespoke fixed hamburger toggle, manual transition wrappers, backdrop overlays, and floating dock.
* **Target Architecture**:
  * `app.vue` wrapped in `<UApp>` with global loading bar and route announcer (< 40 lines).
  * `layouts/default.vue` assembling `<UHeader>`, `<UNavigationMenu>`, `<USlideover>` for mobile navigation, `<UMain>`, and `<UFooter>` (< 60 lines).

---

## 4. De-Slopping & View Refactoring

### 4.1 Home View (`app/pages/index.vue`)
* **Current**: 201 lines with 55-node canvas particle loop, `requestAnimationFrame` hooks, and 3 drifting blurred ambient orbs.
* **Action**:
  * Remove canvas element, particle generator, and drifting orb divs.
  * Consolidate experimental themes into a clean Table-of-Contents view.
  * Assemble `<MProfileHero />`, `<MFeatureStrip />`, and `<MFeaturedProjects />`.

### 4.2 About View (`app/pages/about.vue`)
* **Current**: 335 lines with monolithic inlined cards, philosophies, and milestone sections.
* **Action**:
  * Extract philosophies into `m-about-philosophy-card` capsule.
  * Extract career milestones into `m-about-timeline-item` capsule.
  * Reduce `about.vue` to declarative Table-of-Contents (< 50 lines).

### 4.3 Resume View (`app/pages/resume.vue`)
* **Current**: 253 lines with inlined print CSS hacks and hardcoded gradient download banners.
* **Action**:
  * Migrate `ResumeSection`, `ResumeItem`, and `ResumeAppsGrid` to wrap Nuxt UI card/badge components.
  * Enforce Vue 3.4+ same-name `:prop` syntax.
  * Move print styling to a dedicated stylesheet module.

---

## 5. Coding Directives Compliance Checklist

* **File Line Limits**: Hard ceiling 500 lines per file; max 100 lines per molecule capsule file.
* **Table of Contents**: Page views must read as 10 to 20 lines of declarative slot population.
* **Two-Stage Atomic Booleans**: Break comparisons into named single-concept booleans before composition.
* **Single-Action Command Handlers**: Event handlers orchestrate atomic verbs without deep nesting.
* **Quantum Composable Contract**: Safe destructuring, 3 to 5 properties max, auto-teardown with `onScopeDispose`.
* **Zero Inline Styles**: Adhere strictly to the 4-tier hierarchy.
* **Typography**: Never use em dashes anywhere in code, markdown, or copy.
