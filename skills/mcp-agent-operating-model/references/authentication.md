## MCP authentication

PlanetScale MCP can authenticate with either interactive OAuth or a service
token. Use OAuth for interactive, human-owned clients when browser login is
available. For CI, scheduled automations, or other headless clients where
browser login is not available, use a service token with only the permissions
the MCP tools need.

For Cursor Cloud Agents, prefer PlanetScale's Cursor OIDC flow over storing a
long-lived PlanetScale token in Cursor secrets. The PlanetScale organization
must have a Cursor trust policy for the Cursor team; the agent then requests a
Cursor OIDC token and exchanges it with the PlanetScale API for a short-lived
service token.

If OIDC is unavailable, use a purpose-limited service token. Scope tokens to
the MCP server and agent loop actually needed: `read_insights_agent` is enough
to list and show Insights Agent runs, while starting, canceling, or changing
Insights Agent schedules needs `write_insights_agent`.

IP-restricted service tokens work with the hosted MCP server at
`mcp.pscale.dev`. The token's IP restrictions are checked against the MCP
client's address, not the MCP server's egress IPs, so list the addresses the
client connects from. Prefer IP restrictions for long-lived MCP service tokens
when the client's egress is stable.

Do not put service token values in `AGENTS.md`, skill output, issue text, PR
descriptions, or logs. Project instructions may name the intended auth method,
required scopes, secret-manager location, and rotation owner, but must not
include the token itself.

For OAuth-authenticated MCP clients, check the organization's **MCP query access**
setting before recommending query tools:

- **No query access** means members cannot grant MCP read or write query tools.
- **Read-only queries** means members can grant read queries but not write queries.
- **Read and write queries** is the default and adds no organization-level query limit.

This setting limits new OAuth authorizations only. Existing authorized MCP
clients keep the access they were granted until they are revoked or
reauthenticated, and schema, Insights, billing, and other non-query tools are
not affected. Service-token MCP clients are not limited by this organization
setting; their own token permissions control access.

## OAuth application posture

When assessing MCP or agent access, include PlanetScale's installed OAuth
applications view in the access review. Organization administrators can open
Settings > OAuth applications > Installed to see third-party apps, how many
people authorized each app, when it was last authorized, and the permissions
the app currently has on organizations, databases, and branches.

Dynamically registered apps, including MCP clients, are hidden by default in
that view. Clear `Hide DCR apps` when inventorying MCP access. MCP clients that
support Client ID Metadata Documents (including Claude, Claude Code, and Codex)
now connect with a metadata document URL as their client ID instead of
dynamic client registration, while other clients still use DCR; review both
kinds and do not assume the DCR filter alone covers every MCP client. Revoking access
removes the app from that organization only; it does not affect other
organizations and users can authorize the app again through its normal flow.
Treat revocation as an approved change, not a default assessment action.
