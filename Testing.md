# Testing

Use the smallest relevant check while developing. Run the complete suite once, immediately before a release or commit candidate.

## Fast development loop

```bash
cd /home/mediabot/mediabot_v3
perl -I. -c mediabot.pl
perl t/test_commands.pl --progress --filter '<relevant test or number>'
git diff --check
```

Compile every changed Perl module with `perl -I. -c`. When database or migration code changes, also run:

```bash
perl tools/check_schema_drift.pl --conf=mediabot.conf --strict --types --indexes
```

## Pre-commit validation

Stop production instances or use an isolated test configuration before live tests.

```bash
cd /home/mediabot/mediabot_v3
./t/full_test.sh -d /tmp/mediabot_tests
```

The final verdict must report successful static and live tests. Keep the generated logs with the release evidence.

## Fresh-install smoke test

1. Confirm strict schema drift succeeds.
2. Start Mediabot in the foreground and inspect `mediabot.log`.
3. Confirm IRC connection, channel join and NickServ authentication.
4. Register/login the first Owner privately.
5. Test `!version`, `!uptime`, `!whoami` and `!help`.
6. On a private channel, enable one chanset and test its gated command.
7. Restart through systemd and confirm clean recovery.

Example IRC checks:

```text
!help
!version
!uptime
!whoami
!chanset
```

Partyline commands retain their dot syntax, for example `.help`, `.who` and `.status`.

## Optional components

- mbweb: verify its loopback health endpoint, authentication, authorization, session expiry and reverse proxy.
- Radio: test the central API health endpoint first, then `!song`, `!queue` and one request on a private `+Radio` channel.
- Metrics: fetch the loopback metrics endpoint and confirm the scraper target is healthy.

Never test destructive administration commands in a production channel. See [Troubleshooting](Troubleshooting) when a layer fails.
