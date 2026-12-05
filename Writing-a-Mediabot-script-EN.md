# Write your first Mediabot script in Perl, Python or Tcl

[Tutorials](Tutorials) · [Lire en français](Writing-a-Mediabot-script)

In this tutorial, you will build an IRC command that greets the caller or
a name supplied as an argument. All three versions behave the same way.
Follow the language you prefer, or load all three scripts on the same
development instance.

| Language | IRC command | Example reply |
| --- | --- | --- |
| Perl | `!bonjour_perl` | `Bonjour, Pablo!` if your nick is Pablo |
| Python | `!bonjour_python Élodie Martin` | `Bonjour, Élodie Martin!` |
| Tcl | `!bonjour_tcl Élodie Martin` | `Bonjour, Élodie Martin!` |

## 1. Set up the workshop

Start at the root of a **Mediabot 3.8dev** checkout with the bot’s usual
dependencies installed. The generator and tests run offline without
starting Mediabot, IRC or MariaDB. Scripts run with the permissions of
the account running the workshop. Use code you trust.

| Script language | Requirements |
| --- | --- |
| Perl | `perl` and `JSON::PP` |
| Python | `python3` and its standard library |
| Tcl | `tclsh` and Tcllib for `json` and `json::write` |

On Debian, the Tcl template uses the `tcl` and `tcllib` packages.

Use `--create-script` to generate an **external script with an API v2
manifest**. The workshop is called `plugin_v3_workshop.pl` because it also
handles API v3 packages. The JSON protocol on standard input and output
is called `mediabot-script-v1`.

## 2. Generate and test the first version

Run the generator command for your language. Each script has a distinct
name and command so you can load all three together.

```bash
perl tools/plugin_v3_workshop.pl --create-script bonjour-perl \
  --language perl --command bonjour_perl
perl tools/plugin_v3_workshop.pl --create-script bonjour-python \
  --language python --command bonjour_python
perl tools/plugin_v3_workshop.pl --create-script bonjour-tcl \
  --language tcl --command bonjour_tcl
```

The Python command creates the following files. Perl uses the `.pl`
extension, and Tcl uses `.tcl`.

```text
plugins/scripts/bonjour-python/
├── bonjour-python.py
├── bonjour-python.py.manifest.json
├── bonjour-python.py.test.json
└── README.md
```

The script contains the logic. The manifest declares the plugin name,
version, public level-`0` command and `GREETING` text. Mediabot passes
the greeting to the script in `data.config.GREETING`. The `.test.json`
file describes the calls and replies the workshop should check.

Here is the generated Python manifest. Write the name under `commands`
without the IRC prefix.

```json
{
  "api": 2,
  "name": "bonjour-python",
  "version": "0.1.0",
  "description": "A script plugin greeting with an editable test fixture.",
  "commands": {
    "bonjour_python": {"help": "Show a greeting for an optional name.", "level": 0}
  },
  "config": {"GREETING": "Bonjour"}
}
```

Test the generated files. The path passed to `--test-script` is relative
to `plugins/scripts`.

```bash
perl tools/plugin_v3_workshop.pl --test-script bonjour-perl/bonjour-perl.pl
perl tools/plugin_v3_workshop.pl --test-script bonjour-python/bonjour-python.py
perl tools/plugin_v3_workshop.pl --test-script bonjour-tcl/bonjour-tcl.tcl
```

Each script should report `passed 2 offline test step(s).`

## 3. Write a test that exposes the missing behavior

Keep the generated script for now and edit its fixture first.
For Python, replace the contents of `bonjour-python.py.test.json` with
this fixture. It covers the default nick, accented characters and a name
passed as two arguments.

```json
{
  "steps": [
    {
      "command": "bonjour_python",
      "replies": [["PRIVMSG", "#workshop", "Bonjour, Pablo!"]]
    },
    {
      "command": "bonjour_python",
      "data": {"args": ["Élodie \"IRC\""]},
      "replies": [["PRIVMSG", "#workshop", "Bonjour, Élodie \"IRC\"!"]]
    },
    {
      "command": "bonjour_python",
      "data": {"channel": "#atelier", "args": ["Élodie", "Martin"]},
      "replies": [["PRIVMSG", "#atelier", "Bonjour, Élodie Martin!"]]
    }
  ]
}
```

For Perl, use `bonjour-perl.pl.test.json` and replace each
`bonjour_python` with `bonjour_perl`. For Tcl, use
`bonjour-tcl.tcl.test.json` and substitute `bonjour_tcl`. Each
reply is a triple `[IRC verb, target, text]`. The default test channel
is `#workshop` and the nick is `Pablo`.

Rerun the test from step 2. The first two cases pass. Step 3 should
fail with `reply mismatch`. The script returns `Bonjour, Élodie!`,
while the fixture expects `Bonjour, Élodie Martin!`. Compare the two
argument arrays. `["Élodie \"IRC\""]` has one item, while
`["Élodie", "Martin"]` has two. The second case exposes the limit of
the generated script. The diagnostic may display `É` as `\u00c9`
in JSON.

## 4. Accept a multiword name

The generated template uses the first item in `data.args`. Replace
the script with the version below for your language to join the arguments
into a full name. When the caller supplies no arguments, use `data.nick`.

Mediabot writes one JSON request to **STDIN**. The script reads the
arguments and returns one JSON object on **STDOUT**. The `reply` action
asks Mediabot to respond in the channel where the command was run. Send
debug output to **STDERR** so STDOUT remains valid JSON.

The numbers below start at the first line of the script for your
language. Follow `["Élodie", "Martin"]` in `args` to see where two
words become one name.

### Perl

Edit `plugins/scripts/bonjour-perl/bonjour-perl.pl`.

```perl
use strict;
use warnings;
use JSON::PP qw(decode_json encode_json);

binmode STDIN, ':raw';
binmode STDOUT, ':raw';

my $request = decode_json(do { local $/; <STDIN> });
my $data = $request->{data};
my $greeting = $data->{config}{GREETING};
my $name = @{ $data->{args} } ? join(' ', @{ $data->{args} }) : $data->{nick};

print encode_json({
    protocol => 'mediabot-script-v1',
    ok => JSON::PP::true,
    actions => [{ type => 'reply', text => "$greeting, $name!" }],
});
```

- **Lines 1–3** — Enable Perl’s checks and import `decode_json` and `encode_json`.
- **Lines 5–6** — Both streams stay in byte mode. `JSON::PP` handles UTF-8 decoding and encoding itself.
- **Line 8** — `local $/` disables the input record separator long enough to read the entire request. `decode_json` turns those bytes into Perl data.
- **Lines 9–10** — `->{data}` opens the `data` object, then `{config}{GREETING}` reads the greeting defined in the manifest.
- **Line 11** — `@{ $data->{args} }` accesses the list items. If the list has items, `join` puts a space between them. If it is empty, the name comes from `$data->{nick}`.
- **Lines 13–17** — `encode_json` prepares the response and `print` writes it. `JSON::PP::true` becomes the boolean `true`. The `actions` array contains a single IRC reply request.

### Python

Edit `plugins/scripts/bonjour-python/bonjour-python.py`.

```python
import json
import sys

request = json.load(sys.stdin.buffer)
data = request["data"]
greeting = data["config"]["GREETING"]
name = " ".join(data["args"]) if data["args"] else data["nick"]

print(json.dumps({
    "protocol": "mediabot-script-v1",
    "ok": True,
    "actions": [{"type": "reply", "text": f"{greeting}, {name}!"}],
}))
```

- **Lines 1–2** — Import JSON tools and `sys`, which provides access to script input.
- **Lines 4–6** — Decode the incoming bytes, open the `data` dictionary, then read `GREETING` from `config`.
- **Line 7** — If `data["args"]` contains `["Élodie", "Martin"]`, `join` gives `Élodie Martin`. With an empty list, the expression uses the nick.
- **Lines 9–13** — The formatted string inserts the greeting and name into the `reply` action. `json.dumps` converts the dictionary to JSON and `print` sends it to standard output.

### Tcl

Edit `plugins/scripts/bonjour-tcl/bonjour-tcl.tcl`.

```tcl
package require json
package require json::write
fconfigure stdin -encoding utf-8
fconfigure stdout -encoding utf-8

set request [json::json2dict [read stdin]]
set data [dict get $request data]
set greeting [dict get $data config GREETING]
set arguments [dict get $data args]
set name [dict get $data nick]
if {[llength $arguments]} {
    set name [join $arguments " "]
}

set reply [json::write object type [json::write string reply] \
    text [json::write string "$greeting, $name!"]]
puts [json::write object protocol [json::write string mediabot-script-v1] \
    ok true actions [json::write array $reply]]
```

- **Lines 1–4** — Load the Tcllib JSON modules and configure both streams to use UTF-8.
- **Lines 6–9** — Square brackets run the enclosed commands. `read` reads the request, then `json::json2dict` decodes it. The `dict get` calls read `data`, the greeting and the arguments.
- **Lines 10–13** — Start with the caller’s nick. If `llength` finds arguments, `join` connects them with spaces and replaces that name.
- **Lines 15–18** — `json::write string` escapes IRC text. `json::write object` creates the action. `json::write array` puts it into the `actions` array, then `puts` writes the response.

Rerun the test for the language you chose. Expect
`passed 3 offline test step(s).` The command now accepts a full name, and
the no-argument case still checks the fallback to the caller’s nick.

Next, change `GREETING` from `Bonjour` to `Salut` in the manifest and
update the expected replies. The script will pick up the new greeting
from the configuration.

## 5. Try the command on a development instance

This step is optional. Once the test passes, put your script and its manifest under
`plugins/scripts` on the development instance. Connect to its
Partyline with the **Owner** role and load the scripts you created.

```text
.plugins loadscript bonjour-perl/bonjour-perl.pl
.plugins loadscript bonjour-python/bonjour-python.py
.plugins loadscript bonjour-tcl/bonjour-tcl.tcl
.plugins loaded
```

`loadscript` registers and enables the public command immediately.
The command is available in channels on that development instance where
the bot receives commands. Try it in a test channel using your bot’s
configured prefix.

```irc
!bonjour_perl Élodie Martin
!bonjour_python Élodie Martin
!bonjour_tcl Élodie Martin
```

With the original manifest, each command should produce one
`Bonjour, Élodie Martin!` reply. After editing a local script, unload
the plugin and load it again with `loadscript`. When you are done,
unload the scripts you tried.

```text
.plugins unload bonjour-perl
.plugins unload bonjour-python
.plugins unload bonjour-tcl
.plugins loaded
```

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The generator rejects the destination | Reuse the generated files or choose another name. |
| The manifest is missing | Keep `<script>.manifest.json` beside the script, including the script’s full extension. |
| Tcl reports `can't find package json` or `json::write` | Check that Tcllib is installed for the `tclsh` running the script. |
| The JSON output is invalid | Keep a single object on STDOUT and send debug output to STDERR. |
| The test reports `reply mismatch` | Compare the captured verb, target and text with the expected triple. |
| Loading reports a command collision | Choose an unused command name and update it in the manifest and fixture. |

## Next steps

- [Five commands to try and adapt](Mediabot-script-recipes-EN) for text analysis, channel notes and links sent as a NOTICE.
- [Read a plugin’s code and JSON](Plugin-code-and-JSON) to compare native Perl objects with API v3 external scripts.
- [API v2 script cookbook](https://github.com/teuk/mediabot_v3/blob/master/plugins/scripts/COOKBOOK.md) for events and storage.
- [API v3 plugin workshop (French)](https://github.com/teuk/mediabot_v3/blob/master/docs/PLUGIN_WORKSHOP.md) for packages with explicit capabilities and per-channel activation. Perl v3 packages use a native module. Python and Tcl v3 packages run their commands in a separate process.
