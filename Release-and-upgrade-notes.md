# Release and upgrade notes

This page explains the release policy used by Mediabot from the 3.1 cycle onward.

It also documents the difference between a **stable release** and the **current development line**, and gives guidance for upgrades.

---

## Versioning policy

Mediabot now follows a simple and explicit rule:

- **odd minor versions** are **stable releases**
- **even minor versions** are **development / beta lines**

### Examples
- `3.1` = stable release
- `3.2-dev` = current development line
- `3.3` = next stable release

This policy exists to make it immediately clear whether a given version is intended for:
- deployment
- development/testing

---

## Current state

- **Stable release:** `3.1`
- **Current development line after release:** `3.2-dev`

This means:

### If you want stability
Use the **3.1** release tarball.

### If you want the latest work in progress
Use the Git repository on the development line, which continues as **3.2-dev**.

---

## Stable release vs development tree

## Stable release
A stable release is intended to provide:

- a coherent release snapshot
- a documented install path
- a tarball-based installation path
- a public version suitable for deployment

The stable release should be the default recommendation for users.

## Development tree
The development line is intended for:

- active work
- testing
- ongoing fixes and improvements
- features that may not yet be fully documented or frozen

The Git development tree should not be presented as the default installation method for ordinary users once a stable release exists.

---

## Release assets

The recommended stable release asset is:

- `mediabot_v3-3.1.tar.gz`

Optional additional archive format:
- `mediabot_v3-3.1.tar.xz`

### Recommendation
Use:
- **GitHub Releases** as the official release registry
- **teuk.org** as a project site and download mirror / project entry point

This gives:
- a structured release page on GitHub
- a project-controlled mirror and public presentation on your own site

---

## Installation recommendation by audience

## For users
Use the **stable release tarball**.

That is the simplest and clearest supported path.

## For contributors and testers
Use the **Git repository** and follow the development line.

---

## Upgrade philosophy

The goal of the 3.1 release is not only to publish a tarball, but to establish a cleaner release discipline.

That means:
- stable release = documented reference point
- next development line = clearly identified as development
- upgrades should be deliberate and understandable

---

## Upgrading to 3.1

If you are moving to 3.1 from an older development snapshot or pre-release state, you should treat the upgrade as a real review point.

### Before upgrading
- back up the bot tree
- back up the database
- note your current config
- note local customizations
- note any custom scripts or wrappers around startup/restart

### Suggested backup examples
```bash
tar czf /home/backup/mediabot_v3-pre31-code-YYYYMMDD.tar.gz /home/mediabot/mediabot_v3
mysqldump -u root -p mediabot > /home/backup/mediabot-pre31-db-YYYYMMDD.sql
```

### Upgrade checklist
- deploy the 3.1 code or tarball
- verify `mediabot.conf`
- verify Perl dependencies
- verify runtime dependencies such as Chromium
- verify DB schema state
- test startup
- test auth path
- test a few public/admin commands
- test restart / rehash / partyline if used operationally

---

## Upgrade notes for operators

### Database schema
The 3.1 cycle included schema alignment work.
Do not assume an older database state is automatically identical to the release schema.

Pay particular attention to:
- command-related schema changes
- migration helper behavior
- release schema vs older deployed schema assumptions

### Perl dependencies
The install path was improved significantly during Debian 13 fresh-install validation.

Still, after an upgrade, confirm the runtime can see the expected modules with the same Perl used by the bot.

### URL-title behavior
The 3.1 cycle also included improvements around URL title handling and Chromium fallback behavior.
If URL-title support matters to your deployment, verify Chromium is present where expected.

### Partyline / admin runtime behavior
The 3.1 cycle also hardened several runtime admin paths:
- rehash
- restart
- jump
- partyline admin commands

If you rely on admin/runtime control heavily, test these paths explicitly after upgrade.

---

## What changes after 3.1 is cut

Once the 3.1 release is published:

- the **stable public recommendation** becomes `3.1`
- the **live development line** becomes `3.2-dev`

### Practical consequence
The repository README and project messaging should clearly distinguish:

#### Stable
- release tarball
- `3.1`

#### Development
- Git clone
- `3.2-dev`

This distinction should appear in:
- README
- wiki Home
- installation docs
- GitHub release notes
- teuk.org project page

---

## What this means for GitHub

A proper GitHub release for 3.1 should include:

- the `3.1` tag
- release notes
- attached tarball(s)
- summary of notable improvements
- install notes
- link to the wiki

### Recommendation
Prepare the release notes **before** publishing the GitHub release page.

That way publishing becomes a controlled final step instead of a rushed writing session.

---

## What this means for teuk.org

The project website should reflect:

- latest stable release = `3.1`
- development line = `3.2-dev`
- stable release download link
- GitHub repository and wiki
- latest forum/news post about Mediabot

The website should act as:
- project entry point
- mirror
- announcement hub

It should not try to replace the full wiki.

---

## Recommended release order

The cleanest publication order is:

1. finish documentation
2. finalize `README.md`
3. prepare release notes
4. build release tarball
5. create GitHub release
6. update teuk.org
7. publish forum announcement
8. continue development as `3.2-dev`

This order minimizes confusion and keeps public messaging consistent.

---

## Final recommendation

Do not blur the line between:
- release
- development

That distinction is now part of the project’s public structure.

For 3.1 and beyond:

- **stable release** = tarball + docs + release page
- **development line** = Git + ongoing work
