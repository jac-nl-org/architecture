# ADR-043: ESO-Based Secret Distribution with Kubernetes-Native Source

**Status**: Accepted  
**Date**: 2026-08-13  
**Related**: [WS3 — Principal Model](../../implementation/platform-principal-model.md), [WS4 — Secret Distribution](../../implementation/platform-secret-distribution-model.md), [WS5 — Runtime Workload Hardening](../../implementation/platform-access-control-hardening-plan.md)

## Context

Platform-managed backing services (Redis, PostgreSQL, Kafka, MinIO) issue per-application credentials to tenant workloads. Today, the `secret-init` PreSync job generates credentials imperatively and propagates them to hardcoded tenant namespaces. Consumer workloads reference platform namespace secrets directly, requiring cross-namespace RBAC that contradicts the namespace isolation model established in [WS1](../../implementation/platform-rbac-model.md).

This approach has several limitations:

- **No audit trail** — who rotated what and when is not recorded
- **No automatic rotation** — `generate_secrets.sh` must be re-run manually
- **Cross-namespace dependency** — consumer pods must read secrets from platform namespaces
- **Imperative propagation** — tenant namespace list is hardcoded in a ConfigMap script
- **No declarative consumer intent** — consumers cannot self-serve by declaring what they need
- **No propagation confirmation** — platform has no visibility into whether consumers received the latest credentials

The platform needs a distribution mechanism that:
1. Keeps platform as the sole owner of source secret material
2. Delivers namespace-local secrets to consumers without cross-namespace reads
3. Provides audit trail and propagation visibility
4. Supports automatic rotation
5. Is declarative — consumers express intent, not imperative scripts

## Decision

Adopt **External Secrets Operator (ESO)** as the long-term secret distribution mechanism, with **Kubernetes-native platform namespace secrets** as the near-term backend.

### Operating Model

```
Platform source secret (platform namespace)
         ↓
    ESO ClusterSecretStore (platform resource)
         ↓
    ExternalSecret CRD (consumer namespace, declared by consumer repo)
         ↓
    Synced K8s Secret (consumer namespace, owned by ESO)
         ↓
    Consumer workload mounts synced secret via secretKeyRef
```

### Roles and Boundaries

| Actor | Responsibility | Must not do |
|---|---|---|
| Platform operator | Generate and maintain source secret material in platform namespaces | Mutate consumer-namespace synced secrets directly |
| ESO controller | Sync platform source secrets into consumer namespaces | Generate secrets independently |
| Tenant operator | Declare `ExternalSecret` CRDs referencing platform source secrets | Mutate platform-owned source secrets or synced secrets |
| Consumer workload | Mount and read its namespace-local synced secret | Access secrets outside its namespace |

### Backend Selection

| Backend | When to use | Rationale |
|---|---|---|
| Kubernetes-native (K8s Secrets via ClusterSecretStore) | Near-term dev/test, single-cluster, controlled fan-out | Zero new dependencies; uses existing platform secrets as source |
| In-cluster Vault (durable platform service) | Multi-cluster, compliance, dynamic credentials | Audit trails, centralized lifecycle, dynamic issuance |
| **Not acceptable** | Vault dev-mode, disposable containers | No persistence, no TLS, no audited access |

**Near-term choice**: Kubernetes-native source. The platform already generates and maintains secrets in platform namespaces via the `secret-init` job. ESO reads from these same secrets and syncs them into consumer namespaces. This requires no change to the generation side — only adds the distribution layer.

**Migration path to Vault**: When audit requirements, dynamic credentials, or multi-cluster sync become necessary, migrate ESO from `ClusterSecretStore` to a Vault backend. Consumer `ExternalSecret` CRDs change only the `secretStoreRef`; no consumer-side code or deployment changes required.

### Consumer Declaration

Consumer repos declare `ExternalSecret` CRDs in their Kustomize overlays. This is the **only** secret-related resource consumers manage:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: redis-credential
  namespace: dq-dev
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: platform-secrets-store
    kind: ClusterSecretStore
  target:
    name: redis-credential
    creationPolicy: Owner
  data:
    - secretKey: REDIS_USERNAME
      remoteKey: redis-credentials-dq-api
      property: REDIS_USERNAME
    - secretKey: REDIS_PASSWORD
      remoteKey: redis-credentials-dq-api
      property: REDIS_PASSWORD
```

ESO creates the synced secret in `dq-dev` automatically. The synced secret is owned by ESO via `ownerReferences` — deleting the `ExternalSecret` CRD removes the synced secret.

### Rotation Flow

Sequential 7-step process to prevent consumer outages:

1. Platform generates new credential
2. Platform updates source secret in platform namespace
3. ESO detects change (poll via `refreshInterval` or webhook)
4. ESO updates all synced secrets in consumer namespaces
5. Consumer workloads pick up new credentials (restart or hot-reload)
6. Platform confirms propagation (all ExternalSecrets show `Ready`)
7. Platform revokes old credential in backing service

**Propagation confirmation (step 6) is mandatory before revocation (step 7)**. This prevents outages where consumers still hold the old credential but the backing service has already revoked it.

### Trust Bundle Distribution

CA bundles are distributed alongside credentials using the same ESO mechanism. Trust bundles may be ConfigMaps (public CA certificates) or Secrets (full chain bundles requiring encryption at rest). Trust bundles must be co-located in the same namespace as the consumer workload.

### Consumer Consumption Contract

| Consumer must | Consumer must not |
|---|---|
| Declare `ExternalSecret` CRDs in overlay `external-secrets/` directory | Create `Secret` objects with hardcoded passwords |
| Reference only namespace-local synced secrets via `secretKeyRef` | Reference secrets in platform namespaces directly |
| Mount trust bundle alongside credentials | Mutate synced secrets (ESO will overwrite on next sync) |
| Use platform-contracted field names (e.g., `REDIS_USERNAME`) | Hardcode platform service endpoints in overlays |

## Consequences

### Positive

- **Namespace isolation** — consumers never need cross-namespace RBAC; secrets are local
- **Audit trail** — ESO emits events and `ExternalSecret` status conditions track sync health
- **Automatic rotation** — `refreshInterval` polls the source; consumers receive updates without manual intervention
- **Declarative consumer intent** — consumers self-serve by declaring `ExternalSecret` CRDs; no platform operator action required to add a new consumer
- **Propagation visibility** — `ExternalSecret.status.conditions` show `Ready`/`NotReady` per consumer
- **Consistent model** — same mechanism works for credentials, trust bundles, and any future secret types
- **Backend agnostic** — migrating from K8s-native to Vault changes only the `ClusterSecretStore`, not consumer CRDs
- **Reduced blast radius** — rotating one principal only affects that principal's consumers; ESO syncs independently per `ExternalSecret`

### Negative

- **New operator dependency** — ESO controller adds RBAC, CRDs, and a controller manager to the cluster
- **Bootstrap ordering** — ESO must be deployed before consumers can use `ExternalSecret` CRDs; existing `secret-init` job must continue until ESO is live
- **No generation capability** — ESO only syncs; the platform still needs the `secret-init` job (or equivalent) to generate source credentials
- **Dev complexity** — Kind clusters add ESO as a new service to manage; minimal benefit for single-cluster dev
- **Learning curve** — tenant operators must understand `ExternalSecret` CRDs, `ClusterSecretStore`, and ESO status conditions

### Risk Mitigations

| Risk | Mitigation |
|---|---|
| ESO controller down | Run 2 replicas with leader election; synced secrets survive controller restart |
| Consumer declares wrong `remoteKey` | ESO reports `NotReady`; existing secrets remain valid until CRD is corrected |
| Source secret deleted prematurely | Never delete source without replacement; use `creationPolicy: Owner` + `behavior: Merge` |
| Bootstrap ordering failure | `secret-init` job continues to propagate secrets until ESO is deployed and verified |
| Dev environment overhead | ESO is optional for Kind; `secret-init` job remains the dev distribution path until WS7 |

## Implementation Phases

| Phase | Workstream | Deliverable |
|---|---|---|
| 1 — Prerequisites | WS5 | Dedicated service accounts for platform workloads (prerequisite for ESO RBAC) |
| 2 — ESO deployment | WS7 | ESO installed as platform service; `ClusterSecretStore` configured |
| 3 — Source conversion | WS7 | `secret-init` job source secrets verified as ESO-readable |
| 4 — Consumer migration | WS7 | First `ExternalSecret` CRDs created for DQ Redis credentials |
| 5 — Trust bundle migration | WS7 | CA bundle distribution migrates to ESO |
| 6 — Vault migration (future) | Future | When audit/dynamic credential requirements materialize |

## Open Questions

- **ESO version and Helm chart**: To be determined during WS7 deployment planning
- **Webhook vs polling**: Default `refreshInterval` polling is simpler; webhooks require ESO webhook support
- **Secret template support**: ESO templates allow adding static fields alongside synced data; evaluate whether consumer overlays need this
- **Multi-cluster**: Not a requirement today; deferred to future planning

## Related Documents

- `docs/implementation/platform-access-control-hardening-plan.md` — Parent plan (WS4)
- `docs/implementation/platform-secret-distribution-model.md` — Full distribution model
- `docs/implementation/platform-principal-model.md` — WS3: Principal credential model
- `docs/implementation/platform-rbac-model.md` — WS1: RBAC model
