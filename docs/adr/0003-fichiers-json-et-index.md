# ADR 0003 : organisation des fichiers JSON et de l'index

- Statut : proposé
- Date : 2026-12-14

## Contexte

Les données vivent dans le dépôt `appli-cuisine-donnees` (ADR 0002). Plusieurs personnes peuvent écrire
(Tom, sa compagne), parfois en même temps. La recherche par filtres doit fonctionner dès le premier
chargement sur téléphone, puis hors ligne. Un index résumant les recettes évite de télécharger toutes les
recettes avant de pouvoir chercher ; il faut décider qui le tient à jour.

## Organisation des fichiers (proposée)

```
appli-cuisine-donnees/
├── recettes/
│   └── <id>.json                 un fichier par recette (id = slug stable, ex. pizza-regina)
├── index/
│   └── recettes.json             résumé de toutes les recettes, pour la recherche
├── referentiel/
│   ├── ingredients.json          ingrédients canoniques (statut a_mapper / mappe)
│   ├── categories.json           catégories et ordre des étapes de filtre
│   └── unites.json               unités et règles de conversion
├── ciqual/
│   └── aliments.json             extrait réduit produit par le script Python (pour 100 g)
└── roles.json                    login GitHub → rôle
```

- Chaque fichier porte un champ `version_schema` (entier). Un changement de schéma incrémente ce numéro et
  s'accompagne d'une migration (décision au cas par cas, avec l'accord de Tom).
- L'**id** d'une recette est un slug calculé à la création (`pizza-regina`, suffixe `-2` en cas de doublon) ;
  il ne change pas si le titre change. Une sous-recette est référencée par cet id.
- Le JSON est écrit trié et indenté (2 espaces, clés dans un ordre fixe) pour des diffs Git lisibles.
- L'index contient, par recette : id, titre, nombre de parts, temps total, difficulté, matériel, ingrédients
  directs (id + facultatif), sous-recettes (id), date de modification. Il est **dérivable** des recettes :
  on peut toujours le reconstruire.

## Options pour l'index

| | A. Mis à jour par l'appli dans le même commit | B. Généré par une GitHub Action après chaque push |
|---|---|---|
| Cohérence | **Atomique** : recette et index changent dans un seul commit (API Git Data : blobs → arbre → commit → mise à jour de la référence) | Fenêtre d'incohérence (~30 s à 1 min) où l'index ne reflète pas la recette |
| Conflits | La mise à jour de la référence `main` sans forçage échoue si `main` a bougé : c'est **le** mécanisme de détection (ADR 0006) | Le commit de l'Action fait avancer `main` derrière le dos de l'appli : le prochain enregistrement d'un contributeur part d'une base périmée et doit être rejoué plus souvent |
| Complexité | Recalcul de l'index en TypeScript pur (testé), rejeu automatique en cas de conflit | Une Action et un script de génération à maintenir, un jeton d'Action avec écriture |
| Hors ligne / lecture | Identique | Identique |
| Coût | Gratuit | Gratuit (dépôt public) |

## Décision (proposée)

**Option A** : l'appli écrit la recette et l'index dans **un seul commit** via l'API Git Data. La fonction qui
calcule le nouvel index à partir de l'ancien et de la recette modifiée est **pure** et testée.

Filets de sécurité :

- une fonction « reconstruire l'index » (admin) qui le recalcule depuis toutes les recettes ;
- une GitHub Action de **contrôle** (lecture seule, pas d'écriture) sur le dépôt de données : JSON valides,
  schémas respectés, index cohérent avec les recettes, aucune sous-recette en cycle, références existantes.
  Elle échoue en rouge et notifie Tom par courriel en cas d'incohérence (par exemple après une modification à la
  main dans l'interface web de GitHub). Sa mise en place est prévue à l'étape des rôles (voir PLAN).

## Conséquences

- Un enregistrement = un commit lisible (« Recette : pizza regina (modifiée) »), auteur = le porteur du jeton.
- Deux contributeurs qui modifient deux recettes différentes en même temps se retrouvent en conflit sur
  l'index : l'appli rejoue automatiquement l'enregistrement sur la nouvelle base, sans rien demander (ADR 0006).
- Le premier chargement télécharge l'index (quelques dizaines de Ko pour quelques centaines de recettes) et
  le référentiel ; la recherche est utilisable tout de suite, les recettes complètes arrivent ensuite.
- Un import en masse futur (LLM local, hors V1) passera par la même fonction d'écriture multi-fichiers : un
  commit pour un lot de recettes.
