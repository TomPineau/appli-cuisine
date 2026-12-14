---
name: cuisine-etape
description: Projet appli-cuisine (PWA de recettes « qu'est-ce que je cuisine avec ce que j'ai ? », données JSON sur GitHub, nutrition Ciqual) — développe une étape du PLAN ou une correction selon la méthode de Tom : cadrer et faire valider (solution, fichiers, schéma de données, dépendances, ADR), coder sur une branche etape-NN dans le respect de l'architecture (repository, calcul pur), tester, vérifier (cuisine-verifier), documenter, commiter, pousser en annonçant le volume, livrer avec le fichier d'essais téléphone, traiter les retours, puis fusionner sur main une fois l'étape validée. À utiliser dès que Tom dit « attaque l'étape N », « étape suivante », « développe X », « corrige X », « fusionne », valide un cadrage ou une étape, ou colle un retour d'essai ou un échec de CI.
---

# Développer une étape

Une étape = une ligne de `docs/PLAN.md`, livrée testée et utilisable avant de passer à la suivante. Cinq phases,
**deux arrêts obligatoires** où Tom valide, puis la **fusion sur `main`** sur sa validation. Ne jamais sauter un
arrêt, même pour une étape qui paraît simple. Si l'état du projet n'est pas connu, commencer par
**cuisine-piloter**.

Outils : PowerShell et les outils intégrés uniquement, **une commande par appel** (`CLAUDE.md`, « Poste de
développement »).

## Branche de travail

- Chaque étape sur sa branche **`etape-NN`** (deux chiffres), créée depuis `main` à jour au début de la phase 2.
  Une correction hors étape : branche `correctif-<sujet>`.
- Tous les commits de l'étape (corrections et retours d'essai compris) vont sur la branche.
- `main` ne reçoit que des étapes validées par Tom, par une fusion. Jamais de commit direct sur `main`, hormis
  la fusion (exception : les documents de cadrage avant la première étape).

## Phase 1 — Cadrer ⏸ arrêt n° 1

Lire la ligne de l'étape dans `docs/PLAN.md`, `docs/ARCHITECTURE.md`, les ADR concernés, puis explorer le code
en jeu. Présenter :

- **Périmètre** : ce qui entre dans l'étape, ce qui n'y entre pas (et à quelle étape ça revient).
- **Solution** : quand il y a un vrai choix, les options, leurs inconvénients et une recommandation.
- **Lots** livrables (2 à 5), chacun testable seul.
- **Fichiers** créés ou modifiés, rangés par couche (domaine, stockage, interface, script Ciqual, docs).
- **Schéma de données** : l'étape change-t-elle un JSON (recette, ingrédient, index, `roles.json`, Ciqual
  réduit) ? Si oui : version de schéma incrémentée, migration ou compatibilité des fichiers existants, tests.
- **Dépendances** ajoutées : version exacte, rôle, poids gzip estimé, alternative sans dépendance.
- **Écrans** : rendu attendu sur téléphone (recherche, consultation) ou sur PC (saisie, mapping), textes
  définitifs en français.
- **ADR** : brouillon au format des ADR existants (Statut « proposé », Date, Contexte, Options, Décision,
  Conséquences) pour toute décision structurante.
- **Questions** pour Tom, numérotées, avec une réponse proposée par défaut.

**S'arrêter. Aucun code avant l'accord de Tom.** S'il modifie le cadrage, ne représenter que les points changés.

## Phase 2 — Coder

Avant la première modification (une commande par appel) : `git status` propre (sinon le signaler),
`git switch main`, `git pull --ff-only`, `git switch -c etape-NN`.

Règles, sans exception (détail dans `CLAUDE.md` et les ADR) :

- **Calcul nutritionnel, conversions d'unités, mise à l'échelle des parts et des sous-recettes, classement des
  résultats** : fonctions pures, sans accès au réseau, au stockage ni au DOM.
- **Repository** : l'interface ne sait pas que le stockage est GitHub. Un composant ne fait jamais d'appel
  réseau ; il passe par la couche d'accès aux données.
- **Jamais un chiffre faux affiché comme juste** : conversion impossible → calcul marqué incomplet avec la
  liste des ingrédients en cause.
- Recettes composées : détection de cycle à l'enregistrement et au calcul.
- Noms métier en français, TypeScript strict, aucun `any`, pas d'assertion non nulle (`!`).
- Aucun appel à un service tiers pour le contenu ; aucun jeton dans le code ni dans le dépôt.
- Mobile d'abord pour la recherche et la consultation (cibles de 44 px, une main), PC d'abord pour la saisie
  et le mapping. Fonctionne sans services Google (GrapheneOS).
- ADR validé : statut « accepté (validé par Tom le AAAA-MM-JJ) ». Un ADR accepté ne se modifie plus : un
  nouvel ADR le remplace ou le précise.

Après chaque lot : boucle rapide de **cuisine-verifier** (tests ciblés, types, lint).

## Phase 3 — Tester et vérifier

| Type | Pour quoi |
|---|---|
| Vitest | Chaque règle de calcul avec des valeurs vérifiables à la main (pour 100 g → quantité → par part) ; repositories avec GitHub simulé (conflit de commit, 401, 404, 409/422, réseau coupé) |
| Playwright | Le critère « Terminée quand… » de l'étape, en format téléphone et PC ; parcours clés : filtrer → ouvrir une recette, saisir une recette, mapper un ingrédient |
| `unittest` Python | Script Ciqual : colonnes gardées, valeurs « traces », « < x », « - », virgule décimale |

Puis appliquer **cuisine-verifier** en entier. Ne rien livrer avec un contrôle en échec.

## Phase 4 — Livrer ⏸ arrêt n° 2

1. Parcourir [checklist-livraison.md](checklist-livraison.md) ; tout coché ou signalé.
2. Écrire `docs/essais/etape-NN.md` si l'étape a quelque chose à essayer sur téléphone ou dans un vrai
   navigateur (modèle ci-dessous).
3. Commiter sur la branche (message « Étape N : … » avec une liste à puces, **sans** ligne `Co-Authored-By`).
4. Calculer le **volume du push** (`git diff --stat origin/etape-NN` ou, au premier push,
   `git diff --stat main`, plus la taille des fichiers binaires ajoutés) ; prévenir avant de pousser au-delà
   de 1 Mo.
5. Pousser : `git push -u origin etape-NN` au premier push, `git push` ensuite.
6. Répondre à Tom : ce qui est livré et ce qui ne l'est pas, résultat de cuisine-verifier, ce qui n'a pas pu
   être vérifié sur ce poste, essais à faire (renvoi vers le fichier d'essais), commit et volume poussé.

Puis **s'arrêter** : pas de fusion sur `main` avant la validation de Tom.

### Fichier d'essais

Il doit se suffire à lui-même : Tom le suit sur son poste personnel, qui sert l'appli à son téléphone avec
`pnpm dev --host` sur le réseau local.

Limite à garder en tête : en HTTP sur une adresse du réseau local (pas `localhost`), le navigateur du
téléphone ne donne pas de « contexte sécurisé ». Le **service worker**, l'installation de la PWA et
`crypto.subtle` n'y fonctionnent donc pas. Les essais hors ligne et d'installation se font sur GitHub Pages
(HTTPS) après la fusion, ou par une autre solution décidée dans l'ADR de déploiement. Le dire dans le fichier
d'essais quand l'étape touche à ces points.

````markdown
# Essais de l'étape N : <titre>

Livrée le AAAA-MM-JJ sur la branche `etape-NN` (commit « Étape N : … »).

## Commandes

Depuis le dossier `appli-cuisine` :

```powershell
git fetch
```
```powershell
git switch etape-NN
```
```powershell
git pull
```
```powershell
pnpm install
```
```powershell
pnpm dev --host
```

Sur le PC : ouvrir l'adresse `Local` affichée. Sur le téléphone, connecté au même Wi-Fi : ouvrir l'adresse
`Network` affichée (`http://192.168.x.x:<port>`).

## Essais

| #   | Appareil | Essai | Résultat attendu |
| --- | -------- | ----- | ---------------- |
| 1   | Téléphone / PC | … | … |

## Retour

Au choix : remplir le tableau ci-dessous puis committer et pousser ce fichier sur `etape-NN`
(« Retour de tests : étape N ») ; ou coller le retour dans la session Claude.

### Retour du AAAA-MM-JJ

| #       | Remarques |
| ------- | --------- |
| 1       |           |
| Général |           |
````

Règles : une commande par bloc `powershell`, sans `$` d'invite ; une ligne vide par essai plus une ligne
« Général » ; préciser l'appareil (iPhone, Android, GrapheneOS, PC) ; essais hors ligne en mode avion quand
l'étape touche au cache. Une étape reprise reçoit un nouveau tableau de retour au-dessus des précédents,
conservés et datés.

## Phase 5 — Retour d'essai ou de CI

Tom répond **dans le fichier d'essais** (`git pull` sur la branche, puis `git show --stat HEAD` et le diff de la
section « Retour ») ou **dans la session** (texte, erreurs, captures : les lire tels quels).

1. Lire essai par essai. Distinguer un vrai défaut d'un résultat attendu mal écrit (corriger alors le fichier
   d'essais, pas le code).
2. Diagnostiquer à partir du code ; reproduire en test quand c'est possible.
3. Si la correction change le cadrage, repasser par l'arrêt n° 1. Sinon corriger, revérifier (phase 3), marquer
   les essais à refaire, livrer (phase 4) avec un commit « Étape N : correction de … ».
4. Répondre essai par essai : corrigé, attendu mal écrit, ou proposition à discuter (une idée hors étape va
   dans le PLAN, pas dans le code sans accord).
5. Tous les essais réussis : demander à Tom s'il valide l'étape.

### Fusionner ⏸ sur validation de Tom

Seulement sur validation explicite. Une commande par appel :

1. `git status` propre et branche poussée ; CI verte sur le dernier commit s'il y en a une
   (`gh run list --branch etape-NN`).
2. `git switch main`, puis `git pull --ff-only`.
3. `git merge --no-ff etape-NN -m "Étape N : fusion sur main"`. En cas de conflit, s'arrêter et le présenter.
4. `pnpm.cmd check` sur `main` fusionné.
5. Volume annoncé, puis `git push` ; vérifier la CI et le déploiement GitHub Pages s'ils existent.
6. `git branch -d etape-NN`, puis `git push origin --delete etape-NN`.
7. README (section État) et PLAN à jour : étape terminée, date, prochaine étape.
