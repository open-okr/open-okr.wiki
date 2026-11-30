# Configuration and settings

Nothing has to be configured before the product works. Every setting has a default. Instance settings live in the database, with environment variables as the first value. A saved value wins over the variable for most settings. The app checks its environment at boot and exits naming a wrong variable.

## Where to put variables

- Compose: add them to `deploy/docker/secrets/app.env`, then run `./openokr up`.
- Helm: use chart values for common ones, `extraEnv` for others and `extraEnvFrom` for secrets.

## Variables you are likely to meet

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Required. The app's database connection |
| `DATABASE_ADMIN_URL` | Optional owner-role connection for migrations and backups |
| `BETTER_AUTH_SECRET` | Session and authenticator secret. A placeholder is refused in production |
| `BETTER_AUTH_URL` | The public URL |
| `OPENOKR_ENCRYPTION_KEY` | Root key that seals stored credentials. Keep it with your backups |
| `OPENOKR_REGISTRATION` | `open`, `company_domains` or `invite_only` |
| `OPENOKR_MAIL_TRANSPORT` | Defaults to `console`, which logs mail instead of sending it |
| `OPENOKR_AI_PROVIDER`, `OPENOKR_AI_API_KEY` | AI is off until a provider is set |
| `OPENOKR_SCHEDULER`, `OPENOKR_RELAY` | `on`, `off` or `elsewhere` |
| `OPENOKR_TRUSTED_PROXIES`, `OPENOKR_CLIENT_ADDRESS_HEADER` | See [[Reverse proxy and HTTPS]] |
| `OPENOKR_UPDATE_CHECK` | On by default. Asks GitHub once a day and sends nothing about the instance. `off` disables it |

Admin screens cover members, roles, practice settings, branding, channels, audit and backups.

## Full details

- [docs/admin/settings.md](https://github.com/open-okr/open-okr/blob/main/docs/admin/settings.md)
- [docs/admin/README.md](https://github.com/open-okr/open-okr/blob/main/docs/admin/README.md)
- [docs/admin/security.md](https://github.com/open-okr/open-okr/blob/main/docs/admin/security.md)
- [docs/specification/TECHNICAL-PLAN.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/TECHNICAL-PLAN.md) (section 4.14, the settings map)
