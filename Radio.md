# Radio

Mediabot can expose a shared radio catalogue and Liquidsoap request queue to IRC. Radio is optional: finish the core installation first, then enable it only on the channels that need it.

## Availability

The current shared radio service described here belongs to the **3.6dev** line. Stable 3.5 operators should keep the radio integration shipped with their release and consult its tagged source documentation before changing the service.

## Architecture

- Mediabot performs IRC account and channel authorization.
- `contrib/radio_service.py` is the central HTTP API.
- MariaDB stores the shared `MP3` catalogue.
- `/var/lib/mediabot-radio` stores private service state.
- Liquidsoap owns playback and its pending queue.
- Icecast exposes the stream and current title.

Remote instances use the authenticated HTTP API; never expose a Liquidsoap control socket over the network.

## Install the central service

On the radio host, from a 3.6dev checkout:

```bash
cd /home/mediabot/mediabot_v3
sudo install -d -o mediabot -g mediabot -m 0750 /var/lib/mediabot-radio
sudo -u mediabot python3 contrib/radio_init.py
sudo -u mediabot python3 contrib/radio_service.py
```

Bind the API to loopback (documented port `8765`) unless it is behind a properly authenticated private proxy. Give every bot instance its own secret token. For production, run the service under systemd as `mediabot`, with persistent state in `/var/lib/mediabot-radio`.

```bash
curl --fail --silent http://127.0.0.1:8765/health
```

Configure Liquidsoap from the examples shipped in `contrib/` and validate it before restarting. Back up both the MariaDB catalogue and `/var/lib/mediabot-radio`.

## Connect an instance

Set the API URL and instance token in `mediabot.conf`, restart Mediabot, then enable the feature as an Owner:

```text
!chanset +Radio
```

`+RadioPub` independently controls announcements. See [Chansets](Chansets).

## IRC commands

On a `+Radio` channel:

```text
!play Michael Jackson Billie Jean
!play https://www.youtube.com/watch?v=VIDEO_ID
!rplay Radiohead
!queue
!radioqueue
!song
!listeners
```

- `!nextsong` requires an authenticated Administrator or higher.
- `!deltrack <id_mp3>` requires Master or Owner. It archives and blocks the central catalogue entry; it does not delete the file or skip it automatically.

`id_mp3` is the central `MP3.id_mp3`, not a local database identifier. See the generated [Command reference](Command-reference) for every command.

## Safe rollout

1. Back up the catalogue and private state.
2. Update and verify the central API.
3. Verify Liquidsoap and Icecast locally.
4. Update one IRC client and test on a private channel.
5. Update remaining clients.
6. Enable `+Radio`, then `+RadioPub` only if wanted.

Check `mediabot.log` first for IRC authorization/dispatch failures, the radio service journal for API work, Liquidsoap logs for playback, and Icecast status for the stream. `docs/RADIO.md` in the matching source checkout is authoritative for protocol and queue semantics.

## Complete radio syntax

[Radio command reference](Commands-radio) covers public/shared versus local/PM controls, their privileges, all optional labels/paths, queue throttling and cache-prune confirmation.
