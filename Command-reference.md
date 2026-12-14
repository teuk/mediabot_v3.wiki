# Complete command reference

Reviewed against Mediabot **`3.6dev-20261006_084503`** (snapshot of 6 October 2026). This is the development-line reference; consult the tagged source for stable-release behaviour.

Examples use `!`; replace it with the configured trigger (`m`, `#`, etc.). See [notation, transport and permissions](Commands-start-here). Each entry names its registered IRC surfaces; a handler accepting a private context does not itself make a name callable by PM. Plugin and dynamic-command policy may add restrictions.

**Coverage: 249 names/aliases; 242 channel and 97 PM registrations.** Each name appears exactly once below. The parameter links include subcommands, defaults, ranges and side effects beyond the short built-in help.

[Identity, accounts and access](#identity-accounts-and-access) · [Channels and moderation](#channels-and-moderation) · [Bot operation, messages and timers](#bot-operation-messages-and-timers) · [Dynamic commands and responders](#dynamic-commands-and-responders) · [Quotes and automatic quotes](#quotes-and-automatic-quotes) · [News, RSS, VDM and DansTonChat](#news-rss-vdm-and-danstonchat) · [AI and Hailo](#ai-and-hailo) · [Statistics, profiles and channel history](#statistics-profiles-and-channel-history) · [Games, votes, karma and factoids](#games-votes-karma-and-factoids) · [Radio and media](#radio-and-media) · [Help, reminders and everyday tools](#help-reminders-and-everyday-tools)

## Identity, accounts and access

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `access` | `!access [#channel] <handle\|=nick>` | public | channel/PM | [Details](Commands-identity#access) |
| `addhost` | `!addhost <handle> <hostmask>` | Master+ | channel/PM | [Details](Commands-identity#addhost) |
| `adduser` | `!adduser <handle> [-n] <hostmask> [Owner\|Master\|Administrator\|User]` | Master+ | channel/PM | [Details](Commands-identity#adduser) |
| `auth` | `!auth <nick>` | Administrator+ | channel/PM | [Details](Commands-identity#auth) |
| `birthdate` | `!birthdate` | public | channel/PM | [Details](Commands-identity#birthdate) |
| `birthday` | `!birthday <handle>` | public | channel | [Details](Commands-identity#birthday) |
| `checkhost` | `!checkhost <hostmask>` | admin | channel/PM | [Details](Commands-identity#checkhost) |
| `checkhostchan` | `!checkhostchan [#channel] <hostname>` | admin | channel/PM | [Details](Commands-identity#checkhostchan) |
| `checknick` | `!checknick <nick>` | Master+ | channel/PM | [Details](Commands-identity#checknick) |
| `deluser` | `!deluser <handle>` | Master+ | channel/PM | [Details](Commands-identity#deluser) |
| `greet` | `!greet [#channel] [nick]` | public | channel/PM | [Details](Commands-identity#greet) |
| `ident` | `/msg BotNick ident <login> <password>` | private | PM | [Details](Commands-identity#ident) |
| `login` | `/msg BotNick login <user> <password>` | private | PM | [Details](Commands-identity#login) |
| `logout` | `/msg BotNick logout` | private | PM | [Details](Commands-identity#logout) |
| `modinfo` | `!modinfo [#channel] automode <handle> <OP\|VOICE\|NONE>` | Authenticated; Administrator+ or command-specific channel level | channel/PM | [Details](Commands-identity#modinfo) |
| `moduser` | `!moduser <handle> level <Owner\|Master\|Administrator\|User> [force]` | Administrator+ | channel/PM | [Details](Commands-identity#moduser) |
| `pass` | `/msg BotNick pass <newpass>` | private | PM | [Details](Commands-identity#pass) |
| `register` | `/msg BotNick register <owner> <password>` | private | PM | [Details](Commands-identity#register) |
| `useradd` | `!useradd <handle> [-n] <hostmask> [Owner\|Master\|Administrator\|User]` | Master+ | channel/PM | [Details](Commands-identity#useradd) |
| `userinfo` | `!userinfo <handle>` | Administrator+ | channel/PM | [Details](Commands-identity#userinfo) |
| `users` | `!users` | Master+ | channel/PM | [Details](Commands-identity#users) |
| `verify` | `!verify <nick>` | Administrator+ | channel/PM | [Details](Commands-identity#verify) |
| `whoami` | `!whoami` | public | channel/PM | [Details](Commands-identity#whoami) |
| `xlogin` | `!xlogin <account>` | public | channel | [Details](Commands-identity#xlogin) |

## Channels and moderation

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `add` | `!add #channel <nick> <level>` | Authenticated Administrator+ or channel 400+ | channel/PM | [Details](Commands-channels#add) |
| `addbadword` | `!addbadword #channel <word>` | Master+ | channel | [Details](Commands-channels#addbadword) |
| `addchan` | `!addchan <#channel> <handle>` | Administrator+ | channel/PM | [Details](Commands-channels#addchan) |
| `antifloodset` | `!antifloodset [#channel]` | Master+ | channel/PM | [Details](Commands-channels#antifloodset) |
| `ban` | `!ban [#channel] <nick\|mask> [duration] [level] [reason]` | Authenticated Administrator+ or channel 75+ | channel | [Details](Commands-channels#ban) |
| `bans` | `!bans [#channel]` | Authenticated Administrator+ or channel 75+ | channel | [Details](Commands-channels#bans) |
| `chaninfo` | `!chaninfo #channel` | public | channel/PM | [Details](Commands-channels#chaninfo) |
| `chanlist` | `!chanlist` | Master+ | channel/PM | [Details](Commands-channels#chanlist) |
| `channellist` | `!channellist` | Master+ | channel/PM | [Details](Commands-channels#channellist) |
| `channels` | `!channels` | Master+ | channel/PM | [Details](Commands-channels#channels) |
| `chanset` | `!chanset [#channel] <+Capability\|-Capability>` | Authenticated Administrator+ or channel 450+ | channel/PM | [Details](Commands-channels#chanset) |
| `del` | `!del #channel <nick>` | Authenticated Administrator+ or channel 400+ | channel/PM | [Details](Commands-channels#del) |
| `deop` | `!deop [#channel] [nick]` | Authenticated Administrator+ or channel 100+ | channel/PM | [Details](Commands-channels#deop) |
| `devoice` | `!devoice [#channel] [nick]` | Authenticated Administrator+ or channel 25+ | channel/PM | [Details](Commands-channels#devoice) |
| `ignore` | `!ignore [#channel] <hostmask>` | Administrator+ | channel/PM | [Details](Commands-channels#ignore) |
| `ignores` | `!ignores` | admin | channel/PM | [Details](Commands-channels#ignores) |
| `invite` | `!invite [#channel] [nick]` | Authenticated Administrator+ or channel 100+ | channel/PM | [Details](Commands-channels#invite) |
| `join` | `!join #channel` | Authenticated Administrator+ or channel 450+ | channel/PM | [Details](Commands-channels#join) |
| `kb` | `!kb [#channel] <nick\|mask> [duration] [level] [reason]` | Authenticated Administrator+ or channel 75+ | channel | [Details](Commands-channels#kb) |
| `kick` | `!kick [#channel] <nick> [reason]` | Authenticated Administrator+ or channel 50+ | channel/PM | [Details](Commands-channels#kick) |
| `kickban` | `!kickban [#channel] <nick\|mask> [duration] [level] [reason]` | Authenticated Administrator+ or channel 75+ | channel | [Details](Commands-channels#kickban) |
| `nicklist` | `!nicklist #channel` | Administrator+ | channel/PM | [Details](Commands-channels#nicklist) |
| `op` | `!op [#channel] [nick]` | Authenticated Administrator+ or channel 100+ | channel/PM | [Details](Commands-channels#op) |
| `part` | `!part #channel [reason]` | Authenticated Administrator+ or channel 500+ | channel/PM | [Details](Commands-channels#part) |
| `purge` | `!purge #channel` | Administrator+ | channel/PM | [Details](Commands-channels#purge) |
| `rembadword` | `!rembadword #channel <word>` | Master+ | channel | [Details](Commands-channels#rembadword) |
| `rnick` | `!rnick #channel` | Administrator+ | channel/PM | [Details](Commands-channels#rnick) |
| `tmdblangset` | `!tmdblangset [#channel] <language>` | channel admin | channel | [Details](Commands-channels#tmdblangset) |
| `topic` | `/msg BotNick topic #channel <topic>` | Authenticated Administrator+ or channel 50+ | PM | [Details](Commands-channels#topic) |
| `unban` | `!unban [#channel] <id\|mask>` | Authenticated Administrator+ or channel 75+; ban-level check | channel | [Details](Commands-channels#unban) |
| `unignore` | `!unignore [#channel] <hostmask>` | Administrator+ | channel/PM | [Details](Commands-channels#unignore) |
| `voice` | `!voice [#channel] [nick]` | Authenticated Administrator+ or channel 25+ | channel/PM | [Details](Commands-channels#voice) |

## Bot operation, messages and timers

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `act` | `!act #channel <text>` | Administrator+ | channel/PM | [Details](Commands-runtime#act) |
| `addtimer` | `!addtimer <name> <seconds> <raw IRC command>` | Owner | channel/PM | [Details](Commands-runtime#addtimer) |
| `alias` | `!alias <alias> <command>` | Owner | channel | [Details](Commands-runtime#alias) |
| `debug` | `!debug [0..5]` | Owner | channel/PM | [Details](Commands-runtime#debug) |
| `die` | `!die [reason]` | Master+ | channel/PM | [Details](Commands-runtime#die) |
| `dump` | `/msg BotNick dump <raw IRC command>` | Owner | PM | [Details](Commands-runtime#dump) |
| `echo` | `!echo <text>` | Public (legacy help says admin) | channel/PM | [Details](Commands-runtime#echo) |
| `exec` | `!exec <command>` | Owner | channel | [Details](Commands-runtime#exec) |
| `lastcom` | `!lastcom [count]` | Master+ | channel/PM | [Details](Commands-runtime#lastcom) |
| `msg` | `!msg <nick\|#channel> <text>` | Administrator+ | channel/PM | [Details](Commands-runtime#msg) |
| `nick` | `!nick <newnick>` | Owner | channel/PM | [Details](Commands-runtime#nick) |
| `rehash` | `!rehash` | Master+ | channel/PM | [Details](Commands-runtime#rehash) |
| `remtimer` | `!remtimer <name>` | Owner | channel/PM | [Details](Commands-runtime#remtimer) |
| `say` | `!say #channel <text>` | Administrator+ | channel/PM | [Details](Commands-runtime#say) |
| `status` | `!status` | Master+ | channel/PM | [Details](Commands-runtime#status) |
| `timers` | `!timers` | Owner | channel/PM | [Details](Commands-runtime#timers) |
| `update` | `!update [check\|status\|now]` | Master+ | channel/PM | [Details](Commands-runtime#update) |

## Dynamic commands and responders

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `addcatcmd` | `!addcatcmd <category>` | Administrator+ | channel/PM | [Details](Commands-custom#addcatcmd) |
| `addcmd` | `!addcmd <command> <message\|action> <category> <text>` | Administrator+ | channel/PM | [Details](Commands-custom#addcmd) |
| `addresponder` | `!addresponder [#channel] <chance> <trigger> \| <answer>` | Master+ | channel | [Details](Commands-custom#addresponder) |
| `chcatcmd` | `!chcatcmd <new_category> <command>` | Administrator+ | channel/PM | [Details](Commands-custom#chcatcmd) |
| `chowncmd` | `!chowncmd <command> <username>` | Master+ | channel/PM | [Details](Commands-custom#chowncmd) |
| `cmdvars` | `!cmdvars` | public | channel/PM | [Details](Commands-custom#cmdvars) |
| `countcmd` | `!countcmd` | Public read (legacy help says authorized) | channel/PM | [Details](Commands-custom#countcmd) |
| `delresponder` | `!delresponder [#channel] <trigger...>` | Master+ | channel | [Details](Commands-custom#delresponder) |
| `holdcmd` | `!holdcmd <command> [on\|off\|toggle]` | Administrator+ | channel/PM | [Details](Commands-custom#holdcmd) |
| `lastcmd` | `!lastcmd` | Public read (legacy help says authorized) | channel/PM | [Details](Commands-custom#lastcmd) |
| `modcmd` | `!modcmd <command> <message\|action> <category> <text>` | Administrator+ and owner of command, or Master+ | channel/PM | [Details](Commands-custom#modcmd) |
| `mvcmd` | `!mvcmd <old> <new>` | Master+ | channel/PM | [Details](Commands-custom#mvcmd) |
| `owncmd` | `!owncmd` | Public read (legacy help says authorized) | channel/PM | [Details](Commands-custom#owncmd) |
| `popcmd` | `!popcmd <handle>` | Public read (legacy help says authorized) | channel/PM | [Details](Commands-custom#popcmd) |
| `remcmd` | `!remcmd <command>` | Administrator+ and owner of command, or Master+ | channel/PM | [Details](Commands-custom#remcmd) |
| `searchcmd` | `!searchcmd <text...> [limit]` | public | channel/PM | [Details](Commands-custom#searchcmd) |
| `showcmd` | `!showcmd <command>` | public | channel/PM | [Details](Commands-custom#showcmd) |
| `showcommands` | `!showcommands [#channel]` | public | channel/PM | [Details](Commands-custom#showcommands) |
| `testcmd` | `!testcmd <command> [arguments]` | Administrator+ | channel/PM | [Details](Commands-custom#testcmd) |
| `topcmd` | `!topcmd` | Public read (legacy help says authorized) | channel/PM | [Details](Commands-custom#topcmd) |

## Quotes and automatic quotes

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `halloffame` | `!halloffame [n]` | public | channel | [Details](Commands-quotes#halloffame) |
| `q` | `!q help` | Public reads/add; authenticated deletion with ownership/channel checks | channel | [Details](Commands-quotes#q) |
| `quote` | `!quote <nick>` | public | channel | [Details](Commands-quotes#quote) |
| `quotecount` | `!quotecount [nick]` | public | channel | [Details](Commands-quotes#quotecount) |
| `randomquote` | `!randomquote [#channel]` | Authenticated Administrator+ or target channel 450+ | channel/PM | [Details](Commands-quotes#randomquote) |
| `topquote` | `!topquote [n]` | public | channel | [Details](Commands-quotes#topquote) |

## News, RSS, VDM and DansTonChat

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `actu` | `!actu [topic...] [en\|fr\|es]` | public | channel | [Details](Commands-news-and-rss#actu) |
| `actualite` | `!actualite [topic...] [en\|fr\|es]` | public | channel | [Details](Commands-news-and-rss#actualite) |
| `actualites` | `!actualites [topic...] [en\|fr\|es]` | public | channel | [Details](Commands-news-and-rss#actualites) |
| `bashfr` | `!bashfr` | public | channel | [Details](Commands-news-and-rss#bashfr) |
| `dtc` | `!dtc` | public | channel | [Details](Commands-news-and-rss#dtc) |
| `news` | `!news [topic...] [en\|fr\|es]` | public | channel | [Details](Commands-news-and-rss#news) |
| `rss` | `!rss [help\|syntax]` | List/info public; fetch previews User+; changes and limit status Administrator+ or channel 400+ | channel | [Details](Commands-news-and-rss#rss) |
| `vdm` | `!vdm [id]` | public | channel | [Details](Commands-news-and-rss#vdm) |

## AI and Hailo

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `ai` | `!ai <prompt...>` | Master+ | channel/PM | [Details](Commands-ai#ai) |
| `chatgpt` | `!chatgpt <prompt>` | public | channel | [Details](Commands-ai#chatgpt) |
| `claude` | `!claude <prompt...>` | Master+ | channel/PM | [Details](Commands-ai#claude) |
| `gemini` | `!gemini <prompt>` | public | channel | [Details](Commands-ai#gemini) |
| `hailo` | `!hailo help` | Master+; savebrain Owner | channel | [Details](Commands-ai#hailo) |
| `hailo_chatter` | `!hailo_chatter [#channel] [0..100]` | Master+ | channel | [Details](Commands-ai#hailo_chatter) |
| `hailo_ignore` | `!hailo_ignore <nick>` | Master+ | channel | [Details](Commands-ai#hailo_ignore) |
| `hailo_status` | `!hailo_status [#channel]` | Master+ | channel | [Details](Commands-ai#hailo_status) |
| `hailo_unignore` | `!hailo_unignore <nick>` | Master+ | channel | [Details](Commands-ai#hailo_unignore) |
| `openai` | `!openai [status\|config\|help\|defaults\|profiles]` | Owner | channel | [Details](Commands-ai#openai) |
| `recap` | `!recap [<N>m\|<N>h] [ai] [en\|fr\|es\|lang=fr]` | public | channel | [Details](Commands-ai#recap) |
| `tellme` | `!tellme <prompt>` | public | channel | [Details](Commands-ai#tellme) |

## Statistics, profiles and channel history

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `achievements` | `!achievements [nick\|list\|all\|top\|progress [nick]]` | public | channel | [Details](Commands-statistics#achievements) |
| `achievs` | `!achievs [nick\|list\|all\|top\|progress [nick]]` | public | channel | [Details](Commands-statistics#achievs) |
| `active` | `!active [today\|yesterday\|week\|month\|now\|<N>d\|<N>h]` | public | channel | [Details](Commands-statistics#active) |
| `ambiance` | `!ambiance` | public | channel | [Details](Commands-statistics#ambiance) |
| `awards` | `!awards [7d\|30d]` | public | channel | [Details](Commands-statistics#awards) |
| `capabilities` | `!capabilities` | public | channel | [Details](Commands-statistics#capabilities) |
| `caps` | `!caps` | public | channel | [Details](Commands-statistics#caps) |
| `chanstatlines` | `!chanstatlines #channel` | Administrator+ | channel/PM | [Details](Commands-statistics#chanstatlines) |
| `chanstats` | `!chanstats` | public | channel | [Details](Commands-statistics#chanstats) |
| `chrono` | `!chrono [short\|brief\|full]` | public | channel | [Details](Commands-statistics#chrono) |
| `chronos` | `!chronos [short\|brief\|full]` | public | channel | [Details](Commands-statistics#chronos) |
| `compare` | `!compare <nick1> <nick2> [<N>d\|<N>w\|<N>m\|<N>y\|all]` | public | channel | [Details](Commands-statistics#compare) |
| `cstat` | `!cstat #channel` | Administrator+ | channel/PM | [Details](Commands-statistics#cstat) |
| `dashboard` | `!dashboard` | public | channel | [Details](Commands-statistics#dashboard) |
| `features` | `!features` | public | channel | [Details](Commands-statistics#features) |
| `heatmap` | `!heatmap [nick]` | public | channel | [Details](Commands-statistics#heatmap) |
| `last` | `!last <nick> [1..5]` | public | channel | [Details](Commands-statistics#last) |
| `lb` | `!lb [msgs\|karma\|trivia\|duels\|achievs] [<N>h\|<N>d\|<N>w] [full\|long\|compact\|short]` | Administrator+ | channel | [Details](Commands-statistics#lb) |
| `leaderboard` | `!leaderboard [msgs\|karma\|trivia\|duels\|achievs] [<N>h\|<N>d\|<N>w] [full\|long\|compact\|short]` | Administrator+ | channel | [Details](Commands-statistics#leaderboard) |
| `memory` | `!memory` | public | channel | [Details](Commands-statistics#memory) |
| `milestone` | `!milestone` | public | channel | [Details](Commands-statistics#milestone) |
| `milestones` | `!milestones` | public | channel | [Details](Commands-statistics#milestones) |
| `monthstats` | `!monthstats [nick]` | public | channel | [Details](Commands-statistics#monthstats) |
| `mood` | `!mood` | public | channel | [Details](Commands-statistics#mood) |
| `obs` | `!obs` | public | channel | [Details](Commands-statistics#obs) |
| `observatory` | `!observatory` | public | channel | [Details](Commands-statistics#observatory) |
| `onthisday` | `!onthisday [MM-DD\|MM/DD\|MM.DD]` | public | channel | [Details](Commands-statistics#onthisday) |
| `otd` | `!otd [MM-DD\|MM/DD\|MM.DD]` | public | channel | [Details](Commands-statistics#otd) |
| `profil` | `!profil [nick]` | public | channel | [Details](Commands-statistics#profil) |
| `profile` | `!profile [nick]` | public | channel | [Details](Commands-statistics#profile) |
| `radar` | `!radar [Nd]` | public | channel | [Details](Commands-statistics#radar) |
| `seen` | `!seen <nick\|wildcard> [#channel]` | public | channel | [Details](Commands-statistics#seen) |
| `stats` | `!stats [nick]` | public | channel | [Details](Commands-statistics#stats) |
| `streak` | `!streak [nick]` | public | channel | [Details](Commands-statistics#streak) |
| `timeline` | `!timeline [short\|brief\|full]` | public | channel | [Details](Commands-statistics#timeline) |
| `top` | `!top [1..10] [bots\|nobots] [today\|yesterday\|week\|<N>d\|<N>h]` | public | channel | [Details](Commands-statistics#top) |
| `topsay` | `!topsay [#channel] <nick>` | Administrator+ | channel/PM | [Details](Commands-statistics#topsay) |
| `when` | `!when <nick>` | public | channel | [Details](Commands-statistics#when) |
| `whereis` | `!whereis <nick>` | public | channel | [Details](Commands-statistics#whereis) |
| `whotalk` | `!whotalk #channel` | Administrator+ | channel/PM | [Details](Commands-statistics#whotalk) |
| `whotalks` | `!whotalks #channel` | Administrator+ | channel/PM | [Details](Commands-statistics#whotalks) |
| `wordcount` | `!wordcount [nick]` | public | channel | [Details](Commands-statistics#wordcount) |
| `yearbook` | `!yearbook [YYYY]` | public | channel | [Details](Commands-statistics#yearbook) |

## Games, votes, karma and factoids

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `8ball` | `!8ball <question>` | public | channel | [Details](Commands-games#8ball) |
| `affinity` | `!affinity <nick1> [nick2]` | public | channel | [Details](Commands-games#affinity) |
| `choose` | `!choose <option[:weight]> \| <option[:weight]> [\| ...]` | public | channel | [Details](Commands-games#choose) |
| `compat` | `!compat <nick1> [nick2]` | public | channel | [Details](Commands-games#compat) |
| `duel` | `!duel <nick>` | public | channel | [Details](Commands-games#duel) |
| `factoid` | `!factoid <keyword>` | public | channel | [Details](Commands-games#factoid) |
| `factoids` | `!factoids [pattern\|top]` | public | channel | [Details](Commands-games#factoids) |
| `flip` | `!flip` | public | channel | [Details](Commands-games#flip) |
| `forget` | `!forget <keyword>` | public | channel | [Details](Commands-games#forget) |
| `horo` | `!horo [nick\|signe]` | public | channel | [Details](Commands-games#horo) |
| `horoscope` | `!horoscope [nick\|signe]` | public | channel | [Details](Commands-games#horoscope) |
| `karma` | `!karma [nick]` | public | channel | [Details](Commands-games#karma) |
| `karmadiff` | `!karmadiff [nick]` | public | channel | [Details](Commands-games#karmadiff) |
| `karmahist` | `!karmahist [nick]` | public | channel | [Details](Commands-games#karmahist) |
| `karmainfo` | `!karmainfo <nick>` | public | channel | [Details](Commands-games#karmainfo) |
| `karmareset` | `!karmareset <nick>` | Master+ | channel | [Details](Commands-games#karmareset) |
| `karmatop` | `!karmatop [bottom] [1..10]` | public | channel | [Details](Commands-games#karmatop) |
| `karmawatch` | `!karmawatch [nick]` | public | channel | [Details](Commands-games#karmawatch) |
| `karmgraph` | `!karmgraph [nick]` | public | channel | [Details](Commands-games#karmgraph) |
| `learn` | `!learn <keyword> = <value>` | public | channel | [Details](Commands-games#learn) |
| `poll` | `!poll [weighted] [10..3600] <question> \| <option[:weight]> \| <option[:weight]> [\| ...]` | Master+ | channel | [Details](Commands-games#poll) |
| `pollextend` | `!pollextend <secs>` | public | channel | [Details](Commands-games#pollextend) |
| `pollresult` | `!pollresult` | public | channel | [Details](Commands-games#pollresult) |
| `pollstatus` | `!pollstatus` | public | channel | [Details](Commands-games#pollstatus) |
| `pollstop` | `!pollstop` | Master+ | channel | [Details](Commands-games#pollstop) |
| `pollvoters` | `!pollvoters` | Master+ | channel | [Details](Commands-games#pollvoters) |
| `qg` | `!qg [stop\|top]` | public | channel | [Details](Commands-games#qg) |
| `quotegame` | `!quotegame [stop\|top]` | public | channel | [Details](Commands-games#quotegame) |
| `roll` | `!roll [<N>d<S>\|<sides>] [<signed modifier>] [adv\|advantage\|dis\|disadvantage]` | public | channel | [Details](Commands-games#roll) |
| `slap` | `!slap [nick]` | public | channel | [Details](Commands-games#slap) |
| `trivia` | `!trivia [category] [easy\|medium\|hard]` | Public play/read; reset privileged | channel | [Details](Commands-games#trivia) |
| `triviareset` | `!triviareset <nick>` | Master+ | channel | [Details](Commands-games#triviareset) |
| `triviascore` | `!triviascore` | public | channel | [Details](Commands-games#triviascore) |
| `triviastop` | `!triviastop` | Master+ | channel | [Details](Commands-games#triviastop) |
| `triviatop` | `!triviatop [n]` | public | channel | [Details](Commands-games#triviatop) |
| `unvote` | `!unvote` | public | channel | [Details](Commands-games#unvote) |
| `vote` | `!vote <n>` | public | channel | [Details](Commands-games#vote) |
| `whatis` | `!whatis <keyword>` | public | channel | [Details](Commands-games#whatis) |

## Radio and media

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `deltrack` | `!deltrack <id_mp3>` | Master+ on +Radio | channel | [Details](Commands-radio#deltrack) |
| `listeners` | `!listeners` | public | channel | [Details](Commands-radio#listeners) |
| `mp3` | `!mp3 <query>` | public | channel | [Details](Commands-radio#mp3) |
| `nextsong` | `!nextsong` | Administrator+ on +Radio | channel | [Details](Commands-radio#nextsong) |
| `play` | `!play <artist title or YouTube URL>` | Public on +Radio; Master+ local/PM control | channel/PM | [Details](Commands-radio#play) |
| `queue` | `!queue` | Public on +Radio; Master+ local control | channel | [Details](Commands-radio#queue) |
| `radiocache` | `!radiocache` | Master+ | channel | [Details](Commands-radio#radiocache) |
| `radiocacheprune` | `!radiocacheprune [confirm]` | Master+ | channel | [Details](Commands-radio#radiocacheprune) |
| `radiocheck` | `!radiocheck` | Master+ | channel | [Details](Commands-radio#radiocheck) |
| `radiodlcancel` | `!radiodlcancel` | Master+ | channel | [Details](Commands-radio#radiodlcancel) |
| `radiodlstatus` | `!radiodlstatus` | Master+ | channel | [Details](Commands-radio#radiodlstatus) |
| `radioflush` | `!radioflush` | Master+ | channel/PM | [Details](Commands-radio#radioflush) |
| `radioimport` | `!radioimport <absolute-mp3-path> [artist - title]` | Master+ | channel/PM | [Details](Commands-radio#radioimport) |
| `radioimportdir` | `!radioimportdir [directory]` | Master+ | channel | [Details](Commands-radio#radioimportdir) |
| `radiomounts` | `!radiomounts` | Master+ | channel/PM | [Details](Commands-radio#radiomounts) |
| `radiopush` | `!radiopush <absolute-mp3-path>` | Master+ | channel/PM | [Details](Commands-radio#radiopush) |
| `radioqueue` | `!radioqueue` | Public on +Radio; Master+ local/PM control | channel/PM | [Details](Commands-radio#radioqueue) |
| `radioskip` | `!radioskip` | Master+ | channel/PM | [Details](Commands-radio#radioskip) |
| `radiostatus` | `!radiostatus` | Master+ | channel/PM | [Details](Commands-radio#radiostatus) |
| `rplay` | `!rplay <artist or title>` | Public on +Radio | channel | [Details](Commands-radio#rplay) |
| `song` | `!song` | public | channel/PM | [Details](Commands-radio#song) |
| `yt` | `!yt <query...>` | public | channel | [Details](Commands-radio#yt) |

## Help, reminders and everyday tools

| Command | Main syntax | Access | IRC surfaces | Parameters |
| --- | --- | --- | --- | --- |
| `abbrev` | `!abbrev <text>` | public | channel | [Details](Commands-tools#abbrev) |
| `calc` | `!calc <expression>` | public | channel | [Details](Commands-tools#calc) |
| `calclast` | `!calclast [1-3]` | public | channel | [Details](Commands-tools#calclast) |
| `colors` | `!colors <text...>` | public | channel | [Details](Commands-tools#colors) |
| `commands` | `!commands` | public | channel/PM | [Details](Commands-tools#commands) |
| `convert` | `!convert <value> <source> [to/in/en/vers] <target>` | public | channel | [Units and currencies](Convert) · [Bases](Convert#bases) · [UTF-8](Convert#utf-8) |
| `date` | `!date [timezone\|handle\|fr\|moscow\|la\|dk\|me\|list]` | public | channel | [Details](Commands-tools#date) |
| `define` | `!define <word>` | public | channel | [Details](Commands-tools#define) |
| `f` | `!f <player>` | public | channel | [Details](Commands-tools#f) |
| `help` | `!help` | public | channel | [Details](Commands-tools#help) |
| `leet` | `!leet <text>` | public | channel | [Details](Commands-tools#leet) |
| `meteo` | `!meteo [city]` | public | channel | [Details](Commands-tools#meteo) |
| `morse` | `!morse <text>` | public | channel | [Details](Commands-tools#morse) |
| `note` | `!note <text...>` | public | channel | [Details](Commands-tools#note) |
| `notes` | `!notes` | public | channel | [Details](Commands-tools#notes) |
| `qlog` | `!qlog [-n <nick>] [#channel] <word1> [word2 ...]` | Administrator+ | channel | [Details](Commands-tools#qlog) |
| `remind` | `!remind [!] <nick> <message...>` | public | channel | [Details](Commands-tools#remind) |
| `remindlist` | `!remindlist` | public | channel | [Details](Commands-tools#remindlist) |
| `remindsnooze` | `!remindsnooze <id> <delay>` | public | channel | [Details](Commands-tools#remindsnooze) |
| `resolve` | `!resolve <host\|ip>` | public | channel | [Details](Commands-tools#resolve) |
| `spike` | `!spike` | public | channel | [Details](Commands-tools#spike) |
| `tell` | `!tell <nick> <msg>` | public | channel | [Details](Commands-tools#tell) |
| `tmdb` | `!tmdb <movie or show>` | public | channel | [Details](Commands-tools#tmdb) |
| `uptime` | `!uptime` | public | channel | [Details](Commands-tools#uptime) |
| `version` | `!version` | public | channel | [Details](Commands-tools#version) |
| `weather` | `!weather [city...]` | public | channel | [Details](Commands-tools#weather) |
| `yomomma` | `!yomomma` | public | channel | [Details](Commands-tools#yomomma) |

## Separate catalogues

[Partyline dot-commands](Commands-partyline), [dynamic templates](Commands-custom), [plugins and script bridge](Plugin-and-script-bridge) and [channel capabilities](Chansets) have their own references. They are not counted as additional built-in IRC names.

## General and messaging

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Identity and authentication

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Channels and access

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Moderation

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Dynamic commands and timers

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Statistics, logs and tools

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Social and channel memory

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Factoids

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Games and trivia

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Channel settings

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## AI and conversation

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Fun and quotes

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Administration and operations

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.

## Related pages

Continue with the [task navigation](Commands-start-here) and the complete name index above; detailed forms are organized by family.
