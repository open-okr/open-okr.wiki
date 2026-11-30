# Install with Docker Compose

Use this when you want your data on your own machine and one command to run it. The stack has three services: `db` (PostgreSQL 17, not exposed to the host), `app` and `proxy` (Caddy on ports 80 and 443).

## Install

Run the commands in [[Quickstart with Docker]]. Other starts:

```sh
# Other ports (from deploy/docker)
OPENOKR_HTTP_PORT=8080 OPENOKR_HTTPS_PORT=8443 ./openokr up
# Build an image from a checkout (from the repository root)
docker build -f deploy/docker/Dockerfile -t openokr:local .
# Then run it (from deploy/docker)
OPENOKR_IMAGE=openokr:local ./openokr up
```

For a domain with automatic HTTPS, see [[Reverse proxy and HTTPS]].

## Everyday commands (run from deploy/docker)

| Command | Does |
|---|---|
| `./openokr status` | Container state and pending data changes |
| `./openokr logs [service]` | Follow the log. Default is `app`. `proxy` also works |
| `./openokr upgrade` | See [[Upgrade and data changes]] |
| `./openokr backup`, `verify-backup DIR`, `restore DIR` | See [[Backup and restore]] |
| `./openokr rotate-key` | Re-wrap stored secrets under a new root key |
| `./openokr down` | Stop and keep data |
| `./openokr destroy` | Type DELETE to remove every volume |

## Good to know
- The server connects as a database role bound by row-level security. The owner role is used only for migrations and backups.
- `./openokr up` refuses to make new secrets when a database volume exists without `secrets/app.env`, because the root key would be lost.

## Full details

- [docs/install/compose.md](https://github.com/open-okr/open-okr/blob/main/docs/install/compose.md)
- [docs/runbooks/air-gap.md](https://github.com/open-okr/open-okr/blob/main/docs/runbooks/air-gap.md)
- [deploy/docker/openokr](https://github.com/open-okr/open-okr/blob/main/deploy/docker/openokr)
