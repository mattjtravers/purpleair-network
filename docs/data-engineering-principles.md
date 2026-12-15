## 1. The 12-Factor Data Pipeline Adaptation

1. **Pipelines as Code.** Store all transformation logic, schemas, orchestration and infrastructure (AWS SAM templates, GitHub Actions workflows) in version control (Git) rather than relying on manual console or UI clicks.

2. **Explicit Dependencies.** Pin exact versions of libraries, connectors and container images (via `uv.lock`) so pipelines run identically across environments.

3. **Externalized Configuration.** Keep environment variables, endpoints and credentials (including the PurpleAir API key) out of pipeline code. Secrets live in AWS Secrets Manager or GitHub secrets, never in the repository.

4. **Decoupled Storage and Compute.** Treat storage (the S3 archive) and compute (GitHub Actions runners, Lambda) as independent, attached resources. Any compute step can be rerun or replaced without touching stored data.

5. **Strict Build, Release, Run Separation.** Automate linting, testing and packaging in CI before anything is deployed or scheduled. Nothing runs in production that has not passed CI.

6. **Stateless, Idempotent Tasks.** Running a pipeline task multiple times with the same input produces exactly the same output without duplicating data. Writes are keyed and overwrite-safe (for example, one partition per sensor-day).

7. **Modular, Composable Stages.** Break workflows into isolated stages (ingestion, validation, health metrics, classification, publication) connected by explicit, validated contracts.

8. **Horizontal Concurrency (when needed).** Partition data so work could be spread across workers if scale requires it, but do not build distributed infrastructure the current regional workload does not need. Prefer simple single-process code until measured load says otherwise.

9. **Disposability & Fast Recovery.** Tasks start quickly, fail fast on bad inputs with named errors, and checkpoint progress so retries are cheap and safe.

10. **Dev/Prod Parity.** Keep development and production architectures the same, testing against representative samples of real archived data rather than synthetic stand-ins where practical.

11. **Observability & Lineage.** Emit structured (JSON) logs and row-level metrics, record which inputs and code version produced each output, and alarm on failures. Never bury errors in local files or swallow them silently.

12. **Automated Quality Gates & Admin Tasks.** Enforce schema and freshness checks at ingestion. Run backfills, re-processing and migrations as reproducible, scripted jobs, never as manual one-offs.

---

## 2. Core Data-Specific Pillars

- **Data Contracts (inputs and outputs).** Enforce explicit agreements on schemas, types and SLAs at both ends of the pipeline.
  - *Inputs:* validate PurpleAir and AirNow data against declared schemas at ingestion.
  - *Outputs:* the published flag feed is a contract with downstream researchers and agencies. It has a versioned schema (`v1`, `v2`…), a changelog, documented flag definitions and a stated freshness SLA. Breaking changes require a new version; old versions remain available.

- **Immutability of Raw Data.** Preserve raw ingested data untouched in the archive (the landing layer), so every downstream result can always be rebuilt. Failing values are flagged, never dropped.

- **Deterministic Reproducibility (as-of).** Re-running a historical time window yields identical results, even with late-arriving data. Reproducibility has two meanings and both must be supported:
  - *As published:* "What did we publish for this window on a given processing date?" First-issued outputs are retained and never overwritten.
  - *As recomputed:* "What would the current method produce for this window now?" Revised outputs are stored separately, labeled with method version and processing date.

- **Archive First, Recompute from the Archive.** PurpleAir API calls cost points. Fetch each piece of source data once, archive it, and derive everything (including reruns, backfills and new metrics) from the archive. Retries and reprocessing must never trigger redundant external API calls.

- **License-Aware Publication.** Publish only derived products (health metrics and flags keyed by `sensor_index`), not raw PurpleAir readings, consistent with PurpleAir's terms of service and attribution requirements ("Powered by PurpleAir").