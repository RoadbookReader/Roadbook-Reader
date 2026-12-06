# Roadbook Reader

**Français** · [English below](#english)

Roadbook Reader est une application Android qui lit les roadbooks de rallye au format GPX OpenRally : notes en tulipes, odomètre, carte, waypoints, chronos et pénalités, groupes d'amis, alerte secours. Elle va avec le [générateur de roadbook](https://github.com/RoadbookReader/RoadBook-Creator), qui fabrique les fichiers GPX.

Ce dépôt ne contient que le fichier d'installation de la dernière version (pas le code).

## Installer l'application

1. Sur ton téléphone ou ta tablette Android (Android 8 ou plus récent), ouvre [`RoadbookReader.apk`](RoadbookReader.apk) et télécharge-le.
2. Ouvre le fichier téléchargé. Android demande d'autoriser l'installation d'applications depuis cette source : autorise-la.
3. Si Google Play Protect affiche un avertissement (l'appli ne vient pas du Play Store), choisis « Installer quand même ».

## Mises à jour

Rien à faire : au lancement, l'appli regarde s'il existe une version plus récente. Si oui, elle affiche « Nouvelle version disponible » avec les nouveautés. Touche « METTRE À JOUR », puis « Installer ». Tes réglages et tes sessions sont conservés.

Le fichier [`version.json`](version.json) indique la dernière version publiée ; il est lu par l'appli.

## Confidentialité

L'appli utilise la position GPS pendant la course. Les positions ne sont partagées qu'avec les groupes d'amis que tu choisis, et seulement si tu actives le partage. Les fichiers GPX viennent de ton téléphone ou de dossiers Google Drive partagés par lien que tu indiques toi-même.

---

## English

Roadbook Reader is an Android app that reads rally roadbooks in OpenRally GPX format: tulip notes, odometer, map, waypoints, timers and penalties, friends’ groups, rescue alert. It goes with the [roadbook generator](https://github.com/RoadbookReader/RoadBook-Creator), which builds the GPX files.

This repository only holds the installation file of the latest version (no source code).

### Install

1. On your Android phone or tablet (Android 8 or newer), open [`RoadbookReader.apk`](RoadbookReader.apk) and download it.
2. Open the downloaded file. Android asks you to allow installing apps from this source: allow it.
3. If Google Play Protect shows a warning (the app does not come from the Play Store), choose “Install anyway”.

### Updates

Nothing to do: at launch the app checks whether a newer version exists. If so, it shows “New version available” with what’s new. Tap “UPDATE”, then “Install”. Your settings and sessions are kept.

The [`version.json`](version.json) file tells which version is the latest; the app reads it.

### Privacy

The app uses GPS position during the ride. Positions are only shared with the friends’ groups you choose, and only if you turn sharing on. GPX files come from your device or from Google Drive folders, shared by link, that you provide yourself.
