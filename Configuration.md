# Configuration

This page documents the configuration model used by Mediabot.

It focuses on the settings that matter most in real operation:
- where the configuration lives
- how the bot reads it
- which sections are important
- what each major key is used for
- how file-based configuration interacts with database state

This page is not meant to blindly mirror every historical key forever.
The goal is to explain the **real operational role** of the configuration.

---

## Configuration file location

The main configuration file is:

```text
mediabot.conf
```

Its exact path depends on how you installed the bot.

During `./configure`, you are asked where the config file should be written.
The bot then uses that path as its main runtime configuration source.

### Typical example
```text
/home/mediabot/mediabot_v3/mediabot.conf
```

---

## Example `mediabot.conf`

Below is a realistic example based on an actual Mediabot configuration layout.

**All credentials and secrets have been masked.**

```ini
; Config::Simple 4.58
; Fri Apr 10 14:08:12 2026

[connection]
CONN_SERVER_NETWORK=Radiocapsule
CONN_NICK=mediabot
CONN_USERMODE=+iw
CONN_NETWORK_TYPE=1
CONN_IRCNAME=mediabotv3
CONN_NICK_ALTERNATE=mediabotv3_
CONN_USERNAME=mediabot
CONN_PASS=**********

[mysql]
MAIN_PROG_DBHOST=localhost
MAIN_PROG_DBPASS=**********
MAIN_PROG_DBUSER=**********
MAIN_PROG_DDBNAME=**********
MAIN_PROG_DBPORT=3306

[radio]
RADIO_PUB=900
RADIO_PORT=8000
RADIO_SOURCE=0
YOUTUBEDL_INCOMING=/home/mediabot/mediabot_v3/mp3
LIQUIDSOAP_PLAYLIST=plglob(dot)m3u
RADIO_ADMINPASS=**********
LIQUIDSOAP_TELNET_PORT=1234
RADIO_HOSTNAME=myradio.com
YTDLP_PATH=/usr/local/bin/yt-dlp
LIQUIDSOAP_TELNET_HOST=localhost
RADIO_URL=radio.mp3
RADIO_JSON=status-json.xsl

[tmdb]
API_KEY=**********

[hailo]
HAILO_LEARN_MIN_WORDS=3
HAILO_LEARN_MAX_WORDS=20

[fortnite]
API_KEY=**********

[main]
MAIN_PROG_NAME=Mediabot
MAIN_SQL_FLOOD_PROTECT_DURATION=120
PARTYLINE_PORT=23456
MAIN_PROG_CMD_CHAR=#
MAIN_PROG_LIVE=1
MAIN_PROG_URL=http://www.domain.tld/mediabot
MAIN_PROG_INITIAL_TRIGGER=1
MAIN_PROG_BIRTHDATE=1556692931
NICK_TRIGGER=1
MAIN_LOG_FILE=/home/mediabot/mediabot_v3/mediabot.log
MAIN_SQL_FLOOD_PROTECT_COUNT=10
MAIN_PID_FILE=/home/mediabot/mediabot_v3/mediabot.pid
RANDOM_QUOTE=5400
MAIN_PROG_DEBUG=4
MAIN_PROG_MAXLEN=400
MAIN_PROG_TZ=America/New_York
MAIN_PROG_NAME_LOWER=mediabot
MAIN_PROG_QUIT_MSG=So long and thanks for all the fish !
YOUTUBE_APIKEY=**********

[undernet]
UNET_CSERVICE_PASSWORD=**********
UNET_CSERVICE_USERNAME=mediabot
UNET_CSERVICE_LOGIN=x@channels.undernet.org
UNET_CSERVICE_HOSTMASK=users.undernet.org

[openai]
API_KEY=**********
```

---

## What the main sections are used for

## `[connection]`
This section controls the bot's IRC identity and connection defaults.

### Key fields
- `CONN_SERVER_NETWORK`  
  Logical network name used by the bot. This matters because the final server choice may also depend on database state.
- `CONN_NICK`  
  Primary IRC nickname the bot will try to use.
- `CONN_NICK_ALTERNATE`  
  Fallback nickname if the primary nick is unavailable.
- `CONN_USERNAME`  
  IRC username/ident value.
- `CONN_IRCNAME`  
  IRC realname/gecos string.
- `CONN_USERMODE`  
  User modes set after connecting, for example `+iw`.
- `CONN_PASS`  
  Server password / connection password if required by the target IRC network.
- `CONN_NETWORK_TYPE`  
  Network-type selector used internally by the bot.

### Operational note
The bot does not always behave as if the final server were a fixed hardcoded string from the config file alone.  
In practice, network/server behavior can also involve database state and restart/jump overrides.

---

## `[mysql]`
This section controls the database connection used by the bot.

### Key fields
- `MAIN_PROG_DBHOST`  
  Database hostname.
- `MAIN_PROG_DBPORT`  
  Database port, usually `3306`.
- `MAIN_PROG_DBUSER`  
  Database username.
- `MAIN_PROG_DBPASS`  
  Database password.
- `MAIN_PROG_DDBNAME`  
  Database name.

### Operational note
If these values are wrong, the bot may:
- fail at startup
- lose auth/user/channel functionality
- behave strangely for command- and DB-backed features

Always verify that `mediabot.conf` matches the actual MariaDB/MySQL user and database created during `./configure`.

---

## `[radio]`
This section contains radio/media-related settings used by deployments that integrate Mediabot with streaming/media workflows.

### Key fields
- `RADIO_PUB`  
  Radio publication interval or publication-related runtime value.
- `RADIO_PORT`  
  Radio service port.
- `RADIO_SOURCE`  
  Source selector/flag used by the radio logic.
- `RADIO_HOSTNAME`  
  Hostname used for radio integration.
- `RADIO_URL`  
  Radio endpoint/path.
- `RADIO_JSON`  
  JSON/status endpoint path.
- `RADIO_ADMINPASS`  
  Administrative password for radio-side control.
- `YOUTUBEDL_INCOMING`  
  Directory used for incoming downloaded media.
- `YTDLP_PATH`  
  Path to `yt-dlp`.
- `LIQUIDSOAP_PLAYLIST`  
  Playlist file or pattern used by Liquidsoap.
- `LIQUIDSOAP_TELNET_HOST` / `LIQUIDSOAP_TELNET_PORT`  
  Telnet endpoint for Liquidsoap control.

### Operational note
If your deployment does not actively use radio/media features, many of these settings are less important day to day.
If it does, they become central and should be validated carefully.

---

## `[tmdb]`
This section stores the TMDB API key used by TMDB-related commands.

### Key fields
- `API_KEY`  
  TMDB API key.

### Operational note
If TMDB commands do not work, this is one of the first things to verify.

---

## `[hailo]`
This section controls Hailo learning behavior.

### Key fields
- `HAILO_LEARN_MIN_WORDS`  
  Minimum word count for learning input.
- `HAILO_LEARN_MAX_WORDS`  
  Maximum word count for learning input.

### Operational note
Even with correct config values, Hailo still depends on the Perl module being correctly installed and visible at runtime.

---

## `[fortnite]`
This section stores the API key for Fortnite-related features.

### Key fields
- `API_KEY`  
  Fortnite API key.

### Operational note
Only relevant if your deployment actually uses these features.

---

## `[main]`
This is one of the most important sections in the whole configuration.

### Key fields
- `MAIN_PROG_NAME`  
  Human-readable program name.
- `MAIN_PROG_NAME_LOWER`  
  Lowercase/internal-friendly version of the program name.
- `MAIN_PROG_CMD_CHAR`  
  Public command prefix used in channels.
- `MAIN_PROG_DEBUG`  
  Debug level.
- `MAIN_PROG_LIVE`  
  Live/logging/runtime display behavior flag.
- `MAIN_LOG_FILE`  
  Path to the main logfile.
- `MAIN_PID_FILE`  
  Path to the PID file.
- `MAIN_PROG_QUIT_MSG`  
  Default quit message.
- `MAIN_PROG_URL`  
  Project/bot URL reference.
- `MAIN_PROG_MAXLEN`  
  Maximum output length control.
- `MAIN_PROG_TZ`  
  Main timezone used by the bot.
- `MAIN_PROG_BIRTHDATE`  
  Bot birthdate or creation timestamp value used internally.
- `MAIN_PROG_INITIAL_TRIGGER`  
  Trigger-related startup behavior flag.
- `NICK_TRIGGER`  
  Nick-trigger behavior flag.
- `PARTYLINE_PORT`  
  TCP port used by the Partyline admin interface.
- `MAIN_SQL_FLOOD_PROTECT_COUNT`  
  Flood protection threshold.
- `MAIN_SQL_FLOOD_PROTECT_DURATION`  
  Flood protection duration window.
- `RANDOM_QUOTE`  
  Random quote timing/behavior value.
- `YOUTUBE_APIKEY`  
  API key used by YouTube-related functionality.

### Operational note
If you only review one section after installation, review `[main]`.

This section directly affects:
- command prefix
- debug/logging
- Partyline availability
- runtime behavior
- anti-flood behavior
- some public-facing command capabilities

---

## `[undernet]`
This section contains Undernet/X service-related settings.

### Key fields
- `UNET_CSERVICE_USERNAME`  
  Username used for CService authentication.
- `UNET_CSERVICE_PASSWORD`  
  Password used for CService authentication.
- `UNET_CSERVICE_LOGIN`  
  Login service target, e.g. `x@channels.undernet.org`.
- `UNET_CSERVICE_HOSTMASK`  
  Hostmask reference for the service.

### Operational note
Only relevant for deployments using this specific service/network workflow.

---

## `[openai]`
This section stores the API key for OpenAI-backed features.

### Key fields
- `API_KEY`  
  OpenAI API key.

### Operational note
If OpenAI-backed functionality is enabled in your deployment, this section is critical.
If not, it can remain unused.

---

## How the bot uses configuration

Mediabot does not rely only on `mediabot.conf`.

Its runtime behavior is built from **both**:

- the configuration file
- the database

That distinction matters.

### In practice
The config file usually provides:
- local runtime settings
- DB connection settings
- debug/logging settings
- partyline port
- bot identity defaults
- API keys and integration paths

The database usually provides:
- users
- hostmasks
- channels
- chansets
- network/server data
- command definitions
- timers and other runtime-managed objects

### Important consequence
If something behaves unexpectedly, always ask:

**Is this controlled by `mediabot.conf`, by the database, or by both?**

---

## Main operational areas

The most important configuration areas are:

- database connection
- bot identity
- network/server behavior
- logging and debug level
- partyline
- timers/runtime reload behavior
- feature-specific behavior

---

# Database configuration

The bot needs working DB credentials to start properly.

### What to verify
After installation, confirm that:
- the DB exists
- the DB user exists
- the credentials in `mediabot.conf` match reality
- the bot can connect at startup

### Typical symptom of DB misconfiguration
- startup fails early
- auth/user/channel features do not work
- schema-dependent commands behave strangely

---

# Bot identity and nickname

The bot identity comes mainly from the `[connection]` section.

### Important note
The configured nick is not always the whole story.
The bot can also change nickname at runtime via admin commands.

So when debugging nick-related issues, distinguish between:
- configured nick
- current live nick on IRC

---

# Network and server selection

This is one of the most important areas to understand.

## Key point
The bot does not necessarily treat the server purely as a fixed literal from the config file.

The 3.1 cycle included work around the fact that:
- the network is chosen from configuration
- server information is also tied to database state
- restart/jump behavior can inject a server override

### Practical consequence
When the bot connects, check the logs carefully.
They should tell you:
- which network was selected
- which server/port was chosen
- whether the source was:
  - config
  - database
  - explicit override

### When to suspect configuration here
If the bot:
- connects to the wrong server
- reconnects somewhere unexpected
- behaves differently after restart or jump

then verify:
- `mediabot.conf`
- DB network/server entries
- restart/jump override arguments

---

# Logging and debug level

Debug/logging settings are critical for real operation.

### Typical things controlled here
- logfile path
- debug level
- live/progress display behavior

### Operational advice
- use a low or moderate debug level for normal production use
- raise debug temporarily when reproducing a problem
- use `rehash` or admin commands where supported to reload logger/debug state

---

# Partyline configuration

The Partyline feature depends on configuration, especially:
- whether it is enabled
- which TCP port it listens on

### What to verify
- the configured port is what you expect
- firewall rules match that decision
- the Partyline is not exposed more broadly than intended

### Operational recommendation
Treat Partyline as an admin surface.
Protect it accordingly.

---

# Channel and chanset behavior

A large part of Mediabot behavior is channel-driven and database-backed.

That means channel-level behavior often comes from:
- `CHANNEL`
- `CHANSET_LIST`
- `CHANNEL_SET`

rather than from static config alone.

### Practical consequence
If a feature works in one channel but not another, the cause is often:
- channel configuration in DB
- chanset differences
- not the global config file

### Examples of channel-sensitive behavior
- URL-title behavior
- media helpers
- anti-flood behavior
- Hailo-related behavior
- visual/no-color behaviors
- radio/publication behaviors

---

# Runtime reload behavior

## Rehash
Mediabot supports runtime reload behavior through rehash/admin paths.

The 3.1 cycle improved the runtime rehash path significantly.

### What rehash is good for
Rehash is typically used after changing:
- config file values
- logger/debug settings
- channel/runtime state that can be rebuilt without full restart

### What rehash is not
It is not magic.
Some changes may still require a full restart depending on:
- startup-only initialization
- environment-level dependencies
- connection-level behavior

---

# Nicklist timer behavior

Nicklist handling was significantly improved during the 3.1 cycle.

A timer-based refresh path now exists for channel nicklists.

### Why this matters
If you are observing:
- `nicklist`
- `rnick`
- channel user visibility
- state after join/part/rehash

then the configuration/runtime context around nicklist refresh matters.

### Practical advice
If channel-presence-related behavior looks wrong:
- inspect startup logs
- inspect rehash logs
- confirm nicklist timer setup
- confirm `NAMES` buffering/finalization behavior in logs

---

# URL-title related behavior

URL-title behavior is not controlled only by one flag.

In practice, it depends on a combination of:
- global config/runtime state
- channel settings/chansets
- runtime dependencies such as Chromium
- handler-specific logic

### Important note
If URL titles are important in your deployment:
- confirm Chromium is installed
- confirm the relevant channel settings are enabled
- test real URLs after installation

---

# Hailo-related behavior

If your deployment uses Hailo-related features, configuration and dependency state both matter.

### What to remember
- Hailo may need fallback handling during install
- runtime visibility of the Hailo module still matters
- channel-specific behavior may affect whether Hailo features are visible or active

---

# Recommended configuration review after install

After installation, do not assume the bot is fully ready just because it starts.

Review at least:

- DB settings
- chosen config file path
- network/server behavior
- bot nickname
- debug/logfile settings
- Partyline port
- any feature settings you actually rely on

---

# Practical validation checklist

After editing configuration, verify:

- [ ] the bot still parses (`perl -c mediabot.pl`)
- [ ] the bot starts
- [ ] DB connection still works
- [ ] correct server is chosen
- [ ] expected channels join
- [ ] Partyline works if enabled
- [ ] representative commands still behave correctly
- [ ] rehash works if you expect runtime reload support

---

# Common configuration mistakes

## Wrong config file
The bot is reading a different config file than the one you edited.

### Symptom
You change values but nothing happens.

### Action
Confirm:
- actual config path used at startup
- restart wrapper uses the intended `--conf=...`
- no stale config file is being reused

---

## Confusing config and DB state
You edit the config file, but the relevant behavior is actually DB-driven.

### Symptom
A feature still behaves differently per channel or per user.

### Action
Check whether the feature is really controlled by:
- `mediabot.conf`
- database state
- both

---

## Wrong server after restart/jump
The config file says one thing, but the bot connects elsewhere.

### Action
Check:
- network/server data in DB
- restart/jump overrides
- startup logs showing resolved server choice

---

## Partyline exposed too broadly
The Partyline port is reachable from places it should not be.

### Action
Review:
- bind/exposure assumptions
- firewall rules
- operator access model

---

# Final recommendation

Think of `mediabot.conf` as the bot’s **local runtime anchor**, not as the only source of truth.

For many important behaviors, the bot’s real state is the result of:

- config file
- database
- runtime/admin actions
- current connection state

That is the right mental model to keep while operating Mediabot.

---

# Related pages

- [[Installation]]
- [[Private-and-admin-commands]]
- [[Partyline]]
- [[Troubleshooting]]
- [[Testing]]
