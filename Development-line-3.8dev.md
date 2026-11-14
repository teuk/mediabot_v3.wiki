# Development line 3.8dev

Reviewed on 14 November 2026. Stable **3.7** is the published release;
**3.8dev** is the moving development branch. Choose deliberately in [Installation](Installation).

## Identify the source

As the dedicated unprivileged account, in a new directory:

```bash
cd /home/mediabot || exit 1
git clone https://github.com/teuk/mediabot_v3.git
cd mediabot_v3 || exit 1
git rev-parse HEAD
git status --short
cat VERSION
grep -Eq '^3\.8dev-' VERSION
```

Record the full commit alongside test reports. A later branch tip is a different
candidate. Keep development configuration, database and writable state separate
from production.

## What this line is working on

The current source includes continued fixes to command targets, confirmed database
outcomes, output pacing, HTTP/worker cleanup and flood-setting validation. It also
contains a disposable qualification runner with dependency inventory, native local
IRC journeys, fault injection, saturation and bounded endurance assessment.

Use [the source changelog](https://github.com/teuk/mediabot_v3/blob/master/CHANGELOG.md)
for individual changes and [the qualification roadmap](https://github.com/teuk/mediabot_v3/blob/master/docs/QUALIFICATION_ROADMAP.md)
for the evidence and remaining limits. These moving links are navigation aids;
retain your exact tested commit for reproducibility.

## Validate the candidate

Follow [Testing](Testing) for dependencies and the targeted, fast and full lanes.
The ordinary test runner tests the working tree. The qualification runner snapshots
**committed HEAD**; it does not qualify uncommitted fixes. Neither test totals nor a
passing local socket fixture replace observation of an installed IRC instance.

## Evaluate a feature

1. Back up configuration, database and durable feature state.
2. Follow the target revision's migration order and strict drift checks.
3. Configure prerequisites before enabling a chanset or plugin policy.
4. Start with one test channel and inspect the application log.
5. Keep the previous compatible source/config/database recovery path.

Source updates do not grant plugin capabilities or enable chansets automatically.
See [Release and upgrade notes](Release-and-upgrade-notes), [Configuration](Configuration)
and [Chansets](Chansets). The [3.6dev page](Development-line-3.6dev) is historical.
