# Release and upgrade notes

## Current lines

| Line | Status | Source |
| --- | --- | --- |
| `3.5` | Current stable release | Verified archives from the [3.5 release](https://github.com/teuk/mediabot_v3/releases/tag/3.5) |
| `3.6dev` | Current development line | Default Git branch; `VERSION` matches `3.6dev-*` |

Use stable 3.5 for a fixed production baseline. Use 3.6dev only when current development features or contribution work justify the moving source.

## What stable 3.5 includes

Stable 3.5 consolidates:

- per-channel Hailo brains with bounded learning/respond/chatter policy and optional provider post-editing;
- opt-in Gemini support;
- the supported read-only-by-default mbweb console;
- hardened asynchronous, HTTP, plugin/script and privileged-command boundaries;
- reproducible release archives and Debian 13 fresh-install/upgrade evidence.

See the repository `docs/RELEASE_NOTES_3.5.md` for the sealed release statement.

## What 3.6dev adds

The supplied development tree adds current work such as shared `+Radio`, `+Wit`, `+Quip`, `+Spark`, `+SparkAction`, native RSS persistence and later transport/routing fixes. See [Development line 3.6dev](Development-line-3.6dev).

## Safe upgrade sequence

### 1. Record the running baseline

```bash
cd /home/mediabot/mediabot_v3 || exit 1
git rev-parse --short HEAD
cat VERSION
git status --short
sudo systemctl status mediabot@dev.service --no-pager -l
```

Also record the config path, database name, systemd instance and external service versions.

### 2. Back up before changing source or schema

Back up the MariaDB database, private config, service environment and feature-specific durable state. See [Database migrations](Database-migrations) and [Database model](Database-model).

### 3. Prepare a separate candidate tree

Do not overwrite the only working tree before validation. Extract stable artifacts or check out the selected development commit into a separate candidate directory.

For stable archives, verify both SHA-256 and SHA-512 manifests. For development, record the exact commit and require `VERSION` to match `3.6dev-*`.

### 4. Synchronize a copy of the config

```bash
./configure --config /path/to/candidate.conf --sync-only
```

Review new keys and keep real secrets private. Never replace a production config with `mediabot.sample.conf`.

### 5. Rehearse database changes

Generate drift, review ordered migrations and rehearse long-lived reconciliation on a clone. Apply only the required official migrations in the authoritative order.

### 6. Validate the exact candidate

```bash
perl -I. -c mediabot.pl
perl tools/check_schema_drift.pl \
  --conf=/path/to/candidate.conf \
  --strict --types --indexes
perl t/test_commands.pl --fast --progress
```

Run the full suite once when this exact tree is the final pre-commit/release candidate.

### 7. Verify systemd before activation

```bash
sudo systemd-analyze verify /etc/systemd/system/mediabot@.service
sudo systemctl cat mediabot@dev.service --no-pager
```

The update-safe template requires `ExitType=cgroup`, `Restart=always`, successful/prevented exit status 75 and `RestartSec=10s`.

### 8. Activate and observe

Start in the foreground first when the change is material, then activate only the selected service. Check `mediabot.log`, IRC login/join and `!version`, not only process status.

### 9. Enable new capabilities separately

Migration registration does not authorize channel rollout. Enable new chansets one pilot channel at a time after the upgraded baseline is healthy.

## Built-in updater

```irc
!update check
!update status
!update now
```

`!update now` requires Master+ and the matching systemd lifecycle contract. It is not a replacement for reviewing database migrations or external service changes.

## Rollback

Define rollback before activation:

- previous application tree/commit;
- previous private config and service environment;
- pre-upgrade database dump;
- mbweb/radio/plugin rollback points where applicable;
- exact service instance to restore.

Restore source and database as a compatible pair. After rollback, rerun strict drift against the restored version and confirm live IRC behavior.
