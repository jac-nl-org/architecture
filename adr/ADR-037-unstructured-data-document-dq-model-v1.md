# ADR-037: Unstructured Data (Documents) DQ Model — v1 Dimensions and Check Types

**Status:** Accepted
**Date:** 2026-11-04
**Deciders:** Jac. Beekers

## Context

The platform's data-quality checks ("rules") are modeled around **structured** data: a rule carries a `checkType`, `checkTypeParams`, and a free-string `dimension`, with the check-type→dimension relationship captured in `CHECK_TYPE_DIMENSIONS` (`dq-api/fastapi/app/application/services/natural_language_rule_drafting.py`). The current dimension set is Uniqueness, Completeness, Validity, and Timeliness.

We want to let users define DQ checks on **unstructured data** — specifically documents (PDF, Word/DOCX). There is currently no notion of a data-asset *modality* (structured vs unstructured), no document-specific check types, and no dimension that captures whether an AI agent/solution can actually read the content.

This ADR fixes the **v1 scope** so the backend APIs and the UI form have a single, agreed source of truth for which dimensions apply to documents, which check types are allowed, and what is explicitly out of scope. It is the design basis for:
- representing an unstructured modality on data assets/rules (backend),
- creating/updating rules that target documents (backend),
- a capability endpoint exposing the allowed/required checks+dimensions per modality (backend),
- the UI rule form constrained by that capability (frontend).

## Decision

### 1. Modality in scope for v1

A single unstructured modality is introduced: **`unstructured_text`**, covering documents — **PDF** and **Word/DOCX**. Audio, image, and video are explicitly deferred to a later phase.

### 2. Dimensions that apply to documents (all REQUIRED in v1)

| Dimension | Meaning for a document | Example | Check type(s) |
|-----------|------------------------|---------|---------------|
| **Readability** *(new)* | The extent to which an AI agent/solution can read and extract meaning from the document — text extractability, OCR quality for scanned/image-based PDFs, character-set/encoding validity, structural parseability. | A scanned PDF with poor OCR yields a low readability score. | `READABILITY` (new) |
| **Uniqueness** | A document may carry an ID attribute that must be unique across the asset. | Document / reference IDs are not duplicated. | `UNIQUENESS` |
| **Completeness** | Required attributes must have a value. | An ID or date field is present and non-empty. | `PRESENT` |
| **Validity** | An attribute's value conforms to its expected format/range. | A birth-date in the document is a valid, well-formed date. | `REGEX`, `RANGE` (incl. date validation) |
| **Timeliness** | Time-sensitive attributes are current where required. | A mortgage contract's date must be recent/current. | `FRESHNESS` |

### 3. The new READABILITY dimension

Readability is a dimension specific to unstructured data and does not exist in the structured set. It measures how readable the document is **to an AI agent/solution**, not to a human.

- **Output:** a score expressed as a percentage (0–100%).
- **Check semantics:** the **user supplies** the expected/minimum percentage (`minPercent`, 0..100) and the check validates the computed readability against it.
- **Mapping:** add `READABILITY -> "Readability"` to `CHECK_TYPE_DIMENSIONS`.

### 4. Allowed check types + parameters (v1)

| Check type | Parameters | Dimension |
|-----------|------------|-----------|
| `READABILITY` | `{ minPercent: number 0..100 }` | Readability |
| `UNIQUENESS` | `{ attributes: [idField] }` | Uniqueness |
| `PRESENT` | `{ attribute, blockedValues? }` | Completeness |
| `REGEX` / `RANGE` | `{ attribute, pattern \| min/max }` | Validity |
| `FRESHNESS` | `{ attribute, maxDaysOld, anchor }` | Timeliness |

Where a structured check type already exists (`UNIQUENESS`, `PRESENT`, `REGEX`, `RANGE`, `FRESHNESS`) it is reused; only `READABILITY` is new. `RANGE` requires **both** `minValue` and `maxValue`: single-bound comparisons (e.g. `> 100`) are intentionally not modeled by this check type, as other check types already support such expressions.

### 5. What we do NOT do in v1

- **PII detection** — explicitly deferred (not in scope).
- Language / toxicity checks.
- Audio, image, and video modalities.

## Consequences

### Positive

- A single, explicit source of truth for document DQ that both backend and UI consume, preventing drift between the two repos.
- Reuses existing check types wherever possible; only one new check type (`READABILITY`) is introduced, keeping the change surface small.
- The Readability dimension directly answers "can an AI agent read this?", which is the core value of unstructured-data DQ.

### Negative

- `CHECK_TYPE_DIMENSIONS` and any modality-scoped registry must be kept in sync with the UI's check-type/dimension types; a second source of truth (frontend) will mirror these values.
- Readability scoring for scanned/image-based PDFs implies OCR capability, which is heavier than pure text extraction and may constrain performance or require an external service.

### Risks

- The readability algorithm/score definition is not fixed by this ADR; it must be specified before the `READABILITY` check type can be implemented deterministically (see References / follow-up work).
- Reusing structured check types on document *attributes* assumes documents expose extractable attributes (e.g., an ID or date field); attribute extraction quality affects Uniqueness/Completeness/Validity/Timeliness results.

## Implementation Notes

- Extend `CHECK_TYPE_DIMENSIONS` and add a modality-scoped allowed/required registry in `dq-api/fastapi/app/application/services/`.
- The same tables are recorded in `docs/specs/unstructured-dq-v1.md` — the shared reference for backend and UI (registry remains authoritative; keep both in sync).

## References

- `docs/specs/unstructured-dq-v1.md` — v1 spec: modalities, dimensions, allowed check types + parameters, capability endpoint shape, validation error codes.
- WeKan board "Metadata Management", card `[Spec] Unstructured-data DQ model — text/documents (v1)` (`nN3vJSkq5fWXE85fb`).
- `dq-api/fastapi/app/application/services/natural_language_rule_drafting.py` (`CHECK_TYPE_DIMENSIONS`, `SUPPORTED_CHECK_TYPES`).
- ADR-038 (lightweight Python libraries for data file generation) — relevant to the document seed/test-fixture tooling that will exercise this model.
