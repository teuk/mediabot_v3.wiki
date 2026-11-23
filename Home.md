# Mediabot v3 documentation

Mediabot is an IRC community bot with channel administration, persistent MariaDB-backed memory, social analytics, optional AI features, radio tooling, a web console, Prometheus metrics and a TCP/DCC Partyline.

This wiki documents two supported source lines:

| Line | Status | Use it when |
| --- | --- | --- |
| **3.7** | Current stable release | You want a production installation with a fixed, published source archive. |
| **3.8dev** | Current development line | You are testing current development or contributing to the project. |

The commands shown throughout the wiki use `!` as the example IRC prefix:

```irc
!help
!tellme Explain IRC channel modes
!chanset #channel +Games
```

The real prefix is set by `MAIN_PROG_CMD_CHAR`. Replace `!` only when your instance deliberately uses another prefix. Partyline commands are different and retain their leading dot, for example `.status`.

> Installation and test guidance reviewed on 14 November 2026 against stable 3.7 and development 3.8dev. Individual command pages retain their own audit dates; they are not a fresh audit of every current command.

## Choose your path

### Install Mediabot for the first time

Start with [Installation](Installation). It has two separate paths:

- install the current **stable 3.7** release from a verified release archive;
- install **3.8dev** from the current Git development branch.

Continue with [Configuration](Configuration), [Chansets](Chansets) and [Running with systemd](Running-with-systemd).

### Upgrade an existing instance

Do not load the fresh schema over an existing database. Follow [Release and upgrade notes](Release-and-upgrade-notes), then use the ordered workflow in [Database migrations](Database-migrations).

### Use the bot on IRC

Start with [Using Mediabot](Using-Mediabot), then browse:

- [Public commands](Public-commands) for task-oriented examples;
- [Command reference start page](Commands-start-here) for notation and task navigation;
- [Complete command reference](Command-reference) for the dated command catalogue and parameter links;
- [Access levels](Access-levels) for global roles and per-channel numeric levels;
- [Chansets](Chansets) for per-channel feature switches.

### Operate optional services

| Service | Guide |
| --- | --- |
| mbweb web console | [mbweb console](Mbweb-console) |
| Icecast, Liquidsoap and shared radio requests | [Radio](Radio) |
| Prometheus and Grafana | [Monitoring](Monitoring-with-Prometheus-and-Grafana) |
| TCP/DCC administration console | [Partyline](Partyline) |
| Perl plugins and external scripts | [Developing plugins](Developing-plugins) |

### Diagnose or contribute

- [Troubleshooting](Troubleshooting) starts with a short evidence checklist and routes each problem to the right subsystem.
- [Testing](Testing) explains syntax, focused, fast and full validation lanes.
- [Database model](Database-model) maps the current schema without repeating migration procedures.
- Write your first script in Perl, Python or Tcl with offline tests · [English](Writing-a-Mediabot-script-EN) · [Français](Writing-a-Mediabot-script).
- Try five script commands for text, channel notes and notices · [English](Mediabot-script-recipes-EN) · [Français](Mediabot-script-recipes).
- [Plugin and script bridge](Plugin-and-script-bridge) is the protocol reference for external Perl, Python and Tcl commands.
- [Development line 3.8dev](Development-line-3.8dev) describes the current development-only surface.

## First successful installation

A first installation is complete only when all of these are true:

1. the selected source line is explicit and `VERSION` matches it;
2. `./configure` has generated a private `mediabot.conf`;
3. the database passes strict schema, type and index validation;
4. syntax and the fast test lane pass;
5. the bot connects in the foreground and answers `!version` and `!help`;
6. the systemd instance uses the repository template and passes `systemd-analyze verify`;
7. optional features are enabled one channel at a time through explicit chansets.

The complete commands are in [Installation](Installation). This page intentionally does not duplicate them.

## Design boundaries

- Mediabot never needs to run as `root`.
- Real configuration, API keys, database passwords, tokens, logs and runtime state do not belong in Git.
- Fresh installation and database upgrade are different operations.
- A row in `CHANSET_LIST` registers a capability; it does not enable that capability on every channel.
- Optional HTTP and AI work is bounded so it cannot silently become an unbounded IRC event-loop dependency.
- mbweb observes Mediabot state and is read-only by default; it is not a general bot-control API.

## Project links

- [Source repository](https://github.com/teuk/mediabot_v3)
- [Mediabot 3.7 release](https://github.com/teuk/mediabot_v3/releases/tag/3.7)
- [Issues](https://github.com/teuk/mediabot_v3/issues)
- [Discussions](https://github.com/teuk/mediabot_v3/discussions)

Project channels: `#i/o` on EpiKnet and Libera.Chat (TLS port `6697`). The Libera instance uses a separate private console; do not send credentials or administration transcripts to the public project channel.
