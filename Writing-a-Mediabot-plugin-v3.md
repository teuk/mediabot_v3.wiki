# Write your first Mediabot API v3 plugin

[Tutorials](Tutorials) · [Lire en français][translation]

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

Use a Mediabot **3.8dev** checkout with the usual [Perl dependencies][setup].
The Perl example runs in the bot's process. The Python example uses
`python3` and its standard library. The Tcl example needs `tclsh` and
the `json` and `json::write` modules from Tcllib. On Debian the Tcl
packages are `tcl` and `tcllib`. Work through the first three steps
without starting Mediabot, IRC or MariaDB. The local test runs code you trust.

## 1. Run the example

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

## 2. Find the command, settings and expected reply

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

## 3. Change the answer and check your work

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

## 4. Try the plugin on a development channel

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

[translation]: Writing-a-Mediabot-plugin-v3-FR
[setup]: https://github.com/teuk/mediabot_v3/blob/master/docs/DEVELOPING.md#2-prepare-perl-dependencies
[perl]: https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-perl-v3/lib/ChannelLinks.pm
[python]: https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-python-v3/lib/channel_links.py
[tcl]: https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-tcl-v3/lib/channel_links.tcl
[fixture]: https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/workshop.test.json
[catalogue]: https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/README.md
[api]: https://github.com/teuk/mediabot_v3/blob/master/docs/PLUGIN_API_V3.md
