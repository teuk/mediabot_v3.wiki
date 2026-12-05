# Read a Mediabot plugin in Perl, Python or Tcl

[Tutorials](Tutorials) · [Lire en français](Plugin-code-and-JSON-FR)

Follow `!lienscanal doc`, entered by Nadia in `#atelier`. All three
versions read the arguments, choose the channel’s link and request a
reply. If Nadia enters `!lienscanal wiki`, she gets the usage message
as a private NOTICE. Open the files from the
[first plugin tutorial](Writing-a-Mediabot-plugin-v3) to follow along.

## 1. Where does JSON fit?

| Item | Who reads it | What it describes |
| --- | --- | --- |
| `plugin.json` | Mediabot when loading the package | The package, commands, requested capabilities and available settings. |
| JSON request and response | The Python or Tcl process and Mediabot on each invocation | The input to the script and the actions it requests. |
| `workshop.test.json` | The offline workshop | Invocations to simulate and the expected IRC messages. |

The **API** is the contract between Mediabot and your plugin. It defines
what the bot provides, which actions are available and the rules that
govern them. **JSON** is a data format. Native Perl code receives Perl
objects at runtime. Python and Tcl receive the same kind of information
as JSON over the `mediabot-script-v1` protocol.

In JSON, `{}` encloses an object with quoted keys, and `[]` encloses an
ordered list. `["doc"]` contains one argument. `[]` means the command
received none. `true` is a boolean and `"true"` is a string. Save the
files below as UTF-8. Use double quotes and separate values with commas,
leaving the final item without a trailing comma.

## 2. Read the manifest before the code

Find these fields in each of the three `lienscanal` manifests.

| Key | Role in the example |
| --- | --- |
| `api`, `name`, `version` | `api: 3` selects the package contract. `name` identifies the package and `version` is its own release version. |
| `runtime.kind`, `runtime.entrypoint` | Select the language and entry file. Perl also uses `runtime.class` to identify the Perl package to instantiate. |
| `commands.lienscanal` | Declares a public level-`0` command with the handler `command_links`. The IRC prefix `!` stays outside the manifest. |
| `config_schema.doc_url`, `config_schema.support_url` | Define the allowed string values, their length and defaults. Mediabot passes the effective channel settings to the code. |
| `capabilities` and `activation.default` | The package requests `irc.reply` and `irc.notice` and starts disabled. The operator grants capabilities and chooses each channel’s policy. |

This excerpt from the Python manifest connects the script file to the
registered command.

```json
{
  "api": 3,
  "runtime": {"kind": "python", "entrypoint": "lib/channel_links.py"},
  "commands": {
    "lienscanal": {"source": "public", "level": 0, "handler": "command_links"}
  }
}
```

Perl calls the method named `command_links`. For Python and Tcl,
`command_links` arrives in `data.handler`. Scripts with multiple
commands can use that field to choose what to run. This package declares
one command, so its script always calls its `channel_link` function
or procedure.

## 3. Follow a command in the three languages

Look for the same decisions in the same order in each implementation.
The code takes the first argument or uses `doc` by default. It folds the
argument to lowercase, accepts `doc` or `support`, and reads `doc_url` or
`support_url`. The regular expression requires an HTTPS URL in the
format this example accepts. An unknown option, too many arguments or
an invalid URL produces a NOTICE.

### Native Perl · ChannelLinks.pm

```perl
package Mediabot::Plugin::V3::TutorialChannelLinks;

use strict;
use warnings;
use utf8;

sub new {
    my ($class) = @_;
    return bless {}, $class;
}

sub command_links {
    my ($self, $context, $invocation) = @_;
    my $args = $invocation->args;
    my $choice = lc($args->[0] // 'doc');
    if (@$args > 1 || ($choice ne 'doc' && $choice ne 'support')) {
        return $context->notice($invocation, 'Usage : lienscanal [doc|support]');
    }

    my $url = $invocation->config_value("${choice}_url");
    unless ($url =~ m{\Ahttps://[A-Za-z0-9][A-Za-z0-9.-]*(?:[/?#][!-~]*)?\z}) {
        return $context->notice($invocation, "Lien HTTPS invalide pour $choice.");
    }

    my $label = $choice eq 'doc' ? 'Documentation' : 'Support';
    return $context->reply($invocation, "$label : $url");
}

1;
```

The `new` constructor creates the plugin object. `@_` holds the call
parameters. `$invocation` represents the current command. `->args`
returns a reference to the argument list, and `$args->[0]` reads its
first item. `// 'doc'` uses `doc` when that value is missing.

`$invocation->config_value("${choice}_url")` reads the chosen setting.
`$context` provides the bot’s authorized services.
`reply($invocation, ...)` requests a message to the current channel,
and `notice($invocation, ...)` requests one to the caller.

### Python · channel_links.py

```python
import json
import re
import sys


def channel_link(data):
    args = data["args"]
    choice = args[0].lower() if args else "doc"
    if len(args) > 1 or choice not in ("doc", "support"):
        return {"type": "notice", "text": "Usage : lienscanal [doc|support]"}

    url = data["config"][f"{choice}_url"]
    if not re.fullmatch(r"https://[A-Za-z0-9][A-Za-z0-9.-]*(?:[/?#][!-~]*)?", url):
        return {"type": "notice", "text": f"Lien HTTPS invalide pour {choice}."}

    label = "Documentation" if choice == "doc" else "Support"
    return {"type": "reply", "text": f"{label} : {url}"}


request = json.load(sys.stdin.buffer)
print(json.dumps({
    "protocol": "mediabot-script-v1",
    "ok": True,
    "actions": [channel_link(request["data"])],
}))
```

`json.load(sys.stdin.buffer)` reads the object passed to the process.
`request["data"]` is a dictionary and `data["args"]` is a list.
`args[0].lower() if args else "doc"` guards the first-item lookup when
the list is empty. `f"{choice}_url"` builds the key to read from
`data["config"]`.

The function returns an action dictionary. `json.dumps` serializes it
inside the `actions` list, with the protocol name and the boolean `ok`.

### Tcl · channel_links.tcl

```tcl
package require json
package require json::write

fconfigure stdin -encoding utf-8
fconfigure stdout -encoding utf-8

proc channel_link {data} {
    set args [dict get $data args]
    set choice doc
    if {[llength $args] > 0} {
        set choice [string tolower [lindex $args 0]]
    }
    if {[llength $args] > 1 || $choice ni {doc support}} {
        return [list notice {Usage : lienscanal [doc|support]}]
    }

    set url [dict get $data config ${choice}_url]
    if {![regexp {^https://[A-Za-z0-9][A-Za-z0-9.-]*([/?#][!-~]*)?$} $url]} {
        return [list notice "Lien HTTPS invalide pour $choice."]
    }

    set label [expr {$choice eq "doc" ? "Documentation" : "Support"}]
    return [list reply "$label : $url"]
}

set request [json::json2dict [read stdin]]
lassign [channel_link [dict get $request data]] type text
set action [json::write object type [json::write string $type] text [json::write string $text]]
puts [json::write object protocol [json::write string mediabot-script-v1] \
    ok true actions [json::write array $action]]
```

`json::json2dict` decodes the object into a Tcl dictionary.
`dict get $data config ${choice}_url` looks inside the `config`
dictionary. `llength` counts the arguments. `lindex $args 0` selects
the first one and `string tolower` folds it to lowercase.

The procedure returns a two-item list with the action type and text.
`lassign` assigns them to `type` and `text`. `json::write string`
escapes those values and `json::write array` puts the action in a JSON
list. Reserve **STDOUT** for the single JSON response and send debugging
output to **STDERR** in Tcl and Python alike.

## 4. Read what a script receives and returns

Here is the Python or Tcl request for `!lienscanal doc` in `#atelier`,
using that channel’s own documentation URL. The command name and
arguments arrive in separate fields.

```json
{
  "protocol": "mediabot-script-v1",
  "event": "public_command",
  "data": {
    "channel": "#atelier",
    "nick": "Nadia",
    "command": "lienscanal",
    "handler": "command_links",
    "args": [
      "doc"
    ],
    "activation": "on",
    "config": {
      "doc_url": "https://example.org/atelier?lang=fr#debut",
      "support_url": "https://github.com/teuk/mediabot_v3/discussions"
    }
  }
}
```

The response asks Mediabot for a message in the current channel.

```json
{
  "protocol": "mediabot-script-v1",
  "ok": true,
  "actions": [
    {
      "type": "reply",
      "text": "Documentation : https://example.org/atelier?lang=fr#debut"
    }
  ]
}
```

`ok: true` means the script produced a usable result. A usage NOTICE
can also be a successful result. Mediabot validates each object in
`actions`, checks capabilities and current policy, then picks the
destination from the invocation. Each action in the script response
supplies `type` and `text`. In `observe` mode, a valid script result
can produce no outgoing IRC message.

Save the request as `lienscanal-input.json` at the root of a working
checkout to try the conversion on its own. These commands run the
two scripts directly. The workshop in the next step checks what the
bot actually does with the result.

```bash
examples=plugins/examples-v3/lienscanal
python3 "$examples/lienscanal-python-v3/lib/channel_links.py" < lienscanal-input.json
tclsh "$examples/lienscanal-tcl-v3/lib/channel_links.tcl" < lienscanal-input.json
```

Replace `["doc"]` with `["wiki"]` and rerun. Look for
`"type": "notice"` and the text `Usage : lienscanal [doc|support]` in
the action. The formatting of the printed JSON may differ.

## 5. Check what IRC would see

Save this fixture as `lienscanal-test.json` in your working checkout
root. Here `replies` describes what the workshop should capture after
Mediabot handles the result. Each expected reply is an
`[IRC verb, recipient, text]` triplet. Put the channel’s `config`
override on the step itself. Put the arguments, channel and nick
inside `data`.

```json
{
  "steps": [
    {
      "command": "lienscanal",
      "data": {"channel": "#atelier", "nick": "Nadia", "args": ["doc"]},
      "config": {"doc_url": "https://example.org/atelier?lang=fr#debut"},
      "replies": [["PRIVMSG", "#atelier", "Documentation : https://example.org/atelier?lang=fr#debut"]]
    },
    {
      "command": "lienscanal",
      "data": {"channel": "#atelier", "nick": "Nadia", "args": ["wiki"]},
      "replies": [["NOTICE", "Nadia", "Usage : lienscanal [doc|support]"]]
    }
  ]
}
```

Run the same check in Perl, Python and Tcl with the dependencies from
the [first plugin tutorial](Writing-a-Mediabot-plugin-v3).

```bash
examples=plugins/examples-v3/lienscanal
(
  set -e
  for language in perl python tcl; do
    perl tools/plugin_v3_workshop.pl --test "lienscanal-$language-v3" \
      --directory "$examples" --fixture lienscanal-test.json \
      --grant irc.reply --grant irc.notice
  done
)
```

Expect two passing steps per language. Change the second triplet’s
recipient from `Nadia` to `#atelier` on purpose. Step 2 should fail with
`reply mismatch`. Restore `Nadia` and rerun to check the private NOTICE.

## What about an API v2 script?

The neighboring `<script>.manifest.json` says `api: 2` and the
fixture beside it is `<script>.test.json`. External v2 scripts in Perl,
Python and Tcl also use `mediabot-script-v1`. The fields and actions
are defined by the v2 contract. The
[first script tutorial](Writing-a-Mediabot-script-EN) shows that path
with a greeting. If you want an API v3 package to react to a channel
event, continue with the [plugin workshop](Plugin-workshop).

[Full API v3 contract][api] · [API v2 script protocol](Plugin-and-script-bridge)

[api]: https://github.com/teuk/mediabot_v3/blob/master/docs/PLUGIN_API_V3.md
