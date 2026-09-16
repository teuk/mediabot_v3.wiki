# Database model

MariaDB is Mediabot's durable source of truth for identities, channel policy, history, community features and optional consoles. The exact schema is `install/mediabot.sql`; ordered changes for older installations are in `install/migrations/README.md`.

This page maps responsibilities and relationships. Upgrade procedure belongs in [Database migrations](Database-migrations).

## Relationship overview

```mermaid
erDiagram
    USER ||--o{ USER_HOSTMASK : owns
    USER ||--o{ USER_CHANNEL : receives
    CHANNEL ||--o{ USER_CHANNEL : scopes
    CHANNEL ||--o{ CHANNEL_SET : enables
    CHANSET_LIST ||--o{ CHANNEL_SET : defines
    CHANNEL ||--o{ CHANNEL_LOG : records
    CHANNEL ||--o{ QUOTES : contains
    CHANNEL ||--o{ FACTOID : contains
```

## Identity and access

| Table | Purpose |
| --- | --- |
| `USER` | Bot account, password/auth state, profile fields and global role link. |
| `USER_LEVEL` | Global role reference: Owner, Master, Administrator, User. |
| `USER_HOSTMASK` | One-to-many recognized hostmasks for users. |
| `USER_CHANNEL` | Per-channel numeric access, including channel Owner level 500. |
| `USER_SEEN` | Last-seen/activity state used by people/history features. |
| `IGNORES` | Bot-level ignored identities/masks. |

Global role numbers decrease with privilege; per-channel numbers increase with privilege. See [Access levels](Access-levels).

## Networks and channels

| Table | Purpose |
| --- | --- |
| `NETWORK` | IRC network definitions. |
| `SERVERS` | Servers associated with networks. |
| `CHANNEL` | Known channels, keys/modes, descriptions and join policy. |
| `CHANSET_LIST` | Registry of available per-channel capabilities. |
| `CHANNEL_SET` | Enabled capability rows per channel. |
| `CHANNEL_BAN` | Durable ban masks, levels, expiry and audit context. |
| `CHANNEL_FLOOD` | Per-channel anti-flood parameters. |
| `CHANNEL_PURGED` | Archive/audit information for purged channels. |
| `BADWORDS` | Channel filtering entries. |

## History and community memory

| Table | Purpose |
| --- | --- |
| `CHANNEL_LOG` | Channel messages/events used by history, analytics and AI summaries. |
| `QUOTES` | Stored quotes, authorship and recall counts. |
| `FACTOID` | Shared channel facts and recall metadata. |
| `KARMA` | Current per-channel karma totals. |
| `KARMA_LOG` | Karma vote history and deltas. |
| `REMINDERS` | Durable tells/reminders and delivery state. |
| `NOTE` | Personal notes. |
| `TRIVIA_SCORES` | Durable trivia hall-of-fame scores. |
| `YOMOMMA` | Stored joke content. |
| `TIMEZONE` | Timezone reference data. |

Retention settings in `[main]` affect selected history tables; they do not replace database backup policy.

## Achievements

| Table | Purpose |
| --- | --- |
| `ACHIEVEMENT_PROFILE` | Stable player/profile identity. |
| `ACHIEVEMENT_IDENTITY` | Nick/identity aliases mapped to profiles. |
| `ACHIEVEMENT_PROGRESS` | Durable counters and progress state. |
| `ACHIEVEMENT_UNLOCK` | Unlocked achievement records. |

`+AchievementAnnounce` controls public announcements, not whether durable unlocks can exist.

## Commands, automation and aliases

| Table | Purpose |
| --- | --- |
| `PUBLIC_COMMANDS_CATEGORY` | Categories for database-backed commands. |
| `PUBLIC_COMMANDS` | Instance-defined commands, ownership, action, hits and active state. |
| `BOT_ALIAS` | Persistent IRC command aliases. |
| `RESPONDERS` | Automatic trigger/response entries. |
| `TIMERS` | Scheduled bot commands. |
| `ACTIONS_QUEUE` | Queued actions. |
| `ACTIONS_LOG` | Action execution/audit records. |

Built-in Perl commands are not stored in `PUBLIC_COMMANDS`; see [Complete command reference](Command-reference).

## Hailo and radio

| Table | Purpose |
| --- | --- |
| `HAILO_CHANNEL` | Per-channel Hailo runtime/policy data. |
| `HAILO_EXCLUSION_NICK` | Per-channel Hailo learning/reply exclusions. |
| `MP3` | Radio catalogue metadata and local media path. |

Hailo brain files and radio audio files remain filesystem state; a database dump alone is not a complete backup for those features.

## RSS and web console

| Table | Purpose |
| --- | --- |
| `RSS_FEED` | Native per-channel RSS/Atom subscriptions and polling state. |
| `RSS_ITEM` | Seen/published feed items for deduplication and history. |
| `MBWEB_SESSION` | Expiring server-side sessions for production mbweb. |
| `CONSOLE` | Legacy/navigation metadata used by console surfaces. |
| `WEBLOG` | Web/logging records retained for compatibility. |

mbweb should use a dedicated least-privileged account: read access to its displayed Mediabot tables and row DML only on `MBWEB_SESSION`.

## Schema validation

```bash
perl tools/check_schema_drift.pl \
  --conf=mediabot.conf \
  --strict --types --indexes
```

The checker compares required tables, columns, normalized types and reference indexes. Extra live-only indexes are intentionally tolerated; missing required indexes are not.

## Backup boundary

A recoverable instance can require more than MariaDB:

- database dump;
- private config and service environment files;
- Hailo brain directory;
- radio state/catalogue audio store;
- plugin/script configuration and locally deployed scripts;
- mbweb `.env` and deployment rollback point.

Keep secrets private and test restoration, not only backup creation.
