# Mediabot tutorials

[Tous les tutoriels en français](Tutorials-FR)

Start from a **Mediabot 3.8dev** checkout. Run the Bash examples at the
root of that checkout. Each tutorial gives you a result you can check
offline. Sections marked **IRC** or **Partyline** are for an optional
trial on a development instance.

New to Mediabot plugins? [Create a package and write your first fixture](Start-developing-plugins).

## Build a plugin in your language

| Language or guide | English | Français |
| --- | --- | --- |
| Perl | [English](Perl-plugin-lab) | [Français](Perl-plugin-lab-FR) |
| Python | [English](Python-plugin-lab) | [Français](Python-plugin-lab-FR) |
| Tcl | [English](Tcl-plugin-lab) | [Français](Tcl-plugin-lab-FR) |
| Package layout and JSON | [English](Plugin-structure-and-JSON) | [Français](Plugin-structure-and-JSON-FR) |

## Choose a starting point

| What you want to do | Start here | What you will check |
| --- | --- | --- |
| Choose a template, inspect and test a script | [Developer toolkit](Mediabot-script-developer-toolkit) · [Français](Mediabot-script-developer-toolkit-FR) | Generate a package and verify it before an IRC trial. |
| Write a new command in Perl, Python or Tcl | [Your first API v3 plugin](Writing-a-Mediabot-plugin-v3) · [Français](Writing-a-Mediabot-plugin-v3-FR) | Create and test a command, change its reply and update its JSON scenario. |
| Build a plugin from start to finish | [Icebreaker lab](Icebreaker-plugin-lab) · [Français](Icebreaker-plugin-lab-FR) | Start with a working command, add a topic and a test, and prepare the IRC trial. |
| Share a plugin and its tests | [Create and import the ZIP](Icebreaker-plugin-lab#7-share-your-plugin-and-its-tests) · [Français](Icebreaker-plugin-lab-FR#7-partage-ton-plugin-et-ses-tests) | Replay the scenarios using the received copy. |
| Check a received ZIP | [Verify it and keep the report](Icebreaker-plugin-lab#8-check-the-received-zip-in-one-command) · [Français](Icebreaker-plugin-lab-FR#8-vérifie-le-zip-reçu-en-une-commande) | Replay its fixtures in a temporary workspace and locate any failures. |
| Turn a channel conversation into a test | [Offline chat](Plugin-workshop#rehearse-a-conversation-with-a-plugin) · [Français](Plugin-workshop-FR#répéter-une-conversation-avec-un-plugin) | Play a dialogue on two channels and replay the recorded responses in order. |
| Read a plugin’s code and JSON | [Read the code in Perl, Python or Tcl](Plugin-code-and-JSON) · [Français](Plugin-code-and-JSON-FR) | Follow a command from the manifest to the IRC reply and replay it in all three languages. |
| Read an HTTPS response in Tcl or Python | [The HTTPS tutorial](Read-HTTPS-in-a-Mediabot-script) · [Français](Read-HTTPS-in-a-Mediabot-script-FR) | Verify the transport and read a lunar JSON sample. |
| Deploy a Tcl plugin that reads an API | [Deploy Lune](Deploy-the-Lune-Tcl-plugin) · [Français](Deploy-the-Lune-Tcl-plugin-FR) | Replay a JSON request, simulate a USNO outage and enable the command on one channel. |
| React to a channel event | [API v3 plugin workshop](Plugin-workshop) · [Français](Plugin-workshop-FR) | Simulate a cleared topic and check exactly when the plugin replies. |
| Write or adapt a script with a `.manifest.json` next to it | [Your first API v2 script](Writing-a-Mediabot-script-EN) · [Français](Writing-a-Mediabot-script) | Make a greeting accept a multiword name in Perl, Python or Tcl. |
| Add a behavior to an API v2 script | [Five script commands](Mediabot-script-recipes-EN) · [Français](Mediabot-script-recipes) | Count text, store a channel note or send a private NOTICE. |
| Diagnose a missing or unexpected script reply | [Diagnose an API v2 script offline](Debug-a-script-offline) · [Français](Debug-a-script-offline-FR) | Inspect the command arguments and check the exact IRC destination before loading anything. |

An API v3 package has a `plugin.json` at its root. An API v2 script
has a companion file named `<script>.manifest.json`. Check for those
files when you open someone else’s example.

## Look up an example after your first command

- [API v3 examples by task][examples] for commands, settings, state, and
  channel events.
- [Plugin and script bridge](Plugin-and-script-bridge) for the JSON
  messages exchanged with an external script.
- [Testing](Testing) for the repository’s broader test workflow.

[examples]: https://github.com/teuk/mediabot_v3/tree/master/plugins/examples-v3
