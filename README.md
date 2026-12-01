<!-- readme-explicatif-fr -->

# Discord Bot JLG · Montrer l’activité d’un serveur Discord

Afficher des statistiques d’un serveur Discord dans WordPress et régler leur rafraîchissement depuis l’administration.

*Version documentée sur la branche `main`, révision `8ffc7aeb`.*

![Écran de réglages du connecteur Discord sur WordPress, avant configuration du serveur.](docs/readme/01-apercu.webp)

*Écran de réglages du connecteur Discord sur WordPress, avant configuration du serveur.* [Source](https://github.com/JLG-WOCFR-DEV/WP-discord/blob/8ffc7aeb0ad108d67fa8f776f8283cf35fa642f2/discord-bot-jlg/discord-bot-jlg.php)

## L’idée centrale

Le connecteur récupère les informations, le cache les sert aux demandes suivantes et le cron orchestre la mise à jour. Le réglage de durée arbitre entre fraîcheur et volume d’appels.

## Suivre le code

- [`discord-bot-jlg/discord-bot-jlg.php`](https://github.com/JLG-WOCFR-DEV/WP-discord/blob/8ffc7aeb0ad108d67fa8f776f8283cf35fa642f2/discord-bot-jlg/discord-bot-jlg.php)
- [`discord-bot-jlg/inc/class-discord-stats-service.php`](https://github.com/JLG-WOCFR-DEV/WP-discord/blob/8ffc7aeb0ad108d67fa8f776f8283cf35fa642f2/discord-bot-jlg/inc/class-discord-stats-service.php)
- [`discord-bot-jlg/inc/class-discord-cache-gateway.php`](https://github.com/JLG-WOCFR-DEV/WP-discord/blob/8ffc7aeb0ad108d67fa8f776f8283cf35fa642f2/discord-bot-jlg/inc/class-discord-cache-gateway.php)
- [`discord-bot-jlg/inc/class-discord-job-queue.php`](https://github.com/JLG-WOCFR-DEV/WP-discord/blob/8ffc7aeb0ad108d67fa8f776f8283cf35fa642f2/discord-bot-jlg/inc/class-discord-job-queue.php)

## Stack technique

WordPress, PHP, API Discord, cache WordPress, WP-Cron et tests JavaScript.

## Essayer

Configurer un serveur de démonstration, afficher le résultat sur une page, puis vérifier quand un rafraîchissement produit une nouvelle lecture.

Installer ou copier le dossier du plugin sur un site WordPress de test, puis activer l’extension dans l’administration.

## Pour aller plus loin

- [Guide d’origine](README-GUIDE.md)
- [Tutoriel Nodevember de yapitw, modèle éditorial](https://github.com/yapitw/nodevember/blob/main/2026/day02-furniture-v3-corner/tutorial/README.md)
