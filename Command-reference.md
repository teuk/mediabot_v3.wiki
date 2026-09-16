# Complete command reference

This page is the exhaustive catalog of built-in IRC commands in the supplied 3.6 development source. Categories follow the bot's help taxonomy where practical. All examples use the `!` prefix.

The access column combines built-in help metadata with explicit runtime gates visible in the command handlers. Subcommands, chansets, authentication, provider configuration and rollout policy can impose stricter conditions. Use `!help command`, `!whoami`, `!access #channel` and `!showcommands #channel` against the running instance for the final live decision.

Database-backed `PUBLIC_COMMANDS` are instance data and cannot be enumerated by static documentation; inspect them with `!showcommands #channel` and `!searchcmd term`.

## General and messaging

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!8ball` | `!8ball <question>` | Public | Ask the Magic 8-ball a yes/no question. |
| `!abbrev` | `!abbrev <text>` | Public | Generate an acronym from the initials of each word. |
| `!active` | `!active [period]` | Public | List nicks active in the last N hours or days (e.g. 24h, 7d). |
| `!actu` | `!actu [sujet] [en\|fr\|es]` | Public | Alias for actualites. |
| `!actualite` | `!actualite [sujet] [en\|fr\|es]` | Public | Alias for actualites (accented forms actualités/actualité work too). |
| `!bashfr` | `!bashfr [id\|search text]` | Public | Alias for dtc. |
| `!colors` | `!colors` | Public | Display IRC color information. |
| `!commands` | `!commands` | Public | Alias for help commands. |
| `!define` | `!define <word>` | Public | Look up a word definition from Wiktionary. |
| `!news` | `!news [sujet] [en\|fr\|es]` | Public | Alias for actualites. |
| `!note` | `!note <msg>` | Public | Save a note (max 200 chars, max 10). !notes to list/del/search/export. |
| `!notes` | `!notes [del <n>]` | Public | List or delete personal notes. |
| `!poll` | `!poll [secs] [weighted] <q> \| opt1[:N] \| opt2` | Public | Start a poll. 'weighted' enables weighted options (opt:N). |
| `!pollresult` | `!pollresult` | Public | Show current or last poll results. |
| `!pollstatus` | `!pollstatus` | Public | Show the current poll status without closing it. |
| `!remind` | `!remind [!] <nick> <msg>` | Public | Set reminder. Subcommands: list, cancel <id>\|all, show. |
| `!remindlist` | `!remindlist` | Public | List your pending reminders with remaining time and urgent flag. |
| `!remindsnooze` | `!remindsnooze <id> <delay>` | Public | Snooze a reminder by 30m, 2h, 1d etc. |
| `!spike` | `!spike` | Public | Show Spike memorial image. |
| `!tell` | `!tell <nick> <msg>` | Public | Leave a message for a nick, delivered when they next join or speak here. |
| `!tmdb` | `!tmdb <movie or show>` | Public | Search TMDB when configured. |
| `!unvote` | `!unvote` | Public | Cancel your vote in the current poll. |
| `!uptime` | `!uptime` | Public | Show bot uptime. |
| `!version` | `!version` | Public | Show bot version. |
| `!vote` | `!vote <n>` | Public | Vote in the current poll. Shows live tally after each vote (U3). |

## Identity and authentication

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!addhost` | `!addhost <nick> <hostmask>` | Master | Add a hostmask to a known user. |
| `!adduser` | `!adduser <handle> [-n] <hostmask> [level]` | Administrator | Create a bot user. |
| `!auth` | `!auth` | Public | Check or refresh your authentication status. |
| `!birthdate` | `!birthdate [nick]` | Public | Display a stored user birthdate. |
| `!checkhost` | `!checkhost <hostmask>` | Administrator | Search users matching a hostmask. |
| `!date` | `!date [timezone\|user]` | Public | Display the current date/time for a timezone or user. |
| `!deluser` | `!deluser <nick>` | Administrator | Delete a bot user. |
| `!ident` | `!ident <login> <password>` | Private message | Legacy/private authentication helper. |
| `!login` | `!login <user> <password>` | Private message | Authenticate with the bot. |
| `!logout` | `!logout` | Private message | Logout from the bot. |
| `!modinfo` | `!modinfo <nick>` | Administrator or channel 400+ | Show moderation information about a user. |
| `!moduser` | `!moduser <nick> <field> <value>` | Administrator | Modify a bot user. |
| `!pass` | `!pass <newpass>\|pass <oldpass> <newpass>` | Private message | Set first password, or change existing password with old password verification. |
| `!useradd` | `!useradd <handle> [-n] <hostmask> [level]` | Administrator | Legacy alias for adduser. |
| `!userinfo` | `!userinfo <nick>` | Administrator | Show information about a user. |
| `!verify` | `!verify` | Public | Verify your authentication or account state. |
| `!whoami` | `!whoami` | Public | Show who the bot thinks you are. |
| `!xlogin` | `!xlogin <account>` | Public | Authenticate or check X login integration when configured. |

## Channels and access

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!access` | `!access [#channel]` | Public | Show your access level on a channel. |
| `!act` | `!act #channel <text>` | Administrator | Send an IRC action to a channel through the bot. |
| `!add` | `!add #channel <nick> <level>` | Administrator or channel 400+ | Add or update a user access level on a channel. |
| `!addbadword` | `!addbadword #channel <word>` | Master | Add a badword filter entry for a channel. |
| `!addchan` | `!addchan #channel` | Master | Add a channel to the bot configuration. |
| `!ai` | `!ai <prompt>` | Public; privileged summary modes documented in help | Ask Claude. Subcommands: [#channel] summary (Administrator+; Master+ to publish another channel here) [periode] [N] [Nl] [public] [en\|fr\|es] [nick] (details: ai summary help), pin, relay, forget, models, stats, reset, history, ai persona. |
| `!alias` | `!alias <alias> <command>` | Owner | Create or manage IRC command aliases (alias list, alias del <alias>). |
| `!antifloodset` | `!antifloodset #channel <key> <value>` | Channel admin | Adjust anti-flood settings for a channel. |
| `!bans` | `!bans #channel` | Administrator or channel 75+ | List known bans for a channel. |
| `!chaninfo` | `!chaninfo #channel` | Public | Show information about a bot channel. |
| `!chanlist` | `!chanlist` | Public | List channels known by the bot. |
| `!channellist` | `!channellist` | Public | Alias for chanlist. |
| `!channels` | `!channels` | Public | Alias for chanlist. |
| `!chanstatlines` | `!chanstatlines #channel` | Public | Show channel line/statistics information. |
| `!checkhostchan` | `!checkhostchan #channel <hostmask>` | Administrator | Search channel users matching a hostmask. |
| `!compare` | `!compare <nick1> <nick2>` | Public | Compare message counts between two nicks on the channel. |
| `!cstat` | `!cstat #channel` | Public | Show channel statistics. |
| `!del` | `!del #channel <nick>` | Administrator or channel 400+ | Remove a user from channel access. |
| `!gemini` | `!gemini <prompt>` | Public | Ask Google Gemini. Requires the per-channel +Gemini chanset. |
| `!help` | `!help [#channel\|command\|docs\|search <term>\|level <level>]` | Public | Show command lists, search internal help, or documentation pointers. |
| `!join` | `!join #channel` | Administrator or channel 450+ | Make the bot join a channel. |
| `!karma` | `!karma [+/-/++/--] [nick]` | Public | Show karma or vote: !karma + <nick> / !karma - <nick>. Requires nick on channel. |
| `!karmahist` | `!karmahist [nick]` | Public | Show the last 5 karma changes on the channel (optionally filtered by nick). |
| `!karmareset` | `!karmareset <nick>` | Master | Reset a nick's karma to 0 on this channel. |
| `!kb` | `!kb #channel <nick> [reason]` | Administrator or channel 75+ | Alias for kickban. |
| `!last` | `!last <nick>` | Public | Show the last message posted by a nick on this channel. |
| `!msg` | `!msg <nick\|#channel> <text>` | Administrator | Send a message through the bot. |
| `!nicklist` | `!nicklist #channel` | Administrator | List nicks currently known on a channel. |
| `!op` | `!op #channel [nick]` | Administrator or channel 100+ | Give operator status on a channel. |
| `!openai` | `!openai help` | Owner | Show and change safe OpenAI/tellme runtime settings. |
| `!part` | `!part #channel [reason]` | Administrator or channel 500+ | Make the bot leave a channel. |
| `!purge` | `!purge #channel` | Administrator | Purge or reset channel runtime information. |
| `!qlog` | `!qlog #channel <query>` | Administrator | Search channel logs. |
| `!quotecount` | `!quotecount [nick]` | Public | Count quotes by author on the channel. |
| `!register` | `!register <owner> <password>` | Private message | Register the first owner account. |
| `!rembadword` | `!rembadword #channel <word>` | Master | Remove a badword filter entry. |
| `!rnick` | `!rnick #channel` | Administrator | Pick a random nick from a channel. |
| `!rss` | `!rss <list\|info\|add\|del\|set\|probe\|show> ...` | Read: public; changes: Administrator or channel 400+ | Native per-channel RSS/Atom feeds with automatic polling; first poll is silent. Changes require channel level 400+ or Administrator. |
| `!say` | `!say #channel <text>` | Owner | Send a channel message through the bot. |
| `!showcommands` | `!showcommands [#channel]` | Public | List commands available for your level on a channel. |
| `!stats` | `!stats [nick]` | Public | Show channel/user statistics. |
| `!streak` | `!streak [nick]` | Public | Show consecutive days of activity on the channel. |
| `!tmdblangset` | `!tmdblangset #channel <lang>` | Channel admin | Set TMDB language for a channel. |
| `!top` | `!top [limit]` | Public | Show top channel activity statistics. |
| `!topsay` | `!topsay [#channel]` | Administrator | Show top talkers. |
| `!vdm` | `!vdm` | Public | Post one VDM from the official feed when +VDM is enabled on the channel. |
| `!when` | `!when <nick>` | Public | Show when a nick first appeared on the channel. |
| `!whereis` | `!whereis <nick>` | Public | Locate a nick or channel when known. |
| `!whotalk` | `!whotalk #channel` | Public | Show channel talk statistics. |
| `!whotalks` | `!whotalks #channel` | Public | Alias for whotalk. |
| `!wordcount` | `!wordcount [nick]` | Public | Count distinct words spoken by a nick on the channel. |

## Moderation

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!actualites` | `!actualites [sujet] [en\|fr\|es]` | Public | Latest news on a topic (or today's headlines with no topic), searched then summarised in the channel language. |
| `!ban` | `!ban #channel <mask\|nick> [duration]` | Administrator or channel 75+ | Ban a mask or nick on a channel. |
| `!deop` | `!deop #channel [nick]` | Administrator or channel 100+ | Remove operator status on a channel. |
| `!devoice` | `!devoice #channel [nick]` | Administrator or channel 25+ | Remove voice status on a channel. |
| `!hailo_ignore` | `!hailo_ignore <nick>` | Administrator | Ignore a nick for Hailo learning or replies. |
| `!hailo_unignore` | `!hailo_unignore <nick>` | Administrator | Remove a nick from the Hailo ignore list. |
| `!ignore` | `!ignore <nick\|mask>` | Administrator | Add an ignore entry. |
| `!ignores` | `!ignores` | Administrator | List ignore entries. |
| `!invite` | `!invite #channel <nick>` | Administrator or channel 100+ | Invite a nick to a channel. |
| `!kick` | `!kick #channel <nick> [reason]` | Administrator or channel 50+ | Kick a user from a channel. |
| `!kickban` | `!kickban #channel <nick> [reason]` | Administrator or channel 75+ | Kick and ban a user from a channel. |
| `!topic` | `!topic #channel <topic>` | Administrator or channel 50+ | Change the topic of a channel. |
| `!unban` | `!unban #channel <mask\|id>` | Administrator or channel 75+ | Remove a ban from a channel. |
| `!unignore` | `!unignore <nick\|mask>` | Administrator | Remove an ignore entry. |
| `!voice` | `!voice #channel [nick]` | Administrator or channel 25+ | Give voice on a channel. |

## Dynamic commands and timers

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!addcatcmd` | `!addcatcmd <category>` | Dynamic-command maintainer | Create a PUBLIC_COMMANDS category. |
| `!addcmd` | `!addcmd <category> <command> <action>` | Dynamic-command maintainer | Create a dynamic command stored in PUBLIC_COMMANDS. |
| `!addresponder` | `!addresponder <trigger> <response>` | Administrator | Add an automatic responder. |
| `!addtimer` | `!addtimer <name> <seconds> <command>` | Administrator | Add a bot timer. |
| `!chcatcmd` | `!chcatcmd <command> <category>` | Dynamic-command maintainer | Move a dynamic command to another category. |
| `!chowncmd` | `!chowncmd <command> <nick>` | Dynamic-command maintainer | Change the owner of a dynamic PUBLIC_COMMANDS command. |
| `!countcmd` | `!countcmd` | Dynamic-command maintainer | Count dynamic PUBLIC_COMMANDS entries. |
| `!delresponder` | `!delresponder <trigger>` | Administrator | Remove an automatic responder. |
| `!holdcmd` | `!holdcmd <command> [on\|off]` | Dynamic-command maintainer | Put a dynamic command on hold or restore it. |
| `!lastcmd` | `!lastcmd [limit]` | Dynamic-command maintainer | Show recently used dynamic commands. |
| `!modcmd` | `!modcmd <command> <new action>` | Dynamic-command maintainer | Modify a dynamic PUBLIC_COMMANDS command. |
| `!mvcmd` | `!mvcmd <old> <new>` | Dynamic-command maintainer | Rename a dynamic PUBLIC_COMMANDS command. |
| `!owncmd` | `!owncmd [nick]` | Dynamic-command maintainer | List dynamic commands owned by a user. |
| `!pollextend` | `!pollextend <secs>` | Public | Extend the current poll timer by N seconds (10-600). |
| `!popcmd` | `!popcmd` | Dynamic-command maintainer | Show popular dynamic commands. |
| `!remcmd` | `!remcmd <command>` | Dynamic-command maintainer | Remove a dynamic PUBLIC_COMMANDS command. |
| `!remtimer` | `!remtimer <name>` | Owner | Remove a bot timer. |
| `!searchcmd` | `!searchcmd <keyword> [limit]` | Public | Search dynamic PUBLIC_COMMANDS entries. |
| `!showcmd` | `!showcmd <command>` | Public | Display a dynamic PUBLIC_COMMANDS command. |
| `!topcmd` | `!topcmd` | Dynamic-command maintainer | Show most used dynamic commands. |

## Radio and media

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!deltrack` | `!deltrack <id_mp3>` | Master | On +Radio, remove and block a central catalogue track. Existing playback is not interrupted. |
| `!listeners` | `!listeners` | Public | Show Icecast listener counts. |
| `!mp3` | `!mp3 <query>` | Public | Search or display MP3/radio related information. |
| `!nextsong` | `!nextsong` | Administrator | On +Radio, skip the current track and announce the new queue/global-playlist track. |
| `!play` | `!play <artist title or YouTube URL>` | Public on +Radio; Master otherwise | Request a track on a +Radio channel. Other uses remain Master-only. |
| `!queue` | `!queue` | Public on +Radio; Master otherwise | On +Radio, alias for the shared radioqueue with the same public/NOTICE budget. |
| `!radiocache` | `!radiocache` | Master | Show MP3 cache database/file consistency summary. Master-only. |
| `!radiocacheprune` | `!radiocacheprune [confirm]` | Master | Dry-run or delete MP3 cache rows whose files are missing. Master-only. |
| `!radiocheck` | `!radiocheck` | Master | Check local radio cache, yt-dlp, cookies, Liquidsoap, and Icecast configuration. Master-only. |
| `!radiodlcancel` | `!radiodlcancel` | Master | Cancel the current non-blocking yt-dlp download. Master-only. |
| `!radiodlstatus` | `!radiodlstatus` | Master | Show current non-blocking yt-dlp download status. Master-only. |
| `!radioflush` | `!radioflush` | Master | Flush the Liquidsoap queue and skip. Master-only. |
| `!radioimport` | `!radioimport <absolute-mp3-path> [artist - title]` | Master | Index a local MP3 file into the radio cache. Master-only. |
| `!radioimportdir` | `!radioimportdir [directory]` | Master | Index all readable MP3 files from a local directory into the radio cache. Master-only. |
| `!radiomounts` | `!radiomounts` | Public | List Icecast mounts. |
| `!radiopush` | `!radiopush <absolute-mp3-path>` | Master | Push a local MP3 file into the Liquidsoap Mediabot queue. Master-only. |
| `!radioqueue` | `!radioqueue` | Public on +Radio; Master otherwise | On +Radio, show current and three waiting tracks, with a bounded public/NOTICE budget. Outside +Radio, local Master-only control. |
| `!radioskip` | `!radioskip` | Master | Skip the current Liquidsoap queue item. Master-only. |
| `!radiostatus` | `!radiostatus` | Public | Show Icecast status. |
| `!rplay` | `!rplay <artist or title>` | Public on +Radio; Master otherwise | Request a random catalogue track on a +Radio channel. |
| `!song` | `!song` | Public | Show the current Icecast song or stream title. |
| `!yt` | `!yt <query>` | Public | Search YouTube when configured. |

## Statistics, logs and tools

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!calc` | `!calc <expression>` | Public | Evaluate a safe calculator expression. |
| `!calclast` | `!calclast [1-3]` | Public | Show your most recent !calc results (session memory). |
| `!convert` | `!convert <value> <from> <to>` | Public | Convert units: length, mass, temperature, volume, speed, data (e.g. convert 100 km mi). |
| `!f` | `!f <player>` | Public | Display Fortnite stats when configured. |
| `!heatmap` | `!heatmap [nick]` | Public | Show hourly activity chart as ASCII bars. |
| `!karmadiff` | `!karmadiff [nick]` | Public | Show karma delta for nick in the last 24h. |
| `!karmainfo` | `!karmainfo <nick>` | Public | Detailed karma stats: received, given, top voter. |
| `!karmatop` | `!karmatop [n]` | Public | Show the top N karma scores (default 5). Use 'karmatop bottom [n]' for lowest scores. |
| `!karmawatch` | `!karmawatch [nick]` | Public | Watch a nick's karma. Get notified on any vote (max 5 watches). Toggle on/off. |
| `!karmgraph` | `!karmgraph [nick]` | Public | ASCII sparkline of karma changes over the last 7 days. |
| `!lastcom` | `!lastcom [nick]` | Master | Show recent command usage. |
| `!leet` | `!leet <text>` | Public | Convert text to leetspeak. |
| `!meteo` | `!meteo [city]` | Public | Alias for weather. |
| `!milestone` | `!milestone` | Public | Show channel milestones: total messages, next round milestone, progress and ETA. Alias: milestones |
| `!milestones` | `!milestones` | Public | Alias for milestone. |
| `!monthstats` | `!monthstats [nick]` | Public | Show activity count per month for the last 12 months. |
| `!resolve` | `!resolve <host\|ip>` | Public | Resolve a hostname or IP address. |
| `!seen` | `!seen <nick>` | Public | Show when a nick was last seen. |
| `!weather` | `!weather [city]` | Public | Display weather information. |

## Social and channel memory

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!achievements` | `!achievements [nick\|list\|all\|top\|progress [nick]]` | Public | Show achievements for yourself, a nick, the catalogue, the top unlocks, or how close you are to the next ones. |
| `!achievs` | `!achievs [nick\|list\|all\|top\|progress [nick]]` | Public | Alias for achievements. |
| `!ambiance` | `!ambiance` | Public | Alias for mood. |
| `!awards` | `!awards [7d\|30d]` | Public | Celebrate recent channel roles across activity, karma, quotes and factoids. |
| `!capabilities` | `!capabilities` | Public | Alias for features. |
| `!caps` | `!caps` | Public | Alias for features. |
| `!chanstats` | `!chanstats` | Public | Alias for dashboard. |
| `!chrono` | `!chrono [short\|full]` | Public | Alias for chronos. |
| `!chronos` | `!chronos [short\|full]` | Public | Show a compact or full narrative timeline of the current channel. |
| `!dashboard` | `!dashboard` | Public | Show a compact dashboard for the current channel. |
| `!features` | `!features` | Public | Show active channel capabilities and important chansets. |
| `!lb` | `!lb [msgs\|karma\|trivia\|duels\|achievs] [24h\|7d\|30d] [full]` | Administrator | Alias for leaderboard. Administrator+. |
| `!leaderboard` | `!leaderboard [msgs\|karma\|trivia\|duels\|achievs] [24h\|7d\|30d] [full]` | Administrator | Show channel rankings, optionally limited to recent msgs/karma. Administrator+. |
| `!memory` | `!memory` | Public | Take a bounded random trip into this channel's history (older than 30 days). |
| `!mood` | `!mood` | Public | Read the channel mood: sentiment, energy, who's driving it, and today's peak hour. |
| `!obs` | `!obs` | Public | Alias for observatory. |
| `!observatory` | `!observatory` | Public | Show a compact live channel and bot status view. |
| `!onthisday` | `!onthisday [MM-DD]` | Public | Resurface what happened on this channel on a calendar day (today, or a given MM-DD) in past years. Alias: otd |
| `!otd` | `!otd` | Public | Alias for onthisday. |
| `!profil` | `!profil [nick]` | Public | Show a compact channel profile for a nick. |
| `!profile` | `!profile [nick]` | Public | Alias for profil. |
| `!radar` | `!radar [Nd]` | Public | Show current or historical channel activity radar. |
| `!recap` | `!recap [30m\|2h] [ai] [en\|fr\|es]` | Public | Summarize what you missed on this channel (stats, or AI summary with 'ai'; the AI summary follows the channel language unless forced). |
| `!timeline` | `!timeline [short\|full]` | Public | Alias for chronos. |
| `!yearbook` | `!yearbook [YYYY]` | Public | Revisit a channel year: activity, peaks, top voices, quotes and factoids. Defaults to the last completed year. |

## Factoids

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!factoid` | `!factoid <keyword>` | Public | Show details of a fact: author, dates, recall count. |
| `!factoids` | `!factoids [pattern\|top]` | Public | List channel facts (glob pattern), or 'top' for the most recalled. |
| `!forget` | `!forget <keyword>` | Fact author or channel operator | Delete a channel fact (author or channel op only). |
| `!learn` | `!learn <keyword> = <value>` | Public | Store a shared channel fact. Recall with whatis. |
| `!whatis` | `!whatis <keyword>` | Public | Recall a shared channel fact stored with learn. Shortcut: ?keyword |

## Games and trivia

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!affinity` | `!affinity <nick1> [nick2]` | Public | Alias for compat. |
| `!compat` | `!compat <nick1> [nick2]` | Public | Compare IRC affinity between two nicks. Gated by +Games. |
| `!duel` | `!duel <nick>` | Public | Challenge a present nick to a d20 duel. Gated by chanset +Games. |
| `!horo` | `!horo [nick\|signe]` | Public | Alias for horoscope. |
| `!horoscope` | `!horoscope [nick\|signe]` | Public | Show a deterministic daily IRC horoscope. Public use is gated by +Games. |
| `!qg` | `!qg [stop\|top]` | Public | Alias for quotegame. |
| `!quotegame` | `!quotegame [stop\|top]` | Public | Guess who said a stored quote. Uses a proactive 60s timer. Gated by +Games. |
| `!trivia` | `!trivia [cat] [start N]` | Public | Trivia. 'categories' to list. Named cats: science, history, music, film, tv... |
| `!triviareset` | `!triviareset <nick>` | Master | Reset a nick's trivia score in DB. |
| `!triviascore` | `!triviascore` | Public | Show trivia scores for the current channel session. |
| `!triviastop` | `!triviastop` | Master | Stop the active trivia game on this channel. |
| `!triviatop` | `!triviatop [n]` | Public | Show top trivia scores from DB (hall of fame, max 15). |

## Channel settings

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!chanset` | `!chanset #channel <setting> <value>` | Administrator or channel 450+ | Change a channel setting. |

## AI and conversation

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!hailo_chatter` | `!hailo_chatter [on\|off]` | Administrator | Control Hailo chatter behavior. |
| `!hailo_status` | `!hailo_status` | Administrator | Show Hailo status. |
| `!tellme` | `!tellme <prompt>` | Public | Ask the configured ChatGPT/OpenAI integration. |

## Fun and quotes

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!birthday` | `!birthday [nick]` | Public | Display birthday information. |
| `!choose` | `!choose <a> \| <b>` | Public | Random pick. Weight opt:N. Deduplicates (empty result → error). |
| `!dtc` | `!dtc [id\|search text]` | Public | Show a random, numbered, or searched DansTonChat quote when +DansTonChat is enabled. |
| `!flip` | `!flip` | Public | Flip a coin (heads or tails). |
| `!greet` | `!greet [text]` | Public | Show or set a greeting. |
| `!halloffame` | `!halloffame [n]` | Public | Alias for topquote. |
| `!morse` | `!morse <text>` | Public | Encode text in Morse code. |
| `!q` | `!q [nick\|search]` | Public | Display a quote. |
| `!quote` | `!quote [nick] \| quote add <text> \| quote count [nick]` | Public | Quote alias: fetch by nick, add a quote, or count quotes. |
| `!roll` | `!roll [NdN]` | Public | Roll dice. Defaults to 1d6. Supports NdN format (e.g. 2d6, 1d20). |
| `!slap` | `!slap [nick]` | Public | Slap a nick with a random object via CTCP ACTION. |
| `!topquote` | `!topquote [n]` | Public | Channel hall of fame: the most-recalled quotes (default 5, max 10). Alias: halloffame |
| `!yomomma` | `!yomomma` | Public | Return a yomomma joke. |

## Administration and operations

| Command | Syntax | Access | Description |
| --- | --- | --- | --- |
| `!checknick` | `!checknick <nick>` | Administrator | Search known hostmasks for a nick. |
| `!debug` | `!debug <level>` | Owner | Change or display debug verbosity. |
| `!die` | `!die [reason]` | Master | Ask the bot to quit. |
| `!dump` | `!dump` | Master | Dump internal debug information. |
| `!echo` | `!echo <text>` | Administrator | Echo text for debugging. |
| `!exec` | `!exec <command>` | Owner | Execute a shell command. Dangerous and admin-only. |
| `!nick` | `!nick <newnick>` | Administrator | Change the bot nickname. |
| `!pollstop` | `!pollstop` | Master | Close the active poll. |
| `!pollvoters` | `!pollvoters` | Master | Show who voted for what in the current poll. |
| `!rehash` | `!rehash` | Master | Reload bot configuration. |
| `!status` | `!status` | Administrator | Show bot runtime status. |
| `!timers` | `!timers` | Owner | List bot timers. |
| `!update` | `!update [check\|status\|now]` | Master | Check GitHub, show durable local updater status, or install a newer release with 'now'. Master+. |
| `!users` | `!users` | Administrator | List or count known users. |

## Related pages

- [Public commands](Public-commands) for task-oriented workflows
- [Private and admin commands](Private-and-admin-commands) for privileged operations
- [Access levels](Access-levels) for global and per-channel authorization
- [Chansets](Chansets) for per-channel feature gates
