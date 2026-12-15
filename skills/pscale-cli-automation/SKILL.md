---
name: pscale-cli-automation
description: >-
  Use the PlanetScale CLI (pscale) from automated agents with --format json,
  auth check, pscale sql, read-only pscale insights/inspect diagnostics, Query
  Insights report downloads, and per-command --force. Run before other
  PlanetScale skills when driving pscale directly. Use when the user asks to
  automate pscale, run CLI commands headless, diagnose database health, or
  verify pscale auth from an agent.
---

# PlanetScale CLI automation

## Purpose

Teach agents how to invoke `pscale` non-interactively. This skill covers **CLI
conventions only**, including read-only report downloads. Operational workflows
(inventory, safety review, schema recommendations) use the other skills in this
repo — start with `../safe-orchestrator/SKILL.md` for a full
assessment.

Use `pscale` **0.292.0 or later** for the automation features below:
`pscale sql`, `pscale agent-guide`, and structured JSON auth onboarding.

Read the [complete instructions](full-guide.md) before taking any action.
