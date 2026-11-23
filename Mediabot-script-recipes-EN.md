# Five Mediabot commands to try and adapt

[Tutorials](Tutorials) · [Lire en français](Mediabot-script-recipes)

These three scripts with **API v2** manifests build on the
[first-script tutorial](Writing-a-Mediabot-script-EN). They show how to
measure text in Perl, keep a shared channel note in Python and send a link
as a NOTICE in Tcl. Each example includes the script, its manifest and
a test fixture.

| IRC command | Language | Result |
| --- | --- | --- |
| `!pmesure Élodie Martin` | Perl | `Mots : 2 \| Caractères : 13` |
| `!pnote Démo jeudi à 20 h.` | Python | Saves or replaces the channel note |
| `!plirenote` | Python | `Note du canal : Démo jeudi à 20 h.` |
| `!peffacenote` | Python | Clears the channel note |
| `!plien wiki` | Tcl | Sends the wiki link as a NOTICE to the caller |

The command names and example replies match the scripts in the repository.

## 1. Test the three scripts offline

Run these commands from the root of a **Mediabot 3.8dev** checkout with
the workshop dependencies installed. The Tcl script uses `tclsh` and
the `json` and `json::write` modules from Tcllib.

```bash
perl tools/plugin_v3_workshop.pl --test-script examples-v2/tutorial/tutorial-mesure.pl
perl tools/plugin_v3_workshop.pl --test-script examples-v2/tutorial/tutorial-note.py
perl tools/plugin_v3_workshop.pl --test-script examples-v2/tutorial/tutorial-liens.tcl
```

The workshop checks **3, 10 and 4 steps**, respectively. It captures
replies and uses temporary storage. Each fixture starts with empty
storage.

## 2. Perl · Read and measure the arguments

In your test channel, run `!pmesure` by itself to get the usage message.
Then try `!pmesure Élodie Martin` to count the text. The script
reconstructs the text from `data.args`. A word is a run of non-whitespace
characters. The character count includes spaces in the reconstructed text
and counts Unicode code points.

```perl
my $text = join ' ', @{ $request->{data}{args} };
my @words = $text =~ /\S+/g;
```

To adapt the command, change the reply format and add a fixture case
with punctuation or accented characters. Check the expected output in
the reply triple `["PRIVMSG", "#atelier", "..."]`.

[Perl script](https://github.com/teuk/mediabot_v3/blob/master/plugins/scripts/examples-v2/tutorial/tutorial-mesure.pl) · [Perl fixture](https://github.com/teuk/mediabot_v3/blob/master/plugins/scripts/examples-v2/tutorial/tutorial-mesure.pl.test.json)

## 3. Python · Write, read and clear a channel note

The three commands are declared in `tutorial-note.py.manifest.json`.
The script uses `data.command` to select the operation.

Try this sequence in `#atelier`.

```irc
!pnote Démo jeudi à 20 h.
!plirenote
!pnote Nouvelle date.
!plirenote
!peffacenote
!plirenote
```

The three reads return `Note du canal : Démo jeudi à 20 h.`,
`Note du canal : Nouvelle date.` and `Aucune note pour ce canal.`,
in that order. Successful writes and deletions are silent. Read the note
back to check the stored value.

The script reads the current document from `data.storage`, updates the
entry for its own channel, and returns the entire document in a `store`
action. Mediabot writes that document. Returning only the new note would
overwrite the other channels’ notes.

```json
{"type": "store", "data": {"#atelier": "Démo jeudi à 20 h.", "#ailleurs": "Atelier vendredi."}}
```

The keys use IRC RFC1459 case mapping. The fixture verifies that a second
nick can read the note, a different channel keeps its own note, and
deleting the current channel’s note leaves the others intact. The note
is shared by members of its channel. In this example, level `0` lets
anyone read, write or clear it. The script accepts up to 12 notes of
120 UTF-8 bytes each.

To adapt the memo, add a step that exceeds the size limit. After the
rejected write, read the previous note again to check that it survived.

[Python script](https://github.com/teuk/mediabot_v3/blob/master/plugins/scripts/examples-v2/tutorial/tutorial-note.py) · [Python manifest](https://github.com/teuk/mediabot_v3/blob/master/plugins/scripts/examples-v2/tutorial/tutorial-note.py.manifest.json) · [Python fixture](https://github.com/teuk/mediabot_v3/blob/master/plugins/scripts/examples-v2/tutorial/tutorial-note.py.test.json)

## 4. Tcl · Send a link as a NOTICE

Try `!plien docs`, `!plien wiki` or `!plien issues`. The script looks
up the argument in a dictionary of predefined links and sends a `notice`
to `data.nick`. The reply goes to the caller. An unknown key or
multiple arguments produce a usage message, also sent as a NOTICE.

To add a destination, update the Tcl dictionary, the usage message and
the manifest help. In the fixture, set a nick distinct from the channel
and check the recipient, for example
`["NOTICE", "Mina", "https://github.com/teuk/mediabot_v3/wiki"]`.

[Tcl script](https://github.com/teuk/mediabot_v3/blob/master/plugins/scripts/examples-v2/tutorial/tutorial-liens.tcl) · [Tcl fixture](https://github.com/teuk/mediabot_v3/blob/master/plugins/scripts/examples-v2/tutorial/tutorial-liens.tcl.test.json)

## 5. Load an example on the development instance

In the development instance’s Partyline, use the **Owner** role and run
the line for the example you chose. Then run its command in a test channel.

```text
.plugins loadscript examples-v2/tutorial/tutorial-mesure.pl
.plugins loadscript examples-v2/tutorial/tutorial-note.py
.plugins loadscript examples-v2/tutorial/tutorial-liens.tcl
```

When you finish, unload the scripts you loaded.

```text
.plugins unload tutorial-mesure
.plugins unload tutorial-note
.plugins unload tutorial-liens
```

To use an example as a starting point, copy its script and both JSON
files into a new directory under `plugins/scripts`. Keep the full
script filename before `.manifest.json` and `.test.json`. Choose an
unused plugin name and unused commands before loading your copy.

[Next tutorial · Diagnose a script offline](Debug-a-script-offline)
