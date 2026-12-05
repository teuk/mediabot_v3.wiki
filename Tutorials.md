# Mediabot tutorials

[Tous les tutoriels en français](Tutorials-FR)

Use a **Mediabot 3.8dev** checkout to test your command offline and try it
later on an IRC development instance.

## API v3 plugins

Create the same channel-link command in Perl, Python or Tcl. Change the
response, verify per-channel settings and load your package on one
development channel.

- [Your first API v3 plugin](Writing-a-Mediabot-plugin-v3) · [Français](Writing-a-Mediabot-plugin-v3-FR)
- [Plugin workshop and batch tests](Plugin-workshop) · [Français](Plugin-workshop-FR)
- [Examples by task](https://github.com/teuk/mediabot_v3/tree/master/plugins/examples-v3)

## API v2 scripts

| Step | What you will do | Read |
| --- | --- | --- |
| **1. Write a first script** | Generate a greeting command in Perl, Python or Tcl. Change it to accept a multiword name and verify the reply offline. | [English](Writing-a-Mediabot-script-EN) · [Français](Writing-a-Mediabot-script) |
| **2. Adapt five commands** | Count words, keep a note per channel and send a link as an IRC NOTICE. Start with scripts that already have test fixtures. | [English](Mediabot-script-recipes-EN) · [Français](Mediabot-script-recipes) |
| **3. Diagnose a script offline** | Validate a manifest, inspect the exact input sent to the script and check the recipient of a planned NOTICE before loading the script on IRC. | [English](Debug-a-script-offline) · [Français](Debug-a-script-offline-FR) |

Already have a script that produces an unexpected reply? Go straight to
[Diagnose a script offline](Debug-a-script-offline).

Once you have a working command, use the [plugin and script bridge
reference](Plugin-and-script-bridge) to look up the JSON protocol. See
[Testing](Testing) for the repository’s broader test workflow.
