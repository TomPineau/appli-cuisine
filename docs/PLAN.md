# Plan de développement

Statut : **proposé** (cadrage du 2026-12-14), en attente de validation par Tom.

Chaque étape est livrée testée et utilisable, sur sa branche `etape-NN`, avec un fichier d'essais
`docs/essais/etape-NN.md`, puis fusionnée sur `main` après validation (méthode : `CLAUDE.md`).

Ordre proposé : celui suggéré par le CADRAGE (référentiel d'abord), avec deux écarts :

- une **étape 1 de socle** (dépôts, squelette, CI, déploiement, lecture des données) pour lever tôt les
  risques techniques ;
- l'**écriture GitHub** avant le mapping : le mapping et la gestion du référentiel enregistrent dans le
  dépôt de données, ils en ont besoin.

| # | Étape | Contenu | Terminée quand… |
|---|---|---|---|
| 1 | Socle | Organisation gratuite et dépôt `appli-cuisine-donnees` créés (ADR 0004), avec des fichiers d'exemple et le ruleset de `main` ; squelette Svelte + Vite + TS strict ; lint, format, Vitest, Playwright, `pnpm check` (budget de taille, pas de simulation en production) ; CI et déploiement GitHub Pages ; ports du stockage et lecture GitHub (SHA de `main`, fichier par SHA) avec faux GitHub ; essai réel d'un jeton fine-grained de **collaborateur** (ADR 0004) | L'appli publiée sur Pages s'ouvre sur un téléphone et affiche « Données du commit <sha court> » lues dans le dépôt de données ; CI verte |
| 2 | Script Ciqual | `scripts/ciqual/` en Python bibliothèque standard ; normalisation des valeurs ; tests `unittest` ; `ciqual/aliments.json` versionné dans le dépôt de données | Le script produit le JSON réduit depuis le fichier ANSES téléchargé, les tests passent, le fichier est commité dans le dépôt de données |
| 3 | Unités et calcul nutritionnel | Types du domaine (recette, ingrédient, sous-recette), schémas JSON v1, conversions, nutrition récursive avec cycles et complétude, mise à l'échelle des quantités ; **domaine pur, sans écran** | Tests Vitest sur des cas vérifiables à la main (pour 100 g → quantité → par part), dont sous-recettes, cycle, conversions impossibles, facultatifs |
| 4 | Connexion et écriture GitHub | Réglages : saisie du jeton, `GET /user`, rôle lu dans `roles.json` ; opérations rejouables, commit multi-fichiers Git Data, rejeu, conflits réels, messages d'erreur ; brouillons locaux | Depuis le PC, Tom enregistre une modification de test dans le dépôt de données ; les cas 401, 404, conflit, rejeu et réseau coupé sont couverts par des tests avec GitHub simulé |
| 5 | Référentiel et mapping Ciqual (PC) | Écran de mapping : file `a_mapper`, correspondances par recherche approximative (sans accents, trigrammes), aliments complets en tête et valeurs inconnues signalées, validation en un clic, poids d'une unité, densité ; gestion des ingrédients, synonymes, catégories | Tom crée et mappe des ingrédients sur PC ; test e2e « mapper un ingrédient » |
| 6 | Recettes : saisie et fiche | Saisie et modification (PC d'abord) avec auto-complétion, unité proposée, ingrédient créé à la volée, sous-recettes, refus des cycles ; fiche recette (téléphone d'abord) : nombre de personnes, quantités recalculées, étapes, temps, nutrition par part avec mention d'incomplétude | Tom saisit la pizza regina (pâte + sauce) sur PC et la consulte sur téléphone avec la nutrition par part ; tests e2e « saisir une recette » |
| 7 | Recherche par filtres | Étapes de filtre facultatives, ingrédients les plus utilisés en tête, placard permanent par appareil, tolérance 0 / 1 / 2 manquants, filtres de contexte, classement | Sur téléphone, choisir une recette prend **moins de 30 s** ; test e2e « filtrer → ouvrir une recette » |
| 8 | Hors ligne et installation | Service worker (précache, invite de mise à jour), synchronisation complète vers IndexedDB (arbre Git, transaction unique), état de synchronisation, stockage persistant ; écriture désactivée hors ligne | Sur Pages (HTTPS), l'appli s'installe sur Android, iPhone et GrapheneOS, et en mode avion la recherche et toutes les fiches fonctionnent |
| 9 | Rôles et contrôles du dépôt de données | Écran de gestion des rôles ; Action de contrôle sur le dépôt de données (schémas, index cohérent, cycles, droits par chemin selon `roles.json`) ; règles GitHub retenues dans l'ADR 0004 ; reconstruction de l'index | Une modification interdite faite à la main (fichier admin par un contributeur) fait échouer l'Action et prévient Tom ; une recette valide passe |

Les étapes 2 et 3 sont indépendantes l'une de l'autre et peuvent s'inverser.

## Hors V1 (l'architecture ne doit pas les bloquer)

Import en masse de recettes par un LLM local avec écran de validation, planning de la semaine, liste de
courses, dates de péremption et anti-gaspillage, historique et notes des plats, file d'attente des
écritures hors ligne.
