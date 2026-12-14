# ADR 0006 : gestion des conflits d'écriture

- Statut : proposé
- Date : 2026-12-14

## Contexte

Deux personnes peuvent enregistrer en même temps (Tom sur PC, sa compagne sur téléphone), ou modifier une
version qui n'est plus la dernière. Le CADRAGE (§ 3) demande qu'un commit sur une base périmée soit refusé
proprement, puis qu'on recharge et propose de réappliquer. Un enregistrement touche plusieurs fichiers
(recette + index, ADR 0003 ; parfois le référentiel quand un ingrédient est créé à la volée).

## Options

| | A. API Contents (`PUT /contents/{chemin}` avec le SHA du fichier) | B. API Git Data (blobs → arbre → commit → référence) |
|---|---|---|
| Contrôle de concurrence | Par fichier : refus si le SHA du fichier a changé | Global : `PATCH /git/refs/heads/main` avec `force: false` refusé si `main` n'est plus le parent du nouveau commit |
| Plusieurs fichiers | Un commit par fichier : recette et index peuvent diverger si le 2ᵉ échoue | **Un seul commit atomique** |
| Requêtes | 1 par fichier | ~4 à 5 par enregistrement (jeton : 5 000/h, sans enjeu) |

## Décision (proposée)

**Option B**, avec un enregistrement exprimé comme une **opération rejouable** :

1. Une opération (« enregistrer la recette X », « créer l'ingrédient Y », « mapper Y sur le code Ciqual Z »)
   est une fonction **pure** : état de base (fichiers lus) → fichiers à écrire, ou conflit réel.
2. Écriture : lire le SHA de `main` et les fichiers concernés, appliquer l'opération, créer blobs, arbre
   (`base_tree` = arbre de la base) et commit (parent = base), puis mettre à jour `main` **sans forçage**.
3. Si `main` a bougé (mise à jour de la référence refusée : 422 « Update is not a fast forward » en
   pratique, 409 possible d'après la doc ; les deux sont traités comme un conflit de version) : relire la nouvelle base et
   **rejouer l'opération**, jusqu'à 3 fois, sans rien demander tant qu'il n'y a pas de conflit réel.
   Exemple : deux recettes différentes enregistrées en même temps ; seul l'index est commun, il est recalculé.
4. **Conflit réel** : l'objet que l'utilisateur modifiait a changé entre le moment où il l'a ouvert et
   l'enregistrement (SHA de blob de la recette différent de celui de départ ; même ingrédient modifié dans le
   référentiel). L'appli n'écrase rien et affiche :
   « Cette recette a été modifiée par <login> le <date> pendant que tu la modifiais. »
   - « Voir l'autre version » (ta version reste en brouillon sur l'appareil) ;
   - « Garder ma version » (remplace l'autre, après confirmation).
   Pas de fusion champ par champ en V1.
5. Le référentiel (`ingredients.json`, un seul fichier partagé) est modifié par opérations fines
   (ajouter, modifier une entrée) : deux ajouts simultanés d'ingrédients différents se rejouent sans conflit ;
   la création d'un ingrédient dont le nom (ou un synonyme) existe déjà depuis réutilise l'existant.

Erreurs, avec message en français et brouillon toujours conservé :

| Cas | Message |
|---|---|
| 401 | « Ton jeton GitHub est invalide ou expiré. Saisis-en un nouveau dans Réglages. » |
| 403 / 404 sur le dépôt de données | « Ce jeton n'a pas le droit d'écrire dans le dépôt des recettes. » |
| Réseau coupé | « Pas de réseau : enregistrement impossible, ton brouillon est conservé. » |
| 3 rejeux épuisés | « Le dépôt change trop vite, réessaie dans un instant. » |

## Conséquences

- Aucune écriture partielle : le dépôt est toujours dans un état cohérent.
- La logique de conflit (opérations, détection, rejeu) est testée sans réseau, avec un faux GitHub qui sait
  simuler un `main` qui avance entre deux appels, une 401, une 404, une 409/422 et une coupure.
- Le mécanisme sert tel quel à un import en masse futur (un lot = une opération).
