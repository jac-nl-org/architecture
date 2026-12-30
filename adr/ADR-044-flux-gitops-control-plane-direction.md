# ADR-044: Flux GitOps Control Plane Direction

**Status**: Accepted  
**Date**: 2026-08-13  
**Related**: [Platform GitOps Control Plane Migration Plan](../../implementation/platform-gitops-control-plane-migration-plan.md)

## Context

The platform currently has a legacy ArgoCD-based GitOps deployment model for Kubernetes environments managed through `platform-argocd-apps`.

That model works, but it now has material friction:

- ArgoCD-specific bootstrap, project, and repo-registration flows add operational complexity
- some workloads depend on Argo hooks and sync waves, which makes behavior harder to reason about
- the current dev setup uses `file:///repos/...` sources, which are incompatible with the desired Flux source model
- platform-level guidance and design docs still carry ArgoCD-era assumptions that conflict with a controlled Flux-first migration

The choice of GitOps controller affects platform startup flow, security posture, tenant boundaries, and operator guidance across multiple repositories. That makes `platform-foundation` the correct home for the architectural decision and migration governance.

## Decision

1. Treat GitOps control-plane direction as a platform architecture concern owned in `platform-foundation`.
2. Adopt Flux v2.9 as the platform GitOps control-plane direction for all environments.
3. Fix the Git transport policy by environment with no fallbacks:
   - dev uses SSH
   - test uses SSH
   - prod uses HTTPS
4. Stop all new ArgoCD development immediately.
5. Allow legacy ArgoCD assets to be changed only when needed to keep existing environments stable during migration or to retire ArgoCD ownership in a controlled way.
6. Migrate one resource slice at a time under a strict single-controller-of-record rule.

## Consequences

### Positive

- control-plane governance is centralized in the repo that owns platform-wide startup and operator guidance
- Flux is now the explicit forward path rather than an open-ended evaluation
- transport expectations are fixed and auditable per environment
- future changes to bootstrap and operator workflows can be tracked as part of one platform decision

### Negative

- migration planning now spans multiple repos and must stay synchronized
- legacy Argo-specific assets now carry explicit retirement pressure
- SSH for dev/test and HTTPS for prod must be implemented exactly as specified, even when alternative transports might be easier locally
- hook refactoring and source-transport cleanup remain material migration work

## Constraints

1. Git remains the source of truth.
2. No direct `kubectl apply` deployment path is introduced.
3. ArgoCD and Flux must not reconcile the same resource set concurrently.
4. No fallback transport modes are authorized outside the fixed environment policy in this ADR.
5. `platform-argocd-apps` remains a legacy operational repo only until migrated slices are retired from ArgoCD ownership.
6. Once the final ArgoCD-owned slice, bootstrap asset, and repo-owned control-plane responsibility have been migrated or retired, `platform-argocd-apps` should be archived or removed as an operational GitOps repository.

## Follow-up

1. Maintain the migration plan in `docs/implementation/platform-gitops-control-plane-migration-plan.md`.
2. Update operator docs and AGENTS guidance to reflect Flux as the forward path and ArgoCD as legacy-only.
3. Implement Flux bootstrap and migration work using SSH for dev/test and HTTPS for prod.
4. Define the archive-or-removal procedure for `platform-argocd-apps` as part of final cutover planning.
5. Reassess execution progress after the dev migration slice, not the controller choice itself.