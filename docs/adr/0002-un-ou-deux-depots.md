# ADR 0002 : un dépôt ou deux dépôts

- Statut : proposé
- Date : 2026-12-14

## Contexte

Le code de la PWA est publié sur GitHub Pages. Les données (recettes, référentiel, Ciqual réduit, rôles) sont
des JSON dans un dépôt public, lus sans compte et écrits par l'API REST avec un jeton personnel. Il faut
décider si code et données partagent un dépôt.

Faits vérifiés le 2026-12-14 (requêtes `curl` depuis ce poste) :

- `raw.githubusercontent.com` renvoie `Access-Control-Allow-Origin: *` et `Cache-Control: max-age=300`
  (5 min de cache CDN pour une URL de branche comme `.../main/...`).
- `api.github.com` renvoie `Access-Control-Allow-Origin: *` ; `GET /repos/{o}/{r}/commits/main` avec
  `Accept: application/vnd.github.sha` renvoie le SHA seul (40 octets), avec `ETag` ;
  limite non authentifiée : 60 requêtes par heure (`X-RateLimit-Limit: 60`).

Également constaté (en-têtes réels) : GitHub Pages sert ses fichiers avec `Cache-Control: max-age=600`
(10 min, non réglable) et sans repli vers `index.html` pour une URL inconnue (404). Supposé : chaque
modification du dépôt publié relance un déploiement d'environ une minute.

Le propriétaire du dépôt de données (compte de Tom ou organisation gratuite) est traité dans l'ADR 0004.

## Options

| | A. Un dépôt (code + données, données servies par Pages) | B. Deux dépôts : `appli-cuisine` (code, Pages) et `appli-cuisine-donnees` (données) |
|---|---|---|
| Lecture des données | Même origine que l'appli, pas de CORS | `raw.githubusercontent.com` (CORS `*`, vérifié) |
| Fraîcheur | Chaque recette déclenche un redéploiement (~1 min) puis cache Pages (~10 min) | Lecture par **SHA de commit** : URL immuable, jamais périmée (voir ci-dessous) |
| Droits | Un contributeur a l'écriture sur **le code** aussi | Le contributeur n'est collaborateur **que** du dépôt de données ; le jeton est limité à ce dépôt |
| Historique | Commits de recettes mêlés aux commits de code | Historiques séparés, lisibles |
| CI | La CI de code tourne à chaque recette (ou filtres de chemins à maintenir) | CI de code et contrôles de données indépendants |
| Simplicité | Un seul dépôt à créer | Un dépôt de plus, une URL de plus en configuration |

Lecture sans cache périmé (option B) : l'appli demande d'abord le SHA du dernier commit de `main`
(1 requête API, 40 octets, réponse `304` si rien n'a changé), puis lit les fichiers à l'URL
`https://raw.githubusercontent.com/<owner>/appli-cuisine-donnees/<sha>/<chemin>`. Une URL par SHA ne change
jamais : le cache CDN de 5 min ne peut pas servir une ancienne version, et le navigateur peut la garder
indéfiniment.

## Décision (proposée)

**Option B, deux dépôts publics** :

- `appli-cuisine` : code, documentation, CI, déploiement GitHub Pages par GitHub Actions.
- `appli-cuisine-donnees` : uniquement les JSON (structure dans l'ADR 0003). Les contributeurs y sont
  collaborateurs ; personne d'autre que Tom n'écrit dans `appli-cuisine`.

Le dépôt de code reste **public** (décidé par Tom le 2026-12-14) : avec un compte gratuit, GitHub Pages ne
publie que depuis un dépôt public (vérifié dans la doc GitHub), et le code ne contient aucun secret.
L'alternative gratuite (code privé et fichiers compilés poussés dans un troisième dépôt public) a été écartée
pour sa complexité.

Le propriétaire et le nom du dépôt de données sont une **configuration** de l'appli (pas codés en dur dans la
couche métier), lue par l'implémentation GitHub du repository.

## Conséquences

- Une recette enregistrée est visible par les autres appareils à leur prochaine synchronisation, sans attendre
  de déploiement ni l'expiration d'un cache.
- 1 requête API non authentifiée par synchronisation sans changement (2 quand il y a du nouveau, ADR 0005) :
  très en dessous de 60/h, même pour plusieurs appareils derrière la même box.
- Un jeton volé ou mal utilisé ne peut pas modifier le code de l'appli.
- Deux dépôts à créer à l'étape 1 ; les tests utilisent un GitHub simulé, indépendant du nom réel.
