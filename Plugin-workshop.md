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

## Create and check a package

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

## Run the TOPIC batch

```bash
for language in python tcl; do
  perl tools/plugin_v3_workshop.pl --test "topic-watch-$language-v3" \
    --directory plugins/examples-v3/topic-watch \
    --fixture plugins/examples-v3/topic-watch/event-batch.test.json \
    --grant events.subscribe --grant irc.reply || exit
done
```

The published fixture contains nine steps for each language. It exercises
channel policies, queue admission, a busy interpreter, departures,
reconnection and ordered replies. It also checks the moment at which a
reply becomes visible.

## Write a batch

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

### Check a reply before and after a drain

Save this example as `topic-checkpoint.json` and pass it to the TOPIC
command above with `--fixture topic-checkpoint.json`. The event enters
the queue, the first checkpoint checks silence, and the second verifies
the exact UTF-8 reply.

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
