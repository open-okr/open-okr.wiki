# Try the demo

The repository does not name a public demo address. You build a demo instance yourself, from a checkout, with one script.

## What a demo is

- The same product, with a seeded workspace for a fictional company, Northwind Labs, that holds a full year of OKRs.
- The seeded year is placed on the real calendar. Everything dated on or before today has happened, and nothing after it exists.
- Visitors pick one of up to twelve invented people on the sign-in page and are that person. The people use addresses at northwind.example, a domain reserved so it can never receive mail.
- The shared password is published on purpose: `explore-openokr`.
- Both agents ran once to produce the nudges on screen, then went to sandbox mode, which commits nothing.
- The instance is destroyed and rebuilt on a schedule you set.

## Build one

Needs Docker, Docker Compose and a repository checkout with pnpm.

```sh
OPENOKR_DOMAIN=demo.example.com sh deploy/demo/reset.sh
```

Replace the domain with your own. The script destroys the `openokr-demo` Compose project, including its volumes, before it rebuilds. It takes a few minutes, mostly the seed. To reset on a schedule, run the same script from cron.

## Full details

- [docs/install/demo.md](https://github.com/open-okr/open-okr/blob/main/docs/install/demo.md)
- [docs/scenarios/northwind-year/README.md](https://github.com/open-okr/open-okr/blob/main/docs/scenarios/northwind-year/README.md)
- [deploy/demo/reset.sh](https://github.com/open-okr/open-okr/blob/main/deploy/demo/reset.sh)
