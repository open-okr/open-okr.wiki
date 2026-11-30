# What is OpenOKR

OpenOKR runs an organisation's OKRs instead of only storing them. The README sums it up as "Stop storing OKRs. Start running them."

## What makes it different

- **The method is in the product.** The OKR practice (cycle phases, scoring, quality checks, publish gates, alignment health, KPI bands) lives in one document, METHOD.md. It is compiled into a pure library, `packages/method`, with no database, network or AI. A conformance test fails the build when the document and the code disagree.
- **The product is active.** Two agent members ship with every workspace. The OKR Coach guards quality. The OKR Champion guards the rhythm. They nudge, escalate and propose, and every message cites a rule key that resolves to METHOD.md.

## Good to know

- Everything works with AI off. AI drafts, rewrites and judges meaning. It never decides a nudge, a gate or a score.
- Registering is the whole setup. Every setting has a working default.
- Self-hosting has no seat limit and no feature gate. The managed cloud runs the same release.
- You can reach it from the browser, email, Slack, Microsoft Teams, WhatsApp, Telegram, and through any external AI agent over MCP.
- Not built yet: native mobile apps, Gantt charts, time and cost tracking, sprints and story points, real-time co-editing of documents.

## Next

See [[Quickstart with Docker]], [[Core concepts]] and [[Meet the Coach and Champion]].

## Full details

- [README.md](https://github.com/open-okr/open-okr/blob/main/README.md)
- [docs/specification/OVERVIEW.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/OVERVIEW.md)
- [docs/specification/REQUIREMENTS.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/REQUIREMENTS.md) (section 9 lists what is deferred)
- [docs/install/setups.md](https://github.com/open-okr/open-okr/blob/main/docs/install/setups.md) (the four ways to run it)
