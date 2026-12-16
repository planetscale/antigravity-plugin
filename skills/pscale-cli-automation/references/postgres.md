## Postgres branch operations

### Postgres branch parameter automation

Postgres cluster configuration parameters are available through the branch CLI:

```bash
pscale branch parameters list <database> <branch> --org <org> --format json
pscale branch parameters list <database> <branch> --org <org> --namespace pgconf --format json
```

Use `parameters list` for read-only inventory. It returns each parameter's
current value, default, allowed range, and whether changing it requires a
restart. The `--namespace` filter can narrow large parameter sets, for example
`pgconf`, `pgbouncer`, or `patroni`.

Postgres branch parameter listings also expose whether a parameter needs a
platform update before it can be changed. Use the CLI's JSON output and inspect
`requires_update` (also shown as the "Requires update" column in table output)
before planning parameter changes. A required update is separate from whether a
parameter change needs a restart. Run the required branch maintenance before
trying to configure the parameter, and treat that maintenance as an operational
change rather than a read-only preflight.

Changing parameters is an operational action and requires explicit operator
approval:

```bash
pscale branch resize <database> <branch> \
  --org <org> \
  --parameters pgconf.max_connections=200 \
  --format json
```

`--parameters` is repeatable and can be combined with `--cluster-size` and
`--replicas` in the same resize/change request. Use `--wait` only when the
operator wants the agent or script to block until completion. Inspect or control
the queued change with:

```bash
pscale branch resize status <database> <branch> --org <org> --format json
pscale branch resize cancel <database> <branch> --org <org> --format json
```

Do not queue, cancel, or wait on parameter changes without approval, and surface
the restart requirement from `parameters list` before proposing any change.

### Other Postgres inventory

- `pscale traffic-control budget list <database> <branch> --org <org>
  [--fingerprint <fingerprint>]` — list Postgres Traffic Control budgets, or
  narrow to budgets with a rule that affects one query fingerprint.
- `pscale branch extensions list <database> <branch> --org <org>` — list
  Postgres extensions available on the branch cluster image.

### Switchovers

`pscale branch switchover <database> <branch> --org <org>` is syntactically
simple but operationally mutating; load
`../../change-gates-and-approval-contract/SKILL.md` before running it.
It moves a Postgres branch primary on demand. Add `--candidate <replica-name>`
only when the operator has selected a specific eligible replica; otherwise
PlanetScale chooses an eligible replica automatically. On a branch without
replicas, the switchover path restarts the single instance in place. Requires
`pscale` 0.322.0 or later.

For read-only follow-up, use `pscale branch switchover list <database> <branch>`
and `pscale branch switchover show <database> <branch> <id>`.

### Restores and backups

These change state and must be handled under
`../../change-gates-and-approval-contract/SKILL.md`:

- Postgres point-in-time restore branches: use `pscale branch create` with
  `--from <source-branch> --restore-point <timestamp>` (Postgres-only, cannot
  be combined with `--seed-data`). Creating the branch is a restore operation.
- `pscale backup restore` for Postgres accepts `--storage-iops` and
  `--storage-throughput` when restoring to a new branch on AWS
  network-attached storage. These values stay on the restored branch and can be
  changed later from storage settings.
- Backup protection:
  `pscale backup update <database> <branch> <backup-id> --protected` or
  `--protected=false`.

### Dedicated read replicas

For Postgres dedicated read replicas, routine inventory should use the API
instead of credential-producing commands:

```bash
pscale api organizations/<org>/databases/<database>/branches/<branch>/dedicated-read-replicas --org <org> --format json
pscale api organizations/<org>/databases/<database>/branches/<branch>/dedicated-read-replica-changes --org <org> --format json
```

Only retrieve connection details when the operator explicitly asks for
credential work. To get role connection details for a named dedicated read
replica, pass the target name to `pscale role get`:

```bash
pscale role get <database> <branch> <role-id> --org <org> --dedicated-read-replica <dedicated-read-replica-name> --format json
```

## Neki configuration-profile commands

Use these commands only after checking the current `pscale agent-guide` and the
relevant workflow skill. Inventory commands are read-only; create/update
commands are behavior-changing and require approval under
`../../change-gates-and-approval-contract/SKILL.md`.

```bash
pscale size cluster list --engine neki --format json
pscale branch config-profile parameters <database> <branch> <profile> --org <org> --format json
pscale branch config-profile changes list <DATABASE_NAME> <BRANCH_NAME> <PROFILE_NAME> --org <org> --format json
pscale branch config-profile update <DATABASE_NAME> <BRANCH_NAME> <PROFILE_NAME> --read-only-replicas 2 --org <org> --format json
```

`pscale branch config-profile create` accepts `--read-only-replicas` as well.
Read-only replica count is 0 to 8 per shard. Updating the count creates a
configuration-profile change request; follow it with
`pscale branch config-profile changes list`.

Neki configuration profile parameter listings expose the `requires_update`
requirement; the same requirement can also appear on Neki admin and sidecar
parameter listings. Run the required Neki configuration-profile maintenance
before trying to configure the parameter, and treat it as an operational change.

Neki configuration profiles can manage supported extensions by name while
changing settings:

```bash
pscale branch config-profile update <database> <branch> <profile> --org <org> \
  --extensions=vector \
  --parameters pgconf.hnsw.ef_search=100 \
  --format json
```

Passing `--extensions=<comma-separated-names>` replaces the profile's
extension list. Omit `--extensions` to leave extensions unchanged, or pass
`--extensions=` to disable optional extensions. Required PlanetScale
extensions remain enabled.
