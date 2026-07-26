# Troubleshooting

This page collects practical troubleshooting notes for **Mediabot v3**.

It is based on real installation, testing, runtime, Partyline, IRC, database, charset, antiflood and documentation issues encountered while preparing and operating the 3.3 stable release.

The goal is simple:

> When something breaks, identify the layer first, then apply the smallest safe fix.

---

## First checks

Before chasing feature-specific bugs, run the basic checks from the project root:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
perl -c tools/check_schema_drift.pl
perl -c t/test_commands.pl
perl -c t/test_live.pl
```

Then validate the configured database:

```bash
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict --types --indexes
```

Then run the full test helper when available:

```bash
./t/full_test.sh -d /tmp/mediabot_tests
```

Expected final output:

```text
===== Final verdict =====
OK: static tests passed
OK: live tests passed
OK: logs written successfully
```

---

## Reading test logs

When a verbose test run scrolls too much, inspect the saved logs.

Static tests:

```bash
grep -nE '^\[ .*\.t \]|\[FAIL\]|FAILED :' \
  /home/backupwws/mediabot_tests/mediabot_test_commands_verbose_*.log \
  | tail -160
```

Live tests:

```bash
grep -nE '^\[ .*\.t \]|\[FAIL\]|FAILED :' \
  /home/backupwws/mediabot_tests/mediabot_test_live_verbose_*.log \
  | tail -160
```

Static failures usually mean source consistency problems.

Live failures usually mean real runtime behavior changed.

---

# Installation problems

## Missing Perl module

### Symptom

```text
Can't locate Some/Module.pm in @INC
```

### Supported fix

Mediabot installs Perl dependencies through CPAN. Do not install Debian Perl
packages as a substitute for the normal dependency phase.

From the repository:

```bash
cd /home/mediabot/mediabot_v3/install || exit 1
sudo ./cpan_install.sh
```

Then verify as the runtime user:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
install/cpan_install.sh --verify-only
```

Logs:

```text
install/cpan_install.log
install/cpan_install_details.log
```

Inspect the detailed log when compilation fails:

```bash
tail -n 160 install/cpan_install_details.log
```

---

## `DBD::MariaDB` cannot be installed or loaded

### Symptoms

```text
Can't locate DBD/MariaDB.pm in @INC
```

or the CPAN build cannot find MariaDB client headers.

### Cause

The runtime uses `DBI:MariaDB`. CPAN installs `DBD::MariaDB`, but compilation
requires the native MariaDB Connector/C development files.

### Fix on Debian

```bash
apt install -y libmariadb-dev
command -v mariadb_config || command -v mysql_config
```

Then rerun the CPAN installer:

```bash
cd /home/mediabot/mediabot_v3/install || exit 1
sudo ./cpan_install.sh
```

Do not install these as a workaround:

```text
libdbi-perl
libdbd-mariadb-perl
libdbd-mysql-perl
```

They bypass the supported CPAN-only validation.

---

## CPAN verification passes as root but fails as `mediabot`

### Symptom

```text
Can't locate strict.pm: Permission denied
```

### Cause

Perl modules or parent directories under `/usr/local` were installed with
permissions readable only by root.

### Fix

The current CPAN installer uses `umask 022` and verifies modules again as the
runtime user:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
install/cpan_install.sh --verify-only
```

Use the current installer rather than applying a recursive permission change to
all of `/usr/local`.

---

## Schema drift tool reports a MySQL driver error

### Symptom

```text
install_driver(mysql) failed
```

### Cause

An old config, helper or checkout still requests `DBD::mysql` while the current
runtime contract is `DBD::MariaDB`.

### Fix

Confirm the current driver:

```bash
perl -MDBI -MDBD::MariaDB \
  -e 'print "DBI $DBI::VERSION / DBD::MariaDB $DBD::MariaDB::VERSION\\n"'
```

Use the current `configure`, `install/configure.pl`,
`install/conf_servers.pl` and schema drift tool. Do not add `DBD::mysql` merely
to hide stale code.

---

## MariaDB localhost/port error

### Symptom

```text
port cannot be specified when host is localhost or embedded
```

### Cause

The MariaDB driver may select the local socket for `localhost`; some connection
forms must then omit an explicit TCP port.

### Fix

Keep the normal config values and use the current hardened connection helpers:

```ini
MAIN_PROG_DBHOST=localhost
MAIN_PROG_DBPORT=3306
```

The runtime/tooling decides whether to build a socket or TCP DSN.

---

## Fresh install versus migrations confusion

A fresh install must use `./configure` and the current reference schema. Do not
load the current schema and then blindly apply every historical migration.

For an existing database, back up first and use:

```bash
./configure --config mediabot.conf --drift-only
```

Generated SQL is diagnostic only and is never applied automatically.

# Startup problems

## Version displays `Undefined`

Current builds resolve `VERSION` from the source tree rather than the process
working directory. An unavailable GitHub check must not overwrite a valid local
identity.

Verify:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
cat VERSION
```

Then compare IRC output:

```text
<prefix>version
<prefix>status
```

Both must use the same local version.

---

## The bot pauses at startup while checking GitHub

Current startup reads only the local `VERSION`. GitHub is checked
asynchronously only after an explicit `version` command.

A startup log that waits on GitHub usually indicates an older checkout.

---

## A second instance is refused

This is expected when the same configured PID file is already locked by a live
process.

Check both manual and systemd processes:

```bash
ps -fu mediabot | grep '[m]ediabot.pl'
systemctl status mediabot@dev --no-pager
```

Do not delete the PID file while the owner is alive. Current builds hold an
atomic lock and remove the file on clean shutdown.

---

## A second IRC disconnection never reconnects

Current builds clear all reconnect guards on both successful and failed
attempts. If only the first disconnection reconnects, verify that the checkout
contains the current reconnect lifecycle code and inspect:

```bash
journalctl -u mediabot@dev -n 200 --no-pager | grep -i reconnect
```

---

## `status` or `help` causes `Excess Flood`

Current `status` is bounded, `status full` packs Scheduler details, and help
output uses a serialised NOTICE queue.

If the server still disconnects:

1. confirm the current checkout/version;
2. check whether a custom command bypasses the output helpers;
3. inspect the number and cadence of raw IRC writes;
4. avoid calling several long help commands concurrently during diagnosis.


## `mediabot.pl` has syntax errors after a patch

### Symptom

```text
syntax error at ./mediabot.pl line ...
Execution of ./mediabot.pl aborted due to compilation errors
```

### Common cause

A generated patch inserted code inside an existing expression, such as a log string concatenation.

One real example was an uptime metric block accidentally inserted inside a `health_check` log construction.

### Fix

Run:

```bash
perl -c mediabot.pl
```

Inspect the exact nearby lines:

```bash
nl -ba mediabot.pl | sed -n 'LINE_START,LINE_ENDp'
```

Move the injected code into its own statement or block.

Then add or run a static regression test for the repaired area.

---

## Module compiles but runtime says undefined subroutine

### Symptom

```text
PUBLIC command 'pollvoters' error: Undefined subroutine &Mediabot::mbPollVoters_ctx
```

### Cause

A handler subroutine exists in `Mediabot/UserCommands.pm`, but it is missing from `@EXPORT`.

`Mediabot.pm` imports only exported handlers.

### Fix

Add the missing handler to `@EXPORT`, deduplicate the export list, and run:

```bash
perl -I. -c Mediabot/UserCommands.pm
perl t/test_commands.pl --filter '379' --verbose
```

Also check command dispatch and help table consistency:

```bash
perl t/test_commands.pl --filter '87|381' --verbose
```

---

## Duplicate or broken `@EXPORT`

### Symptom

Static tests report duplicated exported symbols or newly added commands are not callable.

### Cause

Feature waves can add command handlers without updating `@EXPORT`, or add the same symbol more than once.

### Fix

Deduplicate `@EXPORT` in the affected module and run:

```bash
perl t/test_commands.pl --filter '379' --verbose
```

---

# Database/runtime command problems

## Development 3.4dev: channel-history archive

The archive is disabled unless `CHANNEL_LOG_ARCHIVE_DBNAME` is set. Start by
checking the private configuration without displaying the database password:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

grep -E   '^(CHANNEL_LOG_RETENTION_DAYS|CHANNEL_LOG_ARCHIVE_[A-Z_]+)='   mediabot.conf
```

A safe presence-only setup normally includes:

```text
CHANNEL_LOG_RETENTION_DAYS=0
CHANNEL_LOG_ARCHIVE_DBNAME=archives_mediabot
CHANNEL_LOG_ARCHIVE_PRESENCE_DAYS=7
CHANNEL_LOG_ARCHIVE_CONTENT_DAYS=0
CHANNEL_LOG_ARCHIVE_MAX_PER_RUN=200000
```

### `.status` says `Archive: disabled`

`CHANNEL_LOG_ARCHIVE_DBNAME` is empty, absent or not loaded by the running
instance. This is normal when the feature is intentionally disabled.

Confirm that the edited file is the configuration used by that instance, then
restart or rehash according to the normal instance procedure.

### `.status` says `enabled, no run yet`

The database name is configured but no worker completion has been recorded in
the current process.

The archive scheduler runs daily. A process restart clears the in-memory
last-run display, even though rows already stored in the archive remain there.
Check the journal before assuming the worker never ran:

```bash
journalctl -u 'mediabot@INSTANCE' -n 300 --no-pager   | grep -Ei 'channel_log_archive|archive worker'
```

Replace `INSTANCE` with the actual systemd template instance name.

### The archive database or table cannot be created

Typical log text includes:

```text
cannot ensure ...CHANNEL_LOG_ARCHIVE
Access denied
check GRANTs
```

Verify the logical database and grants with an administrative MariaDB account:

```sql
SHOW DATABASES LIKE 'archives_mediabot';
SHOW GRANTS FOR 'mediabot'@'localhost';
```

The bot account needs these rights on the archive database:

```sql
GRANT SELECT, INSERT, CREATE
ON `archives_mediabot`.*
TO 'mediabot'@'localhost';
```

The live database account must retain the normal rights needed to read and
delete eligible rows from `CHANNEL_LOG`.

### Verify the archive without modifying data

```sql
SELECT TABLE_SCHEMA, TABLE_NAME, TABLE_ROWS
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'archives_mediabot'
  AND TABLE_NAME = 'CHANNEL_LOG_ARCHIVE';

SELECT
    COUNT(*) AS archived_rows,
    MIN(ts) AS oldest_row,
    MAX(ts) AS newest_row
FROM `archives_mediabot`.`CHANNEL_LOG_ARCHIVE`;
```

`TABLE_ROWS` is an estimate for InnoDB. Use `COUNT(*)` when an exact value is
needed.

An empty archive is not automatically an error: no rows may yet be older than
the configured policy, or the daily worker may not have completed its first
eligible pass.

### The worker exits non-zero

Inspect the journal for the first archive error. The worker is deliberately
fail-closed:

- failed creation, selection, insertion, verification or deletion returns a
  non-zero exit;
- a failed verification does not delete the live rows;
- the next daily pass can retry eligible rows.

Do not manually delete live rows merely to make the worker appear successful.

### Historical commands are slower than expected

The archive is queryable, but it is not free storage. A second logical database
on the same MariaDB server still shares CPU, disk and the buffer pool.

Development builds reduce unnecessary work by:

- opening the archive only for the requested `content`, `presence` or `all`
  scope;
- querying each table separately;
- applying table-local limits;
- merging the results in Perl.

Large full-career rankings and aggregations can nevertheless remain expensive.
Keep `CONTENT_DAYS=0` unless content archiving is required, use a conservative
`MAX_PER_RUN`, and inspect MariaDB load before enabling large production
retention policies.

### A historical command returns `Database error`

A successful query with zero rows is not treated as a database failure.

The live `CHANNEL_LOG` source is mandatory. If it fails, the command refuses to
present an archive-only answer. An archive failure before any archived row can
preserve a valid live result; a partial archive read is rejected rather than
presented as a complete history.

Check the database journal and Mediabot log instead of assuming that “nothing
was found”.

See also:

- [Configuration — queryable CHANNEL_LOG archive](Configuration#development-34dev-queryable-channel-log-archive)
- [Database model — CHANNEL_LOG archive](Database-model#development-34dev-channel-log-archive)
- [Partyline runtime health status](Partyline#runtime-health-status)

## Partyline `.ai quota` is sent to Claude as a prompt

### Symptom

```text
.ai quota
[Claude] I don't have specific context about what quota you're referring to...
```

### Cause

The Partyline `.ai` handler did not intercept the `quota` subcommand before falling through to the normal Claude prompt path.

The same class of bug can affect other command-like `.ai` inputs such as:

```text
.ai stats
.ai models
.ai forget
.ai pin
.ai summary
```

### Fix

Known `.ai` subcommands must be handled inside `_cmd_ai()` before calling `claudeAI()`.

Expected behavior:

```text
.ai quota     -> show rate limit
.ai stats     -> show Claude stats
.ai models    -> show model information
.ai summary n -> summarize recent channel logs
```

---

## `.ai summary` returns `DB error`

### Symptom

```text
.ai summary 10
DB error.
```

### Cause

The summary query used generic column names that do not match Mediabot's real `CHANNEL_LOG` schema.

Wrong assumptions:

```text
cl.text
cl.id
```

Real columns:

```text
cl.publictext
cl.id_channel_log
```

### Fix

Use the real schema columns in the Partyline `.ai summary` query.

---

## `.ai summary` crashes with `Wide character in subroutine entry`

### Symptom

```text
Error: Wide character in subroutine entry at Mediabot/External.pm
```

### Cause

The Claude prompt cache hashed a Perl Unicode string directly with `Digest::MD5::md5_hex()`.

IRC logs can contain accents, emojis, block characters, or other Unicode text.

### Fix

Encode the prompt before hashing:

```perl
Digest::MD5::md5_hex(encode('UTF-8', lc($prompt // '')))
```

Do not disable Unicode warnings. The correct fix is to pass bytes to the digest function.

---

## `karmatop` returns `Database error`

### Symptom

```text
m karmatop
-Te[u]K- Database error.
```

### Cause

A dynamic SQL query was built incorrectly using `q{}` with string concatenation inside it.

Example of the bug:

```perl
q{
  SELECT ...
  ORDER BY score " . ($bottom_mode ? 'ASC' : 'DESC') . " LIMIT ?
}
```

`q{}` does not interpolate, so MariaDB receives invalid SQL.

### Fix

Compute the order first, then use a normal double-quoted string:

```perl
my $order = $bottom_mode ? 'ASC' : 'DESC';
my $sth = $self->{dbh}->prepare(
    "SELECT nick, score FROM KARMA WHERE id_channel = ? ORDER BY score $order LIMIT ?"
);
```

Keep placeholders for values; only interpolate a controlled fixed keyword such as `ASC` or `DESC`.

---

## `remindsnooze` SQL looks suspicious

### Symptom

The code contains something like:

```sql
CONCAT('[at:?, ]', ...)
```

### Cause

A dead or invalid SQL prepare block was left behind.

`?` placeholders cannot be embedded inside quoted SQL string fragments like that.

### Fix

The safe flow is:

1. fetch the current reminder message;
2. rewrite the `[at:TS]` prefix in Perl;
3. update using a normal placeholder.

Static regression:

```bash
perl t/test_commands.pl --filter '378' --verbose
```

---

## `note export` says no notes but notes exist

### Symptom

```text
!note export
No notes to export.
```

but `!note list` or `!note search` shows notes.

### Cause

Notes are stored using `lc $nick`, but export used the raw nick casing.

### Fix

Ensure export reads:

```perl
$self->{_notes}{lc $nick}
```

Static regression:

```bash
perl t/test_commands.pl --filter '380' --verbose
```

---

# IRC and channel problems

## `chanset` says `Unknown channel` for a mixed-case channel

### Symptom

```text
m chanset +UrlTitle
-Te[u]K- Unknown channel #WatchDog.Test
```

### Cause

The channel exists as:

```text
#WatchDog.Test
```

but the code looked only for a lowercase cache key:

```text
#watchdog.test
```

### Fix

Channel resolution should try exact-case first, then lowercase fallback:

```perl
my $k = lc($target_channel);
my $channel = $self->{channels}{$target_channel} || $self->{channels}{$k};
```

Static regression:

```bash
perl t/test_commands.pl --filter '343' --verbose
```

---

## Bot does not rejoin smoothly after reconnect/netsplit

### Symptoms

- JOIN burst after reconnect;
- nicklists stale after reconnect;
- bot appears joined but state is incomplete.

### Cause

Reconnect/netsplit handling needs throttled JOINs and WHO resync after JOIN.

### Fix

Check current netsplit tests:

```bash
perl t/test_commands.pl --filter '340|342' --verbose
```

At runtime, inspect Partyline:

```text
.netsplit
.stat
.console 3
```

Look for JOIN throttling and WHO refresh logs.

---

## Multiple users flood commands at once

### Symptom

Several different nicks trigger the bot quickly and the bot responds too much.

### Cause

Per-nick flood protection is not enough when many users trigger commands together.

### Fix

Use AF4 channel-wide input guard.

Configuration:

```ini
[antiflood]
CHANFLOOD_WINDOW=10
CHANFLOOD_MAX_COMMANDS=8
CHANFLOOD_SILENCE=30
CHANFLOOD_NOTIFY_COOLDOWN=60
```

Inspect state:

```text
.floodstatus
```

Tune with Partyline when supported:

```text
.floodset #channel 10 5 45
.floodset #channel 10 5 45 warn-only
```

Static regression:

```bash
perl t/test_commands.pl --filter '334|335|336|337|338' --verbose
```

---

## Accidental karma from words like `Notepad++`

### Symptom

Daily reports or karma commands show bogus entries such as:

```text
Top karma: notepad (+1)
```

or strange targets created by normal text.

### Cause

The old automatic karma scanner watched all public messages for patterns like:

```text
nick++
nick--
```

That also matched normal software or programming names:

```text
Notepad++
C++
```

### Fix

Automatic `nick++` / `nick--` scanning is disabled.

Use explicit karma commands instead:

```text
<prefix>karma + <nick>
<prefix>karma - <nick>
<prefix>karma ++ <nick>
<prefix>karma -- <nick>
```

The target nick should be present on the channel before karma is changed.

---

## Partyline `.karma <nick>` shows a useless zero on one channel

### Symptom

```text
.karma Te[u]K
Te[u]K on #boulets: karma 0
```

### Cause

The old Partyline command selected the first joined channel alphabetically and showed that score, even if it was zero.

### Fix

Without an explicit channel, `.karma <nick>` now shows non-zero karma across all channels.

With an explicit channel, it still shows that channel even if the score is zero:

```text
.karma Te[u]K #boulets
```

---

# Auth and permission problems

## Authenticated Administrator cannot run `userinfo`

### Symptom

```text
m userinfo acura
Your level does not allow you to use this command.
```

while the user is authenticated and has global `Administrator` level.

### Cause

The help table documented `userinfo` as admin-level, but code required `Master`.

### Fix

`userInfo_ctx()` should require `Administrator`.

Static regression:

```bash
perl t/test_commands.pl --filter '344' --verbose
```

---

## Administrator cannot use DCC CHAT

### Symptom

```text
DCC CHAT from acura: insufficient level (Administrator=2) - ignored
```

### Cause

DCC CHAT/Partyline access is intentionally stricter than some IRC admin commands.

### Fix

Do not change this as part of normal command-level cleanup unless you explicitly decide to relax the security model.

This is a policy decision, not automatically a bug.

---

# Partyline problems

## `Wide character in syswrite`

### Symptom

```text
Wide character in syswrite at IO/Handle.pm
```

often after output containing Unicode characters such as:

```text
██░░░░░░░░
```

### Cause

A Partyline console stream wrote a Perl Unicode string directly to an IO::Async socket.

### Fix

Encode console output to UTF-8 bytes at the Partyline transport boundary:

```perl
my $wire = encode('UTF-8', ($line // '') . "\r\n");
$s->write($wire);
```

Static regression:

```bash
perl t/test_commands.pl --filter '339' --verbose
```

---

## Partyline shows raw DCC token

### Symptom

Logs or console output include:

```text
token=REAL_TOKEN_VALUE
```

### Cause

Passive DCC CHAT token was interpolated directly in logs.

### Fix

Use a redacted token hint in logs, while keeping the real token for the protocol.

Static regression:

```bash
perl t/test_commands.pl --filter '345' --verbose
```

---

## Partyline `.join` exposes channel key

### Symptom

Logs or Partyline output include:

```text
Joining #secret with key realkey
```

### Cause

The real JOIN key was used in human-readable output.

### Fix

Use the real key only for the IRC `JOIN`, but display:

```text
[redacted]
```

Static regression:

```bash
perl t/test_commands.pl --filter '346' --verbose
```

---

## Git says the wiki repository has a dubious owner

### Symptom

```text
fatal: detected dubious ownership in repository at '/home/mediabot/mediabot_v3.wiki'
```

or in French:

```text
fatal : propriétaire douteux détecté dans le dépôt
```

### Cause

Git was run as `root` in a repository owned by `mediabot`.

Modern Git blocks this for safety.

### Fix

Run Git as the repository owner:

```bash
cd /home/mediabot/mediabot_v3.wiki || exit 1
git status
```

Do not add `safe.directory` for root unless there is a very specific reason.

If root created files in the wiki directory, fix ownership:

```bash
chown -R mediabot:mediabot /home/mediabot/mediabot_v3.wiki
```

---

# URL title / Chromium problems

## URL title fails on JavaScript-heavy sites

### Symptoms

- no title;
- generic error page;
- Facebook/Reels title missing;
- cloud challenge page detected.

### Cause

Some sites need Chromium fallback or more time.

### Fix

Check `[chromium]` settings:

```ini
[chromium]
VIRTUAL_TIME_BUDGET=3500
ALARM_TIMEOUT=12
FACEBOOK_VIRTUAL_TIME_BUDGET=6500
FACEBOOK_ALARM_TIMEOUT=22
```

Verify Chromium is installed:

```bash
which chromium
chromium --version
```

Then run the relevant URL/title tests if present.

---

# Radio problems

## `m radiocheck` says downloads are disabled

### Symptom

`m play <query>` works only for cached MP3 files. Cache misses do not start `yt-dlp`.

### Cause

`RADIO_DOWNLOAD_ENABLED=0`.

### Fix

This is the recommended production/cache-only mode.

Only enable downloads on an instance that is meant to populate the cache:

```ini
RADIO_DOWNLOAD_ENABLED=1
```

Then restart the bot and run:

```text
m radiocheck
```

---

## YouTube cookies are readable but downloads fail

### Symptom

`radiocheck` reports:

```text
cookies: OK readable (...)
```

but `m play` fails with a YouTube cookie/authentication/player-token message.

### Cause

The cookies file exists and is readable, but YouTube rejected the session. Cookies may be expired, rotated by the browser, or no longer sufficient for the current YouTube challenge.

### Fix

Refresh the cookies file outside the repository:

```text
/home/mediabot/.config/yt-dlp/youtube.cookies.txt
```

Recommended permissions:

```bash
chown mediabot:mediabot /home/mediabot/.config/yt-dlp/youtube.cookies.txt
chmod 600 /home/mediabot/.config/yt-dlp/youtube.cookies.txt
```

Then test directly:

```bash
/usr/local/bin/yt-dlp \
  --cookies /home/mediabot/.config/yt-dlp/youtube.cookies.txt \
  --remote-components ejs:github \
  --skip-download \
  --no-playlist \
  --print "%(title)s" \
  "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

---

## YouTube challenge solving fails

### Symptom

`yt-dlp` reports signature, `n challenge`, EJS, player-token, PO token, or HTTP 403 problems.

### Cause

YouTube changed or rejected the extraction path.

### Fix

Check:

```ini
YTDLP_REMOTE_COMPONENTS=ejs:github
```

Also verify the installed `yt-dlp` version:

```bash
/usr/local/bin/yt-dlp --version
```

If cookies are stale, refresh them first.

---

## `m play` finds a cache row but nothing plays

### Symptom

`m play <query>` finds a cached MP3 but the stream does not change or Liquidsoap returns an error.

### Cause

Likely causes:

- the MP3 file is unreadable;
- the configured path is wrong;
- Liquidsoap telnet is not reachable;
- `LIQUIDSOAP_QUEUE_ID` does not match the running Liquidsoap script.

### Fix

Run:

```text
m radiocheck
m radiocache
m radioqueue
```

Then validate the configured Liquidsoap commands manually if needed:

```text
mediabot_queue.queue
mediabot_queue.push <uri>
```

---

## `m radiodlstatus` always shows a stuck download

### Symptom

A download appears to remain active for too long.

### Cause

The child `yt-dlp` process may be hung or slow.

### Fix

Cancel it:

```text
m radiodlcancel
```

Then check logs and temporary job files under:

```text
YOUTUBEDL_INCOMING/.mediabot_jobs
```

---

# Metrics problems

## Metrics port already in use

### Symptom

Exporter fails to bind, or only one bot exposes metrics.

### Cause

Multiple bot instances share the same metrics port.

### Fix

Give each instance a unique port:

```ini
[metrics]
METRICS_ENABLED=1
METRICS_BIND=127.0.0.1
METRICS_PORT=9108
```

For another bot:

```ini
METRICS_PORT=9109
```

Validate:

```bash
curl -s http://127.0.0.1:9108/metrics | head
```

---

## Uptime metric missing

### Symptom

`mediabot_uptime_seconds` does not appear in metrics.

### Cause

Metrics disabled, wrong metrics endpoint, or health check not running.

### Fix

Check config:

```ini
METRICS_ENABLED=1
```

Check endpoint:

```bash
curl -s http://127.0.0.1:9108/metrics | grep mediabot_uptime_seconds
```

Static regression for health check placement:

```bash
perl t/test_commands.pl --filter '377' --verbose
```

---

## Grafana dashboard imports but shows no data

### Symptom

The dashboard imports successfully, but panels are empty.

### Cause

Grafana is working, but Prometheus has no Mediabot time series matching the selected filters.

Common causes:

- metrics are disabled in the Mediabot config;
- Prometheus is not scraping the metrics endpoint;
- the wrong `METRICS_PORT` is configured;
- Grafana is using the wrong Prometheus datasource;
- the selected `instance_name` or `channel` variable has no matching data;
- the bot instance is running but does not expose metrics.

### Fix

Check the Mediabot endpoint first:

```bash
curl -s http://127.0.0.1:9108/metrics | grep '^mediabot_'
```

Then check Prometheus targets.

If multiple bots run on the same host, confirm that every metrics-enabled instance has a unique port:

```ini
[metrics]
METRICS_ENABLED=1
METRICS_BIND=127.0.0.1
METRICS_PORT=9108
```

```ini
[metrics]
METRICS_ENABLED=1
METRICS_BIND=127.0.0.1
METRICS_PORT=9109
```

Finally, import the recommended hourly dashboard:

```text
contrib/grafana/grafana_mediabot_community_hourly_v3.json
```

See:

- [Monitoring with Prometheus and Grafana](Monitoring-with-Prometheus-and-Grafana)

---

## Grafana dashboard looks flat

### Symptom

Graphs show little or no visible movement.

### Cause

The bot or channel may simply be quiet. This is common for IRC communities.

### Fix

Use a longer time range, such as:

```text
last 7 days
last 30 days
```

The hourly dashboard is intentionally better suited to low-activity IRC channels than old per-minute graphs.

---

# systemd runtime problems

## systemd reports `Unknown key 'StartLimitIntervalSec'`

### Symptom

```text
Unknown key 'StartLimitIntervalSec' in section [Service], ignoring.
```

### Cause

On some systemd versions, `StartLimitIntervalSec` and `StartLimitBurst` must be in the `[Unit]` section, not `[Service]`.

### Fix

Move them to `[Unit]`:

```ini
[Unit]
StartLimitIntervalSec=300
StartLimitBurst=5
```

Then reload systemd:

```bash
systemctl daemon-reload
```

Check for warnings:

```bash
journalctl -b -p warning --no-pager | grep -i 'mediabot@.service\|StartLimit' || true
```

---

## `journalctl` shows `[blob data]`

### Symptom

```text
[212B blob data]
```

### Cause

The bot or IRC server emitted a line containing IRC control codes, color codes, or bytes that journald treats as binary.

### Fix

This does not necessarily mean the bot is broken.

Check nearby log lines:

```bash
journalctl -u mediabot@dev -n 100 --no-pager
```

If the blob comes from IRC topics or colored text, it is usually harmless.

If it comes from Partyline or local output, check encoding boundaries and UTF-8 handling.

---

## Instance starts twice

### Symptom

Two copies of the same bot appear in `ps`.

### Cause

The bot was started manually and then started again through systemd.

### Fix

Check processes:

```bash
ps -fu mediabot | grep -E 'mediabot\.pl|perl' | grep -v grep
```

Stop the manual instance before starting the systemd unit.

Then start with systemd:

```bash
systemctl start mediabot@dev
```

---

## Instance does not start under systemd

### First checks

```bash
systemctl status mediabot@dev --no-pager
journalctl -u mediabot@dev -n 100 --no-pager
```

Check the environment file:

```bash
cat /etc/default/mediabot-dev
```

Verify the paths:

```bash
grep '^BOT_' /etc/default/mediabot-dev
```

Then check each path manually.

If testing manually, run as the `mediabot` user:

```bash
runuser -u mediabot -- bash -lc 'cd /home/mediabot/mediabot_v3 && perl mediabot.pl --conf=mediabot.conf'
```

---

## Need to pause automatic restart

### Fix

Stop the instance and schedule a delayed restart:

```bash
systemctl stop mediabot@dev

systemd-run \
  --unit=mediabot-resume-dev \
  --on-active=10m \
  /bin/systemctl start mediabot@dev
```

Or use the helper if available:

```bash
tools/dev/mbctl dev pause 10m
```

---

# Wiki/documentation problems

## `commit_wiki.sh` appears as untracked

### Symptom

```text
?? commit_wiki.sh
```

### Cause

`commit_wiki.sh` is a local helper script, not a public wiki page.

### Fix

Ignore it locally via `.git/info/exclude`:

```bash
cd /home/mediabot/mediabot_v3.wiki || exit 1

cat >> .git/info/exclude <<'EOF'

# Local wiki helper scripts
commit_wiki.sh

# Local backups generated during wiki edits
.backup_*/
.backup_nav_*/
.backup_commands_*/
EOF
```

---

## Command docs show bogus levels such as `id>` or `off]`

### Cause

The command documentation generator parsed `|` characters inside command syntax as field delimiters.

### Fix

Use the updated command-doc generator that recognizes known level fields and supports syntax strings containing `|`.

Then verify:

```bash
grep -nE '^## (id>|nick> \[duration\]|off\])$' Command-level-index.md \
  && echo "ERROR: bogus levels remain" \
  || echo "OK: no bogus syntax fragments used as levels"
```

The audit should report:

```text
Malformed help rows detected: 0
Dispatch commands without help entry: None detected
```

---

# Before asking for help

When reporting a bug, include:

- exact command typed;
- exact bot output;
- relevant log lines;
- `perl -c` result;
- targeted test result if applicable;
- current config path;
- whether it is dev, Epiknet, Undernet, or another instance;
- whether the DB is fresh install or historical upgraded DB.

Useful bundle:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict --types --indexes
./t/full_test.sh -d /tmp/mediabot_tests
```

---

## See also

- [Installation](Installation)
- [Configuration](Configuration)
- [Running with systemd](Running-with-systemd)
- [Testing](Testing)
- [Partyline](Partyline)
- [Database model](Database-model)
- [Release and upgrade notes](Release-and-upgrade-notes)

<!-- MB298-PLUGIN-DOCS-START -->
## Plugin and external-script troubleshooting

### `Public command 'pyhello' not found`

Check:

```text
.plugins config
.plugins loaded
.scriptdryrun config
.scriptdryrun status
```

Common causes:

- plugin autoload is disabled;
- `Mediabot::Plugin::ScriptDryRun` is not in the enabled module list;
- the plugin is loaded but disabled;
- the command is missing from `ROUTES` or `COMMANDS`;
- the route uses the built-in name instead of the conflict-free alias;
- the script path is not relative to `plugins/scripts`;
- the extension is not `.pl`, `.py` or `.tcl`;
- the apply scope guard rejected a broad fallback.

Reference aliases:

```text
proll
p8ball
pchoose
```

Do not replace the built-in `roll`, `8ball` or `choose` commands accidentally.

### The script runs but no IRC answer appears

Inspect:

```text
.scriptdryrun last
```

Common causes:

- `ACTION_MODE=dry-run`;
- `ALLOW_IRC=no`;
- the action plan is invalid;
- the script returned `ok:false`;
- the script returned a non-empty `errors` array;
- the script timed out;
- the subprocess exited non-zero;
- the reply target was rejected;
- the output contained CR, LF or NUL characters.

### Invalid JSON response

STDOUT must contain exactly one JSON object.

Correct success shape:

```json
{
  "protocol": "mediabot-script-v1",
  "ok": true,
  "actions": [
    {
      "type": "reply",
      "text": "hello"
    }
  ]
}
```

Correct failure shape:

```json
{
  "protocol": "mediabot-script-v1",
  "ok": false,
  "errors": [
    "reason here"
  ]
}
```

Debug text belongs on STDERR or in a `log` action.

### Plugin reload creates duplicate behavior

The plugin probably registered an EventBus listener without removing it.

A reload-safe plugin must:

1. store the exact entry returned by `events->on(...)`;
2. implement `unregister()`;
3. call `events->off($event => $entry)`;
4. avoid clearing listeners owned by other plugins.

See the complete lifecycle example in [Developing plugins](Developing-plugins).

### Plugin is disabled but still reacts

`PluginManager->disable()` changes manager state but leaves existing EventBus subscriptions in place.

The callback must check the manager enabled state before side effects:

```perl
return unless $self->plugin_enabled;
```

See:

- [Developing plugins](Developing-plugins)
- [Plugin and script bridge](Plugin-and-script-bridge)
- [Testing](Testing)
<!-- MB298-PLUGIN-DOCS-END -->
