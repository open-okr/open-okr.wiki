# Backup and restore

## Compose

```sh
cd deploy/docker
./openokr backup
./openokr verify-backup <backup dir>
./openokr restore <backup dir>
```

- `backup` writes an encrypted database dump, an encrypted copy of uploaded files, a manifest and a checksum into `./backups/<UTC timestamp>`. The key is your `OPENOKR_ENCRYPTION_KEY`.
- `verify-backup` loads the backup into a temporary database and checks it, without touching the live one. Exit 0 means pass, 1 a data issue, 2 could not load, 3 a usage error.
- `restore` checks the checksum, decrypts, stops the app, recreates the database, restores files, starts the app and runs migrations. Run `./openokr status` afterwards.

## What else to keep

- `deploy/docker/secrets/`. Without the root key a backup cannot be opened.
- S3 storage, which the helper does not copy.

## Retention
`backup` keeps `OPENOKR_BACKUP_RETENTION` backups (default 7, counted as backups, not days). `upgrade` also prunes the backup directory to the last 3.

## Helm

Set `backup.enabled=true` for a CronJob. `helm test openokr` verifies the newest backup.

## Workspace export

Admin, then Backups produces a checksummed archive sealed with a passphrase of at least 12 characters. Another instance can import it.

## Rollback and platforms

Rollback is a restore. The steps are in the upgrade runbook. The helper uses `sha256sum`, so run it on a Linux host.

## Full details

- [docs/runbooks/restore.md](https://github.com/open-okr/open-okr/blob/main/docs/runbooks/restore.md)
- [docs/runbooks/upgrade.md](https://github.com/open-okr/open-okr/blob/main/docs/runbooks/upgrade.md)
- [docs/admin/operations.md](https://github.com/open-okr/open-okr/blob/main/docs/admin/operations.md)
