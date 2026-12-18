### Query Insights

Review Insights for:

- Slow queries.
- Queries reading too many rows.
- Erroring queries.
- If CLI access is available, gather the same read-only evidence with
  `pscale insights queries`, `pscale insights errors`, and
  `pscale insights anomalies`.
- Individual query executions and fingerprint summaries from
  `pscale insights queries samples/show/summary` when CLI access is the
  available interface.
- Queries with poor index usage.
- Metric trends on query detail pages, using the Insights graph tab or
  query-table sparklines for the metric under investigation: total time, rows
  read or returned, bytes returned, and other available metrics.
- For sharded databases, whether query patterns use relevant vindexes and how
  vindex usage changes after index or routing changes.
- Queries with high bytes received, bytes received per query, or max bytes
  received per query, which can indicate clients sending unusually large
  statements or parameter payloads.
- Tablet time series and keyspace table-storage metrics from
  `pscale metrics tablets` and `pscale metrics keyspace-tables`.
- Unusual query volume.
- Missing SQL comment tags.
- Tag breakdowns when built-in metadata or SQLCommenter tags are present:
  `tag:key:value` filtering in the dashboard, and the `insights/tags` and
  `insights/tags/summaries` API endpoints for programmatic breakdowns.
- CLI tag and sample inspection when automation is using `pscale`:
  `pscale insights tags`, `pscale insights tags show`, `pscale insights
  tags summaries`, and `pscale insights queries samples`. Treat samples as
  sensitive evidence because they include full SQL, duration, and query
  tags.
- Deploy correlation data.

Recommend enabling or improving application query tagging so Insights can attribute queries to app, route, controller, action, job, deployment SHA, and feature.

If the customer exports PlanetScale Prometheus metrics, use
`planetscale_pods_container_status_restarts_total` for container restart
counts and `planetscale_pods_container_last_terminated_reason` for the last
termination reason. Replace alerts or dashboards built on deprecated
`planetscale_pods_container_restarts_total`; that counter can split series
when reason or role labels change and does not expose the first restart as an
increase.

### Prometheus reparent and VTOrc metrics

When Prometheus metrics are available, review primary-change and VTOrc recovery
signals:

- `planetscale_vitess_planned_reparents_total` counts planned primary
  changes, such as maintenance or operator-requested reparents.
- `planetscale_vitess_emergency_reparents_total` counts emergency reparents
  where a replica was promoted to recover from a failed primary.
- Both counters include successes and failures via
  `planetscale_reparent_result`; `planetscale_component` identifies whether
  `vtorc` or `vtctld` ran the reparent.
- For VTOrc recovery counters, `planetscale_vtorc_recovery_type` contains
  recovery names such as `RecoverDeadPrimary`, `ElectNewPrimary`, or
  `FixReplica`; do not filter for older documented placeholder values like
  `planned` or `unplanned`.
- On Vitess 23 and later, `planetscale_vtorc_failed_recoveries_total` and
  `planetscale_vtorc_successful_recoveries_total` include
  `planetscale_keyspace` and `planetscale_shard` labels.
- Use `planetscale_vtorc_detected_problems` with the recovery counters to see
  which problems VTOrc detected and what recovery action followed.

Recommend alerts and runbook checks that distinguish planned maintenance from
emergency primary promotion, correlate failures to keyspace/shard when labels
are present, and avoid stale Prometheus queries that filter
`planetscale_vtorc_recovery_type` as `planned` or `unplanned`.

### Anomalies

Review active and recent anomalies.

Recommend:

- Subscribe `branch.anomaly` webhooks to the team’s alerting or automation system.
- Route anomaly payloads to a triage workflow that drafts an issue or agent task.
- Correlate anomalies with deploy requests, application deploys, and query tags.
- Do not automatically apply schema or code changes from anomaly events; draft a proposal or PR.

### Schema recommendations

Review open schema recommendations.

For each recommendation, capture:

- Source, including whether it came from MCP/API, dashboard, webhook, or
  `pscale insights recommendations`.
- Type: add index, remove redundant index, primary key exhaustion, unused table, legacy charset/collation, or other.
- Affected table and keyspace.
- Supporting query telemetry.
- DDL.
- Expected benefit.
- Risk.
- Test plan.

Recommend implementation path:

- Convert the recommendation into an application migration or PlanetScale branch schema change.
- Confirm the proposed deploy request with the operator before opening it.
- Review generated DDL and shard impact.
- Benchmark or validate on a branch.
- Deploy with safe migrations.
- Monitor Insights and anomaly state after deployment.
- Dismiss a recommendation with `pscale insights recommendations dismiss`
  only when it is stale, intentionally not applicable, or superseded by a
  tracked change. Include the reason and require the same approval as any
  other state-changing recommendation workflow action.

Do not apply recommendations directly.
