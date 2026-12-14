# ADR 0005 : cache et synchronisation hors ligne

- Statut : proposé
- Date : 2026-12-14

## Contexte

Sur téléphone, la consultation et les filtres doivent fonctionner sans réseau (cuisine, cave, supermarché).
L'écriture se fait en ligne seulement en V1. Les données sont lues sur `raw.githubusercontent.com` et
`api.github.com` (ADR 0002), l'appli est servie par GitHub Pages. Le volume est petit (quelques centaines de
recettes, ~3 000 aliments Ciqual réduits) : on peut tout garder sur l'appareil.

## Options

| | A. Cache du service worker pour les données (Workbox, stale-while-revalidate) | B. Synchronisation explicite vers IndexedDB |
|---|---|---|
| Principe | Le SW met en cache chaque réponse HTTP lue | L'appli compare la version distante à la sienne et télécharge ce qui a changé |
| Hors ligne complet | Seulement ce qui a déjà été ouvert (une recette jamais consultée manque) | **Tout** est téléchargé : toutes les recettes consultables hors ligne |
| Cohérence | Mélange possible de fichiers de versions différentes | Instantané cohérent : on bascule d'un SHA de commit au suivant d'un bloc |
| Visibilité | Opaque pour l'interface | L'interface sait de quand datent les données |
| Testabilité | Difficile (SW) | Code TypeScript testé avec `fake-indexeddb` et un faux GitHub |

## Décision (proposée)

Deux mécanismes séparés :

1. **Application** (HTML, JS, CSS, icônes) : précache du service worker généré par `vite-plugin-pwa`
   (ADR 0001). Une nouvelle version s'annonce par un bandeau « Nouvelle version disponible — Recharger » ;
   jamais de rechargement imposé pendant une saisie.
2. **Données** : option B, synchronisation vers IndexedDB par la couche de stockage :
   1. au démarrage, l'interface affiche immédiatement les données locales s'il y en a ;
   2. `GET /repos/{o}/{r}/commits/main` (SHA seul, `If-None-Match`) : si le SHA n'a pas changé, terminé ;
   3. sinon `GET /repos/{o}/{r}/git/trees/{sha}?recursive=1` donne chemins et SHA de blob de tous les
      fichiers ; l'appli télécharge seulement les fichiers dont le SHA de blob a changé, depuis
      `raw.githubusercontent.com/{o}/{r}/{sha}/{chemin}` (URL immuable), index et référentiel d'abord ;
   4. tout est écrit dans IndexedDB en **une transaction**, puis le SHA synchronisé est enregistré : en cas de
      coupure, l'ancien instantané reste intact et la prochaine synchronisation reprend.

   Déclencheurs : démarrage, retour au premier plan (au plus une fois toutes les 5 minutes), bouton
   « Actualiser ». L'interface affiche discrètement « Données à jour » ou « Hors ligne — données du 12/12 ».
   2 requêtes API non authentifiées au plus par synchronisation (limite vérifiée : 60/h par adresse IP).

Également sur l'appareil, jamais envoyés à GitHub :

- le **placard permanent** et les préférences (réglés par appareil, CADRAGE § 6) ;
- les **brouillons** de saisie en cours, enregistrés au fil de l'eau ;
- le jeton GitHub (ADR 0004).

L'appli demande le stockage persistant (`navigator.storage.persist()`).

**Écriture hors ligne** : pas de file d'attente de commits en V1. Hors ligne, le bouton « Enregistrer » est
désactivé avec le message « Hors ligne : enregistrement impossible, ton brouillon est conservé sur cet
appareil ». Le brouillon local donne l'essentiel du bénéfice (ne rien perdre) sans la complexité d'une file
rejouée plus tard sur une base qui a pu changer.

## Conséquences

- Hors ligne, toutes les recettes, le référentiel et Ciqual sont disponibles ; le calcul nutritionnel tourne
  localement.
- Supposé, à vérifier sur iPhone : Safari peut effacer les données d'un site **non installé** après quelques
  jours sans visite ; une PWA ajoutée à l'écran d'accueil n'est pas concernée. Le fichier d'essais
  recommandera l'installation sur iPhone.
- Le service worker et l'installation n'existent qu'en contexte sécurisé : ils s'essaient sur GitHub Pages
  (HTTPS), pas avec `pnpm dev --host` sur le réseau local.
- La synchronisation est une fonction de la couche de stockage ; l'interface ne connaît que « données locales »
  et « état de synchronisation ».
