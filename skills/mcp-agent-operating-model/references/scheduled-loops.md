### Tier 1 — propose through the review workflow (no authorization needed)

Return local drafts and reports only. Never publish or mutate remote state.

- **Recommendation-to-PR loop** (daily): list open schema recommendations
  via MCP. For each new one, draft the migration, PR text with fingerprint,
  metrics and expected effect, and deploy request. Include the proposed
  branch name and check available branch capacity. Leave all writes pending.
- **Regression watch** (hourly or per-deploy): compare branch metrics and
  top patterns against a stored baseline (p50/p99, rows read, execution
  count, storage/connection/utilization metrics relevant to the engine); on
  material regression, identify the deploy SHA from query tags and draft a
  report linking pattern or branch metric movement to the commit range.
  Output: report.
- **Tag coverage audit** (weekly): measure percentage of query time
  carrying tags; list untagged high-cost patterns with likely code
  paths. Draft a tracking issue or an update to the existing one.
- **Anomaly triage** (webhook-triggered, not polled): on `branch.anomaly`,
  gather affected patterns, classify the probable cause, and draft a
  triage note for the incident channel.
- **Backup failure triage** (webhook-triggered, not polled): on
  `backup.failed`, gather backup metadata and recent branch posture, draft an
  incident note or ticket with recommended next steps, and wait for human
  approval before creating restore branches or emergency backups. Output:
  triage note or ticket.
- **Insights Agent follow-up** (webhook-triggered, not polled): on
  `insights_agent_run.completed`, draft issues, PRs, or
  reviewable change plans. Treat `insights_agent_run.skipped` as a no-op
  record and draft an owner alert for `insights_agent_run.failed`.
- **Posture drift check** (daily): diff current safe-migrations flags,
  webhook config, database role list, organization custom roles/member
  assignments when in scope, service-token last-used metadata, backup
  schedule and backup policies, PgBouncer inventory, IP restrictions,
  maintenance window, storage configuration, aggressive-cutover default,
  deletion-protection state, sleep/availability state, and other branch
  safety metadata against the last assessment report; report any drift.
  Output: report.

### Tier 2 — execute the review-gate action (standing authorization required)

Re-read the authorization at run start and use the configured status channel.
Show the concrete plan and wait for explicit approval before any mutation.
Without it, report findings and leave the plan pending. Neither the allowlist
nor PR approval replaces plan approval. While unattended, leave Class B
writes and other actions requiring separate confirmation pending.

- **Recommendation deployer** (daily): propose a plan to deploy existing
  deploy requests that match the allowlist — typically "additive DDL,
  PR approved or authored from an open recommendation, normal cutover,
  deploy with revert window, max N per run". List each deploy request with
  its schema diff and cutover mode, then wait. Deploy only the requests the
  operator explicitly approves for this run, and verify via schema
  read-back and an Insights follow-up on the target fingerprint. Propose
  per-request aggressive cutover only when the standing authorization names
  it. Propose destructive DDL only when the authorization states a
  runtime-verifiable bound (e.g. "drop only indexes with zero reads in 30
  days, confirmed via Insights at run time"), and show that evidence in the
  plan. Meeting the bound does not replace approval. Where the org requires PR
  approval, check it in addition to operator approval of the plan. Before
  deploying or queueing, confirm the deploy request still has approval for the current
  schema diff; a planetscale-bot "changes since approval" comment or a
  missing queue position means the request needs fresh review. Do not use
  the Vitess parallel deploy lane unless the standing authorization
  explicitly allows `--strategy parallel`; before using it, verify the
  active deploy touches different tables, avoid pairing two
  resource-intensive migrations, and record the throttler settings for both
  deploy requests.
- **Branch hygiene** (weekly): list development branches older than the
  authorized age bound with no open deploy request, propose deleting them,
  and wait. Delete only the branches the operator explicitly approves for
  this run; never touch production, protected, or deletion-protected
  branches, and never disable deletion protection to make a branch eligible
  for hygiene deletion.
  Include the current development branch limit and usage in the report so
  cleanup recommendations are tied to the actual cap.
- **Warn-budget gardener** (weekly): propose warn-mode Traffic Control
  budgets for newly identified expensive slices matching the allowlist, and
  wait. Create only the budgets the operator explicitly approves for this
  run. Report warn counts on existing budgets. Propose enforce mode only when
  the authorization names the specific budget, and enable it only after the
  operator explicitly approves that change for this run.
- **Credential expiry review** (daily): flag expired passwords and service
  tokens using last-used IP, location and network-operator metadata where
  available. Delete only when the authorization names the affected role or
  token and a rotation runbook exists. Require separate confirmation for
  each deletion, rotation and metadata or IP allowlist change. New service tokens require a TTL. Existing tokens
  without expiration must receive a TTL when edited.
