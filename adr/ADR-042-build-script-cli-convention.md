# ADR-042: Build-Script CLI Convention (`scripts/build_dev_images.sh`)

**Status:** Accepted
**Date:** 2026-12-12 (locked by the maintainer) · last amended 2026-12-30
**Deciders:** The maintainer
**Source of record:** document-store topic `c897d0f80ed84aa09b9adac66276da56`
("Build-Script CLI Convention (build_dev_images.sh)", collection `platform-foundation`).
The topic stays the source of truth; this ADR mirrors it. **Where the two disagree, the
document store wins** — the same precedence rule `vantage/docs/architecture/decision-register.md`
already states for its own index.

---

## Context

Repositories that ship a `scripts/build_dev_images.sh` had each grown their own flag surface:
push-versus-no-push defaults differed, scope was expressed through incompatible vocabularies
(`--group`, `--scope`, `--all-repo-images`, `--skip-push`), and profile selection was
sometimes a public `--source` flag. The consequence was that no operator could carry one
invocation between repositories, and a wrong flag either failed silently or selected the
wrong scope.

The convention is deliberately **not** a claim about every repository. It is a claim about a
set of consumers that adopted it, and the set grows. Membership is established by listing the
scripts (`*/scripts/build_dev_images.sh`) and checking each one's flag surface — **never by
trusting an enumeration in a document**, because an enumeration in a document is a census that
ages, and this one has already been wrong once (see *Divergences from the source topic*, below).

## Decision

Repositories that adopt this convention expose the **same CLI surface** in
`scripts/build_dev_images.sh`.

### Canonical flags

| Flag | Meaning |
|---|---|
| `--env ENV` | Target environment (`dev`/`test`; `prod` where supported) |
| `--local` / `--corporate` | Profile → env file. `--corporate` is dev-only. |
| `--all` | Build everything the repository can build. |
| `--image NAME` | Build only the named image (repeatable). Short aliases accepted where a repository defines them (e.g. dq `dq-api`). |
| `--push` | **No-op** — push is already the default. Accepted only for CLI parity, so muscle-memory `--push` never errors. |
| `--no-push` | Build + load into the local Docker daemon, skip registry push. |
| `--tag` / `--version TAG` | Override the computed version tag for all built images (`--version` kept as an alias where a repository already used it). |
| `--no-cache` | Build without Docker cache. |
| `--help` | Usage. |

### The three locked decisions (2026-12-12)

1. **Push by default.** Pushing to the registry is the default; `--no-push` opts out.
   Rationale: Kind nodes cannot see the host Docker daemon, so a pushed image is immediately
   pullable by the cluster. `--local`/`--no-push` exists only for offline / daemon-local
   iteration.
2. **Remove aliases.** `--group`, `--scope`, `--all-repo-images` and `--skip-push` are **gone**
   from the CLI. Impacted workflows and scripts were updated to the new flags.
3. **Scope is `--all` / `--image`.** No group/scope vocabulary. Repository-specific grouping
   lives behind `--all` (everything) and `--image` (named), with the previous "primary group"
   becoming the no-flag default.

### What the convention does NOT govern

A few sibling tools legitimately keep their own `--group` / `--scope` (`publish_dev_images.sh`,
`pull_images.sh`). The convention governs `build_dev_images.sh` and its **direct wrappers**, not
every script that happens to build or pull.

## Consequences

### Positive

- One invocation shape across the adopting set; an operator carries the same flags between
  repositories.
- Push-by-default makes a dev build immediately usable by a Kind cluster, which cannot see the
  host daemon.
- A no-op `--push` means the historical muscle memory is never an error.

### Negative / cost

- Per-repository tag models survive underneath the global override. platform-foundation's is
  per-image (`PLATFORM_*_TAG` environment variables), so `--tag`/`--version` is a **global
  override layered on top**, not a replacement for it.
- `--push` is accepted and does nothing. That is deliberate (parity), but it means a caller
  cannot infer push behaviour from the presence of the flag; only the absence of `--no-push`
  tells them.

### Per-repository mapping of removed flags

This is the migration record for the decision, kept from the source topic.

- **platform-foundation** — `--group platform|dq|maas|all` → default scope (no flag) builds the
  **platform** group; `--all` builds platform+dq+maas; `--image` narrows. `--skip-push` →
  `--no-push`. Added `--tag`/`--version` and `--no-cache`. Consumers updated:
  `platform_bootstrap.sh` (was `--group platform` → no scope flag) and the
  `publish_dev_images.sh` doc comment. `publish_dev_images.sh` keeps its **own** `--group`
  (separate tool, out of scope).
- **metadata-foundation** — flipped `PUSH=false` → `PUSH=true`; `--push` no-op, `--no-push`
  opts out; `--tag` → `--tag|--version`. `dev_images.sh` (the Kind-preload wrapper) flipped the
  same way.
- **vantage** — added `--push` no-op, `--tag|--version`, tag-override logic.
- **metadata-as-a-service** — public `--source local|corporate` → `--local`/`--corporate`
  (the internal `build_and_push.sh --source` is kept as an engine contract, not public CLI).
- **service-foundation** — added `--local` (no-op default) and `--corporate` (dies — the
  repository has no corporate profile).
- **dq-made-easy** — `--scope core|repo` + `--all-repo-images` → `--all` (= repo scope);
  default (no flag) = core. `--version` → `--tag|--version`. Added `--push` no-op. Consumers
  updated: `dev_images.sh` (`--all`) and `k8s/deploy.sh` (`--all`). `pull_images.sh` keeps its
  own `--scope` (separate tool). Kept `--source` (dependency resolution, not profile) and
  `--registry`.
- **dq-made-easy-ui** — added the full canonical surface (`--local`/`--corporate`, `--all`,
  `--image`, `--push` no-op, `--tag|--version`); removed the silent `.env.<env>.example`
  fallback (it now dies if the env file is missing).

### Exceptions are filed in the register, not in this ADR

A consumer that does not carry this surface is an **exception**, and exceptions live in
[`ARCHITECTURE_DEVIATIONS_AND_EXCEPTIONS.md`](../ARCHITECTURE_DEVIATIONS_AND_EXCEPTIONS.md).
This ADR is the baseline an exception must cite; it is not the place the exemption is recorded.
An exception that does not cite a real ADR is not approvable — see
[ARCH-EXC-0012](../deviations/ARCH-EXC-0012-pi-dev-agent-build-script-cli-convention-exemption.md).

## Divergences from the source topic — stated, not resolved

This ADR is a **mirror**, and it deliberately does not restate everything the topic carries.
Each divergence below is a place where copying the topic verbatim would have broken a rule this
repository is bound by, or would have duplicated a record that now lives elsewhere.

1. **No repository census.** The source topic states how many repositories are standardised, how
   many carry the script, the line count of two named scripts, and a flag-mention count used to
   distinguish them. None of those figures appear here. The topic itself instructs the reader to
   *"Verify membership by listing the scripts (`*/scripts/build_dev_images.sh`) rather than
   trusting an enumeration here; the set grows."* An ADR that repeated the figures would be a
   census with a longer half-life than its source, because nothing re-verifies an ADR.
   **This ADR states the mechanism; the topic's figures are not carried across.**
2. **The fabricated evidence block is not carried.** The source topic carries a *Correction
   2026-12-30* section recording that one of its own evidence blocks was written as a case-arm
   count (`grep -c "^ *--all)"`) and that **no command in the workspace produces the printed
   line**; it also records that a `cc_`-reference count of zero distinguished nothing, because it
   was zero on both sides. That correction is valuable history and stays **in the topic**. It is
   not an architectural decision and does not belong in an ADR body.
3. **The correction narrative and the superseded paragraph stay in the topic.** An ADR is a
   point-in-time record of a decision, in the `Status` / `Date` / `Context` / `Decision` /
   `Consequences` shape this repository's own ADR convention names. The topic keeps its dated
   amendment history; this file keeps only the current decision and the date it was locked.
4. **The maintainer's `pi-dev-agent` exemption ruling is NOT recorded here.** The source topic
   records it inside the convention. In this repository that ruling has an owner and an
   identifier — it is filed as
   [ARCH-EXC-0012](../deviations/ARCH-EXC-0012-pi-dev-agent-build-script-cli-convention-exemption.md)
   — because a convention that embeds its own exemptions cannot be checked against the register.
   The ADR names the baseline; the register holds the departure. **Anyone reading only this ADR
   must not conclude that the exempted consumer is still inside the convention's scope.**
5. **Verification is stated as a mechanism, not as a result.** The topic reports that the
   adopting scripts passed `bash -n` and a consistency sweep on the day it was written. That was
   true of the day it was written and says nothing about today's tree; it is not reproduced here.

## Related

- [ARCH-EXC-0012: pi-dev-agent Build-Script CLI Convention Exemption](../deviations/ARCH-EXC-0012-pi-dev-agent-build-script-cli-convention-exemption.md)
- Document-store topic `c897d0f80ed84aa09b9adac66276da56` — the source of record.