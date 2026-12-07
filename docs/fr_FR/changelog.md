# Changelog JeeAlexa

## [1.0.1] - 05/12/2026
### Ajouté et Amélioré
- **Modèle de Scénario dédié pour `Parler (TTS)`** : affiche `Message`, `Volume (0-100)` optionnel (avec suggestions rapides `10`–`100` et respect du plafond nocturne) et `Mode` (`Normal`, `Chuchoter`, `Annonce`) à la place du champ générique `Titre`.
- **Volume (0–100) intégré aux commandes vocales et audio** : pris en charge sur `whisper`, `announcement`, `text_command`, `ask`, `sound`, `music` et `routine` (y compris sur les groupes `WHA`), ainsi que dans le Studio TTS/SSML, le Testeur de commandes et l'onglet Commandes ; appliqué automatiquement lors de la mise à jour du plugin.
- **Renforcement de la cybersécurité** : authentification `X-Daemon-Token` sur l'API locale du démon, transmission du jeton par variable d'environnement, permissions strictes `0600`/`0700` + `.htaccess`, suppression des mots de passe en clair, durcissement des redirections/en-têtes/XSS du proxy, avertissement HTTP non chiffré et installation épinglée de `uv`.
- **Interface et Traductions** : correction du centrage des cartes et du débordement du pied de carte avec badges, traductions complétées en `fr_FR`/`en_US`/`es_ES` et ajout de `sp_SP` pour la détection sur le Market Jeedom.
- **Conformité Jeedom 4.4+ & Debian 13** : compatibilité Debian 13 (`os.max: 13.99`), prérequis Core `4.4+`, callback interne via `network::getNetworkAccess`, suivi standard `dependance`, types génériques multimédia, alertes/confirmations Core 4.4 (`jeedomUtils`/`jeeDialog`) et `htmlstate` en temps réel.

## [1.0.0] - 28/11/2026
### Ajouté et Amélioré
- Première version `1.0.0`.
- Badge `DND` (Ne pas déranger) cliquable dans les widgets Dashboard et Mobile avec mise à jour instantanée.
- Commande `refresh` connectée au bouton de rafraîchissement du widget.

## [0.9.1] - 27/11/2026
### Ajouté et Amélioré
- Mise à jour de la dépendance minimale vers `aioamazondevices >= 18.0.2` (meilleure synchronisation DND et logs push plus propres).
- **Push en temps réel des alarmes, minuteurs et rappels** : nouvelles commandes `next_alarm`, `next_timer` et `next_reminder` mises à jour via `on_notification_event`.
- **Correction de `media_state`** : lecture correcte de `player_state` (`PLAYING`, `PAUSED`, `IDLE`) au lieu de rester sur *Inconnu*.
- **Améliorations du proxy OAuth et de la session** : détection exacte du chemin `/ap/maplanding`, préservation du champ OTP sur les pages CVF, suppression des en-têtes `Permissions-Policy` restrictifs, fermeture propre des sessions `aiohttp` et correction de *Réinitialiser la session* en mémoire.
- **Interface** : activation automatique du bouton *Se connecter avec Amazon* au démarrage du démon et polling silencieux (`global: false`).

## [0.9.0] - 15/11/2026
### Ajouté et Amélioré
- Version bêta v0.9.0 pour Jeedom v4 / v4.4+ avec flux push HTTP/2 en temps réel (`aioamazondevices >= 17.2.12`).
- Découverte automatique des appareils Echo, TV avec Alexa et groupes d'enceintes (`WHA` / Speaker Group).
- **Widget Dashboard complet** : contrôles multimédias (`Play`, `Pause`, `Stop`, `Next`, `Previous`), curseur de volume bidirectionnel, sélecteur de **toutes** les commandes de l'appareil, listes déroulantes de sons, *info skills* et routines synchronisées, ainsi qu'un lien direct (`?` et titre) vers la configuration de l'équipement.
- **TTS sur groupes d'enceintes (`WHA`)** : `speak` diffuse le message en parallèle sur chaque membre du groupe ; prise en charge native du chuchotement (`whisper`) et des balises SSML.
- **Musique et Sons** : prise en charge de `FOURNISSEUR|recherche` (Spotify, TuneIn, Amazon Music, Apple Music, Deezer) et des commandes vocales par texte (`text_command`).
- **Testeur interactif de commandes et Routines** : exemples prêts à l'emploi en 3 langues, synchronisation des routines Alexa et guide d'intégration avec les scénarios Jeedom et la maison connectée.
