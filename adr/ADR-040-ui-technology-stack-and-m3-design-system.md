# ADR-040: UI Technology Stack and M3 Design System

**Status:** Accepted  
**Date:** 2026-02-08  
**Deciders:** Project team  
**Related:** [UX Revamp Plan](../UX-REVAMP-PLAN.md), [M3 Gap Analysis](../M3-GAP-ANALYSIS.md), [Phase B IA](../PHASE-B-IA.md)

---

## Context

The `dq-made-easy-ui` application (React 18 + TypeScript + Vite) required a complete UI/UX revamp. The legacy design system was removed in Phase 1. We established:

1. A modern, accessible design system that serves data quality analysts and governance admins
2. A clear path to WCAG 2.2 Level AA compliance
3. Minimal disruption to existing feature logic (128 components, 1,038 prop usages, 8 contexts)
4. A foundation that can evolve to Material 3 Expressive without structural changes

## Decision

We adopt the following technology stack and design system:

| # | Decision | Choice |
|---|----------|--------|
| 0.1 | UI Framework | **React 18 + TypeScript** (keep current) |
| 0.2 | Build Tool | **Vite** (keep current) |
| 0.3 | Styling Approach | **Custom CSS + design tokens** (`--m3-*` system) |
| 0.4 | Design System | **Material Design 3** (spec) + **Radix UI** (a11y primitives) + custom `App*` components |
| 0.5 | Icon Library | **Material Symbols** (variable font, Outlined style) + custom domain SVGs |
| 0.6 | Charting | **Chart.js 4** (keep current) |
| 0.7 | State Management | **React Context + custom hooks** (keep current) |
| 0.8 | Testing | **Vitest + Testing Library + Playwright** + custom typography validator |
| 0.9 | CSS Methodology | **CSS files with BEM-ish class names** (keep current) |
| 0.10 | Typography | **Kanit** (UI, weights 300–700) + **Tilt Neon** (display, weight 400, min 18px) |

### Design System Architecture

```
Material Design 3 (visual spec + token architecture)
    ↓ implemented as
CSS custom properties (--m3-*) + AppPrimitives.css
    ↓ wrapped by
App* React components (19 primitives, 1,038 usages)
    ↓ a11y behaviors from
Radix UI (headless primitives: dialog, tabs, toast, tooltip, etc.)
    ↓ consumed by
Feature components (128 files, unchanged logic)
```

### Explicitly Rejected

| Option | Reason for Rejection |
|--------|---------------------|
| Material Web (`@material/web`) | Web Components / Shadow DOM conflicts with React + CSS architecture. Cannot easily override styles. M3 Expressive not yet stable in web components. |
| Flutter for Web | Complete rewrite in Dart. Not production-ready for complex data-heavy web apps. No benefit for web-only tool. |
| Tailwind CSS | Adds utility class complexity. Conflicts with custom design token approach. 76 existing CSS files would need rewriting. |
| CSS-in-JS (styled-components, etc.) | Runtime cost. Build complexity. Conflicts with static CSS + token approach. |
| shadcn/ui | Tied to Tailwind. Opinionated styles we'd override anyway. |
| Mantine / Chakra / AntD / MUI | Heavy bundle. Opinionated look. Fighting the library for M3-specific design. Overkill for 20 primitives. |
| Vue / Svelte / Solid | Complete framework rewrite. 128 components + 40+ contexts + extensive tests. |

### Typography Constraints

- Fonts applied **only** via CSS custom properties (`--m3-font-family-display`, `--m3-font-family-text`)
- **Never** inline `font-family` in HTML attributes, JSX props, or style objects
- Tilt Neon: minimum 18px (1.125rem), weight 400 only
- Kanit: all functional text, weights 300–700
- All fonts self-hosted WOFF2 (no CDN at runtime)
- Enforced by `scripts/validate-typography.mjs` (build gate) + Vitest tests

### M3 Expressive Upgrade Path

When Material 3 Expressive stabilizes:
- Change shape token values (larger radii)
- Update motion easing curves (spring-based)
- Optionally adjust icon weights via `font-variation-settings`
- **Zero structural changes** — token values only

## Consequences

### Positive
- Proven, accessible design system (M3) with clear visual language
- Full visual control via CSS (no component library lock-in)
- A11y correctness from Radix primitives (focus trap, ARIA, keyboard)
- Clear upgrade path to M3 Expressive (token swap)
- Material Symbols provides 2,500+ icons with variable weight/fill
- Typography validator prevents regression of font rules
- Minimal bundle impact (no component library, just CSS + fonts)

### Negative
- We implement M3 component patterns ourselves (more CSS to write)
- We must track M3 spec changes manually
- Radix primitives require learning (14 packages)
- Custom M3 implementation may drift from spec over time (mitigated by gap analysis doc)

### Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| Token migration breaks existing styles | Compatibility map during transition. Visual regression tests. |
| M3 patterns don't fit all our use cases | M3 is a starting point. Tokens allow per-component overrides. |
| Font loading performance | Self-hosted WOFF2, `font-display: swap`, preload critical weights. |
| Radix API changes | Pin versions. Radix is stable (1.x). |
| Scope creep in component rewrites | Strict phase gates. Quality criteria per phase. |

## Implementation Timeline

| Phase | Duration | Gate |
|-------|----------|------|
| Phase 1: Remove legacy design system | 2-3 days | ✅ Complete — all legacy artifacts deleted, build passes |
| Phase 2: M3 Token Foundation | 8 days | All `--m3-*` tokens defined, fonts load |
| Phase 3: Feature CSS Migration | 10 days | All 76 CSS files use M3 tokens |
| Phase 4: New Components | 10 days | All missing M3 components exist |
| Phase 5: A11y & Polish | 8 days | WCAG 2.2 AA compliant, Lighthouse ≥ 95 |
