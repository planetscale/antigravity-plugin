## Connections, pooling, and network safety

Check:

- Whether app uses direct port 5432 or PgBouncer port 6432.
- Whether read-heavy, analytical, agent, or regional workloads target
  primary-cluster replicas or named dedicated read replicas instead of the
  primary when they do not require read-your-writes semantics.
- Whether read-only jobs use generic replica routing (`|replica`) or a
  specific stable replica token (`|r-...`) in the Postgres username.
- Whether connection pool size matches runtime and deployment model.
- Whether serverless or edge environments can create connection storms.
- Dedicated PgBouncer topology from `pscale pgbouncer list/show`: target
  (`primary`, `replica`, or affinity mode), size, replica count (including
  any per-availability-zone counts), and current resize state.
- Whether dedicated PgBouncers are dashboard-managed or Terraform-managed,
  and whether the configured size, target, replica count, and parameter
  overrides match the workload.
- Whether per-zone PgBouncer counts (`replicas_per_zone`, Beta in the API)
  match where client connections actually arrive: zones receiving most
  connections may need more PgBouncers, while uneven counts can leave a zone
  under-pooled if traffic shifts there during a failover or zone outage.
- Whether dedicated replica PgBouncers target primary, replica, or
  replica-with-availability-zone-affinity, and whether affinity still matches
  the application's locality and failover requirements.
- Live connection/session pressure through MCP
  `list_branch_live_connections` or `pscale branch connections top`,
  including blockers and idle-in-transaction sessions when diagnosing active
  incidents.
- Live sessions in the dashboard Connections page when a human or browser
  workflow is already part of the assessment, especially blocked-query details.
- Live database-health checks through read-only `pscale inspect` diagnostics:
  `inspect all` for a combined report, or individual checks for locks,
  long-running queries, table/index size, unused or redundant indexes, bloat,
  vacuum stats, and replication slots. Capture findings as evidence; do not
  cancel sessions, vacuum, reindex, or otherwise mutate without approval.
- PgBouncer connection and pool pressure in the Metrics dashboard's PgBouncer
  tabs, especially waiting client connections and server-pool saturation.
- Whether private connectivity is configured.
- Whether IP restrictions are configured, via
  `pscale database ip-restriction list/show` or the database-level API,
  including descriptions and role/schema scoping.
- Whether hosted MCP query access is expected; if so, all four MCP egress
  addresses must be allowlisted as `/32` CIDRs:
  `104.28.1.231`, `104.28.1.232`, `104.28.1.233`, and `104.28.1.234`.
- Whether public access remains available unexpectedly.
- Whether high public network egress email notifications reach the operators
  responsible for cost and traffic-anomaly review.
- Authentication-attempt patterns when investigating login failures or
  unexpected access, using `pscale audit-log auth-attempts download` only
  after the operator approves the time window, filters, storage path, and
  handling of client IPs and credential identifiers.

Recommend:

- Use PgBouncer for high-churn application connections where transaction-pooling limitations are acceptable.
- Use direct connections for session-dependent features that PgBouncer transaction mode cannot support.
- Use dedicated PgBouncers when branch-level pooling needs explicit sizing,
  primary/replica targeting, or replica availability-zone affinity. Create,
  resize, cancel resize, or delete them only through an approved change plan.
- If Terraform is the customer's source of truth, manage dedicated Postgres
  PgBouncers with `planetscale_postgres_bouncer` so size, target (`primary`,
  `replica`, or `replica_az_affinity`), replica count, and parameter overrides
  are reviewed as infrastructure code and drift is detected.
- When most connections arrive in one availability zone, consider adding
  dedicated PgBouncers only in that zone (dashboard, or `replicas_per_zone`
  (Beta) in the API) instead of scaling every zone. Keep enough PgBouncers in
  other zones to absorb traffic during zone failures, and treat per-zone count
  changes as pooling changes that need an approved change plan.
- For dedicated replica PgBouncers, enable or disable connection availability
  zone affinity deliberately: it can now be switched after creation, but it
  changes connection routing behavior and should be reviewed like other pooling
  or replica-target changes.
- Use read-only connection targets for read-heavy workloads that can tolerate
  stale reads; do not route read-after-write paths, migrations, or operational
  verification queries to replicas.
- Use stable replica tokens only when a reporting job, backfill, or diagnostic
  needs the same replica across maintenance or resize. Make callers retry:
  token connections do not fall back to another replica, and if the replica is
  promoted they connect to the new primary.
- Use provider-specific private connectivity where PlanetScale supports it
  for the database's cloud provider and deployment, such as AWS PrivateLink,
  GCP Private Service Connect, or Neki VPC peering. For Azure-hosted Postgres
  databases, verify the current PlanetScale docs or support guidance before
  recommending a private connectivity mechanism.
- For Neki VPC peering, document client DNS behavior: use the provided
  private hostnames, respect DNS TTLs, configure fallback from per-zone
  hostnames, and remember that peering does not disable the public endpoint.
- Be explicit that private connectivity does not automatically block public access; IP restrictions or equivalent controls are required for private-only posture.
- Use IP restrictions to reduce public exposure.
- Add descriptions to IP restriction rules so owners can understand the
  intended workload, source network, and review context. Use role/schema
  scoped rules when different application roles or schemas need different
  network posture; leave role/schema empty only when the CIDR policy is
  intentionally global.
- Treat IP-restriction create/update/delete commands as network access changes
  that can interrupt applications and must name the CIDRs, role scope, and
  rollback entry.
- For Postgres databases that use IP restrictions and need hosted MCP query
  access, add every hosted MCP egress address above; partial allowlisting can
  cause intermittent or complete MCP query failures.
- Use public egress notifications as an investigation trigger, then correlate
  with Insights `egressBytes`, application deploys, workload changes, and
  network posture before recommending traffic or connectivity changes.

Do not change network restrictions, PgBouncer targets, PgBouncer affinity, or
per-zone PgBouncer counts without approval. Network and pooling changes can break application
connectivity or shift traffic unexpectedly. Do not cancel running queries or
terminate connections from the dashboard without explicit approval for the
named branch/session; those actions can interrupt application work.

Do not export or share raw authentication-attempt reports without approval.
Summaries should aggregate by outcome, branch, connection path, and approved
time window unless specific client IPs or usernames are required for the
investigation.

## Dedicated read replicas

For production Postgres branches, check:

- Dedicated read replica inventory: name, state, region, cloud provider,
  replica count, cluster size, storage settings, supported Postgres
  parameters, private host/service metadata, and recent change history.
- Whether each dedicated read replica is in the same cloud provider as the
  primary branch; replicas may be in the primary region or another region from
  that provider, but not a different cloud.
- Whether clients connect through the named dedicated read replica target. The
  host and username differ from the primary cluster, and generated usernames
  end in `|replica` for that selected replica cluster.
- Whether workloads using the replica tolerate asynchronous replication lag and
  temporarily stale results. Dedicated read replicas reject `INSERT`,
  `UPDATE`, `DELETE`, and other writes.
- Whether replica-specific parameters are set at or above corresponding
  primary-cluster values, and whether restart impact is acceptable before a
  parameter change.
- Whether cross-region dedicated read replica traffic and per-instance storage
  costs are understood.
- Whether Prometheus dashboards distinguish dedicated replica metrics with
  `planetscale_database_branch_id` for the replica and
  `planetscale_upstream_database_branch_id` for the parent branch.

Recommend:

- Use dedicated read replicas when primary-cluster replicas are not enough to
  isolate sustained read-heavy, analytical, agent, reporting, or regional read
  traffic from the primary cluster.
- Prefer Terraform management with `planetscale_postgres_read_only_replica`
  when Terraform is the customer's source of truth.
- Keep connection strings and service discovery explicit about which workloads
  target the primary, primary-cluster replicas, or named dedicated read
  replicas.
- Monitor replication lag and stale-read tolerance as part of the rollout plan.

Do not create, update, resize, change storage for, change parameters for, or
delete a dedicated read replica without approval. Deleting one is irreversible
and stops its connection endpoint.
