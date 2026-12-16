## Cluster parameters

Review configured cluster parameters when the assessment includes
operational tuning or restart-sensitive settings. `huge_pages` can be
enabled for PlanetScale Postgres on supported cluster sizes to reduce the
memory and CPU overhead of managing PostgreSQL shared memory.

Recommend parameter changes only when the use case is clear and the
availability impact is accepted. For `huge_pages`, verify the current
cluster size supports it and that the `shared_buffers` combination is
valid; if support cannot be verified from the dashboard or API, mark it
"not assessed" rather than assuming it is available.

Before proposing a parameter change, inspect the branch parameter listing for
`requires_update`; if it is true, plan the required branch maintenance before
the parameter change and state that this requirement is separate from restart
impact. Branch parameter changes can be queued through
`pscale branch resize --parameters <namespace.name=value>`; the
`--parameters` flag is repeatable and can be combined with size or replica
changes in the same request. Use
`pscale branch resize status <database> <branch> --org <org> --format json` to
inspect a queued change and
`pscale branch resize cancel <database> <branch> --org <org> --format json` only
with approval.

Restart-required parameter changes use PlanetScale's rolling restart
process on production clusters: replicas are restarted first, a replica is
promoted, and the former primary is restarted. This minimizes downtime but
still creates a brief unavailability window during switchover, and direct
database connections are terminated. Confirm application retry behavior
before recommending a production restart-required parameter change. When
Terraform is the customer's source of truth, Postgres branch parameters can be
managed there, but parameter changes still require the same approval and
restart impact review as CLI, dashboard, or API changes; keep branch parameter
state aligned with approved dashboard/API changes.

Do not change cluster parameters without approval. Treat restart-required
parameter changes, including `huge_pages`, as availability-affecting
operational changes.

## Extensions

Review enabled and available extensions relevant to safety, observability,
and workload or migration compatibility:

- `pginsights`
- `pg_strict`
- `pg_stat_statements`
- `auto_explain`
- `pg_squeeze`
- `pg_cron`
- `pg_partman_bgw`
- `pg_hint_plan`
- `roaringbitmap`, if compressed bitmap set operations are part of the
  workload or migration requirements
- `tin` (TIN) for PlanetScale Postgres full-text search, when native Postgres
  full-text search with BM25 ranking is a core production workload and search
  relevance and ranked retrieval belong in the database
- Lead, when CI, development, or staging needs the same full-text search
  behavior as TIN without depending on PlanetScale production infrastructure
- TimescaleDB, if time-series features are relevant

Use `pscale branch extensions list <database> <branch>` to list extensions
available on the branch's cluster image before recommending activation.
Recommend extensions only when use case is clear. `auto_explain` is available
for PlanetScale Postgres and can log execution plans for slow queries when
configured with parameters such as `auto_explain.log_min_duration`; recommend
it when slow-query plan capture would materially improve diagnosis and the
logging volume is acceptable. When Terraform is the customer's source of truth,
Postgres supported extensions can be managed there, but extension changes still
require the same approval and restart impact review as CLI, dashboard, or API
changes. Some extension activation paths require dashboard changes and database
restarts; do not enable them without approval.

For Neki configuration profiles, supported extensions such as pgvector can be
managed by name in Terraform or with
`pscale branch config-profile update --extensions=...` while changing related
parameters in the same update. Treat the extension list as replace-on-write:
omit it to leave extensions unchanged, use an empty list or empty flag value to
disable optional extensions, and do not combine the extension-list interface
with direct `shared_preload_libraries` or `session_preload_libraries` settings
in the same configuration.

For search-heavy applications, evaluate whether TIN indexes can replace
ad hoc full-text search patterns that produce high latency, high CPU, or high
rows-read findings. Treat activation and index creation as normal approved
schema/extension work with migration testing and rollback planning.

For TIN search indexes:

- Prefer TIN over Lead for production full-text search. Use Lead only for
  offline and pre-production (CI, development, and staging) test parity; it
  has the same search features as TIN but can become slow once indexed text
  grows beyond a few MB, so do not recommend Lead for production workloads.
- Consider `WITH (stemmer = 'en')` or another supported Snowball language
  when the application expects inflected words to match the same term. The
  setting is per index and optional.
- For ranked searches, keep bounded top-k scans by ordering first by
  `tin.score(ctid)`, then by stable tie-breakers such as a unique `id`.
- To pick up a newer TIN library on an existing cluster, the cluster must be
  updated or restarted onto the new library and each database using TIN must
  run `ALTER EXTENSION tin UPDATE;`.
- If stemming is enabled or changed on a populated index, include `REINDEX`
  in the proposed maintenance plan and state its operational impact.
