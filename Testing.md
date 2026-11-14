# Testing

Use targeted checks while changing code, then the full suite once on the final
candidate. Runtime tests, disposable qualification and live operator checks are
separate evidence. Documentation-only changes need link, example and patch checks;
they do not require restarting a bot or rerunning every Perl test.

## Dependencies

Work as an unprivileged account in a dedicated checkout. Runtime dependencies come
from the project's CPAN workflow. Test fixtures also require `DBD::SQLite`; the
native suite uses `node`, `tclsh` and `pgrep`.

On Debian, have an administrator install the native prerequisites:

```bash
sudo apt-get install -y cpanminus build-essential pkg-config libmariadb-dev \
  curl ca-certificates nodejs tcl procps
```

For an isolated developer module tree, follow
[the repository developer setup](https://github.com/teuk/mediabot_v3/blob/master/docs/DEVELOPING.md).
From the checkout root:

```bash
cpanm --notest --local-lib local --installdeps .
cpanm --notest --local-lib local DBD::SQLite
export PERL5LIB="$PWD/local/lib/perl5${PERL5LIB:+:$PERL5LIB}"
if ! perl -MHailo -e 'exit 0'; then
  cpanm --notest --local-lib local Hailo ||
    cpanm --notest --local-lib local \
      https://cpan.metacpan.org/authors/id/A/AV/AVAR/Hailo-0.75.tar.gz
fi
bash install/cpan_install.sh --verify-only
perl -MDBD::SQLite -e 'print "SQLite test driver available\n"'
```

`--notest` here affects dependency installation only; run the application tests below.
Restore `PERL5LIB` in each new shell when using this local tree. A missing dependency
is a setup failure, not a passing or intentionally skipped test.

In current 3.8dev, also run:

```bash
bash tools/qualification/native-tools.sh
```

This helper belongs to the later development tooling, not the stable 3.7 archive.

## Targeted and fast checks

```bash
perl -I. -c mediabot.pl
perl t/test_commands.pl --filter 'nicklist' --progress
perl t/test_commands.pl --fast --progress
git diff --check
```

Replace `nicklist` with the relevant filename pattern. Use the native runner;
some historical case files are closure-based and are not direct `prove` tests.
Check changed modules with `perl -I. -It/lib -c path/to/module.pm`.
Skip Git-only checks in a release archive without `.git`.

## Full working-tree suite

```bash
perl t/test_commands.pl --progress --profile-top 20
```

Run this once after targeted checks pass, before committing a runtime change.
Keep the exit status and report. Diagnose failures before committing; do not
reinterpret a missing dependency or an unavailable stage as success.
These fixture tests do not require stopping production or starting `mediabot.pl`.

## Disposable qualification — 3.8dev

The runner checks committed HEAD in a temporary source clone. It does not read your
private deployment config or replace testing of uncommitted changes. Select a new,
nonexistent output path for every run:

```bash
reports="$(mktemp -d /tmp/mediabot-qualification.XXXXXXXX)"
python3 tools/qualification/run.py --lane preflight --output "$reports/preflight"
python3 tools/qualification/run.py --lane irc --output "$reports/irc"
```

If dependencies are in a local module tree, add `--perl-lib "$PWD/local/lib/perl5"`
to each invocation. Other lanes include `fast`, `full` and `load`. Do not run both
the working-tree full suite and the qualification full lane reflexively: choose
the evidence needed for the change. Explicit `--provision` installs dependencies
inside the disposable environment; see the
[qualification roadmap](https://github.com/teuk/mediabot_v3/blob/master/docs/QUALIFICATION_ROADMAP.md)
for prerequisites, timeouts and endurance budgets.

## Database changes

Use a disposable database or a restored clone for migration work, then check:

```bash
perl tools/check_schema_drift.pl --conf=/path/to/test.conf --strict --types --indexes
```

The config selects the database. Never import the fresh schema over an existing
instance. Follow [Database migrations](Database-migrations).

## Live operator checks

Use a dedicated instance and test channel for real network checks:

1. Verify foreground startup and inspect the configured application log.
2. Confirm IRC registration, channel join and the selected network's authentication.
3. Register/login the first Owner privately on a new installation.
4. Check `!version`, `!uptime`, `!whoami` and `!help`.
5. Enable one intended feature on the test channel and check its output.
6. Restart only that test instance through systemd and confirm recovery.

The historical `t/full_test.sh` wrapper combines static and live checks, defaults
to `/home/mediabot/mediabot_v3`, and accepts an IRC server/channel. It is **not**
the general offline pre-commit command above. Inspect its help and environment
before deliberately using it for a live rehearsal.

For optional services, separately verify mbweb authentication/session expiry,
radio health and requests, and the loopback metrics endpoint. Partyline uses dot
commands such as `.help`, `.who` and `.status`. Never test destructive administration
commands in production. See [Troubleshooting](Troubleshooting).
