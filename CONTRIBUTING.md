# Contributing

Thanks for contributing to the PlanetScale Antigravity plugin.

## Skill changes

Submit PlanetScale operating skill changes to [`planetscale/skills`](https://github.com/planetscale/skills) and database skill changes to [`planetscale/database-skills`](https://github.com/planetscale/database-skills). The [shared builder](https://github.com/planetscale/skills/blob/main/.github/plugin-sync.md) generates the copies under `skills/`.

## Before opening a pull request

Run Antigravity's validator from the repository root. It must pass in strict mode:

```bash
agy plugin validate . --strict
```

## Pull requests

- Keep changes focused and sign commits.
- Describe the change and the validation performed.
- Pin GitHub Actions to full-length commit SHAs.
- Do not include credentials, tokens, customer data, or other sensitive information.
