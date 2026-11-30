# AI providers and privacy

AI is off until a provider is configured. The method, nudges, gates and scores work without it. AI adds drafting, rewriting, semantic judgement and language. Every AI control is hidden or disabled when no provider is set.

## Providers

Anthropic, OpenAI, Google, OpenRouter, Ollama and any OpenAI-compatible endpoint. Features ask for a tier (fast, balanced, deep or embed) and never a model, so you can map tiers to the models you prefer.

Set a provider under Admin, then AI, or with `OPENOKR_AI_PROVIDER`, `OPENOKR_AI_API_KEY` and `OPENOKR_AI_BASE_URL`. Key order for a call: the user's key, then the workspace, then the deployment, then off. A personal key answers only that person's own requests.

## Privacy controls

- Provider keys and channel credentials are envelope-encrypted and decrypted server-side only. They are never logged.
- Egress level: all, assists only, or none.
- Redaction of email addresses and phone numbers before a call.
- A host allow-list for outbound requests.
- Budgets per user, per agent and per workspace. A hard cap halts a run.
- The update check sends nothing about your instance. Telemetry is off by default.

## Air-gapped installs

Use Ollama or no provider. `pnpm check:air-gap` checks the source against the air-gap checklist.

## Quality of AI features

Prompts are versioned. A prompt change must pass an evaluation set before it saves. `pnpm ai:evaluate` runs the sets on a mock provider and costs nothing. Adding `--provider` and `--model` with a key makes real calls that cost money.

## Full details

- [docs/specification/AI-NATIVE-PLAN.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/AI-NATIVE-PLAN.md)
- [docs/runbooks/air-gap.md](https://github.com/open-okr/open-okr/blob/main/docs/runbooks/air-gap.md)
- [docs/design/ai-provider-driver-contract.md](https://github.com/open-okr/open-okr/blob/main/docs/design/ai-provider-driver-contract.md)
- [docs/design/ai-credits.md](https://github.com/open-okr/open-okr/blob/main/docs/design/ai-credits.md)
- [docs/admin/settings.md](https://github.com/open-okr/open-okr/blob/main/docs/admin/settings.md)
