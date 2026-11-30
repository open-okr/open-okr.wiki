# Upgrade and data changes

OpenOKR never updates itself. You pin a version and upgrade when you choose.

## Compose

```sh
cd deploy/docker
./openokr upgrade
```

The helper:

1. Takes a backup and stops if the backup fails.
2. Prints the rollback steps.
3. Pulls the new image. A failed pull is not fatal.
4. Restarts the app. Migrations run at start under a database lock.
5. Waits for health, then runs pending data changes.

Skip steps with `OPENOKR_SKIP_BACKUP=1`, `OPENOKR_SKIP_PULL=1` or `OPENOKR_SKIP_DATA_CHANGE=1`. Run data changes later with `./openokr data-change`. `./openokr status` lists any still pending.

## Helm

```sh
helm upgrade openokr oci://ghcr.io/open-okr/charts/openokr --reuse-values --version <x>
```

Migrations run in a pre-upgrade hook. Data changes run in a post-upgrade Job. Use `--reset-then-reuse-values` (Helm 3.14 or later) when a release added chart values.

## Policy
- Semantic versioning. Any release upgrades directly to any later release in the same major.
- A new major means stopping at the last release of the current major first.
- Downgrade is not supported once migrations ran. Rollback means restoring the pre-upgrade backup. See [[Backup and restore]].
- A data change is a batched, resumable backfill. It never blocks boot.

## Full details

- [docs/runbooks/upgrade.md](https://github.com/open-okr/open-okr/blob/main/docs/runbooks/upgrade.md)
- [docs/specification/PLAN.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/PLAN.md) (section 5.1)
- [apps/web/CHANGELOG.md](https://github.com/open-okr/open-okr/blob/main/apps/web/CHANGELOG.md)
