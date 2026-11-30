# Contributing

The most useful contribution is a report from a real install. Open an issue first for anything large. Say on the issue that you are starting, because nobody assigns work.

## Set up

Needs Node.js 22 (not 23 or later), Corepack and a PostgreSQL.

`pnpm db:up` starts a test PostgreSQL in Docker on port 55432.

```sh
corepack enable
pnpm install
pnpm db:up
cp .env.example apps/web/.env
docker exec openokr-test-postgres-1 psql -U postgres -c "CREATE DATABASE openokr;"
DATABASE_URL=postgres://postgres:postgres@localhost:55432/openokr pnpm db:migrate
pnpm dev
```

The app is at http://localhost:3000, and an empty database sends you to the setup wizard. The env file lives in `apps/web/`.

## Make a change

1. One change per branch, named `fix/`, `feat/`, `docs/` or `chore/`, from `main`.
2. Write tests first. Implement. Run `pnpm test:changed` and `pnpm check:fast`.
3. Sign off every commit with `git commit -s`. Add a changeset with `pnpm changeset`, or `pnpm changeset --empty` when no user can notice the change.
4. Open a pull request. CI runs the full suites.

Design first, and wait for approval, for a new subsystem, a schema change or a security or access change. Changes to METHOD.md are owner decisions.

## Legal

- Licence: AGPL-3.0. Contributions are licensed the same way.
- CONTRIBUTING.md describes a contributor licence agreement, signed once through a bot on your first pull request. You keep your copyright.
- Sign-off and the agreement are two separate requirements.
- Report a security problem through GitHub private vulnerability reporting, never a public issue.

## Full details

- [CONTRIBUTING.md](https://github.com/open-okr/open-okr/blob/main/CONTRIBUTING.md)
- [CLAUDE.md](https://github.com/open-okr/open-okr/blob/main/CLAUDE.md) (change loop, hard rules, full command list)
- [docs/specification/CI-GATES.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/CI-GATES.md)
- [GOVERNANCE.md](https://github.com/open-okr/open-okr/blob/main/GOVERNANCE.md)
- [docs/runbooks/good-first-issues.md](https://github.com/open-okr/open-okr/blob/main/docs/runbooks/good-first-issues.md)
