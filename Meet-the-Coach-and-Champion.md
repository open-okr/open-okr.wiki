# Meet the Coach and Champion

Two AI agent members ship with every workspace. They appear as members of kind "agent".

| | OKR Coach | OKR Champion |
|---|---|---|
| Guards | Quality and practice | Rhythm |
| Does | Reviews drafts against the quality checks, reviews alignment by meaning, watches for divergence and sandbagging, guards the gates | Sends reminders, runs the escalation ladder, ages blockers, opens and closes weekly sessions, sends digests, watches KPIs |
| Runs | On writes, at phase changes, nightly, on demand | Hourly, daily, weekly and per cycle |

## Rules that bind both

- Deterministic first. Nudges, escalations, gates and scores work with the AI provider off. AI only adds language.
- Propose by default. Agents queue proposals in the review inbox, where a person applies or dismisses them. Direct writes need an administrator opt-in per agent. Sandbox mode commits nothing.
- Least privilege. An agent gets access to named spaces, goals and KPI trees only.
- Every proactive message is a recorded nudge with a rule key, a channel and an escalation step. One nudge per subject per member per day, unless the escalation step rises. Quiet hours apply. A snooze never hides a review inbox obligation.

## Escalation ladder (defaults)

1. Due date: the goal owner is nudged.
2. One day overdue.
3. Grace period passed (3 days): the reviewer is told and the goal shows as outdated.
4. Seven days: the space coordinator.
5. Fourteen days: the cycle sponsor, only if the workspace puts the sponsor in its ladders.

The default nudge ceiling is 5 per member per week.

## Full details

- [docs/specification/AI-NATIVE-PLAN.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/AI-NATIVE-PLAN.md) (section 6)
- [docs/design/agents.md](https://github.com/open-okr/open-okr/blob/main/docs/design/agents.md)
- [docs/handbook/numbers.md](https://github.com/open-okr/open-okr/blob/main/docs/handbook/numbers.md)
