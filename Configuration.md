# Configuration

`mediabot.sample.conf` is the configuration reference; `./configure` is the supported way to create or synchronize a real instance file.

Never copy secrets into documentation, commit a real config, or execute the INI file with `source`/`eval`.

## Create or synchronize a config

Fresh install:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
./configure
```

Synchronize an existing config without touching the database or CPAN:

```bash
./configure --config mediabot.conf --sync-only
```

Audit the config engine directly:

```bash
perl install/configure_config.pl \
  --sample mediabot.sample.conf \
  --config mediabot.conf \
  --mode audit \
  --strict
```

Read one value safely:

```bash
perl install/configure_config.pl \
  --config mediabot.conf \
  --get main.MAIN_PROG_CMD_CHAR
```

The synchronizer creates a timestamped backup, preserves existing/custom values, adds missing defaults, normalizes duplicate active keys and never applies generated drift SQL automatically.

## Core sections

| Section | Purpose | Review first |
| --- | --- | --- |
| `[main]` | Identity, prefix, paths, logging, retention, Partyline and proactive feature gates | `MAIN_PROG_CMD_CHAR`, `MAIN_PID_FILE`, `MAIN_LOG_FILE`, `LANG`, send-armed switches |
| `[mysql]` | MariaDB connection | host, port, database, dedicated user and private password |
| `[connection]` | IRC identity and selected network | nick, username, server network/type, optional server password |
| `[undernet]`, `[libera]` | Network-specific authentication | service credentials only for the selected network |
| `[antiflood]` | Input/output flood limits and state lifetime | keep bounded defaults until live observation justifies changes |
| `[metrics]` | Prometheus listener | disabled unless intentionally exposed; prefer loopback |
| `[plugins]` | In-process plugins and external-script routes | leave disabled until the plugin guide is understood |
| `[update]` | Built-in update policy | use only with the matching systemd lifecycle contract |

## Provider and feature sections

| Section | Used by | Channel gate |
| --- | --- | --- |
| `[openai]` | `!tellme` and provider-neutral AI calls | `+chatGPT` |
| `[anthropic]` | `!ai`, summaries, Wit/Quip/Spark provider selection | `+Claude`, plus feature-specific gates |
| `[gemini]` | `!gemini` and automatic provider selection | `+Gemini` |
| `[hailo]` | Per-channel Hailo brains and post-editing | `+Hailo`, `+HailoLearn`, `+HailoRespond`, optional `+HailoChatter` |
| `[radio]` | Icecast/Liquidsoap and shared radio API | `+Radio`, separate `+RadioPub` announcements |
| `[fullop]` | Open-channel operator policy | `+Fullop` |
| `[chromium]` | Bounded rendered-page metadata extraction | normally reached through URL chansets |
| `[fortnite]`, `[tmdb]`, `[horoscope]`, `[tavily]` | Optional external features | command/feature specific |
| `[shorturl]`, `[tinyurl]` | Short URL providers | feature-specific runtime path |

A configured API key does not enable a channel. A chanset does not replace a missing API key. Both conditions must be satisfied where applicable.

## Paths and instance isolation

Every running instance needs its own:

- source/runtime directory;
- config file;
- PID file;
- application log;
- Partyline status path and port;
- IRC identity;
- systemd instance environment file.

Example:

```text
/home/mediabot/mediabot_v3   mediabot.conf    mediabot@dev.service
/home/mediabot/mediabot3     mbundernet.conf  mediabot@undernet.service
```

Do not share one writable source tree between concurrently running instances.

## Secrets and permissions

Keep these private:

- database passwords;
- IRC service passwords;
- OpenAI, Anthropic, Gemini, TMDB, Tavily, short URL and other API keys;
- radio bearer-token files;
- mbweb session secret and `.env`;
- cookies and browser profiles.

Baseline checks:

```bash
stat -c '%U:%G %a %n' mediabot.conf
git status --short
git check-ignore -v mediabot.conf || true
```

The real config should normally be `mediabot:mediabot 600` and absent from Git status.

## IRC command prefix

The instance prefix comes from:

```ini
[main]
MAIN_PROG_CMD_CHAR=!
```

This wiki consistently writes IRC examples as `!command`. Partyline uses a separate dot-command interface and is not affected by `MAIN_PROG_CMD_CHAR`.

## Chansets

Chansets live in MariaDB, not in `mediabot.conf`. They control behavior per channel:

```irc
!chanset #channel +Games
!chanset #channel -Games
!features
```

Changing a chanset requires an authenticated global Administrator or per-channel level 450+. See [Chansets](Chansets) for the complete list and dependency rules.

## Validate after a change

Synchronize the config, then check Perl syntax. `--sync-only` **writes the config** and can prompt for missing values; it is not a read-only validation command. For inspection without synchronization, use the strict audit command above.

```bash
./configure --config mediabot.conf --sync-only
perl -I. -c mediabot.pl
```

Database contract:

```bash
perl tools/check_schema_drift.pl \
  --conf=mediabot.conf \
  --strict --types --indexes
```

Focused runtime restart:

```bash
sudo systemctl restart mediabot@dev.service
sudo systemctl status mediabot@dev.service --no-pager -l
tail -n 120 /home/mediabot/mediabot_v3/mediabot.log
```

Use the actual instance name, directory and config. Do not treat a clean systemd status as proof that IRC login, database access or a provider call succeeded.

## Related guides

- [Installation](Installation)
- [Chansets](Chansets)
- [Database migrations](Database-migrations)
- [Running with systemd](Running-with-systemd)
- [Troubleshooting](Troubleshooting)
