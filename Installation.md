# Installation

This page describes how to install **Mediabot** on a **fresh Debian 13** system.

It is written for the **3.1 stable release** first, and then explains how the **3.2-dev** development line differs.

---

## Which installation path should I use?

### Stable release (`3.1`)
Choose this if you want:
- the stable release
- the documented installation path
- a release tarball-based install

Use the release tarball for this path.

### Development version (`3.2-dev`)
Choose this if you want:
- the latest work in progress
- the Git development tree
- changes that may land before the next stable release

Use `git clone` for this path.

---

## Supported baseline for this documentation

This installation page is based on a **fresh Debian 13** validation path.

It assumes:
- a clean Debian 13 system
- root or sudo access
- MariaDB/MySQL available locally
- basic internet access for Perl module installation
- Chromium available as a runtime dependency for some modern URL-title handling cases

---

## Runtime requirements

Mediabot depends on:
- Perl
- CPAN
- GCC / make toolchain
- MariaDB/MySQL client tools
- a reachable MariaDB/MySQL server
- Chromium (runtime dependency for some JS-heavy URL title extraction cases)

The install flow also uses:
- `curl`
- `wget`
- `tar`

---

## Recommended system packages

On Debian 13, install at least:

```bash
sudo apt update
sudo apt install -y \
  git \
  perl \
  cpanminus \
  make \
  gcc \
  curl \
  wget \
  tar \
  mariadb-server \
  mariadb-client \
  libdbd-mariadb-perl \
  chromium \
  sudo
```

### Notes
- `chromium` is recommended because the bot can use it at runtime for difficult modern pages (for example some JavaScript-heavy URL title extraction paths).
- The Perl install scripts bundled with the project still use CPAN logic internally, so having a working Perl build environment matters.

---

## Stable release install (`3.1`)

### 1. Download the release tarball
Example:

```bash
wget https://example.invalid/path/to/mediabot_v3-3.1.tar.gz
tar xzf mediabot_v3-3.1.tar.gz
cd mediabot_v3-3.1
```

Replace the URL above with the actual release asset location.

### 2. Run the installer
Start the guided installer:

```bash
./configure
```

The installer will:
- check required binaries
- ask where to write `mediabot.conf`
- create the database schema
- create/update the database user
- install Perl modules
- continue with bot configuration

### 3. Follow the prompts carefully
During `./configure`, you will typically provide:
- config file path
- command prefix
- database name
- database host
- database root user
- database root password
- bot DB user/password

### 4. Start the bot
Once installation is complete:

```bash
./start
```

Or in background mode:

```bash
./daemon
```

---

## Development install (`3.2-dev`)

### 1. Clone the repository
```bash
git clone https://github.com/teuk/mediabot_v3.git
cd mediabot_v3
```

### 2. Check out the intended development branch/state
Use the branch or tag you want to test.

### 3. Run the same guided installer
```bash
./configure
```

### 4. Start the bot
```bash
./start
```

or:

```bash
./daemon
```

---

## What `./configure` does

The guided installer is not just a cosmetic wrapper.

It currently chains several important steps:
- prerequisite checks
- database creation
- schema loading
- DB user creation/update
- Perl module installation
- configuration writing

That means a “successful configure” should be treated as a meaningful installation milestone.

---

## Database notes

Mediabot expects a working MariaDB/MySQL backend.

The installer will:
- create the target database
- load the schema
- create/update the application DB user
- write DB credentials into `mediabot.conf`

### Important
Use a local MariaDB/MySQL instance unless you explicitly know you want remote DB access.

---

## Perl module installation notes

Perl modules are installed through the project’s install scripts.

### Important behavior
The install path was hardened for fresh Debian 13 testing, but a few practical realities still matter:

- some upstream CPAN distributions have flaky tests
- the bundled installer avoids depending on those tests passing
- Hailo is handled with a dedicated fallback path
- the install must still complete with the expected modules visible to the same Perl runtime used by Mediabot

### If installation seems to stall
You can follow the Perl install log from another terminal.

Depending on where you launch the script from, the most useful file is usually:

```bash
tail -f install/cpan_install_details.log
```

or, if already inside the install directory:

```bash
tail -f cpan_install_details.log
```

---

## Hailo note

Hailo is a special case in the dependency flow.

Why:
- its standard CPAN installation path may fail even when manual build/install works
- the project install logic therefore includes a dedicated fallback approach for it

### Practical consequence
Do not panic if the installer mentions a CPAN failure for Hailo before its fallback path takes over.

What matters is the **final verification result**, not the first failed attempt.

---

## Chromium note

Chromium is a runtime dependency for some modern URL-title handling cases.

This is not just a “nice to have” package.

Without it:
- some simple URLs may still resolve fine
- but some modern sites may fail to expose useful titles through static HTTP fetches alone

If you want the bot’s modern URL-title behavior to match the expected 3.1 feature set, install Chromium.

---

## Starting and stopping the bot

### Start in foreground
```bash
./start
```

### Start in background
```bash
./daemon
```

### Stop
```bash
./stop
```

### Restart
Depending on your workflow, restart may be done through:
- IRC admin commands
- partyline admin commands
- your wrapper/service flow

See:
- [[Private-and-admin-commands]]
- [[Partyline]]

---

## First validation after install

After installation, validate the basics in this order:

### 1. Syntax sanity
```bash
perl -c mediabot.pl
```

### 2. Start the bot
```bash
./start
```

### 3. Confirm:
- config loads
- DB connection works
- bot connects to IRC
- joins expected channels
- no missing Perl module error appears

### 4. Test a few commands
At minimum:
- version
- help
- status
- auth/login path if applicable
- one or two admin commands if you are validating full deployment

---

## Optional live test framework

The project also includes a live test path for deeper validation.

That is more advanced and should be documented separately in:

- [[Testing]]

---

## Common problems

### Missing Perl module in `@INC`
Symptom:
- `Can't locate Some/Module.pm in @INC`

Cause:
- Perl dependency install incomplete
- wrong Perl runtime/path
- install script stopped before completion

Action:
- rerun the Perl dependency install
- confirm the missing module with:
  ```bash
  perl -MSome::Module -e 'print "OK\n"'
  ```

### CPAN install failure
Symptom:
- installer reports a module install failure

Action:
- inspect `cpan_install_details.log`
- confirm whether the failing module is:
  - actually required at runtime
  - already handled by fallback logic
  - missing after final verification

### Bot starts but some URL titles do not work
Action:
- verify Chromium is installed
- verify runtime/path expectations
- check debug logs if URL-title handlers are enabled

### DB schema or migration mismatch
Action:
- verify you are using the correct release schema for the installed code
- for upgrades, consult:
  - [[Release-and-upgrade-notes]]

---

## Recommended next step

After installation, continue with:

**[[Configuration]]**
