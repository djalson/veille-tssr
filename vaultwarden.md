# Veille technologique TSSR — Djalil

|Outil|Dépôt|Rôle|Suivi|
|-|-|-|-|
|Vaultwarden|https://github.com/dani-garcia/vaultwarden|Coffre de mots de passe d'équipe|Watch Releases + Security, flux RSS|

---

## Vaultwarden

![Logo de la veille](./logo.png)

### Description

Vaultwarden est un serveur de gestion de mots de passe auto-hébergé, compatible avec les applications Bitwarden (extension de navigateur, application mobile, client de bureau). Il permet à une équipe de partager un coffre de mots de passe chiffré sur son propre serveur, sans passer par le cloud d'un éditeur. Il est écrit en Rust et léger : il tourne sur un petit serveur, voire un Raspberry Pi.

J'ai évalué son dépôt GitHub le 4 décembre 2026 pour savoir si je l'installerais en production.

* **Usage :** héberger soi-même un coffre de mots de passe d'équipe, utilisable avec les clients Bitwarden. *(README du dépôt)*
* **Officiel :** oui pour Vaultwarden : `dani-garcia/vaultwarden` est le dépôt de son créateur, Daniel García, auteur de loin le plus actif de l'historique. Mais Vaultwarden n'est **pas** un produit officiel de Bitwarden : le README précise qu'il n'est pas associé à Bitwarden Inc. et qu'il ne faut pas demander de l'aide au support de Bitwarden. *(README, liste des contributeurs)*
* **Licence :** AGPL-3.0, une licence libre « copyleft » : on peut l'utiliser et le modifier librement, mais une version modifiée proposée en service à d'autres doit publier son code source. *(fichier LICENSE.txt)*
* **Dernière version :** 1.37.5, publiée le 1er novembre 2026. Rythme : environ une version par mois (1.37.0 en juillet, puis 1.37.1 à 1.37.5 d'août à novembre 2026), avec des versions rapprochées quand une faille est corrigée. *(rubrique Releases et tags)*
* **Activité :** dernier commit le 2 décembre 2026, une cinquantaine de commits depuis le 1er novembre. 237 contributeurs dans l'historique, avec une équipe de 4 à 5 mainteneurs réguliers. *(liste des commits ; comptage avec `git shortlog -sn`)*
* **Issues :** seulement 9 tickets ouverts : les tickets sont réservés aux bugs confirmés, les questions passent par les *Discussions* GitHub, le forum et le salon Matrix. Les bugs récents ont des réponses (par exemple 11 commentaires sur un ticket ouvert le 3 décembre). Sur 3 tickets récents, un mainteneur a réagi en un peu plus d'un jour en moyenne, souvent le jour même (réponse, fermeture d'un doublon, ou transfert vers les Discussions). *(onglet Issues, README)*
* **Sécurité :** le projet a un fichier `SECURITY.md` (signalement par avis GitHub privé ou par mail chiffré) et publie ses failles dans l'onglet *Security* : 37 avis, dont 7 publiés le 28 octobre 2026. Seules la dernière version et la branche de développement sont maintenues. *(onglet Security, SECURITY.md)*
* **Installation :** par conteneur Docker (image `vaultwarden/server` sur Docker Hub, ou `ghcr.io/dani-garcia/vaultwarden`), avec Docker Compose. Le coffre web exige **HTTPS** : un reverse proxy est recommandé. Des paquets non officiels existent mais peuvent être en retard. *(README)*
* **Verdict :** **oui, sous conditions.** Le projet est réactif : la CVE que j'ai étudiée a été corrigée dans le code dès le lendemain de sa publication, et la correction est sortie dans une version deux semaines plus tard. Les tickets sont aussi bien triés. Mais un coffre de mots de passe est une cible de choix, et le projet a publié beaucoup de failles en 2026, dont plusieurs « élevées ». En production, je l'installerais :
    1. avec Docker, en appliquant chaque nouvelle version **sous quelques jours**, après une sauvegarde de la base ;
    2. derrière un reverse proxy HTTPS, avec l'interface d'administration `/admin` désactivée ou réservée au réseau interne ;
    3. avec la double authentification obligatoire et des sauvegardes régulières, testées.

### Suivi

Je suis Vaultwarden avec le bouton *Watch* → *Custom* → *Releases* et *Security alerts* sur GitHub, et avec le flux RSS des versions via l'extension Feedbro : `https://github.com/dani-garcia/vaultwarden/releases.atom`.

Faille étudiée : [CVE-2026-95814](./cve-2026-95814.md).

### Lien de la ressource

[https://github.com/dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden)
