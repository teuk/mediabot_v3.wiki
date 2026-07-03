# Private and admin commands

Generated from the current Mediabot source tree.

- Documentation target: current `3.2dev-*` development tree
- Source: `Mediabot/Mediabot.pm` internal help table

These commands are not plain public commands. They may require authentication, channel privileges, Administrator, Master, or Owner level.


## Radio integration note

The radio integration added or updated several commands after the original command documentation generation date.

Important radio-related commands include:

```text
listeners
song
radiostatus
radiomounts
radiocheck
radiocache
radiocacheprune
radiodlstatus
radiodlcancel
radioimport
radioimportdir
radioqueue
radiopush
radioskip
radioflush
play
```

Most radio administration commands are Master-only during rollout. `m play` is also kept Master-only for now, even if it appears in user-facing help, because it can start download/cache operations when enabled.

See:

- [Radio integration](Radio)

## Recent admin command notes — 2026-06

Trivia administration can now be reached through both the legacy command and the `trivia` subcommand:

```text
triviareset <nick>
trivia reset <nick>     # Master+
trivia reset            # Owner only, resets all scores on the current channel
```

Karma persistence now depends on `KARMA_LOG` for historical vote records. `karmareset` still resets the current score in `KARMA`; it does not delete historical `KARMA_LOG` rows.

| Command | Syntax | Level | Description |
|---|---|---:|---|
| `act` | `act #channel <text>` | `operator+` | Send an IRC action to a channel through the bot. |
| `ban` | `ban #channel <mask\|nick> [duration]` | `operator+` | Ban a mask or nick on a channel. |
| `bans` | `bans #channel` | `operator+` | List known bans for a channel. |
| `deop` | `deop #channel [nick]` | `operator+` | Remove operator status on a channel. |
| `devoice` | `devoice #channel [nick]` | `operator+` | Remove voice status on a channel. |
| `invite` | `invite #channel <nick>` | `operator+` | Invite a nick to a channel. |
| `kb` | `kb #channel <nick> [reason]` | `operator+` | Alias for kickban. |
| `kick` | `kick #channel <nick> [reason]` | `operator+` | Kick a user from a channel. |
| `kickban` | `kickban #channel <nick> [reason]` | `operator+` | Kick and ban a user from a channel. |
| `op` | `op #channel [nick]` | `operator+` | Give operator status on a channel. |
| `unban` | `unban #channel <mask\|id>` | `operator+` | Remove a ban from a channel. |
| `voice` | `voice #channel [nick]` | `operator+` | Give voice on a channel. |
| `add` | `add #channel <nick> <level>` | `channel admin` | Add or update a user access level on a channel. |
| `addbadword` | `addbadword #channel <word>` | `channel admin` | Add a badword filter entry for a channel. |
| `antifloodset` | `antifloodset #channel <key> <value>` | `channel admin` | Adjust anti-flood settings for a channel. |
| `chanset` | `chanset #channel <setting> <value>` | `channel admin` | Change a channel setting. |
| `del` | `del #channel <nick>` | `channel admin` | Remove a user from channel access. |
| `rembadword` | `rembadword #channel <word>` | `channel admin` | Remove a badword filter entry. |
| `tmdblangset` | `tmdblangset #channel <lang>` | `channel admin` | Set TMDB language for a channel. |
| `addchan` | `addchan #channel` | `admin` | Add a channel to the bot configuration. |
| `addhost` | `addhost <nick> <hostmask>` | `admin` | Add a hostmask to a known user. |
| `addresponder` | `addresponder <trigger> <response>` | `admin` | Add an automatic responder. |
| `addtimer` | `addtimer <name> <seconds> <command>` | `admin` | Add a bot timer. |
| `adduser` | `adduser <nick> <level>` | `admin` | Create a bot user. |
| `checkhost` | `checkhost <hostmask>` | `admin` | Search users matching a hostmask. |
| `checkhostchan` | `checkhostchan #channel <hostmask>` | `admin` | Search channel users matching a hostmask. |
| `checknick` | `checknick <nick>` | `admin` | Search known hostmasks for a nick. |
| `delresponder` | `delresponder <trigger>` | `admin` | Remove an automatic responder. |
| `deluser` | `deluser <nick>` | `admin` | Delete a bot user. |
| `echo` | `echo <text>` | `admin` | Echo text for debugging. |
| `hailo_chatter` | `hailo_chatter [on\|off]` | `admin` | Control Hailo chatter behavior. |
| `hailo_ignore` | `hailo_ignore <nick>` | `admin` | Ignore a nick for Hailo learning or replies. |
| `hailo_status` | `hailo_status` | `admin` | Show Hailo status. |
| `hailo_unignore` | `hailo_unignore <nick>` | `admin` | Remove a nick from the Hailo ignore list. |
| `ignore` | `ignore <nick\|mask>` | `admin` | Add an ignore entry. |
| `ignores` | `ignores` | `admin` | List ignore entries. |
| `join` | `join #channel` | `admin` | Make the bot join a channel. |
| `modinfo` | `modinfo <nick>` | `admin` | Show moderation information about a user. |
| `moduser` | `moduser <nick> <field> <value>` | `admin` | Modify a bot user. |
| `msg` | `msg <nick\|#channel> <text>` | `admin` | Send a message through the bot. |
| `nick` | `nick <newnick>` | `admin` | Change the bot nickname. |
| `part` | `part #channel [reason]` | `admin` | Make the bot leave a channel. |
| `purge` | `purge #channel` | `admin` | Purge or reset channel runtime information. |
| `qlog` | `qlog #channel <query>` | `admin` | Search channel logs. |
| `remtimer` | `remtimer <name>` | `admin` | Remove a bot timer. |
| `say` | `say #channel <text>` | `admin` | Send a channel message through the bot. |
| `status` | `status [full\|scheduler\|tasks]` | `admin` | Show compact bot/runtime status; optional detail is packed into bounded Scheduler lines. |
| `timers` | `timers` | `admin` | List bot timers. |
| `unignore` | `unignore <nick\|mask>` | `admin` | Remove an ignore entry. |
| `userinfo` | `userinfo <nick>` | `admin` | Show information about a user. |
| `users` | `users` | `admin` | List or count known users. |
| `debug` | `debug <level>` | `master` | Change or display debug verbosity. |
| `die` | `die [reason]` | `master` | Ask the bot to quit. |
| `dump` | `dump` | `master` | Dump internal debug information. |
| `exec` | `exec <command>` | `master` | Execute a shell command. Dangerous and admin-only. |
| `karmareset` | `karmareset <nick>` | `master` | Reset a nick's karma to 0 on this channel. |
| `pollstop` | `pollstop` | `master` | Close the active poll. |
| `pollvoters` | `pollvoters` | `master` | Show who voted for what in the current poll. |
| `rehash` | `rehash` | `master` | Reload bot configuration. |
| `triviareset` | `triviareset <nick>` | `master` | Reset a nick's trivia score in DB. Also available as `trivia reset <nick>`. |
| `triviastop` | `triviastop` | `master` | Stop the active trivia game on this channel. |
| `update` | `update` | `master` | Disabled IRC update command. Use the deploy script manually. |
| `alias` | `alias <alias> <command>` | `owner` | Create or manage IRC command aliases (alias list, alias del <alias>). |
| `openai` | `openai help` | `owner` | Show and change safe OpenAI/tellme runtime settings. |
| `addcatcmd` | `addcatcmd <category>` | `authorized` | Create a PUBLIC_COMMANDS category. |
| `addcmd` | `addcmd <category> <command> <action>` | `authorized` | Create a dynamic command stored in PUBLIC_COMMANDS. |
| `chcatcmd` | `chcatcmd <command> <category>` | `authorized` | Move a dynamic command to another category. |
| `chowncmd` | `chowncmd <command> <nick>` | `authorized` | Change the owner of a dynamic PUBLIC_COMMANDS command. |
| `countcmd` | `countcmd` | `authorized` | Count dynamic PUBLIC_COMMANDS entries. |
| `holdcmd` | `holdcmd <command> [on\|off]` | `authorized` | Put a dynamic command on hold or restore it. |
| `lastcmd` | `lastcmd [limit]` | `authorized` | Show recently used dynamic commands. |
| `modcmd` | `modcmd <command> <new action>` | `authorized` | Modify a dynamic PUBLIC_COMMANDS command. |
| `mvcmd` | `mvcmd <old> <new>` | `authorized` | Rename a dynamic PUBLIC_COMMANDS command. |
| `owncmd` | `owncmd [nick]` | `authorized` | List dynamic commands owned by a user. |
| `popcmd` | `popcmd` | `authorized` | Show popular dynamic commands. |
| `remcmd` | `remcmd <command>` | `authorized` | Remove a dynamic PUBLIC_COMMANDS command. |
| `topcmd` | `topcmd` | `authorized` | Show most used dynamic commands. |
| `ident` | `ident <login> <password>` | `private` | Legacy/private authentication helper. |
| `login` | `login <user> <password>` | `private` | Authenticate with the bot. |
| `logout` | `logout` | `private` | Logout from the bot. |
| `pass` | `pass <newpass>\|pass <oldpass> <newpass>` | `private` | Set first password, or change existing password with old password verification. |
| `radiomounts` | `radiomounts` | `private` | List Icecast mounts. |
| `radiostatus` | `radiostatus` | `private` | Show Icecast status. |
| `register` | `register <owner> <password>` | `private` | Register the first owner account. |
| `topic` | `topic #channel <topic>` | `private/admin` | Change the topic of a channel. |
