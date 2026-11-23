# Diagnostiquer un script Mediabot hors ligne

[Tutoriels](Tutorials-FR) · [Read in English](Debug-a-script-offline)

Dans cet exercice, tu vas vérifier ce que reçoit la commande Tcl
`!plien wiki` et contrôler qu’elle prévoit un NOTICE à `Mina`.
Utilise un checkout **Mediabot 3.8dev** avec les dépendances de
l’atelier, `tclsh` et Tcllib. Lance les commandes depuis la racine du dépôt.

## 1. Vérifier le manifeste

```bash
perl tools/mb_plugin_dev.pl validate examples-v2/tutorial/tutorial-liens.tcl
```

Cherche `sidecar accepted: tutorial-liens` et `commands: plien`.
En cas d’échec, vérifie que le script et son fichier
`tutorial-liens.tcl.manifest.json` sont côte à côte et que le manifeste
déclare `plien`.

## 2. Inspecter l’entrée et la réponse prévue

```bash
perl tools/mb_plugin_dev.pl run examples-v2/tutorial/tutorial-liens.tcl \
  --command plien --channel '#atelier' --nick Mina --arg wiki --show-envelope
```

Dans l’enveloppe JSON, vérifie que `data.args` contient `["wiki"]`,
que `data.channel` vaut `#atelier` et que `data.nick` vaut `Mina`.
Dans les actions prévues, attends-toi à voir cette ligne.

```text
  notice  Mina: https://github.com/teuk/mediabot_v3/wiki
```

L’outil exécute le script et affiche les actions que Mediabot prendrait.
Pendant cet essai, Mediabot n’envoie aucun message IRC et n’écrit aucun
état du plugin. Utilise des scripts de confiance, car le script lui-même
s’exécute avec les droits de ton compte.

## 3. Essayer un argument inconnu

```bash
perl tools/mb_plugin_dev.pl run examples-v2/tutorial/tutorial-liens.tcl \
  --command plien --channel '#atelier' --nick Mina --arg inconnu
```

Le NOTICE prévu doit maintenant contenir `Usage : plien <docs|wiki|issues>`
et toujours cibler `Mina`. Le message d’usage est le résultat attendu pour
ce cas. Si une action échoue à la validation, la commande rend un code de
sortie différent de zéro.

## 4. Rejouer le scénario

```bash
perl tools/plugin_v3_workshop.pl --test-script examples-v2/tutorial/tutorial-liens.tcl
```

Le résultat attendu est `passed 4 offline test step(s).` Ces étapes
vérifient les réponses valides, les arguments invalides et le destinataire
du NOTICE. Si le test affiche `reply mismatch`, compare le verbe IRC, la
cible et le texte des réponses attendues et capturées. Garde tes cas dans
le fichier voisin `tutorial-liens.tcl.test.json`.

[Tutoriel précédent · Cinq commandes](Mediabot-script-recipes)
