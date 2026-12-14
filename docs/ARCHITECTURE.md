# Architecture

Statut : **proposée** (cadrage du 2026-12-14), en attente de validation par Tom avec les ADR 0001 à 0006.
Ce document décrit comment l'appli est construite ; les décisions et leurs alternatives sont dans `docs/adr/`.

## 1. Vue d'ensemble

```
┌───────────────────────── Téléphone / PC (navigateur) ─────────────────────────┐
│  PWA Svelte (ADR 0001), servie par GitHub Pages, précachée par le SW          │
│                                                                               │
│  interface/      écrans Svelte, routeur par hash                              │
│       │                                                                       │
│  application/    état réactif, cas d'usage (chercher, ouvrir, enregistrer)    │
│       │                       │                                               │
│  domaine/  (pur)              stockage/  (ports + implémentations)            │
│  unités, nutrition,           ├── local/    IndexedDB : instantané, placard,  │
│  sous-recettes, recherche,    │             brouillons, jeton                 │
│  index, opérations            ├── github/   lecture, synchro, écriture        │
│                               └── simule/   faux GitHub (tests, dev)          │
└───────────────────────────────────────┬───────────────────────────────────────┘
                                        │ HTTPS (CORS *)
             ┌──────────────────────────┴──────────────────────────┐
     api.github.com                                  raw.githubusercontent.com
     SHA de main, arbre, écriture Git Data           fichiers lus par SHA de commit
             └──────────── dépôt public appli-cuisine-donnees ─────┘
                                        ▲
                         script Python Ciqual (PC de Tom), commit manuel
```

Deux dépôts publics (ADR 0002) : `appli-cuisine` (code, docs, Pages) et `appli-cuisine-donnees` (JSON).

## 2. Couches et règles de dépendance

| Couche | Contenu | Peut dépendre de |
|---|---|---|
| `domaine/` | Types métier, conversions d'unités, calcul nutritionnel, aplatissement et cycles des sous-recettes, filtres et classement, calcul de l'index, opérations d'écriture, normalisation de texte et trigrammes | Rien (fonctions pures, pas de réseau, de stockage ni de DOM) |
| `stockage/` | **Ports** (interfaces `DepotRecettes`, `DepotReferentiel`, `Synchronisation`, `Session`…) et leurs implémentations | `domaine/` |
| `application/` | État réactif (`.svelte.ts`), cas d'usage, droits selon le rôle | `domaine/`, ports de `stockage/` |
| `interface/` | Composants et écrans | `application/` |

- Seul `stockage/github/` sait que c'est GitHub ; l'implémentation est choisie à un seul endroit (démarrage).
- `stockage/simule/` n'est jamais inclus dans le build de production (contrôlé par `pnpm check`).
- Un composant ne fait jamais d'appel réseau.
- Un import en masse futur (LLM local, hors V1) sera un nouveau cas d'usage qui produit des recettes au format
  du domaine et passe par la même opération d'écriture : rien à changer dans les couches existantes.

## 3. Arborescence prévue (dépôt `appli-cuisine`)

```
src/
  domaine/          types.ts, unites.ts, nutrition.ts, sous-recettes.ts, recherche.ts,
                    index-recettes.ts, operations/, texte.ts
  stockage/         ports.ts, local/, github/, simule/
  application/      *.svelte.ts
  interface/        ecrans/, composants/, routeur.ts
  main.ts
tests/e2e/          Playwright (téléphone 375 × 812 et PC)
scripts/ciqual/     ciqual_reduire.py, test_ciqual_reduire.py, exemple/
docs/               CADRAGE, ARCHITECTURE, PLAN, adr/, essais/
.github/workflows/  ci.yml (pnpm check + e2e), pages.yml (déploiement)
```

Tests unitaires à côté du code (`nutrition.test.ts`).

## 4. Données (dépôt `appli-cuisine-donnees`)

Organisation des fichiers : ADR 0003. Chaque fichier porte `version_schema`. Exemples (V1, à valider) :

### `recettes/pizza-regina.json`

```json
{
  "version_schema": 1,
  "id": "pizza-regina",
  "titre": "Pizza regina",
  "parts": 4,
  "temps": { "preparation_min": 20, "cuisson_min": 15, "repos_min": 0 },
  "difficulte": "facile",
  "materiel": ["four"],
  "ingredients": [
    { "recette": "pate-a-pizza", "parts": 4 },
    { "recette": "sauce-tomate", "parts": 2 },
    { "ingredient": "jambon-blanc", "quantite": 150, "unite": "g" },
    { "ingredient": "champignon-de-paris", "quantite": 200, "unite": "g", "remarque": "émincés" },
    { "ingredient": "olive-noire", "quantite": 10, "unite": "piece", "facultatif": true }
  ],
  "etapes": ["Étaler la pâte.", "Napper de sauce.", "Garnir et cuire 15 min à 250 °C."],
  "auteur": "TomPineau",
  "cree_le": "2026-12-14T18:00:00Z",
  "modifie_le": "2026-12-14T18:00:00Z"
}
```

- Une ligne est **soit** un ingrédient (`ingredient`, `quantite`, `unite`), **soit** une sous-recette
  (`recette`, `parts` = nombre de parts de la sous-recette utilisées). Champs communs : `facultatif`
  (défaut `false`), `remarque`.
- `difficulte` : `facile` | `moyen` | `difficile`. `materiel` : liste libre normalisée (four, robot…).

### `referentiel/ingredients.json`

```json
{
  "version_schema": 1,
  "ingredients": [
    {
      "id": "oignon",
      "nom": "Oignon",
      "synonymes": ["oignon jaune"],
      "categorie": "legume",
      "code_ciqual": "<code Ciqual de l'oignon cru>",
      "poids_unite_g": 100,
      "densite_g_ml": null,
      "statut": "mappe"
    }
  ]
}
```

`statut` : `a_mapper` (créé à la volée, `code_ciqual` nul) ou `mappe`.

### `referentiel/categories.json`

Catégories (`viande`, `poisson`, `feculent`, `legume`, `fruit`, `produit_laitier`, `epicerie`, `condiment`…)
avec leur libellé et l'ordre des **étapes de filtre** (viandes → poissons → accompagnements → légumes →
fruits).

### `referentiel/unites.json`

| Unité | Type | Vers grammes |
|---|---|---|
| `g`, `kg` | masse | × 1, × 1 000 |
| `ml`, `cl`, `l` | volume | × 1, × 10, × 1 000 ml, puis × `densite_g_ml` de l'ingrédient |
| `c_soupe`, `c_cafe` | volume | 15 ml, 5 ml, puis × `densite_g_ml` |
| `pincee` | masse forfaitaire | 0,5 g (décidé le 2026-12-14) |
| `piece` | pièce | × `poids_unite_g` de l'ingrédient |

### `ciqual/aliments.json`

Produit par le script Python. Par aliment, **pour 100 g** : `code`, `nom`, `groupe`, `energie_kcal`,
`proteines_g`, `glucides_g`, `sucres_g`, `lipides_g`, `ag_satures_g`, `fibres_g`, `sel_g`. Le fichier porte
aussi la version de la table Ciqual source.

Valeurs particulières de Ciqual (décidé le 2026-12-14) :

| Notation Ciqual | Sens | Valeur stockée | Effet sur le calcul |
|---|---|---|---|
| `-` | Non mesuré | `null` | Le nutriment concerné est **incomplet** pour toute recette qui utilise cet aliment ; les autres nutriments ne sont pas touchés (affichage : § 5) |
| `traces` | Présent en quantité infime, non chiffrée | `0` | Aucun |
| `< x` | Mesuré sous la limite de détection : vraie valeur entre 0 et x | `0` | Sous-estimation d'au plus x pour 100 g, convention documentée dans l'appli |

### `roles.json`

```json
{ "version_schema": 1, "roles": { "TomPineau": "administrateur", "<login>": "contributeur" } }
```

Un login absent est **lecteur**. Renforcement côté GitHub : ADR 0004.

## 5. Règles de calcul (domaine pur)

**Conversion** `versGrammes(quantite, unite, ingredient)` → grammes, ou **impossible** avec une raison
(« ingrédient non mappé », « poids d'une pièce inconnu », « densité inconnue »).

**Nutrition** d'une recette pour `n` personnes :

1. Facteur d'échelle `n / parts`.
2. Chaque ligne d'ingrédient : grammes × facteur, puis `grammes / 100 × valeur Ciqual crue` par nutriment.
3. Chaque sous-recette : calcul récursif avec le facteur `facteur × parts_utilisees / parts_sous_recette`.
   Détection de cycle (A contient B qui contient A) : à l'enregistrement (refusé) et au calcul (erreur
   explicite, jamais de boucle infinie).
4. Totaux, puis **par part** = total / `n`. Arrondi seulement à l'affichage.
5. Le résultat porte, par nutriment, sa complétude, et la liste des ingrédients en cause
   (`{ ingredient, raison }`). L'interface n'affiche **jamais** un total incomplet comme un total juste :
   (décidé le 2026-12-14) :
   - énergie, protéines, glucides, lipides : « au moins 650 kcal », suivi d'une ligne visible « Calcul
     incomplet : <ingrédient> (<raison>) » ;
   - sucres, AG saturés, fibres, sel : un « ≥ » discret devant la valeur ; le détail s'affiche quand on
     touche la ligne.

Prévention à la source (décidé le 2026-12-14) : l'écran de mapping classe d'abord les aliments Ciqual
complets sur nos colonnes et signale ceux qui ont des valeurs inconnues (`-`). Constat sur Ciqual 2025 :
de 1 à 7 % d'aliments avec `-` selon la colonne, surtout des variétés précises, des produits régionaux et
des plats préemballés.

Ingrédients **facultatifs** : jamais comptés comme manquants, ni dans la nutrition (mention « hors
ingrédients facultatifs », décidé le 2026-12-14).

Sous-recettes : la quantité utilisée s'exprime en **nombre de parts** de la sous-recette (décidé le
2026-12-14).

**Quantités affichées** : recalculées pour `n` personnes, arrondies de façon lisible (5 g près au-dessus de
50 g, 1 g en dessous, fractions ½ ¼ pour les pièces et cuillères).

## 6. Recherche

- **Disponible** = ingrédients choisis aux étapes de filtre ∪ placard permanent de l'appareil.
- **Requis** d'une recette = ses ingrédients non facultatifs, sous-recettes **aplaties** : la pizza regina
  demande aussi la farine et la levure de sa pâte (décidé le 2026-12-14).
- **Manquants** = requis \ disponible. Classement en groupes : 0 manquant (« Réalisable avec ce que tu
  as »), 1, 2 ; au-delà, non affiché. Dès qu'au moins un ingrédient est choisi, une recette doit en utiliser
  au moins un pour apparaître (décidé le 2026-12-14). Dans un groupe : d'abord les recettes qui utilisent le plus
  d'ingrédients choisis, puis le temps total.
- Filtres de contexte (temps total maximum, difficulté, matériel) : éliminatoires.
- Ordre des ingrédients dans une étape : les plus utilisés dans l'index en tête.
- Tout se calcule en mémoire sur l'index (quelques centaines d'entrées) : instantané, hors ligne.

## 7. Lecture, synchronisation, écriture

- **Lecture et hors ligne** : ADR 0005 (SHA de `main`, arbre Git, fichiers par SHA de commit, IndexedDB en
  une transaction).
- **Écriture** : ADR 0006 (opérations pures rejouables, commit multi-fichiers via l'API Git Data,
  mise à jour de `main` sans forçage). Toutes les requêtes API envoient
  `X-GitHub-Api-Version: 2022-11-28` et `Accept: application/vnd.github+json`.
- **Session** : le jeton est saisi une fois dans Réglages, stocké dans IndexedDB de l'appareil ; l'appli
  appelle `GET /user` pour connaître le login, puis lit le rôle dans `roles.json`. « Oublier le jeton » le
  supprime. Le jeton n'apparaît jamais dans le code, les journaux ni le dépôt.

## 8. Rôles dans l'interface

| Écran | Lecteur | Contributeur | Administrateur |
|---|---|---|---|
| Recherche, fiche recette, placard | ✔ | ✔ | ✔ |
| Saisie et modification de recette, création d'ingrédient `a_mapper` | | ✔ | ✔ |
| Mapping Ciqual, référentiel, catégories, unités, rôles | | | ✔ |

L'appli masque ce qui n'est pas permis ; le renforcement côté GitHub est décrit dans l'ADR 0004.

## 9. Script Ciqual

Python 3 local, **bibliothèque standard seulement**, dans `scripts/ciqual/`. Source : table **Ciqual 2025**
(publiée le 2025-11-19, 3 484 aliments, licence Etalab 2.0 : l'appli affiche « Source : Anses, table Ciqual
2025 »). Formats fournis : XLSX, XLS, XML (pas de CSV) ; valeurs en texte avec virgule décimale, notations
`-`, `traces`, `< x` (parfois avec un saut de ligne après `<`). Il lit le fichier téléchargé, garde les colonnes utiles, normalise les valeurs (virgule décimale, « traces »,
« < x », « - ») et écrit `ciqual/aliments.json` trié par code. Il affiche dans la console un rapport (décidé le 2026-12-14) : nombre d'aliments,
nombre de valeurs `-`, `traces`, `< x` par colonne, et la liste des `< x` avec x ≥ 1 g (là où la convention
« 0 » pèse le plus), pour que Tom les contrôle. Tests `unittest` sur un petit extrait
d'exemple. Tom copie le fichier produit dans le dépôt de données et le commite.
