# Public commands

This page documents the public commands available in the current Mediabot v3 development tree.

It is written for normal IRC users first. You should be able to use this page even if you do not operate the bot and do not know the database or server internals.

The example prefix is `!`. Replace it with your instance prefix if different.

Long command output is usually sent by private NOTICE to avoid flooding the channel.

---

## Help and discovery

Start here when you do not know the command name.

```irc
!help
!help commands
!help <category>
!help commands <category>
!help <command>
!help search <term>
!help level public
!commands
```

Examples:

```irc
!help general
!help factoids
!help stats
!help logs
!help convert
!help search quote
```

Notes:

- `!help` shows the welcome screen.
- `!help <category>` lists a category, unless the same word is also a real command. In that case the command wins. For example, `!help stats` shows help for the `stats` command, while `!help logs` routes to the stats/logs category.
- `!commands` is an alias for `!help commands`.
- `!help #channel` lists dynamic commands for a channel.

---

## Everyday commands for regular users

### Identity and access

```irc
!whoami
!auth
!access
!verify
```

Use these when you want to know what the bot thinks your identity/access level is.

### Basic runtime information

```irc
!version
!uptime
!date
!time
```

`!uptime` shows bot uptime, memory and load. `!version` reads the local `VERSION` file and may later add an asynchronous repository status if enabled.

---

## Channel activity and people

```irc
!seen SomeNick
!last SomeNick
!stats SomeNick
!top
!active 24h
!topsay
!heatmap SomeNick
!monthstats SomeNick
!streak SomeNick
!when SomeNick
!wordcount SomeNick
```

Examples:

```irc
!seen Teuk
!stats
!stats Teuk
!leaderboard msgs 7d
!milestone
```

Current `!seen` output is cleaned before display: IRC color/control codes are stripped and the last message is bounded. On active channels it can also add a 24-hour activity hint.

---

## Channel memory and nostalgia

### On this day

```irc
!onthisday
!otd
!onthisday 12-25
!otd 07-14
```

Shows what happened on the same calendar day in previous years. With an explicit date, use `MM-DD`, `MM/DD`, or `MM.DD`.

### Recap

```irc
!recap
!recap 30m
!recap 2h
!recap 2h ai
```

Summarizes what happened recently. AI mode depends on configuration.

### Milestones

```irc
!milestone
!milestones
```

Shows total public messages logged, the next round milestone, progress, ETA based on recent activity, and long-term average.

---

## Factoids: shared channel facts

Factoids are small shared facts stored per channel.

```irc
!learn coffee = black gold of the morning
!whatis coffee
?coffee
!factoid coffee
!factoids
!factoids top
!factoids cof*
!forget coffee
```

Behavior:

- `!learn` creates or updates a fact.
- `!whatis` recalls a fact and increments its hits.
- `?keyword` is a quiet shortcut. Unknown facts stay silent.
- `!factoid <keyword>` shows metadata: author, dates and recall count.
- `!factoids top` shows the most recalled facts.
- `!forget` can be used by the original author or a channel operator.

Feature flag: `+Factoids`.

---

## Quotes

```irc
!quote
!q
!quote SomeNick
!quote add this line deserves to be remembered
!quotecount
!quotecount SomeNick
!topquote
!topquote 10
!halloffame
```

`!topquote` ranks the most recalled quotes by `QUOTES.hits`.

On upgraded instances, apply the `20260710_quotes_hits.sql` migration or generate the schema migration plan with the drift tool before relying on the ranking.

---

## Karma

```irc
!karma SomeNick
!karma + SomeNick
!karma - SomeNick
!karmatop
!karmatop bottom 5
!karmahist SomeNick
!karmainfo SomeNick
!karmadiff SomeNick
!karmgraph SomeNick
!karmawatch SomeNick
```

Notes:

- Voting generally requires the target nick to be present on the channel.
- `karmawatch` toggles notifications for changes to a nick's karma.
- Historical views depend on `KARMA_LOG`.

---

## Reminders, tell and notes

```irc
!tell SomeNick Please check this later
!remind SomeNick please check this later
!remind ! SomeNick urgent message
!remind list
!remind show
!remind cancel 3
!remindsnooze 3 2h
!remindlist
```

`tell` messages are delivered when the nick joins or speaks on the channel.

Personal notes:

```irc
!note remember this command
!notes
!notes del 2
```

Notes are personal and in-memory; they may reset on restart depending on instance policy.

---

## Polls

```irc
!poll 60 Lunch? | pizza | sushi | salad
!poll 120 weighted Best day? | Friday:3 | Saturday:2 | Sunday:1
!vote 2
!unvote
!pollstatus
!pollresult
!pollextend 60
```

Master/admin-only poll commands may include `pollstop` and `pollvoters`.

---

## Calculators, units and small tools

```irc
!calc 2 * (3 + 4)
!calclast
!convert 100 km mi
!convert 100 c f
!convert 1 kg in lb
!roll 2d6
!flip
!choose tea | coffee | water
!8ball will this work?
!morse SOS
!leet hello world
!abbrev read the fine manual
```

`!convert` is offline and supports length, mass, temperature, volume, speed and data units.

---

## Games and playful social commands

These usually require `+Games`.

```irc
!duel SomeNick
!horoscope
!horo SomeNick
!compat NickA NickB
!affinity NickA NickB
!quotegame
!quotegame top
!quotegame stop
```

`!quotegame` uses stored quotes and has a proactive timer.

---

## URL and media helpers

When `+UrlTitle` and related feature flags are enabled, Mediabot can automatically catch pasted URLs and display compact details.

Supported examples in current development builds include:

```text
Apple Music: artist/type/year/tracks when available
X/Twitter: public post text and sometimes engagement stats
Facebook: public title/description, cleaned entities
Instagram: public Open Graph title when exposed
Spotify: track/artist/album/year/duration
Generic pages: page title when safe
```

Explicit media commands may include:

```irc
!yt never gonna give you up
!tmdb dune
!song
!listeners
```

Radio administration commands are documented separately in [Radio integration](Radio).

---

## AI commands

Depending on instance configuration:

```irc
!tellme explain this error
!ai summarize the last hour
!ai summary 2h
!ai models
!ai history
!ai reset
```

AI commands require configured API keys and may be disabled by channel or instance policy.

---

## Full public command reference

This table is generated from the current internal help metadata, with the `remind` syntax documented as intended.

| Command | Syntax | What it does |
| --- | --- | --- |
| `8ball` | `8ball <question>` | Ask the Magic 8-ball a yes/no question. |
| `abbrev` | `abbrev <text>` | Generate an acronym from the initials of each word. |
| `access` | `access [#channel]` | Show your access level on a channel. |
| `achievements` | `achievements [nick|list|all|top]` | Show achievements for yourself, a nick, the catalogue or the top unlocks. |
| `achievs` | `achievs [nick|list|all|top]` | Alias for achievements. |
| `active` | `active [period]` | List nicks active in the last N hours or days (e.g. 24h, 7d). |
| `affinity` | `affinity <nick1> [nick2]` | Alias for compat. |
| `ai` | `ai <prompt>` | Ask Claude. Subcommands: summary [periode] [N] [Nl] [public] [nick] (details: ai summary help), pin, relay, forget, models, stats, reset, history, ai persona. |
| `ambiance` | `ambiance` | Alias for mood. |
| `auth` | `auth` | Check or refresh your authentication status. |
| `birthdate` | `birthdate [nick]` | Display a stored user birthdate. |
| `birthday` | `birthday [nick]` | Display birthday information. |
| `calc` | `calc <expression>` | Evaluate a safe calculator expression. |
| `calclast` | `calclast [1-3]` | Show your most recent !calc results (session memory). |
| `capabilities` | `capabilities` | Alias for features. |
| `caps` | `caps` | Alias for features. |
| `chaninfo` | `chaninfo #channel` | Show information about a bot channel. |
| `chanlist` | `chanlist` | List channels known by the bot. |
| `channellist` | `channellist` | Alias for chanlist. |
| `channels` | `channels` | Alias for chanlist. |
| `chanstatlines` | `chanstatlines #channel` | Show channel line/statistics information. |
| `chanstats` | `chanstats` | Alias for dashboard. |
| `choose` | `choose <a> | <b>` | Random pick. Weight opt:N. Deduplicates (empty result → error). |
| `chrono` | `chrono [short|full]` | Alias for chronos. |
| `chronos` | `chronos [short|full]` | Show a compact or full narrative timeline of the current channel. |
| `colors` | `colors` | Display IRC color information. |
| `commands` | `commands` | Alias for help commands. |
| `compare` | `compare <nick1> <nick2>` | Compare message counts between two nicks on the channel. |
| `compat` | `compat <nick1> [nick2]` | Compare IRC affinity between two nicks. Gated by +Games. |
| `convert` | `convert <value> <from> <to>` | Convert units: length, mass, temperature, volume, speed, data (e.g. convert 100 km mi). |
| `cstat` | `cstat #channel` | Show channel statistics. |
| `dashboard` | `dashboard` | Show a compact dashboard for the current channel. |
| `date` | `date [timezone|user]` | Display the current date/time for a timezone or user. |
| `define` | `define <word>` | Look up a word definition from Wiktionary. |
| `duel` | `duel <nick>` | Challenge a present nick to a d20 duel. Gated by chanset +Games. |
| `f` | `f <player>` | Display Fortnite stats when configured. |
| `factoid` | `factoid <keyword>` | Show details of a fact: author, dates, recall count. |
| `factoids` | `factoids [pattern\|top]` | List channel facts (glob pattern), or 'top' for the most recalled. |
| `features` | `features` | Show active channel capabilities and important chansets. |
| `flip` | `flip` | Flip a coin (heads or tails). |
| `forget` | `forget <keyword>` | Delete a channel fact (author or channel op only). |
| `greet` | `greet [text]` | Show or set a greeting. |
| `halloffame` | `halloffame [n]` | Alias for topquote. |
| `heatmap` | `heatmap [nick]` | Show hourly activity chart as ASCII bars. |
| `help` | `help [#channel|command|docs|search <term>|level <level>]` | Show command lists, search internal help, or documentation pointers. |
| `horo` | `horo [nick]` | Alias for horoscope. |
| `horoscope` | `horoscope [nick]` | Show a deterministic daily IRC horoscope. Public use is gated by +Games. |
| `karma` | `karma [+/-/++/--] [nick]` | Show karma or vote: !karma + <nick> / !karma - <nick>. Requires nick on channel. |
| `karmadiff` | `karmadiff [nick]` | Show karma delta for nick in the last 24h. |
| `karmahist` | `karmahist [nick]` | Show the last 5 karma changes on the channel (optionally filtered by nick). |
| `karmainfo` | `karmainfo <nick>` | Detailed karma stats: received, given, top voter. |
| `karmatop` | `karmatop [n]` | Show the top N karma scores (default 5). Use 'karmatop bottom [n]' for lowest scores. |
| `karmawatch` | `karmawatch [nick]` | Watch a nick's karma. Get notified on any vote (max 5 watches). Toggle on/off. |
| `karmgraph` | `karmgraph [nick]` | ASCII sparkline of karma changes over the last 7 days. |
| `last` | `last <nick>` | Show the last message posted by a nick on this channel. |
| `lastcom` | `lastcom [nick]` | Show recent command usage. |
| `lb` | `lb [msgs|karma|trivia|duels|achievs] [24h|7d|30d]` | Alias for leaderboard. |
| `leaderboard` | `leaderboard [msgs|karma|trivia|duels|achievs] [24h|7d|30d]` | Show channel rankings, optionally limited to recent msgs/karma. |
| `learn` | `learn <keyword> = <value>` | Store a shared channel fact. Recall with whatis. |
| `leet` | `leet <text>` | Convert text to leetspeak. |
| `listeners` | `listeners` | Show Icecast listener counts. |
| `meteo` | `meteo [city]` | Alias for weather. |
| `milestone` | `milestone` | Show channel milestones: total messages, next round milestone, progress and ETA. Alias: milestones |
| `milestones` | `milestones` | Alias for milestone. |
| `monthstats` | `monthstats [nick]` | Show activity count per month for the last 12 months. |
| `mood` | `mood` | Read the channel mood: sentiment, energy, who's driving it, and today's peak hour. |
| `morse` | `morse <text>` | Encode text in Morse code. |
| `mp3` | `mp3 <query>` | Search or display MP3/radio related information. |
| `nextsong` | `nextsong` | Display next-song information when a scheduler is wired. |
| `nicklist` | `nicklist #channel` | List nicks currently known on a channel. |
| `note` | `note <msg>` | Save a note (max 200 chars, max 10). !notes to list/del/search/export. |
| `notes` | `notes [del <n>]` | List or delete personal notes. |
| `obs` | `obs` | Alias for observatory. |
| `observatory` | `observatory` | Show a compact live channel and bot status view. |
| `onthisday` | `onthisday [MM-DD]` | Resurface what happened on this channel on a calendar day (today, or a given MM-DD) in past years. Alias: otd |
| `otd` | `otd` | Alias for onthisday. |
| `play` | `play <query>` | Queue a cached/downloaded radio track via Liquidsoap. Master-only during rollout. |
| `poll` | `poll [secs] [weighted] <q> | opt1[:N] | opt2` | Start a poll. 'weighted' enables weighted options (opt:N). |
| `pollextend` | `pollextend <secs>` | Extend the current poll timer by N seconds (10-600). |
| `pollresult` | `pollresult` | Show current or last poll results. |
| `pollstatus` | `` | Show the current poll status without closing it. |
| `profil` | `profil [nick]` | Show a compact channel profile for a nick. |
| `profile` | `profile [nick]` | Alias for profil. |
| `q` | `q [nick|search]` | Display a quote. |
| `qg` | `qg [stop|top]` | Alias for quotegame. |
| `quote` | `quote [nick] | quote add <text> | quote count [nick]` | Quote alias: fetch by nick, add a quote, or count quotes. |
| `quotecount` | `quotecount [nick]` | Count quotes by author on the channel. |
| `quotegame` | `quotegame [stop|top]` | Guess who said a stored quote. Uses a proactive 60s timer. Gated by +Games. |
| `radar` | `radar [Nd]` | Show current or historical channel activity radar. |
| `radiocache` | `radiocache` | Show MP3 cache database/file consistency summary. Master-only. |
| `radiocacheprune` | `radiocacheprune [confirm]` | Dry-run or delete MP3 cache rows whose files are missing. Master-only. |
| `radiocheck` | `radiocheck` | Check local radio cache, yt-dlp, cookies, Liquidsoap, and Icecast configuration. Master-only. |
| `radiodlcancel` | `radiodlcancel` | Cancel the current non-blocking yt-dlp download. Master-only. |
| `radiodlstatus` | `radiodlstatus` | Show current non-blocking yt-dlp download status. Master-only. |
| `radioflush` | `radioflush` | Flush the Liquidsoap queue and skip. Master-only. |
| `radioimport` | `radioimport <absolute-mp3-path> [artist - title]` | Index a local MP3 file into the radio cache. Master-only. |
| `radioimportdir` | `radioimportdir [directory]` | Index all readable MP3 files from a local directory into the radio cache. Master-only. |
| `radiomounts` | `radiomounts` | List Icecast mounts. |
| `radiopush` | `radiopush <absolute-mp3-path>` | Push a local MP3 file into the Liquidsoap Mediabot queue. Master-only. |
| `radioqueue` | `radioqueue` | Show the Liquidsoap Mediabot request queue. Master-only. |
| `radioskip` | `radioskip` | Skip the current Liquidsoap queue item. Master-only. |
| `radiostatus` | `radiostatus` | Show Icecast status. |
| `recap` | `recap [30m\|2h] [ai]` | Summarize what you missed on this channel (stats, or AI summary with 'ai'). |
| `remind` | `remind [!] <nick> <msg>` | Set a reminder/tell. Subcommands: list, cancel <id>\|all, show. |
| `remindlist` | `` | List your pending reminders with remaining time and urgent flag. |
| `remindsnooze` | `remindsnooze <id> <delay>` | Snooze a reminder by 30m, 2h, 1d etc. |
| `resolve` | `resolve <host|ip>` | Resolve a hostname or IP address. |
| `rnick` | `rnick #channel` | Pick a random nick from a channel. |
| `roll` | `roll [NdN]` | Roll dice. Defaults to 1d6. Supports NdN format (e.g. 2d6, 1d20). |
| `searchcmd` | `searchcmd <keyword> [limit]` | Search dynamic PUBLIC_COMMANDS entries. |
| `seen` | `seen <nick>` | Show when a nick was last seen. |
| `showcmd` | `showcmd <command>` | Display a dynamic PUBLIC_COMMANDS command. |
| `showcommands` | `showcommands [#channel]` | List commands available for your level on a channel. |
| `slap` | `slap [nick]` | Slap a nick with a random object via CTCP ACTION. |
| `song` | `song` | Show the current Icecast song or stream title. |
| `spike` | `spike` | Show Spike memorial image. |
| `stats` | `stats [nick]` | Show channel/user statistics. |
| `streak` | `streak [nick]` | Show consecutive days of activity on the channel. |
| `tell` | `tell <nick> <msg>` | Leave a message for a nick, delivered when they next join or speak here. |
| `tellme` | `tellme <prompt>` | Ask the configured ChatGPT/OpenAI integration. |
| `timeline` | `timeline [short|full]` | Alias for chronos. |
| `tmdb` | `tmdb <movie or show>` | Search TMDB when configured. |
| `top` | `top [limit]` | Show top channel activity statistics. |
| `topquote` | `topquote [n]` | Channel hall of fame: the most-recalled quotes (default 5, max 10). Alias: halloffame |
| `topsay` | `topsay [#channel]` | Show top talkers. |
| `trivia` | `trivia [cat] [start N]` | Trivia. 'categories' to list. Named cats: science, history, music, film, tv... |
| `triviascore` | `triviascore` | Show trivia scores for the current channel session. |
| `triviatop` | `triviatop [n]` | Show top trivia scores from DB (hall of fame, max 15). |
| `unvote` | `unvote` | Cancel your vote in the current poll. |
| `uptime` | `uptime` | Show bot uptime. |
| `verify` | `verify` | Verify your authentication or account state. |
| `version` | `version` | Show bot version. |
| `vote` | `vote <n>` | Vote in the current poll. Shows live tally after each vote (U3). |
| `weather` | `weather [city]` | Display weather information. |
| `whatis` | `whatis <keyword>` | Recall a shared channel fact stored with learn. Shortcut: ?keyword |
| `when` | `when <nick>` | Show when a nick first appeared on the channel. |
| `whereis` | `whereis <nick>` | Locate a nick or channel when known. |
| `whoami` | `whoami` | Show who the bot thinks you are. |
| `whotalk` | `whotalk #channel` | Show channel talk statistics. |
| `whotalks` | `whotalks #channel` | Alias for whotalk. |
| `wordcount` | `wordcount [nick]` | Count distinct words spoken by a nick on the channel. |
| `xlogin` | `xlogin <account>` | Authenticate or check X login integration when configured. |
| `yomomma` | `yomomma` | Return a yomomma joke. |
| `yt` | `yt <query>` | Search YouTube when configured. |

---

## See also

- [Using Mediabot as a regular IRC user](Using-Mediabot)
- [Social features and community analytics](Social-features-and-community-analytics)
- [Private and admin commands](Private-and-admin-commands)
- [Command level index](Command-level-index)
- [Radio integration](Radio)
