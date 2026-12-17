# Canapéro

Canapéro est une application Android TV pour regarder **votre propre abonnement** (panel Xtream Codes) : chaînes
en direct, films et séries, avec une page d'accueil et des recommandations. Elle ne fournit aucun contenu ni aucun
abonnement : vous entrez les vôtres au premier lancement.

Ce dépôt ne contient que les versions publiées (l'APK). Le code source est privé.

## Installer avec Downloader

1. Sur la box Android TV, installez **Downloader** (by AFTVnews) depuis le Play Store.
2. Autorisez Downloader à installer des applications : Paramètres → Applications → Accès spécial → Installer des
   applis inconnues → Downloader → Autoriser (le chemin varie selon la box).
3. Dans Downloader, tapez le code **3128618**, ou cette adresse :

   ```text
   https://github.com/colinBranca/canapero-releases/releases/latest/download/canapero.apk
   ```

4. Installez, puis ouvrez Canapéro et entrez votre abonnement.

## Mettre à jour

Refaites l'étape 3 : le code et l'adresse donne toujours la dernière version. La mise à jour s'installe par-dessus et garde vos
données (historique, Ma liste, favoris, connexion).

Les nouveautés de chaque version sont dans les [Releases](https://github.com/colinBranca/canapero-releases/releases).

## Vérifier l'APK

Chaque version officielle est signée avec ce certificat (`apksigner verify --print-certs canapero.apk`) :

```text
SHA-256: 8c6cfd0ac9940278d0658816184127c89656c0609fe99ea9eb059bb17eca46bf
```

Un APK signé autrement ne vient pas d'ici : ne l'installez pas.
