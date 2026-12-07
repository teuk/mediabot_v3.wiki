# Read a Mediabot plugin in Perl, Python or Tcl

[Tutorials](Tutorials) · [Lire en français](Plugin-code-and-JSON-FR)

Follow `!lienscanal doc`, entered by Nadia in `#atelier`. All three
versions read the arguments, choose the channel’s link and request a
reply. If Nadia enters `!lienscanal wiki`, she gets the usage message
as a private NOTICE. Open the files from the
[first plugin tutorial](Writing-a-Mediabot-plugin-v3) to follow along.

For the files and their roles, start with [Package layout and JSON](Plugin-structure-and-JSON).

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

Line numbers match the source files. Read one block, then follow the
values under the code. For the first pass, assume Nadia entered
`!lienscanal doc` in `#atelier` and Mediabot supplied
`https://example.org/atelier?lang=fr#debut` as `doc_url`.

All three implementations use the same check for the link’s form. It
requires the `https://` prefix and a name that starts with a letter
or digit. `[A-Za-z0-9.-]*` then allows letters, digits, dots and hyphens.
The optional suffix `[/?#][!-~]*` accepts a path, query or fragment
made of printable ASCII without spaces. The check covers the entire
string. The plugin displays the link provided by the operator.

### Native Perl · ChannelLinks.pm

[Full source file](https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-perl-v3/lib/ChannelLinks.pm)

#### Lines 1–10 · Declare and construct the module

```perl
package Mediabot::Plugin::V3::TutorialChannelLinks;

use strict;
use warnings;
use utf8;

sub new {
    my ($class) = @_;
    return bless {}, $class;
}
```

- **Line 1** — `package` declares the module name. It matches `runtime.class` in the Perl manifest.
- **Lines 3–5** — `strict` requires declarations for variables, among other checks. `warnings` reports suspicious usage. `utf8` allows accented characters in the source file.
- **Lines 7–9** — `new` is the constructor. The first item of `@_` gives the class name. `bless {}, $class` makes an object from a reference to an empty Perl hash.

#### Lines 12–18 · Read the command and handle a bad argument

```perl
sub command_links {
    my ($self, $context, $invocation) = @_;
    my $args = $invocation->args;
    my $choice = lc($args->[0] // 'doc');
    if (@$args > 1 || ($choice ne 'doc' && $choice ne 'support')) {
        return $context->notice($invocation, 'Usage : lienscanal [doc|support]');
    }
```

- **Lines 12–13** — `command_links` is the method registered in the manifest. Mediabot supplies the plugin object, the bot’s services and the data for this invocation.
- **Line 14** — `$invocation->args` returns a reference to the argument list. Nadia’s list contains `doc`.
- **Line 15** — `->[0]` reads the first item, `//` supplies `doc` if that value is undefined, and `lc` lowercases it. `SUPPORT` becomes `support`.
- **Lines 16–18** — `@$args > 1` compares the number of arguments with one. `ne` compares strings. The condition allows at most one argument and accepts `doc` or `support` as the choice. `return` ends the handler after requesting the NOTICE.

#### Lines 20–29 · Read the link and request a reply

```perl
    my $url = $invocation->config_value("${choice}_url");
    unless ($url =~ m{\Ahttps://[A-Za-z0-9][A-Za-z0-9.-]*(?:[/?#][!-~]*)?\z}) {
        return $context->notice($invocation, "Lien HTTPS invalide pour $choice.");
    }

    my $label = $choice eq 'doc' ? 'Documentation' : 'Support';
    return $context->reply($invocation, "$label : $url");
}

1;
```

- **Line 20** — `"${choice}_url"` becomes `"doc_url"`. `config_value` reads the effective channel setting.
- **Lines 21–23** — `=~ m{...}` matches the URL against the pattern. `\A` and `\z` mark the beginning and end. `unless` requests a NOTICE when the match fails.
- **Lines 25–26** — `eq` checks for `doc`, and `? :` chooses the label. Perl interpolates the label and URL into the double-quoted string. `$context->reply` requests delivery in the channel that received the command.
- **Line 29** — `1;` supplies the true value Perl expects when loading the module.

### Python · channel_links.py

[Full source file](https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-python-v3/lib/channel_links.py)

#### Lines 1–10 · Import libraries and check the choice

```python
import json
import re
import sys


def channel_link(data):
    args = data["args"]
    choice = args[0].lower() if args else "doc"
    if len(args) > 1 or choice not in ("doc", "support"):
        return {"type": "notice", "text": "Usage : lienscanal [doc|support]"}
```

- **Lines 1–3** — `json` decodes and encodes JSON, `re` provides regular expressions, and `sys` gives access to standard input.
- **Lines 6–7** — `def` defines the function. `data` is the dictionary passed into it, and `data["args"]` reads the argument list.
- **Line 8** — `if args else "doc"` checks that the list is nonempty before reading `args[0]`. `.lower()` lowercases that first item.
- **Lines 9–10** — `len(args)` counts the arguments. `not in` checks whether the choice is absent from the tuple of two accepted options. If either test is true, the function immediately returns a `notice` action dictionary.

#### Lines 12–17 · Build the action

```python
    url = data["config"][f"{choice}_url"]
    if not re.fullmatch(r"https://[A-Za-z0-9][A-Za-z0-9.-]*(?:[/?#][!-~]*)?", url):
        return {"type": "notice", "text": f"Lien HTTPS invalide pour {choice}."}

    label = "Documentation" if choice == "doc" else "Support"
    return {"type": "reply", "text": f"{label} : {url}"}
```

- **Line 12** — `f"{choice}_url"` builds `"doc_url"`. The two bracket lookups read `config` and then the value of that key.
- **Lines 13–14** — `re.fullmatch` checks the whole URL. The `r` prefix gives the regex engine a raw string. If the check fails, the returned dictionary requests an error NOTICE.
- **Lines 16–17** — The conditional expression chooses the label. The formatted string builds the message, and `return` gives the action dictionary to the caller of the function.

#### Lines 20–25 · Turn the result into JSON

```python
request = json.load(sys.stdin.buffer)
print(json.dumps({
    "protocol": "mediabot-script-v1",
    "ok": True,
    "actions": [channel_link(request["data"])],
}))
```

- **Line 20** — `json.load(sys.stdin.buffer)` reads the incoming request and turns it into a Python dictionary.
- **Lines 21–25** — `channel_link(request["data"])` returns one action and the brackets put it in a one-item list. `json.dumps` produces JSON text, converting `True` to `true`. `print` writes the response to standard output.

### Tcl · channel_links.tcl

[Full source file](https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-tcl-v3/lib/channel_links.tcl)

#### Lines 1–15 · Prepare Tcl and read the arguments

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
```

- **Lines 1–2** — `package require` loads the Tcllib modules that read and write JSON.
- **Lines 4–5** — `fconfigure` sets UTF-8 for decoding `stdin` and encoding `stdout`, so accented messages can pass through both streams.
- **Lines 7–11** — `proc` defines a procedure with one parameter, `data`. Square brackets execute the enclosed command. Here `dict get` reads `args`, `llength` counts its items, and `lindex` selects the first. With an empty list, `choice` keeps the value `doc`.
- **Lines 13–15** — `ni` means “not in this list.” The return value contains two items, the `notice` type and the text. Braces around the usage text keep the brackets in `[doc|support]` literal.

#### Lines 17–24 · Choose the link and text

```tcl
    set url [dict get $data config ${choice}_url]
    if {![regexp {^https://[A-Za-z0-9][A-Za-z0-9.-]*([/?#][!-~]*)?$} $url]} {
        return [list notice "Lien HTTPS invalide pour $choice."]
    }

    set label [expr {$choice eq "doc" ? "Documentation" : "Support"}]
    return [list reply "$label : $url"]
}
```

- **Line 17** — `dict get $data config ${choice}_url` looks inside `config` and reads the computed key, such as `doc_url`.
- **Lines 18–20** — `regexp` tests the braced pattern. `^` and `$` anchor its ends, and `!` negates the match result. An invalid link returns a list containing `notice` and the error text.
- **Lines 22–24** — `expr` evaluates the label selection, and `list` assembles two items, `reply` and the message. The last brace closes the procedure.

#### Lines 26–30 · Write the JSON response

```tcl
set request [json::json2dict [read stdin]]
lassign [channel_link [dict get $request data]] type text
set action [json::write object type [json::write string $type] text [json::write string $text]]
puts [json::write object protocol [json::write string mediabot-script-v1] \
    ok true actions [json::write array $action]]
```

- **Line 26** — `read stdin` reads the request. `json::json2dict` decodes it into a Tcl dictionary.
- **Line 27** — `dict get $request data` gets the request payload for `channel_link`. `lassign` assigns the result to the `type` and `text` variables.
- **Line 28** — `json::write string` produces properly escaped JSON strings. `json::write object` puts those values into the action object.
- **Lines 29–30** — `json::write array` wraps the action in the `actions` list. `true` is emitted as a JSON boolean. The `\` continues the command on the next line, and `puts` writes the result to `stdout`.

### Predict the result before you run the test

Keep Nadia as the caller in `#atelier`. Find where execution ends for
each input.

| Command input | Decision in the code | Workshop result |
| --- | --- | --- |
| `!lienscanal` | The empty list selects `doc`. The code reads `doc_url`. | `PRIVMSG` to `#atelier` if the link is valid. |
| `!lienscanal SUPPORT` | The choice becomes `support`. The code reads `support_url`. | `PRIVMSG` to `#atelier` with the support link. |
| `!lienscanal doc support` | The list contains two arguments. The usage branch returns before reading settings. | `NOTICE` to Nadia with the usage message. |
| `!lienscanal doc` with `doc_url` set to `http://example.org/doc` | The choice is valid and the URL check fails. | `NOTICE` to Nadia with the invalid HTTPS link message. |

Use the JSON examples below to check what the script returns, then run
the workshop to check where Mediabot sends it.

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
