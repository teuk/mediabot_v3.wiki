# Public commands

This page documents the main **public IRC commands** exposed by Mediabot.

These are commands typically used directly in channels.

Depending on the bot configuration, some of them may be:
- fully open to users
- restricted by user level
- dependent on channel settings (`chansets`)
- dependent on optional features or external services

For examples below, the command prefix is shown as:

```text
m
```

Replace it with the actual command prefix configured on your bot if different.

---

## Notes before using commands

- Some commands only make sense if the corresponding feature is enabled for the channel.
- Some commands are public in syntax but still restricted internally by user level.
- Some commands depend on external services (for example TMDB, weather, media metadata, or URL-title helpers).
- Channel behavior may differ depending on configured chansets.

---

# Everyday user commands

## `help`
Show the bot help entry point.

### Example
```text
m help
```

### Typical use
Use this first if you want a quick reminder of what the bot can do.

---

## `version`
Show the bot version.

### Example
```text
m version
```

### Typical use
Useful to confirm whether the bot is running a stable release such as `3.1` or a development line such as `3.2-dev`.

---

## `status`
Show general bot/runtime status.

### Example
```text
m status
```

### Typical use
Useful for checking whether the bot is alive and operational.

---

## `date`
Show date/time information.

### Example
```text
m date
m date Europe/Paris
```

### Typical use
Useful for timezone-aware date/time output.

### Notes
This command is related to the bot’s timezone handling features.

---

## `weather` / `meteo`
Show weather information.

### Examples
```text
m weather Paris
m meteo Paris
```

### Typical use
General weather lookup command.

### Notes
`meteo` is the French-facing alias/family for the same feature.

---

## `seen`
Show when a nick was last seen.

### Example
```text
m seen Te[u]K
```

### Typical use
Classic IRC bot feature for checking recent user presence/activity.

---

## `nicklist`
Show the nicklist known for the channel.

### Example
```text
m nicklist
```

### Typical use
Useful for checking who the bot currently sees in the channel.

### Notes
Nicklist handling was significantly hardened in the 3.1 cycle and is now based on a cleaner `NAMES` rebuild path.

---

## `rnick`
Return a random nick from the channel nicklist.

### Example
```text
m rnick
```

### Typical use
Utility/fun command based on the current nicklist.

---

## `resolve`
Resolve a hostname or IP.

### Example
```text
m resolve teuk.org
```

### Typical use
Useful utility command for quick DNS/network checks.

---

## `colors`
Display IRC color information or color help.

### Example
```text
m colors
```

### Typical use
Useful when formatting or understanding IRC color codes.

---

# Media and content commands

## `yt`
YouTube-related command.

### Example
```text
m yt never gonna give you up
```

### Typical use
Search or resolve YouTube-related content, depending on configuration and implementation.

### Notes
Exact behavior can depend on how the bot is configured and what channel features are enabled.

---

## `tmdb`
Query movie/TV information through TMDB.

### Example
```text
m tmdb Alien
```

### Typical use
Look up media information such as films or TV content.

### Related command
- `tmdblangset` (typically admin/config-oriented, documented elsewhere)

---

## `song`
Show current song information.

### Example
```text
m song
```

### Typical use
Useful on setups where the bot is connected to a radio/media workflow.

---

## `listeners`
Show listener count.

### Example
```text
m listeners
```

### Typical use
Radio-oriented public helper.

---

## `nextsong`
Show next song information if available.

### Example
```text
m nextsong
```

### Typical use
Radio/media workflow helper.

---

## `mp3`
MP3-related helper command.

### Example
```text
m mp3 something
```

### Typical use
Depends on local feature configuration and workflow.

### Notes
This command should be documented in more detail if your deployment actively uses the MP3/radio side of the project.

---

# Fun and conversational commands

## `q`
Quote or random quote command.

### Example
```text
m q
```

### Typical use
Returns a quote or uses the bot’s quote-related logic.

### Notes
This is a special command worth documenting more precisely on bots where it is heavily used.

---

## `tellme`
Conversational/helper-style command.

### Example
```text
m tellme something
```

### Typical use
Depends on local bot behavior and implementation.

---

## `leet`
Translate text into leetspeak.

### Example
```text
m leet mediabot
```

### Typical use
Fun transformation command.

---

## `yomomma`
Return a Yo Momma joke.

### Example
```text
m yomomma
```

### Typical use
Fun/randomized command.

---

## `f`
Short public command.

### Example
```text
m f
```

### Notes
This is a custom/bespoke command and should be documented according to the exact behavior used on your deployment.

---

## `spike`
Special custom command.

### Example
```text
m spike
```

### Notes
This is a project-specific command and should be described according to the exact local behavior implemented in the bot.

---

# Identity and profile commands

## `birthday`
Birthday-related command.

### Example
```text
m birthday Te[u]K
```

### Typical use
Show birthday-related information for a user.

---

## `birthdate`
Birthdate-related command.

### Example
```text
m birthdate Te[u]K 1970-01-01
```

### Typical use
Set or query a stored birth date, depending on implementation and access checks.

---

## `whereis`
Show where a user is or location-related information if configured.

### Example
```text
m whereis Te[u]K
```

### Typical use
Location/profile-related helper command.

---

# Hailo-related public commands

## `hailo_status`
Show Hailo status.

### Example
```text
m hailo_status
```

### Typical use
Check the current status of the Hailo-related feature set.

---

## `hailo_chatter`
Inspect or control Hailo chatter behavior.

### Example
```text
m hailo_chatter
```

### Notes
Exact syntax and privilege behavior depend on your deployment and implementation choices.

---

# Public commands with admin/operator impact

The commands below are public in channel syntax, but should be treated as **admin/operator commands**.

They are not ordinary user commands.

## `debug`
Show or change debug level.

### Example
```text
m debug
m debug 4
```

### Notes
Should be documented with clear privilege requirements.

---

## `rehash`
Reload configuration and runtime state.

### Example
```text
m rehash
```

### Notes
Important runtime command. This was hardened significantly in the 3.1 cycle.

---

## `die`
Terminate the bot.

### Example
```text
m die brb
```

### Warning
This is a sensitive command and should be restricted to trusted users only.

---

## `nick`
Change the bot nickname.

### Example
```text
m nick mediabotv3
```

---

## `join`
Make the bot join a channel.

### Example
```text
m join #testchan
```

---

## `part`
Make the bot part a channel.

### Example
```text
m part #testchan
```

---

## `op`
Give operator status.

### Example
```text
m op
m op nick
```

---

## `deop`
Remove operator status.

### Example
```text
m deop nick
```

---

## `voice`
Give voice.

### Example
```text
m voice nick
```

---

## `devoice`
Remove voice.

### Example
```text
m devoice nick
```

---

## `invite`
Invite someone to a channel.

### Example
```text
m invite nick #channel
```

---

## `kick`
Kick a user from the channel.

### Example
```text
m kick nick reason
```

### Warning
This is a moderation/admin command and should be treated accordingly.

---

# Related pages

For private/admin-only commands and management flows, see:

- [[Private-and-admin-commands]]

For the TCP admin interface, see:

- [[Partyline]]

For installation and runtime dependencies, see:

- [[Installation]]
- [[Configuration]]
- [[Troubleshooting]]
