# Help, reminders and everyday tools

Reviewed against Mediabot **`3.6dev-20261006_084503`** (snapshot of 6 October 2026). This is the development-line reference; consult the tagged source for stable-release behaviour.

Examples use `!`; replace it with the configured trigger (`m`, `#`, etc.). See [notation, transport and permissions](Commands-start-here). Each entry names its registered IRC surfaces; a handler accepting a private context does not itself make a name callable by PM. Plugin and dynamic-command policy may add restrictions.

## On this page

[`abbrev`](#abbrev) · [`calc`](#calc) · [`calclast`](#calclast) · [`colors`](#colors) · [`commands`](#commands) · [`convert`](#convert) · [`date`](#date) · [`define`](#define) · [`f`](#f) · [`help`](#help) · [`leet`](#leet) · [`meteo`](#meteo) · [`morse`](#morse) · [`note`](#note) · [`notes`](#notes) · [`qlog`](#qlog) · [`remind`](#remind) · [`remindlist`](#remindlist) · [`remindsnooze`](#remindsnooze) · [`resolve`](#resolve) · [`spike`](#spike) · [`tell`](#tell) · [`tmdb`](#tmdb) · [`uptime`](#uptime) · [`version`](#version) · [`weather`](#weather) · [`yomomma`](#yomomma)

## abbrev

Generate an acronym from the initials of each word.

**Access:** public. **IRC surfaces:** channel.

```irc
!abbrev <text>
```

## calc

Evaluate a safe calculator expression.

**Access:** public. **IRC surfaces:** channel.

```irc
!calc <expression>
```

Expression max 128 characters, parsed through the safe calculator; examples `2+2`, `sqrt(16)`. It is not Perl or shell evaluation. `calclast` reads up to three caller session results.

## calclast

Show your most recent !calc results (session memory).

**Access:** public. **IRC surfaces:** channel.

```irc
!calclast [1-3]
```

## colors

Display IRC color information.

**Access:** public. **IRC surfaces:** channel.

```irc
!colors <text...>
```

Applies/display IRC color variants to required text; there is no argument-free color reference in this handler.

## commands

Alias for help commands.

**Access:** public. **IRC surfaces:** channel + private message.

```irc
!commands
```

Registered channel/PM discovery name routed to the help handler. Bare invocation shows its default command discovery view. Use channel `help commands [category]` for category selection; `help` itself is not PM-registered.

## convert

[Complete guide · Guide complet](Convert) · [Français](Convert#français) · [English](Convert#english)

Public channel command. Convert compatible units or currencies. MB1657 also supports [binary, octal, decimal and hex](Convert#bases) and [UTF-8 text](Convert#utf-8) in both directions. Help and errors are private.

```irc
!convert 12.5 USD to CAD
!convert 10,5 euros en francs suisses
!convert 12 in cm
!convert unités longueur
!convert currencies C
!convert bases fr
!convert 255 dec to hex
!convert 4869 hex to string
!convert Salut texte en hexa
```

## date

Display the current date/time for a timezone or user.

**Access:** public. **IRC surfaces:** channel.

```irc
!date [timezone|handle|fr|moscow|la|dk|me|list]
!date user add <handle> <timezone>
!date user del <handle>
```

No argument uses **America/New_York**, not the caller’s timezone. Aliases: fr→Europe/Paris, moscow→Europe/Moscow, la→America/Los_Angeles, dk→Europe/Copenhagen. Known handle reads its stored timezone. `me` is a playful reply; `list` prints the legacy timezone link. `user add/del` requires Administrator+; delete an existing timezone before replacing it.

## define

Look up a word definition from Wiktionary.

**Access:** public. **IRC surfaces:** channel.

```irc
!define <word>
```

## f

Display Fortnite stats when configured.

**Access:** public. **IRC surfaces:** channel.

```irc
!f <player>
```

## help

Show command lists, search internal help, or documentation pointers.

**Access:** public. **IRC surfaces:** channel.

```irc
!help
!help <command>
!help <#channel>
!help commands [category]
!help docs
!help search <term...>
!help level <public|private|admin|owner|master|authorized|operator>
```

Lists built-ins and instance-specific commands. Documentation aliases: wiki/doc/docs/documentation. Built-in catalogue aliases: internal/internals/commands. Search aliases: search/find/grep. Role query aliases: level/role; matches substrings in legacy help labels, so use admin rather than administrator. Themed shortcuts: social/memory/profile/profiles; game/games/playful; chanset/chansets/settings/flags; logs/tools for statistics. `help <category>` lists a category when it does not collide with a command; `help stats` shows the command, `help commands stats` selects the category. Search is literal text in internal help. Discovery does not grant authorization. The `commands` name invokes the same handler on its registered channel/PM surfaces.

## leet

Convert text to leetspeak.

**Access:** public. **IRC surfaces:** channel.

```irc
!leet <text>
```

## meteo

Alias for weather.

**Access:** public. **IRC surfaces:** channel.

```irc
!meteo [city]
```

## morse

Encode text in Morse code.

**Access:** public. **IRC surfaces:** channel.

```irc
!morse <text>
```

## note

Save a note (max 200 chars, max 10). !notes to list/del/search/export.

**Access:** public. **IRC surfaces:** channel.

```irc
!note <text...>
!note search <text...>
!note export
```

Personal in-memory notes: max ten, 200 characters each. Search and export are subcommands of **note**, not notes. Replies are private. Restart durability is not implied.

## notes

List or delete personal notes.

**Access:** public. **IRC surfaces:** channel.

```irc
!notes
!notes del [number]
```

Lists personal session notes; `del` uses one-based numbering, default 1. Search/export belong to `note`.

## qlog

Search channel logs.

**Access:** Administrator+. **IRC surfaces:** channel.

```irc
!qlog [-n <nick>] [#channel] <word1> [word2 ...]
```

Optional `-n` filter precedes optional channel, then required search words. PM requires target channel. This searches channel logs, not the quote store.

## remind

Set reminder. Subcommands: list, cancel <id>/all, show.

**Access:** public. **IRC surfaces:** channel.

```irc
!remind [!] <nick> <message...>
!remind [!] <nick> <in|dans> <duration> <message...>
!remind [!] <nick> tomorrow <message...>
!remind [!] <nick> at HH:MM <message...>
!remind [!] daily HH:MM <nick> <message...>
!remind [!] weekly <day> HH:MM <nick> <message...>
!remind list
!remind show
!remind cancel <id|all>
```

Ordinary reminders are delivered when the target returns/speaks; explicit time creates a scheduled reminder. Delay formats parsed after `in`/`dans`: `Nh`, `NhNm`, `Nm`, `Nd`, `Nw`. Weekly day tokens are `mon tue wed thu fri sat sun`; clock is 00:00–23:59 in the bot’s scheduling timezone. Leading `!` marks urgent. Max ten pending reminders per caller/channel and 512 message characters. `list` reads your pending entries; `show` reads channel pending entries; cancellation is caller-owned. Plain `tell <nick> <message>` uses the same handler; choose the canonical remind forms for scheduling. No catch-all “free-form date” parser is promised.

## remindlist

List your pending reminders with remaining time and urgent flag.

**Access:** public. **IRC surfaces:** channel.

```irc
!remindlist
```

Lists the caller’s pending reminders; alias for the list view, with no parameters.

## remindsnooze

Snooze a reminder by 30m, 2h, 1d etc.

**Access:** public. **IRC surfaces:** channel.

```irc
!remindsnooze <id> <delay>
```

Targets a pending reminder ID owned by the caller. Delay combines positive d/h/m/s components, e.g. `1h30m`; total must be greater than zero. Reschedules the entry; it does not create another reminder.

## resolve

Resolve a hostname or IP address.

**Access:** public. **IRC surfaces:** channel.

```irc
!resolve <host|ip>
```

## spike

Show Spike memorial image.

**Access:** public. **IRC surfaces:** channel.

```irc
!spike
```

No command parameters. Channel-scoped results refer to the invocation channel.

## tell

Leave a message for a nick, delivered when they next join or speak here.

**Access:** public. **IRC surfaces:** channel.

```irc
!tell <nick> <msg>
```

Leaves a message for a nick on the current channel through the reminder handler. The documented everyday form is `tell <nick> <message>`; time and recurrence forms are explained under `remind`.

## tmdb

Search TMDB when configured.

**Access:** public. **IRC surfaces:** channel.

```irc
!tmdb <movie or show>
```

## uptime

Show bot uptime.

**Access:** public. **IRC surfaces:** channel.

```irc
!uptime
```

No command parameters. Channel-scoped results refer to the invocation channel.

## version

Show bot version.

**Access:** public. **IRC surfaces:** channel.

```irc
!version
```

No command parameters. Channel-scoped results refer to the invocation channel.

## weather

Display weather information.

**Access:** public. **IRC surfaces:** channel.

```irc
!weather [city...]
!weather compare <city1> <city2>
```

Requires `+Weather`. Normal city may contain words; the comparison dispatch consumes two city tokens, so use single-token city names for that form. `meteo` maps to ordinary weather and does not dispatch `compare`.

## yomomma

Return a yomomma joke.

**Access:** public. **IRC surfaces:** channel.

```irc
!yomomma
```

No command parameters. Channel-scoped results refer to the invocation channel.

[Complete index](Command-reference) · [Command notation](Commands-start-here)

## Complete conversion unit spellings

Units are case-insensitive. Volume names use the US measures in the converter; data is bytes (decimal `kb` versus binary `kib`). Source and destination must be in the same family.

| Canonical unit | Accepted spellings |
| --- | --- |
| `mm` | `mm`, `millimeter`, `millimetre`, `millimeters`, `millimetres` |
| `cm` | `cm`, `centimeter`, `centimetre`, `centimeters`, `centimetres` |
| `m` | `m`, `meter`, `metre`, `meters`, `metres` |
| `km` | `km`, `kilometer`, `kilometre`, `kilometers`, `kilometres` |
| `in` | `in`, `inch`, `inches`, `"` |
| `ft` | `ft`, `foot`, `feet`, `'` |
| `yd` | `yd`, `yard`, `yards` |
| `mi` | `mi`, `mile`, `miles` |
| `nmi` | `nmi`, `nauticalmile`, `nauticalmiles` |
| `mg` | `mg`, `milligram`, `milligrams` |
| `g` | `g`, `gram`, `grams`, `gramme`, `grammes` |
| `kg` | `kg`, `kilogram`, `kilograms`, `kilo`, `kilos` |
| `t` | `t`, `tonne`, `tonnes`, `metricton` |
| `oz` | `oz`, `ounce`, `ounces` |
| `lb` | `lb`, `lbs`, `pound`, `pounds` |
| `st` | `st`, `stone`, `stones` |
| `c` | `c`, `celsius`, `centigrade`, `°c` |
| `f` | `f`, `fahrenheit`, `°f` |
| `k` | `k`, `kelvin` |
| `ml` | `ml`, `milliliter`, `millilitre`, `milliliters`, `millilitres` |
| `l` | `l`, `liter`, `litre`, `liters`, `litres` |
| `gal` | `gal`, `gallon`, `gallons` |
| `qt` | `qt`, `quart`, `quarts` |
| `pt` | `pt`, `pint`, `pints` |
| `cup` | `cup`, `cups` |
| `floz` | `floz`, `fluidounce`, `fluidounces` |
| `kmh` | `kmh`, `km/h`, `kph` |
| `mph` | `mph`, `mi/h` |
| `ms` | `ms`, `m/s` |
| `kn` | `kn`, `knot`, `knots` |
| `b` | `b`, `byte`, `bytes` |
| `kb` | `kb`, `kilobyte`, `kilobytes` |
| `mb` | `mb`, `megabyte`, `megabytes` |
| `gb` | `gb`, `gigabyte`, `gigabytes` |
| `tb` | `tb`, `terabyte`, `terabytes` |
| `kib` | `kib` |
| `mib` | `mib` |
| `gib` | `gib` |
| `tib` | `tib` |
