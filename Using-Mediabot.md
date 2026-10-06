# Using Mediabot

This is the shortest path for an IRC user. You do not need bot administration rights for most public commands.

All examples use `!` as the IRC command prefix. If the local instance uses another prefix, replace only the leading `!`.

## Discover what is available

```irc
!help
!help commands
!help social
!help search quote
!help convert
!help level public
!features
```

Long lists are normally sent by NOTICE to avoid flooding the channel. `!features` shows important per-channel capabilities; it does not change them.

## Read command syntax

| Notation | Meaning | Example |
| --- | --- | --- |
| `<nick>` | Required value | `!seen Teuk` |
| `[nick]` | Optional value | `!stats` or `!stats Teuk` |
| `a\|b` | Choose one value or form | `!factoids top` |
| `NdN` | Dice notation | `!roll 2d6` |
| `MM-DD` | Month and day | `!onthisday 12-25` |

## Useful first commands

### People and channel activity

```irc
!seen SomeNick
!profile SomeNick
!stats SomeNick
!dashboard
!mood
!radar 7d
!onthisday
```

These commands depend on the data retained for the current channel. A new installation needs time to build useful history.

### Messages, reminders and notes

```irc
!tell SomeNick Please check the logs when you return
!remind ! SomeNick Important reminder
!remindlist
!note call Alice after the meeting
!notes
```

`!tell` is delivered when the target next joins or speaks in the channel. Notes belong to the current user and are separate from shared factoids.

### Shared facts and quotes

```irc
!learn coffee = black gold of the morning
!whatis coffee
?coffee
!factoid coffee
!q random
!q add this will be remembered
!topquote
```

Factoids require `+Factoids`. The `?keyword` shortcut is silent when no matching fact exists.

### Tools and games

```irc
!calc (12 + 6) / 3
!convert 100 km mi
!weather Paris
!roll 2d6
!8ball will the deployment pass?
!trivia start 10
```

Some games require `+Games`; external lookups can require an API key or network access.

### AI and current information

```irc
!tellme Explain IRC channel modes
!ai Summarize the difference between voice and operator
!gemini Give me three short topic ideas
!actualites perl
```

Each provider has its own configuration and chanset. A command can therefore exist in help while remaining unavailable on the current channel. See [Configuration](Configuration) and [Chansets](Chansets).

### Radio

On a channel with `+Radio` and a configured shared radio service:

```irc
!play Massive Attack Teardrop
!rplay Radiohead
!song
!radioqueue
```

See [Radio](Radio) for the complete operational boundary and privileged controls.

## Identity and authentication

Public discovery commands:

```irc
!whoami
!access #channel YourHandle
!showcommands #channel
```

Send passwords only in a private message to the bot:

```irc
/msg BotNick login username password
/msg BotNick logout
```

The initial Owner registration is an installation step described in [Access levels](Access-levels). Never paste a password in a channel.

## Why a command may be unavailable

Common reasons are:

1. the required chanset is not enabled on this channel;
2. the feature needs a missing API key or optional service;
3. the caller is not authenticated or lacks the required global/channel level;
4. anti-flood or per-feature cooldowns are active;
5. the channel does not yet contain the history, quotes or catalogue data the command needs;
6. the feature exists only on the 3.6 development line.

Start with:

```irc
!help command
!features
!whoami
!access #channel YourHandle
```

Operators can continue with [Troubleshooting](Troubleshooting).

## Full references

- [Public commands](Public-commands) — workflows and command families
- [Complete command reference](Command-reference) — every built-in IRC command
- [Private and admin commands](Private-and-admin-commands) — privileged workflows
- [Access levels](Access-levels) — global roles and per-channel levels
- [Chansets](Chansets) — feature gates

## Full parameter reference

[Command notation and routes](Commands-start-here) · [All 249 names](Command-reference) · [Known parser/help discrepancies](Command-audit-notes). The family pages cover every supported subcommand, option order, default, range and registered transport.
