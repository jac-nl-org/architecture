# ADR-038: Replace PySpark with lightweight Python libraries for data file generation

**Status:** Accepted
**Date:** 2026-08-27
**Deciders:** Jac. Beekers

## Context

The `dq-engine` Docker image embeds PySpark and its transitive JAR dependencies (~1.85 GB) to support:

1. **Delivery object seeding** (`scripts/seed_delivery_objects.py`) — generates synthetic data files in various formats (parquet, csv, json, avro, delta, iceberg) and uploads them to AIStor.
2. **DQ rule evaluation** (Spark-based expectations) — runs PySpark jobs against live data.

The seeding use case is the primary driver of the image size problem:

- Building the engine image requires installing a JDK at build time (not present in the Python base image).
- The warmup step downloads Spark/Hadoop/Delta/Iceberg JARs from Maven, which is prohibited in the cluster runtime (no public egress).
- The resulting image is ~2 GB, making pulls slow and Kind cluster memory pressure high.
- Any change to `scripts/` previously triggered engine image rebuilds (now fixed, but the root issue remains: the image is over-provisioned for a file-generation task).

PySpark is the wrong tool for **synthetic file generation**. It brings a JVM, a distributed computing framework, and hundreds of MB of JARs to solve "write N rows to a parquet file."

## Decision

For **data file generation** (seeding, test fixtures, synthetic evidence), we use lightweight Python libraries that produce format-compatible output without a JVM:

| Format | Library | Notes |
|--------|---------|-------|
| Parquet | `pyarrow` | C++ backend, no Java. Produces standard parquet readable by Spark/Trino/DuckDB. |
| CSV | Python `csv` module | No external dependency. |
| JSON | Python `json` module | No external dependency. |
| Avro | `fastavro` | Pure Python, schema-based. Produces standard Avro files. |
| Delta Lake | `deltalake` (delta-rs) | Rust-based Python bindings. Writes `_delta_log/` + parquet. Fully compatible with Spark/Trino Delta readers. |
| Iceberg | `pyiceberg` | Python client. Writes Iceberg metadata + parquet. (Lower priority; may defer.) |

**PySpark remains** for its legitimate use case: running DQ rule evaluations (Spark-based expectations) against live data at scale. The engine image will still need Spark for that purpose, but the **seed script will not depend on it**.

### Implementation approach

1. Rewrite `scripts/seed_delivery_objects.py` to use `pyarrow`/`deltalake`/`fastavro` instead of PySpark.
2. Move the seed script out of the `dq-engine` image into a **dedicated lightweight seed image** (Python + boto3 + pyarrow + deltalake + fastavro, ~200 MB).
3. The `dq-engine` image continues to carry PySpark for rule evaluation, but the seed no longer triggers its build-time warmup requirement.
4. Remove the JDK install and Spark JAR warmup from the seed path entirely.

### What we do NOT do

- We do **not** use `pandas` — it pulls in NumPy and has a larger footprint than `pyarrow` for our use case. `pyarrow` tables are sufficient for row-generation and file-writing.
- We do **not** remove PySpark from the engine image entirely — it's still needed for live DQ rule evaluation.
- We do **not** change the output format — files must remain byte-compatible with what Trino/Spark expect (parquet is parquet, delta log is delta log).

## Consequences

### Positive

- Seed image is ~200 MB instead of ~2 GB (10x smaller).
- No JDK required for seeding.
- No Maven downloads at build or runtime.
- Faster builds (no Spark JAR warmup step).
- Seed script can run in a minimal container without JVM memory overhead.
- Eliminates the `SKIP_SPARK_WARMUP` complexity from the build pipeline.

### Negative

- One more Python dependency set to maintain (`pyarrow`, `deltalake`, `fastavro`).
- Iceberg support via `pyiceberg` is less mature than the Spark path; may need to defer or use a simplified approach.
- The seed script rewrite is non-trivial (~500 lines of Spark DataFrame code → pyarrow Table code).

### Risks

- **Format compatibility:** `pyarrow` parquet and `deltalake` delta files must be verified readable by Trino and Spark downstream. Mitigation: add a validation step that reads back the generated files.
- **Schema fidelity:** The current script derives column types from the attribute catalog. The rewrite must preserve the same type mappings.

## References

- [delta-rs / deltalake Python](https://github.com/delta-io/delta-rs)
- [pyarrow documentation](https://arrow.apache.org/docs/python/)
- [fastavro documentation](https://fastavro.readthedocs.io/)
- [pyiceberg documentation](https://pyiceberg.apache.org/)
- ADR-034: Engine-neutral exception fact contract family and storage authority
