# Release 3.3 and upgrade notes

This page is the central operational reference for the **Mediabot 3.3 stable
release**.

Detailed command behavior, configuration keys, database tables, plugins, radio,
monitoring and troubleshooting are documented on their own pages. This page
keeps only release identity, upgrade sequencing, compatibility information,
validation evidence and rollback guidance.

---

## Release status

| Item | Value |
|---|---|
| Current stable release | `3.3` |
| Release date | 2026-07-12 |
| Git tag | `3.3` |
| Release commit | `129d61362bbdfe9949adec42cdd8b585bdd5b93a` |
| Previous stable release | `3.1` |
| Next development line | `3.4dev` |
| Archive root | `mediabot_v3-3.3/` |
| Archived paths | 824 |

Mediabot uses odd minor versions for stable releases and even minor versions
for development lines.

```text
3.1      previous stable release
3.3      current stable release
3.4dev   next development line
```

The 3.3 wiki describes the stable release. Future development-only behavior
must be labelled explicitly instead of silently changing stable instructions.

---

## Official release assets

GitHub release:

- https://github.com/teuk/mediabot_v3/releases/tag/3.3

Official mirror:

- https://teuk.org/downloads/mediabot/mediabot_v3-3.3.tar.gz
- https://teuk.org/downloads/mediabot/mediabot_v3-3.3.tar.xz
- https://teuk.org/downloads/mediabot/mediabot_v3-3.3-FILES.txt
- https://teuk.org/downloads/mediabot/mediabot_v3-3.3-RELEASE.txt
- https://teuk.org/downloads/mediabot/mediabot_v3-3.3-SHA256SUMS
- https://teuk.org/downloads/mediabot/mediabot_v3-3.3-SHA512SUMS

The canonical release assets are the attached `mediabot_v3-3.3.*` files, not
GitHub's automatically generated “Source code” archives.

### SHA-256

```text
b09bf6b003b18780fbc1d8ad9791fbd42b11741f2c603e17af867c3bd2ac42ca  mediabot_v3-3.3.tar.gz
268ae18c5c1dc8d55886ceb1865ff5e19d42dfef41d88b84b549594d75431fd1  mediabot_v3-3.3.tar.xz
```

### SHA-512

```text
c7e2bb0073551b63d40c1f1f5bbe7e55b25d5c036855059f2dce360b4bd8f1032f48e404394fdc8f8174d639d3918ee28dc9dfaa7b51a7c6add197886b0f9c6e  mediabot_v3-3.3.tar.gz
1852067eaec0dcb34a61cd935e96aa6bdf3c0a5a11fa35fec40f23f1dcf206ccd2dd48d811282ee7f014f2fe18c7f25b53117312c5649484c234ec6349a8df8d  mediabot_v3-3.3.tar.xz
```

Verify downloaded files from the same directory:

```bash
sha256sum -c mediabot_v3-3.3-SHA256SUMS
sha512sum -c mediabot_v3-3.3-SHA512SUMS
```

---

## 3.3 at a glance

The 3.3 stable line closes the 3.2 development cycle with work in five broad
areas.

### User and community features

- delayed `tell` messages delivered on the recipient's next JOIN or speech;
- guarded “Did you mean?” command suggestions;
- persistent channel factoids;
- offline unit conversion;
- achievement counts in user statistics;
- `onthisday` history and optional daily digests;
- quote hall of fame using recall counters;
- channel milestones and ETA;
- richer `seen`, `mood` and bounded AI recap output.

See:

- [Using Mediabot](Using-Mediabot)
- [Public commands](Public-commands)
- [Social features and community analytics](Social-features-and-community-analytics)

### Installation and upgrade safety

- complete atomic configuration generation from `mediabot.sample.conf`;
- active-key coverage audit;
- CPAN-only Perl dependency validation;
- fail-closed existing-database workflow;
- table, column, type, reference-data and index drift checks;
- corrected MariaDB application-user creation;
- fresh schema and migration index alignment.

See:

- [Installation](Installation)
- [Configuration](Configuration)
- [Database model](Database-model)

### Security and integrity

- bcrypt lazy migration after successful authentication;
- eleven release security invariants;
- startup loading of all Mediabot modules;
- cross-module method resolution;
- dispatch-handler resolution;
- stronger secret masking, IRC sanitisation and external execution boundaries.

See:

- [Testing](Testing)
- [Partyline](Partyline)
- [Troubleshooting](Troubleshooting)

### Runtime and integration reliability

- trivia worker lifecycle repair;
- asynchronous DNS hardening;
- channel-case normalisation;
- SQL quoting fixes;
- UTF-8-safe URL encoding, matching and truncation;
- URL preview fast paths and safer Chromium fallbacks;
- guarded Perl/Python/Tcl script bridge;
- radio, metrics and multi-instance operational improvements.

See:

- [Plugin and script bridge](Plugin-and-script-bridge)
- [Radio integration](Radio)
- [Monitoring with Prometheus and Grafana](Monitoring-with-Prometheus-and-Grafana)

### Reproducible release packaging

- exact annotated Git tag as the build source;
- deterministic gzip and xz compression;
- tracked `contrib/` and `plugins/` included;
- runtime/local files excluded;
- archive extraction and content checks;
- SHA-256 and SHA-512 manifests.

The complete feature-by-feature release description remains attached to the
[GitHub release](https://github.com/teuk/mediabot_v3/releases/tag/3.3).

---

## Source-of-truth map

Use the narrowest authoritative source instead of copying instructions between
pages.

| Topic | Source of truth |
|---|---|
| Stable release identity and assets | Git tag `3.3`, GitHub release and this page |
| Fresh installation | [Installation](Installation) |
| Configuration keys and defaults | `mediabot.sample.conf` and [Configuration](Configuration) |
| Fresh schema | `install/mediabot.sql` |
| Existing-database migration order | `install/migrations/README.md` |
| Database structure | [Database model](Database-model) |
| Public command syntax | [Public commands](Public-commands) |
| Runtime validation | [Testing](Testing) |
| Long-running service operation | [Running with systemd](Running-with-systemd) |
| Failures and recovery | [Troubleshooting](Troubleshooting) |

---

## Fresh install versus upgrade

These are different operations.

### Fresh installation

A fresh 3.3 installation should use one official archive or the exact Git tag,
then run:

```bash
./configure
```

The fresh installer loads the current `install/mediabot.sql` schema. Historical
migrations must not be applied blindly afterwards.

Follow [Installation](Installation).

### Existing installation

An existing database may be missing tables, columns, seed rows, types or
indexes introduced during the 3.2 development cycle.

An upgrade must therefore use the real target configuration and database. Do
not decide the migration state by reading only `install/mediabot.sql`.

---

## Safe upgrade sequence

### 1. Record and back up the instance

Record:

- current code path and commit;
- configuration path;
- database name;
- service name;
- IRC network and instance-specific ports;
- charset and retention policy.

Back up the code, configuration and database before changing anything.

Example:

```bash
mkdir -p /home/backupwws/mediabot_upgrade

tar -czf \
  /home/backupwws/mediabot_upgrade/mediabot_code_$(date +%Y%m%d_%H%M%S).tar.gz \
  /home/mediabot/mediabot_v3

mysqldump \
  -u root \
  -p \
  --default-character-set=utf8mb4 \
  mediabot \
  > /home/backupwws/mediabot_upgrade/mediabot_db_$(date +%Y%m%d_%H%M%S).sql
```

Adjust paths and the database name for the actual instance.

### 2. Prepare a separate 3.3 candidate tree

Do not overwrite a running tree in place before validation.

Use one official archive or clone/check out the exact `3.3` tag. Keep the old
tree available for rollback.

### 3. Preserve and synchronise configuration

Never replace a production configuration with `mediabot.sample.conf`.

Use the supported wizard:

```bash
./configure --config mediabot.conf
```

Configuration-only synchronisation:

```bash
./configure --config mediabot.conf --sync-only
```

The preservation-first workflow:

- creates a timestamped backup;
- preserves current values and secrets;
- adds missing safe defaults;
- keeps custom keys and sections;
- normalises duplicate active keys;
- does not apply generated migration SQL automatically.

Review instance-specific values such as:

```text
database name/user/password
IRC network and server credentials
charset mode
retention settings
log and PID paths
Partyline port and status path
metrics bind and port
radio paths and policy
API keys
```

### 4. Generate a database plan

Run the drift checker against the configuration that points to the **real
target database**:

```bash
perl tools/check_schema_drift.pl \
  --conf=mediabot.conf \
  --generate-migration \
  --types \
  --indexes
```

For another instance, use its own config file, for example:

```bash
perl tools/check_schema_drift.pl \
  --conf=mbundernet.conf \
  --generate-migration \
  --types \
  --indexes
```

Review the generated SQL. Do not apply it automatically.

### 5. Review the ordered migrations

The authoritative order is:

```text
install/migrations/README.md
```

The complete 3.3 migration sequence is:

```text
20260502_channel_ban.sql
20260502_user_seen.sql
mediabot_fun_commands_migration_20260512.sql
20260515_claude_chanset.sql
20260521_trivia_scores_note.sql
20260603_karma_log.sql
20260604_achievement_announce_chanset.sql
20260604_chansets_mb115_mb118.sql
20260706_channel_log_channel_ts.sql
20260707_channel_report_chanset.sql
20260707_didyoumean_chanset.sql
20260707_factoid.sql
20260707_factoids_chanset.sql
20260708_onthisday_chanset.sql
20260708_onthisday_digest_chanset.sql
20260710_quotes_hits.sql
```

Apply only what the target database requires, in chronological order.

Important late-release additions include:

| Migration | Purpose |
|---|---|
| `20260706_channel_log_channel_ts.sql` | Composite channel/time index |
| `20260707_channel_report_chanset.sql` | Per-channel report gate |
| `20260707_didyoumean_chanset.sql` | Command-suggestion gate |
| `20260707_factoid.sql` | `FACTOID` table |
| `20260707_factoids_chanset.sql` | Per-channel factoid gate |
| `20260708_onthisday_chanset.sql` | `OnThisDay` flag |
| `20260708_onthisday_digest_chanset.sql` | Opt-in daily digest flag |
| `20260710_quotes_hits.sql` | Quote recall counter and index |

### 6. Validate strict drift

After migration work:

```bash
perl tools/check_schema_drift.pl \
  --conf=mediabot.conf \
  --strict \
  --types \
  --indexes
```

A successful structural check is required before starting the upgraded bot.

### 7. Run release checks

At minimum:

```bash
perl -I. -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
perl t/test_commands.pl --verbose
perl tools/security_audit.pl --quiet
perl tools/startup_integrity_check.pl
```

Run live tests where a dedicated IRC test environment exists.

See [Testing](Testing) for the complete workflow.

### 8. Start in foreground

```bash
perl mediabot.pl --conf=mediabot.conf
```

Verify:

- configuration and database loading;
- IRC connection and channel JOINs;
- network authentication;
- register/login/status/uptime/help;
- public and private routing;
- URL handling;
- Partyline;
- metrics and radio when enabled;
- clean shutdown.

### 9. Switch the systemd instance

Only after foreground validation:

```bash
systemctl restart mediabot@dev
systemctl status mediabot@dev --no-pager
journalctl -u mediabot@dev -n 80 --no-pager
```

Use the real instance name, such as `mediabot@undernet`, where applicable.

---

## 3.3 database and configuration changes

### Configuration coverage

The validated fresh installation generated and audited:

```text
active sample keys : 125
configured keys    : 125
missing defaults   : 0
custom/extra keys  : 0
duplicate keys     : 0
safety warnings    : 0
```

`mediabot.sample.conf` remains the configuration source of truth.

### New or newly required channel flags

The 3.3 reference data includes, among others:

```text
AchievementAnnounce
Games
ChannelReport
DidYouMean
Factoids
OnThisDay
OnThisDayDigest
```

Missing seed rows can break features even when table structure is otherwise
correct. The drift workflow checks reference data as well as structure.

### Important schema additions

- `FACTOID` stores per-channel shared facts;
- `QUOTES.hits` tracks quote recall;
- `idx_quotes_channel_hits` supports quote rankings;
- `idx_channel_log_channel_ts` supports history and analytics queries;
- `KARMA_LOG`, `TRIVIA_SCORES` and `NOTE` are part of the current reference
  schema.

See [Database model](Database-model) for the structure. Use the SQL files as
the exact source of types and defaults.

---

## Release validation evidence

The 3.3 release was accepted after the following checks.

### Fresh installation

- complete Debian 13 fresh installation;
- atomic `mediabot.conf` creation;
- 125/125 active configuration keys;
- MariaDB schema and application-user creation;
- application-user connection verification;
- strict database validation.

### Security

```text
Verdict: GO — all 11 security invariants hold.
```

### Startup integrity

```text
41/41 modules loaded
80 cross-module methods resolved
197 dispatch handlers resolved
```

### Release packaging

- annotated tag `3.3` resolved to
  `129d61362bbdfe9949adec42cdd8b585bdd5b93a`;
- gzip and xz streams validated;
- SHA-256 and SHA-512 manifests validated;
- `contrib/` and `plugins/` included;
- `commit.sh`, `mediabot.conf`, `mp3/` and `node_modules/` excluded;
- 824 archived paths;
- deterministic compression settings recorded in the release metadata.

---

## Compatibility and operational notes

### Historical databases

Do not casually change charset or retention on a long-running instance.

Important values include:

```text
CHARSET_MODE
CHANNEL_LOG_RETENTION_DAYS
USER_SEEN_RETENTION_DAYS
```

### Channel-history features

`onthisday`, `mood`, `milestone`, activity hints and analytics can only use
history that exists in `CHANNEL_LOG`.

A new installation cannot recreate old channel history.

### Per-channel opt-in behavior

Review channel settings after upgrade. New features are not automatically
appropriate for every channel.

Relevant flags include:

```text
DidYouMean
Factoids
OnThisDay
OnThisDayDigest
Games
AchievementAnnounce
```

### Multi-instance deployments

Every instance on the same host needs unique runtime resources, notably:

```text
MAIN_PID_FILE
PARTYLINE_PORT
PARTYLINE_STATUS_JSON
METRICS_PORT
```

### Plugin/script bridge

The bridge remains disabled and dry-run oriented by default. Merge required
configuration keys carefully and test scripts in dry-run mode before allowing
IRC actions.

See [Plugin and script bridge](Plugin-and-script-bridge).

### Monitoring

Keep the existing dashboard until the replacement has been imported and
validated. Each scraped instance needs a stable `instance_name` label and a
unique metrics port.

See [Monitoring with Prometheus and Grafana](Monitoring-with-Prometheus-and-Grafana).

---

## Rollback plan

Prepare rollback before the maintenance window.

If the upgrade fails:

1. stop the candidate instance;
2. restore or reactivate the previous code tree;
3. restore the previous configuration;
4. restore the database backup if migrations or data changes must be reverted;
5. start the old version in foreground;
6. validate basic commands and network authentication;
7. only then return it to systemd.

Do not invent a rollback procedure during an outage.

---

## Maintainer release checklist

For the next stable release:

1. freeze the functional scope;
2. run focused and complete tests;
3. run security and startup-integrity checks;
4. validate a fresh installation;
5. validate an existing-instance upgrade;
6. verify schema types, reference data and indexes;
7. update the changelog, README and wiki;
8. create the stable commit;
9. create the annotated tag only after the commit is on the remote branch;
10. build deterministic artifacts from the tag;
11. verify checksums and archive exclusions;
12. create the GitHub release;
13. update the project website;
14. only then start the next development line.

---

## Previous stable release

Mediabot 3.1 remains the previous stable release.

Its archives may be kept for historical comparison and rollback preparation,
but new installations should use 3.3.

---

## See also

- [Installation](Installation)
- [Configuration](Configuration)
- [Database model](Database-model)
- [Testing](Testing)
- [Running with systemd](Running-with-systemd)
- [Troubleshooting](Troubleshooting)
- [Public commands](Public-commands)
- [Social features and community analytics](Social-features-and-community-analytics)
- [Developing plugins](Developing-plugins)
- [Plugin and script bridge](Plugin-and-script-bridge)
