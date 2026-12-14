---
name: cuisine-verifier
description: Projet appli-cuisine (PWA de recettes « qu'est-ce que je cuisine avec ce que j'ai ? », données JSON sur GitHub, nutrition Ciqual) — vérifie le code sur le poste Windows de Tom : pnpm check (lint, format, types, Vitest, build, budget de taille, aucune simulation GitHub ni jeton en production), tests Playwright, tests Python du script Ciqual, essai dans le navigateur intégré en format téléphone et PC, puis liste de ce qui n'a pas pu être vérifié ici (vrai téléphone, iOS, GrapheneOS, installation de la PWA, vrai dépôt GitHub). À utiliser dès que Tom dit « vérifie », « lance les tests », « est-ce que ça passe », « pnpm check », colle des échecs de tests, et à la fin de chaque lot et de chaque livraison de cuisine-etape.
---

# Vérifier — appli-cuisine

Distinguer **vérifié** (une commande ou un essai l'a montré) et **supposé**. Ne jamais déclarer « ça passe »
sans la sortie qui le prouve.

## Le poste (constaté le 2026-12-14)

| Outil | État | Conséquence |
|---|---|---|
| Node 24, pnpm 12 | OK, registre npm accessible | `pnpm.cmd install`, `check`, `dev`, `build` tournent ici |
| Politique PowerShell | `RemoteSigned` (CurrentUser) | `pnpm` marche ; utiliser `pnpm.cmd` par sûreté (comme gestion-locative) |
| Python 3.13 (Microsoft Store) | OK, **sans pytest** | Tests du script Ciqual en `unittest` (bibliothèque standard), sauf décision contraire |
| Chromium de Playwright (`ms-playwright/chromium-1254`) | se lance en mode sans fenêtre | Tests e2e possibles ici ; WebKit installé, à confirmer au premier essai |
| `gh` | connecté (`repo`, `workflow`) | Suivi de la CI et de GitHub Pages |
| Vrai téléphone, iOS Safari, GrapheneOS | **non disponibles** | Essais par Tom, via `docs/essais/etape-NN.md`, sur son poste personnel avec `pnpm dev --host` (HTTP en réseau local : ni service worker ni installation, à essayer en HTTPS) |

Si un outil change (mise à jour, blocage Defender, proxy), mettre ce tableau à jour.

Règles d'exécution : PowerShell uniquement, **une commande par appel**, sans `|`, `;` ni redirection (sinon une
demande d'autorisation sans option « toujours »). Filtrer ensuite avec l'outil Grep. Commandes longues
(`test:e2e`, `build`) en arrière-plan si elles dépassent deux minutes.

## 1. Boucle rapide (après chaque lot)

1. `pnpm.cmd test -- <fichier ou motif>` sur les tests touchés.
2. `pnpm.cmd typecheck`.
3. `pnpm.cmd lint` ; `pnpm.cmd format` pour corriger le formatage.

## 2. Vérification complète (avant chaque livraison)

1. `pnpm.cmd check` : lint, format, types, Vitest, build, budget de taille, et absence en production de la
   simulation GitHub et de tout jeton. Noter le nombre de tests.
2. `pnpm.cmd test:e2e` : parcours Playwright en format téléphone et PC. En cas d'échec, lire
   `test-results/**/error-context.md` et la trace avant de corriger.
3. Si le script Ciqual a changé : `python -m unittest discover -s scripts` (chemin selon l'ARCHITECTURE),
   puis relancer le script sur le fichier d'exemple et comparer la sortie (nombre de lignes, colonnes).
4. Si l'étape a une interface : `pnpm.cmd dev` via le navigateur intégré (`.claude/launch.json`), parcours de
   l'étape en 375 × 812 puis en format PC, mode hors ligne simulé quand l'étape touche au cache. Vérifier
   l'objectif des 30 s sur le parcours de recherche.

Corriger jusqu'à ce que tout passe. Un contrôle en échec bloque la livraison ; un contrôle qu'on n'a pas pu
lancer se signale, il ne se tait pas.

## 3. Compte rendu

- **Vérifié** : chaque commande avec son résultat (nombre de tests, taille du build).
- **Non vérifiable ici** : ce qui part dans le fichier d'essais de Tom (vrai téléphone, iOS, GrapheneOS,
  installation de la PWA, service worker sur HTTPS réel, écriture dans le vrai dépôt GitHub avec un jeton).
- **Échecs** : cause, correction faite ou proposée.
