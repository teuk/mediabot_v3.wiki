# Installation

This page is the supported installation guide for the **Mediabot 3.3 stable release**.

Use the official 3.3 release archive for a conservative deployment. The exact
Git tag is also supported when a Git checkout is preferred.

The reference platform is Debian 13 with MariaDB. The same principles apply to
recent Debian-based systems, but package names may differ.

> The supported dependency model is **CPAN-only for Perl modules**. Debian
> packages are used for system tools and native C libraries only.

---

## The short path

A normal fresh installation has six stages:

1. install the Debian bootstrap packages as `root`;
2. create the dedicated `mediabot` Unix account;
3. download the 3.3 archive or clone the exact `3.3` tag as `mediabot`;
4. run `./configure` as `mediabot`;
5. validate the generated configuration, CPAN modules and database;
6. start once in foreground, then install the systemd service.

For a standard fresh installation, do **not**:

- copy `mediabot.sample.conf` manually over `mediabot.conf`;
- create the schema by hand before trying `./configure`;
- install `libdbi-perl`, `libdbd-mariadb-perl` or `libdbd-mysql-perl`;
- run Mediabot as `root`;
- apply every migration after loading the current fresh schema;
- start with systemd before the foreground test is clean.

---

## Before you start: understand the two users

The commands on this page use two different accounts.

### `root`

Use `root` only for:

- `apt`;
- MariaDB service management;
- creating the Unix account;
- installing the systemd unit;
- enabling or starting the systemd service.

### `mediabot`

Use the dedicated `mediabot` account for:

- downloading or cloning the release source;
- running `./configure`;
- editing `mediabot.conf`;
- running tests;
- starting the bot manually.

The configuration wizard uses `sudo` for the limited phases that require root,
such as database creation and the system-wide CPAN installation. The account
must therefore be allowed to use `sudo` during installation.

---

## 1. Install the Debian bootstrap packages

Run as `root`:

```bash
apt update

apt install -y \
  sudo \
  git \
  curl \
  wget \
  jq \
  unzip \
  zip \
  ca-certificates \
  perl \
  build-essential \
  make \
  gcc \
  pkg-config \
  mariadb-server \
  mariadb-client \
  libmariadb-dev \
  libssl-dev \
  zlib1g-dev

systemctl enable --now mariadb
```

### Why `libmariadb-dev` is required

Mediabot uses the Perl driver:

```text
DBD::MariaDB
```

`./configure` installs that Perl module through CPAN. CPAN must compile it, so
it needs the MariaDB Connector/C headers and `mariadb_config` supplied by:

```text
libmariadb-dev
```

This package is a **native build dependency**, not a Debian-packaged Perl
module.

### Packages that must not be installed for the CPAN-only test

Do not install these packages for the supported fresh path:

```text
libdbi-perl
libdbd-mariadb-perl
libdbd-mysql-perl
```

They would hide a broken CPAN dependency flow by pre-installing the Perl DBI
stack from Debian.

`cpanminus` is not required. The installer uses the standard `cpan` client
shipped with Perl.

Optional check before the fresh install:

```bash
dpkg-query -W \
  libdbi-perl \
  libdbd-mariadb-perl \
  libdbd-mysql-perl 2>&1 \
  || true
```

For a clean CPAN-only test, these packages should be reported as not installed.

### Optional packages

Install only the optional tools you need:

```bash
apt install -y \
  screen \
  tmux \
  htop \
  lsof \
  net-tools \
  iproute2 \
  dnsutils \
  rsync \
  chromium
```

`chromium` is recommended when JavaScript-heavy URL/title fallbacks are wanted,
but it is not required for the core IRC bot.

---

## 2. Create the dedicated Unix user

Run as `root`:

```bash
adduser mediabot
usermod -aG sudo mediabot
```

Then open a **new login session** so the group change is active:

```bash
su - mediabot
```

Verify:

```bash
whoami
pwd
groups
```

Expected basics:

```text
mediabot
/home/mediabot
```

The `groups` output must include `sudo` while running the installation wizard.
After installation, an administrator may remove that group membership if local
operations no longer require it.

Mediabot itself must never run as `root`.

---

## 3. Get Mediabot 3.3

### Recommended: official release archive

Run as `mediabot`:

```bash
cd /home/mediabot || exit 1

curl -fLO \
  https://teuk.org/downloads/mediabot/mediabot_v3-3.3.tar.xz

curl -fLO \
  https://teuk.org/downloads/mediabot/mediabot_v3-3.3-SHA256SUMS
```

Verify the archive you downloaded:

```bash
grep ' mediabot_v3-3.3.tar.xz$' \
  mediabot_v3-3.3-SHA256SUMS \
  | sha256sum -c -
```

Extract it and keep the conventional runtime path used by the documentation:

```bash
tar -xJf mediabot_v3-3.3.tar.xz
mv mediabot_v3-3.3 mediabot_v3

cd /home/mediabot/mediabot_v3 || exit 1
cat VERSION
```

Expected:

```text
3.3
```

The gzip archive and SHA-512 sums are also available from the
[GitHub release](https://github.com/teuk/mediabot_v3/releases/tag/3.3) and the
official mirror.

### Alternative: exact Git tag

```bash
cd /home/mediabot || exit 1

git clone \
  --branch 3.3 \
  --depth 1 \
  https://github.com/teuk/mediabot_v3.git

cd /home/mediabot/mediabot_v3 || exit 1
cat VERSION
```

Do not install an unspecified moving branch when the goal is a stable 3.3
deployment.

### Development and contribution checkout (`3.4dev`, not stable)

Use this path only when you deliberately want the current development tree for
testing, review or contribution. It is **not** the recommended source for a
conservative production deployment.

Run as `mediabot`:

```bash
cd /home/mediabot || exit 1

git clone https://github.com/teuk/mediabot_v3.git

cd /home/mediabot/mediabot_v3 || exit 1
git branch --show-current
cat VERSION
```

Expected shape:

```text
master
3.4dev-...
```

The default branch moves as development continues. Pin a reviewed commit before
using it for a long-running instance, and keep the stable 3.3 instructions above
for reproducible production installations.

See [Development line 3.4dev](Development-line-3.4dev) for the scope and status
of development-only behavior.

---

## 4. Run the supported configuration wizard

Run as `mediabot` from the project root:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

./configure
```

This is the supported entry point for a fresh installation.

Do not replace it with:

```bash
cp mediabot.sample.conf mediabot.conf
```

### What `./configure` does on a fresh installation

The wizard:

1. checks the required programs before touching the database;
2. generates a complete `mediabot.conf` from `mediabot.sample.conf`;
3. applies safe dynamic paths for the log, PID and Partyline status files;
4. keeps `PARTYLINE_EVAL_ENABLED=0`;
5. audits configuration coverage and duplicate keys;
6. creates the MariaDB database and the application database account;
7. updates `[mysql]` atomically without appending duplicate sections;
8. installs all required Perl modules through CPAN;
9. verifies the modules again as the non-root `mediabot` user;
10. configures the IRC network, server and initial console channel;
11. runs the database drift/reference-data checks;
12. performs a strict final configuration audit.

The current sample contains all active safe defaults. A successful audit should
show no missing defaults, no duplicate keys and no safety warnings.

### Important prompt guidance

For a **brand-new** database created only for this installation, it is safe to
accept recreation when the wizard detects an empty database left by an earlier
failed attempt.

Never accept database recreation for an existing production or historical
database unless destruction is explicitly intended and a verified backup is
available.

Before answering, always confirm the displayed database name.

### CPAN logs

The dependency phase writes:

```text
install/cpan_install.log
install/cpan_install_details.log
```

If a module fails, inspect the detailed log instead of replacing CPAN modules
with Debian Perl packages.

### No manual resume should be necessary

A successful fresh workflow must run from the beginning to the final audit
without manually installing `DBI`, `DBD::MariaDB` or `IO::Async` between steps.

---

## 5. Review the generated configuration

After `./configure` completes:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

stat -c '%a %U:%G %n' mediabot.conf
vi mediabot.conf
```

Expected permissions:

```text
600 mediabot:mediabot mediabot.conf
```

Review at least:

```text
[main]
[mysql]
[connection]
[undernet] or [libera]
[metrics]
[antiflood]
[openai]
[anthropic]
[chromium]
[radio]
[hailo]
```

Important rules:

- never commit `mediabot.conf`;
- never put real secrets in `mediabot.sample.conf`;
- keep `PARTYLINE_EVAL_ENABLED=0`;
- use a unique `PARTYLINE_STATUS_JSON` per instance;
- use a unique `METRICS_PORT` per metrics-enabled instance on the same host;
- use `CHARSET_MODE=utf8mb4` for a fresh database unless a specific legacy
  database requires another mode;
- leave optional integrations disabled or without API keys until deliberately
  configured.

Read [Configuration](Configuration) for the complete model.

---

## 6. Verify the CPAN-only Perl installation

Run as `mediabot`:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl -MDBI -MDBD::MariaDB \
  -e 'print "DBI $DBI::VERSION / DBD::MariaDB $DBD::MariaDB::VERSION\\n"'

install/cpan_install.sh --verify-only
```

The first command must print both versions. The second must verify the complete
module set as the runtime user.

The installer intentionally verifies modules twice:

```text
root      : confirms the CPAN installation completed
mediabot  : confirms the runtime account can read and load every module
```

This catches permission problems that a root-only check cannot detect.

---

## 7. Validate the configuration

Read-only audit:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl install/configure_config.pl \
  --sample mediabot.sample.conf \
  --config mediabot.conf \
  --mode audit \
  --strict
```

The configuration engine parses the file as data. Never `source` or `eval`
`mediabot.conf` as shell code.

Useful maintenance modes for later use:

```bash
./configure --config mediabot.conf --sync-only
./configure --config mediabot.conf --drift-only
```

`--sync-only` creates a backup, preserves current/custom values, adds missing
sample defaults and normalises duplicate active keys without touching the
database.

`--drift-only` runs the existing-database drift workflow. Generated SQL is
never applied automatically.

---

## 8. Validate the database schema

Run:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl tools/check_schema_drift.pl \
  --conf=mediabot.conf \
  --strict \
  --types \
  --indexes
```

A current fresh database should pass without manually applying historical
migrations.

Do not blindly execute every file under `install/migrations/` after a fresh
install. Migrations are for older existing databases; the current
`install/mediabot.sql` already represents the intended fresh schema.

---

## 9. Run syntax and focused tests

Start with syntax checks:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl -I. -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
perl -c tools/check_schema_drift.pl
perl -c t/test_commands.pl
perl -c t/test_live.pl
```

Then run the focused installation/configuration group:

```bash
perl t/test_commands.pl \
  --filter '597_mb378|598_mb378|599_mb380|600_mb381|610_mb393'
```

For a release candidate or a final deployment validation, run the complete
static suite:

```bash
perl t/test_commands.pl --verbose
```

Live tests require a dedicated IRC test environment. Example:

```bash
perl t/test_live.pl \
  --server localhost \
  --channel '#testchan' \
  --verbose
```

To run one live case:

```bash
perl t/test_live.pl \
  --server localhost \
  --channel '#testchan' \
  --from 14 \
  --to 14 \
  --verbose
```

When `t/full_test.sh` is present, it can save static and live logs in one
location:

```bash
./t/full_test.sh -d /home/backupwws/mediabot_tests
```

Expected final verdict:

```text
===== Final verdict =====
OK: static tests passed
OK: live tests passed
OK: logs written successfully
```

See [Testing](Testing) for prerequisites and log interpretation.

---

## 10. Start once in foreground

Run as `mediabot`:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

./mediabot.pl --conf=mediabot.conf
```

Do not use systemd or `--daemon` for the first launch.

Watch for:

- a correct local version, not `Undefined`;
- successful configuration and database loading;
- missing Perl modules;
- database connection errors;
- IRC connection and JOIN errors;
- charset or `Wide character in syswrite` warnings;
- unexpected reconnect loops;
- duplicate-instance/PID lock errors.

The startup version is read locally. Starting the bot must not depend on DNS or
GitHub availability.

---

## 11. Perform the first IRC smoke test

After the bot joins the test channel, register and log in by private message.
For a bot named `mediabot`:

```text
/msg mediabot register <user> <password>
/msg mediabot login <user> <password>
```

Private credentials must appear in logs only as redacted metadata, for example:

```text
[private payload redacted bytes=24]
```

Then use the configured command prefix:

```text
<prefix>whoami
<prefix>version
<prefix>uptime
<prefix>help
<prefix>commands
<prefix>status
<prefix>status full
```

Examples for an instance using `m`:

```text
m whoami
m version
m uptime
m help
m commands
m status
m status full
```

Expected release-safety behaviour:

- `version` answers immediately with the local `VERSION` value;
- `uptime` reports the process lifetime;
- `help` and `commands` are queued instead of sent as a NOTICE burst;
- normal `status` is compact and bounded;
- `status full` packs Scheduler details into a small number of lines;
- no command causes `Excess Flood`;
- no output contains `Undefined`.

Stop the foreground process with `Ctrl+C`. A clean shutdown should handle
`SIGINT` without leaving a stale PID file.

---

## 12. Validate Partyline

The fresh config should keep:

```ini
PARTYLINE_PORT=23456
PARTYLINE_EVAL_ENABLED=0
PARTYLINE_STATUS_JSON=/home/mediabot/mediabot_v3/run/partyline_sessions.json
```

Connect locally:

```bash
telnet 127.0.0.1 23456
```

Useful checks:

```text
.help
.stat
.uptime
.console 3
.floodstatus
.netsplit
```

Keep Partyline eval disabled unless the instance is fully trusted and the risk
is explicitly accepted.

See [Partyline](Partyline).

---

## 13. Optional: radio / Icecast / Liquidsoap

Radio is optional. It requires a configured Icecast/Liquidsoap stack and, for
remote downloads, a working `yt-dlp` installation.

Review `[radio]` in `mediabot.conf`:

```ini
RADIO_DOWNLOAD_ENABLED=0
RADIO_ICECAST_STATUS_BASE_URL=http://127.0.0.1:8000
RADIO_ICECAST_PUBLIC_BASE_URL=http://example.com:8000
RADIO_ICECAST_PRIMARY_MOUNT=/radio.mp3
LIQUIDSOAP_TELNET_HOST=127.0.0.1
LIQUIDSOAP_TELNET_PORT=1235
LIQUIDSOAP_QUEUE_ID=mediabot_queue
```

For production/public instances, keep downloads disabled until the policy is
deliberate:

```ini
RADIO_DOWNLOAD_ENABLED=0
```

A development instance may enable downloads:

```ini
RADIO_DOWNLOAD_ENABLED=1
YTDLP_PATH=/usr/local/bin/yt-dlp
YTDLP_TIMEOUT=180
YTDLP_COOKIES_FILE=/home/mediabot/.config/yt-dlp/youtube.cookies.txt
YTDLP_REMOTE_COMPONENTS=ejs:github
```

The cookies file must remain outside Git and public snapshots.

Validate from IRC:

```text
m radiocheck
m radiocache
m radioqueue
m song
m listeners
```

See [Radio integration](Radio).

---

## 14. Optional: Prometheus and Grafana

Enable metrics per instance:

```ini
[metrics]
METRICS_ENABLED=1
METRICS_BIND=127.0.0.1
METRICS_PORT=9108
```

Use a different port for every metrics-enabled instance on the same host.

Validate:

```bash
curl -s http://127.0.0.1:9108/metrics | grep '^mediabot_'
```

The recommended dashboard is:

```text
contrib/grafana/grafana_mediabot_community_hourly_v3.json
```

See [Monitoring with Prometheus and Grafana](Monitoring-with-Prometheus-and-Grafana).

---

## 15. Run with systemd

Install systemd only after the foreground test is clean.

Mediabot must run in foreground under systemd. Do not use `--daemon` in the
service.

The recommended template is documented in [Running with systemd](Running-with-systemd).

Typical commands:

```bash
systemctl daemon-reload
systemctl enable --now mediabot@dev
systemctl status mediabot@dev --no-pager
journalctl -u mediabot@dev -n 100 --no-pager
```

The runtime now keeps an atomic process lock for the configured PID file. A
second launch of the same instance must be refused before it connects to IRC.
The PID file is removed during a clean shutdown.

Never run the same instance manually and through systemd at the same time.

---

## 16. Existing installation or upgrade

Do not overwrite a live `mediabot.conf` with the sample.

Start with a database backup, a code-tree backup and a copy of the current
configuration.

Then run:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

./configure --config mediabot.conf
```

For configuration synchronisation only:

```bash
./configure --config mediabot.conf --sync-only
```

For drift analysis only:

```bash
./configure --config mediabot.conf --drift-only
```

The existing-install workflow:

- creates a timestamped configuration backup;
- preserves current values, secrets, custom keys and custom sections;
- adds missing active defaults from the sample;
- normalises duplicate active keys and sections;
- does not recreate the existing database by default;
- never applies generated migration SQL automatically.

Preserve instance-specific values, including:

```text
database name/user/password
IRC network/nick/server password
charset mode
log and PID paths
retention settings
Partyline port/status path
metrics bind/port
radio paths and policy
API keys
```

Historical databases may require special care around charset and retention.
Read [Release and upgrade notes](Release-and-upgrade-notes) before applying any
migration.

---

## 17. Manual database loading: recovery only

A normal fresh installation should let `./configure` create and load the
database.

Use manual loading only while debugging installer behaviour or performing a
controlled recovery.

Open MariaDB as an administrator:

```bash
mysql --default-character-set=utf8mb4 -u root -p
```

Inside MariaDB:

```sql
CREATE DATABASE mediabot CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'mediabot'@'localhost' IDENTIFIED BY 'CHANGE_ME_STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON mediabot.* TO 'mediabot'@'localhost';
FLUSH PRIVILEGES;

SET NAMES utf8mb4;
USE mediabot;
SOURCE /home/mediabot/mediabot_v3/install/mediabot.sql;
QUIT;
```

Update the local configuration atomically through the supported wizard where
possible. If manual editing is unavoidable:

```ini
[mysql]
MAIN_PROG_DDBNAME=mediabot
MAIN_PROG_DBUSER=mediabot
MAIN_PROG_DBPASS=CHANGE_ME_STRONG_PASSWORD
MAIN_PROG_DBHOST=localhost
MAIN_PROG_DBPORT=3306
CHARSET_MODE=utf8mb4
```

The interactive `SOURCE` command keeps the active database and charset visible
and avoids ambiguity around shell redirection.

---

## 18. Common installation problems

### `DBD::MariaDB` is missing

Symptom:

```text
Can't locate DBD/MariaDB.pm in @INC
```

Check the native build dependency:

```bash
command -v mariadb_config || command -v mysql_config
```

On Debian, install the native headers if missing:

```bash
apt install -y libmariadb-dev
```

Then rerun the supported CPAN phase from the repository:

```bash
cd /home/mediabot/mediabot_v3/install || exit 1
sudo ./cpan_install.sh
```

Inspect details if it fails:

```bash
tail -n 160 cpan_install_details.log
```

Do not solve this by installing Debian Perl DBI packages.

### CPAN modules are readable by root but not by `mediabot`

Symptom:

```text
Can't locate strict.pm: Permission denied
```

The current installer uses `umask 022` for CPAN and verifies all modules again
as the runtime user.

Run:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
install/cpan_install.sh --verify-only
```

Do not recursively `chmod` all of `/usr/local` without first identifying the
actual path and cause.

### MariaDB localhost/port error

Some MariaDB connection modes use the local socket when the host is
`localhost`. The current tools handle this distinction.

Keep the normal fresh values:

```ini
MAIN_PROG_DBHOST=localhost
MAIN_PROG_DBPORT=3306
```

Use the current scripts rather than switching the runtime back to
`DBD::mysql`.

### Fresh database and migrations were both loaded

Recreate the fresh database through `./configure` and do not apply historical
migrations afterwards. The current reference schema already contains the fresh
structure.

### `Mediabot version: Undefined`

Current builds resolve `VERSION` from the source tree and preserve the local
identity when the remote check fails.

Verify:

```bash
cat VERSION
pwd
```

Then confirm `m version` and `m status` display the same local value.

### Second instance is refused

This is expected when the configured PID file is already locked by a live
process.

Check:

```bash
ps -fu mediabot | grep '[m]ediabot.pl'
systemctl status mediabot@dev --no-pager
```

Do not delete the PID file while the owning process is alive.

### Charset issues

Fresh installs should use:

```ini
CHARSET_MODE=utf8mb4
```

Legacy instances may require `latin1` or `off` until a controlled conversion is
performed.

### `Wide character in syswrite`

Current output helpers encode at transport boundaries and sanitise CR, LF and
NUL before logs/history/wire output.

If the warning returns, identify the direct raw socket write that bypassed the
helpers.

### Unknown channel for mixed-case or non-`#` channels

Current context routing recognises standard IRC channel prefixes:

```text
# & ! +
```

If a command still fails, compare the exact channel cache key and the
case-normalised lookup.

---

## Final fresh-install checklist

Before calling the installation successful, confirm all of the following:

```text
[ ] MariaDB is active
[ ] mediabot runs as a dedicated non-root user
[ ] VERSION is exactly 3.3 for the stable release
[ ] mediabot.conf exists, belongs to mediabot and is mode 0600
[ ] strict configuration audit passes
[ ] DBI and DBD::MariaDB load from Perl
[ ] install/cpan_install.sh --verify-only passes as mediabot
[ ] schema drift strict check passes with types and indexes
[ ] security audit passes
[ ] startup integrity check passes
[ ] syntax checks pass
[ ] foreground startup connects and joins
[ ] private register/login payloads are redacted in logs
[ ] version/uptime/help/commands/status/status full work
[ ] no Excess Flood or Undefined output occurs
[ ] Ctrl+C performs a clean shutdown
[ ] systemd starts only after the foreground test
[ ] a duplicate process is refused by the PID lock
```

---

## See also

- [Configuration](Configuration)
- [Database model](Database-model)
- [Testing](Testing)
- [Running with systemd](Running-with-systemd)
- [Partyline](Partyline)
- [Troubleshooting](Troubleshooting)
- [Release and upgrade notes](Release-and-upgrade-notes)
