# Quickstart with Docker

You need a Linux or macOS host with Docker and Docker Compose, 2 CPU cores, 4 GB memory, 20 GB disk, and ports 80 and 443 free.

```sh
git clone https://github.com/open-okr/open-okr.git
cd open-okr/deploy/docker
./openokr up
```

## What happens

1. On first run the helper generates every secret into `./secrets/` (mode 600).
2. It starts the database, the app and a Caddy proxy, then waits for the health check.
3. It prints the address and a setup code such as `ABCD-EFGH-JKMN`.
4. Open the address. The wizard asks for the setup code, then your name, email and a password of at least 12 characters.
5. The account you create becomes the administrator. Registration then closes.

Without a domain it serves plain HTTP on http://localhost. For a real domain with an automatic certificate, see [[Reverse proxy and HTTPS]].

## Pin a release

```sh
OPENOKR_IMAGE=ghcr.io/open-okr/open-okr:0.10.0 ./openokr up
```

The default image is `ghcr.io/open-okr/open-okr:latest`.

## Lost the setup code

Run `grep OPENOKR_SETUP_CODE secrets/app.env`. Back up `secrets/`. It holds the root encryption key, and a backup of the database is useless without it. See [[Backup and restore]].

## Full details

- [docs/install/compose.md](https://github.com/open-okr/open-okr/blob/main/docs/install/compose.md)
- [docs/install/first-run.md](https://github.com/open-okr/open-okr/blob/main/docs/install/first-run.md)
- [README.md](https://github.com/open-okr/open-okr/blob/main/README.md)
