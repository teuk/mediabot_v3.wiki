# Atelier plugins Mediabot API v3

[Read in English](Plugin-workshop) · [Écrire son premier plugin](Writing-a-Mediabot-plugin-v3-FR)

L’atelier permet de créer un plugin et de tester ses commandes, ses
événements de canal et ses réponses sur un checkout **Mediabot 3.8dev**.
Les exemples ci-dessous utilisent MB1496 ([a04b9924][baseline]) ou une
version ultérieure. Exécute les commandes à la racine du dépôt avec les
[dépendances Perl][setup] de Mediabot. Les exemples Python utilisent
`python3`. Les exemples Tcl utilisent `tclsh` et les modules `json` et
`json::write` de Tcllib.

L’atelier exécute les plugins locaux de confiance dans un environnement
hors ligne. Il passe par le registre des commandes, le bus d’événements
et la file habituels, puis capture les réponses IRC pour les comparer.

Pour te familiariser avec le manifeste et les messages JSON d’un appel,
commence par [Lire le code d’un plugin](Plugin-code-and-JSON-FR). Ici tu
vas surtout manipuler le JSON des scénarios de l’atelier.

Pour passer de l’atelier à un essai sur IRC, suis
[Déployer Lune](Deploy-the-Lune-Tcl-plugin-FR) · [English](Deploy-the-Lune-Tcl-plugin).

Pour un script Tcl ou Python qui reçoit directement une réponse HTTPS,
suis le [tutoriel HTTPS](Read-HTTPS-in-a-Mediabot-script-FR).

La [boîte à outils](Mediabot-script-developer-toolkit-FR) suit une commande du modèle `https`
jusqu’à l’essai sur IRC, avec `--inspect` et les tests hors ligne.

Ajoute `--verify` à `--create` pour générer un premier paquet et
rejouer son scénario avec les capacités du modèle. Le [premier tutoriel](Writing-a-Mediabot-plugin-v3-FR#créer-et-tester-sa-propre-commande)
montre quelle ligne modifier et comment ajuster les réponses attendues.

Poursuis avec l’[atelier Brise-glace](Icebreaker-plugin-lab-FR). Ajoute un thème de discussion en écrivant son test avant le code.

L’[atelier Brise-glace](Icebreaker-plugin-lab-FR) suit un plugin de A à Z.
Lance `--start` pour créer et tester le paquet, modifie le code, puis
utilise `--ready` pour vérifier tes tests et obtenir le plan IRC.

Pour transmettre ton travail, [fabrique puis importe le ZIP de l’atelier](Icebreaker-plugin-lab-FR#7-partage-ton-plugin-et-ses-tests).
Le destinataire peut relire le code et rejouer les mêmes scénarios.

Pour [vérifier le ZIP reçu](Icebreaker-plugin-lab-FR#8-vérifie-le-zip-reçu-en-une-commande), lance `--check-bundle`.
Ajoute `--report` pour retrouver le scénario et l’étape qui échouent.

## Répéter une conversation avec un plugin

`--chat` garde le paquet chargé dans un seul atelier hors ligne.
On y tape des commandes publiques, comme `!v3compteur +1`. Les
arguments sont séparés par des espaces. Pour tester un événement
ou un argument contenant des espaces, utilise `--try --request`.

Essaie deux incréments dans `#workshop`, puis lis la valeur sur
`#club`. Le compteur demande les capacités `irc.reply` et
`storage.kv`. Son stockage d’atelier commence vide à chaque session.

```bash
dialogue=$(mktemp -d)
perl tools/plugin_v3_workshop.pl --chat counter-v3 \
  --directory plugins/examples-v3 --grant irc.reply --grant storage.kv \
  --record "$dialogue/compteur.json"
```

```text
!v3compteur +1
!v3compteur +1
:channel #club
!v3compteur
:channel #workshop
:mode observe
!v3compteur +1
:mode on
!v3compteur
:quit
```

Les valeurs publiques doivent être 1, 2, 0, puis 2. La commande en
`observe` reste silencieuse et le compteur ne change pas. `:quit`
ou la fin de l’entrée enregistre les commandes dans leur ordre
d’exécution. Tu peux aussi fournir les lignes à la console sur son
entrée standard pour refaire la démonstration.

Relis les réponses capturées avant d’en faire une régression.

```bash
perl tools/plugin_v3_workshop.pl --test counter-v3 \
  --directory plugins/examples-v3 --grant irc.reply --grant storage.kv \
  --fixture "$dialogue/compteur.json"
```

Les cinq étapes doivent réussir depuis un nouvel atelier. Les réglages
`:mode` et `:config` s’appliquent au canal courant. `:config {}`
revient aux valeurs par défaut du manifeste. L’[atelier Brise-glace][chat-lab]
montre la même démarche en Perl, Python ou Tcl, avec un NOTICE privé.

## Rejouer une commande et créer un scénario

`--try` essaie une commande publique ou un événement de canal. Il
utilise le même runtime que `--test`. Pour une commande, commence par
ses arguments. Répète `--arg`
pour chaque argument, dans l’ordre.

```bash
perl tools/plugin_v3_workshop.pl --try lune-tcl-v3 --command lune \
  --arg demain --grant irc.reply --grant irc.notice
```

Pour renseigner `data.channel`, `data.nick`, `config` ou un `caller`
de test, passe un objet JSON avec `--request fichier.json`. Le tiret
`-` lit cet objet depuis l’entrée standard. Les champs sont ceux d’une
étape de commande avant l’ajout de ses assertions.

Essaie une réponse HTTPS simulée en partant de la sonde Python.

```bash
perl tools/plugin_v3_workshop.pl --try http-probe-python-v3 \
  --directory plugins/examples-v3/http-check \
  --grant http.fetch --grant irc.reply --request - <<'JSON'
{
  "command": "httpcheck_python",
  "data": {"channel": "#atelier", "nick": "Léa"},
  "http_response": {"status": 200, "body": "Contact: https://example.org\n"}
}
JSON
```

| Dans le résultat | Ce que tu peux vérifier |
| --- | --- |
| `outcome` | `ran` indique une exécution réussie, `denied` un refus d’accès et `off` une politique qui empêche l’appel. Une erreur de script est signalée par un code de sortie non nul. |
| `http_requests` | Nombre d’appels au service HTTPS simulé. Le paquet peut exploiter le corps fourni dans `http_response`. |
| `step` | L’objet à relire avant de l’ajouter à `steps` dans un scénario. Il inclut les messages capturés et `expect: "denied"` si l’appel a été refusé. |

L’exemple donne `ran`, un appel HTTPS simulé et un `PRIVMSG` dans
`#atelier` avec `HTTPS 200` et `Contact OK`. Ajoute `"mode": "observe"`
à l’objet pour vérifier que l’appel peut réussir avec `replies: []`.
En mode `off`, la sortie indique `off` et zéro appel HTTPS. L’étape
rendue retire une réponse simulée restée inutilisée.

Après avoir relu `step`, ajoute-le à un scénario existant ou utilise
`--record fichier.test.json` pendant l’essai pour créer un scénario d’une
étape. L’atelier refuse toute destination déjà présente. Rejoue le
fichier avec `--test --fixture fichier.test.json` et les mêmes capacités.

L’atelier simule IRC et le service HTTPS géré. Il exécute du code local
de confiance, donc un script qui lance lui-même une requête réseau a
besoin de sa propre simulation ou d’un cas qui évite l’appel. Pour les
séquences, les tâches et le stockage, utilise les scénarios `--test`.

### Simuler une arrivée et enregistrer le résultat

Avec `--request`, choisis `command` ou `event` à la racine du JSON.
Pour un événement, `version` vaut `1` par défaut. Le paquet doit déclarer
l’événement et recevoir `events.subscribe`. Le handler utilise les
champs de `data`, ici le nom du canal et le pseudo. `config.greeting`
teste le message personnalisé du canal.

```bash
atelier=$(mktemp -d)
essai="$atelier/arrivee.test.json"
perl tools/plugin_v3_workshop.pl --try join-notice-tcl-v3 \
  --directory plugins/examples-v3/join-notice \
  --grant events.subscribe --grant irc.notice --record "$essai" --request - <<'JSON'
{
  "event": "irc.channel.join",
  "mode": "on",
  "data": {"channel": "#atelier", "nick": "Élodie"},
  "config": {"greeting": "Salut"}
}
JSON
cat -- "$essai"
```

Le handler renvoie `["NOTICE", "Élodie", "Salut, Élodie !"]`, placé
dans le tableau `replies` du fichier. Relis le message avant de faire
du scénario un test de référence.

```bash
perl tools/plugin_v3_workshop.pl --test join-notice-tcl-v3 \
  --directory plugins/examples-v3/join-notice \
  --grant events.subscribe --grant irc.notice --fixture "$essai"
```

Attends une étape réussie. Dans un nouveau fichier, essaie `observe`
pour obtenir `ran` et `replies: []`, puis `off` pour voir un événement
bloqué par la politique. `self-event` indique un PART ou un KICK du bot
filtré par le runtime des scripts externes. Dans le catalogue des
exemples, `join-notice-python-v3` accepte la même entrée.

## Repérer et rejouer les étapes d’un scénario

Dans un scénario long, `--list-steps` affiche les numéros utilisés par
les diagnostics, le type d’étape et sa commande, son événement ou sa
tâche. Pour un `event_batch`, il indique le nombre d’actions. Cette
lecture du JSON se fait sans charger le paquet. Utilise `--directory`
et `--fixture` comme avec `--test`.

```bash
directory=plugins/examples-v3
scenario="$directory/channel-observer-v3/restart.test.json"
perl tools/plugin_v3_workshop.pl --list-steps channel-observer-v3 \
  --directory "$directory" --fixture "$scenario"
```

Le scénario contient dix étapes. L’événement JOIN est à l’étape 3,
la tâche `pulse` à l’étape 5 et le redémarrage simulé à l’étape 6.
Pour examiner ce qui se passe jusqu’au redémarrage, utilise
`--through 6`. L’atelier exécute et vérifie les étapes 1 à 6 dans le
même environnement de test, ce qui conserve les écritures et la
configuration qui précèdent le redémarrage.

```bash
grants=(--grant events.subscribe --grant irc.reply --grant irc.channel_message
        --grant scheduler.jobs --grant storage.kv)
perl tools/plugin_v3_workshop.pl --test channel-observer-v3 \
  --directory "$directory" --fixture "$scenario" --through 6 "${grants[@]}"
```

La sortie indique `steps 1-6 of 10`. L’étape 6 vérifie les valeurs
`Café` et `Thé` après redémarrage. Si le test échoue à `Step 7`,
compare `--through 6` et `--through 7`. Le premier résultat qui échoue
montre à quelle étape une assertion diverge. Les actions d’un lot
forment une seule étape pour `--through`. Un diagnostic `Step 2.4`
désigne la quatrième action de l’étape 2. Une fois la correction
vérifiée, relance le scénario entier avec la même commande en retirant
`--through`.

## Conserver le rapport d’un test

`--test --report FICHIER` écrit un compte rendu JSON, y compris si une
assertion échoue. Le fichier du rapport doit être neuf. Le Workshop
conserve le diagnostic et le code de sortie de l’exécution.

```bash
rapport=$(mktemp -d)/lune.json
perl tools/plugin_v3_workshop.pl --test lune-tcl-v3 --through 2 \
  --grant irc.reply --grant irc.notice --report "$rapport"
cat -- "$rapport"
```

Le scénario de Lune contient quatre étapes. Le rapport en sélectionne
deux et capture les notices IRC de `lune` et `moon`.

| Champ | Ce qu’il contient |
| --- | --- |
| `version`, `package`, `status` | La version du format, le nom du paquet et le résultat global `passed` ou `failed`. |
| `total_steps`, `selected_steps` | La taille du scénario lu et le nombre choisi avec `--through`, ou toutes les étapes par défaut. Les compteurs apparaissent une fois ces informations validées. |
| `steps` | Les étapes tentées avec leur numéro, leur type lorsqu’il est identifiable et leur résultat. `expected_replies` et `captured_replies` donnent les triplets IRC attendus et reçus. |
| `error` | Le diagnostic du Workshop en cas d’échec. Si la préparation échoue, `steps` peut être vide. |

En CI, conserve le JSON parmi les fichiers de l’exécution même quand le
test échoue. Par exemple, ce bloc affiche le rapport et transmet le code
du test. Le chemin parent doit être accessible en écriture.

```bash
rapport=$(mktemp -d)/workshop.json
code=0
perl tools/plugin_v3_workshop.pl --test lune-tcl-v3 \
  --grant irc.reply --grant irc.notice --report "$rapport" || code=$?
if test -f "$rapport"; then
  cat -- "$rapport"
fi
exit "$code"
```

`--fixture` désigne le scénario à tester et `--report` écrit le résultat
de son exécution. Relis les réponses capturées avant de partager un rapport.

## 1. Rejouer l’exemple TOPIC

Depuis la racine du dépôt, choisis `python` ou `tcl` à la première ligne.
Le plugin surveille le sujet d’un canal. Quand le sujet est effacé, il
rappelle le texte demandé par l’opérateur.

```bash
language=python
examples=plugins/examples-v3/topic-watch
perl tools/plugin_v3_workshop.pl --test "topic-watch-$language-v3" \
  --directory "$examples" --fixture "$examples/event-batch.test.json" \
  --grant events.subscribe --grant irc.reply
```

Le résultat attendu est `passed 9 offline API v3 command/event step(s).`
Le `--directory` indique où trouver le paquet. Le `--fixture` choisit
le scénario. Les deux autorisations correspondent à l’abonnement
TOPIC et à la réponse sur un canal.

Le scénario complet fait aussi varier les politiques de canal, simule
des départs et une reconnexion, puis vérifie l’ordre des réponses.

## 2. Suivre une réponse à deux moments

Enregistre le scénario ci-dessous dans `topic-checkpoint.json`, dans un
répertoire de travail. Utilise son chemin pour `--fixture` dans la
commande de l’étape 1. Ici le scénario fournit le canal `#test`, le
sujet vide et le mot obligatoire `Programme`.

```json
{
  "steps": [
    {
      "event_batch": [
        {"policy": "#test", "config": {"required_text": "Programme"}},
        {"event": "irc.channel.topic", "data": {"channel": "#test", "topic": ""}, "expect": "queued"},
        {"checkpoint": {"completed": 0, "replies": []}},
        {"drain": true},
        {"checkpoint": {"completed": 1, "replies": [["PRIVMSG", "#test", "Sujet effacé. Texte attendu : Programme"]]}}
      ],
      "completed": 1,
      "replies": [["PRIVMSG", "#test", "Sujet effacé. Texte attendu : Programme"]]
    }
  ]
}
```

Le résultat attendu est **une étape réussie**. À l’intérieur de cette
étape, lis les trois états suivants.

| Moment | Ce que l’atelier vérifie |
| --- | --- |
| Après `event` | `queued` confirme l’entrée en file. |
| Au premier `checkpoint` | Zéro gestionnaire terminé et aucune réponse. La mise en file a déjà eu lieu. |
| Après `drain`, au second `checkpoint` | Un gestionnaire terminé et un message envoyé à `#test`. Le résultat en fin de lot doit être identique. |

Change `"expect": "queued"` en `"expect": "ignored"` et relance.
L’atelier doit indiquer `Step 1.2`, avec `expected 'ignored', saw 'queued'`.
`1.2` désigne la deuxième action du premier lot. Rétablis `queued`
avant l’essai suivant.

Ajoute `"mode": "observe"` à l’action `policy`. Le plugin travaille
toujours, mais sa sortie est retenue. Garde `"completed": 1` et remplace
les deux listes de réponses après `drain` par `[]`. La réponse reste
vide au premier point de contrôle. Relance pour vérifier cette différence.

## 3. Créer et vérifier ton paquet

```bash
perl tools/plugin_v3_workshop.pl --list-templates
perl tools/plugin_v3_workshop.pl --create topic-practice-v3 --template topic --language python
perl tools/plugin_v3_workshop.pl --validate topic-practice-v3 --grant events.subscribe --grant irc.reply
perl tools/plugin_v3_workshop.pl --test topic-practice-v3 --grant events.subscribe --grant irc.reply
```

Le modèle de commande accepte Perl, Python et Tcl. Les modèles JOIN,
PART, TOPIC et KICK acceptent Python et Tcl et fournissent un manifeste,
un gestionnaire et un scénario de test. `--validate` vérifie le montage
du paquet dans un environnement où il reste désactivé. `--test` exécute
le scénario. Ajoute `--directory` pour utiliser un répertoire de paquets
autre que `plugins` et `--fixture` pour choisir un fichier différent du
`workshop.test.json` du paquet.

## Référence des actions et des résultats

Place chaque `event_batch` dans le tableau `steps` du scénario. Un lot
accepte jusqu’à 64 actions et requiert un abonnement aux événements
monté avec `events.subscribe`. Les actions s’exécutent dans l’ordre.
En fin de lot, l’atelier traite la file et attend la fin des
interpréteurs actifs.

| Action | Usage |
| --- | --- |
| `policy` | Fixe le `mode` d’un canal et les réglages facultatifs `config`. Le mode par défaut est `on`. La politique s’applique aux actions suivantes et reste active entre les lots. |
| `event` | Publie un événement déclaré dans le manifeste. `version` et `data` sont facultatifs. `expect` permet de vérifier immédiatement l’entrée en file. |
| `command` | Appelle une commande publique déclarée par le paquet sous la politique en cours. `data` peut fournir `channel`, `nick` et `args`. `caller` peut fournir un `role` standard et le booléen `authenticated`. |
| `{"start_event": true}` | Lance l’unique événement en file si l’interpréteur Python ou Tcl est libre. Le scénario reprend avant la lecture de sa réponse. |
| `{"part": "#test"}` | Simule le départ de Mediabot d’un canal dans un lot Python ou Tcl. |
| `{"disconnect": true}` | Simule une déconnexion sur tous les canaux rejoints dans un lot Python ou Tcl. Le prochain événement ou la prochaine commande sur un `#canal` peut rétablir la connexion et l’entrée sur ce canal. |
| `{"drain": true}` | Traite la file et attend la fin des interpréteurs actifs avant l’action suivante. |
| `checkpoint` | Vérifie des compteurs cumulés et les réponses IRC exactes à ce point du lot. La boucle reste en pause. |

| `expect` sur | Valeurs acceptées |
| --- | --- |
| `event` | `queued` signifie que l’événement entre en file, `dropped` que la file est pleine et `ignored` que l’événement est filtré, par exemple sur un canal en mode `off`. |
| `command` | `accepted` signifie que l’interpréteur démarre ou qu’un gestionnaire Perl se termine dans le même tour, `denied` que l’accès est refusé et `package_busy` que le créneau du paquet est occupé malgré l’autorisation. |

Place une commande concurrente après `start_event` pour vérifier
`"expect": "package_busy"`. Après `drain`, la même commande peut
attendre `accepted`. Pour vérifier une réponse devenue périmée, simule
`disconnect` après `start_event` ou après le lancement d’une commande
externe. La réponse de l’ancienne session est bloquée.

| Résultat | Signification |
| --- | --- |
| `completed` | Gestionnaires terminés avec succès. Un gestionnaire peut se terminer en silence en mode `observe` ou quand sa réponse est bloquée. Champ obligatoire en fin de lot. |
| `dropped` | Événements rejetés parce que la file est pleine. L’invalidation par changement de politique laisse le compteur intact. Vaut zéro par défaut en fin de lot. |
| `package_busy` | Demandes refusées parce qu’un interpréteur du paquet est occupé. Vaut zéro par défaut en fin de lot. |
| `replies` | Triplets ordonnés contenant le verbe IRC, le destinataire et le texte. Champ obligatoire en fin de lot. Utilise `[]` pour le silence. |

Un point de contrôle accepte au moins un de ces champs. Les compteurs
et les réponses s’accumulent depuis le début du lot, y compris après
`drain`. En cas d’écart, l’atelier indique les numéros de l’étape et de
l’action.

L’atelier couvre aussi les commandes et événements isolés, les tâches
planifiées, le stockage, les erreurs attendues et les redémarrages
simulés. Consulte le [guide complet de l’atelier][reference], le
[contrat API v3][api] et les [exemples][examples]. Pour un script API v2,
voir [Diagnostiquer un script hors ligne](Debug-a-script-offline-FR).

[baseline]: https://github.com/teuk/mediabot_v3/commit/a04b99240d0f3810cf0806858b0fc3e47f84664d
[setup]: https://github.com/teuk/mediabot_v3/blob/master/docs/DEVELOPING.md
[reference]: https://github.com/teuk/mediabot_v3/blob/master/docs/PLUGIN_WORKSHOP.md
[api]: https://github.com/teuk/mediabot_v3/blob/master/docs/PLUGIN_API_V3.md
[examples]: https://github.com/teuk/mediabot_v3/tree/master/plugins/examples-v3
[chat-lab]: Icebreaker-plugin-lab-FR
