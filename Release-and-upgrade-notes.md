# Release and upgrade notes

This page explains Mediabot v3 release discipline, upgrade safety, and the difference between a fresh install and an existing production database.

It is written for the current documentation cleanup cycle.

---

## Versioning policy

Mediabot uses a simple rule:

- odd minor versions are stable release lines;
- even minor versions are development / beta lines.

Examples:

```text
3.1      stable release line
3.2dev-* current development line
3.3      next stable target
```

The development tree may contain features and fixes that are newer than the last stable release.

---

## 2026-06 multilingual plugin bridge

The current development tree includes a guarded extension architecture built around:

```text
Mediabot::CommandRegistry
Mediabot::EventBus
Mediabot::PluginManager
Mediabot::Plugin::ScriptDryRun
Mediabot::ScriptRunner
Mediabot::ScriptActionRunner
```

It supports:

- trusted in-process Perl plugins;
- external Perl, Python and Tcl scripts;
- command-to-script routes;
- a strict `mediabot-script-v1` JSON protocol;
- dry-run action planning;
- explicitly gated apply mode;
- separate IRC permission;
- command-scope protection;
- Partyline diagnostics;
- extensive timeout, path, scalar, listener-lifecycle and action validation.

Reference external commands:

```text
hello
pyhello
tclhello
proll
p8ball
pchoose
```

Upgrade notes:

- no database migration is required;
- existing commands remain unchanged while plugin autoload stays disabled;
- merge plugin keys from `mediabot.sample.conf` into the local instance config;
- never overwrite a live configuration with the sample;
- keep `APPLY_REQUIRE_SCOPE=yes`;
- test external scripts in dry-run first;
- run the focused plugin/script tests and the complete public validation workflow before deploying;
- verify `.plugins loaded` and `.scriptdryrun status` after restart.

Documentation:

- [Developing plugins](Developing-plugins)
- [Plugin and script bridge](Plugin-and-script-bridge)

---

## 2026-07 release-hardening and fresh-install validation

The current `3.2dev-*` tree includes a release-hardening pass covering:

```text
private credential redaction in normal and debug logs
CR/LF/NUL sanitisation before logs, history and IRC output
truthful LIVE/history logging after output guards
local VERSION identity independent of the working directory
startup without synchronous GitHub access
semantic stable/development version comparison
repeatable reconnect lifecycle
atomic PID ownership and clean removal
consistent process uptime across IRC and Partyline
queued help/commands NOTICE output
bounded status and Scheduler output
CPAN-only DBI and DBD::MariaDB installation
```

A clean Debian 13 test completed without installing Debian Perl DBI driver
packages. The system package manager supplied only native build dependencies,
including `libmariadb-dev`; CPAN installed and verified the Perl modules.

The project remains on the `3.2dev-*` line. `3.3` is still a future stable
target and must not be announced until broader functionality and upgrade tests
are complete.

## Radio integration safety notes

The current development tree includes a new radio foundation built around Icecast, Liquidsoap, MP3 cache-first playback, and optional non-blocking `yt-dlp` downloads.

Upgrade notes:

- keep production/public instances with `RADIO_DOWNLOAD_ENABLED=0` unless downloads are deliberately allowed;
- do not commit `mp3/` runtime cache files;
- do not commit YouTube cookies;
- keep `YTDLP_COOKIES_FILE` outside the repository;
- use `m radiocheck` after configuration changes;
- validate `m song`, `m listeners`, `m radioqueue`, and cache playback before opening downloads.

See:

- [Radio integration](Radio)

---

## Current documentation scope

This wiki currently documents the **current development tree**.

That means the documentation may include features, commands, tests, and configuration keys that are newer than a previous stable tarball.

Before deploying from the Git tree, validate the bot with:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict
./t/full_test.sh -d /home/backupwws/mediabot_tests
```

Expected result:

```text
===== Final verdict =====
OK: static tests passed
OK: live tests passed
OK: logs written successfully
```

---

## Stable release versus development tree

### Stable release

A stable release should provide:

- a tagged release;
- a coherent source snapshot;
- a known installation path;
- matching documentation;
- release notes;
- a safer default recommendation for normal users.

Stable releases should be installed from the release tarball or GitHub release assets.

### Development tree

The development tree is for:

- active fixes;
- new features;
- testing;
- refactoring;
- documentation work;
- upcoming release preparation.

The Git tree can be used operationally, but it must be validated carefully.

---

## Fresh install versus upgrade

This distinction matters.

### Fresh install

Use the supported wizard:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
./configure
```

It generates the complete configuration from `mediabot.sample.conf`, creates the
fresh database and DB account, installs Perl modules through CPAN, configures
IRC records, validates drift and performs a strict final audit.

The supported dependency split is:

```text
Perl modules       : CPAN
native C libraries : operating-system package manager
runtime DB driver  : DBD::MariaDB
```

On Debian, install `libmariadb-dev` for the native headers. Do not use
`libdbi-perl`, `libdbd-mariadb-perl` or `libdbd-mysql-perl` as substitutes for
the CPAN phase.

Do not blindly apply every migration after a fresh install. The current
reference schema already represents the intended fresh structure.

Validate:

```bash
install/cpan_install.sh --verify-only
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict
```

### Existing database upgrade

An existing production database may need migrations.

Before touching it:

1. back up the database;
2. back up the bot tree;
3. save the current `mediabot.conf`;
4. identify the currently deployed version or snapshot;
5. review available migration files;
6. apply only the migrations needed for that database;
7. run the schema drift checker.

---

### 2026-06 karma history migration

Existing databases that predate `KARMA_LOG` should apply:

```sql
SET NAMES utf8mb4;
USE mediabot;
SOURCE /home/mediabot/mediabot_v3/install/migrations/20260603_karma_log.sql;
```

The current fresh-install schema already includes `KARMA_LOG`. Do not apply this migration blindly after a fresh install.

After applying it, verify:

```bash
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict
```

`!karmahist` uses `KARMA_LOG` when available and falls back to the in-memory ring buffer otherwise.

---

## 2026-06 Astronomy Tower social/community pass

Recent development builds add a social/community analytics layer and related maintenance guards.

New or updated public commands include:

```text
achievements / achievs
profil / profile
radar
dashboard / chanstats
leaderboard / lb
chronos / chrono / timeline
features / capabilities / caps
observatory / obs
mood / ambiance
duel
horoscope / horo
compat / affinity
quotegame / qg
```

Important behavior notes:

- `quotegame` now uses a proactive 60-second timer while keeping the old lazy timeout as a safety net;
- `chronos` supports `short` and `full` modes;
- `leaderboard` supports period filters for `msgs` and `karma` where timestamped history exists;
- `features` sends channel capability diagnostics by NOTICE;
- `observatory` prints a compact public live channel status;
- `+AchievementAnnounce` controls only public unlock announcements, not achievement persistence;
- `+Games` controls playful commands such as duel, horoscope, compat, and quotegame.

No database schema migration is required for these commands when upgrading from a database already aligned with the current reference schema.

Reference data note:

- existing databases should contain the `CHANSET_LIST` entries `AchievementAnnounce` and `Games`;
- the drift checker now reports missing `CHANSET_LIST` seed rows;
- `tools/check_schema_drift.pl --generate-migration` may emit idempotent `INSERT` statements for missing chansets.

Testing additions:

```text
t/cases/382_check_schema_drift_parser.t
t/cases/383_dispatch_integrity.t
t/cases/384_schema_drift_refdata.t
```

Before deploying this pass, run the static checks and the IRC smoke tests documented in [Testing](Testing).

## Backup before upgrade

Before upgrading code or schema:

```bash
mkdir -p /home/backupwws/mediabot_upgrade

tar czf /home/backupwws/mediabot_upgrade/mediabot_v3_code_$(date +%Y%m%d_%H%M%S).tar.gz \
  /home/mediabot/mediabot_v3

mysqldump -u root -p --default-character-set=utf8mb4 mediabot \
  > /home/backupwws/mediabot_upgrade/mediabot_db_$(date +%Y%m%d_%H%M%S).sql
```

Adjust database name and paths for the target instance.

For example, Undernet or secondary instances may use different paths, configs, ports, charsets, or DB names.

---

## Config upgrade discipline

Never overwrite a production `mediabot.conf` with `mediabot.sample.conf`.

Instead:

1. compare existing config with the current sample;
2. add missing runtime keys carefully;
3. preserve instance-specific values;
4. preserve secrets;
5. preserve historical charset decisions;
6. preserve retention settings.

Important keys to review during upgrades:

```text
CHARSET_MODE
CHANNEL_LOG_RETENTION_DAYS
USER_SEEN_RETENTION_DAYS
PARTYLINE_PORT
PARTYLINE_STATUS_JSON
PARTYLINE_EVAL_ENABLED
METRICS_BIND
METRICS_PORT
CONN_SERVER_NETWORK
CONN_NETWORK_TYPE
CONN_PASS
UNET_CSERVICE_*
LIBERA_NICKSERV_PASSWORD
```

For historical databases, especially old Undernet instances, do not casually switch charset behavior.

---

## Schema validation

After installing or upgrading:

```bash
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict
```

For another instance:

```bash
perl tools/check_schema_drift.pl --conf=/home/mediabot/mediabot3/mbundernet.conf --strict
```

The schema checker validates structure. It does not replace all reference-data migrations.

If a feature depends on reference rows, such as command metadata or chanset defaults, confirm the relevant migration or data insert is present.

---

## Testing after upgrade

Minimum checks:

```bash
perl -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
perl -c tools/check_schema_drift.pl
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict
```

Then:

```bash
perl t/test_commands.pl --verbose
```

And when possible:

```bash
perl t/test_live.pl --server localhost --channel '#testchan' --verbose
```

Preferred full run:

```bash
./t/full_test.sh -d /home/backupwws/mediabot_tests
```

See:

- [Testing](Testing)

---

## Grafana dashboard upgrade

The recommended community dashboard is now the hourly Grafana dashboard:

```text
contrib/grafana/grafana_mediabot_community_hourly_v3.json
```

It is intended to replace older per-minute dashboard views for most installations.

When upgrading:

1. keep the old dashboard until the new one is imported successfully;
2. enable metrics only on the instances that should be scraped;
3. make sure each metrics-enabled instance has a unique `METRICS_PORT`;
4. configure Prometheus scrape targets with stable `instance_name` labels;
5. import the hourly dashboard in Grafana and select the Prometheus datasource;
6. use longer time ranges for quiet IRC communities.

Instances without metrics enabled will not appear in Grafana. This is normal.

See:

- [Monitoring with Prometheus and Grafana](Monitoring-with-Prometheus-and-Grafana)

---

## Runtime validation after upgrade

Start in foreground first:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl mediabot.pl --conf=mediabot.conf
```

After foreground startup is clean, use systemd for long-running instances:

```bash
systemctl restart mediabot@dev
systemctl status mediabot@dev --no-pager
journalctl -u mediabot@dev -n 80 --no-pager
```

For multi-instance deployments, restart the specific instance:

```bash
systemctl restart mediabot@undernet
journalctl -u mediabot@undernet -f
```

Check:

- IRC connection;
- channel joins;
- NickServ/CService authentication if used;
- public command routing;
- admin command routing;
- Partyline;
- metrics;
- URL title handling;
- antiflood behavior.

Useful IRC checks:

```text
<prefix>help
<prefix>version
<prefix>uptime
<prefix>whoami
```

Useful Partyline checks:

```text
.stat
.console 3
.floodstatus
.netsplit
```

See:

- [Running with systemd](Running-with-systemd)

---



## Recent development themes

The current development line includes significant work in these areas.

### Antiflood hardening

Recent work added or improved:

- cached DB-backed output antiflood parameters;
- per-nick sliding-window flood guard;
- per-channel input flood guard;
- Partyline flood diagnostics;
- warn-only flood tuning.

Relevant docs:

- [Configuration](Configuration)
- [Partyline](Partyline)
- [Troubleshooting](Troubleshooting)

### Netsplit and reconnect behavior

Recent work improved reconnect handling with:

- throttled JOINs;
- WHO refresh after JOIN;
- netsplit metrics/diagnostics;
- Partyline `.netsplit`.

### Partyline safety

Recent work fixed and hardened:

- UTF-8 console writes;
- DCC passive token redaction;
- channel JOIN key redaction;
- `.floodstatus`;
- `.kv`;
- status output.

### Command and help consistency

Recent work cleaned:

- command dispatch;
- internal help table;
- generated command documentation;
- `UserCommands` exports;
- command-level docs.

### Notes and reminders

Recent work improved:

- note length handling;
- hash-backed note export/search;
- reminder snooze safety;
- `remindcancel all`.

---

## Release preparation checklist

Before cutting a stable release:

1. run full static + live tests;
2. perform a fresh install test;
3. validate `mediabot.sample.conf`;
4. validate `install/mediabot.sql`;
5. validate `tools/check_schema_drift.pl`;
6. regenerate command docs;
7. update Configuration, Installation, Testing, Partyline, Troubleshooting;
8. update README;
9. prepare release notes;
10. tag the release;
11. build release archive;
12. create GitHub release;
13. update teuk.org if applicable;
14. publish forum announcement.

---

## Suggested release artifacts

A release should include:

- Git tag;
- release notes;
- source archive;
- installation notes;
- upgrade notes;
- link to the wiki;
- known compatibility notes.

Example artifact names:

```text
mediabot_v3-3.3.tar.gz
mediabot_v3-3.3.tar.xz
```

---

## What to document in release notes

Each release note should include:

- version;
- date;
- compatibility notes;
- database migration notes;
- configuration changes;
- new commands;
- changed access levels;
- security hardening;
- bug fixes;
- testing status;
- known issues.

---

## Existing production instances

Known running instances may differ in important ways:

- different bot user;
- different install path;
- different database name;
- different charset;
- different IRC network;
- different command prefix;
- different Partyline port;
- different metrics port;
- different retention policy.

Do not assume one instance config can be copied to another.

For each instance, compare against the sample and add missing keys carefully.

---

## Rollback plan

Before an upgrade, make sure you can roll back:

1. stop the bot;
2. restore previous code tree;
3. restore previous `mediabot.conf`;
4. restore database backup if schema/data changed;
5. start in foreground;
6. validate basic commands;
7. only then daemonize.

Do not improvise rollback during an outage.

---

## See also

- [Installation](Installation)
- [Configuration](Configuration)
- [Database model](Database-model)
- [Testing](Testing)
- [Partyline](Partyline)
- [Troubleshooting](Troubleshooting)

---

## 3.2dev social and observability notes

Recent development builds added:

- social/community commands: `profil`, `radar`, `dashboard`, `leaderboard`, `chronos`, `features`, `observatory`, `mood`;
- games: `duel`, `horoscope`, `compat`, `quotegame`;
- proactive `quotegame` timeout;
- `chronos short|full`;
- `leaderboard` period filters for timestamped categories (`msgs`, `karma`);
- `+Games` and `+AchievementAnnounce`;
- schema drift parser hardening;
- dispatch and reference-data tests.

Before deployment, verify:

```bash
perl -c t/cases/383_dispatch_integrity.t
perl t/cases/383_dispatch_integrity.t
perl -c t/cases/384_schema_drift_refdata.t
```

<!-- MB229-PLUGIN-SCRIPT-BRIDGE-START -->
## Plugin/script bridge release note

The current 3.2 development line includes a new guarded plugin/script bridge for trusted external Perl, Python and Tcl scripts.

The feature is intentionally safe by default:

- disabled by default;
- dry-run by default;
- JSON protocol only;
- no shell execution;
- path containment checks;
- bounded timeouts and output;
- declared script failures block all actions;
- IRC output requires explicit `ACTION_MODE=apply` plus `ALLOW_IRC=yes`.

Documentation:

- [Plugin and script bridge](Plugin-and-script-bridge)
<!-- MB229-PLUGIN-SCRIPT-BRIDGE-END -->
