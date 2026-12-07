# Lire un plugin Mediabot en Perl, Python ou Tcl

[Tutoriels](Tutorials-FR) · [Read in English](Plugin-code-and-JSON)

Suis `!lienscanal doc`, envoyé par Nadia dans `#atelier`. Les trois
versions du plugin lisent les arguments, choisissent le lien du canal
et demandent une réponse. Si Nadia tape `!lienscanal wiki`, elle reçoit
le message d’usage en NOTICE privé. Tu peux reprendre les fichiers du
[premier plugin](Writing-a-Mediabot-plugin-v3-FR) pour suivre le code.

Pour repérer les fichiers et leurs rôles, commence par [Arborescence et JSON](Plugin-structure-and-JSON-FR).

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

Les numéros correspondent aux fichiers source. Lis un bloc, puis suis
les valeurs indiquées sous le code. Dans le premier passage, suppose
que Nadia a envoyé `!lienscanal doc` dans `#atelier` et que Mediabot a
fourni `https://example.org/atelier?lang=fr#debut` dans `doc_url`.

Les trois implémentations utilisent le même filtre de forme pour le lien.
Il demande le préfixe `https://`, puis un nom qui commence par une
lettre ou un chiffre. `[A-Za-z0-9.-]*` autorise ensuite des lettres,
chiffres, points et tirets. Le suffixe facultatif `[/?#][!-~]*` accepte
un chemin, une requête ou un fragment en ASCII imprimable sans espace.
Le filtre s’applique à la chaîne entière. Ici le plugin affiche le lien
fourni par l’opérateur.

### Perl natif · ChannelLinks.pm

[Fichier complet](https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-perl-v3/lib/ChannelLinks.pm)

#### Lignes 1–10 · Déclarer et construire le module

```perl
package Mediabot::Plugin::V3::TutorialChannelLinks;

use strict;
use warnings;
use utf8;

sub new {
    my ($class) = @_;
    return bless {}, $class;
}
```

- **Ligne 1** — `package` déclare le nom du module. Il correspond à `runtime.class` dans le manifeste Perl.
- **Lignes 3–5** — `strict` impose notamment la déclaration des variables, `warnings` signale des usages suspects et `utf8` permet les accents dans le fichier source.
- **Lignes 7–9** — `new` est le constructeur. Le premier élément de `@_` donne le nom de la classe. `bless {}, $class` crée un objet à partir d’une référence vers un dictionnaire Perl vide.

#### Lignes 12–18 · Lire la commande et traiter un mauvais argument

```perl
sub command_links {
    my ($self, $context, $invocation) = @_;
    my $args = $invocation->args;
    my $choice = lc($args->[0] // 'doc');
    if (@$args > 1 || ($choice ne 'doc' && $choice ne 'support')) {
        return $context->notice($invocation, 'Usage : lienscanal [doc|support]');
    }
```

- **Lignes 12–13** — `command_links` est la méthode enregistrée dans le manifeste. Mediabot lui passe l’objet du plugin, les services du bot et les données de cet appel.
- **Ligne 14** — `$invocation->args` donne une référence vers la liste des arguments. Pour Nadia, cette liste contient `doc`.
- **Ligne 15** — `->[0]` lit le premier élément, `//` fournit `doc` si la valeur est indéfinie et `lc` la met en minuscules. `SUPPORT` devient donc `support`.
- **Lignes 16–18** — `@$args > 1` compare le nombre d’arguments à un. `ne` compare les chaînes. La condition accepte au plus un argument, et seulement `doc` ou `support` comme choix. `return` termine le traitement après la demande de NOTICE.

#### Lignes 20–29 · Lire le lien et demander une réponse

```perl
    my $url = $invocation->config_value("${choice}_url");
    unless ($url =~ m{\Ahttps://[A-Za-z0-9][A-Za-z0-9.-]*(?:[/?#][!-~]*)?\z}) {
        return $context->notice($invocation, "Lien HTTPS invalide pour $choice.");
    }

    my $label = $choice eq 'doc' ? 'Documentation' : 'Support';
    return $context->reply($invocation, "$label : $url");
}

1;
```

- **Ligne 20** — `"${choice}_url"` devient `"doc_url"`. `config_value` lit le réglage effectif du canal.
- **Lignes 21–23** — `=~ m{...}` compare l’URL au motif. `\A` et `\z` en délimitent le début et la fin. `unless` demande un NOTICE quand le motif échoue.
- **Lignes 25–26** — `eq` reconnaît `doc` et `? :` choisit le libellé. Perl insère le libellé et le lien dans le texte entre guillemets. `$context->reply` demande sa livraison dans le canal de la commande.
- **Ligne 29** — `1;` fournit la valeur vraie attendue par Perl lorsque le module est chargé.

### Python · channel_links.py

[Fichier complet](https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-python-v3/lib/channel_links.py)

#### Lignes 1–10 · Charger les bibliothèques et vérifier le choix

```python
import json
import re
import sys


def channel_link(data):
    args = data["args"]
    choice = args[0].lower() if args else "doc"
    if len(args) > 1 or choice not in ("doc", "support"):
        return {"type": "notice", "text": "Usage : lienscanal [doc|support]"}
```

- **Lignes 1–3** — `json` décode et encode le JSON, `re` fournit les expressions régulières et `sys` donne accès à l’entrée standard.
- **Lignes 6–7** — `def` définit la fonction. `data` est le dictionnaire fourni à l’appel, et `data["args"]` en extrait la liste d’arguments.
- **Ligne 8** — `if args else "doc"` vérifie que la liste contient un élément avant d’accéder à `args[0]`. `.lower()` met ce premier argument en minuscules.
- **Lignes 9–10** — `len(args)` compte les arguments. `not in` vérifie si le choix manque dans la liste des deux options acceptées. Si l’un des tests est vrai, la fonction renvoie immédiatement un dictionnaire d’action `notice`.

#### Lignes 12–17 · Construire l’action

```python
    url = data["config"][f"{choice}_url"]
    if not re.fullmatch(r"https://[A-Za-z0-9][A-Za-z0-9.-]*(?:[/?#][!-~]*)?", url):
        return {"type": "notice", "text": f"Lien HTTPS invalide pour {choice}."}

    label = "Documentation" if choice == "doc" else "Support"
    return {"type": "reply", "text": f"{label} : {url}"}
```

- **Ligne 12** — `f"{choice}_url"` construit `"doc_url"`. Les deux accès par crochets récupèrent `config`, puis la valeur de cette clé.
- **Lignes 13–14** — `re.fullmatch` vérifie l’URL entière. Le préfixe `r` transmet la chaîne brute au moteur d’expressions régulières. Si l’URL échoue au filtre, le dictionnaire renvoyé contient le NOTICE d’erreur.
- **Lignes 16–17** — L’expression conditionnelle choisit le libellé. La chaîne formatée compose le message, et `return` livre le dictionnaire d’action au code qui a appelé la fonction.

#### Lignes 20–25 · Transformer le résultat en JSON

```python
request = json.load(sys.stdin.buffer)
print(json.dumps({
    "protocol": "mediabot-script-v1",
    "ok": True,
    "actions": [channel_link(request["data"])],
}))
```

- **Ligne 20** — `json.load(sys.stdin.buffer)` lit la requête depuis le flux d’entrée et la convertit en dictionnaire Python.
- **Lignes 21–25** — `channel_link(request["data"])` renvoie une action que les crochets placent dans un tableau à un élément. `json.dumps` produit le texte JSON, avec `True` converti en `true`. `print` écrit la réponse sur la sortie standard.

### Tcl · channel_links.tcl

[Fichier complet](https://github.com/teuk/mediabot_v3/blob/master/plugins/examples-v3/lienscanal/lienscanal-tcl-v3/lib/channel_links.tcl)

#### Lignes 1–15 · Préparer Tcl et lire les arguments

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
```

- **Lignes 1–2** — `package require` charge les modules Tcllib qui lisent et écrivent le JSON.
- **Lignes 4–5** — `fconfigure` fixe le décodage de `stdin` et l’encodage de `stdout` à UTF-8. Les messages accentués traversent les deux flux.
- **Lignes 7–11** — `proc` définit une procédure avec le paramètre `data`. Les crochets exécutent la commande à l’intérieur. Ici `dict get` lit `args`, `llength` compte les éléments et `lindex` sélectionne le premier. Avec une liste vide, `choice` garde la valeur `doc`.
- **Lignes 13–15** — `ni` signifie « absent de cette liste ». Le retour contient deux éléments, le type `notice` et le texte. Les accolades autour du texte d’usage gardent les crochets de `[doc|support]` littéraux.

#### Lignes 17–24 · Choisir le lien et le texte

```tcl
    set url [dict get $data config ${choice}_url]
    if {![regexp {^https://[A-Za-z0-9][A-Za-z0-9.-]*([/?#][!-~]*)?$} $url]} {
        return [list notice "Lien HTTPS invalide pour $choice."]
    }

    set label [expr {$choice eq "doc" ? "Documentation" : "Support"}]
    return [list reply "$label : $url"]
}
```

- **Ligne 17** — `dict get $data config ${choice}_url` descend dans `config` et lit la clé calculée, par exemple `doc_url`.
- **Lignes 18–20** — `regexp` teste le motif entre accolades. `^` et `$` l’ancrent aux extrémités, et `!` inverse le résultat du test. Un lien invalide renvoie une liste `notice` accompagnée du motif du refus.
- **Lignes 22–24** — `expr` évalue le choix du libellé, puis `list` assemble deux éléments, `reply` et le message. L’accolade finale ferme la procédure.

#### Lignes 26–30 · Écrire la réponse JSON

```tcl
set request [json::json2dict [read stdin]]
lassign [channel_link [dict get $request data]] type text
set action [json::write object type [json::write string $type] text [json::write string $text]]
puts [json::write object protocol [json::write string mediabot-script-v1] \
    ok true actions [json::write array $action]]
```

- **Ligne 26** — `read stdin` lit la requête. `json::json2dict` la décode sous forme de dictionnaire Tcl.
- **Ligne 27** — `dict get $request data` récupère le contenu de la requête pour `channel_link`. `lassign` répartit le résultat entre les variables `type` et `text`.
- **Ligne 28** — `json::write string` produit des chaînes JSON correctement échappées. `json::write object` assemble ces valeurs dans l’objet d’action.
- **Lignes 29–30** — `json::write array` enveloppe l’action dans le tableau `actions`. `true` est écrit comme booléen JSON. Le caractère `\` poursuit la commande sur la ligne suivante et `puts` écrit le résultat sur `stdout`.

### Prévoir le résultat avant de lancer le test

Garde Nadia comme demandeuse dans `#atelier`. Regarde à quelle ligne
le traitement se termine pour chaque entrée.

| Entrée de la commande | Décision du code | Résultat dans l’atelier |
| --- | --- | --- |
| `!lienscanal` | La liste vide donne le choix `doc`. Le code lit `doc_url`. | `PRIVMSG` vers `#atelier` si le lien est valide. |
| `!lienscanal SUPPORT` | Le choix devient `support`. Le code lit `support_url`. | `PRIVMSG` vers `#atelier` avec le lien d’aide. |
| `!lienscanal doc support` | La liste contient deux arguments. La branche d’usage se termine avant la lecture des réglages. | `NOTICE` vers Nadia avec le message d’usage. |
| `!lienscanal doc` avec `doc_url` à `http://example.org/doc` | Le choix est valide et le filtre d’URL échoue. | `NOTICE` vers Nadia avec le message de lien HTTPS invalide. |

Poursuis avec les exemples JSON ci-dessous pour vérifier ce que le script
renvoie, puis avec l’atelier pour vérifier à qui Mediabot répond.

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
