# Public commands

Generated from the current Mediabot source tree.

> Note: this page has been manually updated for the 2026-06 social/community analytics work after the original generated table date.

- Project version: `3.2dev-20260523_014607`
- Generated: `2026-05-24 05:26:25`
- Source: `Mediabot/Mediabot.pm` internal help table

These commands are documented as `public` in the internal help table. Some of them may still depend on channel settings, API keys, network availability, or optional runtime features.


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

## Recent command updates — 2026-06

The generated table below may lag behind the current development tree. Recent command syntax additions include:

```text
active [today|yesterday|week|month|now|Nd|Nh]
ai models
ai summary [today|yesterday|week|last|Nd|Nh] [nick]
karmadiff [nick|all] [Nd|Nh]
karmahist [nick]        # uses KARMA_LOG when available, memory fallback otherwise
last <nick> [n]         # n = 1-5
trivia leaderboard [n]
trivia myscore [nick]
trivia reset [nick]
trivia [category] [easy|medium|hard]
wordcount [nick] [today|yesterday|week|Nd|Nh|all]

achievements [nick|list|all|top]
profil [nick]
radar [Nd]
dashboard
leaderboard [msgs|karma|trivia|duels|achievs] [24h|7d|30d]
chronos [short|full]
features / capabilities / caps
observatory / obs
mood
duel <nick>
horoscope [nick]
compat <nick1> [nick2]
quotegame [stop|top]
```

`wordcount all` may be slow on large channels. The bounded modes are preferred for routine use.

| Command | Syntax | Level | Description |
|---|---|---:|---|
| `8ball` | `8ball <question>` | `public` | Ask the Magic 8-ball a yes/no question. |
| `abbrev` | `abbrev <text>` | `public` | Generate an acronym from the initials of each word. |
| `access` | `access [#channel]` | `public` | Show your access level on a channel. |
| `active` | `active [today\|yesterday\|week\|month\|now\|Nd\|Nh]` | `public` | List active nicks for named calendar periods or rolling windows. `now` also reports present-but-silent nicks. |
| `achievements` | `achievements [nick\|list\|all\|top]` | `public` | Show achievements for yourself, a nick, the catalogue, or top unlocks. Public unlock announcements are controlled by `+AchievementAnnounce`. |
| `profil` | `profil [nick]` | `public` | Show a compact channel profile for a nick. Alias: `profile`. |
| `radar` | `radar [Nd]` | `public` | Show current or historical channel activity signals. |
| `dashboard` | `dashboard` | `public` | Show a compact channel dashboard. Alias: `chanstats`. |
| `leaderboard` | `leaderboard [msgs\|karma\|trivia\|duels\|achievs] [24h\|7d\|30d]` | `public` | Show channel rankings. Period filters apply to timestamped `msgs` and `karma`. Alias: `lb`. |
| `chronos` | `chronos [short\|full]` | `public` | Show a compact or full channel timeline. Aliases: `chrono`, `timeline`. |
| `features` | `features` | `public` | Send the requester a NOTICE with active channel capabilities and important chansets. Aliases: `capabilities`, `caps`. |
| `observatory` | `observatory` | `public` | Show a compact public live channel/bot status view. Alias: `obs`. |
| `mood` | `mood` | `public` | Read the current channel mood from recent activity. Alias: `ambiance`. |
| `duel` | `duel <nick>` | `public` | Challenge a present nick to a d20 duel. Controlled by `+Games`. |
| `horoscope` | `horoscope [nick]` | `public` | Show a deterministic daily IRC horoscope. Controlled by `+Games`. Alias: `horo`. |
| `compat` | `compat <nick1> [nick2]` | `public` | Compare IRC affinity between two nicks. Controlled by `+Games`. Alias: `affinity`. |
| `quotegame` | `quotegame [stop\|top]` | `public` | Guess who said a stored quote. Uses a proactive 60s timer. Controlled by `+Games`. Alias: `qg`. |
| `ai` | `ai <prompt> ; ai models ; ai summary [period] [nick]` | `public` | Ask Claude. Includes dynamic model listing, history, quota, pin/persona tools, and channel-log summaries. |
| `auth` | `auth` | `public` | Check or refresh your authentication status. |
| `birthdate` | `birthdate [nick]` | `public` | Display a stored user birthdate. |
| `birthday` | `birthday [nick]` | `public` | Display birthday information. |
| `calc` | `calc <expression>` | `public` | Evaluate a safe calculator expression. |
| `calclast` | `calclast` | `public` | Show your last !calc results (session memory). |
| `chaninfo` | `chaninfo #channel` | `public` | Show information about a bot channel. |
| `chanlist` | `chanlist` | `public` | List channels known by the bot. |
| `channellist` | `channellist` | `public` | Alias for chanlist. |
| `channels` | `channels` | `public` | Alias for chanlist. |
| `chanstatlines` | `chanstatlines #channel` | `public` | Show channel line/statistics information. |
| `choose` | `choose <a>\|<b>` | `public` | Random pick. Weight opt:N. Deduplicates (empty result → error). |
| `colors` | `colors` | `public` | Display IRC color information. |
| `compare` | `compare <nick1> <nick2>` | `public` | Compare message counts between two nicks on the channel. |
| `cstat` | `cstat #channel` | `public` | Show channel statistics. |
| `date` | `date [timezone\|user]` | `public` | Display the current date/time for a timezone or user. |
| `define` | `define <word>` | `public` | Look up a word definition from Wiktionary. |
| `f` | `f <player>` | `public` | Display Fortnite stats when configured. |
| `flip` | `flip` | `public` | Flip a coin (heads or tails). |
| `greet` | `greet [text]` | `public` | Show or set a greeting. |
| `heatmap` | `heatmap [nick]` | `public` | Show hourly activity chart as ASCII bars. |
| `help` | `help [#channel\|command\|docs\|search <term>\|level <level>]` | `public` | Show command lists, search internal help, or documentation pointers. |
| `karma` | `karma [nick] \| karma + <nick> \| karma - <nick>` | `public` | Show karma/rank or explicitly vote +1/-1 for a nick present on the channel. Automatic nick++/nick-- scanning is disabled to avoid false positives such as Notepad++. Subcommands: top, bottom, log, diff, graph [nick] (sparkline 7d). |
| `karmadiff` | `karmadiff [nick\|all] [Nd\|Nh]` | `public` | Show karma delta for one nick, or top movers with `all`, over a configurable period. |
| `karmahist` | `karmahist [nick]` | `public` | Show recent karma changes from `KARMA_LOG` when available, with memory fallback. |
| `karmainfo` | `karmainfo <nick>` | `public` | Detailed karma stats: received, given, top voter. |
| `karmatop` | `karmatop [n]` | `public` | Show the top N karma scores (default 5). Use 'karmatop bottom [n]' for lowest scores. |
| `karmawatch` | `karmawatch [nick]` | `public` | Watch a nick's karma. Get notified on any vote (max 5 watches). Toggle on/off. |
| `karmgraph` | `karmgraph [nick]` | `public` | ASCII sparkline of karma changes over the last 7 days. |
| `last` | `last <nick> [n]` | `public` | Show the last message(s) from a nick on this channel, up to 5. |
| `lastcom` | `lastcom [nick]` | `public` | Show recent command usage. |
| `leet` | `leet <text>` | `public` | Convert text to leetspeak. |
| `listeners` | `listeners` | `public` | Show Icecast listener counts. |
| `meteo` | `meteo [city]` | `public` | Alias for weather. |
| `monthstats` | `monthstats [nick]` | `public` | Show activity count per month for the last 12 months. |
| `morse` | `morse <text>` | `public` | Encode text in Morse code. |
| `mp3` | `mp3 <query>` | `public` | Search or display MP3/radio related information. |
| `nextsong` | `nextsong` | `public` | Display next-song information when a scheduler is wired. |
| `nicklist` | `nicklist #channel` | `public` | List nicks currently known on a channel. |
| `note` | `note <msg>` | `public` | Save a note (max 200 chars, max 10). !notes to list/del/search/export. |
| `notes` | `notes [del <n>]` | `public` | List or delete personal notes. |
| `poll` | `poll [secs] [weighted] <q>\|opt1[:N]\|opt2` | `public` | Start a poll. 'weighted' enables weighted options (opt:N). |
| `pollextend` | `pollextend <secs>` | `public` | Extend the current poll timer by N seconds (10-600). |
| `pollresult` | `pollresult` | `public` | Show current or last poll results. |
| `pollstatus` | `pollstatus` | `public` | Show the current poll status without closing it. |
| `q` | `q [nick\|search]` | `public` | Display a quote. |
| `quote` | `quote [nick]\|quote add <text>\|quote count [nick]` | `public` | Quote alias: fetch by nick, add a quote, or count quotes. |
| `quotecount` | `quotecount [nick]` | `public` | Count quotes by author on the channel. |
| `remind` | `remind [!] <nick> <msg>` | `public` | Set reminder. Subcommands: list, cancel <id>\|all, show. |
| `remindlist` | `remindlist` | `public` | List your pending reminders with remaining time and urgent flag. |
| `remindsnooze` | `remindsnooze <id> <delay>` | `public` | Snooze a reminder by 30m, 2h, 1d etc. |
| `resolve` | `resolve <host\|ip>` | `public` | Resolve a hostname or IP address. |
| `rnick` | `rnick #channel` | `public` | Pick a random nick from a channel. |
| `roll` | `roll [NdN]` | `public` | Roll dice. Defaults to 1d6. Supports NdN format (e.g. 2d6, 1d20). |
| `searchcmd` | `searchcmd <keyword> [limit]` | `public` | Search dynamic PUBLIC_COMMANDS entries. |
| `seen` | `seen <nick>` | `public` | Show when a nick was last seen. |
| `showcmd` | `showcmd <command>` | `public` | Display a dynamic PUBLIC_COMMANDS command. |
| `showcommands` | `showcommands [#channel]` | `public` | List commands available for your level on a channel. |
| `slap` | `slap [nick]` | `public` | Slap a nick with a random object via CTCP ACTION. |
| `song` | `song` | `public` | Show the current Icecast song or stream title. |
| `spike` | `spike` | `public` | Show Spike memorial image. |
| `stats` | `stats [nick]` | `public` | Show channel/user statistics. |
| `streak` | `streak [nick]` | `public` | Show consecutive days of activity on the channel. |
| `tellme` | `tellme <prompt>` | `public` | Ask the configured ChatGPT/OpenAI integration. |
| `tmdb` | `tmdb <movie or show>` | `public` | Search TMDB when configured. |
| `top` | `top [limit]` | `public` | Show top channel activity statistics. |
| `topsay` | `topsay [#channel]` | `public` | Show top talkers. |
| `trivia` | `trivia [category] [easy\|medium\|hard] ; trivia leaderboard [n] ; trivia myscore [nick] ; trivia reset [nick]` | `public` | Trivia game with difficulty tags, leaderboard, personal score, and reset helpers. |
| `triviascore` | `triviascore` | `public` | Show trivia scores for the current channel session. |
| `triviatop` | `triviatop [n]` | `public` | Show top trivia scores from DB (hall of fame, max 15). |
| `unvote` | `unvote` | `public` | Cancel your vote in the current poll. |
| `uptime` | `uptime` | `public` | Show bot uptime. |
| `verify` | `verify` | `public` | Verify your authentication or account state. |
| `version` | `version` | `public` | Show bot version. |
| `vote` | `vote <n>` | `public` | Vote in the current poll. Shows live tally after each vote (U3). |
| `weather` | `weather [city]` | `public` | Display weather information. |
| `when` | `when <nick>` | `public` | Show when a nick first appeared on the channel. |
| `whereis` | `whereis <nick>` | `public` | Locate a nick or channel when known. |
| `whoami` | `whoami` | `public` | Show who the bot thinks you are. |
| `whotalk` | `whotalk #channel` | `public` | Show channel talk statistics. |
| `whotalks` | `whotalks #channel` | `public` | Alias for whotalk. |
| `wordcount` | `wordcount [nick] [today\|yesterday\|week\|Nd\|Nh\|all]` | `public` | Count distinct words for a nick with optional period; `all` bypasses the 50k safety limit. |
| `xlogin` | `xlogin <account>` | `public` | Authenticate or check X login integration when configured. |
| `yomomma` | `yomomma` | `public` | Return a yomomma joke. |
| `yt` | `yt <query>` | `public` | Search YouTube when configured. |
