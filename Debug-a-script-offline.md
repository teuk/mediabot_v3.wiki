# Diagnose a Mediabot script offline

[Tutorials](Tutorials) · [Lire en français](Debug-a-script-offline-FR)

In this exercise, you’ll check what the Tcl command `!plien wiki` receives
and verify that it plans a NOTICE to `Mina`. Use a **Mediabot 3.8dev**
checkout with the workshop dependencies, `tclsh` and Tcllib. Run the
commands from the repository root.

## 1. Check the manifest

```bash
perl tools/mb_plugin_dev.pl validate examples-v2/tutorial/tutorial-liens.tcl
```

Look for `sidecar accepted: tutorial-liens` and `commands: plien`.
If that check fails, confirm that the script and its
`tutorial-liens.tcl.manifest.json` file are next to each other and that
the manifest declares `plien`.

## 2. Inspect the input and planned reply

```bash
perl tools/mb_plugin_dev.pl run examples-v2/tutorial/tutorial-liens.tcl \
  --command plien --channel '#atelier' --nick Mina --arg wiki --show-envelope
```

In the JSON envelope, look for `data.args` containing `["wiki"]`,
`data.channel` set to `#atelier` and `data.nick` set to `Mina`.
Under the planned actions, expect this line.

```text
  notice  Mina: https://github.com/teuk/mediabot_v3/wiki
```

The tool runs the script and displays the actions Mediabot would take.
Mediabot sends no IRC message and writes no plugin state during this run.
Use scripts you trust, since the script itself runs with your account’s
permissions.

Check which input controls the destination. Run the same command with
`--nick Nadia` and keep `--channel '#atelier'`. The NOTICE should now
target `Nadia` with the same URL. If the destination surprises you,
check `data.nick` in the envelope first and then the Tcl code that
sets the target of the `notice` action.

## 3. Exercise a rejected argument

```bash
perl tools/mb_plugin_dev.pl run examples-v2/tutorial/tutorial-liens.tcl \
  --command plien --channel '#atelier' --nick Mina --arg inconnu
```

The planned NOTICE should now read `Usage : plien <docs|wiki|issues>`
and still target `Mina`. Returning a usage message is a successful
execution of this case. An action validation error would make the command
exit with a nonzero status.

## 4. Replay the fixture

```bash
perl tools/plugin_v3_workshop.pl --test-script examples-v2/tutorial/tutorial-liens.tcl
```

Expect `passed 4 offline test step(s).` These steps check valid results,
invalid arguments and the NOTICE destination. When a test reports
`reply mismatch`, compare the IRC verb, target and text in the expected
and captured replies. Keep your cases in the adjacent
`tutorial-liens.tcl.test.json` file.

| Symptom | Where to look |
| --- | --- |
| `sidecar accepted` is missing | Compare the script and manifest filenames, then check `commands.plien`. |
| `data.args` has several items | Use one `--arg` per argument. Quote a value that should remain a single argument. |
| The script replies, but the NOTICE target is wrong | Compare `data.nick` with the second item of the expected triplet. |
| The script returns invalid JSON | Read STDERR and check that STDOUT contains one JSON object. |

[Previous tutorial · Five script commands](Mediabot-script-recipes-EN)
