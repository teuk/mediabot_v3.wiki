# Private and admin commands

This page explains privileged workflows. The [complete command reference](Command-reference) contains the exhaustive command catalog; [Access levels](Access-levels) defines the role hierarchy and channel thresholds.

## Authenticate privately

Never send passwords to a channel:

```irc
/msg BotNick register OwnerName StrongPassword
/msg BotNick login OwnerName StrongPassword
/msg BotNick pass OldPassword NewPassword
/msg BotNick logout
```

Confirm identity publicly without exposing credentials:

```irc
!whoami
!access #channel YourHandle
```

## Channel moderation levels

| Minimum channel level | Main commands |
| ---: | --- |
| 25 | `!voice`, `!devoice` |
| 50 | `!kick`, PM `topic` |
| 75 | `!ban`, `!kickban`, `!kb`, `!unban`, `!bans` |
| 100 | `!op`, `!deop`, `!invite` |
| 400 | `!add`, `!del`, privileged `!modinfo`, RSS changes |
| 450 | `!join`, `!chanset` |
| 500 | channel Owner, `!part` |

Examples:

```irc
!voice #channel Alice
!kick #channel Spammer flooding
!ban #channel Spammer 2h repeated spam
!add #channel Alice 100
!chanset #channel +Games
```

The bot refuses privilege escalation against a target with an equal or stronger channel level.

## Global Administrator

Administrator and stronger accounts manage users, channels and routine operations. Common commands include:

```irc
!moduser Alice level Administrator
!userinfo Alice
!join #channel
!part #channel maintenance
!status
!qlog #channel search terms
```

Account creation/deletion and the global user list require Master+. The reviewed parameter reference records handler gates beyond short internal help.

## Dynamic commands

Database-backed commands have both global-role and ownership rules:

```irc
!addcatcmd Community
!addcmd coffee action Community serves coffee to %n
!showcmd coffee
!modcmd coffee action Community serves better coffee to %n
!holdcmd coffee on
!mvcmd coffee espresso
!chowncmd espresso Alice
!remcmd espresso
```

Administrator can perform routine maintenance; operations affecting commands owned by another user commonly require Master. Review the returned NOTICE rather than assuming a change succeeded.

## Master

Master commands affect runtime, stored data or local integrations:

```irc
!adduser Alice ident@example User
!deluser Alice
!users
!rehash
!update check
!update status
!radiocheck
!radiocache
!radioimport /absolute/path/file.mp3 Artist - Title
!deltrack 42
!karmareset Alice
!triviastop
```

`!update now` is safe only when the installed systemd template has the matching updater lifecycle contract. See [Running with systemd](Running-with-systemd).

## Owner

Owner-only operations include the most sensitive settings and shell/runtime paths:

```irc
!openai help
!alias list
!debug 4
!exec command
```

`!exec` is intentionally dangerous even with filtering. Prefer a normal authenticated shell and auditable operational script whenever possible.

## Radio controls

On `+Radio`:

- `!nextsong` requires Administrator+ and performs a confirmed shared-radio transition;
- `!deltrack <id_mp3>` requires Master+ and blocks a central catalogue track without unlinking or interrupting it immediately;
- local cache/import/download controls require Master.

See [Radio](Radio) for the exact service boundary.

## Hailo administration

```irc
!hailo_status
!hailo_ignore Alice
!hailo_unignore Alice
!chanset #channel -HailoChatter
```

The preferred per-channel controls are the explicit `+Hailo`, `+HailoLearn`, `+HailoRespond` and `+HailoChatter` chansets. See [Chansets](Chansets).

## Partyline is separate

Partyline commands such as `.status`, `.restart`, `.raw` and `.plugins` do not use the IRC `!` prefix and have their own authenticated transport and authorization model. See [Partyline](Partyline).

## Full parameter reference

[Command notation and routes](Commands-start-here) · [All 249 names](Command-reference) · [Known parser/help discrepancies](Command-audit-notes). The family pages cover every supported subcommand, option order, default, range and registered transport.
