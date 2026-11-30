# MCP and external agents

MCP (Model Context Protocol) lets your own AI agent, such as Claude, ChatGPT or Cursor, act as you in OpenOKR. OpenOKR is the server. It makes no outbound AI calls for this.

## Connect

- Endpoint: `/api/mcp` on your instance (streamable HTTP).
- OAuth 2.1 with PKCE for public clients. Authorize at `/oauth/authorize`, token at `/api/mcp/token`, client registration at `/api/mcp/register`. Discovery documents are under `/.well-known/`.
- Or mint an agent token at `/account/api-tokens`. Its prefix is `okr_mcp_`. REST tokens (`okr_rest_`) are refused here, and the reverse.
- Desktop agents without HTTP use standard input and output: `okr login --url <instance> --mcp-token <token>`, then `okr mcp`.

## What the agent can do

- A grant is one user in one workspace. Tool inputs never take a workspace id.
- Scopes are `read`, `write` and `destructive`. A token's scopes are a ceiling for everything it causes.
- Every call acts as you, through the same access checks as the browser.
- Every tool call is logged. Writes and scope refusals are audited.

## Toolsets

The default set is `core`. Pick others with `/api/mcp?toolsets=core,facilitation`. The sets are core, work, facilitation, room, admin and integrations, plus `all`. `search` and `fetch` are in every set. An unknown name returns HTTP 400.

Besides tools the server offers resources (Goal, Cycle, Scorecard, KPI tree, Work Map slice) and prompts (weekly-check-in, review-against-the-canon, prepare-my-review, what-do-i-owe).

## Manage connections

See Account, then Connections, for last use and revocation.

## Full details

- [docs/specification/AI-NATIVE-PLAN.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/AI-NATIVE-PLAN.md) (section 8)
- [docs/design/mcp-toolsets.md](https://github.com/open-okr/open-okr/blob/main/docs/design/mcp-toolsets.md)
- [docs/design/agent-stdio.md](https://github.com/open-okr/open-okr/blob/main/docs/design/agent-stdio.md)
- [contract/mcp.json](https://github.com/open-okr/open-okr/blob/main/contract/mcp.json)
