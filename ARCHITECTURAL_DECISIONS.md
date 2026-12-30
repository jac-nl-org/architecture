# Architectural Decisions

This is the index and register for the `adr/` directory. Every entry is a numbered
architectural decision record; `deviations/` holds the exceptions that cite them.

**Do not read a count out of this file.** Enumerate the records with:

```bash
ls adr/ADR-*.md | wc -l
```

A summary figure was deliberately not written here. A count in an index ages, and the
index is where a reader looks to be told what exists.

## ADR Subpages

- [ADR-001: RFC 7807 Problem Details for Error Responses](./adr/ADR-001-rfc-7807-problem-details-for-error-responses.md)
- [ADR-002: Correlation IDs for Distributed Tracing](./adr/ADR-002-correlation-ids-for-distributed-tracing.md)
- [ADR-003: Standardized Pagination](./adr/ADR-003-standardized-pagination.md)
- [ADR-004: OpenAPI 3.0 Specification with Swagger](./adr/ADR-004-openapi-3-0-specification-with-swagger.md)
- [ADR-005: Health and Readiness Endpoints](./adr/ADR-005-health-and-readiness-endpoints.md)
- [ADR-006: Versioned API Routes](./adr/ADR-006-versioned-api-routes.md)
- [ADR-007: Dual-Standard API Contracts (OpenAPI + ODCS)](./adr/ADR-007-dual-standard-api-contracts-openapi-odcs.md)
- [ADR-008: Authentication Flow for Gateway Integration](./adr/ADR-008-authentication-flow-for-gateway-integration.md)
- [ADR-009: API Gateway Technology Selection](./adr/ADR-009-api-gateway-technology-selection.md)
- [ADR-010: ApiService Decomposition into Focused Sub-Services](./adr/ADR-010-apiservice-decomposition-into-focused-sub-services.md)
- [ADR-011: Executable Rule Transformation Strategy (DSL-First with Great Expectations Adapter)](./adr/ADR-011-executable-rule-transformation-strategy-dsl-first-with-great-expectations-adapter.md)
- [ADR-012: Test Automation Tool Selection and Evidence Strategy](./adr/ADR-012-test-automation-tool-selection-and-evidence-strategy.md)
- [ADR-013: FastAPI API Platform Mandate and Migration Plan](./adr/ADR-013-fastapi-api-platform-mandate-and-migration-plan.md)
- [ADR-014: GX Suite Registry, PySpark Execution, Self-Built PySpark Integration, and Exception Store Separation](./adr/ADR-014-gx-suite-registry-pyspark-execution-and-exception-store-separation.md)
- [ADR-015: OpenTelemetry Instrumentation for Distributed Tracing & Observability](./adr/ADR-015-opentelemetry-instrumentation-for-distributed-tracing.md)
- [ADR-016: ISO 27001-Aligned Logging and Monitoring Policy Adoption](./adr/ADR-016-iso27001-logging-and-monitoring-policy-adoption.md)
- [ADR-017: Canonical API JSON field naming — snake_case](./adr/ADR-017-canonical-snake_case-api-fields.md)
- [ADR-018: ISO 11179-Based Data Definition Framework for BCBS 239 and MiFID II](./adr/ADR-018-iso-11179-based-data-definition-framework-for-bcbs-239-and-mifid-ii.md)
- [ADR-019: Platform Business Keys and Stable Identity Surfaces](./adr/ADR-019-platform-business-keys-and-stable-identity-surfaces.md)
- [ADR-020: Shared Runtime Domain Validation Wheel](./adr/ADR-020-shared-runtime-domain-validation-wheel.md)
- [ADR-021: Core Package Features First and Custom Extension Gating](./adr/ADR-021-core-package-features-first-and-custom-extension-gating.md)
- [ADR-022: Domain-Driven Design Boundaries for FastAPI](./adr/ADR-022-domain-driven-design-boundaries-for-fastapi.md)
- [ADR-026: Shell Scripts Must Run on macOS and Debian Linux](./adr/ADR-026-shell-scripts-must-run-on-macos-and-debian-linux.md)
- [ADR-027: Internal Service Communication Uses Repository-Managed TLS](./adr/ADR-027-internal-service-communication-uses-repository-managed-tls.md)
- [ADR-028: Post-Quantum Cryptography Must Be Implemented by 2026-12-31](./adr/ADR-028-post-quantum-cryptography-must-be-implemented-by-2026-12-31.md)
- [ADR-029: EU Financial C=3 Security Baseline Mandate](./adr/ADR-029-eu-financial-c3-security-baseline-mandate.md)
- [ADR-030: EU Financial Regulatory Baseline and Control Mapping](./adr/ADR-030-eu-financial-regulatory-baseline-and-control-mapping.md)
- [ADR-031: Synthetic/Test Object Storage Buckets and Synthetic Evidence Boundaries](./adr/ADR-031-synthetic-test-object-storage-buckets-and-synthetic-evidence-boundaries.md)
- [ADR-032: Container Egress Deny-by-Default and Approved-Destination Enforcement](./adr/ADR-032-container-egress-deny-by-default-and-approved-destination-enforcement.md)
- [ADR-033: Business Term and Technical Attribute Terminology for Governance Screens](./adr/ADR-033-business-term-and-technical-attribute-terminology-for-governance-screens.md)
- [ADR-034: Engine-Neutral Exception Fact Contract Family, Storage Authority, Identifier Handling, and Reason Taxonomy](./adr/ADR-034-engine-neutral-exception-fact-contract-family-and-storage-authority.md)
- [ADR-035: Explicitly Exclude Great Expectations Data Docs From the Neutral Exception Surface and Require Protected Row-Level Analysis Capability](./adr/ADR-035-exclude-great-expectations-data-docs-and-require-protected-row-level-analysis-capability.md)
- [ADR-036: Shared Ingestion and SSO Platform Boundary and Image Ownership](./adr/ADR-036-shared-ingestion-and-sso-platform-boundary-and-image-ownership.md)
- [ADR-037: Unstructured Data (Documents) DQ Model — v1 Dimensions and Check Types](./adr/ADR-037-unstructured-data-document-dq-model-v1.md)
- [ADR-038: Replace PySpark with lightweight Python libraries for data file generation](./adr/ADR-038-replace-pyspark-with-lightweight-python-libraries-for-data-file-generation.md)
- [ADR-040: UI Technology Stack and M3 Design System](./adr/ADR-040-ui-technology-stack-and-m3-design-system.md)
- [ADR-041: Frontend Internal Architecture — BFF Adapter + Domain Services](./adr/ADR-041-frontend-internal-architecture-bff-adapter-and-domain-services.md)
- [ADR-042: Build-Script CLI Convention (`scripts/build_dev_images.sh`)](./adr/ADR-042-build-script-cli-convention.md)
- [ADR-043: ESO-Based Secret Distribution with Kubernetes-Native Source](./adr/ADR-043-eso-secret-distribution.md)
- [ADR-044: Flux GitOps Control Plane Direction](./adr/ADR-044-flux-gitops-control-plane-direction.md)
- [ADR-045: Standard K8s Deployment Structure Across Tenant Repos](./adr/ADR-045-standard-k8s-deployment-structure.md)
- [ADR-046: Control-Plane Integration with metadata-as-a-service](./adr/ADR-046-control-plane-integration-with-metadata-as-a-service.md)

## Numbering

- Numbers are **monotonic and never reused**. A withdrawn record keeps its number.
- The numbers this directory does **not** carry, and why:

| Numbers | Why they are absent |
|---|---|
| `ADR-023`, `ADR-024`, `ADR-025` | Absent from the source repository's own `adr/` directory too. `vantage/docs/architecture/decision-register.md` records that these three "do not exist". **They are gaps, not free numbers**, and nothing here fills them. |
| `ADR-039` | `dq-made-easy/old-agents-md.md` describes the source range as "ADR-001 … ADR-039", and the number is cited in live prose as a build-ordering decision ("record per image immediately after that image's build succeeds — before kind load and before push", `vantage/docs/architecture/decision-register.md` DEC-108) — **with no file behind it**. Minting `ADR-039` here would have given a number that prose already uses to a different subject. |

The next free number after the records above is **`ADR-047`**.

## Provenance

This directory is a **migration**, not an authoring exercise. Each record's origin is
stated so a reader can tell a moved record from a written one:

| Records | Origin | What changed in the move |
|---|---|---|
| `ADR-001` … `ADR-038` | copied verbatim from `dq-made-easy/architecture/adr/` | **nothing** — byte-identical copies |
| `ADR-040`, `ADR-041` | copied from `dq-made-easy-ui/docs/architecture/adr/`, where they were numbered `ADR-037` and `ADR-038` | **renumbered.** Those numbers are occupied in this directory by unrelated dq records (`ADR-037` is the unstructured-data DQ model, `ADR-038` replaces PySpark). Only the identity lines were edited: the `H1` and, in `ADR-041`, its cross-reference to its sibling. |
| `ADR-042` | authored here from document-store topic `c897d0f80ed84aa09b9adac66276da56` | it is a **mirror** of a living convention record, and its body lists every place the mirror deliberately diverges from the topic |
| `ADR-043` … `ADR-046` | copied from `platform-foundation/docs/architecture/adr/`, where they were numbered `ADR-001` … `ADR-004` | **renumbered.** See [Renumbered records](#renumbered-records) — that section carries the mapping, the source paths and the list of identity lines edited |

The source repositories are **untouched**. Whether their originals are deleted is the
maintainer's decision and has not been taken here.

## Renumbered records

A record migrated in from another repository can collide: the number it carried there is
often already taken here by an unrelated record. Those records arrive under a number this
directory did not previously use, and **this table is the map back**. Read it before
trusting the number in a filename — a renumbered record's number means nothing outside
this directory.

The `ADR-0NN` values in the **old number** column are numbers in the **source repository**.
They are not numbers in this directory: a bare `ADR-002` written here resolves to the
dq-made-easy correlation-IDs record, not to the Flux record.

| Old number (in source) | Source repository and path | New number | New filename | Why the number changed |
|---|---|---|---|---|
| `ADR-001` | `platform-foundation/docs/architecture/adr/ADR-001-eso-secret-distribution.md` | `ADR-043` | `ADR-043-eso-secret-distribution.md` | `ADR-001` here is dq-made-easy's RFC 7807 Problem Details record. |
| `ADR-002` | `platform-foundation/docs/architecture/adr/ADR-002-flux-gitops-control-plane-direction.md` | `ADR-044` | `ADR-044-flux-gitops-control-plane-direction.md` | `ADR-002` here is dq-made-easy's correlation-IDs record. |
| `ADR-003` | `platform-foundation/docs/architecture/adr/ADR-003-standard-k8s-deployment-structure.md` | `ADR-045` | `ADR-045-standard-k8s-deployment-structure.md` | `ADR-003` here is dq-made-easy's standardized-pagination record. |
| `ADR-004` | `platform-foundation/docs/architecture/adr/ADR-004-control-plane-integration-with-metadata-as-a-service.md` | `ADR-046` | `ADR-046-control-plane-integration-with-metadata-as-a-service.md` | `ADR-004` here is dq-made-easy's OpenAPI 3.0 + Swagger record. |

The source files were **copied, not moved**: the originals stay in `platform-foundation`,
so every existing citation of those records' old numbers there is still correct and was
not rewritten.

### What was edited in the moved files

Only identity lines, so a `diff` against the source reads end to end:

- the `H1` of each record — `# ADR-00N:` became `# ADR-0NN:`;
- in `ADR-046`, the entries under **Related ADRs** that point at its siblings, where both
  the number and the filename moved (`ADR-002` → `ADR-044`, `ADR-003` → `ADR-045`). The
  link *text* moved with the link *target*; renumbering one without the other would leave a
  record labelled `ADR-002` that opens `ADR-044`.

Everything else is byte-identical to its source.

### Cross-references the move could not carry

The moved records link to documents that live outside their own `adr/` directory —
`../../implementation/…` and `../../feature-plans/…`. Those paths resolved inside
`platform-foundation/docs/architecture/adr/` and **do not resolve here**: this repository
holds no `implementation/` or `feature-plans/` tree. They were left exactly as written,
following the precedent already set by `ADR-040`, whose `../UX-REVAMP-PLAN.md` and sibling
links are equally unresolvable in this directory. Repairing them means either copying the
linked documents in or rewriting every link to an absolute repository path, and neither is
a renumbering decision — it is a decision about what this repository holds.

Separately, `ADR-046` carries links that are **already broken in the source repository**,
before anything moved. Both point at a file that does exist, at
`platform-foundation/docs/feature-plans/2026-11-18_european-cloud-provider-storage-comparison.md`:

- `../feature-plans/2026-11-18_…` is one `..` short of it;
- `../implementation/summaries/2026-11-18_…` names a directory the file is not in.

Neither was corrected here. Doing so would be an edit to a record's content rather than to
its identity, and it belongs to `platform-foundation` as much as to this directory.

## A convention this directory inherited and does not yet enforce

The source repository's own `architecture/README.md` names the per-record structure as
`Status`, `Date`, `Context`, `Decision`, `Consequences`. It is **not uniform** across
the migrated records, and nothing here normalises it: several carry a `Deciders` field
and no `Consequences`, and the migrated `dq-made-easy-ui` records use their own table
shapes. Normalising nine-plus records into one template would be authorship, and each
edited record would then differ from its source with no record of why.

