# Running Mediabot with systemd

Mediabot ships a template unit so each instance has an explicit directory and config identity.

```text
mediabot@dev.service       -> /etc/default/mediabot-dev
mediabot@undernet.service  -> /etc/default/mediabot-undernet
```

## Install the supported template

```bash
cd /home/mediabot/mediabot_v3 || exit 1

sudo ./install/systemd_install.sh \
  --instance dev \
  --bot-dir /home/mediabot/mediabot_v3
```

The installer is fail-closed: identical files are accepted; divergent files are preserved unless the corresponding explicit replacement flag is used. It does not start or enable the bot.

For an existing instance whose `/etc/default` file must remain untouched:

```bash
sudo ./install/systemd_install.sh \
  --template-only \
  --replace-template
```

## Review the effective contract

```bash
sudo systemd-analyze verify /etc/systemd/system/mediabot@.service
sudo systemctl cat mediabot@dev.service --no-pager
sudo systemctl show mediabot@dev.service \
  -p ExitType \
  -p Restart \
  -p SuccessExitStatus \
  -p RestartPreventExitStatus \
  --no-pager
```

Expected lifecycle values:

```text
ExitType=cgroup
Restart=always
SuccessExitStatus=75
RestartPreventExitStatus=75
```

This contract allows the updater to finish an atomic directory swap before systemd starts the new process, while an explicit `die` remains a final shutdown.

## Start and stop

```bash
sudo systemctl enable --now mediabot@dev.service
sudo systemctl status mediabot@dev.service --no-pager -l

sudo systemctl restart mediabot@dev.service
sudo systemctl stop mediabot@dev.service
```

Use the real instance name. Never guess from the directory name.

## Evidence sources

Use the configured application log first for IRC, database, provider and feature behavior:

```bash
tail -n 120 /home/mediabot/mediabot_v3/mediabot.log
```

Use systemd for process lifecycle:

```bash
sudo systemctl status mediabot@dev.service --no-pager -l
sudo journalctl -u mediabot@dev.service -n 120 --no-pager
```

A green service status proves that a process is running; it does not prove IRC registration, channel join, database drift, provider health or feature output.

## IRC smoke test

```irc
!version
!uptime
!help
!whoami
!features
```

Partyline has its own commands:

```text
.status
.stat
.floodstatus
.netsplit
```

## Multi-instance example

```text
/home/mediabot/mediabot_v3
  config:  mediabot.conf
  unit:    mediabot@dev.service

/home/mediabot/mediabot3
  config:  mbundernet.conf
  unit:    mediabot@undernet.service
```

When the config is not `mediabot.conf`, pass it explicitly at installation:

```bash
sudo ./install/systemd_install.sh \
  --instance undernet \
  --bot-dir /home/mediabot/mediabot3 \
  --bot-conf /home/mediabot/mediabot3/mbundernet.conf
```

Run the helper from the intended source revision. This example creates the instance
definition; it does not enable or start it. An existing divergent definition requires
review before using `--replace-instance`.

Each `/etc/default/mediabot-<instance>` must point `BOT_DIR`, `BOT_BIN` and `BOT_CONF` to the same intended tree.

## Troubleshooting

If the unit fails:

1. run `systemd-analyze verify`;
2. inspect `systemctl cat` and the three path variables;
3. run the exact `ExecStart` command as the `mediabot` user;
4. inspect `mediabot.log` before broad journal searches;
5. confirm config ownership/mode and directory traversal permissions.

See [Troubleshooting](Troubleshooting) for the evidence checklist.
