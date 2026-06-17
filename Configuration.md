# Configuration

This page documents the current Mediabot configuration model based on `mediabot.sample.conf`.

- Project version: `3.2dev-20260523_014607`
- Generated: `2026-05-24 05:39:47`
- Source: `mediabot.sample.conf`

## Important rules

- Keep real secrets only in your local `mediabot.conf`.
- Never commit real API keys, database passwords, IRC server passwords, CService passwords, NickServ passwords, channel keys, or DCC tokens.
- Prefer full-line comments. Avoid inline comments after values.
- Do not blindly replace an existing production config with the sample. Add missing keys carefully.
- For historical instances, especially old Undernet databases, review charset and retention settings before changing them.

## Fresh install versus existing instance

For a fresh install, use the project installer:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
./configure
```

`./configure` is the supported entry point. It creates a minimal `mediabot.conf` and handles the initial database setup.

`mediabot.sample.conf` is **not** the primary fresh-install starting point anymore. Use it as a reference to add optional or newer settings that `./configure` does not yet generate.

This is especially important because the current installer may still create a minimal config while the sample documents many newer runtime keys.

Recommended fresh-install flow:

1. run `./configure`;
2. let it create/recreate the new install database when prompted;
3. review the generated `mediabot.conf`;
4. compare it with `mediabot.sample.conf`;
5. add missing runtime keys only when needed;
6. run the schema checker and test suite.

For an existing production instance, compare the existing `mediabot.conf` with `mediabot.sample.conf` and only add missing runtime keys. Do not overwrite local secrets or instance-specific paths.

Important existing-instance cautions:

- `CHANNEL_LOG_RETENTION_DAYS=0` disables channel log purges.
- `USER_SEEN_RETENTION_DAYS=0` disables seen/activity purges.
- `CHARSET_MODE=utf8mb4` is recommended for new installs, but legacy databases may require `latin1` or `off`.
- `PARTYLINE_STATUS_JSON` should be unique per running bot instance.
- `METRICS_PORT` should be unique per host when multiple bots run on the same server.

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
| `MAIN_PROG_NAME` | `Mediabot` | Default language used by language-aware commands. DEFINE_LANG is used by dictionary/definition lookups. |
| `MAIN_PROG_MAXLEN` | `400` |  |
| `MAIN_PROG_CMD_CHAR` | `!` | IRC command prefix. |
| `MAIN_PROG_URL` | `http://www.domain.tld/mediabot` |  |
| `MAIN_PROG_BIRTHDATE` | `1556692931` |  |
| `MAIN_PID_FILE` | `/home/mediabot/mediabot_v3/mediabot.pid` | PID file path. |
| `RECONNECT_DELAY` | `30` | Delay before reconnecting after connection loss. |
| `MAIN_PROG_QUIT_MSG` | `So long and thanks for all the fish !` |  |
| `MAIN_LOG_FILE` | `/home/mediabot/mediabot_v3/mediabot.log` | Main log file path. |
| `MAIN_CHANNEL_NICKLIST_REFRESH_INTERVAL` | `300` |  |
| `MAIN_PROG_LIVE` | `1` |  |
| `MAIN_PROG_DEBUG` | `4` | Debug verbosity. |
| `CHANNEL_LOG_RETENTION_DAYS` | `90` | Channel log cleanup retention. Use `0` to disable purge on historical instances. |
| `USER_SEEN_RETENTION_DAYS` | `180` | USER seen/activity cleanup retention. Use `0` to disable purge on historical instances. |
| `EXEC_TIMEOUT_SECONDS` | `8` | Owner exec command timeout guard. |
| `MAIN_PROG_INITIAL_TRIGGER` | `1` |  |
| `YOUTUBE_APIKEY` | `********` |  |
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

### `[mysql]`

Database connection and charset behavior. Fresh installs should use `CHARSET_MODE=utf8mb4` unless a legacy database requires a different mode.

| Key | Sample value | Notes |
|---|---|---|
| `MAIN_PROG_DBUSER` | `mediabot` |  |
| `MAIN_PROG_DBHOST` | `localhost` |  |
| `MAIN_PROG_DBPASS` | `********` |  |
| `MAIN_PROG_DDBNAME` | `mediabot` |  |
| `MAIN_PROG_DBPORT` | `3306` |  |
| `CHARSET_MODE` | `utf8mb4` | Database charset/session mode: `utf8mb4`, `latin1`, or `off`. |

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
| `CONN_PASS` | `` | Optional IRC server password. Leave empty when not needed. |
| `CONN_BIND_IP` | `` | Optional local source IP for outbound IRC connection. |

### `[undernet]`

Undernet CService/X authentication settings.

| Key | Sample value | Notes |
|---|---|---|
| `UNET_CSERVICE_USERNAME` | `mediabot` |  |
| `UNET_CSERVICE_PASSWORD` | `********` |  |
| `UNET_CSERVICE_LOGIN` | `x@channels.undernet.org` |  |

### `[libera]`

Libera-style NickServ password support, used when `connection.CONN_NETWORK_TYPE=2`.

| Key | Sample value | Notes |
|---|---|---|
| `LIBERA_NICKSERV_PASSWORD` | `` | Used only when connection.CONN_NETWORK_TYPE=2. NickServ password for Libera-style NickServ authentication. |

### `[openai]`

Optional OpenAI integration used by ChatGPT/tellme-style commands.

| Key | Sample value | Notes |
|---|---|---|
| `API_KEY` | `` | Secret API key. Keep empty in sample and real value only in local config. |
| `API_URL` | `https://api.openai.com/v1/chat/completions` | API endpoint. |
| `MODEL` | `gpt-4o-mini` | Default AI model. |
| `FALLBACK_MODEL` | `` | Optional model fallback for some OpenAI errors. |
| `SYSTEM_PROMPT` | `You always answer in a helpful and serious way, precise and never start your answer wit...` | Default AI system behavior prompt. |
| `TEMPERATURE` | `0.7` | AI sampling temperature. |
| `TIMEOUT` | `20` | HTTP timeout in seconds. |
| `MAX_TOKENS` | `********` | AI max token budget. |
| `MAX_PRIVMSG` | `4` | Maximum IRC messages used for wrapped AI output. |
| `WRAP_BYTES` | `400` | Wrapping limit for IRC output. |
| `SLEEP_US` | `750000` | Delay between multi-line IRC outputs. |

### `[anthropic]`

Optional Anthropic Claude integration used by the `ai` command.

| Key | Sample value | Notes |
|---|---|---|
| `API_KEY` | `` | Secret API key. Keep empty in sample and real value only in local config. |
| `API_URL` | `https://api.anthropic.com/v1/messages` | API endpoint. |
| `API_VERSION` | `2023-06-01` | API version header/value. |
| `MODEL` | `claude-haiku-4-5-20251001` | Default AI model. |
| `RATE_MAX` | `5` | Claude per nick/channel request limit. |
| `RATE_WINDOW` | `60` | Claude rate-limit window in seconds. |
| `MAX_TOKENS` | `********` | AI max token budget. |
| `MAX_PRIVMSG` | `4` | Maximum IRC messages used for wrapped AI output. |
| `WRAP_BYTES` | `400` | Wrapping limit for IRC output. |
| `SLEEP_US` | `750000` | Delay between multi-line IRC outputs. |
| `SYSTEM_PROMPT` | `You are a helpful IRC assistant. Be concise.` | Default AI system behavior prompt. |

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
| `YOUTUBEDL_INCOMING` | `/home/mediabot/mediabot_v3/mp3` | Local MP3 cache/incoming directory. Runtime cache files should not be committed. |
| `RADIO_DOWNLOAD_ENABLED` | `0` | Safety toggle. `0` = cache-only; `1` = cache first, then allow `yt-dlp` downloads. Keep production instances at `0` unless deliberately opened. |
| `YTDLP_PATH` | `/usr/local/bin/yt-dlp` | Path to the `yt-dlp` executable. |
| `YTDLP_TIMEOUT` | `180` | Maximum download job age in seconds before the child process is cancelled. |
| `YTDLP_COOKIES_FILE` | `/home/mediabot/.config/yt-dlp/youtube.cookies.txt` | Optional YouTube cookies file. Must stay outside Git and public snapshots. |
| `YTDLP_REMOTE_COMPONENTS` | `ejs:github` | Optional `yt-dlp` remote components setting for YouTube challenge solving. |
| `LIQUIDSOAP_TELNET_HOST` | `127.0.0.1` | Liquidsoap telnet host. |
| `LIQUIDSOAP_TELNET_PORT` | `1235` | Liquidsoap telnet port for the dev radio stack. |
| `LIQUIDSOAP_QUEUE_ID` | `mediabot_queue` | Liquidsoap queue id used to build queue commands. |
| `RADIO_ICECAST_STATUS_BASE_URL` | `http://127.0.0.1:8000` | Local/private Icecast status base URL. |
| `RADIO_ICECAST_PUBLIC_BASE_URL` | `http://teuk.org:8000` | Public stream base URL shown to users. |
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

### `[fortnite]`

Optional Fortnite API integration.

| Key | Sample value | Notes |
|---|---|---|
| `API_KEY` | `` | Secret API key. Keep empty in sample and real value only in local config. |

### `[tmdb]`

Optional TMDB API integration.

| Key | Sample value | Notes |
|---|---|---|
| `API_KEY` | `` | Secret API key. Keep empty in sample and real value only in local config. |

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

Runtime redaction work in the bot also avoids logging some transient secrets, such as DCC passive tokens and channel JOIN keys. The configuration files still need to be protected separately.

## Database validation after config changes

After changing database settings, validate the live schema:

```bash
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict
```

For a specific instance config:

```bash
perl tools/check_schema_drift.pl --conf=/path/to/mediabot.conf --strict
```

See also:

- [Installation](Installation)
- [Database model](Database-model)
- [Testing](Testing)
- [Troubleshooting](Troubleshooting)

---

## Channel feature flags and social commands

Recent Mediabot v3 development builds use `CHANSET_LIST` / `CHANNEL_SET` as runtime reference data for channel behavior.

Important flags:

| Chanset | Meaning |
|---|---|
| `AchievementAnnounce` | Publicly announce achievement unlocks. Without it, achievements still unlock silently. |
| `Games` | Allows playful public commands: `duel`, `horoscope`, `compat`, `quotegame`. |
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
