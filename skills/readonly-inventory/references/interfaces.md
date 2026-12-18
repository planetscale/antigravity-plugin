Verified interface notes (recheck against the docs when a command fails):

- `pscale database show <database> --org <org>` — the org is a flag, not a
  positional argument.
- `pscale database regions list <database> --org <org>` lists regions
  available to a database. `pscale database read-only-regions list <database>
  --org <org>` lists configured Vitess read-only regions for the database's
  default branch.
- Cloud provider availability is engine-specific. Azure regions currently
  support PlanetScale Postgres and Neki databases; Vitess databases are not
  currently available on Azure. Moving an existing database to Azure is a
  support-assisted operation, not a self-service inventory action.
- `pscale size cluster list --engine neki` — lists currently available Neki
  cluster sizes. The dashboard remains the source of truth for prices,
  current profile sizing, storage selections, and whether a size is currently
  compatible with a profile's architecture and storage usage.
- `pscale api <path>` takes org-relative paths such as
  `organizations/{org}/databases/{db}/branches/{branch}` — there is no
  `get` subcommand and no `/v1/` prefix. Pass query parameters with
  `-Q key=value` flags; embedding `?`/`&` in the path breaks under shell
  globbing.
- `pscale webhook list <database> --org <org>` — the database is a
  positional argument. `pscale backup list <database> <branch>` requires
  the branch.
- `pscale backup policy list <database>` and
  `pscale backup policy show <database> <policy-id>` read scheduled backup
  policy metadata. Create/update/delete backup-policy commands change recovery
  posture and require approval.
- MCP `list_branch_backups` shows backup policies that apply to a
  branch, its recent backups, and full backup details. It has its own MCP
  permission.
- `pscale pgbouncer list <database> <branch>` and
  `pscale pgbouncer show <database> <branch> <name>` read dedicated PgBouncer
  metadata for Postgres branches. Create, resize, cancel-resize, and delete
  commands are connection-pooling changes and require approval.
- `pscale org sso show --org <org>` and
  `pscale org sso domain list --org <org>` are read-only SSO inventory
  commands. Mutating `pscale org sso` subcommands require `manage_sso` and
  the approval gate in
  `../../change-gates-and-approval-contract/SKILL.md`.
- `pscale oidc-trust providers list --org <org>` and
  `pscale oidc-trust providers show <provider> --org <org>` — inspect
  supported OIDC providers and token claims. Inventory existing trusts with
  `pscale oidc-trust list --org <org>` and
  `pscale oidc-trust show <trust-id> --org <org>`. With a service token,
  these require `read_oidc_trusts`; do not request `write_oidc_trusts` for
  inventory.
- Service tokens: organization-level list/show endpoints return non-secret
  metadata, including CIDR/IP restrictions when configured. Under
  service-token authentication, token-management CLI commands are blocked; use
  `pscale api organizations/{org}/service-tokens` for read-only inventory.
- Live connections: MCP `list_branch_live_connections`,
  `pscale branch connections show <database> <branch> --format json`
  (scriptable), and `pscale branch connections top <database> <branch>`
  (interactive or captured live view) are live read-only session inventory
  for Postgres, Vitess, and Neki. They work over a reserved administrative
  connection, without depending on normal application connection capacity.
  The CLI command requires a signed-in user, not a service token. MCP live
  connections has its own permission, and production live connections need
  the production permission. For Neki, the rows are router sessions only;
  they do not show the router-to-shard Postgres connections. Do not cancel
  queries, kill transactions, or terminate connections unless the operator
  explicitly approves that operational action.
- The dashboard Connections page can also inspect live Postgres and Vitess
  sessions, including live queries, states, durations, connection details,
  sleeping Vitess sessions, and blocked Postgres queries. Dashboard cancel
  query and terminate connection controls are not read-only; treat them as
  approval-gated operational actions.
- Postgres switchovers have read-only CLI inspection after start:
  `pscale branch switchover list <database> <branch> --org <org>` and
  `pscale branch switchover show <database> <branch> <id> --org <org>`.
- `pscale branch parameters list <database> <branch> --org <org> --format json`
  — read Postgres branch parameter values, defaults, allowed ranges, and restart
  requirements. Use `--namespace` (for example `pgconf`, `pgbouncer`, or
  `patroni`) to narrow the result set. Do not change parameters during
  inventory.
- Parameter listings can include a `requires_update` field. For Postgres
  branches, read it with
  `pscale branch parameters list <database> <branch> --org <org> --format json`.
  For Neki configuration profiles, read it with
  `pscale branch config-profile parameters <database> <branch> <profile> --org <org> --format json`.
  Treat `requires_update: true` as evidence that maintenance must run before
  the parameter can be changed; this is independent of any restart requirement.
- Terraform can manage Neki router parameters on
  `planetscale_neki_router`; its data source can read router parameters. When
  Terraform configures router parameters, omitted customer-configurable
  parameters reset to their defaults, so inventory must compare the complete
  configured map against live state before recommending changes. The
  `planetscale_databases` data source can filter by `kind` (`mysql`,
  `postgresql`, or `neki`). For Terraform-managed Postgres bouncers, provider
  v1.14.0 or later is required to read bouncers after PgBouncer parameter
  reporting changes.
- `pscale insights` — read-only CLI diagnostics for production traffic.
  Use `insights queries`, `insights errors`, `insights anomalies`, and
  `insights recommendations` to collect top query patterns, failing
  patterns, anomaly correlations, and schema recommendations. Prefer
  `--format json` for automation.
- `pscale inspect` — live read-only point-in-time checks over the same
  credential model as `pscale sql`. `inspect all` returns a combined health
  report; individual checks cover table and index sizes, unused or redundant
  indexes, long-running queries, locks, bloat, vacuum stats, replication
  slots, and related database-health signals. Use `--format json` for agents;
  individual checks may also support CSV. Do not treat an `inspect` finding as
  approval to cancel, repair, vacuum, reindex, or otherwise mutate anything.
- Query Insights is public API. Live query telemetry:
  `.../branches/{branch}/insights` (per-pattern statistics; supports
  `from`/`to`/`period`, `q`, `sort`, `dir`, `tablet_type`, `type`,
  `fields`, and pagination). Related endpoints under the same branch path:
  `insights/errors`, `insights/anomalies`, `insights/tags`,
  `insights/tags/summaries`, `insights/{fingerprint}` (individual
  executions), `insights/{fingerprint}/summary`, and
  `insights/{fingerprint}/traffic/budgets`. Together these expose query
  statistics, per-fingerprint statistics and summaries, query errors,
  anomalies, query tags, tag groupings, and Postgres traffic budgets
  affecting a query fingerprint. Service tokens need `read_database`
  permission for these endpoints.
- Use `pscale branch query-patterns list/show` for existing report metadata
  and Insights for live patterns. Never run `query-patterns download` during
  inventory. It creates a remote report (Class B) before saving a CSV.
- The CLI can inspect Insights tags, samples, and drill-downs without writing:
  `pscale insights tags <database> <branch>`,
  `pscale insights tags show <database> <branch> <name>`,
  `pscale insights tags summaries <database> <branch> --tags <key>`,
  `pscale insights queries samples <database> <branch> <fingerprint>
  --keyspace <keyspace>`, and
  `pscale insights queries samples/show/summary/traffic-budgets`. Use
  `pscale insights errors show <database> <branch> <fingerprint> --org <org>`
  and `pscale insights anomalies show <database> <branch> <anomaly-id>
  --org <org>` for single-fingerprint or anomaly drill-down. Treat query
  samples as potentially sensitive because they include full SQL, duration,
  and query tags.
- Branch metrics are public API for Vitess and Postgres:
  `.../branches/{branch}/metrics` for historical time series and
  `.../branches/{branch}/metrics/instant` for current values. Use a service
  token with `read_branch` access or OAuth `read_branches`/`read_branch`
  scope. The CLI equivalents are `pscale metrics show`, `pscale metrics
  instant`, and `pscale metrics report` (requires `pscale` 0.321.0 or
  later); use `--format json` or `--format csv` for automation. The CLI also
  exposes read-only metrics drill-downs: `pscale metrics queries`,
  `pscale metrics tables`, `pscale metrics tags`, and Vitess-only
  `pscale metrics tablets` and `pscale metrics keyspace-tables`.
- MCP branch metrics: `get_branch_metrics` is read-only and works
  for Vitess, Postgres, and Neki. Use it for branch CPU, memory, disk,
  replication lag, and connection summaries. The default summary covers the
  last hour and includes current disk and connection numbers. Memory
  utilization includes page cache; record RSS and cache separately when
  available. Query-level statistics still belong to Insights.
- MCP query-error diagnostics are read-only Insights evidence:
  `list_query_error_patterns` groups failing queries by error
  fingerprint, and `list_query_error_executions` returns the
  individual failed executions for a fingerprint, including normalized SQL
  and metadata. Treat execution metadata with the same sensitivity as other
  Insights drill-down output.
- MCP Postgres server logs are read-only operational evidence via
  `get_postgres_logs`. The default window is the last hour; narrow
  by log level, time range, server role, and pod when available. A raw LogsQL
  `query` can further filter or aggregate, but do not paste unreviewed raw
  logs into customer reports or public artifacts because log lines may contain
  application identifiers, SQL fragments, or incident-sensitive context.
- Traffic budgets: use `pscale traffic-control budget list <database>
  <branch> --org <org>` for branch inventory, or add
  `--fingerprint <fingerprint>` to see budgets with a rule for a query
  fingerprint when inventorying budgets that affect a known query pattern.
  The API path is `.../branches/{branch}/traffic/budgets`.
- Pricing catalog: when an assessment needs live PlanetScale SKU, region, or
  monthly-rate facts, use the public read-only Postgres table
  `public.planetscale_prices`. Get the connection URI from the pricing page or
  the agent-friendly `pricing.md`, and cite the query and timestamp as evidence.
- `pscale keyspace read-only-regions <database> <branch> <keyspace>` lists
  Vitess read-only regions with each region's slug, cluster size, and replica
  count. This is inventory; creating region-scoped passwords or changing
  read-only-region topology is not.
- Record each Vitess keyspace's read-only (`rdonly`) replica count from the
  Clusters page or keyspace details. Running `pscale keyspace resize ...
  --rdonly-replicas <n>` is a billed topology change, not inventory.
- `pscale branch vtgate show <database> <branch>` and
  `pscale branch vtgate resize status <database> <branch>` are read-only ways
  to capture Vitess VTGate size/count/autoscaling configuration and pending
  resize state. Queueing, canceling, or changing a resize requires approval.
- `pscale keyspace settings <database> <branch> <keyspace>` — read current
  Vitess keyspace settings, such as tablet throttler state and rollout
  concurrency. `pscale keyspace update-settings ...` is mutating; changes
  such as `--throttler-enabled` and `--throttler-threshold` are not
  inventory and require the approval gates in
  `../../change-gates-and-approval-contract/SKILL.md`.
- `pscale keyspace parameters list <database> <branch> <keyspace> --org
  <org> --format json` and `pscale keyspace parameters changes list
  <database> <branch> <keyspace> --org <org> --format json` — read-only
  Vitess keyspace parameter inventory. Setting or resetting parameters is a
  behavior-changing operation and is not part of inventory.
- Vitess VTTablet and MySQL settings are configurable from the dashboard
  Clusters page and available through the API. Treat reads of those settings
  as inventory; do not change them from the dashboard or API without an
  approved change set.
- `pscale maintenance list <database> --org <org>`,
  `pscale maintenance show <database> <schedule-id> --org <org>`, and
  `pscale maintenance windows <database> <schedule-id> --org <org>` —
  read-only Vitess maintenance-schedule inventory, including upcoming and
  past windows.
- `pscale database throttler show <database> --org <org>` — read-only
  inventory of the database-level Vitess migration throttler default for
  new deploy requests. Updating the throttler changes deploy behavior and
  requires approval.
- Vitess deploy request inspection: `pscale deploy-request queue <database>`,
  `pscale deploy-request operations <database> <number>`, and
  `pscale deploy-request deployment <database> <number>` are read-only
  inventory commands. Over MCP, `list_deploy_requests`,
  `get_deploy_request`, and `list_deploy_operations`
  return the same read-only deploy request and operation details.
  `pscale deploy-request throttler update ...` is a
  mutation and is outside read-only inventory.
- Vitess MoveTables workflow inventory: prefer
  `pscale branch vtctl move-tables list <database> <branch> --org <org> --format json`
  and `pscale branch vtctl move-tables status <database> <branch> --org <org> --format json`.
  Do not use deprecated `pscale workflow` commands or `/workflows` API endpoints
  for new automation. Copying, switching traffic, completing, or canceling a
  workflow is operational mutation and requires approval.
- Vitess `pscale branch vtctl`/`vtctld` read-only inspections, such as
  listing tablets or reading workflow state, are inventory actions when the
  command is verified in the docs. Creating, starting, stopping, cancelling,
  or otherwise changing workflows, reparents, routing, or shard tablet
  controls is not read-only.
- Postgres roles: list via `.../branches/{branch}/roles`; fetch a single
  role by ID, not name (`pscale role get <db> <branch> <role-id>`). For
  targeted CLI inventory, `pscale role list <db> <branch> --name <substring>
  --status <active|renewable|expired>` filters Postgres roles server-side.
  Use `pscale role default <database> <branch>` to inspect the branch default
  role without rotating or exposing credentials.
- Vitess branch passwords: `pscale password list <db> <branch> --name
  <substring> --status <active|renewable|expired>` filters credential
  metadata server-side for focused rotation or expiry audits. Use
  `pscale password show <database> <branch> <password-id>` or
  `--name <name>` for non-secret metadata and IP allowlist review. Do not run
  commands that emit, reset, or rotate credentials during inventory.
- Branch and database defaults: use read-only commands such as
  `pscale database aggressive-cutover show <database>` and
  `pscale branch extensions list <database> <branch>` when relevant to the
  engine. Renames, deletion-protection toggles, and aggressive-cutover changes
  are mutations and are outside inventory.
- Postgres dedicated read replicas: list via
  `.../branches/{branch}/dedicated-read-replicas`; fetch a named replica with
  `GET .../dedicated-read-replicas/{dedicated_read_replica}`; read change
  history at
  `.../branches/{branch}/dedicated-read-replica-changes`. These list/get and
  change-request references are read-only; detach/create/update/delete
  endpoints are mutations and belong behind the approval gates. Role
  connection details for a specific dedicated read replica use the role
  endpoint's `dedicated_read_replica` query parameter, which may emit
  credential material and is not part of routine inventory.
- `pscale database ip-restriction list <database>` and
  `pscale database ip-restriction show <database> <entry-id>` read
  Postgres database-level IP restrictions. Create, update, and delete
  commands change network access and require approval.
- IP restrictions: use `pscale database ip-restriction list/show` for the CLI
  path or database-level `organizations/{org}/databases/{db}/cidrs` for the
  API path. Branch-level IP-restriction paths are not valid. Rules may apply
  to all roles/schemas or be scoped by role and/or schema; role-scoped rules
  use the role username prefix shown in PlanetScale, not the descriptive role
  name or full branch-suffixed username. Capture rule descriptions when
  present because they are operator-maintained context for ownership and
  intent. For Postgres databases that need hosted MCP query access, verify
  all four MCP egress addresses are present as `/32` CIDRs:
  `104.28.1.231`, `104.28.1.232`, `104.28.1.233`, and `104.28.1.234`.
  Vitess databases do not need customer-side MCP allowlist entries.
- Schema recommendations: database-level
  `.../databases/{db}/schema-recommendations` (the branch-level path is
  not valid). Requesting `page=2` currently returns 404 even when the
  response reports `next_page`; use the database object's
  `open_schema_recommendations_count` as the authoritative total, treat
  the returned page as a sample, and state in the report when the itemized
  list covers only part of the total. Use
  `pscale insights recommendations show <database> <number> --org <org>` to
  fetch one recommendation's full ready-to-apply DDL for review.
- Backups and PITR: branch-level backup policy evidence is available through
  MCP `list_branch_backups`. If that permission or interface is not
  available, record backup posture from `pscale backup list` and the
  database-level backup policy (`pscale backup policy list/show`). PITR state
  has no verified read path; mark PITR "not assessed in this run" unless a
  verified interface in the docs exposes the exact PITR state, rather than
  probing paths. Creating a Postgres branch with `--restore-point` is a
  restore operation, not inventory; mention it only as an approved
  restore-drill or incident-recovery path.
- List endpoints paginate; follow the pagination parameters until
  exhausted before reporting counts (except the schema-recommendations
  case above).

Record access failures (403s, missing token scopes, timeouts) in the
internal run log for the operator. They are not findings and do not enter
the customer report (see `../../customer-report-template/SKILL.md`).
Do not infer the organization MCP query access setting from a missing query
tool alone; query tools can also be absent because the client used the
insights-only server, a service token is missing permissions, or the OAuth
authorization predates a policy change.
