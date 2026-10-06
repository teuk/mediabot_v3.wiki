# Installation

This guide is for a **new installation** on Debian. Choose one source path—stable or development—then follow the shared configuration and validation steps.

If a Mediabot database or instance already exists, stop here and use [Release and upgrade notes](Release-and-upgrade-notes). Never import `install/mediabot.sql` over an existing database.

## Requirements

- Debian 13 is the current tested baseline for a fresh installation.
- Run Mediabot as a dedicated unprivileged Unix account, never as `root`.
- Use MariaDB and the Debian system Perl.
- Install Perl dependencies through the project's CPAN workflow; do not substitute distribution `libdbi-perl` or `libdbd-*` packages.

As `root`:

```bash
apt update
apt install -y \
  sudo git curl wget jq unzip zip ca-certificates \
  perl build-essential make gcc pkg-config \
  mariadb-server mariadb-client libmariadb-dev

systemctl enable --now mariadb.service
adduser mediabot
```

`libmariadb-dev` supplies the headers and `mariadb_config` needed to build `DBD::MariaDB` from CPAN.

Optional packages depend on enabled features:

```bash
apt install -y chromium ffmpeg yt-dlp apache2 nodejs npm prometheus
```

Do not install everything blindly. Chromium, Node.js, Apache, Prometheus, Icecast and Liquidsoap are optional integrations documented on their own pages.

## Path A — install the stable 3.5 release

Use this path for production. Download the published release archive and its manifest from the [Mediabot 3.5 release](https://github.com/teuk/mediabot_v3/releases/tag/3.5).

Expected assets include:

```text
mediabot_v3-3.5.tar.gz
mediabot_v3-3.5.tar.xz
mediabot_v3-3.5-SHA256SUMS
mediabot_v3-3.5-SHA512SUMS
```

As `mediabot`, place one archive and both manifests in `/home/mediabot`, then verify and extract exactly one format:

```bash
cd /home/mediabot || exit 1

sha256sum -c mediabot_v3-3.5-SHA256SUMS
sha512sum -c mediabot_v3-3.5-SHA512SUMS

tar -xzf mediabot_v3-3.5.tar.gz
mv mediabot_v3-3.5 mediabot_v3
cd /home/mediabot/mediabot_v3 || exit 1

test "$(tr -d '\n' < VERSION)" = '3.5'
```

If you choose the `.tar.xz` archive, use `tar -xJf` and do not also extract the `.tar.gz` archive.

Do not use GitHub's automatically generated source ZIP as a substitute for the project's verified release artifacts.

## Path B — install the 3.6 development line

Use this path for testing and contribution. The default Git branch is the active development line, not a stable release.

As `mediabot`:

```bash
cd /home/mediabot || exit 1
git clone https://github.com/teuk/mediabot_v3.git
cd /home/mediabot/mediabot_v3 || exit 1

git status --short
git branch --show-current
cat VERSION
grep -Eq '^3\.6dev-' VERSION
```

Keep development and production in separate directories and separate systemd instances. Do not point two running bots at the same PID file, Partyline status file or IRC identity.

See [Development line 3.6dev](Development-line-3.6dev) before enabling development-only capabilities.

## Configure the new instance

From here, both source paths use the same supported entry point:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
./configure
```

`./configure` generates `mediabot.conf` from `mediabot.sample.conf`, installs and verifies CPAN modules, creates the fresh database and application account, asks for IRC/network data, and performs a strict final audit.

It also applies safe file permissions. Confirm them:

```bash
stat -c '%U:%G %a %n' mediabot.conf
```

Expected owner and mode:

```text
mediabot:mediabot 600 mediabot.conf
```

Review the file without sourcing it:

```bash
vi mediabot.conf
```

At minimum, review `[main]`, `[mysql]`, `[connection]`, the selected network section, `[metrics]`, `[antiflood]`, and every optional provider you intend to use. See [Configuration](Configuration).

## Validate the database

Fresh installation uses the reference schema. Require tables, types and indexes to match:

```bash
perl tools/check_schema_drift.pl \
  --conf=mediabot.conf \
  --strict \
  --types \
  --indexes
```

Any non-zero result is an installation failure. Do not hide it by manually importing migration files intended for older databases.

## Validate the source

Run syntax and the fast lane as `mediabot`:

```bash
perl -I. -c mediabot.pl
perl t/test_commands.pl --fast --progress
```

The complete suite is a release/pre-commit gate, not a routine first-start requirement. See [Testing](Testing).

## First foreground start

Start once outside systemd so configuration and connection errors remain obvious:

```bash
cd /home/mediabot/mediabot_v3 || exit 1
perl mediabot.pl --conf=mediabot.conf
```

In IRC:

```irc
!version
!uptime
!help
!features
```

For the first account, send the registration command **privately**:

```irc
/msg BotNick register OwnerName StrongPassword
```

Then confirm:

```irc
!whoami
!access #channel OwnerName
```

Stop the foreground process cleanly before installing systemd.

## Install the systemd instance

As `mediabot`, using non-interactive sudo when configured:

```bash
cd /home/mediabot/mediabot_v3 || exit 1

sudo ./install/systemd_install.sh \
  --instance dev \
  --bot-dir /home/mediabot/mediabot_v3
```

The helper installs but does not start the instance. Review and activate it:

```bash
sudo systemd-analyze verify /etc/systemd/system/mediabot@.service
sudo systemctl cat mediabot@dev.service --no-pager
sudo systemctl enable --now mediabot@dev.service
sudo systemctl status mediabot@dev.service --no-pager -l
```

For a stable production instance, choose an explicit instance name such as `prod` and keep its directory/config identity consistent.

Application diagnostics come first from the configured application log, normally `mediabot.log`. Use `systemctl status` and the journal for service lifecycle and restart evidence. See [Running with systemd](Running-with-systemd).

## Enable features deliberately

A fresh schema registers available chansets but does not grant every feature to every channel. Inspect before changing anything:

```irc
!features
!help chansets
```

Then enable one feature on one pilot channel, for example:

```irc
!chanset #channel +Games
```

Provider-backed features also require valid configuration. Read [Chansets](Chansets) before enabling Hailo, AI, Spark, Fullop or Radio.

## Optional components

Install these only after the IRC bot is healthy:

- [mbweb console](Mbweb-console)
- [Radio](Radio)
- [Prometheus and Grafana](Monitoring-with-Prometheus-and-Grafana)
- [Partyline](Partyline)
- [Plugins and external scripts](Developing-plugins)

## Completion checklist

- [ ] Stable `3.5` or development `3.6dev` was chosen explicitly.
- [ ] `mediabot.conf` is owned by `mediabot`, mode `0600`, and contains no sample secrets.
- [ ] Strict schema/type/index drift is clean.
- [ ] Perl syntax and the fast lane pass.
- [ ] Foreground IRC connection and `!version` pass.
- [ ] Initial Owner registration was private.
- [ ] The systemd template verifies and the intended instance is active.
- [ ] Optional features are enabled only through reviewed per-channel chansets.
