# Troubleshooting

Identify the failing layer before changing configuration. Start with the application log:

```bash
tail -n 200 /home/mediabot/mediabot_v3/mediabot.log
```

Use the systemd journal mainly for lifecycle failures:

```bash
systemctl status 'mediabot@*.service' --no-pager
journalctl -u 'mediabot@*.service' -n 100 --no-pager
```

## Baseline checks

```bash
cd /home/mediabot/mediabot_v3
perl -I. -c mediabot.pl
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict --types --indexes
perl t/test_commands.pl --progress --filter '<relevant test>'
git diff --check
```

## Bot does not start

| Symptom | Check | Typical correction |
| --- | --- | --- |
| Missing Perl module | `install/cpan_install.sh --verify-only` | Run `sudo install/cpan_install.sh` from the checkout. |
| Configuration error | first fatal line in `mediabot.log` | Compare with `mediabot.conf.example`; keep secrets private. |
| Database refusal | strict schema-drift command | Apply pending migrations in order; do not edit production tables ad hoc. |
| systemd restart loop | unit status and journal | Run foreground once as `mediabot`; correct the first application error. |
| Permission denied | ownership of checkout/config/log | Restore the documented owner and restrictive config mode. |

## Connected but commands do not work

1. Test `!version` and `!whoami` in a private message.
2. Confirm the configured prefix is `!`.
3. Check authentication and the required [access level](Access-levels).
4. For channel features, inspect `!chanset` and the required [chanset](Chansets).
5. Check `mediabot.log` for dispatch or provider errors.

An authenticated global role and a per-channel numeric level are different controls. A command can pass one and fail the other.

## Feature says disabled

Enable only its documented gate as an Owner, for example:

```text
!chanset +UrlTitle
```

Some features require a parent and sub-gate. Hailo learning/responding, for example, requires `+Hailo` plus the appropriate Hailo setting. Provider-backed features also need valid credentials in `mediabot.conf`.

## Database drift

Do not bypass strict drift checks. Back up first, inspect the migration ledger, apply missing files in order, then rerun:

```bash
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict --types --indexes
```

See [Database migrations](Database-migrations).

## Character encoding or broken IRC formatting

Confirm the database, connection and terminal use UTF-8. Reproduce with an ordinary message before testing formatted output. Do not repair stored text with blanket conversion queries; back up and isolate the affected rows first.

## mbweb

```bash
systemctl status mbweb.service --no-pager
curl --fail --silent http://127.0.0.1:4002/mediabotv3dev/health
```

Check `.env` ownership/mode, base-path agreement with the proxy, `MBWEB_SESSION`, and the dedicated account grants. Never print the session secret or database password.

## Radio

Test in this order: central API health, Liquidsoap, Icecast status, instance URL/token, `+Radio`, then IRC authorization. Use `!song` and `!queue` before submitting `!play`. Do not point a remote client at a Liquidsoap control socket.

## Escalation bundle

Before reporting a bug, record the exact version/commit, operating system, failing command with secrets removed, relevant `mediabot.log` excerpt, targeted test result and strict schema-drift result. Never attach `mediabot.conf`, `.env`, tokens, passwords or complete user data.
