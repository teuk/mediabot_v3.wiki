# Testing

This page documents how to validate Mediabot during development, before release, and after a fresh installation.

It is based on the real validation work done during the **3.1** release preparation cycle, including testing on a **fresh Debian 13** system.

The goal is to make testing:
- repeatable
- understandable
- useful for both operators and contributors

---

## Testing philosophy

Mediabot should not be considered “validated” just because:
- it starts once
- it works on an old server
- one or two commands respond

A good validation path should cover:

- syntax
- dependency visibility
- database readiness
- startup behavior
- IRC connection
- authentication paths
- key admin/runtime paths
- optional live test framework validation

---

# Testing levels

The testing strategy can be split into four levels:

## Level 1 — Static sanity
Basic checks before runtime:
- Perl syntax
- file presence
- dependency visibility

## Level 2 — Startup validation
Can the bot:
- load config
- connect to DB
- connect to IRC
- initialize channel state
- start correctly in foreground/daemon mode

## Level 3 — Functional spot checks
Can the bot:
- answer basic commands
- authenticate users
- rehash/restart correctly
- handle nicklist state
- perform representative admin actions

## Level 4 — Live test framework
Can the bot pass scripted live checks against a real IRC server and test database.

---

# Level 1 — Static sanity checks

## Perl syntax checks

Run:

```bash
perl -c mediabot.pl
```

You can also check specific modules when debugging:

```bash
perl -c Mediabot/Partyline.pm
perl -c Mediabot/AdminCommands.pm
perl -c Mediabot/LoginCommands.pm
perl -c Mediabot/External.pm
```

### Goal
Catch:
- syntax errors
- missing imports
- broken refactors
- strict/warnings failures

---

## Perl dependency visibility

To confirm a module is visible to the same Perl runtime used by the bot:

```bash
perl -MIO::Async::Loop -e 'print "OK\n"'
perl -MIO::Async::Timer::Periodic -e 'print "OK\n"'
perl -MNet::Async::IRC -e 'print "OK\n"'
perl -MHailo -e 'print "OK\n"'
perl -MJSON::MaybeXS -e 'print "OK\n"'
```

### Goal
Avoid the classic trap where installation looked successful but the runtime still cannot see a required module.

---

## Runtime dependency checks

### Chromium
Check that Chromium is present:

```bash
which chromium
```

### Goal
Modern URL-title handlers may depend on Chromium for some JavaScript-heavy pages.

---

# Level 2 — Startup validation

## Foreground startup

Run:

```bash
./start
```

### What to verify
- configuration loads
- DB connection works
- channel objects populate
- Partyline initializes if configured
- IRC connection succeeds
- expected channels are joined
- no missing module/runtime error appears

### What to watch in logs
- config file path
- selected network/server
- DB connection
- join messages
- nicklist initialization / `NAMES` handling

---

## Daemon startup

Run:

```bash
./daemon
```

Then inspect logs:

```bash
tail -f mediabot.log
```

### What to verify
- PID file created correctly
- daemon process survives launch
- startup sequence still works
- no foreground-only assumptions break runtime behavior

---

## Stop path

Run:

```bash
./stop
```

### Goal
Confirm the bot stops cleanly and that PID handling is sane.

---

# Level 3 — Functional spot checks

These are the manual checks that should be done after a fresh install or before a release.

## Basic command checks
At minimum, test:
- `help`
- `version`
- `status`

### Example
```text
m help
m version
m status
```

---

## Authentication checks

Test at least:
- login with unknown user
- login with bad password
- login with valid credentials
- `whoami`
- logout if used

### Goal
Confirm the auth path behaves sanely and does not crash on edge cases.

---

## Rehash check

Test:

```text
m rehash
```

or from Partyline:

```text
.rehash
```

### What to verify
- success message appears
- runtime state is actually refreshed
- logger/debug/channel state reflects the rehash

---

## Restart check

Test the restart path you actually use operationally:
- IRC admin command
- Partyline
- wrapper/service path

### What to verify
- bot quits cleanly
- restart wrapper path is correct
- bot comes back with the intended config
- server override logic works if testing jump/restart variants

---

## Jump check

If your deployment uses server jumping, explicitly test:
- jump to current test server
- reconnect path
- config propagation
- wrapper invocation

---

## Nicklist checks

Test:
- `nicklist`
- `rnick`
- one or more nick changes in the channel
- rehash followed by nicklist-related commands

### Goal
Confirm the nicklist cache remains correct and coherent.

---

## Partyline checks

At minimum:
- connect to Partyline
- authenticate
- run `.help`
- run `.stat`
- run `.rehash`
- run `.restart` if part of your workflow
- run `.die [msg]` only if you intentionally want to validate stop behavior

### Goal
Confirm Partyline is a real operational control surface, not a decorative feature.

---

# Level 4 — Live test framework

Mediabot includes a live test path intended for deeper validation.

This is useful:
- before release
- after large refactors
- when validating a fresh environment

---

## Running the live test framework

Typical example:

```bash
perl t/test_live.pl --server teuk.org --channel '#testchan' --verbose
```

Adjust:
- server
- channel
- test environment
as needed for your setup.

---

## What the live test framework does

A successful run typically includes steps such as:
- checking IRC connectivity
- creating a temporary test database
- loading the test schema
- generating a test config
- connecting a spy/test client
- launching the bot subprocess
- waiting for the bot to join the target channel
- running scripted test files

---

## What it is good at catching

The live test framework is especially useful for catching:
- broken auth flows
- schema/test-schema drift
- startup regressions
- command routing regressions
- bot quit/restart surprises
- runtime behavior that “looks fine manually” but fails in a scripted sequence

---

## Live test framework caveats

The test framework is only useful if:
- its schema matches the current code expectations
- its auth assumptions are aligned with the bot
- its test config matches the intended runtime behavior

During the 3.1 cycle, this framework itself needed fixes.
So treat it as code that also deserves maintenance, not as an untouchable oracle.

---

# Fresh Debian 13 validation checklist

This is the practical checklist that should be used before calling a fresh install “good”.

## Install phase
- [ ] required system packages installed
- [ ] `./configure` completes
- [ ] database created
- [ ] DB user created
- [ ] Perl dependencies installed
- [ ] Chromium present
- [ ] Hailo visible to runtime if required

## Static validation
- [ ] `perl -c mediabot.pl`
- [ ] key modules compile cleanly

## Runtime validation
- [ ] `./start` works
- [ ] `./daemon` works
- [ ] bot connects to IRC
- [ ] expected channels join
- [ ] no missing Perl module at runtime

## Functional validation
- [ ] `help`
- [ ] `version`
- [ ] `status`
- [ ] auth path
- [ ] rehash
- [ ] restart
- [ ] nicklist/rnick
- [ ] Partyline basic path

## Optional deep validation
- [ ] `t/test_live.pl` passes

---

# Recommended release validation checklist

Before cutting a stable release, the minimum recommended validation is:

- [ ] fresh install path reviewed
- [ ] syntax checks pass
- [ ] dependency visibility checks pass
- [ ] foreground startup works
- [ ] daemon startup works
- [ ] rehash works
- [ ] restart works
- [ ] auth path works
- [ ] Partyline basic admin flow works
- [ ] representative public commands work
- [ ] representative admin commands work
- [ ] live test framework passes or known failures are explicitly understood

---

# Suggested testing workflow for contributors

If you are making code changes, use this order:

1. `perl -c` on touched files
2. `perl -c mediabot.pl`
3. foreground startup
4. one or two representative manual command checks
5. live test framework if the change affects routing, auth, install, or runtime state

That order catches problems quickly without turning every small change into a giant ritual.

---

# When not to trust a test result

Do not over-trust a positive result if:
- the environment is old and heavily customized
- dependencies were already present from older work
- the database already had manual fixes applied
- only one command was tested
- restart/jump/rehash paths were not exercised

That is exactly why fresh-system validation was so useful during the 3.1 cycle.

---

# Related pages

- [[Installation]]
- [[Troubleshooting]]
- [[Partyline]]
- [[Release-and-upgrade-notes]]
