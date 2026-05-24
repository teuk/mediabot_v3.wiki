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
4. create `mediabot.conf` from `mediabot.sample.conf`;
5. create/load the database schema;
6. run configuration checks;
7. run syntax checks;
8. run static tests;
9. run live tests when possible;
10. start the bot in foreground;
11. register/login and validate Partyline.

Do not skip validation. Mediabot has many optional features, and a silent missing dependency can show up later as a runtime bug.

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

## 4. Create the configuration file

Start from the sample:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
cp -a mediabot.sample.conf mediabot.conf
chmod 600 mediabot.conf
```

Edit it:

```bash
vi mediabot.conf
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

## 5. Create and load the database

The reference schema is:

```text
install/mediabot.sql
```

For a fresh install, load the schema into an empty database.

### Recommended interactive MariaDB flow

As root or a MariaDB admin user:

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

Update `mediabot.conf` accordingly:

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

Prefer the interactive `SOURCE` method because it makes the charset/session state visible and avoids ambiguity around shell stdin, terminal charset, and redirection behavior.

---

## 6. Fresh install versus migrations

For a **fresh install**, load:

```text
install/mediabot.sql
```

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

## 12. Start in foreground

Start in foreground first:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

./start
```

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

The exact workflow depends on your bot/user setup, but a typical validation sequence is:

```text
<prefix>register <password>
<prefix>login <password>
<prefix>whoami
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

## 17. Daemon mode

Once foreground mode and tests are clean:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

./daemon
```

Stop:

```bash
./stop
```

Restart:

```bash
./mb_restart.sh
```

Use the scripts that match your deployed instance.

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
