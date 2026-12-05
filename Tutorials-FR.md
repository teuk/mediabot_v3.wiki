# Tutoriels Mediabot

[All tutorials in English](Tutorials)

Utilise un checkout **Mediabot 3.8dev** pour tester ta commande hors
ligne, puis l’essayer sur une instance IRC de développement.

## Plugins API v3

Crée la même commande de liens en Perl, Python ou Tcl. Modifie la
réponse, vérifie les réglages par canal et charge ton paquet sur un
canal de développement.

- [Ton premier plugin API v3](Writing-a-Mediabot-plugin-v3-FR) · [English](Writing-a-Mediabot-plugin-v3)
- [Atelier plugins et tests par lots](Plugin-workshop-FR) · [English](Plugin-workshop)
- [Exemples par tâche](https://github.com/teuk/mediabot_v3/tree/master/plugins/examples-v3)

## Scripts API v2

| Étape | Ce que tu vas faire | Lire |
| --- | --- | --- |
| **1. Écrire un premier script** | Génère une commande de salutation en Perl, Python ou Tcl. Adapte-la à un nom en plusieurs mots et vérifie la réponse hors ligne. | [Français](Writing-a-Mediabot-script) · [English](Writing-a-Mediabot-script-EN) |
| **2. Adapter cinq commandes** | Compte des mots, tiens un mémo par canal et envoie un lien en NOTICE. Pars de scripts qui ont déjà leurs scénarios de test. | [Français](Mediabot-script-recipes) · [English](Mediabot-script-recipes-EN) |
| **3. Diagnostiquer un script hors ligne** | Valide un manifeste, inspecte les données reçues par le script et vérifie le destinataire d’un NOTICE avant de charger le script sur IRC. | [Français](Debug-a-script-offline-FR) · [English](Debug-a-script-offline) |

Si tu as déjà un script dont la réponse te surprend, passe directement
à [Diagnostiquer un script hors ligne](Debug-a-script-offline-FR).

Une fois ta commande prête, consulte la [référence du protocole des
scripts (EN)](Plugin-and-script-bridge) pour le contrat JSON et
[la page des tests (EN)](Testing) pour le parcours de validation du dépôt.
