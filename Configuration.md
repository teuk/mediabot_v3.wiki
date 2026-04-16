# Configuration

This page documents the main configuration model used by Mediabot.

It focuses on the parts that matter most in real operation:
- where the configuration lives
- how the bot reads it
- what the critical settings are
- how configuration interacts with database state
- what runtime/admin implications some settings have

This page is not meant to be a blind dump of every possible key.
The goal is to explain the **operational logic** of the configuration.

---

## Configuration file location

The main configuration file is:

```text
mediabot.conf
```

Its exact path depends on how you installed the bot.

During `./configure`, you are asked where the config file should be written.
The bot then uses that path as its main runtime configuration source.

### Typical examples
- `/home/mediabot/mediabot_v3/mediabot.conf`
- a custom path chosen during installation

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
- some behavior flags
- partyline port
- bot identity defaults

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

Typical DB-related configuration includes:
- database host
- database name
- database user
- database password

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

The bot also has identity-related configuration such as:
- bot nickname
- username / IRC identity defaults
- sometimes mode or connection-related defaults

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

Typical things controlled here:
- logfile path
- debug level
- possibly live/progress logging behavior

### Typical debug levels
You should document the levels actually used in your deployment, but in practice a higher level means:
- more diagnostic detail
- more visibility into auth/runtime/URL-title/nicklist flows

### Operational advice
- low debug level for normal production use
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
