# Public commands

This page summarizes the public IRC commands documented in the current Mediabot v3 development tree.

For the newer social/community layer, see also:

- [Social features and community analytics](Social-features-and-community-analytics)

Some commands depend on channel settings, API keys, optional runtime features, network availability, user level, or instance policy.

---

## Help and discovery

```irc
help
help <command>
help social
help games
help chansets
commands
version
uptime
```

Core command behaviour in current builds:

- `version` answers immediately from the local `VERSION` file; an asynchronous
  repository check may add a useful follow-up;
- `uptime` reports process lifetime, RAM and load;
- `help` and `commands` use a serialised NOTICE queue to avoid IRC floods;
- `status` is compact and `status full` packs Scheduler detail into bounded
  output.

Recent help topics:

- `help social`
- `help games`
- `help stats`
- `help chansets`

---

## Social and community analytics

| Command | Aliases | Notes |
|---|---|---|
| `achievements [nick|list|all|top]` | `achievs` | Achievement status and catalogue. |
| `profil [nick]` | `profile` | Compact profile for a nick on the channel. |
| `radar [Nd]` |  | Current or historical channel activity radar. |
| `dashboard` | `chanstats` | Compact channel dashboard. |
| `leaderboard [category] [period]` | `lb` | Rankings; period filters for `msgs` and `karma`. |
| `chronos [short|full]` | `chrono`, `timeline` | Compact or full channel timeline. |
| `features` | `capabilities`, `caps` | Channel capabilities and chansets by NOTICE. |
| `observatory` | `obs` | Compact live channel/bot status. |
| `mood` | `ambiance` | Recent channel mood/energy. |

Examples:

```irc
leaderboard 7d
leaderboard karma 30d
chronos short
features
observatory
```

---

## Games and playful commands

These commands are controlled by `+Games`.

| Command | Aliases | Notes |
|---|---|---|
| `duel <nick>` |  | d20 duel against a present nick. |
| `horoscope [nick]` | `horo` | Deterministic daily IRC horoscope. |
| `compat <nick1> [nick2]` | `affinity` | IRC affinity comparison. |
| `quotegame [stop|top]` | `qg` | Guess the author of a stored quote. |

`quotegame` uses a proactive 60-second timer.

---

## Activity, stats and lookup commands

Common public commands include:

```irc
seen <nick>
top
karma <nick>
quote
quotes
wordcount
karmahist
triviatop
date
time
whereis
```

`top` remains the historical Mediabot top command. It is not an alias for `leaderboard`.

---

## URL and media helpers

Depending on configuration/chansets:

```irc
youtube
youtubesearch
tmdb
tmdblangset
song
listeners
play
```

The exact behavior depends on instance configuration, API keys and channel flags such as:

- `+UrlTitle`
- `+Youtube`
- `+YoutubeSearch`
- `+AppleMusic`
- `+RadioPub`

---

## Radio-related commands

Radio integration commands may include:

```irc
song
listeners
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

See:

- [Radio](Radio)

---

## Notes

The live command set is implemented in `Mediabot/Mediabot.pm` and the command modules under `Mediabot/`.

For a level-based view, see:

- [Command level index](Command-level-index)
