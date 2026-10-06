# Partyline

For the complete current dot-command syntax, bounds and permissions, use the [Partyline command reference](Commands-partyline). Connection/setup sections below remain available.

This page documents the **Mediabot v3 Partyline**.

The Partyline is a separate TCP control interface used to administer and inspect a running bot without sending public IRC commands.

It is intended for trusted operators only.

---

## What is the Partyline?

The Partyline is a small TCP interface started by Mediabot.

It lets an authenticated user:

- inspect bot status;
- watch runtime console logs;
- inspect channels and users;
- send messages through the bot;
- join or part channels;
- operate antiflood and cooldown tools;
- inspect netsplit state;
- restart or stop the bot;
- use DCC CHAT access when available.

Partyline commands are not IRC commands. They use their own dot-prefixed syntax:

```text
.help
.status
.stat
.console 3
.floodstatus
.netsplit
.restart
```

---

## Security model

The Partyline is powerful.

Treat it like an admin interface:

- keep it bound to trusted network paths;
- protect it with firewall rules;
- do not expose it publicly unless you fully understand the risk;
- keep `PARTYLINE_EVAL_ENABLED=0` unless you explicitly need and trust eval access;
- use unique Partyline ports and status files when running multiple bot instances.

The Partyline uses Mediabot user authentication and privilege levels. Some commands are available only to high-privilege users.

---

## Configuration

The main Partyline settings live in `[main]`:

```ini
[main]
PARTYLINE_PORT=23456
PARTYLINE_EVAL_ENABLED=0
PARTYLINE_EVAL_TIMEOUT_SECONDS=5
PARTYLINE_STATUS_JSON=/home/mediabot/mediabot_v3/run/partyline_sessions.json
```

### `PARTYLINE_PORT`

TCP port used by the Partyline listener.

If multiple bots run on the same host, every instance needs a different port.

Example:

```ini
PARTYLINE_PORT=23456
```

### `PARTYLINE_EVAL_ENABLED`

Controls the dangerous eval command.

Recommended default:

```ini
PARTYLINE_EVAL_ENABLED=0
```

Do not enable this on an untrusted instance.

### `PARTYLINE_EVAL_TIMEOUT_SECONDS`

Maximum eval runtime when eval is enabled.

Example:

```ini
PARTYLINE_EVAL_TIMEOUT_SECONDS=5
```

### `PARTYLINE_STATUS_JSON`

Path where Partyline session/status information can be written.

This must be unique per running bot instance.

Example:

```ini
PARTYLINE_STATUS_JSON=/home/mediabot/mediabot_v3/run/partyline_sessions.json
```

---

## Connecting

There are three supported ways to reach the Partyline:

1. local TCP connection with `telnet`;
2. IRC DCC CHAT;
3. IRC CTCP CHAT request to the bot.

### Local TCP connection

From the same host:

```bash
telnet localhost 23456
```

Replace the port with the value of `PARTYLINE_PORT`.

A typical local connection looks like this:

```text
Trying ::1...
Connection failed: Connection refused
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.

Mediabot Partyline

Please enter your nickname.
```

The IPv6 refusal is not necessarily a problem. If the second attempt connects to `127.0.0.1`, the Partyline is reachable on IPv4.

### DCC CHAT

From IRC, request a DCC CHAT session with the bot using your IRC client.

The exact command depends on the IRC client, but it is usually available as DCC CHAT to the bot nick.

### CTCP CHAT

You can also request a CTCP CHAT to the bot, for example:

```text
/ctcp <botnick> CHAT
```

or, depending on the IRC client:

```text
/ctcp <botnick> DCC CHAT
```

Replace `<botnick>` with the actual bot nick.

---

## Authentication

The Partyline does **not** use a `.login user password` command after connecting.

On a local TCP Partyline connection, the server prompts interactively:

```text
Mediabot Partyline

Please enter your nickname.
teuk

Enter your password.

Connected to Mediabot Partyline.

Hey teuk! Welcome to the Mediabot partyline.
Local time is now 07:43.
You are authenticated as Owner.

Commands start with '.' (like '.quit' or '.help').
Everything else goes out to the partyline.
```

After authentication, commands start with a dot:

```text
.help
.status
.stat
.console 3
.floodstatus
.netsplit
.quit
```

If authentication fails, check:

- the user exists in the database;
- the nickname typed at the Partyline prompt matches the expected Mediabot user;
- the password is set;
- the user level is high enough;
- the bot is connected to the expected database;
- the host is running the expected bot instance;
- the Partyline port belongs to the expected bot instance.

---

## Console output

The Partyline can subscribe to bot logs.

Example:

```text
.console 3
```

Higher levels are more verbose.

Typical levels:

```text
.console 0
.console 1
.console 2
.console 3
.console 4
```

Disable or reduce console output when it becomes too noisy.

### UTF-8 safety

Partyline console output is encoded to UTF-8 before socket writes.

This avoids crashes such as:

```text
Wide character in syswrite
```

This matters when IRC output contains Unicode characters, for example heatmap bars, emojis, titles, or non-ASCII nick/channel text.

---

## Common commands

### Help

```text
.help
```

Shows available Partyline commands.

### Runtime health status

```text
.status
```

Shows process and infrastructure status. This is distinct from `.stat`, which
lists the IRC channels known to the bot.

Current builds use the same process-start timestamp as IRC `uptime` and
`status`. A reconnect does not reset the reported process age.

Development 3.6dev includes in-memory health lines such as:

```text
DB:       up
Loop:     no stall detected
GlobalAF: ok (0 msgs in window)
FloodQ:   empty
AchvQ:    empty
Archive:  enabled, no run yet
```

Possible archive states are:

```text
Archive:  disabled
Archive:  enabled, no run yet
Archive:  worker running (pid 4242)
Archive:  last run Sat Jul 26 04:12:03 2026 exit=0 in 41.27s
```

- `FloodQ` reports deferred outgoing messages by channel. `UNARMED` means a
  non-empty queue has no drain timer armed and needs investigation.
- `AchvQ` reports achievement checks waiting for their asynchronous worker.
- `Archive` reports the current archive worker before any older completed
  result. A non-zero exit or signal indicates a failed pass.
- The status command reads maintained in-memory state. It does not run a
  synchronous database health query or archive query.

Other runtime information includes uptime, connected sessions and active
Partyline identities.

### Channel table

```text
.stat
```

Lists known channels, connection state, nick counts, channel owner and enabled
chansets. This command may use its short-lived channel metadata cache and is not
the archive worker status command.

### Who am I?

```text
.whom
```

Use the row matching your login in `.whom` to confirm your authenticated session. There is no Partyline `.whoami` command in this snapshot.

### Connected Partyline users

```text
.whom
```

Shows connected Partyline users/sessions.

For IRC channel user inspection, use `.who #channel`. Recent versions may include IRC flags or richer status information when the runtime object exposes it.

---

### Seen, nick information and channel user listing

```text
.seen <nick|pattern>
.nickinfo <nick>
.who #channel
```

Recent Partyline builds align these commands with the current database schema:

- `.seen Te[u]K` normalizes the exact-match lookup;
- `.seen teu*` supports `*` and `?` wildcards;
- `.nickinfo <nick>` reads `USER.nickname`, `USER_LEVEL`, `USER_HOSTMASK` and related real tables;
- `.who #channel` lists known users for the channel using `USER_LEVEL`.

These commands are useful after autologin, hostmask or user-level changes.

### Claude / AI

```text
.ai <prompt>
.ai quota
.ai stats
.ai models
.ai history
.ai reset
.ai forget
.ai pin
.ai pin clear
.ai summary [n]
```

`.ai <prompt>` sends a normal prompt to Claude.

Known `.ai` subcommands are handled by Partyline as commands and must not be sent to Claude as plain prompts.

Examples:

```text
.ai quota
.ai stats
.ai models
.ai summary 10
```

Behavior:

- `.ai quota` shows your own Claude rate limit;
- `.ai stats` shows Claude usage/session counters;
- `.ai models` shows the configured/current Claude model information;
- `.ai history` shows recent conversation context;
- `.ai reset` clears conversation history for the current Partyline AI scope;
- `.ai forget` clears history/persona/pinned context for the current Partyline AI scope;
- `.ai pin` lists active pins;
- `.ai pin clear` clears pinned context;
- `.ai pin <text>` sets pinned context;
- `.ai summary [n]` summarizes recent channel log entries.

`.ai summary` reads recent `CHANNEL_LOG` rows and may contain Unicode text from IRC logs. The Claude prompt cache hashes UTF-8 bytes explicitly so accented text, emojis, and block characters do not trigger `Wide character in subroutine entry`.

---

### Top speakers

```text
.top
.top #channel [n]
.top all [n]
```

`.top` without arguments is intentionally safe: it prints usage instead of scanning every channel. Use `.top #channel [n]` for a scoped query, or `.top all [n]` only when a global query is deliberate.

### Partyline reminders

```text
.remind <nick> <message>
```

Partyline reminders validate the target nick before creating the reminder, matching the IRC-side `!remind` behavior. The validation checks live nicklists, `USER_SEEN`, and registered `USER` rows to avoid orphan reminders for typoed nicks.

### Karma

```text
.karma <nick>
.karma <nick> #channel
```

Without a channel, `.karma <nick>` shows non-zero karma across all channels.

Example:

```text
.karma Te[u]K
```

Typical output:

```text
Karma for Te[u]K:
  #radiocapsule             +14
  #phat                     +7
  #quebec                   -2
```

With an explicit channel, the command shows that channel even when the score is zero:

```text
.karma ExampleNick #example
```

Example:

```text
ExampleNick on #example: karma 0
```

This avoids the older misleading behavior where Partyline selected the first joined channel alphabetically and displayed a useless zero score.

---

## IRC operation commands

### Say

```text
.say #channel message
```

Sends a message through the bot.

Use carefully. The bot will speak as itself.

### Join

```text
.join #channel
.join #channel key
```

Makes the bot join a channel.

If a channel key is provided, the real key is used for the IRC JOIN, but logs and Partyline output redact it.

Expected output should never reveal the raw key:

```text
Joining #channel with key [redacted]...
```

### Part

```text
.part #channel
```

Makes the bot leave a channel.

### Raw

```text
.raw COMMAND args...
```

Sends a raw IRC command.

This should be restricted to trusted operators. It can easily break runtime state or trigger network-side abuse limits.

### Nick

```text
.nick newnick
```

Changes the bot nickname when supported.

---

## Runtime control

### Rehash / reload

```text
.rehash
```

Reloads supported runtime state.

Exact behavior depends on the current implementation.

### Restart

```text
.restart
.restart reason
```

Restarts the bot or reconnects the runtime depending on the current implementation.

Recent live tests check that `.restart` keeps Partyline usable and that the bot returns to IRC operation.

### Die / stop

```text
.die
.die reason
```

Stops the bot.

Use with care on production instances.

---

## Antiflood diagnostics

Mediabot has several antiflood layers:

- AF1: output antiflood based on existing `CHANNEL_FLOOD` settings, with memory cache;
- AF2/AF3: per-nick input flood guard with sliding window and notice cooldown;
- AF4: per-channel input flood guard for multi-user bursts.

Partyline provides visibility into those states.

### Flood status

```text
.floodstatus
```

Shows antiflood state, typically including:

- channel output guard state;
- channel input guard state;
- per-nick flood state;
- active silences;
- remaining durations where available.

Useful during attacks or high activity on channels such as large public channels.

### Flood settings

```text
.floodset #channel window max silence
.floodset #channel window max silence warn-only
```

Adjusts runtime flood behavior when supported.

Example:

```text
.floodset #quebec 10 5 45
```

Warn-only mode lets the bot warn without fully silencing command handling:

```text
.floodset #quebec 10 5 45 warn-only
```

This is useful when tuning thresholds before enforcing them.

### Command cooldown

```text
.cmdcooldown #channel command seconds
```

Sets a channel-specific runtime command cooldown; seconds are 0–3600. Bare no-argument listing is not dispatched in this snapshot.

### Flush cooldown

```text
.flushcooldown
.flushcooldown #channel
```

Clears runtime karma cooldown state globally or for the named channel.

Use when a cooldown is stuck or when testing command behavior.

---

## Netsplit diagnostics

Mediabot includes netsplit/rejoin hardening.

Relevant concepts:

- delayed JOIN throttling to avoid JOIN bursts;
- WHO refresh after JOIN;
- netsplit counters/metrics;
- Partyline diagnostic command.

### Netsplit status

```text
.netsplit
```

Shows current netsplit/reconnect-related runtime state when available.

Use after reconnects, mass quits, or channel desync suspicion.

---

## Key/value runtime store

Some versions include an in-memory Partyline key/value helper.

### Set a key

```text
.kv set name value
```

Example:

```text
.kv set server_ip 192.0.2.10
```

### Get a key

```text
.kv get name
```

### Delete a key

```text
.kv del name
```

### List keys

```text
.kv list
```

This store is memory-backed. It is useful for temporary operator notes, not durable configuration.

---

## DCC CHAT

Mediabot supports DCC CHAT handling through its Partyline integration.

There are two broad paths:

- active DCC CHAT;
- passive DCC CHAT with token.

Passive DCC tokens are needed for the protocol but must not be logged in clear.

Current builds redact DCC passive tokens and private authentication payloads in normal/debug logs while still using the real values for the protocol handshake. Outbound CR, LF and NUL are normalised before logs, history and wire output.

Expected logging behavior:

```text
token=ab...yz
```

or another redacted hint, never the full token.

---

## Secret redaction

The Partyline and related helpers should not expose runtime secrets in logs or operator output.

Redacted values include:

- passive DCC CHAT tokens;
- IRC channel JOIN keys.

Important distinction:

- the real value is still used internally where required by the protocol;
- only logs and human-readable output are redacted.

This prevents sensitive values from ending up permanently in old logs.

---

## Multiple bot instances

When running multiple Mediabot instances on the same host, make these values unique per instance:

```ini
PARTYLINE_PORT=
PARTYLINE_STATUS_JSON=
METRICS_PORT=
MAIN_PID_FILE=
MAIN_LOG_FILE=
```

Example:

```ini
# instance 1
PARTYLINE_PORT=23456
PARTYLINE_STATUS_JSON=/home/mediabot/mediabot_v3/run/partyline_sessions.json
METRICS_PORT=9108

# instance 2
PARTYLINE_PORT=23457
PARTYLINE_STATUS_JSON=/home/mediabot/run/partyline_undernet_sessions.json
METRICS_PORT=9109
```

Do not run two bot instances with the same Partyline port.

---

## Troubleshooting

### Cannot connect

Check:

```bash
ss -ltnp | grep 23456
```

Then verify:

- the bot is running;
- `PARTYLINE_PORT` is correct;
- firewall rules allow the connection path;
- the listener did not fail during startup.

### Login fails

Check:

- database connection;
- user exists;
- password is set;
- user auth state;
- expected database/schema;
- current bot instance config.

### Commands are denied

Check your global user level and command requirements.

Some commands require Administrator, Master, or Owner.

Some DCC/Partyline paths are intentionally stricter than normal admin commands.

### Console output is noisy

Reduce the console level:

```text
.console 1
```

or disable/reconnect the Partyline session.

### Wide character in syswrite

This should be fixed for Partyline console output.

If it happens again, look for direct socket writes that send Perl character strings instead of encoded bytes.

### Antiflood silence is active

Use:

```text
.floodstatus
```

Then adjust with:

```text
.floodset #channel 10 8 30
```

if appropriate.

### Bot does not rejoin cleanly after reconnect

Use:

```text
.netsplit
.status
.stat
.console 3
```

Then inspect logs for JOIN throttling and WHO refresh messages.

---

## Operational checklist

After starting the bot:

```text
.status
.stat
.console 3
.floodstatus
.netsplit
```

After changing antiflood settings:

```text
.floodstatus
```

After reconnect/netsplit:

```text
.netsplit
.who #channel
```

Before leaving a production Partyline session open:

```text
.console 0
```

---

## See also

- [Configuration](Configuration)
- [Testing](Testing)
- [Troubleshooting](Troubleshooting)
- [Private and admin commands](Private-and-admin-commands)
- [Release and upgrade notes](Release-and-upgrade-notes)

<!-- MB298-PLUGIN-DOCS-START -->
## Plugin and external-script diagnostics

Read-only Partyline commands:

```text
.plugins
.plugins loaded
.plugins config
.scriptdryrun
.scriptdryrun status
.scriptdryrun last
.scriptdryrun config
```

Recommended sequence:

```text
.plugins config
.plugins loaded
.scriptdryrun config
.scriptdryrun status
```

After testing a routed command:

```text
.scriptdryrun last
```

Interpretation:

- `.plugins config` shows the autoload and plugin-list keys understood by the runtime;
- `.plugins loaded` shows the modules currently registered with PluginManager;
- `.scriptdryrun config` shows routes, fallback, action mode, IRC gate and scope guard;
- `.scriptdryrun status` shows counters and current bridge state;
- `.scriptdryrun last` shows the latest script result, elapsed time, plan and apply errors.

A plugin can be loaded but disabled.

Disabling a plugin changes PluginManager state; it does not remove EventBus listeners automatically. A correctly written plugin checks its enabled state before side effects and implements `unregister()` for listener cleanup.

These commands do not load modules, execute scripts, apply actions, send IRC messages or modify the database.

See:

- [Developing plugins](Developing-plugins)
- [Plugin and script bridge](Plugin-and-script-bridge)
<!-- MB298-PLUGIN-DOCS-END -->
