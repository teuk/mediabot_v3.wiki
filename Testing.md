# Testing

This page documents the current Mediabot v3 validation workflow.

Testing is used for:

- development work;
- bug-fix validation;
- fresh installs;
- upgrades;
- production deployment checks;
- regression protection after refactoring.

The current project has both **static tests** and **live IRC tests**.

A change should not be considered ready until the relevant tests are green.

---

## Quick validation strategy

Use the smallest useful level while developing, then widen the scope at release
milestones.

### During a focused bug fix

Run:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl -I. -c <changed-file>
perl t/test_commands.pl --filter '<relevant test names or numbers>'
git diff --check
```

Do not run the complete suite after every one-line change when a focused test
protects the exact contract.

### Before a fresh-install or release-candidate test

Run:

```bash
perl -I. -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict --types --indexes
perl t/test_commands.pl --verbose
```

Then run the live suite in a dedicated IRC test environment.

### Final helper

When `t/full_test.sh` is present:

```bash
./t/full_test.sh -d /tmp/mediabot_tests
```

Expected final result:

```text
===== Final verdict =====
OK: static tests passed
OK: live tests passed
OK: logs written successfully
```

## Recent regression checklist — mb101 to mb109

After applying the 2026-06 development changes, run targeted live checks.

IRC:

```irc
m q random
m q view 1
m q search teuk trivia
m q stats

m trivia leaderboard
m trivia myscore
m trivia hard
m trivia reset teuk

m active now
m active month
m last teuk 3

m karmadiff all 7d
m karmahist teuk

m ai models
m ai summary today teuk
```

Partyline:

```text
.nickinfo teuk
.who #teuk
.seen Te[u]K
.seen teu*
.top
.top #teuk 5
```

Schema:

```bash
grep -n "CREATE TABLE .*KARMA_LOG" install/mediabot.sql
grep -n "fk_karma_log_channel" install/mediabot.sql
grep -n "20260603_karma_log.sql" install/migrations/README.md
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict --types --indexes
```

---

## Recent regression checklist — mb122 to mb129

The Astronomy Tower development pass added social diagnostics, proactive games, period-aware leaderboards, and new parser/refdata tests.

Syntax and static checks:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl -I. -c Mediabot/Mediabot.pm
perl -I. -c Mediabot/UserCommands.pm
perl -I. -c Mediabot/Achievements.pm
perl -I. -c Mediabot/Helpers.pm
perl -I. -c Mediabot/Metrics.pm
perl -I. -c mediabot.pl

perl -c tools/check_schema_drift.pl
perl -c t/cases/382_check_schema_drift_parser.t
perl -c t/cases/383_dispatch_integrity.t
perl -c t/cases/384_schema_drift_refdata.t

git diff --check
```

Targeted test files:

| Test | Purpose |
|---|---|
| `382_check_schema_drift_parser.t` | Protects the SQL splitter against multi-line columns, inline comments, strings, nested parentheses, and reserved-word false positives. |
| `383_dispatch_integrity.t` | Protects public command dispatch, old `!top`, social command exports, and recent aliases such as `features`, `observatory`, and `leaderboard`. |
| `384_schema_drift_refdata.t` | Protects `CHANSET_LIST` reference-data drift detection, including `INSERT IGNORE`, missing `Games`, and missing-table noise suppression. |

IRC smoke tests:

```irc
m top
m leaderboard
m leaderboard 7d
m leaderboard karma 7d
m quotegame
m quotegame stop
m help social
m help games
m help chansets
m features
m observatory
m chronos short
m chronos full
```

Expected highlights:

- `m top` remains the historical top command;
- `m leaderboard` and `m lb` use the new leaderboard;
- `m quotegame` times out automatically after 60 seconds if nobody answers;
- `m features` sends capabilities by NOTICE;
- `m observatory` prints a compact live channel status;
- `m chronos short` is compact while `m chronos full` keeps the narrative view.

## Test categories

Mediabot currently uses several kinds of validation.

### Syntax checks

Syntax checks confirm that Perl can parse the main program, modules, tools, and test harnesses.

They catch:

- missing semicolons;
- broken braces;
- invalid Perl after a generated patch;
- missing imports visible at compile time;
- obvious syntax regressions.

### Static command tests

Static tests live under:

```text
t/cases/
```

They are executed by:

```bash
perl t/test_commands.pl --verbose
```

These tests inspect source code and verify invariants such as:

- command dispatch consistency;
- internal help table consistency;
- exported command handlers;
- SQL guard patterns;
- security redaction rules;
- charset/encoding safety;
- antiflood guards;
- netsplit guards;
- Partyline command coverage;
- recent regression fixes.

### Live tests

Live tests live under:

```text
t/live/
```

They are executed by:

```bash
perl t/test_live.pl --server localhost --channel '#testchan' --verbose
```

They start a temporary test context and verify the bot against a real IRC server.

Live tests validate:

- IRC connection;
- channel join;
- command routing;
- authentication;
- user commands;
- channel commands;
- DB commands;
- Partyline behavior;
- restart behavior;
- real message flow.

---

## Recommended full test helper

Use:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

./t/full_test.sh -d /tmp/mediabot_tests
```

The `-d` option chooses where logs are written.

If `-d` is not provided, the script should fall back to a temporary directory.

Example output:

```text
===== Full static test suite verbose =====
...
===== Full live test suite verbose =====
...
===== Final verdict =====
OK: static tests passed
OK: live tests passed
OK: logs written successfully
```

Logs are useful when a long verbose run scrolls too much in the terminal.

---

## Static tests

Run all static tests:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl t/test_commands.pl --verbose
```

Run selected tests:

```bash
perl t/test_commands.pl --filter '345|346|377|378|379|380|381' --verbose
```

Examples of useful targeted runs:

```bash
# Help table and command-level consistency
perl t/test_commands.pl --filter '87|235|381' --verbose

# Secret redaction checks
perl t/test_commands.pl --filter '345|346' --verbose

# Recent health_check / notes / exports cleanup
perl t/test_commands.pl --filter '377|378|379|380' --verbose

# Antiflood checks
perl t/test_commands.pl --filter '334|335|336|337|338' --verbose

# Mixed-case channel and userinfo access
perl t/test_commands.pl --filter '343|344' --verbose
```

---

## Live tests

Run all live tests:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl t/test_live.pl --server localhost --channel '#testchan' --verbose
```

Run a specific live test range:

```bash
perl t/test_live.pl --server localhost --channel '#testchan' --from 13 --to 13 --verbose
```

The live test harness usually performs these steps:

1. checks IRC server reachability;
2. creates or resets the `mediabot_test` database;
3. loads the reference schema from `install/mediabot.sql`;
4. loads live fixtures;
5. generates `t/live/test.conf`;
6. starts a spy client;
7. launches the bot subprocess;
8. waits for the bot to join the test channel;
9. runs live test cases;
10. stops the bot;
11. drops the test database.

---

## Requirements for live tests

You need:

- an IRC server reachable from the test host;
- database access for creating/dropping `mediabot_test`;
- the current schema in `install/mediabot.sql`;
- test fixtures under `t/live/`;
- Perl dependencies installed;
- a free nick/channel combination for the test run.

Common local target:

```bash
perl t/test_live.pl --server localhost --channel '#testchan' --verbose
```

If the IRC server is not reachable, live tests will fail before the bot starts.

---

## Database validation

Before runtime tests on a configured instance:

```bash
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict --types --indexes
```

For another config:

```bash
perl tools/check_schema_drift.pl --conf=/path/to/instance.conf --strict --types --indexes
```

This is especially important after:

- fresh install;
- schema import;
- migration;
- moving between MySQL and MariaDB drivers;
- changing `CHARSET_MODE`;
- deploying to a legacy production database.

The schema drift checker validates structure. It does not replace reference-data migrations.

---

## Fresh install validation

After a fresh install, run in this order:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
perl -c tools/check_schema_drift.pl
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict --types --indexes

perl t/test_commands.pl --verbose
perl t/test_live.pl --server localhost --channel '#testchan' --verbose
```

Or use:

```bash
./t/full_test.sh -d /tmp/mediabot_tests
```

Then start the bot in foreground:

```bash
perl mediabot.pl --conf=mediabot.conf
```

Validate manually:

```text
<prefix>help
<prefix>version
<prefix>uptime
```

For the first registration/login on the IRC server, use private messages to the bot:

```text
/msg <botnick> register <user> <password>
/msg <botnick> login <user> <password>
```

Example with a bot named `mediabot`:

```text
/msg mediabot register teuk MyStrongPassword
/msg mediabot login teuk MyStrongPassword
```

Then verify authentication with the normal command prefix:

```text
<prefix>whoami
```

Then validate Partyline:

```bash
telnet 127.0.0.1 23456
```

Useful commands:

```text
.help
.stat
.console 3
.floodstatus
.netsplit
```

---

## Development workflow

For a small source change:

```bash
perl -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
perl t/test_commands.pl --filter '<relevant test ids>' --verbose
```

Then:

```bash
./t/full_test.sh -d /tmp/mediabot_tests
```

For a command dispatch change, also run:

```bash
perl t/test_commands.pl --filter '87|381' --verbose
```

For an access-level change, add or update a static test and run the targeted test.

For a Partyline change, run related static tests and at least one live/foreground runtime check if the change touches sockets or console output.

---

## Reading failures

### Static failure

Static failures usually mean:

- source code pattern no longer matches expected invariant;
- command was added but not exported;
- help table and dispatch disagree;
- a security guard was removed accidentally;
- a test needs to be updated after an intentional design change.

Do not ignore static failures. They often catch real integration bugs before runtime.

### Live failure

Live failures usually mean:

- IRC server unreachable;
- DB setup failed;
- generated test config broken;
- bot could not join channel;
- auth or command routing changed;
- runtime behavior differs from expectations.

Check the saved verbose log from `t/full_test.sh`.

---

## Common recent regressions covered by tests

The current test suite covers many bugs that were found during real development, including:

- DCC passive token redaction;
- channel JOIN key redaction;
- Partyline UTF-8 console encoding;
- mixed-case channel handling for `chanset`;
- `userinfo` Administrator-level access;
- antiflood guards and Partyline flood diagnostics;
- netsplit JOIN/WHO behavior;
- command help table cleanup;
- `UserCommands` export deduplication;
- note export/search with hash-backed notes;
- `health_check` uptime metric placement;
- reminder snooze SQL safety.

---

## Logs

When using:

```bash
./t/full_test.sh -d /tmp/mediabot_tests
```

logs are written under:

```text
/tmp/mediabot_tests/
```

Typical files:

```text
mediabot_test_commands_verbose_YYYYMMDD_HHMMSS.log
mediabot_test_live_verbose_YYYYMMDD_HHMMSS.log
```

To inspect failures quickly:

```bash
grep -nE '^\[ .*\.t \]|\[FAIL\]|FAILED :' /tmp/mediabot_tests/mediabot_test_commands_verbose_*.log | tail -160
```

For live logs:

```bash
grep -nE '^\[ .*\.t \]|\[FAIL\]|FAILED :' /tmp/mediabot_tests/mediabot_test_live_verbose_*.log | tail -160
```

---

# Radio integration checks

When changing radio-related code, validate both cache-only and download-enabled behavior where possible.

From IRC on the development instance:

```text
m check
m radiocheck
m radiocache
m radiodlstatus
m radiostatus
m radiomounts
m song
m listeners
m radioqueue
m radioimport /home/mp3/TeuK/ab.mp3 TeuK - ab
m play ab
m radioskip
m radioflush
m play Rick Astley Never Gonna Give You Up
m radiodlstatus
m help commands radio
```

Expected behavior:

- cache hits should play without contacting YouTube;
- cache misses should only start `yt-dlp` when `RADIO_DOWNLOAD_ENABLED=1`;
- stale cookies should produce a short, readable IRC error;
- `radiodlstatus` should return to no active job after failure/cancel;
- `m song` and `m listeners` should answer with readable formatting;
- blank or whitespace-only IRC messages should be ignored without Perl warnings.

Check logs for warning noise:

```bash
journalctl -u mediabot-dev -n 300 --no-pager | \
  egrep -i 'uninitialized|sCommand|substr|string eq|Undefined|Can.t locate object method' || true
```

See:

- [Radio integration](Radio)

---

## Before commit

Before committing code changes:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

git status --short

perl -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
./t/full_test.sh -d /tmp/mediabot_tests
```

Check that no backup files are staged:

```bash
git status --short | grep -E '\.bak|\.old|\.orig|\.rej|~$' && echo "WARNING: cleanup needed"
```

Review tracked and untracked files carefully. Local operator tools, real configs, logs, backups, runtime caches and secret files must not be staged.

---

## See also

- [Installation](Installation)
- [Configuration](Configuration)
- [Database model](Database-model)
- [Partyline](Partyline)
- [Troubleshooting](Troubleshooting)
- [Release and upgrade notes](Release-and-upgrade-notes)

---

## Mediabot 3.3 release validation

The 3.3 candidate was accepted with:

```text
fresh Debian 13 installation completed
configuration coverage: 125/125 active keys
security audit: GO, 11/11 invariants
startup integrity: 41/41 modules
cross-module methods: 80 resolved
dispatch handlers: 197 resolved
release archive paths: 824
```

Release packaging additionally validates the annotated tag, deterministic gzip
and xz archives, SHA-256/SHA-512 manifests, required `contrib/` and `plugins/`
content, and exclusion of runtime/private files.

Use these commands on a configured candidate:

```bash
perl tools/security_audit.pl --quiet
perl tools/startup_integrity_check.pl
perl tools/check_schema_drift.pl \
  --conf=mediabot.conf \
  --strict \
  --types \
  --indexes
```

## Recent release-safety tests

The 3.3 development cycle added tests to prevent regressions around dispatch and schema drift.

Important test files:

| Test | Purpose |
|---|---|
| `t/cases/382_check_schema_drift_parser.t` | Verifies the SQL parser used by the schema drift checker. |
| `t/cases/383_dispatch_integrity.t` | Verifies command dispatch integrity, important aliases, and exported handlers. |
| `t/cases/384_schema_drift_refdata.t` | Verifies `CHANSET_LIST` reference-data drift detection. |
| `t/cases/606_mb388_release_version_identity.t` | Protects local VERSION identity and failure fallback. |
| `t/cases/607_mb389_local_startup_semantic_version_compare.t` | Protects network-independent startup and semantic version comparison. |
| `t/cases/608_mb390_reconnect_pid_lifecycle.t` | Protects repeated reconnects and atomic PID ownership. |
| `t/cases/609_mb391_core_command_release_contract.t` | Protects immediate version replies, consistent uptime and queued help output. |
| `t/cases/610_mb393_cpan_mariadb_driver_contract.t` | Protects the CPAN-only `DBD::MariaDB` installation contract. |
| `t/live/14_release_core_smoke.t` | Live smoke contract for version, uptime, help, commands and status. |

Recommended release-safety checks:

```bash
perl -I. -c Mediabot/Mediabot.pm
perl -I. -c Mediabot/UserCommands.pm
perl -I. -c Mediabot/Achievements.pm
perl -I. -c Mediabot/Helpers.pm
perl -I. -c Mediabot/Metrics.pm
perl -I. -c mediabot.pl

perl -c tools/check_schema_drift.pl
perl -c t/cases/382_check_schema_drift_parser.t
perl -c t/cases/383_dispatch_integrity.t
perl -c t/cases/384_schema_drift_refdata.t
```

<!-- MB298-PLUGIN-DOCS-START -->
## Plugin and external-script validation

Run focused public checks for changes touching:

```text
Mediabot/PluginManager.pm
Mediabot/EventBus.pm
Mediabot/CommandRegistry.pm
Mediabot/Plugin/
Mediabot/ScriptRunner.pm
Mediabot/ScriptActionRunner.pm
plugins/scripts/
mediabot.sample.conf
```

Syntax checks:

```bash
perl -I. -c Mediabot/PluginManager.pm
perl -I. -c Mediabot/EventBus.pm
perl -I. -c Mediabot/CommandRegistry.pm
perl -I. -c Mediabot/Plugin/ScriptDryRun.pm
perl -I. -c Mediabot/ScriptRunner.pm
perl -I. -c Mediabot/ScriptActionRunner.pm

perl -c plugins/scripts/examples/hello_perl.pl
python3 -m py_compile plugins/scripts/examples/hello_python.py
tclsh plugins/scripts/examples/hello_tcl.tcl < /dev/null
```

Focused regression group:

```bash
perl t/test_commands.pl \
  --filter '420_mb181|425_mb186|435_mb198|438_mb201|441_mb204|442_mb226|455_mb242|457_mb244|506_mb282|514_mb291|517_mb295|518_mb296'
```

For the final validation, use the complete public static/live test workflow.

New tests should use `Test::More`. Do not use the old assertion callback pattern
where a failed regex can disappear in list context and produce a false success.

For a new in-process plugin, test explicit loading, enabled/disabled behaviour,
listener counts, unregister cleanup and replacement without ghost listeners.

For an external script, test valid and invalid protocol input, explicit `ok`,
action-array validation, control characters, timeouts and non-zero exits.

See:

- [Developing plugins](Developing-plugins)
- [Plugin and script bridge](Plugin-and-script-bridge)

<!-- MB298-PLUGIN-DOCS-END -->
