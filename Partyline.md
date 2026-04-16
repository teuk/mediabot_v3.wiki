# Partyline

This page documents the **Partyline** feature of Mediabot.

The Partyline is a separate TCP admin interface that lets you interact with the bot **without going through IRC commands directly**.

It is intended for administrative and operational use.

---

## What is the Partyline?

The Partyline is a small TCP control interface exposed by the bot.

It allows an authenticated user to:
- inspect bot/channel state
- send messages through the bot
- join or part channels
- change the bot nick
- send raw IRC commands
- reload runtime state
- restart or terminate the bot

This is especially useful when:
- IRC-side administration is inconvenient
- you want a direct control path
- you want to operate the bot without relying on public/private IRC command flows

---

## Important distinction

The Partyline is **not IRC**.

It has:
- its own TCP port
- its own login step
- its own command syntax
- its own permission model

Commands are prefixed with a dot, for example:

```text
.help
.stat
.rehash
.restart
.die brb
```

Before using these commands, you must authenticate.

---

## Configuration

The Partyline port is controlled by the bot configuration.

In practice, the bot expects a configured Partyline port and starts a small TCP listener on that port.

You should verify the configured value in your `mediabot.conf`.

Typical operational advice:
- bind it only where you trust access
- protect the host with firewall rules
- do not expose it broadly if unnecessary

---

## How to connect

You can connect with a plain TCP client such as:

```bash
nc 127.0.0.1 23456
```

or:

```bash
telnet 127.0.0.1 23456
```

Replace the host and port with your actual Partyline endpoint.

If the service is reachable, you should get a prompt or a welcome message asking you to authenticate.

---

## Authentication

Before using Partyline commands, you must log in with a bot user account.

### Syntax
```text
login <user> <password>
```

### Example
```text
login teuk mysecretpassword
```

If authentication succeeds, the session becomes active and you can use dot-prefixed commands.

If authentication fails, the session stays unauthenticated and only the login command is accepted.

---

## Command overview

Current Partyline commands:

- `.help`
- `.stat`
- `.say #chan <msg>`
- `.who #chan`
- `.join #chan [key]`
- `.part #chan`
- `.nick <newnick>`
- `.raw <IRC command>`
- `.rehash`
- `.restart`
- `.die [msg]`
- `.quit`

---

## Permissions

The Partyline follows the bot’s user/level model.

### Typical access model
- **Authenticated user**: basic Partyline use
- **Master / Owner**: operational commands such as `.rehash`
- **Owner only**: dangerous runtime commands such as `.raw`, `.restart`, `.die`

Exact access depends on the bot’s internal level model and command implementation.

### Important
Do not assume all authenticated users should have operational control.

The Partyline is an admin surface.

---

## Command reference

## `.help`
Show the list of available Partyline commands.

### Example
```text
.help
```

### Typical use
Use this first after login to confirm the available command set.

---

## `.stat`
Show a status overview.

Typical output may include:
- managed channels
- owner/chanset visibility
- nicklist-derived counts
- joined/not-joined view

### Example
```text
.stat
```

### Notes
This is an operational overview command, not a full debugging dump.

---

## `.say #chan <msg>`
Make the bot send a normal message to a channel.

### Example
```text
.say #testchan hello from partyline
```

### Use case
Useful for quick admin-side interaction without using IRC directly.

---

## `.who #chan`
Show the nicklist currently known for a channel.

### Example
```text
.who #testchan
```

### Notes
This relies on the bot’s current channel nicklist state.

---

## `.join #chan [key]`
Ask the bot to join a channel.

### Examples
```text
.join #testchan
.join #privatechan mysecretkey
```

### Notes
This is an operational/admin command.
Use it carefully if your bot’s managed channels are meant to stay aligned with database state.

---

## `.part #chan`
Ask the bot to part a channel.

### Example
```text
.part #testchan
```

### Notes
This is an operational/admin command.
It should be treated as a runtime override.

---

## `.nick <newnick>`
Change the bot nickname.

### Example
```text
.nick mediabotv3
```

### Notes
Useful for emergency nick recovery or manual identity adjustment.

---

## `.raw <IRC command>`
Send a raw IRC command through the bot.

### Example
```text
.raw MODE #testchan +m
```

### Permissions
This should be considered **Owner-only**.

### Warning
This is a powerful and potentially dangerous command.
Use it only if you understand the exact IRC line being sent.

---

## `.rehash`
Reload configuration and runtime state.

### Example
```text
.rehash
```

### Permissions
Expected to require **Master or Owner** level.

### Notes
This is one of the most useful Partyline admin commands because it lets you refresh runtime state without depending on IRC-side command flows.

---

## `.restart`
Restart the bot.

### Example
```text
.restart
```

### Permissions
Expected to require **Owner** level.

### Important note
In the current implementation, Partyline restart comes back through the bot’s restart wrapper and returns in **daemon mode**.

That means:
- if you launched the bot in foreground
- and restart it from Partyline
- it may come back as a daemonized process

This is not necessarily wrong, but it should be understood by operators.

---

## `.die [msg]`
Terminate the bot, optionally with a quit message.

### Examples
```text
.die
.die brb
```

### Permissions
Expected to require **Owner** level.

### Notes
This is the hard stop/terminate path.
Unlike `.quit`, it affects the bot itself.

---

## `.quit`
Close only the current Partyline session.

### Example
```text
.quit
```

### Important
`.quit` does **not** stop the bot.

It only disconnects your Partyline client session.

This is the main difference between:
- `.quit` → leave Partyline only
- `.die` → stop the bot
- `.restart` → restart the bot

---

## Recommended operational usage

A safe mental model is:

- use `.help` and `.stat` for inspection
- use `.say`, `.who`, `.join`, `.part`, `.nick` for routine operation
- use `.rehash` for controlled reloads
- reserve `.raw`, `.restart`, and `.die` for trusted high-level admin use only

---

## Security recommendations

Because the Partyline is a direct admin surface, you should:

- bind it as narrowly as possible
- firewall it tightly
- avoid exposing it broadly to the internet
- use strong bot account passwords
- keep Owner-level access restricted
- audit who can use restart/die/raw paths

If you do expose it remotely, do so deliberately and not by accident.

---

## Troubleshooting

## I can connect, but every command says to authenticate
You are not logged in yet.

Use:

```text
login <user> <password>
```

---

## `.help` works, but `.rehash` / `.restart` / `.die` are denied
Your authenticated bot user level is not high enough for those commands.

Use an account with the required privileges.

---

## `.restart` works, but the bot comes back as a daemon
This is expected with the current restart behavior.

Document it for operators and account for it in your workflow.

---

## `.die [msg]` stops the bot but not the way I expected
Remember:
- `.quit` closes only the Partyline session
- `.die` terminates the bot itself
- `.restart` restarts the bot

Use the right command for the right intent.

---

## Related pages

- [[Private-and-admin-commands]]
- [[Configuration]]
- [[Troubleshooting]]
- [[Release-and-upgrade-notes]]
