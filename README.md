# PlanetScale for Google Antigravity

Use [PlanetScale’s hosted MCP server](https://planetscale.com/docs/mcp-server) and database skills in [Google Antigravity](https://antigravity.google). Ask about slow queries, review a schema change, or inspect a database branch.

## Install

You’ll need the Antigravity CLI (`agy`) and a PlanetScale account.

```bash
agy plugin install https://github.com/planetscale/antigravity-plugin
```

1. Start `agy` and enter `/plugin`.
2. Under **Installed**, expand **planetscale** and choose **Sign in**.
3. Sign in to PlanetScale in your browser and choose which organizations and databases to share. Start with read-only access.

### Verify it loaded

```bash
agy plugin list
```

Look for an enabled `planetscale` plugin with skills and one MCP server. Then try this prompt in Antigravity.

> List my PlanetScale organizations.

For more setup details, see the [Antigravity installation guide](https://planetscale.com/docs/mcp-server#antigravity).

## What it adds

- **MCP server** — The plugin connects to `https://mcp.pscale.dev/mcp/planetscale`. Antigravity combines the plugin name (`planetscale`) and server key (`ps`) into `planetscale_ps`.
- **[PlanetScale skills](skills/planetscale/SKILL.md)** — Inspect databases, investigate slow queries with Insights, and run a best-practices assessment.
- **[Database skills](skills/database/SKILL.md)** — Get engine-specific guidance for MySQL, Postgres, Vitess, and Neki.

The skill count in `agy plugin list` includes both indexes and all the guides in [this version’s source list](skill-sources.json).

### Already set up PlanetScale by hand?

If you see duplicate tools, verify that the plugin works first. Then remove only the old PlanetScale entry from `~/.gemini/config/mcp_config.json`.

The short `ps` key keeps the `mcp_<plugin>_<server>_` prefix compact so tool names fit within Gemini’s 64-character limit.

## Skills source and sync

The plugin bundles skills from two upstream repositories.

| Upstream | Vendored path | What it provides |
| --- | --- | --- |
| [`planetscale/skills`](https://github.com/planetscale/skills) | `skills/` | PlanetScale operating and assessment skills |
| [`planetscale/database-skills`](https://github.com/planetscale/database-skills) | `skills/` | Engine skills for MySQL, Postgres, Vitess, and Neki |

Both track `main`. The sync script copies each upstream skill directly under `skills/`, using the frontmatter `name` as the directory name. Antigravity requires each skill's folder name to match its `name`. Operating skills drop the `planetscale-` prefix, and engine skills get a `database-` prefix. Source commit SHAs are recorded in `skill-sources.json`.

Each set has an index skill at `skills/planetscale/SKILL.md` or `skills/database/SKILL.md`, generated from templates in `.github/skill-index/`. Edit the templates to update the indexes.

For guides that exceed Antigravity’s preload limit, the sync script keeps core instructions in `SKILL.md` and moves selected sections to linked files in the skill’s `references/` directory. Run the sync script to regenerate both.

### Local testing

```bash
git clone https://github.com/planetscale/antigravity-plugin.git
cd antigravity-plugin
python3 .github/scripts/sync-skills.py      # refresh vendored skills
agy plugin validate . --strict      # must pass
agy plugin install .                # install your working copy
```

### Automated weekly updates

`.github/workflows/update-skills.yml` runs weekly and on demand. It syncs the upstream skills, checks the vendored layout, and opens a PR when anything changed.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The plugin and its generated indexes use Apache 2.0. The bundled skills retain their upstream MIT license. Both notices are in [LICENSE](LICENSE).
