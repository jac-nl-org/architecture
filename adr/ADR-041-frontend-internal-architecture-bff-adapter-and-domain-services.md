# ADR-041: Frontend Internal Architecture — BFF Adapter + Domain Services

**Status:** Accepted  
**Date:** 2026-02-10  
**Deciders:** Architecture Team  
**Supersedes:** N/A  
**Related:** [ADR-040: UI Technology Stack and M3 Design System](./ADR-040-ui-technology-stack-and-m3-design-system.md), [ADR-017: Canonical API JSON field naming — snake_case](./ADR-017-canonical-snake_case-api-fields.md)

---

## Context

The UI revamp (Phases 0–6) replaced all presentation code: 128 old components + 76 CSS files were deleted and replaced with 28 M3 components + 19 views using a token-based design system.

However, the "frozen" layer — contexts, hooks, types, utils — was left untouched to avoid breaking API contracts during the UI rebuild. Now that the UI is stable, this layer has significant architectural debt:

### Problems identified

| # | Issue | Location | Impact |
|---|-------|----------|--------|
| 1 | **God contexts (SRP violation)** — single files manage 6+ concerns | `RuleContext` (1,596 lines), `AuthContext` (1,474), `SettingsContext` (1,267), `AsyncRequestTrackerContext` (1,185) | Unmaintainable, untestable, merge conflicts |
| 2 | **No API adapter layer** — `fetch()` calls with inline URL construction scattered across 6+ files, 39 `snakeToCamel`/`camelToSnake` call sites in 7 files | Contexts + hooks | DRY violation, no single point for retry/auth/error normalization |
| 3 | **Hooks containing domain logic** — 1,376-line `useSuggestions.ts` with 74 API references is a domain service wearing a hook costume | `hooks/` | Untestable without React, business logic coupled to render cycle |
| 4 | **Types mix layers** — 75 type declarations in `types/rules.ts` spanning domain entities, API DTOs, and UI view state | `types/` | Changes in one layer force changes in another |
| 5 | **Utils containing domain services** — `reconciliationWorkflow.ts` (477 lines) is a domain operation, not a utility function | `utils/` | Misplaced responsibility |
| 6 | **Context dependency tangle** — `AsyncRequestTrackerContext` imports 4 other contexts | `contexts/` | Circular dependency risk, untestable in isolation |

### Constraints

- **Backend API contracts are fixed.** This is a frontend-internal restructuring only. No API endpoint changes.
- **No new runtime dependencies.** The solution must work with React 18 + TypeScript + Vite.
- **Progressive migration.** Each phase must leave the app in a working state. No big-bang rewrite.
- **Existing tests must continue to pass** (or be updated to match new structure).

---

## Decision

Restructure the frontend "frozen" layer into a **BFF Adapter + Domain Services** architecture:

```
src/
├── domain/                     ← DDD bounded contexts (pure TS, no React)
│   ├── rules/
│   ├── catalog/
│   ├── execution/
│   └── shared/
│
├── api/                        ← BFF adapter layer
│   ├── client.ts               (single HTTP wrapper)
│   ├── adapters/               (snake→camel, DTO→domain mapping)
│   └── endpoints/              (URL construction + request/response types)
│
├── services/                   ← Application services (orchestrate domain + api)
│   ├── rule-service.ts
│   ├── execution-service.ts
│   ├── suggestion-service.ts
│   └── ...
│
├── hooks/                      ← Thin React bindings (30–80 lines each)
│   ├── useRules.ts
│   ├── useExecutions.ts
│   └── ...
│
├── views/                      ← (unchanged — Phase 5)
├── components/ui/              ← (unchanged — Phase 4)
└── styles/tokens/              ← (unchanged — Phase 2)
```

### Layer responsibilities

| Layer | Contains | Depends on | Test approach |
|-------|----------|-----------|---------------|
| `domain/` | Entities, value objects, domain events, repository interfaces | Nothing (pure TS) | Unit tests, no mocks needed |
| `api/` | HTTP client, DTO types, adapters (wire→domain), endpoint URL builders | `domain/` (for target types) | Unit tests with mocked fetch |
| `services/` | Application logic: orchestration, caching, polling, state machines | `domain/` + `api/` | Unit tests with mocked api layer |
| `hooks/` | React bindings: subscribe to services, expose to components, manage local UI state | `services/` | React Testing Library |
| `views/` | Page composition | `hooks/` + `components/ui/` | Visual regression / E2E |

### Key rules

1. **`domain/` is pure TypeScript.** No React, no `fetch`, no `localStorage`. Just types, interfaces, and domain logic.
2. **`api/` is the only layer that calls `fetch()`.** All other layers depend on interfaces, not on HTTP.
3. **`services/` are singleton objects (not React context).** They hold state, expose methods, and emit events. Hooks subscribe to them.
4. **`hooks/` are thin (≤80 lines).** They bridge the service to React's render cycle. No business logic.
5. **Contexts are eliminated.** Replaced by service + hook pairs. The provider pattern is replaced by direct service imports (with optional context for dependency injection in tests).
6. **`snakeToCamel`/`camelToSnake` lives only in `api/adapters/`.** No other layer performs case conversion.

---

## Consequences

### Positive

- **Testability:** Domain logic is pure TS (test without React). Services are testable with mocked API. Hooks are trivially testable.
- **Maintainability:** Each file has one job. A 1,596-line context becomes a 60-line hook + a 200-line service + a 100-line repository.
- **Extensibility:** New features (e.g., new DQ dimensions, new check types) add files to `domain/` without touching existing contexts.
- **Clarity:** The dependency graph is strictly unidirectional: `views → hooks → services → api → domain`.
- **Performance:** Services can implement memoization, debounce, and cache invalidation without re-rendering React trees.

### Negative

- **Migration effort:** ~4,500 lines of contexts + hooks need restructuring. Estimated 3–4 weeks part-time.
- **Two-phase state:** During migration, old contexts and new services coexist. Need clear cutover points.
- **Loss of React DevTools context view:** Service state won't appear in React DevTools context panel. Mitigated by custom DevTools extension or debug hooks.
- **Learning curve:** Team must understand the layer boundaries. Mitigated by lint rules and code review checklist.

### Risks & mitigations

| Risk | Mitigation |
|------|-----------|
| Migration breaks a feature mid-phase | Each phase is independently shippable. Feature flags per service. |
| Service singleton causes stale state across route changes | Services emit reset events on workspace change. Hooks re-subscribe. |
| Team bypasses layers (imports `api/` from `views/`) | ESLint `import/no-restricted-paths` rule enforces layer boundaries |

---

## Alternatives considered

### A. Keep mega-contexts, just add comments
- **Rejected.** Doesn't solve the core problem. 1,500-line files remain untestable and unmaintainable.

### B. Use Redux / Zustand / Jotai for state management
- **Rejected.** Adds a runtime dependency. The current problem isn't "wrong state library" — it's "business logic in the wrong layer." Services solve this without new deps.

### C. Use React Query / SWR for data fetching
- **Rejected as primary approach.** These solve caching/revalidation but don't address the layering problem. Domain logic would still live in hooks. Could be adopted later *within* the `api/` layer if needed.

### D. Full BFF on backend (new API gateway endpoint)
- **Rejected.** Requires backend team involvement, new deployment, new API versioning. The current API is adequate — the problem is frontend-internal organization.

---

## Implementation

See [`docs/ARCH-RESTRUCTURE-PLAN.md`](../ARCH-RESTRUCTURE-PLAN.md) for the phased implementation plan.
