---
name: cuisine-piloter
description: Projet appli-cuisine (PWA de recettes « qu'est-ce que je cuisine avec ce que j'ai ? », données JSON sur GitHub, nutrition Ciqual) — chef d'orchestre : lit l'état réel du projet (README, PLAN, ADR, branches, historique et modifications Git), dit où en est le développement et qui a la main, puis enchaîne sur le bon skill (cuisine-etape, cuisine-verifier) jusqu'au prochain point où Tom doit agir. À utiliser au début de chaque session et dès que Tom dit « suite », « on continue », « où en est-on », « prochaine étape », « on reprend l'appli cuisine », ou ne précise pas quel skill appliquer.
---

# Piloter le projet appli-cuisine

Ce skill ne développe rien lui-même : il fait le point, puis passe la main au bon skill. Les documents du
projet font foi (tableau de `CLAUDE.md`) ; ce skill dit quand les lire, il ne les recopie pas.

Outils : PowerShell et les outils intégrés uniquement, **une commande par appel**, sans enchaînement
(`|`, `;`, redirection) : voir « Poste de développement » dans `CLAUDE.md`.

## 1. Lire l'état

Une commande par appel :

1. `git status` : des modifications non commitées ? Les signaler **avant tout** et demander quoi en faire.
2. `git fetch`, puis `git branch -a` : une branche `etape-NN` ou `correctif-<sujet>` non fusionnée sur `main`
   est le travail en cours ; s'y placer (`git switch etape-NN`).
3. `git pull --ff-only` s'il n'y a aucune modification locale (Tom peut pousser ses retours d'essai depuis un
   autre appareil).
4. `git log --oneline -15`.
5. Lire `README.md` (section État), `docs/PLAN.md`, l'index `docs/adr/README.md`, et le fichier d'essais
   `docs/essais/etape-NN.md` de l'étape en cours s'il existe (section « Retour » remplie ?).

Si ces documents n'existent pas encore, le projet est en **phase de cadrage** : la référence est
`docs/CADRAGE.md` (§ 8, « Première mission »).

## 2. Annoncer en quelques lignes

- l'étape en cours (celle de la branche, sinon la première non terminée du PLAN, ou celle que Tom nomme) ;
- ce qui est livré, et ce qui reste (reliquats « Reste pour l'étape N » du PLAN) ;
- les ADR au statut « proposé » non encore validés ;
- la branche courante et les branches non fusionnées ;
- **qui a la main** : Claude (à développer, corriger, vérifier) ou Tom (valider un cadrage, un ADR, faire les
  essais, valider l'étape pour la fusion).

## 3. Enchaîner

| Situation | Suite |
|---|---|
| Cadrage non fait ou ADR à rédiger | `docs/CADRAGE.md` § 8, puis arrêt pour validation |
| Étape à démarrer, ou cadrage validé | **cuisine-etape**, phase 1 ou 2 |
| Code livré, contrôles pas encore passés | **cuisine-verifier** |
| Retour d'essai dans `docs/essais/` ou collé, échec de CI | **cuisine-etape**, phase 5 |
| Tom a validé l'étape | **cuisine-etape**, « Fusionner » |
| Attente de Tom (validation, essais) | Le dire en une phrase avec ce qu'il doit faire, puis s'arrêter |

Continuer jusqu'au prochain arrêt où Tom doit agir. Ne jamais sauter un arrêt de validation.
