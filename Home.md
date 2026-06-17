# Mediabot v3

Welcome to the official wiki for **Mediabot v3**.

Mediabot is a multi-purpose IRC bot written in Perl and built around real IRC operations: channel administration, user and channel management, command dispatching, database-backed public commands, URL and media helpers, Partyline administration, monitoring, testing, and long-running bot maintenance.

This wiki is the documentation hub for the project.

---

## Current release status

- Stable release: `3.1`
- Current development line: `3.2-dev`

The project follows a simple versioning rule:

- odd minor versions are stable releases;
- even minor versions are development / beta lines.

Examples:

- `3.1` = stable release;
- `3.2-dev` = current development branch;
- `3.3` = next stable release target.

Use the stable release if you want a predictable install baseline. Use the development line if you want the current work-in-progress version from Git.

---

## Start here

### Installation

If you want to install Mediabot from scratch, start here:

- [Installation](Installation)

This page covers the Debian install path, database setup, Perl modules, runtime dependencies, and release-vs-development installation choices.

### Configuration

If you already installed the bot and want to understand the configuration files and channel feature flags:

- [Configuration](Configuration)

Important runtime flags include:

- `+Games`
- `+AchievementAnnounce`
- `+UrlTitle`
- `+Youtube`
- `+YoutubeSearch`
- `+RandomQuote`
- `+Claude`
- `+NoColors`
- `+AntiFlood`

### Commands

If you want to know what users and operators can do:

- [Public commands](Public-commands)
- [Social features and community analytics](Social-features-and-community-analytics)
- [Private and admin commands](Private-and-admin-commands)
- [Command level index](Command-level-index)

### Operations

For runtime operation and troubleshooting:

- [Running with systemd](Running-with-systemd)
- [Partyline](Partyline)
- [Monitoring with Prometheus and Grafana](Monitoring-with-Prometheus-and-Grafana)
- [Testing](Testing)
- [Troubleshooting](Troubleshooting)

---

<!-- MB298-PLUGIN-DOCS-START -->
### Plugins and external scripts

Mediabot v3 now has two guarded extension models:

- trusted in-process Perl plugins loaded by `Mediabot::PluginManager`;
- trusted external Perl, Python and Tcl scripts routed through `Mediabot::Plugin::ScriptDryRun`.

Start here:

- [Developing plugins](Developing-plugins) — lifecycle, complete skeletons, tests and review checklist;
- [Plugin and script bridge](Plugin-and-script-bridge) — runtime protocol, configuration and operations.

The extension system is disabled by default. External script actions are dry-run by default, real IRC output needs explicit apply and IRC gates, and production routes should remain command-scoped.
<!-- MB298-PLUGIN-DOCS-END -->

## What Mediabot can do

Depending on configuration and enabled features, Mediabot can handle:

- IRC administration and moderation;
- user, hostmask and channel management;
- database-backed public commands;
- URL title handling and media helpers;
- YouTube, TMDB, music and radio-related helpers;
- Partyline-based remote administration;
- Prometheus metrics;
- runtime testing and schema drift validation;
- social and community analytics.

Recent development builds also include a richer social layer:

- `achievements` / `achievs`
- `profil` / `profile`
- `radar`
- `dashboard` / `chanstats`
- `leaderboard` / `lb`
- `chronos` / `chrono` / `timeline`
- `features` / `capabilities` / `caps`
- `observatory` / `obs`
- `mood` / `ambiance`
- `duel`
- `horoscope` / `horo`
- `compat` / `affinity`
- `quotegame` / `qg`

These commands are documented in:

- [Social features and community analytics](Social-features-and-community-analytics)

---

## Recommended reading order

If you are new to the project:

1. [Installation](Installation)
2. [Configuration](Configuration)
3. [Public commands](Public-commands)
4. [Social features and community analytics](Social-features-and-community-analytics)
5. [Private and admin commands](Private-and-admin-commands)
6. [Partyline](Partyline)
7. [Testing](Testing)
8. [Troubleshooting](Troubleshooting)
9. [Release and upgrade notes](Release-and-upgrade-notes)

---

## Notes for contributors and operators

If you are working on the bot rather than only using it, the most useful pages after installation are:

- [Developing plugins](Developing-plugins)
- [Plugin and script bridge](Plugin-and-script-bridge)
- [Testing](Testing)
- [Database model](Database-model)
- [Maintainer command audit](Maintainer-command-audit)
- [Monitoring with Prometheus and Grafana](Monitoring-with-Prometheus-and-Grafana)
- [Release and upgrade notes](Release-and-upgrade-notes)

These pages are especially important when preparing a new release, validating a fresh install, or checking an existing database with the schema drift tools.

---

## Project philosophy for 3.1 and beyond

The goal is not just to keep adding features.

The goal is to make Mediabot:

- installable on a fresh system;
- maintainable;
- understandable;
- documented;
- observable;
- releasable without guesswork.

The wiki should describe the bot as it actually exists: stable install path, current development features, real runtime commands, and the operational practices used to keep it running.

---

## Next step

If you are here to install Mediabot, go directly to:

- [Installation](Installation)

If you are here to explore what the current development version can do:

- [Social features and community analytics](Social-features-and-community-analytics)

(c) TeuK 2019-2026
