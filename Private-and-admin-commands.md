# Private and admin commands

This page documents the main **private-message and admin-oriented commands** exposed by Mediabot.

These commands are typically used:
- in private message to the bot
- by authenticated users
- by operators, Masters, or Owners
- for administration, maintenance, diagnostics, and runtime control

Some of these commands may also exist in public/channel form, but this page focuses on their **private/admin usage**.

For examples below, the command prefix is shown as:

```text
m
```

Replace it with the actual command prefix configured on your bot if different.

---

## Important notes

- Many commands on this page are **privileged commands**.
- Access depends on the bot’s user/level model.
- Some commands are operationally sensitive and should only be used by trusted accounts.
- Some commands affect:
  - database state
  - runtime state
  - channel state
  - command dispatch
  - bot lifecycle

This page should be read as an operator/admin guide, not as an ordinary end-user command list.

---

# Authentication and identity

## `login`
Authenticate to the bot in private message.

### Example
```text
login teuk mysecretpassword
```

### Typical use
Use this to authenticate as a known bot user before using privileged private commands.

### Notes
This is one of the most important commands in the private/admin flow.

---

## `logout`
Log out the current authenticated session.

### Example
```text
logout
```

### Typical use
Use this when you want to explicitly end the authenticated state of the current IRC session.

---

## `pass`
Change or set a password.

### Example
```text
pass newpassword
```

### Typical use
Used for password management.

### Warning
This is a sensitive command.
Document the exact syntax and usage policy used on your deployment.

---

## `ident`
Identity/auth-related helper command.

### Example
```text
ident
```

### Notes
Its exact behavior should be documented according to the current implementation on your bot.

---

## `whoami`
Show the currently identified/authenticated user.

### Example
```text
whoami
```

### Typical use
Useful for checking the identity the bot currently associates with your session.

---

## `auth`
Authentication-related helper command.

### Example
```text
auth
```

### Notes
This command should be documented according to its exact local behavior and output.

---

## `verify`
Verification-related helper command.

### Example
```text
verify
```

### Typical use
Used to inspect verification/auth state depending on implementation.

---

## `access`
Inspect access/privilege state.

### Example
```text
access teuk #channel
```

### Typical use
Useful for checking which level or rights a user has in a given context.

---

## `register`
Registration/setup-related command.

### Example
```text
register
```

### Notes
This command has been part of recent fresh-install validation scenarios and should be documented according to the exact registration flow used by the bot.

---

# Runtime and lifecycle administration

## `status`
Show bot/runtime status in private/admin context.

### Example
```text
status
```

### Notes
This may expose more useful operational information than the public version.

---

## `debug`
Show or change debug level.

### Example
```text
debug
debug 4
```

### Typical use
Useful when troubleshooting runtime problems or validating new behavior.

### Warning
Should be restricted to trusted operator/admin accounts.

---

## `rehash`
Reload configuration and runtime state.

### Example
```text
rehash
```

### Typical use
Use this after changing config/runtime-sensitive state without fully restarting the bot.

### Notes
This command was hardened significantly during the 3.1 cycle.

---

## `update`
Update-related admin command.

### Example
```text
update
```

### Notes
Document exact behavior according to your deployment and workflow.

---

## `die`
Terminate the bot.

### Example
```text
die brb
```

### Warning
Dangerous command.
This should be treated as an Owner-level command unless your local policy explicitly differs.

---

## `nick`
Change the bot nickname.

### Example
```text
nick mediabotv3
```

---

## `join`
Make the bot join a channel.

### Example
```text
join #testchan
```

---

## `part`
Make the bot part a channel.

### Example
```text
part #testchan
```

---

## `topic`
Set or change a channel topic.

### Example
```text
topic #channel New topic here
```

### Notes
Document the exact syntax expected by your implementation.

---

## `msg`
Send a private message.

### Example
```text
msg nick hello
```

---

## `say`
Make the bot speak in a channel.

### Example
```text
say #channel hello from admin
```

---

## `act`
Send an IRC action.

### Example
```text
act #channel waves
```

---

## `raw`
Send a raw IRC command.

### Example
```text
raw MODE #channel +m
```

### Warning
This is a powerful and potentially dangerous command.
It should be treated as Owner-only.

---

## `dump`
Dump internal state or diagnostics.

### Example
```text
dump
```

### Notes
Document according to what your current implementation returns.

---

# Timers

## `addtimer`
Add a timer.

### Example
```text
addtimer mytimer 60 somecommand
```

### Typical use
Create a recurring or delayed bot-side timer depending on implementation.

---

## `remtimer`
Remove a timer.

### Example
```text
remtimer mytimer
```

---

## `timers`
List configured timers.

### Example
```text
timers
```

### Typical use
Useful for runtime/admin inspection.

---

# User management

## `adduser`
Add a bot user.

### Example
```text
adduser teuk Master
```

### Warning
Core administrative command.

---

## `deluser`
Delete a bot user.

### Example
```text
deluser teuk
```

---

## `users`
List bot users.

### Example
```text
users
```

---

## `userinfo`
Show detailed information about a bot user.

### Example
```text
userinfo teuk
```

---

## `addhost`
Add a hostmask to a bot user.

### Example
```text
addhost teuk *teuk@teuk.org
```

### Typical use
Important for auth/autologin workflows.

---

## `moduser`
Modify a bot user.

### Example
```text
moduser teuk ...
```

### Notes
Document the exact syntax used by your implementation.

---

# Channel management

## `addchan`
Add a channel to bot management.

### Example
```text
addchan #testchan
```

---

## `purge`
Purge/remove a channel from active management.

### Example
```text
purge #testchan
```

### Warning
Sensitive channel-management command.

---

## `chanset`
Set or inspect channel settings.

### Example
```text
chanset #channel UrlTitle on
```

### Typical use
This is one of the central channel configuration commands.

---

## `chaninfo`
Show information about a managed channel.

### Example
```text
chaninfo #channel
```

---

## `chanlist`
List managed channels.

### Example
```text
chanlist
```

---

## `cstat`
Show channel status.

### Example
```text
cstat #channel
```

### Notes
Document the exact semantics/output used by your bot.

---

# Command and database-backed command management

## `showcommands`
List available commands.

### Example
```text
showcommands
```

---

## `addcmd`
Add a database-backed public command.

### Example
```text
addcmd ...
```

### Warning
Should be documented carefully because it changes the bot’s available command set.

---

## `remcmd`
Remove a database-backed command.

### Example
```text
remcmd command
```

---

## `modcmd`
Modify a database-backed command.

### Example
```text
modcmd ...
```

---

## `mvcmd`
Move or rename a command.

### Example
```text
mvcmd oldcommand newcommand
```

### Notes
Document exact syntax from implementation.

---

## `chowncmd`
Change ownership of a command.

### Example
```text
chowncmd command teuk
```

---

## `showcmd`
Show details for a command.

### Example
```text
showcmd command
```

---

## `holdcmd`
Disable/hold a command.

### Example
```text
holdcmd command
```

### Notes
This command depends on the active/inactive state handling of `PUBLIC_COMMANDS`.

---

## `addcatcmd`
Add a command category.

### Example
```text
addcatcmd mycategory
```

---

## `chcatcmd`
Change a command category.

### Example
```text
chcatcmd command mycategory
```

---

# Moderation and safety-related commands

## `ignores`
List ignores.

### Example
```text
ignores #channel
```

---

## `ignore`
Add an ignore.

### Example
```text
ignore #channel *!*@host
```

---

## `unignore`
Remove an ignore.

### Example
```text
unignore #channel *!*@host
```

---

## `addbadword`
Add a badword filter entry.

### Example
```text
addbadword #channel spamword
```

---

## `rembadword`
Remove a badword filter entry.

### Example
```text
rembadword #channel spamword
```

---

## `addresponder`
Add a responder entry.

### Example
```text
addresponder #channel trigger answer
```

---

## `delresponder`
Delete a responder entry.

### Example
```text
delresponder id
```

---

# Analytics and inspection

## `countcmd`
Count command usage.

### Example
```text
countcmd
```

---

## `topcmd`
Show top-used commands.

### Example
```text
topcmd
```

---

## `popcmd`
Show popular command information.

### Example
```text
popcmd
```

---

## `searchcmd`
Search commands.

### Example
```text
searchcmd weather
```

---

## `lastcmd`
Show the last executed commands.

### Example
```text
lastcmd
```

---

## `owncmd`
Show commands owned by a user.

### Example
```text
owncmd teuk
```

---

## `topsay`
Show top sayings/statistics.

### Example
```text
topsay
```

---

## `chanstatlines`
Show channel statistics lines.

### Example
```text
chanstatlines #channel
```

---

## `whotalk`
Show who talks in a channel.

### Example
```text
whotalk #channel
```

---

## `whotalks`
Variant/plural analytics command.

### Example
```text
whotalks #channel
```

### Notes
Document exact semantics from implementation.

---

## `checkhostchan`
Check hostmask information in a channel context.

### Example
```text
checkhostchan nick #channel
```

---

## `checkhost`
Check hostmask information.

### Example
```text
checkhost nick
```

---

## `checknick`
Check nick information.

### Example
```text
checknick nick
```

---

## `greet`
Set or inspect greet behavior.

### Example
```text
greet nick hello there
```

### Notes
Document according to the actual behavior of your deployment.

---

## `lastcom`
Show last commands or communications.

### Example
```text
lastcom
```

### Notes
Document exact semantics from implementation.

---

# Radio and media administration

## `song`
Show current song in private/admin context.

### Example
```text
song
```

---

## `metadata`
Metadata-related command.

### Example
```text
metadata
```

### Notes
Document according to the exact implementation.

---

## `radiopub`
Radio publication-related control.

### Example
```text
radiopub
```

---

## `play`
Playback/radio-related command.

### Example
```text
play
```

### Notes
These radio-specific commands should be documented more deeply if radio remains part of the supported public feature set.

---

# Related pages

For user-facing/public channel commands, see:

- [[Public-commands]]

For the TCP admin interface, see:

- [[Partyline]]

For install/runtime context, see:

- [[Installation]]
- [[Configuration]]
- [[Troubleshooting]]
