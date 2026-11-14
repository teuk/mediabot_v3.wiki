# Release and upgrade notes

## Current lines

Reviewed on 14 November 2026:

| Line | Status | Source |
| --- | --- | --- |
| `3.7` | Published stable release | Verified archives from the [3.7 release](https://github.com/teuk/mediabot_v3/releases/tag/3.7) |
| `3.8dev` | Current development line | Default Git branch; record its exact commit and VERSION |

Stable 3.7 was published on 30 October 2026. It includes the 3.6 development cycle:
Perl plugin capabilities and supervised jobs, French Trivia, the optional longest-word
game, MixCloud/Reddit previews, scoped diagnostics and reliability fixes.
API v3 remains experimental and opt-in. The optional `DICT.DICT` dictionary is not bundled.
Read the [tagged release notes](https://github.com/teuk/mediabot_v3/blob/3.7/docs/RELEASE_NOTES_3.7.md)
and [acceptance record](https://github.com/teuk/mediabot_v3/blob/3.7/docs/RELEASE_ACCEPTANCE_3.7.md)
for scope and operational limits.

Development 3.8dev adds subsequent corrections, internal refactoring and disposable
qualification tooling. See [Development line 3.8dev](Development-line-3.8dev).
A published source release does not upgrade or enable features on your running instance.

## Safe upgrade sequence

### 1. Record the running baseline

```bash
cd /home/mediabot/mediabot_v3 || exit 1
git rev-parse HEAD
cat VERSION
git status --short
sudo systemctl status mediabot@dev.service --no-pager -l
```

For an extracted release archive without `.git`, record `VERSION`, the archive name and verified checksums instead of running the Git commands.

Also record the config path, database name, systemd instance and external service versions.

### 2. Back up before changing source or schema

Back up the MariaDB database, private config, service environment and feature-specific durable state. See [Database migrations](Database-migrations) and [Database model](Database-model).

### 3. Prepare a separate candidate tree

Do not overwrite the only working tree before validation. Extract stable artifacts or check out the selected development commit into a separate candidate directory.

For stable archives, verify the chosen archive against both SHA-256 and SHA-512 manifests using [Installation](Installation). For development, record the exact commit and require `VERSION` to match `3.8dev-*`.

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
