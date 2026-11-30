# Glossary

| Term | Meaning |
|---|---|
| Action registry | The single list of reads and writes that REST, the CLI, MCP and chat are generated from |
| Aspirational OKR | A stretch OKR. An average score near 0.7 is expected. The default |
| Blocker | A typed impediment with an owner and a next action |
| Check-in | A narrative snapshot of a goal: status, confidence and a note |
| Committed OKR | An OKR expected to score 1.0. A miss needs an explanation |
| Confidence | A forward-looking belief from 0.0 to 1.0 |
| Cycle | The time box OKRs are set and scored in |
| Data change | A batched, resumable backfill, kept apart from schema migrations |
| Health | Derived status of a goal or KPI. Never typed by hand |
| KPI | A measured indicator with a health corridor |
| Nudge | A recorded proactive message with a rule key and an escalation step |
| Operation pipeline | The one transactional write path |
| Outbox | Rows written in the same transaction as a change. A relay delivers them afterwards |
| Practice profile | A named starting point for the method's settings, such as Governed |
| Progress | Backward-looking movement from baseline to target |
| Publish gate | A check that runs when OKRs go live |
| Recovery OKR | An objective drafted from an unhealthy KPI's drivers |
| RLS | Row-level security. The database refuses rows from other workspaces |
| Rule key | An ID such as OBJ-1 that a message cites. It resolves to METHOD.md |
| Sandbox | An agent mode that simulates actions and commits nothing |
| Score | The final 0.0 to 1.0 judgement at the close |
| Space | A team's home |
| Workspace | The tenant. One company per workspace |

## Full details

- [docs/specification/METHOD.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/METHOD.md)
- [docs/handbook/README.md](https://github.com/open-okr/open-okr/blob/main/docs/handbook/README.md)
- [packages/method/src/terminology.ts](https://github.com/open-okr/open-okr/blob/main/packages/method/src/terminology.ts)
