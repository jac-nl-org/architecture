# Architecture Deviations and Exceptions Register

This register is the authoritative list of approved, time-bounded architecture deviations and
exceptions across the repositories this architecture repository covers.

Use this file when a repository surface cannot currently comply with an **accepted ADR**,
architecture baseline, or cross-cutting platform rule and that non-compliance must be tracked
explicitly instead of remaining implicit.

**Do not read a count out of this file.** Count the entries — there is no count written here, and
therefore none to go stale:

```bash
grep -c '^## \[ARCH-EXC-' ARCHITECTURE_DEVIATIONS_AND_EXCEPTIONS.md   # every listed subpage
```

A summary table of Active / Mitigated / Closed counts was deliberately **not** carried over from the
source register this structure was copied from. A count in the register is a claim about today that
nothing re-verifies, and the register is the one document where the claim is read as an attestation.
The status of each entry is stated on its own line below and in its own file.

## Purpose

- Make architecture exceptions visible and reviewable.
- Prevent indefinite drift from accepted architecture decisions.
- Require named ownership, risk assessment, impact description, deadlines, and review cadence.
- Provide one shared register instead of scattered exception notes per feature.

## The citation rule

> **An exception that references an ADR that does not exist will not be approved.**

This is the maintainer's rule and it is the reason this register lives next to `adr/` rather than
beside the repositories it describes. A deviation is only meaningful against a baseline, and a
baseline that cannot be resolved to a file in **this** repository is not a baseline — it is a
pointer into another tree that may move, rename, or delete the record it names.

Consequences that follow, and that this register enforces:

1. **Every entry's `Governing baseline` MUST cite at least one ADR under `./adr/`**, by relative
   path, and that file MUST exist here.
2. **A convention that exists only as a document-store topic is not an ADR.** It must be promoted
   to an ADR in `./adr/` before any exception can cite it. The mirror states the divergence
   between the two records rather than silently picking one.
3. **Verify the citations, do not trust them.** Every link below was checked to resolve:

```bash
# every ../adr/... link in every deviation subpage must name a real file
grep -ho '\.\./adr/ADR-[0-9A-Za-z._-]*\.md' deviations/*.md | sort -u | while read -r p; do
  [ -f "$p" ] || echo "MISSING $p"
done   # silence is the pass; a MISSING line is the fail
```

4. **An exception cannot be filed before the ADR it cites exists.** The ordering is
   *decision in the document store → ADR here → exception citing that ADR*. An exception authored
   ahead of its baseline is drift with a register entry attached.

## When to Add an Entry

Add an entry when all of the following are true:

1. An accepted architecture rule, ADR, or platform baseline exists **in this repository's `adr/`**.
2. The current repository behavior deviates from that baseline or cannot yet meet it.
3. The deviation is intentional, tolerated temporarily, or forced by a concrete blocker.
4. The deviation has non-trivial risk, impact, or deadline implications.

## Register Rules

- Every entry MUST use a unique identifier in the form `ARCH-EXC-XXXX`.
- Numbers are **never reused**. A withdrawn exception keeps its number and is marked withdrawn in
  place, so a citation can never silently come back to mean something else.
- Every entry MUST state the category.
- Every entry MUST state the current status.
- Every entry MUST name an owner.
- Every entry MUST describe risk and impact explicitly. A risk level written by whoever is
  migrating the record is not a risk assessment; if it was not assessed, the entry says so and
  stays `proposed`.
- Every entry MUST include a review date.
- Every entry MUST include a target closure date or explicitly state why none is possible.
- Every entry MUST reference the governing ADR it deviates from, and that ADR MUST exist in `adr/`.
- Closed entries stay in the register for history; do not delete them.
- **Ownerless, undated, unreviewed, or uncited exceptions are invalid** — and an entry with an
  invalid field is filed `proposed`, never `approved`.

## File Naming Convention

- Each deviation subpage MUST live under `architecture/deviations/`.
- Each filename MUST use the pattern `ARCH-EXC-XXXX-short-kebab-case-title.md`.
- The numeric identifier in the filename MUST match the identifier in the document title and in
  the register entry below.
- Filenames SHOULD use concise kebab-case slugs derived from the deviation title.
- Do not rename an existing file unless the identifier is wrong or the title is materially
  misleading.
- If a deviation is closed, keep the same filename and move only its entry between the sections.

## Categories

- `security`
- `post-quantum`
- `transport`
- `platform-compatibility`
- `vendor-dependency`
- `operational`
- `data`
- `performance`
- `compliance`
- `other`

## Status Values

- `proposed`
- `approved`
- `mitigated`
- `closed`
- `rejected`

## Deviation Subpages

- [ARCH-EXC-0001: Internal Service Transport Still Defaults to Plaintext Links](./deviations/ARCH-EXC-0001-internal-service-transport-still-defaults-to-plaintext-links.md)
- [ARCH-EXC-0002: ADR-028 Post-Quantum Baseline Is Not Yet Implemented](./deviations/ARCH-EXC-0002-adr-028-post-quantum-baseline-is-not-yet-implemented.md)
- [ARCH-EXC-0003: Vendor-Managed OIDC and JWKS Surfaces Lack Repository-Validated PQ/Hybrid Path](./deviations/ARCH-EXC-0003-vendor-managed-oidc-and-jwks-surfaces-lack-repository-validated-pq-hybrid-path.md)
- [ARCH-EXC-0004: C=3 Deployments Still Allow Permissive Local Auth and Default Credentials](./deviations/ARCH-EXC-0004-c3-deployments-still-allow-permissive-local-auth-and-default-credentials.md)
- [ARCH-EXC-0005: C=3 Observability RBAC Is Documented but Not Yet Enforced](./deviations/ARCH-EXC-0005-c3-observability-rbac-is-documented-but-not-yet-enforced.md)
- [ARCH-EXC-0006: Repository-Wide Data Protection and Data Access Policy Is Not Yet Defined](./deviations/ARCH-EXC-0006-repository-wide-data-protection-and-data-access-policy-is-not-yet-defined.md)
- [ARCH-EXC-0007: CRR and EMIR Reporting Evidence Baseline Is Not Yet Defined](./deviations/ARCH-EXC-0007-crr-and-emir-reporting-evidence-baseline-is-not-yet-defined.md)
- [ARCH-EXC-0008: Synthetic/Test Object Storage Boundaries Are Not Yet Enforced](./deviations/ARCH-EXC-0008-synthetic-test-object-storage-boundaries-are-not-yet-enforced.md)
- [ARCH-EXC-0009: OpenMetadata Javaagent Runtime Download Still Requires Public GitHub Egress](./deviations/ARCH-EXC-0009-openmetadata-javaagent-runtime-download-still-requires-public-github-egress.md)
- [ARCH-EXC-0012: pi-dev-agent Build-Script CLI Convention Exemption](./deviations/ARCH-EXC-0012-pi-dev-agent-build-script-cli-convention-exemption.md)

## Proposed Entries

- [ARCH-EXC-0012](./deviations/ARCH-EXC-0012-pi-dev-agent-build-script-cli-convention-exemption.md)
  — `proposed`, `operational`, cites
  [ADR-042](./adr/ADR-042-build-script-cli-convention.md), owner **UNASSIGNED**, first recorded
  `2026-12-30`, next review `2027-03-30`, target closure **not recorded**.
  Not approvable as filed: the owner, the risk/impact assessment and the closure condition are
  missing, and the exemption's factual premise moved after the ruling. The entry names all of it.

## Active Entries

Each line states the entry, the ADR it cites, and the register fields that came across with it.
Owners, categories and dates are **transcribed from the source repository's entries**; none was
re-derived or re-assessed by this migration.

- [ARCH-EXC-0001](./deviations/ARCH-EXC-0001-internal-service-transport-still-defaults-to-plaintext-links.md)
  — `approved`, `transport`, cites
  [ADR-027](./adr/ADR-027-internal-service-communication-uses-repository-managed-tls.md), owner
  `Platform Engineering`, next review `2026-05-15`, target closure `2026-12-31`.
- [ARCH-EXC-0002](./deviations/ARCH-EXC-0002-adr-028-post-quantum-baseline-is-not-yet-implemented.md)
  — `approved`, `post-quantum`, cites
  [ADR-028](./adr/ADR-028-post-quantum-cryptography-must-be-implemented-by-2026-12-31.md) and
  [ADR-029](./adr/ADR-029-eu-financial-c3-security-baseline-mandate.md), owner
  `Platform Security`, next review `2026-05-15`, target closure `2026-12-31`.
- [ARCH-EXC-0003](./deviations/ARCH-EXC-0003-vendor-managed-oidc-and-jwks-surfaces-lack-repository-validated-pq-hybrid-path.md)
  — `approved`, `vendor-dependency`, cites
  [ADR-028](./adr/ADR-028-post-quantum-cryptography-must-be-implemented-by-2026-12-31.md), owner
  `Platform Security`, next review `2026-05-31`, target closure `2026-11-30`.
- [ARCH-EXC-0004](./deviations/ARCH-EXC-0004-c3-deployments-still-allow-permissive-local-auth-and-default-credentials.md)
  — `approved`, `security`, cites
  [ADR-029](./adr/ADR-029-eu-financial-c3-security-baseline-mandate.md), owner
  `Platform Security`, next review `2026-05-15`, target closure `2026-09-30`.
- [ARCH-EXC-0005](./deviations/ARCH-EXC-0005-c3-observability-rbac-is-documented-but-not-yet-enforced.md)
  — `approved`, `compliance`, cites
  [ADR-029](./adr/ADR-029-eu-financial-c3-security-baseline-mandate.md), owner
  `ops-team-observability`, next review `2026-05-31`, target closure `2026-08-31`.
- [ARCH-EXC-0006](./deviations/ARCH-EXC-0006-repository-wide-data-protection-and-data-access-policy-is-not-yet-defined.md)
  — `approved`, `compliance`, cites
  [ADR-029](./adr/ADR-029-eu-financial-c3-security-baseline-mandate.md), owner
  `Data Governance`, next review `2026-05-31`, target closure `2026-09-30`.
- [ARCH-EXC-0008](./deviations/ARCH-EXC-0008-synthetic-test-object-storage-boundaries-are-not-yet-enforced.md)
  — `approved`, `data`, cites
  [ADR-031](./adr/ADR-031-synthetic-test-object-storage-buckets-and-synthetic-evidence-boundaries.md),
  owner `Data Governance`, next review `2026-05-31`, target closure `2026-10-31`.

## Closed Entries

- [ARCH-EXC-0007](./deviations/ARCH-EXC-0007-crr-and-emir-reporting-evidence-baseline-is-not-yet-defined.md)
  — `closed`, `compliance`, cites
  [ADR-030](./adr/ADR-030-eu-financial-regulatory-baseline-and-control-mapping.md), owner
  `Data Governance`, closure date `2026-04-22`.
- [ARCH-EXC-0009](./deviations/ARCH-EXC-0009-openmetadata-javaagent-runtime-download-still-requires-public-github-egress.md)
  — `closed`, `vendor-dependency`, cites
  [ADR-032](./adr/ADR-032-container-egress-deny-by-default-and-approved-destination-enforcement.md),
  owner `Platform Engineering`, closure date `2026-04-23`.

When an entry is closed:

- keep the deviation subpage in `architecture/deviations/` for history,
- update the subpage status to `Closed`,
- move the register line from `Active Entries` to `Closed Entries`,
- include the closure date in the register line.

## Numbering gaps — recorded, not filled

`ARCH-EXC-0010` and `ARCH-EXC-0011` are **not in this register**, and the numbers are **not free**.

The source register in `dq-made-easy/architecture/ARCHITECTURE_DEVIATIONS_AND_EXCEPTIONS.md` lists
both as `approved` Active entries and links to subpages:

- `./deviations/ARCH-EXC-0010-airflow-http-listener-no-tls-support-yet.md`
- `./deviations/ARCH-EXC-0011-zammad-https-tls-terminating-proxy-deprecated-for-local-mode.md`

**Neither file exists** — not in `dq-made-easy/architecture/deviations/`, not anywhere in that
repository's tree, and not in its git index or history. Measured 2026-12-30.

They are therefore **not carried into this register as entries**: the citation rule above forbids it,
and a register line pointing at a file that does not exist is precisely the defect the rule exists
to stop. The information is preserved here instead of being dropped:

| Identifier | Status claimed by the source register | Subpage | Disposition here |
|---|---|---|---|
| `ARCH-EXC-0010` | `approved`, `transport`, owner `Platform Engineering`, next review `2026-08-15`, target closure `2026-12-31` | **absent** | not carried — no subpage to cite |
| `ARCH-EXC-0011` | `approved`, `transport`, owner `Platform Engineering`, next review `2026-08-15`, target closure `2026-09-30` | **absent** | not carried — no subpage to cite |

**This is a defect in the source register, and it is reported rather than repaired.** Repairing it
means authoring two exception entries that no one has written, which is not a migration. Whoever
owns the Airflow HTTP listener and the Zammad TLS-terminating proxy deviations must supply the
subpages; the numbers stay reserved until then.

The next unused number after the entries this register carries is **`ARCH-EXC-0013`**.

## Entry Template

### ARCH-EXC-XXXX: Short Deviation Title

- Status: `proposed` | `approved` | `mitigated` | `closed` | `rejected`
- Category: One of the register categories listed above
- Affected surface: Specific service, protocol, runtime path, infrastructure dependency, or policy surface
- Governing baseline: An ADR **under `./adr/` in this repository**, linked by relative path
- Owner: Team or named role
- First recorded: `YYYY-MM-DD`
- Last reviewed: `YYYY-MM-DD`
- Next review date: `YYYY-MM-DD`
- Target closure date: `YYYY-MM-DD` or `none - reason required`
- Risk level: `low` | `medium` | `high` | `critical`
- Impact level: `low` | `medium` | `high` | `critical`
- Summary: Short statement of the deviation or exception
- Rationale: Why the deviation currently exists
- Risk details: Concrete security, delivery, operational, compliance, or maintainability risks
- Impact details: What users, operators, systems, or deadlines are affected
- Compensating controls: What reduces risk while the deviation remains open
- Validation / evidence: Tests, docs, logs, vendor notes, issue links, or implementation references
- Exit criteria: What must happen to close the entry

## Example Entry Shape

Use the template section above for new entries. Keep future entries concrete and evidence-backed in
the same style as the active entries.

## Known limitation of the migrated entries

The entries carried across from `dq-made-easy` cite evidence that lives in **that** repository —
`../../docs/…`, `../../scripts/…`, `../../dq-api/…`. Those relative links **do not resolve from
this repository**, because this repository holds `adr/` and `deviations/` and nothing else.

They are left exactly as written. Rewriting them would mean editing nine migrated records and
turning a verbatim migration into an authoring exercise; each one would then differ from its
source with no record of why. **They are reported here instead.** The `Governing baseline` ADR
links — the ones this register's citation rule is about — resolve, and that is what was verified.

A reader who needs an entry's evidence should follow the identifier back to
`dq-made-easy/architecture/deviations/`, which still holds the original.