# Lire un plugin Mediabot en Perl, Python ou Tcl

[Tutoriels](Tutorials-FR) · [Read in English](Plugin-code-and-JSON)

Suis `!lienscanal doc`, envoyé par Nadia dans `#atelier`. Les trois
versions du plugin lisent les arguments, choisissent le lien du canal
et demandent une réponse. Si Nadia tape `!lienscanal wiki`, elle reçoit
le message d’usage en NOTICE privé. Tu peux reprendre les fichiers du
[premier plugin](Writing-a-Mediabot-plugin-v3-FR) pour suivre le code.

## 1. Où intervient le JSON ?

| Élément | Qui le lit | Ce qu’il décrit |
| --- | --- | --- |
| `plugin.json` | Mediabot au chargement | Le paquet, ses commandes, les droits demandés et les réglages possibles. |
| Requête et réponse JSON | Le processus Python ou Tcl et Mediabot à chaque appel | Les données reçues et les actions demandées par le script. |
| `workshop.test.json` | L’atelier hors ligne | Des appels à simuler et les messages IRC attendus. |

L’**API** est le contrat entre Mediabot et ton plugin. Elle définit ce
que le bot fournit, les actions disponibles et les règles qui encadrent
leur exécution. Le **JSON** est un format de données. Le code Perl
natif reçoit des objets Perl à l’exécution. Python et Tcl reçoivent le
même type d’informations sous forme de JSON via le protocole
`mediabot-script-v1`.

Dans un fichier JSON, `{}` délimite un objet avec des clés entre
guillemets, et `[]` une liste ordonnée. `["doc"]` contient un argument,
`[]` signifie que la commande n’a reçu aucun argument. `true` est un
booléen, `"true"` une chaîne. Les fichiers ci-dessous sont en UTF-8.
Utilise des guillemets doubles et sépare les valeurs par des virgules
sans en ajouter après la dernière.

## 2. Lire le manifeste avant le code

Dans les trois `plugin.json` de `lienscanal`, repère les champs suivants.

| Clé | Rôle dans l’exemple |
| --- | --- |
| `api`, `name`, `version` | `api: 3` choisit le contrat des paquets. `name` identifie le paquet et `version` indique sa propre version. |
| `runtime.kind`, `runtime.entrypoint` | Choisissent le langage et le fichier à exécuter. Pour Perl, `runtime.class` donne aussi le nom du paquet Perl à instancier. |
| `commands.lienscanal` | Déclare une commande publique de niveau `0` et le gestionnaire `command_links`. Le préfixe IRC `!` reste en dehors du manifeste. |
| `config_schema.doc_url`, `config_schema.support_url` | Définissent les chaînes acceptées, leur longueur et leur valeur par défaut. Mediabot remet au code la configuration effective du canal. |
| `capabilities` et `activation.default` | Le paquet demande `irc.reply` et `irc.notice` et démarre désactivé. L’opérateur accorde les droits et choisit la politique par canal. |

Cet extrait du manifeste Python montre le lien entre le fichier
exécuté et la commande enregistrée.

```json
{
  "api": 3,
  "runtime": {"kind": "python", "entrypoint": "lib/channel_links.py"},
  "commands": {
    "lienscanal": {"source": "public", "level": 0, "handler": "command_links"}
  }
}
```

Perl appelle la méthode `command_links`. Pour Python et Tcl,
`command_links` arrive dans `data.handler`. Le script peut utiliser
ce champ pour aiguiller plusieurs commandes. Ici il appelle toujours
sa fonction ou procédure `channel_link`, car le paquet ne déclare
qu’une commande.

## 3. Suivre une commande dans les trois langages

Dans chaque version, cherche les mêmes décisions dans cet ordre.
Le programme prend le premier argument ou choisit `doc` par défaut.
Il met l’argument en minuscules, accepte `doc` ou `support`, puis lit
`doc_url` ou `support_url`. L’expression régulière exige une URL
HTTPS au format accepté par cet exemple. Pour un choix inconnu, trop
d’arguments ou un lien invalide, le code demande un NOTICE.

### Perl natif · ChannelLinks.pm

```perl
package Mediabot::Plugin::V3::TutorialChannelLinks;

use strict;
use warnings;
use utf8;

sub new {
    my ($class) = @_;
    return bless {}, $class;
}

sub command_links {
    my ($self, $context, $invocation) = @_;
    my $args = $invocation->args;
    my $choice = lc($args->[0] // 'doc');
    if (@$args > 1 || ($choice ne 'doc' && $choice ne 'support')) {
        return $context->notice($invocation, 'Usage : lienscanal [doc|support]');
    }

    my $url = $invocation->config_value("${choice}_url");
    unless ($url =~ m{\Ahttps://[A-Za-z0-9][A-Za-z0-9.-]*(?:[/?#][!-~]*)?\z}) {
        return $context->notice($invocation, "Lien HTTPS invalide pour $choice.");
    }

    my $label = $choice eq 'doc' ? 'Documentation' : 'Support';
    return $context->reply($invocation, "$label : $url");
}

1;
```

Le constructeur `new` crée l’objet du plugin. `@_` contient les
paramètres de l’appel. L’objet `$invocation` représente la commande
courante. `->args` donne une référence vers la liste des arguments,
et `$args->[0]` lit le premier élément. `// 'doc'` remplace une
valeur absente par `doc`.

`$invocation->config_value("${choice}_url")` lit le réglage choisi.
Le contexte `$context` expose les services autorisés du bot.
`reply($invocation, ...)` demande un message au canal courant et
`notice($invocation, ...)` un message au demandeur.

### Python · channel_links.py

```python
import json
import re
import sys


def channel_link(data):
    args = data["args"]
    choice = args[0].lower() if args else "doc"
    if len(args) > 1 or choice not in ("doc", "support"):
        return {"type": "notice", "text": "Usage : lienscanal [doc|support]"}

    url = data["config"][f"{choice}_url"]
    if not re.fullmatch(r"https://[A-Za-z0-9][A-Za-z0-9.-]*(?:[/?#][!-~]*)?", url):
        return {"type": "notice", "text": f"Lien HTTPS invalide pour {choice}."}

    label = "Documentation" if choice == "doc" else "Support"
    return {"type": "reply", "text": f"{label} : {url}"}


request = json.load(sys.stdin.buffer)
print(json.dumps({
    "protocol": "mediabot-script-v1",
    "ok": True,
    "actions": [channel_link(request["data"])],
}))
```

`json.load(sys.stdin.buffer)` lit l’objet reçu par le programme.
`request["data"]` est un dictionnaire et `data["args"]` une liste.
`args[0].lower() if args else "doc"` protège l’accès au premier
élément quand la liste est vide. `f"{choice}_url"` fabrique la clé
à chercher dans `data["config"]`.

La fonction renvoie un dictionnaire d’action. `json.dumps` le
sérialise dans la liste `actions`, avec le nom du protocole et le
booléen `ok`.

### Tcl · channel_links.tcl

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

    set url [dict get $data config ${choice}_url]
    if {![regexp {^https://[A-Za-z0-9][A-Za-z0-9.-]*([/?#][!-~]*)?$} $url]} {
        return [list notice "Lien HTTPS invalide pour $choice."]
    }

    set label [expr {$choice eq "doc" ? "Documentation" : "Support"}]
    return [list reply "$label : $url"]
}

set request [json::json2dict [read stdin]]
lassign [channel_link [dict get $request data]] type text
set action [json::write object type [json::write string $type] text [json::write string $text]]
puts [json::write object protocol [json::write string mediabot-script-v1] \
    ok true actions [json::write array $action]]
```

`json::json2dict` décode l’objet en dictionnaire Tcl.
`dict get $data config ${choice}_url` descend dans le dictionnaire
`config`. `llength` compte les arguments. `lindex $args 0` prend le
premier, et `string tolower` le met en minuscules.

La procédure renvoie une liste de deux éléments, le type et le texte.
`lassign` les répartit dans les variables `type` et `text`.
`json::write string` échappe ces valeurs, et `json::write array` place
l’action dans une liste JSON. Garde **STDOUT** pour l’unique réponse JSON
et envoie les traces de débogage sur **STDERR**, en Tcl comme en Python.

## 4. Lire ce que reçoit et renvoie un script

Voici la requête Python ou Tcl pour `!lienscanal doc` dans `#atelier`,
avec une adresse de documentation propre à ce canal. Le nom de
commande et les arguments sont transmis dans des champs distincts.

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

La réponse demande à Mediabot de parler dans le canal courant.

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

`ok: true` signifie que le script a produit un résultat exploitable.
Un NOTICE d’usage peut lui aussi être un résultat réussi. Mediabot
valide les objets `actions`, contrôle les droits et la politique en
vigueur, puis détermine le destinataire d’après l’appel. La réponse
du script contient donc `type` et `text` pour chaque action.
En mode `observe`, tu peux avoir un résultat de script valide et
aucun message envoyé sur IRC.

Tu peux enregistrer la requête dans `lienscanal-input.json` à la
racine d’un checkout de travail et essayer la conversion seule.
Ces commandes exécutent les deux scripts directement. L’atelier de
l’étape suivante vérifie aussi le comportement du bot.

```bash
examples=plugins/examples-v3/lienscanal
python3 "$examples/lienscanal-python-v3/lib/channel_links.py" < lienscanal-input.json
tclsh "$examples/lienscanal-tcl-v3/lib/channel_links.tcl" < lienscanal-input.json
```

Remplace `["doc"]` par `["wiki"]` et relance. Cherche
`"type": "notice"` et le texte `Usage : lienscanal [doc|support]`
dans l’action. La mise en forme du JSON imprimé peut varier.

## 5. Vérifier ce que verrait IRC

Enregistre le scénario ci-dessous dans `lienscanal-test.json` à la
racine de ton checkout de travail. Ici `replies` décrit ce que
l’atelier doit capturer sur IRC après traitement. Chaque ligne
attendue est un triplet `[verbe IRC, destinataire, texte]`.
La surcharge de réglage, `config`, se place au niveau de l’étape.
Les arguments, le canal et le nick se placent dans `data`.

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

Lance la même vérification en Perl, Python et Tcl avec les dépendances
du [premier plugin](Writing-a-Mediabot-plugin-v3-FR).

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

Attends-toi à voir deux étapes réussies par langage. Change
volontairement la cible du deuxième triplet de `Nadia` à `#atelier`.
L’étape 2 doit échouer avec `reply mismatch`. Rétablis `Nadia` et
relance pour vérifier le NOTICE privé.

## Et pour un script API v2 ?

Le manifeste voisin `<script>.manifest.json` indique `api: 2` et son
scénario voisin est `<script>.test.json`. Les scripts externes v2 en
Perl, Python et Tcl utilisent aussi `mediabot-script-v1`. Les champs
et actions dépendent toutefois du contrat v2. Le
[premier script](Writing-a-Mediabot-script) montre ce parcours avec
une salutation. Pour un paquet v3 qui réagit à un événement, poursuis
avec [l’atelier plugins](Plugin-workshop-FR).

[Contrat complet API v3][api] · [Protocole des scripts API v2 (EN)](Plugin-and-script-bridge)

[api]: https://github.com/teuk/mediabot_v3/blob/master/docs/PLUGIN_API_V3.md
