# Troubleshooting

Start with `./openokr status` and `./openokr logs`. The public endpoint `/api/status` shows database, relay and scheduler state without signing in.

| Symptom | What to do |
|---|---|
| "the application did not become healthy in 180s" | Run `./openokr logs`. A database that cannot start and a bad `DATABASE_URL` look the same |
| "Ports are not available ... address already in use" | Something else uses port 80 or 443. Use `OPENOKR_HTTP_PORT=8080 OPENOKR_HTTPS_PORT=8443 ./openokr up` |
| "the application is healthy but the proxy is ..." | Run `./openokr logs proxy` |
| The browser cannot reach it | Check a firewall between you and the host |
| The wizard says setup is already done | Someone claimed the instance. Sign in or ask for an invitation |
| "That setup code is not right" | Read it again with `grep OPENOKR_SETUP_CODE secrets/app.env` |
| `/api/health` returns 503 | The database is unreachable. Run `docker compose logs db` |
| No nudges, no agent runs | `/api/status` shows the scheduler state. Check whether `OPENOKR_SCHEDULER=off` is set |
| Every visitor hits the sign-in limit | See [[Reverse proxy and HTTPS]] |
| Upgrade failed in a migration | Roll back by restoring the backup the upgrade printed. See [[Upgrade and data changes]] |
| Mail never arrives | The default transport only logs mail. Set `OPENOKR_MAIL_TRANSPORT` and the host variables |

If you suspect the root key leaked, run `./openokr rotate-key` and re-issue any provider or channel credential stored at the time.

Report a defect at https://github.com/open-okr/open-okr/issues with your version and the error text. Report a security problem through GitHub private vulnerability reporting.

## Full details

- [docs/runbooks/incident.md](https://github.com/open-okr/open-okr/blob/main/docs/runbooks/incident.md)
- [docs/install/compose.md](https://github.com/open-okr/open-okr/blob/main/docs/install/compose.md)
- [docs/runbooks/observability.md](https://github.com/open-okr/open-okr/blob/main/docs/runbooks/observability.md)
