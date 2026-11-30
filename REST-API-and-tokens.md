# REST API and tokens

Everything a person can do in the browser, a program can do over REST. There is one action registry. The browser, REST, the command line, the agent tools and the chat commands are all projections of it, with the same access rules.

## Make a token

Open **API tokens** in the avatar menu (`/account/api-tokens`) and create one.

| Property | Detail |
|---|---|
| Audience | REST for `/api/v1`, or AI agent for the MCP endpoint. Each is refused at the other's door |
| Scopes | `read`, `write`, `destructive`. The form starts with `read` only |
| Shown | Once. Stored hashed |
| Expiry | Set in days, or none |
| Revoke | Immediate |

A caller that arrived with a token cannot mint or revoke tokens. Do that signed in.

## Call it

```sh
curl -H "Authorization: Bearer $OPENOKR_TOKEN" \
  https://okr.example.com/api/v1/goals/list
```

Paths follow `/api/v1/<domain>/<verb>`. Lists use cursor pagination. Errors are typed. Add `?validate=true` to a write to run it and roll it back.

## The reference

- Your instance serves the live OpenAPI document at `/api/v1/openapi.json`.
- The same document is committed as `contract/openapi.json`, and a generated reference page lists every action.

## Full details

- [docs/api/README.md](https://github.com/open-okr/open-okr/blob/main/docs/api/README.md)
- [docs/api/reference.md](https://github.com/open-okr/open-okr/blob/main/docs/api/reference.md)
- [docs/design/api-contract.md](https://github.com/open-okr/open-okr/blob/main/docs/design/api-contract.md)
- [docs/design/token-scope-ceiling.md](https://github.com/open-okr/open-okr/blob/main/docs/design/token-scope-ceiling.md)
