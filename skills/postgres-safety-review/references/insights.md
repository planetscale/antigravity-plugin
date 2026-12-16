## Query Insights and pginsights

Review:

- Slow queries.
- High rows-read queries.
- High CPU query patterns (`sort=cpuTime` or `sort=percentCpuTime` on the
  Insights API).
- Metric trends on query detail pages, using the Insights graph tab or
  query-table sparklines for the metric under investigation: CPU or I/O time,
  rows read or returned, block cache hit ratio, bytes returned, and total time.
- Query-pattern time series, table storage, and tag-set metrics from
  `pscale metrics queries`, `pscale metrics tables`, and
  `pscale metrics tags` when CLI access is the available interface.
- High-frequency queries.
- Erroring queries.
- Individual query executions, fingerprint summaries, and Traffic Control
  budgets affecting a fingerprint via
  `pscale insights queries samples/show/summary/traffic-budgets`.
- Active anomalies.
- If CLI access is available, gather the same read-only evidence with
  `pscale insights queries`, `pscale insights errors`, and
  `pscale insights anomalies`.
- Postgres server logs for the relevant incident or assessment window.
- Query tags.
- Whether literal/raw query collection is enabled.

For infrastructure pressure, use the Postgres Metrics dashboard alongside
Query Insights. Instance, storage, and PgBouncer graphs have separate tabs with
shareable URLs; include those links as evidence when a finding depends on CPU,
memory, IOPS, storage growth, connection pool pressure, WAL archival, or
replication lag. When investigating a specific replica or PgBouncer, select it
from the topology diagram so the matching tab and graphs are highlighted before
capturing evidence.

Raw query collection is governed by the `pginsights.raw_queries` cluster
parameter, configured per branch. Inspect branch parameters with
`pscale branch parameters list <database> <branch> --org <org> --format json`
or in the dashboard Extensions tab. The database API object also carries an
`insights_raw_queries` field; when the two differ, the cluster parameter is the
effective collection state. Report the effective state only — never describe
the two surfaces as a contradiction or inconsistency.

Recommend:

- Treat raw query collection as a capability, per
  `../../query-insights-and-tags/SKILL.md`: when pattern-level data cannot
  isolate a pathological invocation, raw collection is the mechanism that
  can. Where the customer's data-handling requirements constrain it,
  scoped enablement (incident windows, defined retention) and leaving
  collection disabled are both valid outcomes; record the rationale.
- Use tags for attribution and raw collection for invocation-level
  drill-down; they are complementary instruments.
- Use deploy SHA and route/job tags to correlate regressions with application deploys.
- Interpret the dashboard CPU/memory graph's Memory % as excluding
  reclaimable cache such as page cache. Use the detailed Memory panel, OOM
  events, and Prometheus memory metrics when cache-inclusive pressure matters.
- If the customer exports PlanetScale Prometheus metrics, use
  `planetscale_pods_container_status_restarts_total` for container restart
  counts and `planetscale_pods_container_last_terminated_reason` for the
  last termination reason. Replace alerts or dashboards built on deprecated
  `planetscale_pods_container_restarts_total`; that counter can split
  series when reason or role labels change and does not expose the first
  restart as an increase.

Use `get_postgres_logs` through MCP when Postgres behavior needs
server-log evidence. Start with the smallest useful window and filter by log
level, server role, pod, or LogsQL query before broadening. Logs are
diagnostic evidence for errors, warnings, checkpoint activity, restarts, and
role-specific symptoms; treat raw log lines as sensitive operational context
and summarize only the facts needed for the report.
