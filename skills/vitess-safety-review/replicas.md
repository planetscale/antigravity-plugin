### Read-only regions and cluster shape

Check:

- Primary region and production branch size.
- Read-only regions configured for each keyspace, including region slug,
  cluster size, and replica count from
  `pscale keyspace read-only-regions <database> <branch> <keyspace>`.
- Whether application read traffic, analytics, agents, or regional workloads are
  expected to use read-only regions.
- Whether read-heavy, reporting, analytics, or regional workloads have an
  explicit replica strategy.
- Whether any runbooks or automation use region-scoped passwords when they need
  a fixed read-only region rather than nearest-replica routing.
- Whether dumps or diagnostics that intentionally target a specific read-only
  region use `--read-only-region <region>` instead of primary reads.

Recommend:

- Document the intended read topology before changing it.
- Prefer replicas or read-only regions for non-critical read traffic and agent
  diagnostics when the task does not require primary-read semantics.
- Use a region slug, display name, or ID consistently in automation, and record
  the chosen identifier in runbooks.
- Do not combine `--read-only-region` with `--replica`; for dumps, do not
  combine it with `--rdonly`.
- Treat creating region-scoped passwords and changing read-only-region cluster
  size or replica count as approval-required operational changes.

Read-only region cluster size and replica count changes are behavior-changing
capacity changes requiring approval; do not apply them automatically.

### Read-only (`rdonly`) replicas

Vitess production branches can add read-only replicas per keyspace in the
primary region. They serve only connections that target `@rdonly` (database
name `<keyspace>@rdonly` or `USE @rdonly`), are never promoted, do not
acknowledge commits, and reject writes.

Check:

- Read-only replica count per keyspace (applies per shard) and whether
  analytics, reporting, ETL, dump, or long-running agent diagnostic workloads
  should run on `@rdonly` instead of the replicas serving the application.
- Whether `@rdonly` clients use a **Primary**-type password with the
  **Read-only** (`reader`) role; a Replica password routes to normal replicas.
- Whether `@rdonly` clients retry `no healthy tablet available` errors and
  whether one read-only replica per shard is acceptable during restarts,
  resizes, and maintenance; queries never fall back to replicas or the primary.
- Whether jobs that need fresh data check `SELECT max_repl_lag();`.

Recommend:

- Use `@rdonly` for heavy read workloads and `pscale database dump --rdonly`
  for logical dumps that should avoid application replicas.
- Use two or more read-only replicas per shard when `@rdonly` failures are not
  acceptable.
- Do not count read-only replicas toward availability or write durability.
- Remember they cannot coexist with read-only regions, are not available on
  external keyspaces, block production-branch demotion until set to `0`, and
  are not copied to new branches or backup restores.

Changing read-only replica count (`pscale keyspace resize ... --rdonly-replicas
<n>` or API `rdonly_replicas`) is a billed topology change that blocks schema
deploys and other cluster changes on the keyspace while in progress; it
requires approval.

### VTGate capacity and configuration

Review VTGate configuration on production branches:

- Current VTGate size, count, autoscaling, max count, and target CPU
  utilization, using `pscale branch vtgate show <database> <branch>`.
- Latest resize request state from
  `pscale branch vtgate resize status <database> <branch>` when a resize may be
  queued or in progress.
- Whether recent anomalies, connection pressure, or query volume suggest VTGate
  capacity review before database-size or schema recommendations.

If Terraform is the customer's source of truth, recommend managing those
settings on `planetscale_vitess_branch` so VTGate changes are reviewed and
applied consistently.

Recommend resizing VTGates only as an explicit proposed change with expected
effect, risk, rollback/cancel plan, and post-change monitoring. Treat VTGate
resizes or autoscaling changes as behavior-changing capacity work that requires
approval. Queueing, canceling, or altering a VTGate resize is not a read-only
assessment action.
