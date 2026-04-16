# Troubleshooting

This page collects the most common installation, startup, runtime, and administration problems that can affect Mediabot.

It is based on real issues encountered while validating the project on a **fresh Debian 13** system and while preparing the **3.1** release.

The goal is simple:
when something goes wrong, you should not have to guess blindly.

---

## General approach

When troubleshooting Mediabot, start with the basics:

1. confirm the bot can be parsed by Perl
2. confirm required Perl modules are visible to the same Perl runtime
3. confirm the database is reachable
4. confirm the config file is the one you think it is
5. confirm runtime dependencies such as Chromium are actually installed
6. confirm the IRC connection path is correct
7. only then move to feature-specific debugging

---

# Installation problems

## `./configure` fails during database creation

### Typical symptoms
- schema load failure
- MariaDB syntax error
- foreign key failure
- installer aborts during DB stage

### What to check
- database server is running
- root/admin credentials are correct
- the release schema matches the code you are installing
- the target DB user can actually be created or updated

### Notes
During the 3.1 preparation cycle, one issue was caused by a foreign key reference on a column that did not exist in the deployed schema.
That kind of mismatch is exactly why release schema and runtime code must stay aligned.

### Action
- inspect `db_install.log`
- rerun only the DB step if needed
- verify the current `install/mediabot.sql` matches the release code

---

## `./configure` reaches Perl dependency install but later the bot still cannot start

### Typical symptom
The installer appears to complete, but later `./start` fails with a missing Perl module.

### Example
```text
Can't locate Some/Module.pm in @INC
```

### Cause
The dependency install may have:
- failed partway through
- used a different Perl context than the runtime
- completed with one or more modules still missing

### Action
Check the Perl dependency logs:
```bash
tail -f install/cpan_install_details.log
```

Then verify the missing module explicitly:
```bash
perl -MSome::Module -e 'print "OK\n"'
```

If that fails, the runtime still does not see the module.

---

## CPAN install fails on Debian 13

### Typical symptom
A module install step fails even though the build environment looks sane.

### Why this can happen
Some upstream CPAN distributions have flaky or environment-sensitive tests.

### What changed in the 3.1 preparation cycle
The install path was hardened so it does not depend as heavily on fragile upstream test behavior.

### Action
- inspect `install/cpan_install_details.log`
- verify whether the failure is:
  - fatal
  - already handled by fallback logic
  - still present after final verification

---

## Hailo fails during CPAN install

### Typical symptom
The installer reports a failed CPAN attempt for `Hailo`.

### Important
This is not always fatal by itself.

### Why
`Hailo` has a dedicated fallback path in the install logic because its standard CPAN path may fail even when a manual build/install works.

### Action
Do not judge by the first failure message alone.
Judge by the **final verification state**:

```bash
perl -MHailo -e 'print "Hailo OK\n"'
```

If that succeeds, the runtime can see Hailo.

---

# Startup problems

## `./start` fails with `Can't locate ... in @INC`

### Typical symptom
```text
Can't locate Some/Module.pm in @INC
```

### Cause
A required Perl module is missing from the runtime view.

### Action
Check it explicitly:
```bash
perl -MSome::Module -e 'print "OK\n"'
```

If that fails:
- rerun the dependency install
- confirm you are using the same Perl runtime
- inspect the install logs

---

## `./start` fails with a compile error in a module

### Typical symptom
```text
Compilation failed in require at ./mediabot.pl line ...
```

### Action
Run syntax checks directly:

```bash
perl -c mediabot.pl
perl -c Mediabot/SomeModule.pm
```

### Why
This isolates whether the issue is:
- the main entry point
- a specific module
- an import problem
- a strict/warnings issue

---

## The bot starts but does not connect where expected

### What to check
- `mediabot.conf`
- DB-driven network/server selection
- any restart/jump override
- the log lines showing chosen host and port

### Notes
The 3.1 cycle included cleanup around server selection and restart/jump behavior.
If the bot connects somewhere unexpected, confirm:
- config path
- DB network/server values
- command-line overrides

---

## The bot starts but joins no channels

### Typical symptom
The bot connects to IRC but reports:
- no auto-join channels
- or simply stays idle

### What to check
- channel records in the database
- `auto_join` state
- channel configuration
- console channel configuration

### Action
Inspect:
- `CHANNEL`
- bot logs at startup
- `chanlist` / `chaninfo` from admin commands if available

---

# Runtime problems

## `rehash` seems to work but changes are not reflected

### What to check
- whether the changed item lives in config, DB, or both
- whether the relevant runtime state is actually reloaded by the rehash path
- whether the command was run from the intended control path (IRC or Partyline)

### Notes
The rehash/runtime reload path was hardened during the 3.1 cycle, but you should still confirm what changed:
- config file
- channel cache
- logger/debug level
- timers/nicklist behavior

### Action
- run `rehash`
- inspect logs
- validate with one visible effect, not just the success message

---

## Restart works from one context but not from another

### Typical symptom
The bot quits, but does not come back.

### Historical cause
A common cause during the 3.1 work was a restart wrapper being called through a relative path instead of a reliable absolute path.

### What to check
- restart wrapper path
- working directory assumptions
- whether the restart path differs between:
  - IRC admin command
  - partyline
  - service wrapper
  - manual shell use

### Action
Check the logs around restart/jump and verify the resolved restart wrapper path if the code logs it.

---

## Jump changes server incorrectly or does not come back

### What to check
- target server value
- restart wrapper arguments
- config path propagation
- daemon/restart behavior

### Notes
Jump is effectively a special restart path with a new server argument.
Treat it as a restart problem first.

---

# URL-title and web-related problems

## URL titles do not appear for some modern sites

### Typical symptom
A URL is seen in channel but no useful title is returned.

### Cause
Some modern pages do not expose useful metadata through a simple static HTTP fetch.

### Important runtime dependency
Mediabot may rely on **Chromium** for some of these cases.

### Action
Verify Chromium is installed:
```bash
which chromium
```

If it is missing, install it.

---

## URL title is generic/useless

### Typical symptom
Returned title is something like:
- generic site login text
- “Web Player”
- a useless placeholder

### Cause
The page may expose only a shell or login wall in simple fetch mode.

### Action
- verify whether the handler has a Chromium fallback path
- inspect debug logs
- confirm the site is one of the supported/special-cased handlers

---

## Instagram / Spotify / Apple Music title behavior seems inconsistent

### Notes
These families were part of significant hardening work during the 3.1 cycle.

### Action
If one of them regresses:
- enable appropriate debug level
- verify Chromium availability
- inspect handler logs before changing code again

---

# Authentication and account problems

## `login` fails even though the user exists

### What to check
- the bot user exists in `USER`
- hostmask/user state is not causing a different path than expected
- the password is stored in the expected format
- the correct DB is being used

### Action
Verify the user row and related hostmasks.
Then test the auth path in isolation before assuming the runtime is broken.

---

## A registration/auth command crashes or behaves inconsistently

### Cause
This can be caused by:
- helper visibility/import issues
- mismatched schema assumptions
- auth/session edge cases

### Action
- run `perl -c` on the relevant module
- verify helper imports/exports
- reproduce from a clean authenticated vs unauthenticated state

---

## Hostmask-based auth does not work as expected

### What to check
- `USER_HOSTMASK`
- hostmask wildcard syntax
- actual IRC hostmask seen by the bot
- whether the nick/host changed recently

### Action
Compare:
- what the bot logs as your real hostmask
- what is stored in the DB

---

# Partyline problems

## I can connect to Partyline but cannot do anything

### Cause
You are probably not authenticated yet.

### Action
Use:
```text
login <user> <password>
```

---

## Partyline rejects privileged commands

### Typical symptom
`.rehash`, `.restart`, `.die`, or `.raw` are denied.

### Cause
Your user level is not high enough for those commands.

### Action
Use a sufficiently privileged account and verify the bot’s user level model.

---

## Partyline `.restart` behaves differently than expected

### Important note
In the current behavior, a Partyline restart comes back through the restart wrapper and may return in **daemon mode**.

### Action
Treat that as expected unless your local code intentionally changed it.

---

## `.quit` does not do what `.die` does

### Clarification
- `.quit` closes the Partyline session only
- `.die` terminates the bot
- `.restart` restarts the bot

Use the correct command for the desired effect.

---

# Nicklist and channel state problems

## `nicklist` output is wrong or incomplete

### What to check
- whether the bot has completed a `NAMES` cycle
- whether the channel was just joined/parted
- whether the nicklist cache was rebuilt
- whether a rehash/restart happened recently

### Notes
Nicklist handling was significantly improved in the 3.1 cycle, including:
- buffered `NAMES`
- finalization on `RPL_ENDOFNAMES`
- timer-driven refresh behavior

### Action
Check logs around:
- `Buffered NAMES`
- `Finalized NAMES`
- channel join/part timing

---

## `rnick` returns surprising results

### Cause
This usually reflects the current nicklist cache and any exclusion logic in place.

### Action
Check:
- current `nicklist`
- whether the bot nick or caller is excluded in your current code
- whether the nicklist was just refreshed

---

# Database and schema problems

## Command management commands behave strangely

### Example areas
- `holdcmd`
- `showcmd`
- `modcmd`
- `addcmd`
- `chcatcmd`

### Cause
These commands depend on DB schema assumptions being aligned with the current code.

### Action
Confirm:
- current schema
- migration state
- DB being used by the runtime

This is especially important when upgrading from older snapshots.

---

## Fresh install works, but upgrade from older deployment behaves oddly

### Cause
Old DB state, local customizations, or older schema assumptions may still exist.

### Action
Before upgrade:
- back up code
- back up DB
- review schema state
- validate command-related tables and admin features explicitly

---

# Useful verification commands

## Syntax
```bash
perl -c mediabot.pl
perl -c Mediabot/SomeModule.pm
```

## Missing Perl module check
```bash
perl -MSome::Module -e 'print "OK\n"'
```

## Chromium check
```bash
which chromium
```

## DB connectivity
Use your usual MySQL/MariaDB client to confirm:
- database exists
- user exists
- credentials work

---

# Final recommendation

When debugging Mediabot, do not change five things at once.

Work in this order:

1. syntax
2. runtime dependencies
3. database connectivity
4. configuration path
5. startup behavior
6. feature-specific behavior

That order will save you time.

---

# Related pages

- [[Installation]]
- [[Configuration]]
- [[Partyline]]
- [[Private-and-admin-commands]]
- [[Release-and-upgrade-notes]]
- [[Testing]]
