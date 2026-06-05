# Social features and community analytics

This page documents the newer Mediabot v3 social and community-analysis layer.

These commands turn existing IRC data into lightweight portraits, dashboards, games, timelines, achievements, and channel diagnostics.

No additional database schema is required for the commands listed here beyond the current reference schema. Most commands read existing tables such as `CHANNEL_LOG`, `KARMA`, `KARMA_LOG`, `TRIVIA_SCORES`, `QUOTES`, `CHANSET_LIST`, and `CHANNEL_SET`, plus the achievements JSON store.

---

## Quick command map

| Command | Aliases | Purpose |
|---|---|---|
| `achievements [nick\|list\|all\|top]` | `achievs` | Show unlocked achievements, the catalogue, or top unlock counts. |
| `profil [nick]` | `profile` | Show a compact channel profile for a nick. |
| `radar [Nd]` |  | Show current or historical channel activity signals. |
| `dashboard` | `chanstats` | Show a compact channel dashboard. |
| `leaderboard [category] [period]` | `lb` | Show rankings for messages, karma, trivia, duels, and achievements. |
| `chronos [short\|full]` | `chrono`, `timeline` | Show a channel timeline, compact or full narrative mode. |
| `mood` | `ambiance` | Read the current channel mood from recent messages. |
| `features` | `capabilities`, `caps` | Show active channel capabilities and important chansets by NOTICE. |
| `observatory` | `obs` | Show a compact live channel/bot status view. |
| `duel <nick>` |  | Start a d20 duel against a present nick. |
| `horoscope [nick]` | `horo` | Show a deterministic daily IRC horoscope. |
| `compat <nick1> [nick2]` | `affinity` | Compare IRC affinity between nicks. |
| `quotegame [stop\|top]` | `qg` | Guess who said a stored quote, with a proactive 60s timer. |

---

## Chansets controlling the social layer

Two recent chansets are especially important:

```irc
chanset #channel +AchievementAnnounce
chanset #channel -AchievementAnnounce

chanset #channel +Games
chanset #channel -Games
```

### `+AchievementAnnounce`

Controls only public achievement unlock announcements.

When disabled, achievements still unlock and persist. The bot simply does not announce every unlock publicly.

This is the recommended default for busy channels.

### `+Games`

Controls playful commands such as:

```text
duel
horoscope
compat
quotegame
```

Use `+Games` for relaxed/social/test channels and `-Games` for channels where playful output would be too noisy.

---

## Achievements

Syntax:

```irc
m achievements
m achievements Te[u]K
m achievements list
m achievements all
m achievements top
```

Achievements are stored in JSON, not in a SQL table.

Important behavior:

- unlocks are persisted immediately when possible;
- a forced save is attempted during clean shutdown;
- public announcements are controlled by `+AchievementAnnounce`;
- achievements continue to unlock even when public announcements are disabled.

Example:

```text
🏆 Achievement Unlocked! Te[u]K → 🌙 Night Owl (uncommon)
```

---

## Profiles and channel memory

### `profil`

Syntax:

```irc
m profil
m profil Te[u]K
```

Shows a compact per-channel identity card:

```text
═══ teuk on #i/o ═══  joined 2026-06-03 · last 1m ago
  💬 330 msgs (rank #1, 1d seen) · 🌟 karma 0 · 🧠 trivia 0
  📈 24h: ▃▄█▁ · peak 13h-14h (73 msgs) · 🏆 2/24
```

### `radar`

Syntax:

```irc
m radar
m radar 7d
```

Shows channel activity signals, spikes, recent movement, and other lightweight diagnostics.

### `dashboard`

Syntax:

```irc
m dashboard
m chanstats
```

Shows a compact channel summary: recent message volume, active users, top talkers, karma activity, and achievements.

---

## Leaderboards

Syntax:

```irc
m leaderboard
m lb
m leaderboard msgs
m leaderboard karma
m leaderboard trivia
m leaderboard duels
m leaderboard achievs
```

Recent development builds also support period filters for categories with reliable timestamps:

```irc
m leaderboard 24h
m leaderboard 7d
m leaderboard 30d
m leaderboard msgs 7d
m leaderboard karma 7d
```

Period filters currently apply only to:

```text
msgs  -> CHANNEL_LOG.ts
karma -> KARMA_LOG.ts
```

The bot deliberately does not fake time-windowed results for categories that do not have reliable timestamped history, such as `trivia`, `duels`, and `achievs`.

---

## Chronos

Syntax:

```irc
m chronos
m chronos short
m chronos full
m chrono short
m timeline full
```

`chronos` tells the story of a channel from existing data.

`short` mode is compact and suitable for normal channel use:

```text
📜 Chronos #i/o — genesis 2026-06-03 by Te[u]K | peak day 2026-06-05 (123 msgs) | karma king teuk (+42)
📍 now: last activity 2026-06-05 by MenzAgitat | use: chronos full
```

`full` mode keeps the more narrative timeline.

---

## Features and Observatory

### `features`

Syntax:

```irc
m features
m capabilities
m caps
```

This command sends the requester a NOTICE with the channel capabilities:

```text
🔭 Capabilities for #i/o
  🏆 achievements: on | announce: off | catalogue: 24
  🎲 games: on | commands: duel, horoscope, compat, quotegame
  🔗 links: UrlTitle=on Youtube=on YoutubeSearch=off
  💬 social memory: profil/radar/dashboard/leaderboard/chronos/mood available
  🤖 integrations: Claude=on RandomQuote=off Radio=off
  🛡 safety/output: AntiFlood=on NoColors=off Metrics=on
```

Because it is diagnostic output, it is sent as NOTICE to avoid spamming the channel.

### `observatory`

Syntax:

```irc
m observatory
m obs
```

Shows a compact public live state view:

```text
🔭 Observatory #i/o — alive 2d 04h | games on | achievements on (24) | announce off
🫀 last hour: 42 msg(s) / 8 nick(s) | energy lively | UrlTitle on | Claude on | AntiFlood on | metrics on
```

`features` answers “what can this channel do?”.

`observatory` answers “how alive does it feel right now?”.

---

## Games

The playful commands are controlled by `+Games`.

### `duel`

Syntax:

```irc
m duel SomeNick
m duel stats
m duel top
```

Duel uses d20-style rolls. Recent builds fix streak tracking so the `Underdog` achievement can trigger correctly after a real losing streak followed by a win.

### `quotegame`

Syntax:

```irc
m quotegame
m quotegame stop
m quotegame top
```

The bot picks a quote and hides the author. Users answer with the nick.

Recent builds use a proactive 60-second timer:

- correct answer cancels the timer;
- `quotegame stop` cancels the timer;
- if nobody answers, the bot announces the answer automatically after 60 seconds;
- the older lazy timeout remains as a safety net.

### `horoscope`

Syntax:

```irc
m horoscope
m horoscope Te[u]K
```

Daily deterministic IRC horoscope. Same nick and date produce the same result.

### `compat`

Syntax:

```irc
m compat nick1 nick2
m affinity nick1 nick2
```

Compares IRC affinity between nicks using available channel signals.

---

## Mood

Syntax:

```irc
m mood
m ambiance
```

Analyzes recent activity to provide a lightweight channel mood/energy estimate.

This is intentionally playful and approximate. It should not be interpreted as a serious sentiment-analysis system.

---

## Suggested smoke tests

```irc
m achievements
m profil Te[u]K
m radar 7d
m dashboard
m leaderboard 7d
m chronos short
m features
m observatory
m mood
m quotegame
m quotegame stop
```

Watch logs for:

```text
Undefined subroutine
Wide character
Incorrect string value
SQL error
Use of uninitialized value
```
