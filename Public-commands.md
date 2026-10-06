# Public commands

This page is the task-oriented guide for regular IRC users. The [complete command reference](Command-reference) is the exhaustive catalog of all 249 built-in commands and aliases in the supplied 3.6dev source.

All examples use `!` as the IRC prefix. Availability can also depend on a [chanset](Chansets), provider configuration, stored channel data and anti-flood policy.

## Discover commands

```irc
!help
!help commands
!help commands social
!help search karma
!help level public
!help seen
!features
```

Database-backed custom commands vary by instance:

```irc
!showcommands #channel
!searchcmd coffee
!showcmd coffee
```

They cannot be listed exhaustively in a static wiki because they live in `PUBLIC_COMMANDS`.

## Identity and status

```irc
!version
!uptime
!whoami
!access #channel YourHandle
!chaninfo #channel
!chaninfo #channel
```

Authentication credentials belong in a private message; see [Access levels](Access-levels).

## People, activity and memory

```irc
!seen Alice
!profile Alice
!stats Alice
!active 24h
!dashboard
!radar 7d
!heatmap Alice
!streak Alice
!mood
!milestone
!onthisday
!memory
!yearbook 2025
!awards 7d
```

These commands reflect the current channel and its retained history. A new or low-activity channel can legitimately have little to report.

## Karma, quotes and shared facts

```irc
!karma Alice
!karma + Alice
!karmatop 10
!karmahist Alice

!q random
!quote Alice
!q add a memorable line
!topquote 10

!learn coffee = black gold of the morning
!whatis coffee
?coffee
!factoids top
```

Factoids require `+Factoids`. `!forget` is limited to the fact author or an authorized channel operator.

## Messages, reminders, notes and polls

```irc
!tell Alice Please read the topic
!remind ! Alice Important reminder
!remindlist
!remindsnooze 42 2h

!note call Alice tomorrow
!notes

!vote 2
!pollstatus
!pollresult
```

Poll creation requires Master+; ordinary users can vote in an existing poll.

The leading `!` after `!remind` marks an urgent reminder; it is an argument, not another command prefix.

## Tools and external lookups

```irc
!calc sqrt(144) + 3
!calclast
!convert 100 km mi
!date Europe/Paris
!weather Paris
!define serendipity
!resolve example.org
!tmdb Arrival
!yt Massive Attack Teardrop
!actualites perl
```

External commands can require API keys and network access. `!actualite`, `!actu` and `!news` are aliases of `!actualites`.

## Games

```irc
!roll 2d6
!flip
!choose tea | coffee | pumpkin juice
!8ball will this deploy work?
!duel Alice
!horoscope
!compat Alice Bob
!quotegame
!trivia start 10
```

`!duel`, `!horoscope`, `!compat` and `!quotegame` require `+Games` in a channel.

## AI and conversation

```irc
!tellme Explain IRC channel modes
!ai Give a short summary of this topic
!ai summary 2h
!gemini Suggest three discussion topics
```

| Command | Provider/config | Chanset |
| --- | --- | --- |
| `!tellme` | `[openai]` | `+chatGPT` |
| `!ai` | `[anthropic]` | `+Claude` in channels |
| `!gemini` | `[gemini]` | `+Gemini` |

`!ai summary` requires Administrator+; cross-channel public output requires Master+. Provider availability never overrides the access check.

## RSS, VDM and DansTonChat

```irc
!rss list
!rss show feed-name
!vdm
!dtc
!dtc perl
```

RSS list/info reads are public; fetched previews require logged-in User+. Subscription/limit administration requires destination channel level 400+ or global Administrator. `!vdm` requires `+VDM`; `!dtc` and its `!bashfr` alias require `+DansTonChat`.

## Radio

On a channel with `+Radio` and the shared radio API configured:

```irc
!play Massive Attack Teardrop
!play https://www.youtube.com/watch?v=VIDEO_ID
!rplay Radiohead
!song
!radioqueue
!queue
```

Administrative controls and installation are in [Radio](Radio).

## When a command is refused or silent

Check in this order:

```irc
!help command
!features
!whoami
!access #channel YourHandle
!showcommands #channel
```

Then consult [Chansets](Chansets), [Access levels](Access-levels) and [Troubleshooting](Troubleshooting).

## Full parameter reference

[Command notation and routes](Commands-start-here) · [All 249 names](Command-reference) · [Known parser/help discrepancies](Command-audit-notes). The family pages cover every supported subcommand, option order, default, range and registered transport.
