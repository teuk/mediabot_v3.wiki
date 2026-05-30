# Installation

This page documents the current recommended installation path for **Mediabot v3**.

It is written for the current development tree and the real validation workflow used on fresh Debian systems.

> If you are installing an old stable release, use the release notes for that exact release. This page follows the current Git tree.

---

## Supported baseline

The current reference install target is:

- Debian 13 or a recent Debian-based system;
- local MariaDB/Mysql server;
- Perl with a working build toolchain;
- a dedicated Unix user, usually `mediabot`;
- a dedicated working directory, usually `/home/mediabot/mediabot_v3`;
- an IRC server/network reachable from the host.

Some optional features require additional services or API keys:

- OpenAI / Claude API keys for AI commands;
- Chromium for JavaScript-heavy URL/title handling;
- Icecast status endpoints for radio commands;
- Prometheus/Grafana for metrics.

---

## Installation overview

A clean install should follow this order:

1. create the Unix user;
2. install system dependencies;
3. clone the repository;
4. run the project `./configure` script;
5. let `./configure` create/recreate the fresh database when asked;
6. review the generated `mediabot.conf`;
7. run configuration and schema checks;
8. run syntax checks;
9. run static tests;
10. run live tests when possible;
11. start the bot in foreground;
12. register/login and validate Partyline.

Do not skip `./configure` on a fresh install. It is part of the supported installation flow and performs project-specific setup that should not be replaced by manual copy/paste steps.

Do not skip validation either. Mediabot has many optional features, and a silent missing dependency can show up later as a runtime bug.

---

## 1. Create the Unix user

As root:

```bash
adduser --disabled-password --gecos "Mediabot" mediabot
```

Then become the bot user:

```bash
su - mediabot
```

All project commands below assume you are running as `mediabot`, unless explicitly stated otherwise.

---

## 2. Install system dependencies

As root:

```bash
apt update
apt install -y \
  git \
  perl \
  cpanminus \
  make \
  gcc \
  g++ \
  pkg-config \
  curl \
  wget \
  tar \
  unzip \
  mariadb-server \
  mariadb-client \
  libdbi-perl \
  libdbd-mariadb-perl \
  libdbd-mysql-perl \
  libssl-dev \
  zlib1g-dev \
  chromium \
  sudo
```

Notes:

- `libdbd-mariadb-perl` is preferred on modern Debian/MariaDB installs.
- `libdbd-mysql-perl` is still useful for compatibility with some DBI driver paths.
- `chromium` is recommended for modern URL title extraction fallback paths.
- Some Perl modules may still need build tools.

---

## 3. Clone the repository

As `mediabot`:

```bash
cd /home/mediabot || exit 1
git clone https://github.com/teuk/mediabot_v3.git
cd /home/mediabot/mediabot_v3 || exit 1
```

Check the version:

```bash
cat VERSION
```

---

## 4. Run the project configure script

From the project root, run:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

./configure
```

`./configure` is the supported fresh-install entry point. It should guide the creation of:

- `mediabot.conf`;
- database connection settings;
- required install-time choices;
- the initial database/schema setup.

Do not replace it with a manual `cp mediabot.sample.conf mediabot.conf` workflow for a normal fresh install.

### About the database creation prompt

During a fresh install, `./configure` may detect that the target database already exists and ask whether it should recreate it.

On a **brand new installation**, this is expected if you already created an empty database or if a previous failed attempt left one behind.

For a clean fresh install, answer **yes** when `./configure` asks to recreate the new Mediabot database.

That lets the installer load the schema cleanly.

Important:

- answer **yes** only for a new/empty install database;
- never answer yes on a production or historical database unless you deliberately want to destroy and recreate it;
- always confirm the database name before accepting recreation.

### After configure

Review the generated config:

```bash
vi mediabot.conf
chmod 600 mediabot.conf
```

At minimum, review:

- `[main]`
- `[mysql]`
- `[connection]`
- `[undernet]` or `[libera]` depending on the target network
- `[metrics]`
- `[antiflood]`
- `[openai]` and `[anthropic]` if AI features are wanted
- `[chromium]`
- `[radio]` if radio commands are wanted

Important:

- do not commit `mediabot.conf`;
- never put real secrets in `mediabot.sample.conf`;
- keep `PARTYLINE_STATUS_JSON` unique for each running bot instance;
- keep `METRICS_PORT` unique if multiple bots run on the same host;
- use `CHARSET_MODE=utf8mb4` for fresh installs unless you have a specific legacy reason not to.

See also:

- [Configuration](Configuration)

---

## 5. Database creation and schema loading

For a normal fresh install, let `./configure` handle database/schema creation.

The reference schema is:

```text
install/mediabot.sql
```

If `./configure` asks whether to recreate the database during a brand new install, answer yes.

### Manual database loading is fallback only

Use manual loading only when debugging installer behavior or performing a controlled recovery.

The recommended manual MariaDB flow is:

```bash
mysql --default-character-set=utf8mb4 -u root -p
```

Inside the MariaDB shell:

```sql
CREATE DATABASE mediabot CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'mediabot'@'localhost' IDENTIFIED BY 'CHANGE_ME_STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON mediabot.* TO 'mediabot'@'localhost';
FLUSH PRIVILEGES;

SET NAMES utf8mb4;
USE mediabot;
SOURCE /home/mediabot/mediabot_v3/install/mediabot.sql;
```

Then quit:

```sql
QUIT;
```

Update `mediabot.conf` accordingly if you created the database manually:

```ini
[mysql]
MAIN_PROG_DDBNAME=mediabot
MAIN_PROG_DBUSER=mediabot
MAIN_PROG_DBPASS=CHANGE_ME_STRONG_PASSWORD
MAIN_PROG_DBHOST=localhost
MAIN_PROG_DBPORT=3306
CHARSET_MODE=utf8mb4
```

### Why use `SOURCE` instead of shell redirection?

When manual loading is required, prefer the interactive `SOURCE` method because it makes the charset/session state visible and avoids ambiguity around shell stdin, terminal charset, and redirection behavior.

---

## 6. Fresh install versus migrations

For a **fresh install**, the supported flow is:

```bash
./configure
```

and, when prompted for a new install database, let it recreate/load the database cleanly.

Do **not** blindly apply every migration after a fresh install. The reference schema should already represent the current fresh-install state.

For an **existing database upgrade**, read:

- [Release and upgrade notes](Release-and-upgrade-notes)

and apply only the migrations needed for that existing database.

After any install or upgrade, run the schema checker.

---

## 7. Validate database schema

From the project directory:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl tools/check_schema_drift.pl --conf=mediabot.conf --strict
```

For a non-default config path:

```bash
perl tools/check_schema_drift.pl --conf=/path/to/mediabot.conf --strict
```

If the checker reports missing columns or tables, fix the schema before starting the bot.

Common DBI driver notes:

- `DBD::MariaDB` may reject `port=3306` when `host=localhost`.
- `DBD::mysql` and `DBD::MariaDB` do not expose identical connection attributes.
- The checker has been hardened for MariaDB/MySQL driver differences, but installed Perl packages still matter.

---

## 8. Syntax checks

Run:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl -c mediabot.pl
find Mediabot -name '*.pm' -print -exec perl -I. -c {} \;
perl -c tools/check_schema_drift.pl
perl -c t/test_commands.pl
perl -c t/test_live.pl
```

All files should report `syntax OK`.

---

## 9. Static tests

Run the full static suite:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl t/test_commands.pl --verbose
```

Targeted tests are useful during development:

```bash
perl t/test_commands.pl --filter '345|346|377|378|379|380|381' --verbose
```

Static tests check source-level invariants, command dispatch, help table consistency, security redaction, SQL guards, and recent regression fixes.

---

## 10. Live tests

Live tests require a reachable IRC server and a test database flow.

Typical local run:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

perl t/test_live.pl --server localhost --channel '#testchan' --verbose
```

Target a specific live test:

```bash
perl t/test_live.pl --server localhost --channel '#testchan' --from 13 --to 13 --verbose
```

See:

- [Testing](Testing)

---

## 11. Full test helper

If `t/full_test.sh` is present, use it to write logs to a stable directory:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

./t/full_test.sh -d /home/backupwws/mediabot_tests
```

Expected final output:

```text
===== Final verdict =====
OK: static tests passed
OK: live tests passed
OK: logs written successfully
```

---

#---

## Optional: enable radio / Icecast / Liquidsoap

The radio features are optional. They require a configured Icecast/Liquidsoap stack and, for remote downloads, a working `yt-dlp`.

At minimum, review the `[radio]` section in `mediabot.conf`:

```ini
RADIO_DOWNLOAD_ENABLED=0
RADIO_ICECAST_STATUS_BASE_URL=http://127.0.0.1:8000
RADIO_ICECAST_PUBLIC_BASE_URL=http://example.com:8000
RADIO_ICECAST_PRIMARY_MOUNT=/radio.mp3
LIQUIDSOAP_TELNET_HOST=127.0.0.1
LIQUIDSOAP_TELNET_PORT=1235
LIQUIDSOAP_QUEUE_ID=mediabot_queue
```

For production/public instances, keep downloads disabled until the policy is deliberate:

```ini
RADIO_DOWNLOAD_ENABLED=0
```

For a dev instance that is allowed to populate the cache:

```ini
RADIO_DOWNLOAD_ENABLED=1
YTDLP_PATH=/usr/local/bin/yt-dlp
YTDLP_TIMEOUT=180
YTDLP_COOKIES_FILE=/home/mediabot/.config/yt-dlp/youtube.cookies.txt
YTDLP_REMOTE_COMPONENTS=ejs:github
```

The cookies file must stay outside Git and public snapshots.

After configuration, validate from IRC:

```text
m radiocheck
m radiocache
m radioqueue
m song
m listeners
```

See:

- [Radio integration](Radio)

---

## Optional: enable Prometheus/Grafana monitoring

Prometheus/Grafana support is optional and enabled per Mediabot instance.

In the instance configuration file, enable metrics:

```ini
[metrics]
METRICS_ENABLED=1
METRICS_BIND=127.0.0.1
METRICS_PORT=9108
```

When several Mediabot instances run on the same host, use a different metrics port for each metrics-enabled instance.

Validate the endpoint:

```bash
curl -s http://127.0.0.1:9108/metrics | grep '^mediabot_'
```

Then configure Prometheus to scrape the endpoint and import the hourly dashboard from:

```text
contrib/grafana/grafana_mediabot_community_hourly_v3.json
```

See:

- [Monitoring with Prometheus and Grafana](Monitoring-with-Prometheus-and-Grafana)


## 12. Start in foreground

Start in foreground first, using your actual configuration file:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

./mediabot.pl --conf=your_config_file.conf
```

For a default single-instance setup, this is usually:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

./mediabot.pl --conf=mediabot.conf
```

For another instance, use that instance's own directory and configuration file, for example:

```bash
cd /home/mediabot/mediabot3 || exit 1

./mediabot.pl --conf=mbundernet.conf
```

The old `./start` helper has been moved to `tools/legacy/` and should no longer be used as the primary startup method.

Do not daemonize until foreground startup is clean.

Watch for:

- Perl warnings;
- DB connection errors;
- missing Perl modules;
- IRC connection failures;
- charset warnings;
- `Wide character in syswrite`;
- missing config keys;
- failed NickServ/CService auth.

---

## 13. First IRC validation

From IRC, test basic behavior:

```text
<prefix>help
<prefix>version
<prefix>uptime
```

The prefix is `MAIN_PROG_CMD_CHAR` from `[main]`.

Examples:

```text
!help
.help
m help
```

depending on the instance.

---

## 14. Register and login

When the bot has joined the IRC server, the first registration/login steps must be done in private message to the bot.

Example with a bot nick named `mediabot`:

```text
/msg mediabot register <user> <password>
/msg mediabot login <user> <password>
```

Then verify the authenticated identity with the normal command prefix:

```text
<prefix>whoami
```

Example:

```text
m whoami
```

or, depending on the instance prefix:

```text
!whoami
.whoami
```

Then verify privileged commands according to your level.

---

## 15. Partyline validation

Make sure `[main]` contains:

```ini
PARTYLINE_PORT=23456
PARTYLINE_EVAL_ENABLED=0
PARTYLINE_STATUS_JSON=/home/mediabot/mediabot_v3/run/partyline_sessions.json
```

Connect locally:

```bash
telnet 127.0.0.1 23456
```

Useful commands:

```text
.help
.stat
.console 3
.floodstatus
.netsplit
```

Keep `PARTYLINE_EVAL_ENABLED=0` unless you fully understand and accept the risk.

See:

- [Partyline](Partyline)

---

## 16. Optional metrics validation

If metrics are enabled:

```ini
[metrics]
METRICS_ENABLED=1
METRICS_BIND=127.0.0.1
METRICS_PORT=9108
```

Validate:

```bash
curl -s http://127.0.0.1:9108/metrics | head
```

If multiple bots run on the same host, each one needs a unique metrics port.

---

## 17. Running with systemd

Once foreground startup and tests are clean, the recommended runtime supervisor is **systemd**.

The old root-level scripts such as `start`, `stop`, and `daemon` are legacy helpers. They may be kept under `tools/legacy/`, but they are not the preferred production runtime method.

Mediabot should run in the foreground under systemd. Do **not** use `--daemon` in the systemd service.

### Single-instance model

Most installations have one instance:

```text
/home/mediabot/mediabot_v3
/home/mediabot/mediabot_v3/mediabot.conf
```

Example environment file:

```text
/etc/default/mediabot-dev
```

```bash
BOT_DIR=/home/mediabot/mediabot_v3
BOT_BIN=/home/mediabot/mediabot_v3/mediabot.pl
BOT_CONF=/home/mediabot/mediabot_v3/mediabot.conf
```

Start it with:

```bash
systemctl start mediabot@dev
systemctl status mediabot@dev --no-pager
journalctl -u mediabot@dev -f
```

### Multi-instance model

Each instance can keep its own project directory and its own config file at the root of that directory.

Example:

```text
/home/mediabot/mediabot_v3  -> dev instance,      mediabot.conf
/home/mediabot/mediabot3    -> Undernet instance, mbundernet.conf
```

Matching environment files:

```text
/etc/default/mediabot-dev
/etc/default/mediabot-undernet
```

Example Undernet-style instance:

```bash
BOT_DIR=/home/mediabot/mediabot3
BOT_BIN=/home/mediabot/mediabot3/mediabot.pl
BOT_CONF=/home/mediabot/mediabot3/mbundernet.conf
```

Start both instances:

```bash
systemctl start mediabot@dev
systemctl start mediabot@undernet
```

### Temporary pause

During maintenance, stop an instance and schedule a delayed restart:

```bash
systemctl stop mediabot@dev

systemd-run \
  --unit=mediabot-resume-dev \
  --on-active=10m \
  /bin/systemctl start mediabot@dev
```

If the repository includes `tools/dev/mbctl`, the same operation can be done with:

```bash
tools/dev/mbctl dev pause 10m
```

See:

- [Running with systemd](Running-with-systemd)

---

## 18. Existing production instances

Do not overwrite a production `mediabot.conf` with the sample.

Instead:

1. compare it with `mediabot.sample.conf`;
2. add missing runtime keys carefully;
3. preserve instance-specific values:
   - DB name/user/password;
   - IRC network/nick/server password;
   - charset mode;
   - log/PID paths;
   - retention settings;
   - Partyline port/status path;
   - metrics bind/port;
   - radio settings;
   - API keys.

Historical Undernet databases may require special care around `CHARSET_MODE` and retention settings.

---

## 19. Common install problems

### Missing DBI driver

Example:

```text
Can't locate DBD/mysql.pm
```

Install the driver package:

```bash
apt install -y libdbd-mariadb-perl libdbd-mysql-perl
```

### MariaDB localhost/port error

Some drivers do not accept `port=3306` with `host=localhost`.

If this appears in tooling, use the hardened current tools and check your driver packages.

### Charset issues

Fresh installs should use:

```ini
CHARSET_MODE=utf8mb4
```

Legacy instances may need `latin1` or `off`.

### Wide character in syswrite

This was fixed for Partyline console output, but if it appears again, check:

- Partyline console hooks;
- raw socket writes;
- Unicode text sent without encoding at the transport boundary.

### Unknown channel for mixed-case channel

Mixed-case channel handling has been fixed for `chanset`, but if a similar issue appears elsewhere, compare exact-case and lowercase channel cache access.

---

## See also

- [Configuration](Configuration)
- [Database model](Database-model)
- [Testing](Testing)
- [Partyline](Partyline)
- [Troubleshooting](Troubleshooting)
- [Release and upgrade notes](Release-and-upgrade-notes)
