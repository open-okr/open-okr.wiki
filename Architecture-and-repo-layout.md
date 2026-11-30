# Architecture and repo layout

Figures on this page are as of 0.10.0.

```mermaid
flowchart LR
  Browser["Browser UI<br/>Next.js + React"] -->|server actions, callAction| Web
  Ext["External agent / REST client / CLI"] -->|/api/mcp, /api/v1| Web
  Chat["Slack, Teams, WhatsApp, Telegram"] -->|signed webhooks| Web
  subgraph Web[apps/web]
    Routes[Routes + API]
    Sched["Scheduler host<br/>+ outbox relay"]
  end
  Routes --> Reg["Action registry<br/>packages/core"]
  Reg --> Op["Operation pipeline<br/>authorise, change, activity, audit, outbox"]
  Op --> DB[("PostgreSQL<br/>RLS, pg-boss, optional pgvector")]
  Reg --> Method["packages/method<br/>pure OKR canon"]
  Sched --> Agents["packages/agents<br/>Coach, Champion"]
  Sched --> Relay[Outbox relay]
  Relay --> Ports["packages/adapters<br/>mail, channels, AI, storage, billing"]
  Agents --> Reg
  Reg -. generates .-> Contract["contract/openapi.json<br/>cli.json, mcp.json"]
```

## Layout

| Path | Role |
|---|---|
| `apps/web` | Next.js app: screens, internal API, REST, MCP endpoint, channel webhooks, scheduler host |
| `packages/method` | The OKR canon as data and pure functions. No I/O |
| `packages/core` | Domain logic, Operation pipeline, action registry, access checks, engines, rich text, import engines |
| `packages/db` | Drizzle schema, migrations, row-level security, data-change runner |
| `packages/adapters` | Ports and drivers. The only place vendor SDKs live. Outbox relay |
| `packages/agents` | Agent run state machines, schedules, AI capabilities |
| `packages/importer` | Import command line and the FlowyTeam MySQL source |
| `packages/cli` | The `okr` command line |
| `packages/ui`, `packages/formats`, `packages/config`, `packages/test-support` | Shared components, format rules, environment schema, test factories |
| `deploy/` | Docker Compose, Helm chart, demo and staging overlays |
| `contract/` | Generated OpenAPI, CLI and MCP artifacts |

## Rules that shape the code

- **Operation pipeline.** Every write is one transaction: the change, the activity row, the audit row and an outbox row commit together. Side effects only leave through the outbox.
- **Tenant floor.** Every business table has `workspace_id` and a row-level security policy. The app role cannot bypass it.
- **One access check.** Authorisation goes through one `can()` and one access-aware getter. A role raises access and never lowers it.
- **One registry.** Reads and writes are defined once. REST, OpenAPI, the CLI, MCP tools and chat commands are generated from it, and CI fails on drift.
- **Adapters.** Vendor SDKs never appear outside `packages/adapters`.
- **Pure method.** `packages/method` has no database, network, framework or AI.

## Stack and figures (as of 0.10.0)

Next.js 16, React 19, TypeScript 7, Node 22, pnpm 11, Drizzle, PostgreSQL 17, pg-boss, Better Auth, Zod 4, Tailwind 4, TipTap, Vitest, Playwright, Biome. One app and 11 packages. The registry holds 479 actions. The generated artifacts list 479 REST operations and 479 CLI commands. The MCP catalogue exposes 395 tools, 5 resources and 4 prompts. Ten interface languages ship.

## Full details

- [docs/specification/PLAN.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/PLAN.md)
- [docs/specification/TECHNICAL-PLAN.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/TECHNICAL-PLAN.md)
- [docs/design/operation-pipeline.md](https://github.com/open-okr/open-okr/blob/main/docs/design/operation-pipeline.md)
- [docs/specification/DATABASE.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/DATABASE.md)
- [CLAUDE.md](https://github.com/open-okr/open-okr/blob/main/CLAUDE.md)
