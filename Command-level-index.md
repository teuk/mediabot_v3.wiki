# Command level index

This page groups important Mediabot commands by practical access level.

The exact runtime authorization still depends on the bot configuration, command dispatch, user identity and channel policy.

---

## Public / regular users

### Help and discovery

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

### Social and community analytics

```irc
achievements
achievs
profil
profile
radar
dashboard
chanstats
leaderboard
lb
chronos
chrono
timeline
features
capabilities
caps
observatory
obs
mood
ambiance
```

### Games

Controlled by `+Games`:

```irc
duel
horoscope
horo
compat
affinity
quotegame
qg
```

### Classic public commands

```irc
seen
top
karma
quote
quotes
wordcount
karmahist
triviatop
date
time
whereis
```

---

## Channel operators / trusted users

Depending on the instance policy:

```irc
op
deop
voice
devoice
invite
topic
kick
ban
unban
```

---

## Masters / admins

Typical privileged commands include:

```irc
adduser
deluser
userinfo
addhost
addchan
chanset
purge
join
part
rehash
debug
status
die
nick
```

---

## Radio / media administration

Depending on rollout policy, these may be master/admin-only:

```irc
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
```

---

## Chansets affecting public commands

| Chanset | Effect |
|---|---|
| `+Games` | Allows playful commands: `duel`, `horoscope`, `compat`, `quotegame`. |
| `+AchievementAnnounce` | Enables public achievement unlock announcements. |
| `+UrlTitle` | Enables URL title fetching. |
| `+Youtube` | Enables YouTube URL details. |
| `+YoutubeSearch` | Enables YouTube search commands. |
| `+RandomQuote` | Enables random quote behavior. |
| `+Claude` | Enables Claude-related behavior when configured. |
| `+NoColors` | Reduces/strips color output where supported. |
| `+AntiFlood` | Enables channel anti-flood checks. |

---

## Important compatibility note

`top` is the historical Mediabot top command.

`leaderboard` and `lb` are the social leaderboard commands.

They are intentionally separate.
