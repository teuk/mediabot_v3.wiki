# Mediabot API v3 plugin workshop

[Lire en français](Plugin-workshop-FR) · [Write your first plugin](Writing-a-Mediabot-plugin-v3)

Use the workshop to create a plugin and test how it handles commands,
channel events and replies on a Mediabot **3.8dev** checkout. Use MB1496
([a04b9924][baseline]) or later for the examples below. Run the commands
from the repository root with Mediabot’s [Perl dependencies][setup].
Python examples use `python3`. Tcl examples use `tclsh` and the
`json` and `json::write` modules from Tcllib.

The workshop runs trusted local plugins in an offline runtime. It invokes
the normal command registry, event bus and queue, and captures IRC replies
for comparison.

Start with `--create --verify` to generate a starter package and replay
its fixture using the template's grants. The [first plugin tutorial](Writing-a-Mediabot-plugin-v3#create-and-test-your-own-command)
shows which line to edit and how to update the expected replies.

To get familiar with the manifest and the JSON messages of a command
invocation, start with [Read a plugin’s code](Plugin-code-and-JSON).
Here you’ll work mainly with the workshop’s JSON fixtures.

For an example you can take from the workshop to a live channel, follow
[Deploy Lune](Deploy-the-Lune-Tcl-plugin) · [Français](Deploy-the-Lune-Tcl-plugin-FR).

For a Tcl or Python script that receives a managed response,
follow the [HTTPS tutorial](Read-HTTPS-in-a-Mediabot-script).

The [developer toolkit](Mediabot-script-developer-toolkit) follows a generated `https` command
through `--inspect`, offline testing and an IRC trial.

Build on this tutorial with the [Icebreaker lab](Icebreaker-plugin-lab). Add a conversation topic and start by writing its test.

The [Icebreaker lab](Icebreaker-plugin-lab) goes from a first reply to an IRC trial.
Use `--start` to create and test the starter, edit the code, then use
`--ready` to run your checks and print the development IRC plan.

To hand off the work, [create and import the workshop ZIP](Icebreaker-plugin-lab#7-share-your-plugin-and-its-tests).
The recipient can review the code and replay the same scenarios.

To [verify the received ZIP](Icebreaker-plugin-lab#8-check-the-received-zip-in-one-command), run `--check-bundle`.
Add `--report` to see which fixture and step failed.

## Rehearse a conversation with a plugin

`--chat` keeps the package loaded in one offline workshop.
Type public commands such as `!v3compteur +1`. Spaces separate
arguments. Use `--try --request` to rehearse an event or supply an
argument containing spaces.

Increment twice in `#workshop`, then read the value in `#club`.
The example uses `irc.reply` and `storage.kv`. Its workshop storage
starts empty in each session.

```bash
dialogue=$(mktemp -d)
perl tools/plugin_v3_workshop.pl --chat counter-v3 \
  --directory plugins/examples-v3 --grant irc.reply --grant storage.kv \
  --record "$dialogue/compteur.json"
```

```text
!v3compteur +1
!v3compteur +1
:channel #club
!v3compteur
:channel #workshop
:mode observe
!v3compteur +1
:mode on
!v3compteur
:quit
```

Expect public values of 1, 2, 0 and 2. The command in observe mode runs
silently and the counter stays at 2. `:quit` or end of input records
the commands in order. You can also feed the lines to the console on
standard input to reproduce the demonstration.

Review the captured replies before treating them as a regression test.

```bash
perl tools/plugin_v3_workshop.pl --test counter-v3 \
  --directory plugins/examples-v3 --grant irc.reply --grant storage.kv \
  --fixture "$dialogue/compteur.json"
```

The five steps should pass in a fresh workshop. `:mode` and `:config`
apply to the current channel. `:config {}` restores the manifest
defaults. The [Icebreaker lab][chat-lab] does the same in Perl, Python
or Tcl, including a private NOTICE.

## Try one command and capture a fixture step

Rehearse a public command or a channel event in the same offline
runtime used by `--test`. Repeat `--arg` for each argument. The example returns Lune's
usage notice before it attempts a phase lookup.

```bash
perl tools/plugin_v3_workshop.pl --try lune-tcl-v3 --command moon \
  --arg tomorrow --grant irc.reply --grant irc.notice
```

For a channel, configuration, caller or managed HTTPS response, use a JSON
object with `--request file.json`. Use `-` to read it from standard input.

```bash
perl tools/plugin_v3_workshop.pl --try http-probe-python-v3 \
  --directory plugins/examples-v3/http-check \
  --grant http.fetch --grant irc.reply --request - <<'JSON'
{
  "command": "httpcheck_python",
  "data": {"channel": "#workshop", "nick": "Pablo"},
  "http_response": {"status": 200, "body": "Contact: https://example.org\n"}
}
JSON
```

| Result field | What it shows |
| --- | --- |
| `outcome` | `ran` means the handler completed, `denied` means access was refused and `off` means the channel policy prevented invocation. A script error exits with a nonzero status. |
| `http_requests` | Number of calls to the simulated managed HTTPS service. |
| `step` | Captured IRC replies and the command inputs to review and add to `steps` in a fixture. |

The probe produces one simulated HTTPS call and a `PRIVMSG` containing
`HTTPS 200` and `Contact OK`. With `"mode": "observe"`, it can run with
no public reply. With `"mode": "off"`, it makes zero managed requests
and omits the unused HTTP fixture from the exported step. A refused
invocation includes `expect: "denied"` in that step.

Review the captured reply before using it as a reference. Copy `step`
into an existing fixture or add `--record FILE` to create a one-step
fixture. Recording requires a new path. Run `--test --fixture FILE`
with the same grants to replay it.

The workshop simulates IRC and the managed HTTPS service. Code that opens
its own network connection needs its own stub or a test path that avoids
the call. Use `--test` fixtures to exercise sequences, jobs and storage.

### Rehearse a JOIN and save the result

Use one `command` or `event` field at the top level of `--request`.
This sample uses an event version of `1`. The plugin must declare the
event and receive `events.subscribe`. The JSON includes the channel,
the arriving user's nickname and the greeting setting.

```bash
lab=$(mktemp -d)
captured="$lab/join.test.json"
perl tools/plugin_v3_workshop.pl --try join-notice-python-v3 \
  --directory plugins/examples-v3/join-notice \
  --grant events.subscribe --grant irc.notice --record "$captured" --request - <<'JSON'
{
  "event": "irc.channel.join",
  "mode": "on",
  "data": {"channel": "#workshop", "nick": "Élodie"},
  "config": {"greeting": "Salut"}
}
JSON
cat -- "$captured"
```

Look for `["NOTICE", "Élodie", "Salut, Élodie !"]` in the fixture.
Use the same file and grants to assert that behavior.

```bash
perl tools/plugin_v3_workshop.pl --test join-notice-python-v3 \
  --directory plugins/examples-v3/join-notice \
  --grant events.subscribe --grant irc.notice --fixture "$captured"
```

Expect one passing step. Try a new file in `observe` mode to see
`ran` with no replies, or in `off` mode to see the policy prevent the
handler from running. `self-event` means the script runtime ignored
the bot's own PART or KICK. Use `join-notice-tcl-v3` for the same
exercise in Tcl.

## Find and replay fixture steps

Use `--list-steps` to see the numbers used in failure messages, the
step types and their commands, events or jobs. Event batches show the
number of actions. Listing reads the fixture without mounting the plugin.
Use the same `--directory` and `--fixture` values as in `--test`.

```bash
directory=plugins/examples-v3
scenario="$directory/channel-observer-v3/restart.test.json"
perl tools/plugin_v3_workshop.pl --list-steps channel-observer-v3 \
  --directory "$directory" --fixture "$scenario"
```

This fixture has ten steps. The JOIN is step 3, the `pulse` job is step 5,
and the simulated restart is step 6. Use `--through 6` to run and check the
first six steps in one workshop session, including the writes and policy
that precede the restart.

```bash
grants=(--grant events.subscribe --grant irc.reply --grant irc.channel_message
        --grant scheduler.jobs --grant storage.kv)
perl tools/plugin_v3_workshop.pl --test channel-observer-v3 \
  --directory "$directory" --fixture "$scenario" --through 6 "${grants[@]}"
```

The report shows `steps 1-6 of 10`. Step 6 checks that `Café` and `Thé`
are available after the restart. If a failure reports `Step 7`, compare
`--through 6` and `--through 7` to locate the first failing assertion.
An event batch counts as one step for `--through`. A message such as
`Step 2.4` points to the fourth action inside step 2. After checking
a fix, run the same command with `--through` omitted to verify all ten
steps.

## Keep a JSON test report

`--test --report FILE` saves a JSON report, including on an assertion
failure. Choose a fresh path. The Workshop retains the diagnostic and
the test's exit status.

```bash
report=$(mktemp -d)/lune.json
perl tools/plugin_v3_workshop.pl --test lune-tcl-v3 --through 2 \
  --grant irc.reply --grant irc.notice --report "$report"
cat -- "$report"
```

The Lune scenario has four steps. The report selects the first two and
captures the usage notices from `lune` and `moon`.

| Field | What it contains |
| --- | --- |
| `version`, `package`, `status` | Report format version, package name and overall result of `passed` or `failed`. |
| `total_steps`, `selected_steps` | Number of steps in the fixture and number selected by `--through`, or all steps by default. These counts appear once known. |
| `steps` | Attempted steps, with their original number, kind when known and outcome. `expected_replies` and `captured_replies` hold the IRC reply triplets. |
| `error` | The Workshop diagnostic on failure. A setup error can leave `steps` empty. |

In CI, keep the generated report even if the command fails. This shell
block displays the report and returns the test's exit status.

```bash
report=$(mktemp -d)/workshop.json
status=0
perl tools/plugin_v3_workshop.pl --test lune-tcl-v3 \
  --grant irc.reply --grant irc.notice --report "$report" || status=$?
if test -f "$report"; then
  cat -- "$report"
fi
exit "$status"
```

Use `--fixture` for the scenario input and `--report` for the result.
Review the captured replies before sharing a report.

## 1. Replay the TOPIC example

From the repository root, choose `python` or `tcl` on the first line.
The plugin watches a channel’s topic. When someone clears it, the
plugin reminds the channel of the required text set by its operator.

```bash
language=python
examples=plugins/examples-v3/topic-watch
perl tools/plugin_v3_workshop.pl --test "topic-watch-$language-v3" \
  --directory "$examples" --fixture "$examples/event-batch.test.json" \
  --grant events.subscribe --grant irc.reply
```

Expect `passed 9 offline API v3 command/event step(s).`
The `--directory` option tells the workshop where to find the package.
The `--fixture` option selects the scenario. The two grants allow TOPIC
subscriptions and replies to a channel.

The full fixture also changes channel policies, simulates departures
and a reconnect, and checks the order of the replies.

## 2. Check for a reply at two points

Save the fixture below as `topic-checkpoint.json` in a working
directory. Use its path as the `--fixture` value in the command from
step 1. This fixture provides the channel `#test`, an empty topic
and the required word `Programme`.

```json
{
  "steps": [
    {
      "event_batch": [
        {"policy": "#test", "config": {"required_text": "Programme"}},
        {"event": "irc.channel.topic", "data": {"channel": "#test", "topic": ""}, "expect": "queued"},
        {"checkpoint": {"completed": 0, "replies": []}},
        {"drain": true},
        {"checkpoint": {"completed": 1, "replies": [["PRIVMSG", "#test", "Sujet effacé. Texte attendu : Programme"]]}}
      ],
      "completed": 1,
      "replies": [["PRIVMSG", "#test", "Sujet effacé. Texte attendu : Programme"]]
    }
  ]
}
```

Expect **one passing step**. Within that step, the fixture checks
three points in time.

| Moment | What the workshop checks |
| --- | --- |
| After `event` | `queued` confirms admission to the queue. |
| At the first `checkpoint` | Zero completed handlers and zero replies. The event is already queued. |
| At the second `checkpoint`, after `drain` | One completed handler and one message to `#test`. The final batch result must match. |

Change `"expect": "queued"` to `"expect": "ignored"` and run the test.
Look for `Step 1.2` and `expected 'ignored', saw 'queued'`.
`1.2` means the second action in the first batch. Restore `queued`
for the next exercise.

Add `"mode": "observe"` to the `policy` action. The handler still runs,
while its IRC output is held back. Keep `"completed": 1` and replace both
reply lists after `drain` with `[]`. The first checkpoint stays silent.
Run the test again to check the difference.

## 3. Create and check your package

```bash
perl tools/plugin_v3_workshop.pl --list-templates
perl tools/plugin_v3_workshop.pl --create topic-practice-v3 --template topic --language python
perl tools/plugin_v3_workshop.pl --validate topic-practice-v3 --grant events.subscribe --grant irc.reply
perl tools/plugin_v3_workshop.pl --test topic-practice-v3 --grant events.subscribe --grant irc.reply
```

The command template supports Perl, Python and Tcl. The JOIN, PART,
TOPIC and KICK templates support Python and Tcl and provide a manifest,
a handler and a test fixture. `--validate` checks that the package mounts
in a disabled runtime. `--test` executes the fixture. Add `--directory`
when using a package directory other than `plugins`. Add `--fixture` to
choose a file other than the package’s `workshop.test.json`.

## Action and result reference

Put each `event_batch` in the fixture’s `steps` array. A batch supports
up to 64 actions and requires a mounted event subscription through
`events.subscribe`. Actions run in order. At the end, the workshop
drains the queue and waits for active interpreters.

| Action | Use |
| --- | --- |
| `policy` | Set a channel’s `mode` and optional `config`. The default mode is `on`. The policy carries over to subsequent actions and batches. |
| `event` | Publish an event declared in the manifest. Set optional `version` and `data`. An optional `expect` checks admission immediately. |
| `command` | Call a public command declared by the package under the current channel policy. Optional `data` supplies `channel`, `nick` and `args`. Optional `caller` supplies a stock `role` and an `authenticated` boolean. |
| `{"start_event": true}` | Start the single queued event for an idle Python or Tcl interpreter. Continue the scenario before reading the result. |
| `{"part": "#test"}` | Simulate Mediabot leaving one channel in a Python or Tcl batch. |
| `{"disconnect": true}` | Simulate a disconnect across joined channels in a Python or Tcl batch. The next event or command on a public `#channel` can establish a fresh session and membership. |
| `{"drain": true}` | Process the event queue and wait for active interpreters before the next action. |
| `checkpoint` | Check selected cumulative counts and exact IRC replies at this action. The loop stays idle. |

| `expect` on | Accepted values |
| --- | --- |
| `event` | `queued` enters the queue, `dropped` is refused because the queue is full, and `ignored` is filtered, for example on a channel in `off`. |
| `command` | `accepted` starts the interpreter or completes a Perl handler inline, `denied` is an access refusal, and `package_busy` refuses an authorized call because the package’s interpreter slot is occupied. |

Use `start_event` followed by a competing command to check
`"expect": "package_busy"`. After `drain`, the same command can expect
`accepted`. To test stale output, put `disconnect` after `start_event`
or a started external command. A result from the old session cannot
send a reply into the fresh session.

| Result | Meaning |
| --- | --- |
| `completed` | Successful handler completions. A handler can complete silently in `observe` or after its reply is suppressed. Required at batch end. |
| `dropped` | Events dropped by a full queue. Policy invalidation leaves this counter unchanged. Defaults to zero at batch end. |
| `package_busy` | Requests refused because an interpreter for the package is occupied. Defaults to zero at batch end. |
| `replies` | Ordered triplets of IRC verb, recipient and text. Required at batch end. Use `[]` for silence. |

A checkpoint accepts any non-empty subset of those fields. Its totals
start at the beginning of the batch and carry on through `drain`. On a
mismatch, the workshop reports the step and action numbers.

The workshop also covers standalone commands, events, jobs, storage,
expected failures and simulated restarts. See the [full workshop
reference][reference], the [API v3 contract][api] and the [examples][examples].
For scripts using API v2, see [Diagnose a script offline](Debug-a-script-offline).

[baseline]: https://github.com/teuk/mediabot_v3/commit/a04b99240d0f3810cf0806858b0fc3e47f84664d
[setup]: https://github.com/teuk/mediabot_v3/blob/master/docs/DEVELOPING.md
[reference]: https://github.com/teuk/mediabot_v3/blob/master/docs/PLUGIN_WORKSHOP.md
[api]: https://github.com/teuk/mediabot_v3/blob/master/docs/PLUGIN_API_V3.md
[examples]: https://github.com/teuk/mediabot_v3/tree/master/plugins/examples-v3
[chat-lab]: Icebreaker-plugin-lab
