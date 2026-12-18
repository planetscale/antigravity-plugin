### Postgres Traffic Control

For Postgres only, record:

- Existing budgets and rules.
- Budget inventory source: CLI budget list, optionally filtered by
  fingerprint, or the verified API path.
- Budget modes: off, warn, enforce.
- Limits: rate, capacity, burst, concurrency, warning threshold.
- Rules by fingerprint, keyspace, query kind, or tags.
- Whether tag rules match missing or empty values for required tags.
- Whether rules are tied to meaningful SQLCommenter tags.
- Whether any production budget is in enforce mode.

### Postgres safety

For Postgres only, record:

- Application role usage.
- Whether apps use the default role.
- Default role evidence from `pscale role default` when CLI access is
  available.
- Whether app roles are least-privilege.
- Whether any roles have the `REPLICATION` attribute, and whether each one is
  tied to an approved logical replication or CDC workflow.
- Whether dedicated read replicas exist for read-heavy, analytical, or
  regional workloads; which application connection targets use them; and
  whether those workloads tolerate asynchronous replication lag.
- Whether pg_strict is enabled for application roles.
- Current Postgres branch parameters that materially affect safety,
  observability, or pooling, including whether proposed changes require a
  restart.
- Whether logical replication slots exist, which external consumers use them,
  and whether slots that must survive switchovers and failovers have failover
  support enabled. Do not expect or recommend `patroni.slots`; logical slots
  are detected automatically.
- Whether PgBouncer is used for appropriate workloads.
- Whether dedicated PgBouncers are managed in Terraform, including size,
  target, replica count, and parameter overrides when present.
- Whether dedicated PgBouncer counts per availability zone
  (`replicas_per_zone`, Beta in the API) match where client connections arrive,
  without leaving any zone too thin to absorb failover traffic.
- Whether dedicated replica PgBouncers use availability-zone affinity when the
  application's locality and failover requirements justify it.
- Whether Postgres logs show relevant ERROR/WARNING entries, checkpoint
  activity, restarts, or role-specific symptoms during the incident window.
- Whether live connections show blockers, idle-in-transaction sessions, or
  connection saturation during an active incident.
- Postgres Metrics dashboard evidence for instance, storage, and PgBouncer
  pressure; use the tab-specific shareable URLs when available.
- Whether private connectivity and IP restrictions are configured,
  including IP restriction descriptions and any role/schema scoping.
- Whether backup retention and PITR meet the customer’s recovery expectations.
- Whether the team has rehearsed or documented primary switchovers for
  planned work and failover-tolerance validation.
- The weekly maintenance window, any pending restart-requiring maintenance,
  notice/deadline state, and whether the schedule has been rescheduled.
- The **Failover strategy** parameter (`manual` or default) and whether a
  planned-maintenance switchover is pending operator action.
- Current storage configuration: minimum storage, maximum storage,
  autoscaling state, IOPS, throughput, and whether Terraform or another
  infrastructure-as-code source owns those settings.
- Whether the database is on the current patched platform minor version. As of
  2026-11-13, new PlanetScale Postgres databases use 17.12 or 18.7, and Neki
  runs Postgres 18.7; existing databases receive platform security minor
  upgrades through maintenance.

### Parameters and infrastructure as code

For Postgres and Neki, record:

- Whether Postgres branch parameters are managed in the dashboard, CLI/API, or
  Terraform.
- Whether Neki configuration profile, admin, sidecar, or router parameters are
  managed in the dashboard, CLI/API, or Terraform.
- Which cluster or configuration-profile parameters are manually
  configured instead of default-owned.
- Whether Terraform or another IaC system is the source of truth for
  those parameters.
- Whether any Postgres branch or Neki parameter reports `requires_update`.
- Which configured or recommended parameters require a restart.
- For `huge_pages`, whether it is available for the current cluster size
  or Neki configuration profile and whether the `shared_buffers`
  combination is valid. If this cannot be verified from the dashboard,
  API, or IaC, mark it "not assessed" rather than assuming availability.
- Any pending parameter changes shown by the dashboard/API changes view.
- For Terraform-managed Neki routers, whether the configuration declares the
  complete intended parameter map, because omitted configurable parameters reset
  to defaults.
- Terraform provider version when Postgres bouncers or Neki router parameters
  are in scope.

### Neki topology and sizing

For Neki only, record:

- Shards and configuration-profile assignment.
- Configuration-profile size, storage type, storage capacity, and whether the
  profile uses network-attached storage or Metal.
- For AWS Metal profiles using M-10 through M-160, the separately selected
  fixed storage capacity. That capacity does not autoscale; additional storage
  requires choosing a larger storage option or larger size.
- Admin-service size and router size.
- Production failover replica count separately from read-only replica count.
- Read-only replica count per shard, which can be 0 to 8. Read-only replicas
  serve the `rdonly` target, reject writes, never become primary, do not
  acknowledge commits, and do not add write durability or failover capacity.
- Whether analytics, reports, exports, batch jobs, BI tools, or agents use the
  `rdonly` target through the Connect-page query target, connection option
  `-c __neki.target=RDONLY`, `PGOPTIONS`, or `SET __neki.target = 'rdonly'`
  before a transaction.
- Whether the application retries read connections and queries sent to
  `rdonly`, because those queries fail rather than falling back when no
  eligible read-only replica exists for a destination shard.
- Restore expectations: backup restores do not copy the read-only replica
  count, so restored branches start with no read-only replicas.

### Neki query planning

For Neki only, record:

- Whether problematic multi-join queries have been compared with the `fast`
  and `deep` planners using `EXPLAIN`.
- Whether `__neki.planner` is set in connection strings, session settings,
  database defaults, or role defaults.
- Whether shard statistics and relevant indexes are current enough for the
  selected planner to make useful cost decisions.

### Neki safety

For Neki only, record:

- Platform Preview status and any documented preview limitations that intersect
  the workload, import plan, schema, or operating model.
- Shard count, shard placement, router groups, and high-availability topology.
- Shard keys, reference tables, global secondary indexes, and whether data
  placement matches the application's query and transaction shape.
- Whether queries and transactions include shard-key predicates where needed.
- Whether cross-shard transactions appear in application-critical flows.
- Whether schema changes use managed DDL for large or busy tables and whether
  workflow status, completion, cancellation, and cleanup are tracked.
- Whether native DDL workflows include a router schema-visibility wait step
  using the emitted `__neki.wait_for_ddl(...)` call before dependent SQL.
- Whether backup and PITR coverage accounts for every managed shard and recent
  shard-set changes.
- Whether read-only workloads route to replicas and whether private
  connectivity is configured where required.
- Whether live router sessions show active connection pressure, long-running
  queries, idle-in-transaction sessions, or incomplete router coverage during
  an active incident.
- Whether the evidence came from the dashboard Connections page or
  `pscale branch connections show/top`.
- That Connections covers client sessions on routers only, not the
  connections from routers to each shard's Postgres instances.

### Vitess safety

For Vitess only, record:

- Safe migrations state.
- Deploy request workflow.
- Admin approval requirement.
- Gated deployment usage.
- Database-level migration throttler default and any active per-request
  throttler overrides.
- Upcoming and recent Vitess maintenance windows.
- Aggressive cutover posture: database default and any open deploy requests
  opted into aggressive cutover.
- Schema revert availability.
- Branch and keyspace topology.
- VTGate size, count, autoscaling, max count, and target CPU configuration.
- Whether Vitess keyspace, VTGate, or safe-migration settings are managed by
  Terraform.
- Whether Terraform manages `planetscale_vitess_branch` VTGate parameters or
  `planetscale_vitess_keyspace` VTTablet/MySQL parameters.
- Per-keyspace tablet throttler state and replication-lag threshold.
- Keyspace rollout concurrency settings when exposed.
- Keyspace parameter overrides and in-progress parameter changes.
- External keyspaces attached to production branches, including source host
  category, SSL mode, and whether source credential handling is documented.
- Active or recent MoveTables workflows, including source keyspace, target
  keyspace, workflow state, table scope, copy progress, traffic-serving
  state, and whether a `vdiff` verification is documented before traffic
  switches.
- Sharding/vschema status.
- VTTablet and MySQL settings visible from the Clusters page or API.
- Per-shard sizing state: whether enabled, which shards differ from the
  keyspace default, and why, plus whether Terraform declares them with
  `shard_cluster_sizes` on `planetscale_vitess_keyspace` (provider v1.23.0+).
- Whether sharded query patterns use relevant vindexes.
- Keyspace disk capacity, usage, storage limit, and disk scaling strategy
  (grow automatically, off, or shrink) when available.
- Backups and restore posture.
- Whether the recovery runbook covers emergency backups, including
  primary-versus-replica source selection.
