# Command line okr

The `okr` command line is generated from the same contract as the REST API. It reads `contract/cli.json` and holds no domain code. From a checkout, run it as `pnpm okr`.

## Sign in

```sh
pnpm okr login --url https://okr.example.com
```

The command prints a link. Someone approves it at `/account/device`, and the token lands in your profile. To store a token you already made at `/account/api-tokens`, add `--token <token>`. `--scopes` narrows what is asked for. The default is read and write, never destructive. `--no-browser` skips opening a browser.

## Use it

```sh
pnpm okr help
pnpm okr goals list --help
pnpm okr workspace overview
```

The pattern is `okr <domain> <verb> [--flag value]`. `--validate` runs a write and rolls it back.

## Other commands

| Command | Does |
|---|---|
| `okr profiles` | List stored profiles |
| `okr logout [--profile name]` | Remove a profile |
| `okr mcp [--profile name]` | Bridge a desktop agent's standard input and output to the MCP endpoint. See [[MCP and external agents]] |

## Exit codes

- 2: a usage error, decided before anything is sent.
- 1: the instance refused the request.

## Full details

- [docs/api/README.md](https://github.com/open-okr/open-okr/blob/main/docs/api/README.md)
- [packages/cli/src/run.ts](https://github.com/open-okr/open-okr/blob/main/packages/cli/src/run.ts) (the built-in commands)
- [contract/cli.json](https://github.com/open-okr/open-okr/blob/main/contract/cli.json)
