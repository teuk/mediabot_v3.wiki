# Private and admin commands

This page documents commands that are not plain public commands.

They may require bot login, hostmask recognition, channel operator rights, channel admin rights, Admin, Master, Owner, or an instance-specific rollout policy.

Never paste passwords in a public channel.

---

## Authentication basics

```irc
/msg bot register <owner> <password>
/msg bot login <user> <password>
/msg bot logout
/msg bot pass <oldpass> <newpass>
```

Useful public checks:

```irc
!whoami
!auth
!access
```

---

## Operator commands

These generally require operator-level access on the channel.

| Command | Syntax | What it does |
| --- | --- | --- |
| `act` | `act #channel <text>` | Send an IRC action to a channel through the bot. |
| `ban` | `ban #channel <mask|nick> [duration]` | Ban a mask or nick on a channel. |
| `bans` | `bans #channel` | List known bans for a channel. |
| `deop` | `deop #channel [nick]` | Remove operator status on a channel. |
| `devoice` | `devoice #channel [nick]` | Remove voice status on a channel. |
| `invite` | `invite #channel <nick>` | Invite a nick to a channel. |
| `kb` | `kb #channel <nick> [reason]` | Alias for kickban. |
| `kick` | `kick #channel <nick> [reason]` | Kick a user from a channel. |
| `kickban` | `kickban #channel <nick> [reason]` | Kick and ban a user from a channel. |
| `op` | `op #channel [nick]` | Give operator status on a channel. |
| `unban` | `unban #channel <mask|id>` | Remove a ban from a channel. |
| `voice` | `voice #channel [nick]` | Give voice on a channel. |

---

## Channel admin commands

These affect channel settings, channel access, badwords or channel-specific configuration.

| Command | Syntax | What it does |
| --- | --- | --- |
| `add` | `add #channel <nick> <level>` | Add or update a user access level on a channel. |
| `addbadword` | `addbadword #channel <word>` | Add a badword filter entry for a channel. |
| `antifloodset` | `antifloodset #channel <key> <value>` | Adjust anti-flood settings for a channel. |
| `chanset` | `chanset #channel <setting> <value>` | Change a channel setting. |
| `del` | `del #channel <nick>` | Remove a user from channel access. |
| `rembadword` | `rembadword #channel <word>` | Remove a badword filter entry. |
| `tmdblangset` | `tmdblangset #channel <lang>` | Set TMDB language for a channel. |

---

## Dynamic command maintenance

These manage database-backed `PUBLIC_COMMANDS` entries.

| Command | Syntax | What it does |
| --- | --- | --- |
| `addcatcmd` | `addcatcmd <category>` | Create a PUBLIC_COMMANDS category. |
| `addcmd` | `addcmd <category> <command> <action>` | Create a dynamic command stored in PUBLIC_COMMANDS. |
| `chcatcmd` | `chcatcmd <command> <category>` | Move a dynamic command to another category. |
| `chowncmd` | `chowncmd <command> <nick>` | Change the owner of a dynamic PUBLIC_COMMANDS command. |
| `countcmd` | `countcmd` | Count dynamic PUBLIC_COMMANDS entries. |
| `holdcmd` | `holdcmd <command> [on|off]` | Put a dynamic command on hold or restore it. |
| `lastcmd` | `lastcmd [limit]` | Show recently used dynamic commands. |
| `modcmd` | `modcmd <command> <new action>` | Modify a dynamic PUBLIC_COMMANDS command. |
| `mvcmd` | `mvcmd <old> <new>` | Rename a dynamic PUBLIC_COMMANDS command. |
| `owncmd` | `owncmd [nick]` | List dynamic commands owned by a user. |
| `popcmd` | `popcmd` | Show popular dynamic commands. |
| `remcmd` | `remcmd <command>` | Remove a dynamic PUBLIC_COMMANDS command. |
| `topcmd` | `topcmd` | Show most used dynamic commands. |

---

## Admin commands

These affect bot users, runtime state, channels, timers or maintenance behavior.

| Command | Syntax | What it does |
| --- | --- | --- |
| `addchan` | `addchan #channel` | Add a channel to the bot configuration. |
| `addhost` | `addhost <nick> <hostmask>` | Add a hostmask to a known user. |
| `addresponder` | `addresponder <trigger> <response>` | Add an automatic responder. |
| `addtimer` | `addtimer <name> <seconds> <command>` | Add a bot timer. |
| `adduser` | `adduser <handle> [-n] <hostmask> [level]` | Create a bot user. |
| `checkhost` | `checkhost <hostmask>` | Search users matching a hostmask. |
| `checkhostchan` | `checkhostchan #channel <hostmask>` | Search channel users matching a hostmask. |
| `checknick` | `checknick <nick>` | Search known hostmasks for a nick. |
| `delresponder` | `delresponder <trigger>` | Remove an automatic responder. |
| `deluser` | `deluser <nick>` | Delete a bot user. |
| `echo` | `echo <text>` | Echo text for debugging. |
| `hailo_chatter` | `hailo_chatter [on|off]` | Control Hailo chatter behavior. |
| `hailo_ignore` | `hailo_ignore <nick>` | Ignore a nick for Hailo learning or replies. |
| `hailo_status` | `hailo_status` | Show Hailo status. |
| `hailo_unignore` | `hailo_unignore <nick>` | Remove a nick from the Hailo ignore list. |
| `ignore` | `ignore <nick|mask>` | Add an ignore entry. |
| `ignores` | `ignores` | List ignore entries. |
| `join` | `join #channel` | Make the bot join a channel. |
| `modinfo` | `modinfo <nick>` | Show moderation information about a user. |
| `moduser` | `moduser <nick> <field> <value>` | Modify a bot user. |
| `msg` | `msg <nick|#channel> <text>` | Send a message through the bot. |
| `nick` | `nick <newnick>` | Change the bot nickname. |
| `part` | `part #channel [reason]` | Make the bot leave a channel. |
| `purge` | `purge #channel` | Purge or reset channel runtime information. |
| `qlog` | `qlog #channel <query>` | Search channel logs. |
| `remtimer` | `remtimer <name>` | Remove a bot timer. |
| `say` | `say #channel <text>` | Send a channel message through the bot. |
| `status` | `status` | Show bot runtime status. |
| `timers` | `timers` | List bot timers. |
| `unignore` | `unignore <nick|mask>` | Remove an ignore entry. |
| `useradd` | `useradd <handle> [-n] <hostmask> [level]` | Legacy alias for adduser. |
| `userinfo` | `userinfo <nick>` | Show information about a user. |
| `users` | `users` | List or count known users. |

---

## Master commands

These are powerful. Use them carefully.

| Command | Syntax | What it does |
| --- | --- | --- |
| `debug` | `debug <level>` | Change or display debug verbosity. |
| `die` | `die [reason]` | Ask the bot to quit. |
| `dump` | `dump` | Dump internal debug information. |
| `exec` | `exec <command>` | Execute a shell command. Dangerous and admin-only. |
| `karmareset` | `karmareset <nick>` | Reset a nick's karma to 0 on this channel. |
| `pollstop` | `pollstop` | Close the active poll. |
| `pollvoters` | `pollvoters` | Show who voted for what in the current poll. |
| `rehash` | `rehash` | Reload bot configuration. |
| `triviareset` | `triviareset <nick>` | Reset a nick's trivia score in DB. |
| `triviastop` | `triviastop` | Stop the active trivia game on this channel. |
| `update` | `update` | Disabled IRC update command. Use the deploy script manually. |

---

## Owner commands

| Command | Syntax | What it does |
| --- | --- | --- |
| `alias` | `alias <alias> <command>` | Create or manage IRC command aliases (alias list, alias del <alias>). |
| `openai` | `openai help` | Show and change safe OpenAI/tellme runtime settings. |

---

## Private commands

Use in private with the bot.

| Command | Syntax | What it does |
| --- | --- | --- |
| `ident` | `ident <login> <password>` | Legacy/private authentication helper. |
| `login` | `login <user> <password>` | Authenticate with the bot. |
| `logout` | `logout` | Logout from the bot. |
| `pass` | `pass <newpass>|pass <oldpass> <newpass>` | Set first password, or change existing password with old password verification. |
| `register` | `register <owner> <password>` | Register the first owner account. |
| `topic` | `topic #channel <topic>` | Change the topic of a channel. |

---

## Radio note

Several radio commands are listed as public in metadata but can be Master-only during rollout because they can affect queues, local cache or download/import behavior.

See [Radio integration](Radio) for the operational details.
