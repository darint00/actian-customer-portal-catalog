# control-plane-catalog
Customer Portal catalog

## Catalog version

`metadata.version` in `catalog.yaml` is the time of the last commit, in CST (UTC-6), as `year.month.day-HHMMSS` (for
example `2026.12.11-175301`). The Customer Portal shows it on the Catalog and Settings pages, so a later version always means a
newer catalog. A pre-commit hook sets it on every commit, whichever files the commit changes. It uses CST all
year (no daylight saving), so the clock never repeats an hour and commits made in any time zone still sort in order.

Enable the hook once in each clone:

```bash
git config core.hooksPath .githooks
```

Edits made in the GitHub web editor don't run the hook, so set the version by hand there (`TZ=CST6 date +%Y.%m.%d-%H%M%S`).
