# ARCH-EXC-0012: pi-dev-agent Build-Script CLI Convention Exemption

**Status**: Proposed
**Category**: operational
**Owner**: UNASSIGNED — see *Open fields* below
**First recorded**: 2026-12-30 (date of the maintainer's ruling)
**Last reviewed**: 2026-12-30
**Next review date**: 2027-03-30 — **set by this migration, not by the grant**
**Target closure date**: `none` — **no closure condition is recorded in the source of record**
**Risk level**: not assessed — see *Open fields* below
**Impact level**: not assessed — see *Open fields* below
**Governing baseline**: [ADR-042: Build-Script CLI Convention (`scripts/build_dev_images.sh`)](../adr/ADR-042-build-script-cli-convention.md)

> **This entry is filed `proposed`, not `approved`.** The register's own rules make an ownerless,
> undated or unreviewed exception invalid, and its stated requirement set includes a risk
> assessment. This entry has none of those three, and its factual premise moved after the ruling
> (see *Premise change*). Filing it `approved` would put an unassessed and partly-stale record in
> the approved section. **The maintainer owns the three open fields.**

## Affected Surface

`pi-dev-agent/scripts/build_dev_images.sh` — the repository's development-image build entry point,
specifically its command-line surface and its push/registry behaviour.

## Summary

The maintainer ruled that `pi-dev-agent` is exempt from the shared build-script CLI convention.
This entry records that exemption against the ADR that states the convention, so the exemption has
an identifier, an owner slot and a review date rather than living only in a document-store topic
that also carries the convention itself.

## Rationale

The convention is a standardisation of repositories that adopted it. `pi-dev-agent` was never
part of the standardised set. Document-store topic `c897d0f80ed84aa09b9adac66276da56` records the
ruling verbatim:

> *"exempt pi-dev-agent from the build-script convention."* — the maintainer, 2026-12-30

That topic is also the topic that **states the convention**, which is the structural reason this
entry exists separately: a convention that embeds its own exemptions cannot be checked against the
register, because the register is the thing that is supposed to list them.

## Premise change — measured after the ruling

**The factual basis of the exemption no longer describes the working tree.** The ruling was made
against a script whose committed form carries none of the convention's flags. Measured on
2026-12-30, against the same repository:

```
$ git show HEAD:scripts/build_dev_images.sh | wc -l          → 223
$ wc -l < scripts/build_dev_images.sh                        → 558
$ git diff --stat -- scripts/build_dev_images.sh
 scripts/build_dev_images.sh | 403 insertions(+), 68 deletions(-)

flag            at HEAD   in working tree
--all                 0              10
--image               0              18
--no-push             0               4
--push                0               4
--no-cache            0               0
cc_ references        0              11
```

The working-tree script sources `canonical/lib/args.sh` and `canonical/lib/registry_class.sh` and
derives the registry prefix through `cc_registry_class_prefix`. `bash -n` passes on it.

Two readings are available and **this entry chooses neither**:

- the working tree is in-flight work that has not been committed or ruled on, in which case the
  exemption still stands and the entry is correct as written;
- the maintainer has begun adopting the convention, in which case the exemption is narrower than it
  reads, and possibly spent.

The file's mtime is 2026-12-30 19:14 UTC, inside this migration's window, and the repository
carries other uncommitted work that is not this migration's. **This entry does not resolve it and
must not be read as having done so.** Anyone approving this entry should settle which reading
applies first.

## Risk Details

Not assessed. An unassessed entry is recorded here rather than given an invented rating, because a
risk level written by the person migrating the record is not a risk assessment — it is a guess with
the register's formatting.

## Impact Details

Not assessed, for the same reason. The measurable extent of the non-compliance is the flag surface
diff above; whether that has user, operator or delivery consequences is not established from here.

## Compensating Controls

What still holds in place of the departed rule, as measured on 2026-12-30 in the working tree:

- **The registry prefix is derived through canonical**, via `cc_registry_class_prefix` from
  `canonical/lib/registry_class.sh`, with no repository-local fallback visible in the script.
- **Class vocabulary comes from canonical's parser**, `canonical/lib/args.sh`, rather than a
  repository-local list.
- **`--no-cache` is the one canonical flag with zero mentions in both HEAD and the working tree**,
  so it is the clearest surviving measure of the divergence.

The convention's own enforcement status is **stated rather than assumed**: no gate distinguishes an
approved exemption from drift. The canonical CLI scan reports flags that are documented but
unparsed and flags that are retired; it does not demand that a script carry a flag surface, so it
would neither notice this repository adopting the convention nor notice a different one silently
skipping it. **An unenforced register entry is weaker than no entry**, and this one says so instead
of implying a check that never runs.

## Validation and Evidence

- [ADR-042: Build-Script CLI Convention](../adr/ADR-042-build-script-cli-convention.md) — the
  governing baseline this entry cites.
- Document-store topic `c897d0f80ed84aa09b9adac66276da56`, collection `platform-foundation` —
  carries the ruling and the convention.
- The measurements in *Premise change* and *Compensating Controls*, all run against
  `pi-dev-agent` on 2026-12-30. Reproduce with `git show HEAD:scripts/build_dev_images.sh` and the
  same `grep -c` against the working-tree copy.

## Exit Criteria

The entry closes when the maintainer either confirms the exemption against the current script or
withdraws it. It cannot close on a date alone, because the premise under it has changed.

## Open fields — the maintainer must supply these

| Field | Why it is open |
|---|---|
| **Owner** | The ruling names no owner. The register's rules make an ownerless entry invalid, so this entry is `proposed` rather than `approved`. |
| **Risk level / Impact level** | Not assessed by the grant. See *Risk Details*. |
| **Next review date** | `2027-03-30` was set by this migration to satisfy the schema. **It is not a date the maintainer granted.** |
| **Target closure date** | Recorded as `none` because no closure condition appears in the source of record. If the maintainer's position is that the repository will never carry the convention, say so here in terms; an empty `none` is not a reason. |
| **Which reading of *Premise change* applies** | Determines whether this exemption is still about the same script. |