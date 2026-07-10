---

<!-- MB503-WIKI-UPGRADE-NOTE-START -->
## Existing-instance schema drift workflow

When upgrading an existing Mediabot database, always check the real target configuration.

For example, the Undernet instance uses `mbundernet.conf`, so the first step is not to guess from `install/mediabot.sql`. Generate a migration plan against the actual database:

```bash
perl tools/check_schema_drift.pl --conf=mbundernet.conf --generate-migration
```

Review the generated SQL before applying it. Then validate strict drift:

```bash
perl tools/check_schema_drift.pl --conf=mbundernet.conf --strict --types
```

This is especially important after development work that adds reference data, chansets, tables or columns, such as:

- `DidYouMean` chanset;
- `Factoids` chanset and `FACTOID` table;
- `OnThisDay` chanset;
- `QUOTES.hits` for quote recall rankings.

Fresh installs use the current `install/mediabot.sql`. Existing databases must be migrated to match it.
<!-- MB503-WIKI-UPGRADE-NOTE-END -->
