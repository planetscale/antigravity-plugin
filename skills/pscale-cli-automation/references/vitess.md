## Vitess operational CLI surfaces

The commands below are useful in automation, but they are not all equally safe.
Use them as documented CLI surfaces, while still applying the operation classes
in `../../change-gates-and-approval-contract/SKILL.md`.

### Deploy requests

For Vitess deploy request monitoring, these commands are read-only and suitable
for inventory or status reporting:

```bash
pscale deploy-request queue <database> --org <org> --format json
pscale deploy-request operations <database> <number> --org <org> --format json
pscale deploy-request deployment <database> <number> --org <org> --format json
```

`pscale deploy-request show` and `pscale deploy-request queue` include an
aggressive cutover column. `pscale database aggressive-cutover show <database>
--org <org>` inspects the Vitess aggressive-cutover default for future deploy
requests, and `pscale database throttler show <database> --org <org>` inspects
the database-level migration throttler.

Vitess deploy requests deploy serially by default. When a deploy request is
explicitly approved for the parallel lane, use:

```bash
pscale deploy-request deploy <DATABASE_NAME> <DR_NUMBER> --strategy parallel --format json
```

Use parallel deploys only when the concurrent deploy requests touch different
tables. They can increase database load, so avoid pairing two resource-intensive
deploys and review each deploy request's throttler settings before execution.

Aggressive cutover can be scoped to one deploy request instead of changing the
database default:

```bash
pscale deploy-request create <database> <branch> --org <org> --aggressive-cutover --format json
pscale deploy-request update <database> <deploy-request-number> --org <org> --aggressive-cutover --format json
pscale deploy-request update <database> <deploy-request-number> --org <org> --aggressive-cutover=false --format json
```

Treat the flag as cutover-safety behavior, not a CLI convenience: use the
change-gates skill before setting it on any production deploy workflow.

Deploy requests that partially fail can retry only the failed tables:

```bash
pscale deploy-request retry <database> <number> --org <org> --format json
```

Use this after inspecting the failed tables and error details. It is a schema
deployment recovery action, not a generic transient retry; for production deploy
requests it requires the same approval or standing authorization as applying
production DDL.

Other deploy request mutations that require approval:

- `pscale deploy-request throttler update <database> <number> --ratio <percent>`
  changes live throttling for that deploy request. Treat it as an approved
  operational mutation, not as inspection.
- `pscale database throttler update <database> --ratio <n> --org <org>`
  changes the default throttle for new deploy requests.
- `pscale deploy-request force-cutover <database> <number> --org <org>` is
  for a deploy request delayed by `in_progress_cutover`. It may stop running
  transactions to complete schema cutover, so never run it without the
  production-impact approval required by the change-gates skill.
- `pscale deploy-request unblock <database> <number> --org <org>` and
  `pscale deploy-request update <database> <number> ... --org <org>`.
- `pscale database aggressive-cutover enable <database> --org <org>`.

Dashboard-only defaults can affect what humans do even when automation uses the
CLI. The Vitess **Prefer instant** setting changes the dashboard deploy button
default when instant deployment is available; CLI/API deploys still require
explicit `--instant` or `instant_ddl`.

### Vitess read-only regions

- Read-only inventory:
  `pscale database regions list <database>` and, for Vitess default branches,
  `pscale database read-only-regions list <database>`;
  `pscale keyspace read-only-regions <database> <branch> <keyspace>` lists each
  read-only region's slug, cluster size, and replica count.
- Credential creation:
  `pscale password create <database> <branch> <name> --read-only-region <region>`
  creates a password pinned to that read-only region. This emits new
  credentials and requires explicit approval.
- Dumps:
  `pscale database dump <database> <branch> --read-only-region <region>` reads
  from the selected region instead of the primary. Treat dumps as data-export
  operations and confirm scope before running them.

Use a region slug, display name, or ID for `--read-only-region`.
`--read-only-region` cannot be combined with `--replica`; for dumps, it also
cannot be combined with `--rdonly`.

### Vitess VTGates

- Read-only inventory:
  `pscale branch vtgate show <database> <branch>` shows the current VTGate
  size, count, and autoscaling settings.
- Read-only status:
  `pscale branch vtgate resize status <database> <branch>` shows the latest
  resize request and state.
- Mutations:
  `pscale branch vtgate resize <database> <branch>` queues changes such as
  `--vtgate-size`, `--vtgate-count`, `--vtgate-max-count`,
  `--vtgate-autoscaling`, and `--vtgate-target-cpu-utilization`;
  `pscale branch vtgate resize cancel <database> <branch>` cancels a queued
  resize. Both require approval and a monitoring plan.

### Vitess maintenance schedules

Maintenance schedule inventory is read-only:
`pscale maintenance list <database> --org <org>`,
`pscale maintenance show <database> <schedule-id> --org <org>`, and
`pscale maintenance windows <database> <schedule-id> --org <org>`.

### Vitess keyspace parameters and settings

For Vitess databases, `pscale keyspace parameters` can inspect and manage
VTTablet and MySQL parameters for a keyspace:

```bash
pscale keyspace parameters list <database> <branch> <keyspace> --org <org> --format json
pscale keyspace parameters changes list <database> <branch> <keyspace> --org <org> --format json
```

Listing current/default values and rollout changes is read-only. Changing or
resetting a parameter is behavior-changing and requires explicit approval under
`../../change-gates-and-approval-contract/SKILL.md`:

```bash
pscale keyspace parameters set <database> <branch> <keyspace> --org <org> --format json \
  --parameters vttablet.vreplication-parallel-insert-workers=4 \
  --parameters mysqld.wait_timeout=600

pscale keyspace parameters set <database> <branch> <keyspace> --org <org> --format json \
  --parameters mysqld.wait_timeout --reset
```

Use this surface for approved Vitess keyspace tuning, including import
preparation. Capture the parameter name, current value, default value, target
value or reset, rollout status, and rollback plan in the approval record.

When proposing Vitess keyspace disk scaling changes through the CLI, verify the
installed CLI supports the current flags. CLI v0.344.0 and later supports
`pscale keyspace update-settings` with `--disk-scaling-strategy`,
`--max-storage`, and `--storage`. These flags mutate keyspace storage behavior;
they require the approval gates in
`../../change-gates-and-approval-contract/SKILL.md`.

`pscale keyspace delete <database> <branch> <keyspace> --org <org>` is
destructive and requires the same approval contract.

### Vitess vtctl operations

PlanetScale exposes Vitess operations through `pscale branch vtctl` (alias
`vtctld`) and matching API surfaces. The command family includes operations
such as MoveTables, Materialize, Lookup Vindex, VDiff, PlannedReparentShard,
tablet listing, and shard tablet-control updates.

For automation:

- Verify the exact subcommand and JSON shape against live docs or
  `pscale agent-guide --format json` before use.
- Use `--format json` for supported read/list/show operations.
- Treat list/show/status commands as inventory only when the command is
  observational.
- Do not create, start, stop, cancel, cut over, reparent, or update routing or
  tablet controls without following
  `../../change-gates-and-approval-contract/SKILL.md`.

### Vitess imports and MoveTables

For Vitess database imports and table-move workflows, use the current `vtctl`
MoveTables commands. Vitess operational workflows can expose structured status
and suggested next steps through the CLI; use read-only commands with JSON
output when gathering state:

```bash
pscale branch vtctl move-tables list <database> <branch> --org <org> --format json
pscale branch vtctl move-tables status <database> <branch> --org <org> --workflow <name> --target-keyspace <keyspace> --format json
pscale branch vtctl vdiff <database> <branch> --org <org> --format json
```

Treat any `next_steps` command as a suggestion to classify against
`../../change-gates-and-approval-contract/SKILL.md`, not as permission
to run it. `pscale branch vtctl move-tables` includes subcommands such as
`create`, `start`, `stop`, `switch-traffic`, `reverse-traffic`, `complete`, and
`cancel`. Treat any subcommand that creates a workflow, changes
replication/copy state, switches serving traffic, completes, cancels, or
reverses traffic as a gated database operation; copy, traffic-switch, complete,
and cancel steps can affect availability and require an approved plan on
production.

Vitess external keyspaces can be attached from the CLI after approval:

```bash
pscale keyspace create-external <database> <branch> <keyspace> --org <org> \
  --host <source-host> \
  --source-database <source-database> \
  --username <source-user> \
  --password <source-password> \
  --ssl-mode required \
  --wait \
  --format json
```

Treat source credentials as secrets; do not put real values in logs, PRs,
issues, or reports.

To import an existing MySQL database into PlanetScale Vitess, the current CLI
path is:

1. Create an external keyspace on a production branch, for example
   `pscale keyspace create-external <database> <branch> <source-keyspace> ...`.
2. Start a MoveTables workflow with
   `pscale branch vtctl move-tables create <database> <branch> ...`.
3. Monitor with `move-tables status` or the dashboard Workflows page.
4. Verify data with `pscale branch vtctl vdiff` before switching traffic.
5. Switch reads and writes only after explicit approval and an operator-owned
   rollback plan.

Do not build new automation on the older `pscale workflow` commands or the
`/workflows` API endpoints. They are being deprecated in favor of
`pscale branch vtctl move-tables`, which exposes the Vitess workflow steps more
directly.
