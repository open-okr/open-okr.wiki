# Import from CSV or OKRI.io

Two importers exist. Both read their source read-only, run as a dry run unless you add `--write`, and are safe to run twice. Progress, health and scores are recomputed after the load, never copied.

## From a spreadsheet

The wizard is under Admin, then Import. It proposes a column mapping that you confirm, shows a preview and reports each skipped row. From a checkout:

```sh
pnpm import:csv --entity goals --file goals.csv --workspace <slug> --as <member email>
```

Add `--write` when the dry run looks right. Use `--map mapping.json` when headers are not recognisable. `--as` names the member every write is authorised as.

Six entities exist: goals, key-results, kpis, kpi-records, initiatives and tasks. Import them in that order. Cycles, spaces and people do not import from CSV. Templates are on your instance under `/admin/imports/templates/`.

## From FlowyTeam or OKRI.io

The Admin imports page also offers a browser connection to OKRI.io. Setting `OPENOKR_FLOWYTEAM_URL` to `off` hides it. The command line takes a read-only MySQL source:

```sh
pnpm import:flowyteam --source mysql://user:password@host:3306/database --workspace <slug> --as <member email> --company <id>
```

Run it without `--company` to list the companies the source holds. One workspace holds one company for good. `--only <domains>` narrows the run. `--files-root <path>` copies task files from the FlowyTeam server's storage directory. `--accept-broader-visibility` is required for `--write` when imported KPIs had restricted visibility.

## Full details

- [docs/import/README.md](https://github.com/open-okr/open-okr/blob/main/docs/import/README.md)
- [docs/design/flowyteam-connect.md](https://github.com/open-okr/open-okr/blob/main/docs/design/flowyteam-connect.md)
- [docs/specification/TECHNICAL-PLAN.md](https://github.com/open-okr/open-okr/blob/main/docs/specification/TECHNICAL-PLAN.md) (section 7.2, the mapping)
