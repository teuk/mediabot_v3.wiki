# Configuration

This page documents the current Mediabot configuration model based on `mediabot.sample.conf`.

- Documentation target: stable `3.3` release
- Source of truth: `mediabot.sample.conf`
- Active sample keys in the validated 3.3 release: `125`

## Important rules

- Keep real secrets only in your local `mediabot.conf`.
- Never commit real API keys, database passwords, IRC server passwords, CService passwords, NickServ passwords, channel keys, or DCC tokens.
- Prefer full-line comments. Avoid inline comments after values.
- Do not blindly replace an existing production config with the sample. Add missing keys carefully.
- For historical instances, especially old Undernet databases, review charset and retention settings before changing them.

## Fresh install versus existing instance

`mediabot.sample.conf` is the single configuration source of truth.

### Fresh installation

Run:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
./configure
```

The wizard generates a **complete** `mediabot.conf` containing every active safe
default from the sample. It also applies dynamic paths, creates the fresh
database and application DB account, installs Perl modules through CPAN,
configures IRC records, validates database drift and performs a strict final
audit.

It does not generate a minimal file that must later be completed by hand.

Deployment-specific or dangerous options remain commented or disabled. In
particular:

```ini
PARTYLINE_EVAL_ENABLED=0
```

### Existing installation

Running the wizard against an existing config is preservation-first:

```bash
./configure --config mediabot.conf
```

It:

- creates a timestamped backup under `config-backups/`;
- preserves current values, secrets, custom keys and custom sections;
- adds missing active defaults from the sample;
- normalises duplicate active keys and sections;
- offers dependency and IRC review without forcing them;
- offers database drift analysis without recreating the database by default;
- never applies generated migration SQL automatically.

Useful maintenance modes:

```bash
./configure --config mediabot.conf --sync-only
./configure --config mediabot.conf --drift-only
```

Read-only audit:

```bash
perl install/configure_config.pl \
  --sample mediabot.sample.conf \
  --config mediabot.conf \
  --mode audit \
  --strict
```

Never `source` or `eval` `mediabot.conf`. It is parsed as INI data, not shell
code.

### Instance-specific cautions

- `CHANNEL_LOG_RETENTION_DAYS=0` disables channel-log purges.
- `USER_SEEN_RETENTION_DAYS=0` disables seen/activity purges.
- `CHARSET_MODE=utf8mb4` is recommended for fresh databases; legacy databases
  may require `latin1` or `off` until a controlled migration.
- `PARTYLINE_STATUS_JSON` must be unique per running instance.
- `METRICS_PORT` must be unique per host for every metrics-enabled instance.
- `MAIN_PID_FILE` must be unique per running instance and is protected by an
  atomic process lock.

## Section overview

| Section | Purpose |
|---|---|
| `[main]` | Core bot runtime settings: command prefix, logs, PID file, debug level, Partyline, retention, DCC, language defaults, trivia, YouTube search, and runtime guard values. |
| `[mysql]` | Database connection and charset behavior. Fresh installs should use `CHARSET_MODE=utf8mb4` unless a legacy database requires a different mode. |
| `[connection]` | IRC network identity and connection settings. |
| `[undernet]` | Undernet CService/X authentication settings. |
| `[libera]` | Libera-style NickServ password support, used when `connection.CONN_NETWORK_TYPE=2`. |
| `[openai]` | Optional OpenAI integration used by ChatGPT/tellme-style commands. |
| `[anthropic]` | Optional Anthropic Claude integration used by the `ai` command. |
| `[antiflood]` | Memory-backed antiflood guards and cache settings. These do not require database schema changes. |
| `[chromium]` | Chromium fallback settings for URL/title rendering on JavaScript-heavy sites. |
| `[metrics]` | Prometheus exporter settings. |
| `[radio]` | Icecast, Liquidsoap, MP3 cache, and optional `yt-dlp` integration settings. |
| `[hailo]` | Hailo learning bounds. |
| `[fortnite]` | Optional Fortnite API integration. |
| `[tmdb]` | Optional TMDB API integration. |

## Configuration sections

### `[main]`

Core bot runtime settings: command prefix, logs, PID file, debug level, Partyline, retention, DCC, language defaults, trivia, YouTube search, and runtime guard values.

| Key | Sample value | Notes |
|---|---|---|
| `MAIN_PROG_NAME` | `Mediabot` | Human-readable bot/application name. |
| `MAIN_PROG_MAXLEN` | `400` |  |
| `MAIN_PROG_CMD_CHAR` | `!` | IRC command prefix. |
| `MAIN_PROG_URL` | `http://www.domain.tld/mediabot` |  |
| `MAIN_PROG_BIRTHDATE` | `1556692931` | Unix timestamp used as the historical bot birth date. |
| `MAIN_PID_FILE` | `/home/mediabot/mediabot_v3/mediabot.pid` | PID file path. Each instance needs a unique path. Current runtime keeps an atomic lock for the process lifetime and removes the file on clean shutdown. |
| `RECONNECT_DELAY` | `30` | Delay before reconnecting after connection loss. |
| `MAIN_PROG_QUIT_MSG` | `So long and thanks for all the fish !` |  |
| `MAIN_LOG_FILE` | `/home/mediabot/mediabot_v3/mediabot.log` | Main log file path. |
| `MAIN_CHANNEL_NICKLIST_REFRESH_INTERVAL` | `300` |  |
| `MAIN_PROG_LIVE` | `1` | Enables live IRC-style logging when set. |
| `MAIN_PROG_DEBUG` | `0` | Debug verbosity. |
| `CHANNEL_LOG_RETENTION_DAYS` | `90` | Channel log cleanup retention. Use `0` to disable purge on historical instances. |
| `USER_SEEN_RETENTION_DAYS` | `180` | USER seen/activity cleanup retention. Use `0` to disable purge on historical instances. |
| `EXEC_TIMEOUT_SECONDS` | `8` | Owner exec command timeout guard. |
| `MAIN_PROG_INITIAL_TRIGGER` | `1` |  |
| `YOUTUBE_APIKEY` | *(empty)* |  |
| `NICK_TRIGGER` | `1` |  |
| `PARTYLINE_PORT` | `23456` | Partyline TCP port. |
| `DCC_DEBUG_HINTS` | `0` | Low-level DCC diagnostics. Keep disabled unless debugging. |
| `PARTYLINE_EVAL_ENABLED` | `0` | Dangerous eval command switch. Keep disabled unless fully trusted. |
| `PARTYLINE_EVAL_TIMEOUT_SECONDS` | `5` |  |
| `PARTYLINE_STATUS_JSON` | `/home/mediabot/mediabot_v3/run/partyline_sessions.json` | Partyline session status JSON path. Use a unique path per instance. |
| `LANG` | `en` | Default language for language-aware commands. |
| `DEFINE_LANG` | `en` | Dictionary/definition lookup language. |
| `TRIVIA_TIMEOUT` | `30` | Trivia answer timeout. |
| `YT_SEARCH_RESULTS` | `3` | Number of YouTube search results to return. |
| `PARTYLINE_LOGIN_MAX_FAILURES` | `5` | Maximum failed logins per Partyline session before closure. |
| `PARTYLINE_LOGIN_IP_MAX_FAILURES` | `15` | Maximum failed logins per source IP in the configured window. |
| `PARTYLINE_LOGIN_IP_WINDOW_SECONDS` | `600` | Per-IP Partyline login failure window. |
| `PARTYLINE_LOGIN_IP_MAX_ENTRIES` | `1024` | Bound on the in-memory per-IP failure map. |
| `QUOTE_DELETE_CHANNEL_LEVEL` | `100` | Minimum channel level allowed to delete quotes. |
| `REPORT_DAILY_HOUR` | `0` | Daily report wall-clock hour. |
| `REPORT_DAILY_MINUTE` | `0` | Daily report wall-clock minute. |
| `REPORT_WEEKLY_WDAY` | `1` | Weekly report weekday. |
| `REPORT_WEEKLY_HOUR` | `0` | Weekly report wall-clock hour. |
| `REPORT_WEEKLY_MINUTE` | `0` | Weekly report wall-clock minute. |

### `[mysql]`

Database connection and charset behavior. Fresh installs should use `CHARSET_MODE=utf8mb4` unless a legacy database requires a different mode.

| Key | Sample value | Notes |
|---|---|---|
| `MAIN_PROG_DBUSER` | `mediabot` |  |
| `MAIN_PROG_DBHOST` | `localhost` |  |
| `MAIN_PROG_DBPASS` | *(empty)* |  |
| `MAIN_PROG_DDBNAME` | `mediabot` |  |
| `MAIN_PROG_DBPORT` | `3306` |  |
| `CHARSET_MODE` | `utf8mb4` | Database charset/session mode: `utf8mb4`, `latin1`, or `off`. |

#### Development 3.4dev: queryable channel log archive

> This section documents the moving `3.4dev` line. The stable 3.3 defaults
> remain unchanged and the archive is disabled unless an archive database name
> is configured.

The archive keeps old channel events queryable in a second logical database on
the **same MariaDB server**. It does not move work to another server: both
databases still share CPU, storage and the MariaDB buffer pool.

The feature is disabled by default:

```ini
[mysql]
CHANNEL_LOG_ARCHIVE_DBNAME=
```

A conservative presence-only example is:

```ini
[mysql]
CHANNEL_LOG_ARCHIVE_DBNAME=archives_mediabot
CHANNEL_LOG_ARCHIVE_PRESENCE_DAYS=7
CHANNEL_LOG_ARCHIVE_EVENTS=join,quit,mode,part,nick,kick
CHANNEL_LOG_ARCHIVE_CONTENT_DAYS=0
CHANNEL_LOG_ARCHIVE_CONTENT_EVENTS=public,action,notice,topic,invite
CHANNEL_LOG_ARCHIVE_MAX_PER_RUN=200000
```

| Key | Meaning |
|---|---|
| `CHANNEL_LOG_ARCHIVE_DBNAME` | Logical database containing `CHANNEL_LOG_ARCHIVE`. Empty disables the worker. Only letters, digits and `_` are accepted. |
| `CHANNEL_LOG_ARCHIVE_PRESENCE_DAYS` | Presence events older than this age become eligible. Runtime range: 1–3650 days. |
| `CHANNEL_LOG_ARCHIVE_EVENTS` | Presence event types moved by the first retention policy. |
| `CHANNEL_LOG_ARCHIVE_CONTENT_DAYS` | Content retention age. `0` keeps content in the live table. Runtime range when enabled: 1–36500 days. |
| `CHANNEL_LOG_ARCHIVE_CONTENT_EVENTS` | Content event types moved when `CONTENT_DAYS` is greater than zero. |
| `CHANNEL_LOG_ARCHIVE_MAX_PER_RUN` | Strict ceiling for one daily pass. Runtime range: 5000–2000000 rows. |

When the archive is enabled, keep the legacy live-table purge disabled:

```ini
[main]
CHANNEL_LOG_RETENTION_DAYS=0
```

The legacy purge is monolithic and cannot prove that every row outside the
bounded archive pass was copied. Mediabot therefore refuses that purge while
`CHANNEL_LOG_ARCHIVE_DBNAME` is configured.

Create the logical archive database once with an administrative MariaDB
account. Replace the example database and account names with the local values:

```sql
CREATE DATABASE IF NOT EXISTS `archives_mediabot`
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

GRANT SELECT, INSERT, CREATE
ON `archives_mediabot`.*
TO 'mediabot'@'localhost';

SHOW GRANTS FOR 'mediabot'@'localhost';
```

The bot creates `CHANNEL_LOG_ARCHIVE` with `CREATE TABLE ... LIKE CHANNEL_LOG`
when needed. It moves rows in batches of 5000 using an
insert–verify–delete sequence and preserves the original primary keys. A
failed verification prevents deletion from the live table.

The worker is scheduled daily and runs in an isolated child process, so a
catch-up pass does not block the IRC event loop. The age predicate is based on
“older than N days”, allowing an instance that was offline to catch up on its
next passes, subject to `MAX_PER_RUN`.

Archive-aware history commands query each useful table separately and merge
the results in Perl. A `content` lookup does not open a presence-only archive,
and recent-window commands continue to use the live table.

See also:

- [Development line 3.4dev](Development-line-3.4dev)
- [Database model — CHANNEL_LOG archive](Database-model#development-34dev-channel-log-archive)
- [Partyline runtime status](Partyline#runtime-health-status)
- [Archive troubleshooting](Troubleshooting#development-34dev-channel-history-archive)

### `[connection]`

IRC network identity and connection settings.

| Key | Sample value | Notes |
|---|---|---|
| `CONN_NICK` | `mediabot` |  |
| `CONN_SERVER_NETWORK` | `Undernet` |  |
| `CONN_IRCNAME` | `mediabot` |  |
| `CONN_NETWORK_TYPE` | `1` |  |
| `CONN_USERMODE` | `+iw` |  |
| `CONN_USERNAME` | `mediabot` |  |
| `CONN_PASS` | *(empty)* | Optional IRC server password. Leave empty when not needed. |
| `CONN_BIND_IP` | *(empty)* | Optional local source IP for outbound IRC connection. |

### `[undernet]`

Undernet CService/X authentication settings.

| Key | Sample value | Notes |
|---|---|---|
| `UNET_CSERVICE_USERNAME` | *(empty)* |  |
| `UNET_CSERVICE_PASSWORD` | *(empty)* |  |
| `UNET_CSERVICE_LOGIN` | `x@channels.undernet.org` |  |

### `[libera]`

Libera-style NickServ password support, used when `connection.CONN_NETWORK_TYPE=2`.

| Key | Sample value | Notes |
|---|---|---|
| `LIBERA_NICKSERV_PASSWORD` | *(empty)* | Used only when connection.CONN_NETWORK_TYPE=2. NickServ password for Libera-style NickServ authentication. |

### `[openai]`

Optional OpenAI integration used by ChatGPT/tellme-style commands.

| Key | Sample value | Notes |
|---|---|---|
| `API_KEY` | *(empty)* | Secret API key. Keep empty in sample and real value only in local config. |
| `API_URL` | `https://api.openai.com/v1/chat/completions` | API endpoint. |
| `MODEL` | `gpt-4o-mini` | Default AI model. |
| `FALLBACK_MODEL` | *(empty)* | Optional model fallback for some OpenAI errors. |
| `SYSTEM_PROMPT` | `You always answer in a helpful and serious way, precise and never start your answer with « Oh là là » when the answer is in French. Always respond using a maximum of 10 lines of text and line-based. There is one chance on two the answer contains emojis.` | Default AI system behavior prompt. |
| `TEMPERATURE` | `0.7` | AI sampling temperature. |
| `TIMEOUT` | `20` | HTTP timeout in seconds. |
| `MAX_TOKENS` | `400` | AI max token budget. |
| `MAX_PRIVMSG` | `4` | Maximum IRC messages used for wrapped AI output. |
| `WRAP_BYTES` | `400` | Wrapping limit for IRC output. |
| `SLEEP_US` | `750000` | Delay between multi-line IRC outputs. |

### `[anthropic]`

Optional Anthropic Claude integration used by the `ai` command.

| Key | Sample value | Notes |
|---|---|---|
| `API_KEY` | *(empty)* | Secret API key. Keep empty in sample and real value only in local config. |
| `API_URL` | `https://api.anthropic.com/v1/messages` | API endpoint. |
| `API_VERSION` | `2023-06-01` | API version header/value. |
| `MODEL` | `claude-haiku-4-5-20251001` | Default AI model. |
| `RATE_MAX` | `5` | Claude per nick/channel request limit. |
| `RATE_WINDOW` | `60` | Claude rate-limit window in seconds. |
| `MAX_TOKENS` | `400` | AI max token budget. |
| `MAX_PRIVMSG` | `4` | Maximum IRC messages used for wrapped AI output. |
| `WRAP_BYTES` | `400` | Wrapping limit for IRC output. |
| `SLEEP_US` | `750000` | Delay between multi-line IRC outputs. |
| `SYSTEM_PROMPT` | `You are a helpful IRC assistant. Be concise.` | Default AI system behavior prompt. |
| `PERSONA_TTL_HOURS` | `1` | Retention time for cached Claude persona/history state. |

### `[antiflood]`

Memory-backed antiflood guards and cache settings. These do not require database schema changes.

| Key | Sample value | Notes |
|---|---|---|
| `CHANFLOOD_WINDOW` | `10` | AF4 channel input sliding window in seconds. |
| `CHANFLOOD_MAX_COMMANDS` | `8` | AF4 maximum commands per channel window. |
| `CHANFLOOD_SILENCE` | `30` | AF4 silence duration when enforced. |
| `CHANFLOOD_NOTIFY_COOLDOWN` | `60` | AF4 notification cooldown. |
| `NICKFLOOD_WINDOW` | `5` | AF3 per-nick sliding window in seconds. |
| `NICKFLOOD_MAX_COMMANDS` | `5` | AF3 maximum commands per nick window. |
| `NICKFLOOD_NOTIFY_COOLDOWN` | `30` | AF2 per-nick notice cooldown. |
| `NICKFLOOD_STATE_TTL` | `120` | AF3 memory cleanup TTL. |
| `OUTPUT_PARAMS_CACHE_TTL` | `60` | AF1 DB-backed output flood parameter cache TTL. |
| `OUTPUT_STATE_TTL` | `300` | AF1 output state cleanup TTL. |
| `OUTPUT_PARAMS_STATE_TTL` | `600` | AF1 parameter cache cleanup TTL. |
| `OUTPUT_GLOBAL_WINDOW` | `10` | Global outbound flood window in seconds. |
| `OUTPUT_GLOBAL_MAX_MSG` | `20` | Maximum outbound messages in the global window. |
| `OUTPUT_GLOBAL_SILENCE` | `15` | Global outbound silence duration after the limit is reached. |

### `[chromium]`

Chromium fallback settings for URL/title rendering on JavaScript-heavy sites.

| Key | Sample value | Notes |
|---|---|---|
| `VIRTUAL_TIME_BUDGET` | `3500` | Chromium virtual time budget in milliseconds. |
| `ALARM_TIMEOUT` | `12` | Chromium process timeout in seconds. |
| `FACEBOOK_VIRTUAL_TIME_BUDGET` | `6500` | Facebook/Reels-specific Chromium virtual time budget. |
| `FACEBOOK_ALARM_TIMEOUT` | `22` | Facebook/Reels-specific Chromium timeout. |

### `[metrics]`

Prometheus exporter settings.

| Key | Sample value | Notes |
|---|---|---|
| `METRICS_ENABLED` | `0` | Prometheus exporter enable switch. Use `1` to expose metrics for Prometheus. |
| `METRICS_BIND` | `127.0.0.1` | Prometheus exporter bind address. Keep local unless Prometheus scrapes remotely through a secured path. |
| `METRICS_PORT` | `9108` | Prometheus exporter port. Must be unique for each metrics-enabled bot instance on the same host. |

Metrics are optional and enabled per instance.

Example:

```ini
[metrics]
METRICS_ENABLED=1
METRICS_BIND=127.0.0.1
METRICS_PORT=9108
```

For another instance on the same host:

```ini
[metrics]
METRICS_ENABLED=1
METRICS_BIND=127.0.0.1
METRICS_PORT=9109
```

Validate locally:

```bash
curl -s http://127.0.0.1:9108/metrics | grep '^mediabot_'
```

The recommended Grafana dashboard is:

```text
contrib/grafana/grafana_mediabot_community_hourly_v3.json
```

See:

- [Monitoring with Prometheus and Grafana](Monitoring-with-Prometheus-and-Grafana)


### `[radio]`

Radio/Icecast, Liquidsoap queue control, MP3 cache, and optional `yt-dlp` integration.

| Key | Sample value | Notes |
|---|---|---|
| `YOUTUBEDL_INCOMING` | `/tmp` | Local MP3 cache/incoming directory. Runtime cache files should not be committed. |
| `RADIO_DOWNLOAD_ENABLED` | `0` | Safety toggle. `0` = cache-only; `1` = cache first, then allow `yt-dlp` downloads. Keep production instances at `0` unless deliberately opened. |
| `YTDLP_PATH` | `/usr/bin/yt-dlp` | Path to the `yt-dlp` executable. |
| `YTDLP_TIMEOUT` | `180` | Maximum download job age in seconds before the child process is cancelled. |
| `YTDLP_COOKIES_FILE` | *(empty)* | Optional YouTube cookies file. Must stay outside Git and public snapshots. |
| `YTDLP_REMOTE_COMPONENTS` | `ejs:github` | Optional `yt-dlp` remote components setting for YouTube challenge solving. |
| `LIQUIDSOAP_TELNET_HOST` | `127.0.0.1` | Liquidsoap telnet host. |
| `LIQUIDSOAP_TELNET_PORT` | `1235` | Liquidsoap telnet port for the dev radio stack. |
| `LIQUIDSOAP_QUEUE_ID` | `mediabot_queue` | Liquidsoap queue id used to build queue commands. |
| `RADIO_ICECAST_STATUS_BASE_URL` | `http://127.0.0.1:8000` | Local/private Icecast status base URL. |
| `RADIO_ICECAST_PUBLIC_BASE_URL` | `http://example.com:8000` | Public stream base URL shown to users. |
| `RADIO_ICECAST_TIMEOUT` | `5` | Icecast HTTP timeout. |
| `RADIO_ICECAST_PRIMARY_MOUNT` | `/radio.mp3` | Default Icecast mount for the current radio stack. |

Recommended production/cache-only policy:

```ini
RADIO_DOWNLOAD_ENABLED=0
```

Recommended dev/download-enabled policy:

```ini
RADIO_DOWNLOAD_ENABLED=1
YTDLP_COOKIES_FILE=/home/mediabot/.config/yt-dlp/youtube.cookies.txt
YTDLP_REMOTE_COMPONENTS=ejs:github
```

`radiocheck` can verify that paths are visible and that cookies are readable, but it cannot guarantee that YouTube will accept the session.

See:

- [Radio integration](Radio)

### `[hailo]`

Hailo learning bounds.

| Key | Sample value | Notes |
|---|---|---|
| `HAILO_LEARN_MAX_WORDS` | `20` |  |
| `HAILO_LEARN_MIN_WORDS` | `3` |  |
| `HAILO_CHATTER_RATE_WINDOW` | `60` | Window used to measure channel activity for adaptive chatter. |
| `HAILO_CHATTER_REFERENCE_MSGS` | `10` | Reference number of messages used by adaptive chatter. |
| `HAILO_CHATTER_MIN_FACTOR_PCT` | `10` | Minimum adaptive chatter factor as a percentage. |

### `[fortnite]`

Optional Fortnite API integration.

| Key | Sample value | Notes |
|---|---|---|
| `API_KEY` | *(empty)* | Secret API key. Keep empty in sample and real value only in local config. |

### `[tmdb]`

Optional TMDB API integration.

| Key | Sample value | Notes |
|---|---|---|
| `API_KEY` | *(empty)* | Secret API key. Keep empty in sample and real value only in local config. |

## Runtime instance files

Runtime supervision is handled outside `mediabot.conf`.

When using systemd, each instance should have an environment file under:

```text
/etc/default/mediabot-<instance>
```

The Mediabot configuration file itself may stay at the root of the instance directory.

Example single-instance layout:

```text
/home/mediabot/mediabot_v3/mediabot.conf
```

Example multi-instance layout:

```text
/home/mediabot/mediabot_v3/mediabot.conf
/home/mediabot/mediabot3/mbundernet.conf
```

Example environment file:

```bash
BOT_DIR=/home/mediabot/mediabot_v3
BOT_BIN=/home/mediabot/mediabot_v3/mediabot.pl
BOT_CONF=/home/mediabot/mediabot_v3/mediabot.conf
```

Do not store systemd runtime paths inside the sample config. Keep them in the instance environment file.

See:

- [Running with systemd](Running-with-systemd)

---

---

## Channel behavior flags / chansets

Mediabot uses `CHANSET_LIST` and `CHANNEL_SET` to enable or disable optional behavior per channel.

Use the IRC `chanset` command rather than editing `CHANNEL_SET` manually whenever possible:

```irc
m chanset #channel +Games
m chanset #channel -Games
m chanset #channel +AchievementAnnounce
m chanset #channel -AchievementAnnounce
```

Important recent chansets:

| Chanset | Purpose |
|---|---|
| `AchievementAnnounce` | Controls public achievement unlock announcements. Achievements still unlock silently when disabled. |
| `Games` | Controls playful commands such as `duel`, `horoscope`, `compat`, and `quotegame`. |
| `UrlTitle` | Enables URL title fetching. |
| `Youtube` | Enables YouTube URL details. |
| `YoutubeSearch` | Enables YouTube search commands. |
| `RandomQuote` | Enables random quote behavior. |
| `Claude` | Enables Claude-related behavior when configured. |
| `NoColors` | Strips colors from bot output where supported. |
| `AntiFlood` | Enables channel anti-flood checks. |

Recommended defaults for busy channels:

```text
-AchievementAnnounce
+Games only if the channel accepts playful commands
```

Recommended defaults for beta/test channels such as `#i/o`:

```text
+Games
+UrlTitle
+Youtube
+AchievementAnnounce only if users accept public unlock messages
```

The command `features` / `capabilities` / `caps` shows the current channel capabilities by NOTICE. The command `observatory` / `obs` shows a compact public live status view.

## Secrets

The sample must never contain real secrets.

Common secret-bearing keys include:

- `MAIN_PROG_DBPASS`
- `CONN_PASS`
- `API_KEY`
- `YOUTUBE_APIKEY`
- `UNET_CSERVICE_PASSWORD`
- `LIBERA_NICKSERV_PASSWORD`
- Twitter legacy keys if present in an old local config

Runtime output redaction also protects private authentication payloads, passive DCC tokens and service credentials in normal/debug logs. CR, LF and NUL are normalised before outbound logs, history and wire output. Configuration files still require mode `0600` and separate backup protection.

## Database validation after config changes

After changing database settings, validate the live schema:

```bash
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict --types --indexes
```

For a specific instance config:

```bash
perl tools/check_schema_drift.pl --conf=/path/to/mediabot.conf --strict --types --indexes
```

See also:

- [Installation](Installation)
- [Database model](Database-model)
- [Testing](Testing)
- [Troubleshooting](Troubleshooting)

---

## Channel feature flags and social commands

Mediabot 3.3 uses `CHANSET_LIST` / `CHANNEL_SET` as runtime reference data for channel behavior.

Important flags:

| Chanset | Meaning |
|---|---|
| `AchievementAnnounce` | Publicly announce achievement unlocks. Without it, achievements still unlock silently. |
| `Games` | Allows playful public commands: `duel`, `horoscope`, `compat`, `quotegame`. |
| `ChannelReport` | Enables channel report/summary behavior where configured. |
| `DidYouMean` | Enables guarded typo suggestions for unknown public commands. |
| `Factoids` | Enables shared channel factoids and `?keyword` recall. |
| `OnThisDay` | Enables `onthisday` / `otd` history lookup. |
| `OnThisDayDigest` | Enables the optional daily historical digest. |
| `UrlTitle` | Enables URL title fetching. |
| `Youtube` | Enables YouTube URL details. |
| `YoutubeSearch` | Enables YouTube search commands. |
| `RandomQuote` | Enables random quote behavior. |
| `Claude` | Enables Claude-related behavior when configured. |
| `NoColors` | Reduces/strips colors where supported. |
| `AntiFlood` | Enables anti-flood checks. |

Example:

```irc
chanset #i/o +Games
chanset #i/o -AchievementAnnounce
```

Useful diagnostics:

```irc
features
observatory
help chansets
```

<!-- MB298-PLUGIN-DOCS-START -->
## Plugin and external-script configuration

Mediabot supports trusted in-process Perl plugins and a guarded external-script bridge for Perl, Python and Tcl.

Keep the public sample disabled:

```ini
#[plugins]
#AUTOLOAD=0
#ENABLED=Mediabot::Plugin::ScriptDryRun

#[plugins.ScriptDryRun]
#COMMANDS=hello
#ROUTES=hello=examples/hello_perl.pl
#ACTION_MODE=dry-run
#ALLOW_IRC=no
#APPLY_REQUIRE_SCOPE=yes
```

Full reference route set:

```ini
[plugins]
AUTOLOAD=1
ENABLED=Mediabot::Plugin::ScriptDryRun

[plugins.ScriptDryRun]
COMMANDS=hello,pyhello,tclhello,proll,p8ball,pchoose
ROUTES=hello=examples/hello_perl.pl, pyhello=examples/hello_python.py, tclhello=examples/hello_tcl.tcl, proll=examples/roll.py, p8ball=examples/eightball.tcl, pchoose=examples/choose.pl
ACTION_MODE=apply
ALLOW_IRC=yes
APPLY_REQUIRE_SCOPE=yes
```

`roll`, `8ball` and `choose` already exist as built-in commands. The external examples therefore use `proll`, `p8ball` and `pchoose` to avoid shadowing them.

Canonical plugin keys:

```text
plugins.AUTOLOAD
plugins.ENABLED
```

Canonical ScriptDryRun keys:

```text
plugins.ScriptDryRun.SCRIPT
plugins.ScriptDryRun.COMMANDS
plugins.ScriptDryRun.ROUTES
plugins.ScriptDryRun.ACTION_MODE
plugins.ScriptDryRun.ALLOW_IRC
plugins.ScriptDryRun.APPLY_REQUIRE_SCOPE
```

Important behavior:

- `AUTOLOAD=0` means no configured plugin is loaded;
- `ACTION_MODE=dry-run` executes and validates scripts but applies nothing;
- `ACTION_MODE=apply` allows validated runtime actions;
- IRC `reply` and `notice` actions additionally require `ALLOW_IRC=yes`;
- `APPLY_REQUIRE_SCOPE=yes` is the safe default and rejects broad unscoped fallback execution;
- `ROUTES` is preferred over a broad `SCRIPT` fallback;
- script paths are relative to `plugins/scripts`;
- only `.pl`, `.py` and `.tcl` are supported;
- scripts exchange one `mediabot-script-v1` JSON object on STDIN/STDOUT.

Compatibility aliases remain accepted for older configurations, including:

```text
PLUGIN_AUTOLOAD
PLUGINS_AUTOLOAD
PLUGIN_ENABLED
PLUGINS_ENABLED
PLUGINS
SCRIPT_DRYRUN_SCRIPT
SCRIPT_DRYRUN_PATH
SCRIPT_DRYRUN_COMMANDS
SCRIPT_DRYRUN_ROUTES
SCRIPT_DRYRUN_ACTION_MODE
SCRIPT_DRYRUN_ALLOW_IRC
SCRIPT_DRYRUN_APPLY_REQUIRE_SCOPE
```

Prefer canonical keys for new deployments.

Never copy the sample over a live configuration. Merge the required keys into the instance-specific file while preserving credentials and local settings.

See:

- [Developing plugins](Developing-plugins)
- [Plugin and script bridge](Plugin-and-script-bridge)
<!-- MB298-PLUGIN-DOCS-END -->
