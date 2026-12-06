# Write your first Mediabot API v3 plugin

[Tutorials](Tutorials) · [Lire en français][translation]

Start with a greeting command in Perl, Python or Tcl. Edit its reply and
check it in the offline workshop before moving on to channel settings.

Use a Mediabot **3.8dev** checkout with MB1510 or later and the usual
[Perl dependencies][setup].
The Perl example runs in the bot's process. The Python example uses
`python3` and its standard library. The Tcl example needs `tclsh` and
the `json` and `json::write` modules from Tcllib. On Debian the Tcl
packages are `tcl` and `tcllib`. The offline exercises run trusted local code without starting Mediabot,
IRC or MariaDB.

## Create and test your own command

From the repository root, copy this block. Choose `perl`, `python` or
`tcl` on the first line. Keep the same terminal for the rest of this
exercise. Each run of the block creates a fresh working directory.

```bash
language=perl
atelier=$(mktemp -d)
atelier=$(cd "$atelier" && pwd -P)
printf '%s\n' "$atelier/first-greeting-v3"
perl tools/plugin_v3_workshop.pl --create first-greeting-v3 \
  --language "$language" --command first_greeting --directory "$atelier" --verify
```

Look for `passed 4 offline API v3 command step(s).` The generated fixture
checks the default greeting, a custom greeting in another channel, and
silence in `observe` and `off` modes. `--verify` uses the template's
`irc.reply` grant in the offline workshop. If verification fails,
the generated files are still available at the printed path.

Open the printed directory. `plugin.json` tells Mediabot which command
to register, which file to load and which greeting to use by default.
The handler produces the reply. `workshop.test.json` describes which
command to run and what reply to expect.

### Add a word to the reply

Find the following line in the file for your chosen language. Add
` (test)` exactly as shown in the last column, keeping the rest of
the source file.

| Language and file | Find | Replace with |
| --- | --- | --- |
| Perl · `lib/Greeting.pm` | `return $context->reply($invocation,$invocation->config_value('greeting'));` | `return $context->reply($invocation,$invocation->config_value('greeting') . ' (test)');` |
| Python · `lib/greeting.py` | `"text": f"{greeting}, {name}!"` | `"text": f"{greeting}, {name}! (test)"` |
| Tcl · `lib/greeting.tcl` | `[json::write string "$greeting, $name!"]` | `[json::write string "$greeting, $name! (test)"]` |

Perl uses `.` to append the text, then sends it through the plugin
context. Python fills in the braces in the f-string and includes it in
a `reply` action. Tcl expands the two `$` variables inside the quoted
text, then `json::write string` encodes it for the same action. In both
script languages Mediabot reads the action from the program's stdout.

Rehearse just the command to see what the workshop captures.

```bash
perl tools/plugin_v3_workshop.pl --try first-greeting-v3 \
  --command first_greeting --arg Camille --directory "$atelier" --grant irc.reply
```

In `step.replies`, look for `Hello from this channel. (test)` with Perl or
`Bonjour, Camille! (test)` with Python or Tcl. Perl uses only the
configured greeting. The two scripts also use the first argument as
the name to greet.

### Make the scenario expect your new reply

Run the scenario once to see the mismatch in step 1.

```bash
perl tools/plugin_v3_workshop.pl --test first-greeting-v3 \
  --directory "$atelier" --grant irc.reply
```

In `workshop.test.json`, append ` (test)` to the last string of the
`replies` entry in each of the first two steps. The other strings in
that entry are the IRC verb and recipient. Keep `config.greeting` as
`"Salut"` in step 2 and `"replies": []` in the last two steps so that
the fixture still checks channel settings and silence.

| Language | Step 1 text | Step 2 text |
| --- | --- | --- |
| Perl | `Hello from this channel. (test)` | `Salut (test)` |
| Python or Tcl | `Bonjour, Pablo! (test)` | `Salut, Élodie! (test)` |

The file may spell É as `\u00c9`. Both spellings represent the same
character in JSON. Run the same `--test` command again. The four steps
should pass. You can now follow the `!lienscanal` example below to add
subcommands and channel settings to a handler.

## Next example with channel settings

Give your channel a command for its documentation and support links.
`!lienscanal` and `!lienscanal doc` show the documentation link.
`!lienscanal support` shows the support link. A channel can override
either setting, and a typo gets a private IRC NOTICE.

| In IRC | Where to read the result |
| --- | --- |
| `!lienscanal doc` in `#atelier` | The documentation link appears in `#atelier`. |
| `!lienscanal support` in `#atelier` | The support link appears in `#atelier`. |
| `!lienscanal wiki` entered by Nadia | Nadia gets the usage message as a private NOTICE. |

First check those three cases offline. Then change the label and one
channel’s setting.

### 1. Run the example

From the checkout root, choose `perl`, `python` or `tcl` in the first
line. Keep the same terminal for the following steps, which reuse
`package` and `examples`.

```bash
language=python
package="lienscanal-$language-v3"
examples=plugins/examples-v3/lienscanal
perl tools/plugin_v3_workshop.pl --test "$package" \
  --directory "$examples" --fixture "$examples/workshop.test.json" \
  --grant irc.reply --grant irc.notice
```

Look for `passed 11 offline API v3 command step(s).` The workshop
loads the package, invokes its commands through the regular registry and
checks the captured replies. All three implementations share one fixture.

### 2. Find the command, settings and expected reply

| File | What to look for |
| --- | --- |
| `plugin.json` | `commands.lienscanal` declares the IRC command and handler. `config_schema` provides the default `doc_url` and `support_url`. |
| `lib/` | Perl reads arguments and settings from the invocation, then calls `reply` or `notice` on the context. Python and Tcl read `data.args` and `data.config` from JSON on stdin and return one action on stdout. |
| `workshop.test.json` | Each step has its arguments, optional channel settings and expected IRC output. An output entry has the IRC verb, recipient and text in that order. |

Open the [Perl][perl], [Python][python] or [Tcl][tcl] implementation and
the [shared fixture][fixture]. The first step expects the following
message on `#workshop`.

```text
Documentation : https://github.com/teuk/mediabot_v3/wiki
```

Follow step 6 as well, with `args: ["wiki"]` and `nick: "Nadia"`. The
expected triplet starts with `["NOTICE", "Nadia", ...]`. A channel
reply starts with `["PRIVMSG", "#workshop", ...]`. This lets you check
the recipient independently of the text.

To follow the Perl, Python and Tcl instructions and replay the JSON
exchanged with the bot, see [Read a plugin’s code](Plugin-code-and-JSON).

### 3. Change the answer and check your work

Make a working copy so you can keep the shipped sample for reference.

```bash
practice=$(mktemp -d)
cp -R -- "$examples/$package" "$practice/"
cp -- "$examples/workshop.test.json" "$practice/"
printf 'Working copy: %s\n' "$practice"
```

Under `$practice/$package/lib/`, open `ChannelLinks.pm`,
`channel_links.py` or `channel_links.tcl` for the language you chose.
Change the `Documentation` label to `Guide`. Keep the fixture as it
is for this first run.

```bash
perl tools/plugin_v3_workshop.pl --test "$package" \
  --directory "$practice" --fixture "$practice/workshop.test.json" \
  --grant irc.reply --grant irc.notice
```

Step 1 should fail with `reply mismatch`. Compare the expected text,
which starts with `Documentation :`, with the actual reply, which
starts with `Guide :`. Now update every expected `Documentation :`
in your copy of `workshop.test.json` and rerun the command. All 11
steps should pass again.

Try a change that only affects settings. In step 3 set `config.doc_url`
and the URL in its expected reply to `https://example.org/atelier-v2`.
Leave step 4 as it is. Rerunning the fixture checks both the new link for
`#atelier` and the default link for `#workshop`.

### 4. Try the plugin on a development channel

This step is optional. From the checkout used by your IRC development
instance, copy your package into `plugins/`. Deploy one language at a time because they all register
`lienscanal`.

```bash
test ! -e "plugins/$package" && cp -R -- "$practice/$package" plugins/
```

In the development Partyline as an Owner, use the commands below for
Python. For Perl or Tcl, use the name you selected in step 1.

```text
.plugins loadv3 lienscanal-python-v3 irc.reply,irc.notice
.plugins policy lienscanal-python-v3 #atelier observe doc_url=https://example.org/atelier
.plugins enable lienscanal-python-v3
```

Try `!lienscanal doc` in `#atelier`. The plugin processes the command and
the channel stays quiet in `observe`. Switch the channel to `on` and
repeat the command to see `Guide : https://example.org/atelier`.

```text
.plugins policy lienscanal-python-v3 #atelier on doc_url=https://example.org/atelier
```

Try `!lienscanal wiki` to see the usage message as a private NOTICE.
Finish the exercise by unloading the package.

```text
.plugins unload lienscanal-python-v3
```

When you start an original package, use `--create NAME --language perl|python|tcl
--command COMMAND` with the same workshop tool. To react to an IRC
event, continue with the [plugin workshop](Plugin-workshop). You can
also browse the [examples by task][catalogue] or the [API v3 contract][api].

Build on this tutorial with the [Icebreaker lab](Icebreaker-plugin-lab). Add a conversation topic and start by writing its test.

[translation]: Writing-a-Mediabot-plugin-v3-FR
[setup]: https://github.com/teuk/mediabot_v3/blob/master/docs/DEVELOPING.md#2-prepare-perl-dependencies
[perl]: https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-perl-v3/lib/ChannelLinks.pm
[python]: https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-python-v3/lib/channel_links.py
[tcl]: https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-tcl-v3/lib/channel_links.tcl
[fixture]: https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/workshop.test.json
[catalogue]: https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/README.md
[api]: https://github.com/teuk/mediabot_v3/blob/master/docs/PLUGIN_API_V3.md
