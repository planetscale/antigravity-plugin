# PlanetScale Antigravity Plugin

Plugin for installing the [PlanetScale MCP server](https://planetscale.com/docs/mcp-server), [PlanetScale Skills](https://github.com/planetscale/skills), and [Database Skills](https://db-skills.com/) into [Google Antigravity](https://antigravity.google).

## What it adds

- **MCP server:** `planetscale`, PlanetScale's hosted MCP server at `https://mcp.pscale.dev/mcp/planetscale`. It reads your organizations, databases, branches, schema, and Insights, and can run queries you approve.
- **Skills:** 21 skills. Fifteen PlanetScale operating skills (for example `safe-orchestrator`, `readonly-inventory`, `query-insights-and-tags`), four Database Skills (`database-mysql`, `database-postgres`, `database-vitess`, `database-neki`), and an index skill for each set (`planetscale`, `database`).

## Prerequisites

- The Antigravity CLI (`agy`). The steps below use it.
- A PlanetScale account

## Install

```bash
agy plugin install https://github.com/planetscale/antigravity-plugin
```

Then sign in to PlanetScale:

1. Start `agy` and run `/plugin`.
2. Expand **planetscale** under **Installed** and choose **Sign in**.
3. In the browser, approve access on PlanetScale's consent screen. You can choose no access, read-only, or full access for each organization or database.

### Already set up PlanetScale by hand?

Antigravity prefixes plugin servers with the plugin name, so the plugin's server (`planetscale_ps`) doesn't clash with a `planetscale` entry in your own `~/.gemini/config/mcp_config.json`. Once the plugin's server is signed in and working, you can remove your own entry so the agent doesn't see two copies of the same tools.

The plugin names its server `ps` rather than `planetscale` on purpose. Antigravity puts `mcp_<plugin>_<server>_` in front of every tool name, and Gemini caps tool names at 64 characters, so a longer server name pushes some PlanetScale tools over the limit and Antigravity silently drops them.

### Verify it loaded

```bash
agy plugin list
```

`planetscale` should show **21 skills, 1 MCP server**. In a session, ask "List my PlanetScale organizations" to check the MCP connection.

## Skills source and sync

This plugin vendors skills from two upstream repositories:

| Upstream | Vendored path | What it provides |
| --- | --- | --- |
| [`planetscale/skills`](https://github.com/planetscale/skills) | `skills/` | PlanetScale operating and assessment skills |
| [`planetscale/database-skills`](https://github.com/planetscale/database-skills) | `skills/` | Engine skills for MySQL, Postgres, Vitess, and Neki |

Both track `main`. The sync script copies each upstream skill directly under `skills/`, using the frontmatter `name` as the directory name. Antigravity requires each skill's folder name to match its `name`. Operating skills drop the `planetscale-` prefix, and engine skills get a `database-` prefix. Source commit SHAs are recorded in `skill-sources.json`.

Each set has an index skill at `skills/planetscale/SKILL.md` or `skills/database/SKILL.md`, generated from templates in `skill-index/`. Edit the templates, not the rendered indexes.

### Local testing

For a local preview, use the [shared builder](https://github.com/planetscale/skills/blob/main/.github/plugin-sync.md) in a disposable checkout.

```bash
git clone https://github.com/planetscale/antigravity-plugin.git
cd antigravity-plugin
agy plugin validate . --strict      # must pass
agy plugin install .                # install your working copy
```

### Weekly updates

The [shared workflow](https://github.com/planetscale/skills/actions/workflows/sync-plugins.yml) checks both upstream repositories every Monday at 09:00 UTC. It opens or refreshes one PR containing the updated skills, MCP configuration, changelog and patch version when something changes. Make skill edits upstream.

On merge, Release Please tags the change and the release workflow uploads the plugin archive.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

This project is licensed under the [Apache License 2.0](LICENSE).
