# ADR-045: Standard K8s Deployment Structure Across Tenant Repos

**Status**: Accepted  
**Date**: 2026-09-10  
**Applies to**: All tenant repos (dq-made-easy, metadata-as-a-service, platform-foundation, service-foundation, metadata-foundation)

## Context

Each tenant repo manages its own Kubernetes manifests and Docker images. Over time, conventions diverged:

| Concern | dq-made-easy | metadata-as-a-service | platform-foundation |
|---------|-------------|----------------------|---------------------|
| Overlay path | `infra/k8s/overlays/` | `k8s/overlays/` | `apps/platform/*/overlays/` |
| Extension | `.yaml` | `.yaml` | `.yml` |
| Version source | VERSION_MANIFEST.json | VERSION_MANIFEST.json | `.env.dev.local` env vars |
| Tag update | (new) build script | (new) build script | manual |

This divergence makes cross-repo operations (Flux reconciliation, image promotion, onboarding) harder than they need to be. There is no technical reason for the differences — all repos use Kustomize + Flux with the same registry and cluster.

## Decision

All tenant repos MUST follow this structure:

### Directory layout

```
<repo>/
  infra/k8s/
    base/                        # Shared manifests (deployments, services, configs)
      kustomization.yaml
    overlays/
      dev/                       # Dev environment overlay
        kustomization.yaml
      test/                      # Test environment overlay
        kustomization.yaml
      prod/                      # Production overlay
        kustomization.yaml
  VERSION_MANIFEST.json          # Source of truth for all image versions
  scripts/
    build_dev_images.sh          # Build + push images, update manifest and overlays
    supporting/
      update_overlay_tags.py     # Syncs overlay newTag values from VERSION_MANIFEST.json
```

### Rules

1. **Path**: All Kustomize manifests live under `infra/k8s/`. No other location is canonical.
2. **Extension**: Always `.yaml` (never `.yml`).
3. **Namespace naming**: One namespace per tenant product, named after the `name` property in that repo's `VERSION_MANIFEST.json`. No environment suffix — the cluster itself implies the environment.
   - Platform services: `platform-<service>` (e.g., `platform-keycloak`, `platform-kong`)
   - Tenants: `<product-name>` from manifest (e.g., `dq-made-easy`, `maas`, `zammad`, `openmetadata`)
4. **Version source of truth**: `VERSION_MANIFEST.json` at repo root. The `apps` object maps logical app names to version strings.
4. **Overlay naming**: One directory per environment under `overlays/`. For repos with multiple deployable services, use `<env>-<service>` (e.g., `dev-keycloak`, `dev-kong`).
5. **Build flow**: `scripts/build_dev_images.sh` MUST:
   - Build Docker images from source
   - Push to the configured registry
   - Update `VERSION_MANIFEST.json` with new version tags
   - Call `scripts/supporting/update_overlay_tags.py` to sync overlay tags
6. **Deployment**: Flux reconciles from git. The only deployment trigger is a commit+push that changes overlay tags. No direct `kubectl apply`, no manual tag edits outside the build script.
7. **Image naming in overlays**: Use Kustomize `images:` transformer with explicit `name` → `newName` + `newTag`.

### VERSION_MANIFEST.json format

```json
{
  "apps": {
    "<logical-name>": "<version>"
  }
}
```

- Keys are logical app names (e.g., `"api"`, `"kong"`, `"keycloak"`)
- Values are the exact Docker image tag to deploy
- The build script updates these after each successful push

### update_overlay_tags.py contract

- Reads `VERSION_MANIFEST.json` from repo root
- Updates `newTag` in all overlay kustomization files under `infra/k8s/overlays/`
- Uses a static mapping of image name → manifest key (defined at top of script)
- Idempotent: running twice produces no changes the second time
- Exits 0 even if no updates were needed

## Consequences

### Positive

- One mental model across all repos for build → deploy
- New contributors can work in any tenant repo with the same expectations
- Flux reconciliation is predictable: commit+push is the only trigger
- Image version drift is eliminated (manifest and overlays always in sync after build)

### Negative

- platform-foundation requires moving `apps/platform/*/overlays/` → `infra/k8s/overlays/` and renaming `.yml` → `.yaml`
- Flux Kustomization paths in `flux/catalog/` must be updated to match new overlay locations
- service-foundation needs a build script for Zammad images (currently just re-tags upstream)

## Migration

| Repo | Action | Effort |
|------|--------|--------|
| dq-made-easy | Already compliant | — |
| metadata-as-a-service | Move `k8s/` → `infra/k8s/`, update Flux paths | Low |
| platform-foundation | Move `apps/platform/*/overlays/` → `infra/k8s/overlays/`, rename `.yml`→`.yaml`, add to VERSION_MANIFEST.json, update Flux paths | Medium |
| service-foundation | Already at `infra/k8s/overlays/`, add build script for Zammad images, add to VERSION_MANIFEST.json | Low |
| metadata-foundation | Already at `infra/k8s/overlays/`, add to VERSION_MANIFEST.json (manual version bumps) | Low |

## Constraints

1. This ADR does not change the Flux GitRepository source names or namespace conventions.
2. Third-party images (postgres, redis, elasticsearch) may use upstream tags directly in overlays without manifest tracking — only repo-built images require manifest entries.
3. The `base/` directory structure within `infra/k8s/base/` is repo-specific and not standardized further.
