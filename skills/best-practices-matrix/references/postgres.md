## Postgres-specific recommendations

### User-defined roles

Recommend for application servers instead of default role. If roles are managed
by Terraform and passwords should stay outside Terraform state, prefer
`planetscale_postgres_redacted_branch_role` plus a separate password reset and
secret-manager storage path.

For logical replication or CDC, use a dedicated role with the `REPLICATION`
attribute. Treat replication capability as a narrow privilege: application,
analytics, and agent roles should not carry it unless that is their approved
replication purpose.

### Logical replication slots

Recommend documenting logical replication slot consumers when slots are used.
Do not recommend `patroni.slots`; PlanetScale detects logical slots
automatically. For slots that must survive switchovers and failovers,
recommend keeping failover support enabled.

### pg_strict

Recommend for application roles after evaluation, especially to block accidental full-table update/delete mistakes.

### Traffic Control

Recommend for resource isolation of agents, exports, reports, workers,
integrations, BI, untagged traffic with missing or empty required tags, and
known expensive fingerprints.

### Metrics dashboard

Use the Postgres Metrics dashboard for instance, storage, WAL, replication, and
PgBouncer evidence. Its instance, storage, and PgBouncer tabs have shareable
URLs; include them in reports when they support resource, capacity, or pooling
recommendations.

### Dedicated read replicas

Recommend for sustained read-heavy, analytical, reporting, agent, or regional
read workloads, or other isolated read workloads, that can tolerate
asynchronous replication lag and stale reads. Use explicit connection targets
for named dedicated read replicas, keep write/read-after-write paths on the
primary, and monitor replica-specific metrics. If Terraform is the customer's
source of truth, manage them with `planetscale_postgres_read_only_replica`.

Treat detach as an irreversible topology operation: the replica becomes a
writable branch, stops replicating from its parent, and should not be
recommended for a production move without replication-lag evidence, a write
cutover plan, and confirmation that the new branch's first backup will
complete before it is relied on for restore/PITR or new replicas.

### Branch topology and replicas

Recommend reviewing Postgres branch replica counts against availability goals.
When Terraform manages branches, use `planetscale_postgres_branch.replicas`
for reviewed single-node (`0`) or high-availability (`2` to `8`) topology
changes.

### Replica targeting

Recommend `|replica` for normal read distribution and stable replica tokens
(`|r-...`) only when a job needs the same Postgres replica across maintenance or
resize. Stable-token connections require retry handling, do not fall back to
another replica, and follow the replica if it is promoted.

### Backups and PITR

Recommend verifying retention and restore drill coverage.
Use `pscale backup policy list/show` to inventory scheduled backup policies
where CLI access is available, and MCP branch-backup inventory when available
to read the backup policies that apply to a branch and its recent backup
details. If Terraform is the customer's source of truth, recommend managing
backup policies there so backup posture changes are reviewed as infrastructure
code; otherwise, use the CLI/dashboard/API through the same approval process.
Record backup protected status and treat protection changes as approved
operational changes.
Recommend backup outcome webhooks so failures alert the owning team and
successful completions can be recorded when recovery audit evidence matters.

For Postgres, point-in-time restore branches can be created with
`--restore-point` after approval; use them for restore drills and incident
recovery planning, not automatic migration rollback.
For large Postgres restores on AWS network-attached storage, include restored
branch storage IOPS and throughput in the restore drill plan so disk throughput
can be tuned without choosing a larger cluster size solely for restore speed.

### Switchovers and failover rehearsal

Recommend documenting and rehearsing Postgres switchovers when applications
need verified tolerance for primary movement. Include current primary/replica
topology, candidate-replica selection criteria, expected connection impact, and
the no-replica behavior where the branch restarts in place.

### Maintenance windows

Recommend verifying each branch's weekly maintenance window, pending
restart-requiring maintenance notices, deadline, reschedule state, and
operations owner. Align restart windows with staffed low-traffic periods and
capture who receives the 7-day and 3-day administrator emails. Record the
**Failover strategy** parameter: `manual` makes planned maintenance wait for an
operator to start the primary switchover (banner, CLI, or API), while emergency
failovers still happen immediately. Maintenance window, failover strategy, or
reschedule changes, and starting a pending switchover, require approval.

### Minor versions and security maintenance

Recommend recording current Postgres major/minor version and maintenance status.
As of 2026-11-13, new PlanetScale Postgres databases use patched upstream minor
versions 17.12 or 18.7, existing databases receive those security minor-version
upgrades through platform maintenance, and Neki runs Postgres 18.7. Treat
older versions after the upgrade window as support/maintenance follow-up
evidence, not as a customer-side setting to mutate.

### Storage configuration

Recommend reviewing minimum storage, maximum storage, autoscaling, IOPS, and
throughput against measured utilization and growth. If Terraform is the
customer's source of truth, recommend managing Postgres storage configuration
with PlanetScale Terraform provider v1.16.0 or later through the
`planetscale_postgres_branch` resource so drift is visible in review.
Storage capacity or performance changes require approval.

### Metal storage capacity

For Postgres Metal databases, recommend reviewing instance family and cluster
size against measured CPU, memory, and storage growth. When local NVMe capacity
is the binding constraint, include storage-dense `i8ge` Metal sizes as a
capacity-planning option.

### Database sleep/wake

For Postgres databases that are intentionally idle, recommend documenting
whether beta sleep/wake is appropriate. Sleeping closes connections, makes
every branch unavailable until wake, and requires successful scheduled
backups on every branch first. Treat sleep/wake as availability-impacting,
not as a recovery mechanism.

### Migration assessment

Recommend the public PlanetScale Migration Assessment Tool for Postgres import
or migration planning when a PlanetScale Discovery Tool report is available.
Use it to surface compatibility blockers, migration complexity, and recommended
next steps before selecting the migration path; treat the report as customer
data and require explicit approval before generating or uploading one.

### PgBouncer and connection pooling

Recommend where connection churn or serverless/edge behavior creates pressure,
subject to transaction-pooling limitations. For dedicated PgBouncers, inventory
target, size, replica count (including per-availability-zone counts), affinity,
and resize state with
`pscale pgbouncer list/show`; create, resize, retarget, and delete through a
named change plan. If Terraform is the customer's source of truth, recommend
`planetscale_postgres_bouncer` for dedicated PgBouncers so size, target,
replica count, and parameter overrides are reviewed and drift-detected with
the rest of the infrastructure code.

For dedicated replica PgBouncers, review whether availability-zone affinity is
enabled and whether it matches locality and failover goals. Switching affinity
after creation is supported, but it changes routing behavior and requires
approval.

PgBouncer counts can differ per availability zone (dashboard, or the
`replicas_per_zone` field, Beta, in the API). When most connections arrive in
one zone, recommend adding PgBouncers there rather than in every zone, while
keeping enough capacity elsewhere for zone failover. Changing per-zone counts
requires approval like any other resize.

### Private connectivity and IP restrictions

Recommend for customers requiring private network posture or reduced public
exposure. Inventory database-level IP restrictions with
`pscale database ip-restriction list/show` or the API. For PlanetScale
Postgres, record rule descriptions and whether rules apply globally or are
scoped to specific roles/schemas. Treat create/update/delete as
production-risking network changes.

### Public egress visibility

For Postgres databases, verify whether high public network egress email
notifications reach the database owners or on-call path. Pair the notification
with Insights, application logs, and network posture review before recommending
traffic, routing, or connectivity changes.

### Authentication-attempt evidence

For Postgres authentication failures or access investigations, an Organization
Administrator can export authentication attempts with
`pscale audit-log auth-attempts download`. Recommend it only when the
investigation requires connection-layer evidence; define the time window,
filters, storage path, and redaction/summary handling before export.

### Extensions

Recommend only when use case is clear and restart/activation impact is accepted.
Use `pscale branch extensions list` to discover extensions available on a
branch's cluster image before recommending activation.

Include `auto_explain` when automatic plan logging for slow queries would
materially improve diagnosis and the resulting log volume is acceptable.
Include `roaringbitmap` when compressed bitmap set operations, cardinality
checks, or compatibility with an existing bitmap-heavy workload are clear
requirements.

For full-text search workloads, recommend TIN for production search when it
fits the query model: include TIN when Postgres full-text search is a core
production workload and the team needs a native index/search path with BM25
ranking instead of ad hoc search queries that compete with OLTP traffic.
Include TIN index options in the review: per-index `stemmer` settings for
inflected-language matching, stable secondary `ORDER BY` keys after
`tin.score(ctid)` for equal-score tie-breaking, and the operational plan for
`ALTER EXTENSION tin UPDATE;` plus `REINDEX` when stemming changes on a
populated index. Include Lead for CI, development, or staging parity with
TIN's search behavior, but not for production-sized indexed text because it
can become slow beyond a few MB.

Use `pscale branch parameters list` for read-only evidence about current
parameter values and restart requirements when CLI access is available. Check
Postgres branch parameter listings for `requires_update` before recommending a
parameter change. If Terraform manages Postgres branch parameters or supported
extensions, keep that source of truth aligned with approved CLI, dashboard, or
API changes.

### Cluster parameters

Recommend restart-required parameter changes only with an explicit
availability-impact review. For production Postgres, rolling restarts still
include a primary switchover window and terminate direct database
connections, so application retry behavior must be part of the test plan.

### Live connections

Recommend inspecting MCP `list_branch_live_connections`,
`pscale branch connections show --format json`, `pscale branch connections
top`, or the dashboard Connections page during active connection-pressure
incidents to identify live sessions, blockers, idle-in-transaction roots,
sleeping Vitess sessions, and blocked Postgres queries without relying on
normal database connection capacity. For Postgres, use this to find blockers
and idle-in-transaction roots. For Vitess, target the relevant keyspace/shard
primary tablet. For Neki, treat the results as router client sessions only;
they do not include the router-to-shard Postgres connections.

Also recommend read-only `pscale inspect` health checks for point-in-time
evidence such as locks, long-running queries, table/index size, unused or
redundant indexes, bloat, vacuum stats, and replication slots.

Canceling a query, killing a transaction, or terminating a connection is an
approval-gated operational action, not inventory or part of read-only
assessment. Recommend it only as an explicitly approved incident step with
read-back verification.
