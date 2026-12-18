## Neki-specific recommendations

### Platform Preview fit

Recommend confirming that the workload, support expectations, and operating
model are compatible with Platform Preview status. Neki is a Beta Feature under
PlanetScale's terms or the customer's applicable agreement and is not covered
by a service level agreement during preview.

### Data topology and shard keys

Recommend for sharded or soon-to-shard Postgres workloads. Review shard keys,
reference tables, global secondary indexes, and authoritative shard groups
against the application's query and transaction shape. Do not add shards, move
tables, enable GSIs, or reshard automatically.

### Scatter query review

Recommend when Query Insights, `EXPLAIN`, or query-plan evidence shows
unexpected shard fan-out. Prefer adding routing predicates or revising topology
before treating scatter queries as acceptable baseline behavior.

### Query planner

For multi-join Neki queries where the current plan is the finding, compare
the default `fast` planner with `deep` using `EXPLAIN` before recommending a
default change. `deep` compares complete join orders and falls back to
`fast` when it cannot plan a statement, but it still depends on current shard
statistics and relevant indexes. Changing `__neki.planner` at the database
or role level is a behavior change and should be reviewed like other
database settings.

### Cross-shard transaction review

Recommend when application-critical transactions can touch more than one shard.
Neki cross-shard transactions do not provide atomic commit across all shards;
prefer transaction flows that include shard-key predicates and remain local to
one shard.

### Neki imports

Recommend online import with an external shard for production Postgres
databases moving to Neki: Neki routes queries to the source while a MoveTables
workflow copies and streams data, then switches traffic. Enable reverse
replication so traffic can be switched back until the import is completed. Use
offline dump and restore only for small or test databases that can stop writes.
See `../../neki-safety-review/SKILL.md` for prerequisites and gates.

### Managed DDL workflow

Recommend managed Online DDL for large or busy table changes and managed direct
DDL when workflow coordination is useful for direct changes. Neki has no
Vitess deploy requests; production schema workflow review should focus on
native DDL versus managed DDL, readiness, explicit completion, cleanup, and
recovery-forward handling of partial shard outcomes.

### Router groups and replica routing

Recommend separate router groups for workloads needing independent router
sizing or autoscaling. Route read-only agents, BI, analytics, and reporting to
replicas when stale-read tolerance permits.

### Router connection visibility

Recommend the dashboard Connections page or `pscale branch connections
show/top` when active incidents require router-session evidence for
connection pressure, long-running statements, or idle transactions. Record
that Neki exposes client sessions on routers and shard backend details for a
session, but not a complete inventory of router-to-shard Postgres
connections.

### Read-only replicas

Recommend Neki read-only replicas for long-running reads such as analytics,
reports, exports, batch jobs, BI tools, and agent queries when those workloads
should not consume the replicas used for live read traffic and failover.

State the mechanics precisely:

- Read-only replicas add read capacity, not availability or write durability.
- They never become primary, never acknowledge commits, and reject writes.
- Sessions use them only with the `rdonly` target, selected on the Connect page
  or by setting `__neki.target` to `rdonly` before a transaction.
- If no eligible read-only replica exists for a destination shard, the query
  fails instead of falling back to a replica or primary.
- Replication lag and read-consistency caveats are the same as Neki replicas.
- Use two or more read-only replicas per shard when the workload cannot accept
  failures while a single read-only replica restarts or is unavailable.
- Backup restores do not copy the read-only replica count.

Changing read-only replica count is a configuration-profile topology change.
It requires approval per the change-gates skill and should be validated against
node limits, monthly cost, and retry behavior for `rdonly` clients.

### Configuration-profile sizing and Metal

Recommend sizing Neki configuration profiles from shard-level evidence: CPU,
memory, IOPS, storage, connections, WAL activity, and whether uneven load comes
from workload or data topology. If one shard consistently needs different
capacity, prefer a compatible separate profile for that shard over resizing
unrelated shards.

For Metal profiles, record the storage model:

- Metal uses fixed-capacity, locally attached NVMe storage with unlimited IOPS
  and requires a primary with replicas.
- On AWS M-10 through M-160 sizes, storage capacity is selected separately from
  vCPU and memory, but remains fixed after selection and does not autoscale.
- To add storage on those sizes, choose a larger storage option or a larger
  size. Verify the dashboard's current storage-margin check before proposing a
  change.

### Configuration and router parameters

Recommend parameter changes only after confirming the owning surface: dashboard,
CLI/API, or Terraform. For configuration profile, admin, sidecar, and router
parameters, record any `requires_update` status and plan the required
maintenance before the parameter mutation.

If Terraform manages `planetscale_neki_router` parameters, require the
configuration to declare the full intended parameter map because omitted
customer-configurable parameters reset to defaults. Use the
`planetscale_databases` data source's `kind` filter (`neki`) when inventorying
mixed-engine organizations.

For Neki configuration profiles, supported extensions such as pgvector can be
managed by name in Terraform (`extensions = ["vector"]`) or the CLI
(`--extensions=vector`) alongside parameter updates. The extension list is
replace-on-write: omit it to leave extensions unchanged, use an empty list or
empty flag value to disable optional extensions, and do not combine the
extension-list interface with direct preload-library settings in the same
configuration.

### Backup and PITR shard coverage

Recommend verifying that successful backups cover every managed shard and that
PITR restore points are covered by a backup after any shard-set change.

### Private connectivity

Recommend for customers requiring private network posture or reduced public
exposure. For Neki, include VPC peering for supported single-tenant or
PlanetScale Managed deployments; peering keeps traffic off the public
internet but does not disable the public endpoint. Treat changes as
production-risking.
