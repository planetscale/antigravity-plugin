## Vitess-specific recommendations

### Safe migrations

Recommend for production branches and staging branches that accept deploy requests.

### Deploy requests

Recommend for schema changes into protected branches. Include the
database-level migration throttler default in the review because it becomes
the default throttle for new deploy requests; changing it is an approval-gated
behavior change.
Treat schema edits after approval as a new review event: PlanetScale dismisses
existing deploy request approvals and removes queued requests when the schema
diff changes.
For active deploys, use deploy-request queue, operations, and deployment
inspection as evidence before changing strategy or throttler settings.

Track instant-deploy posture separately from normal deploy-request usage. The
dashboard **Prefer instant** setting defaults the dashboard button to instant
when available, but CLI/API deploys still require explicit `--instant` or
`instant_ddl`. Instant deployments skip online migration, cannot be reverted,
take a brief metadata lock, and can kill queries holding table locks.

For partially failed Vitess deploy requests, recommend reviewing the failed
tables and retrying only those tables from the dashboard or CLI when the
operator approves the recovery action. Do not restart the entire deploy
request unless the targeted retry is unavailable or inappropriate.

### Parallel deploy discipline

Recommend documenting when `--strategy parallel` may be used for Vitess deploy
requests: only for changes that touch different tables, only when the expected
database load is acceptable, and with independent throttler settings reviewed
for each deploy request.

### Maintenance schedules

Recommend inspecting Vitess maintenance schedules and upcoming/past windows
from the CLI when assessing operational readiness. Correlate maintenance
windows with deploy plans, webhook routing, incident staffing, and customer
traffic patterns.

### Cutover discipline

Recommend documenting who may use "force cutover now" or opt an individual
deploy request into aggressive cutover when long-running transactions delay
cutover. These controls stop running transactions to finish schema cutover, so
use of `pscale deploy-request force-cutover <database> <number>` on production
requires production-impact approval. Frequent use should trigger workload
review before enabling aggressive cutover as the database default. Inspect the
current default with `pscale database aggressive-cutover show`; enabling it
changes future deploy requests, not a migration already delayed at cutover.

### Admin approval

Recommend for production deploy requests in multi-admin organizations.
When assessing approval posture, verify approvals apply to the current schema
diff, not an earlier diff that has since been invalidated.

In a single-admin organization, approval alone is not a guard against agents: that admin can
open and approve the same deploy request. Prefer a separate agent identity, or a service token
that cannot approve deploy requests.

### Gated deployments

Recommend when cutover timing and human control matter.

### Schema revert runbook

Recommend documenting revert responsibilities and the application rollback relationship.

### Branch strategy

Recommend production, staging, and short-lived development branches with safe
migrations on protected targets. Include development branch limit usage in
branch-strategy findings: the database default is 100 development branches,
configurable from 1 to 5,000. If proposal or migration-test automation is
close to the cap, recommend cleanup or an explicit limit change instead of
unbounded branch creation.

### Sharding/keyspace review

Recommend when query patterns or growth suggest shard-awareness problems. Review
keyspace topology, vschema, shard-aware access paths, and any VTTablet/MySQL
keyspace parameter overrides or in-progress parameter changes. Do not reshard,
change vschema, alter routing, or change/reset keyspace parameters
automatically.

For Vitess production branches, include external keyspaces in the review:
source ownership, network path, SSL mode, credential rotation, backup
responsibility, and whether querying through Vitess is temporary migration
scaffolding or a durable dependency. When hot shards need different resources,
consider per-shard VTTablet sizing as a capacity recommendation only after
measured CPU, memory, or Metal storage pressure identifies the specific shard;
do not present it as a VSchema, key-range, or routing change.

If Terraform is the customer's source of truth, recommend
`planetscale_vitess_keyspace` for additional keyspaces or for importing the
default keyspace to manage cluster size and extra replicas under review.
With provider v1.23.0 or later, manage approved per-shard sizing exceptions
with `shard_cluster_sizes` (shard key range to cluster size) on the same
resource so they are reviewed with `cluster_size` instead of drifting from it.

### VTTablet and MySQL settings

Review when workload evidence points to tablet behavior, MySQL compatibility,
resource usage, or operational-limit issues. Recommend changes only with exact
setting names, expected effect, rollout or restart implications, rollback path,
and validation evidence.

### Branch and keyspace parameters

If Terraform is the customer's source of truth, recommend managing Vitess
VTGate parameters on `planetscale_vitess_branch` and VTTablet/MySQL parameters
on `planetscale_vitess_keyspace` so parameter changes are reviewed with the
rest of the infrastructure code.

### Read-only regions

For Vitess databases with regional read traffic, read-heavy, reporting,
analytics, dump, agent, agent diagnostic, or other replica-suitable workloads,
review read-only-region topology per keyspace, including cluster size and
replica count. Recommend topology changes only with evidence from workload
placement, query volume, latency, or availability requirements; do not apply
read-only region size or replica changes automatically. Prefer explicit
region-scoped routing only when a fixed read-only region is required;
otherwise nearest-replica routing may be more appropriate. Creating
region-scoped passwords or changing read-only-region cluster shape requires
approval.

### Vitess read-only replicas

Recommend Vitess read-only (`rdonly`) replicas in the primary region for
analytics, reports, ETL, and other heavy reads that should not slow the
replicas serving the application. Clients opt in with `<keyspace>@rdonly` or
`USE @rdonly` on a Primary-type, Read-only-role password; queries fail with
`no healthy tablet available` instead of falling back when no healthy
read-only replica exists for a shard. They add no availability or write
durability, cannot coexist with read-only regions, and are not copied to new
branches or restores. Use two or more per shard when failures during
restarts are unacceptable. Changing the count is a billed, approval-required
topology change.

### VTGate capacity

Recommend reviewing VTGate size, count, autoscaling settings (including max
count and target CPU utilization), and pending resize state for production
branches, especially when connection pressure, traffic growth, or anomalies
suggest gateway capacity may be a bottleneck. VTGate resize, cancel, and
autoscaling changes require approval and post-change monitoring. If Terraform
is the customer's source of truth, recommend managing these settings on
`planetscale_vitess_branch` alongside safe migrations so capacity changes are
reviewed as infrastructure code.

### Keyspace tablet throttler

Recommend recording the tablet throttler state and replication-lag threshold
for each production keyspace. When enabled, it pauses schema migrations and
VReplication workflows while replication lag is above the threshold, across all
shards in that keyspace.

Prefer keeping it enabled for production keyspaces unless there is a deliberate
exception. Treat disabling it or materially raising the threshold as an
approval-gated safety tradeoff.

### Keyspace rollout controls

For sharded Vitess keyspaces, review rollout concurrency (`max_rollout`) and
recommend an explicit policy when configuration rollouts over many shards need
bounded parallelism. Higher concurrency can shorten rollouts but changes more
shards at the same time, so setting changes require approval.

### Keyspace disk scaling

Recommend reviewing Vitess keyspace disk scaling when storage pressure,
unused disk capacity, or billing questions appear in the evidence. Keyspaces
can grow automatically to a storage limit, stay fixed at current capacity, or
shrink to a requested size. Treat shrink as an operational storage change:
it recreates disks, turns automatic growth off, and is rejected if any disk is
using more than 80% of the requested size.

### Vitess workflows and vtctl operations

Recommend documenting the approved use of `pscale branch vtctl`/`vtctld` for
MoveTables, Materialize, Lookup Vindex, VDiff, PlannedReparentShard, tablet
listing, and shard tablet-control operations. Read-only inspection can support
assessments; workflow creation/control, reparents, and routing changes require
the approval gates in the change contract.

### MoveTables workflow discipline

Recommend operator-owned runbooks for Vitess MoveTables workflows when tables
move between keyspaces. Agents may read `pscale branch vtctld move-tables`
status, but copy, traffic switch, complete, and cancel steps require an
approved plan.

### External keyspaces and MoveTables imports

Recommend reviewing external keyspaces and active MoveTables workflows when a
Vitess database is importing MySQL data, moving tables between keyspaces, or has
multiple keyspaces. Use `pscale branch vtctl move-tables` for workflow
inventory and operations; deprecated `pscale workflow` commands and `/workflows`
API endpoints should not be the basis for new automation. Require `vdiff`
verification before traffic switches, and treat switching reads/writes,
reversing traffic, completing, or canceling production workflows as explicitly
approved operational actions.

### Emergency backups

For Vitess databases, recommend a runbook for emergency backups when a fresh
backup is needed immediately or regular backups are failing. Include source
selection (`primary` versus `replica`), expected workload impact, retention,
billing, restore expectations, and the approval requirement before creation.

### Prometheus reparent and VTOrc metrics

When Prometheus metrics are available, recommend alerting and runbook checks for
`planetscale_vitess_planned_reparents_total`,
`planetscale_vitess_emergency_reparents_total`, VTOrc success/failure recovery
counters, and `planetscale_vtorc_detected_problems`. Verify dashboards and
alerts use actual `planetscale_vtorc_recovery_type` values such as
`RecoverDeadPrimary`, `ElectNewPrimary`, or `FixReplica`, not stale
`planned`/`unplanned` filters.
