# Statistics, profiles and channel history

Reviewed against Mediabot **`3.6dev-20261006_084503`** (snapshot of 6 October 2026). This is the development-line reference; consult the tagged source for stable-release behaviour.

Examples use `!`; replace it with the configured trigger (`m`, `#`, etc.). See [notation, transport and permissions](Commands-start-here). Each entry names its registered IRC surfaces; a handler accepting a private context does not itself make a name callable by PM. Plugin and dynamic-command policy may add restrictions.

## On this page

[`achievements`](#achievements) · [`achievs`](#achievs) · [`active`](#active) · [`ambiance`](#ambiance) · [`awards`](#awards) · [`capabilities`](#capabilities) · [`caps`](#caps) · [`chanstatlines`](#chanstatlines) · [`chanstats`](#chanstats) · [`chrono`](#chrono) · [`chronos`](#chronos) · [`compare`](#compare) · [`cstat`](#cstat) · [`dashboard`](#dashboard) · [`features`](#features) · [`heatmap`](#heatmap) · [`last`](#last) · [`lb`](#lb) · [`leaderboard`](#leaderboard) · [`memory`](#memory) · [`milestone`](#milestone) · [`milestones`](#milestones) · [`monthstats`](#monthstats) · [`mood`](#mood) · [`obs`](#obs) · [`observatory`](#observatory) · [`onthisday`](#onthisday) · [`otd`](#otd) · [`profil`](#profil) · [`profile`](#profile) · [`radar`](#radar) · [`seen`](#seen) · [`stats`](#stats) · [`streak`](#streak) · [`timeline`](#timeline) · [`top`](#top) · [`topsay`](#topsay) · [`when`](#when) · [`whereis`](#whereis) · [`whotalk`](#whotalk) · [`whotalks`](#whotalks) · [`wordcount`](#wordcount) · [`yearbook`](#yearbook)

## achievements

Show achievements for yourself, a nick, the catalogue, the top unlocks, or how close you are to the next ones.

**Access:** public. **IRC surfaces:** channel.

```irc
!achievements [nick|list|all|top|progress [nick]]
```

No argument shows caller; a nick selects that profile. `list`/`all` is the catalogue; `top` shows unlock ranking; `progress [nick]` explains progress. `+AchievementAnnounce` controls automatic public unlock announcements, not the existence of earned achievements.

## achievs

Alias of [`achievements`](Commands-statistics#achievements); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!achievs [nick|list|all|top|progress [nick]]
```

## active

List nicks active in the last N hours or days (e.g. 24h, 7d).

**Access:** public. **IRC surfaces:** channel.

```irc
!active [today|yesterday|week|month|now|<N>d|<N>h]
```

Default rolling 24h. `now` means 60 minutes; `today`, `yesterday`, `week`, `month` are calendar windows. Positive numeric `Nh`/`Nd` select rolling windows; output is capped at thirty nicks.

## ambiance

Alias of [`mood`](Commands-statistics#mood); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!ambiance
```

## awards

Celebrate recent channel roles across activity, karma, quotes and factoids.

**Access:** public. **IRC surfaces:** channel.

```irc
!awards [7d|30d]
```

Default 7d; only 7d or 30d, with no additional argument. Combines activity, karma, quotes and factoids.

## capabilities

Alias of [`features`](Commands-statistics#features); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!capabilities
```

## caps

Alias of [`features`](Commands-statistics#features); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!caps
```

## chanstatlines

Show channel line/statistics information.

**Access:** Administrator+. **IRC surfaces:** channel + private message.

```irc
!chanstatlines #channel
```

## chanstats

Alias of [`dashboard`](Commands-statistics#dashboard); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!chanstats
```

## chrono

Alias of [`chronos`](Commands-statistics#chronos); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!chrono [short|brief|full]
```

## chronos

Show a compact or full narrative timeline of the current channel.

**Access:** public. **IRC surfaces:** channel.

```irc
!chronos [short|brief|full]
```

Default **full**; `brief` aliases `short`. The narrative is derived from channel history and durable community data.

## compare

Compare message counts between two nicks on the channel.

**Access:** public. **IRC surfaces:** channel.

```irc
!compare <nick1> <nick2> [<N>d|<N>w|<N>m|<N>y|all]
```

Periods use days/weeks/months/years; here `m` is **months**, not minutes. Omitted period is the handler’s all-time comparison.

## cstat

Show channel statistics.

**Access:** Administrator+. **IRC surfaces:** channel + private message.

```irc
!cstat #channel
```

## dashboard

Show a compact dashboard for the current channel.

**Access:** public. **IRC surfaces:** channel.

```irc
!dashboard
```

No command parameters. Channel-scoped results refer to the invocation channel.

## features

Show active channel capabilities and important chansets.

**Access:** public. **IRC surfaces:** channel.

```irc
!features
```

No command parameters. Channel-scoped results refer to the invocation channel.

## heatmap

Show hourly activity chart as ASCII bars.

**Access:** public. **IRC surfaces:** channel.

```irc
!heatmap [nick]
```

## last

Show the last message posted by a nick on this channel.

**Access:** public. **IRC surfaces:** channel.

```irc
!last <nick> [1..5]
```

Default 1 line; bounded to 1–5 recent messages from this channel.

## lb

Alias of [`leaderboard`](Commands-statistics#leaderboard); the same options, defaults and checks apply.

**Access:** Administrator+. **IRC surfaces:** channel.

```irc
!lb [msgs|karma|trivia|duels|achievs] [<N>h|<N>d|<N>w] [full|long|compact|short]
```

## leaderboard

Show channel rankings, optionally limited to recent msgs/karma. Administrator+.

**Access:** Administrator+. **IRC surfaces:** channel.

```irc
!leaderboard [msgs|karma|trivia|duels|achievs] [<N>h|<N>d|<N>w] [full|long|compact|short]
```

Options can be combined in any order. Default is compact all-time sections. Positive periods are capped at one year: 8760h, 365d, or 52w. Period filtering applies to messages/karma; all-time-only sections are not relabelled as windowed data. `full`/`long` requests expanded output.

## memory

Take a bounded random trip into this channel's history (older than 30 days).

**Access:** public. **IRC surfaces:** channel.

```irc
!memory
```

Requires the current channel and `+OnThisDay`; recalls a historical item at least 30 days old. No arguments.

## milestone

Show channel milestones: total messages, next round milestone, progress and ETA. Alias: milestones

**Access:** public. **IRC surfaces:** channel.

```irc
!milestone
```

No command parameters. Channel-scoped results refer to the invocation channel.

## milestones

Alias of [`milestone`](Commands-statistics#milestone); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!milestones
```

## monthstats

Show activity count per month for the last 12 months.

**Access:** public. **IRC surfaces:** channel.

```irc
!monthstats [nick]
!monthstats <nick1> vs <nick2>
```

Shows the last twelve months, optionally comparing two nicks; default single target is caller.

## mood

Read the channel mood: sentiment, energy, who's driving it, and today's peak hour.

**Access:** public. **IRC surfaces:** channel.

```irc
!mood
```

No command parameters. Channel-scoped results refer to the invocation channel.

## obs

Alias of [`observatory`](Commands-statistics#observatory); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!obs
```

## observatory

Show a compact live channel and bot status view.

**Access:** public. **IRC surfaces:** channel.

```irc
!observatory
```

No command parameters. Channel-scoped results refer to the invocation channel.

## onthisday

Resurface what happened on this channel on a calendar day (today, or a given MM-DD) in past years. Alias: otd

**Access:** public. **IRC surfaces:** channel.

```irc
!onthisday [MM-DD|MM/DD|MM.DD]
```

Default is today; date is month then day, with calendar validation. Requires `+OnThisDay`. `otd` takes the same date parameter.

## otd

Alias of [`onthisday`](Commands-statistics#onthisday); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!otd [MM-DD|MM/DD|MM.DD]
```

## profil

Show a compact channel profile for a nick.

**Access:** public. **IRC surfaces:** channel.

```irc
!profil [nick]
```

## profile

Alias of [`profil`](Commands-statistics#profil); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!profile [nick]
```

## radar

Show current or historical channel activity radar.

**Access:** public. **IRC surfaces:** channel.

```irc
!radar [Nd]
```

No argument reads the live activity radar. A `<N>d` historical window is clamped to 1–30 days.

## seen

Show when a nick was last seen.

**Access:** public. **IRC surfaces:** channel.

```irc
!seen <nick|wildcard> [#channel]
```

Optional channel is **after** the nick. Wildcard example: `!seen teu*`; exact nick resolution and channel-scoped lookup remain distinct. It is not a public cross-network search service.

## stats

Show channel/user statistics.

**Access:** public. **IRC surfaces:** channel.

```irc
!stats [nick]
```

## streak

Show consecutive days of activity on the channel.

**Access:** public. **IRC surfaces:** channel.

```irc
!streak [nick]
```

## timeline

Alias of [`chronos`](Commands-statistics#chronos); the same options, defaults and checks apply.

**Access:** public. **IRC surfaces:** channel.

```irc
!timeline [short|brief|full]
```

## top

Show top channel activity statistics.

**Access:** public. **IRC surfaces:** channel.

```irc
!top [1..10] [bots|nobots] [today|yesterday|week|<N>d|<N>h]
```

Order is count, optional bot filter, then period. Default count 5, clamped 1–10; omitted period is all history. `bots` selects bots; `nobots` excludes them. This is not Administrator-only `leaderboard`.

## topsay

Show top talkers.

**Access:** Administrator+. **IRC surfaces:** channel + private message.

```irc
!topsay [#channel] <nick>
```

Reads one nick’s channel activity through the legacy reporting path; target is required. In PM specify channel.

## when

Show when a nick first appeared on the channel.

**Access:** public. **IRC surfaces:** channel.

```irc
!when <nick>
```

## whereis

Locate a nick or channel when known.

**Access:** public. **IRC surfaces:** channel.

```irc
!whereis <nick>
```

## whotalk

Show channel talk statistics.

**Access:** Administrator+. **IRC surfaces:** channel + private message.

```irc
!whotalk #channel
```

## whotalks

Alias of [`whotalk`](Commands-statistics#whotalk); the same options, defaults and checks apply.

**Access:** Administrator+. **IRC surfaces:** channel + private message.

```irc
!whotalks #channel
```

## wordcount

Count distinct words spoken by a nick on the channel.

**Access:** public. **IRC surfaces:** channel.

```irc
!wordcount [nick]
```

## yearbook

Revisit a channel year: activity, peaks, top voices, quotes and factoids. Defaults to the last completed year.

**Access:** public. **IRC surfaces:** channel.

```irc
!yearbook [YYYY]
```

Default last completed year; accepted year 2000 through current year. Requires `+OnThisDay`.

[Complete index](Command-reference) · [Command notation](Commands-start-here)
