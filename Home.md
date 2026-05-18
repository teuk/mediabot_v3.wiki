# Mediabot v3

Welcome to the official wiki for **Mediabot**.

Mediabot is a multi-purpose IRC bot written in Perl, designed to handle day-to-day IRC channel administration, user and channel management, command dispatching, analytics, utility commands, media helpers, and various custom features that have grown around real-world use over time.

This wiki is the documentation hub for the project.

---

## Current release status

- **Stable release:** `3.1`
- **Current development line:** `3.2-dev`

The project now follows a simple versioning rule:

- **odd minor versions** are **stable releases**
- **even minor versions** are **development / beta lines**

Examples:
- `3.1` = stable release
- `3.2-dev` = current development branch
- `3.3` = next stable release

This distinction matters when choosing how to install the bot.

---

## Stable release vs development version

### Stable release (`3.1`)
Choose the stable release if you want:
- a tested release package
- a documented installation path
- a predictable baseline for deployment

The stable release is intended to be installed from the release tarball.

### Development line (`3.2-dev`)
Choose the development line if you want:
- the latest work in progress
- fixes and changes that may not yet be fully documented
- the Git version of the project

The development version is intended to be used from the Git repository.

---

## Start here

### Installation
If you want to install Mediabot from scratch, start here:

- [[Installation]]

This page explains:
- Debian 13 fresh install
- database setup
- Perl module installation
- Hailo fallback behavior
- Chromium runtime dependency
- stable release vs development install path

### Configuration
If you already installed the bot and want to understand the config:

- [[Configuration]]

### Public IRC commands
If you want to know what users can do in channels:

- [[Public-commands]]

### Private and admin commands
If you want to manage the bot through private messages and privileged commands:

- [[Private-and-admin-commands]]

### Partyline
If you want to use the TCP admin interface:

- [[Partyline]]

### Troubleshooting
If something goes wrong during install, startup, or runtime:

- [[Troubleshooting]]

### Release and upgrade notes
If you want to understand the release policy and upgrade path:

- [[Release-and-upgrade-notes]]

---

## What Mediabot can do

Depending on configuration and enabled features, Mediabot can handle:

- IRC administration and moderation
- user and hostmask management
- channel registration and channel settings
- database-backed public commands
- analytics and activity/statistics helpers
- URL title handling
- media helpers (YouTube, TMDB, music/radio-related helpers)
- timers and runtime administration
- partyline-based remote administration
- various utility and conversational commands

The exact command set is documented in the command pages of this wiki.

---

## Recommended reading order

If you are new to the project, this is the best order:

1. [[Installation]]
2. [[Configuration]]
3. [[Public-commands]]
4. [[Private-and-admin-commands]]
5. [[Partyline]]
6. [[Troubleshooting]]
7. [[Release-and-upgrade-notes]]

---

## Notes for contributors and operators

If you are working on the bot rather than only using it, the most useful pages after installation are:

- [[Testing]]
- [[Database-model]]
- [[Troubleshooting]]
- [[Release-and-upgrade-notes]]

These pages are especially important when preparing a new release or validating the bot on a fresh system.

---

## Project philosophy for 3.1 and beyond

The goal is not just to keep adding features.

The goal is to make Mediabot:
- installable on a fresh system
- maintainable
- understandable
- documented
- releasable without guesswork

That is why this wiki is being rebuilt around the real code and the real install/release workflow.

---

## Next step

If you are here to install Mediabot, go directly to:

**[[Installation]]**

## Command documentation

- [Public commands](Public-commands)
- [Private and admin commands](Private-and-admin-commands)
- [Command level index](Command-level-index)
- [Command documentation audit](Command-documentation-audit)

