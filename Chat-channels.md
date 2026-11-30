# Chat channels

OpenOKR reaches people where they work. Members link a channel under Account, then Channels. Administrators connect providers under Admin, then Channels.

| Channel | Direction |
|---|---|
| Slack | Outbound and inbound (slash commands, buttons) |
| Microsoft Teams | Outbound and inbound. Needs tenant-admin consent |
| WhatsApp | Outbound and inbound |
| Telegram | Outbound and inbound (inline keyboards) |
| Email | Outbound only |

## Chat commands

Nine commands exist: Check in, Blocker, Resolve, Take, Status, Ack, Commit, Ask (to the copilot) and Snooze. Each maps to one action in the registry, so it follows the same access rules as the browser.

## Safety

- Every inbound message is signature-verified first, matched to a linked member, rate-limited, access-checked and audited with the channel.
- A sender who is not linked gets no reply.
- Quiet hours apply in the member's timezone. Workspace quiet mode silences everything except escalations.
- The channel drivers use plain HTTP and Node crypto. No vendor SDK is loaded.

## Known gap

Posts to a whole space for session reminders and the weekly digest, on the product's own initiative, are not built yet.

## Full details

- [docs/design/channels.md](https://github.com/open-okr/open-okr/blob/main/docs/design/channels.md)
- [docs/specification/AI-NATIVE-PLAN.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/AI-NATIVE-PLAN.md) (section 5)
- [packages/core/src/channels/commands.ts](https://github.com/open-okr/open-okr/blob/main/packages/core/src/channels/commands.ts)
