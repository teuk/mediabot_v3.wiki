# Tutoriels Mediabot

[All tutorials in English](Tutorials)

Pars d’un checkout **Mediabot 3.8dev** et lance les commandes Bash depuis
sa racine. Chaque tutoriel donne un résultat à vérifier hors ligne.
Les sections **IRC** ou **Partyline** servent à un essai facultatif sur
une instance de développement.

Tu découvres les plugins Mediabot ? [Crée un paquet et écris ton premier scénario](Start-developing-plugins-FR).

## Créer un plugin dans ton langage

| Langage ou guide | Français | English |
| --- | --- | --- |
| Perl | [Français](Perl-plugin-lab-FR) | [English](Perl-plugin-lab) |
| Python | [Français](Python-plugin-lab-FR) | [English](Python-plugin-lab) |
| Tcl | [Français](Tcl-plugin-lab-FR) | [English](Tcl-plugin-lab) |
| Arborescence et JSON | [Français](Plugin-structure-and-JSON-FR) | [English](Plugin-structure-and-JSON) |

## Choisir par où commencer

| Ce que tu veux faire | Commence ici | Ce que tu vas vérifier |
| --- | --- | --- |
| Choisir un modèle, inspecter et tester un script | [Boîte à outils](Mediabot-script-developer-toolkit-FR) · [English](Mediabot-script-developer-toolkit) | Génère un paquet de travail et vérifie-le avant un essai IRC. |
| Écrire une commande en Perl, Python ou Tcl | [Ton premier plugin API v3](Writing-a-Mediabot-plugin-v3-FR) · [English](Writing-a-Mediabot-plugin-v3) | Crée et teste une commande, modifie sa réponse et ajuste son scénario JSON. |
| Développer un plugin de A à Z | [Atelier Brise-glace](Icebreaker-plugin-lab-FR) · [English](Icebreaker-plugin-lab) | Lance une commande qui répond déjà, ajoute un thème et un test, puis prépare l’essai sur IRC. |
| Partager un plugin et ses tests | [Créer et importer le ZIP](Icebreaker-plugin-lab-FR#7-partage-ton-plugin-et-ses-tests) · [English](Icebreaker-plugin-lab#7-share-your-plugin-and-its-tests) | Rejoue les scénarios depuis la copie reçue. |
| Contrôler le ZIP reçu | [Vérifier et conserver le rapport](Icebreaker-plugin-lab-FR#8-vérifie-le-zip-reçu-en-une-commande) · [English](Icebreaker-plugin-lab#8-check-the-received-zip-in-one-command) | Rejoue le ZIP dans un atelier temporaire et localise les échecs. |
| Transformer un dialogue en test | [Console hors ligne](Plugin-workshop-FR#répéter-une-conversation-avec-un-plugin) · [English](Plugin-workshop#rehearse-a-conversation-with-a-plugin) | Joue un dialogue sur deux canaux puis rejoue les réponses enregistrées dans le même ordre. |
| Comprendre le code d’un plugin et les JSON | [Lire le code en Perl, Python ou Tcl](Plugin-code-and-JSON-FR) · [English](Plugin-code-and-JSON) | Suis une commande du manifeste jusqu’à la réponse IRC et rejoue-la dans les trois langages. |
| Lire une réponse HTTPS en Tcl ou Python | [Le tutoriel HTTPS](Read-HTTPS-in-a-Mediabot-script-FR) · [English](Read-HTTPS-in-a-Mediabot-script) | Vérifie le transport puis lis un échantillon JSON lunaire. |
| Déployer un plugin Tcl qui interroge une API | [Déployer Lune](Deploy-the-Lune-Tcl-plugin-FR) · [English](Deploy-the-Lune-Tcl-plugin) | Rejoue une requête JSON, simule une panne USNO et active la commande sur un canal. |
| Réagir à un événement sur un canal | [Atelier plugins API v3](Plugin-workshop-FR) · [English](Plugin-workshop) | Simule l’effacement d’un sujet et vérifie à quel moment le plugin répond. |
| Écrire ou adapter un script accompagné d’un `.manifest.json` | [Ton premier script API v2](Writing-a-Mediabot-script) · [English](Writing-a-Mediabot-script-EN) | Fais accepter un nom en plusieurs mots à une commande de salutation en Perl, Python ou Tcl. |
| Ajouter un comportement à un script API v2 | [Cinq commandes à adapter](Mediabot-script-recipes) · [English](Mediabot-script-recipes-EN) | Compte des mots, conserve une note par canal ou envoie un NOTICE privé. |
| Comprendre une réponse inattendue ou absente | [Diagnostiquer un script API v2 hors ligne](Debug-a-script-offline-FR) · [English](Debug-a-script-offline) | Inspecte les arguments et vérifie la destination IRC avant de charger le script. |

Un paquet API v3 a un `plugin.json` à sa racine. Un script API v2 est
accompagné d’un fichier `<script>.manifest.json`. Repère ces fichiers
si tu pars d’un exemple écrit par quelqu’un d’autre.

## Trouver un exemple après ta première commande

- [Exemples API v3 par tâche][examples] pour les commandes, les réglages,
  le stockage et les événements de canal.
- [Protocole des plugins et scripts (EN)](Plugin-and-script-bridge) pour
  les messages JSON échangés avec un script externe.
- [Tests du dépôt (EN)](Testing) pour valider plus largement le projet.

[examples]: https://github.com/teuk/mediabot_v3/tree/master/plugins/examples-v3
