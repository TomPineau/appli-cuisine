# ADR 0004 : rôles et renforcement par GitHub

- Statut : proposé
- Date : 2026-12-14

## Contexte

Trois rôles (CADRAGE § 4) : lecteur (sans compte), contributeur (recettes, ingrédients `a_mapper`),
administrateur (référentiel, mapping, unités, rôles). GitHub ne distingue que lecture et écriture pour un
dépôt ; la distinction contributeur / administrateur se fait dans l'appli avec `roles.json`. Le CADRAGE
demande d'étudier ce que GitHub peut renforcer gratuitement.

Faits recherchés le 2026-12-14 dans la documentation GitHub :

| Fait | Certitude |
|---|---|
| Un jeton **fine-grained** ne peut **pas** écrire dans le dépôt du compte **personnel** d'un autre utilisateur dont on est seulement collaborateur (limite toujours listée par la doc, changelog GA du 2025-03-18) | Confirmé par la doc |
| Un jeton **classique** `public_repo` le peut, mais donne l'écriture sur **tous** les dépôts publics accessibles à son porteur | Confirmé par la doc |
| Dans une **organisation gratuite**, un membre crée un jeton fine-grained dont le propriétaire est l'organisation, limité à un seul dépôt | Déduit de la doc, à vérifier à l'étape 1 |
| **Branch rulesets** : disponibles sur les dépôts publics au plan Free (comptes et organisations) | Confirmé par la doc |
| **Push rulesets** (« Restrict file paths ») : réservés aux dépôts privés ou internes, plans Team et Enterprise : **pas** pour nous | Confirmé par la doc |
| `CODEOWNERS` n'a d'effet qu'à travers une revue de pull request obligatoire | Confirmé par la doc |

Conséquence directe : avec le dépôt de données sur le compte personnel de Tom, sa compagne devrait utiliser un
jeton classique au périmètre large. Et GitHub ne sait pas interdire gratuitement l'écriture d'un chemin de
fichier à un collaborateur qui pousse directement sur `main`.

## Options

### Où placer le dépôt de données (question du jeton)

| | A. Compte personnel de Tom | B. Organisation gratuite (ex. `cuisine-<nom>`) |
|---|---|---|
| Jeton de Tom | Fine-grained, limité au dépôt | Fine-grained (propriétaire : l'organisation), limité au dépôt |
| Jeton de la compagne | **Classique `public_repo`** : écriture sur tous les dépôts publics auxquels elle a accès | **Fine-grained**, limité au dépôt de données, Contents en écriture |
| Gestion | Rien à créer | Une organisation à créer (gratuite), la compagne y est membre avec le rôle « Write » sur le dépôt |
| Coût | Gratuit | Gratuit |

### Renforcer la distinction contributeur / administrateur

| | Principe | Pour | Contre |
|---|---|---|---|
| 1. Appli + historique + contrôle a posteriori | L'appli masque les écrans admin ; une **Action de contrôle** (gratuite, dépôt public) vérifie à chaque push que l'auteur avait le droit de toucher les fichiers modifiés selon `roles.json`, et échoue (courriel à Tom) sinon ; `git revert` pour réparer | Simple, aucune gêne à l'usage | Détection après coup, pas d'interdiction |
| 2. Ruleset « pull request obligatoire + revue CODEOWNERS » pour tous sauf l'admin | Les enregistrements de la compagne deviennent des pull requests que Tom approuve | Vraie interdiction | Une recette n'est visible qu'après approbation de Tom : contraire au besoin |
| 3. Branche `contributions` + Action qui contrôle puis avance `main` | Les contributeurs poussent sur une branche ; l'Action valide le diff et fait avancer `main`, seule (avec l'admin) autorisée par ruleset | Vraie interdiction, automatique | Délai de ~30 s à 1 min, Action avec droit d'écriture, contournement des rulesets par une Action **non vérifié** ; complexité disproportionnée pour un usage familial |

Dans tous les cas, un ruleset de branche gratuit sur `main` peut **interdire le force-push et la
suppression** pour tout le monde : l'historique, filet de sécurité, ne peut pas être réécrit.

## Décision (proposée)

1. **Dépôt de données dans une organisation gratuite** (option B), pour que chaque contributeur ait un jeton
   fine-grained limité à ce seul dépôt. Le dépôt de code `appli-cuisine` reste sur le compte de Tom.
   Repli si l'essai de l'étape 1 échoue : compte personnel et jeton classique pour la compagne, risque accepté
   par écrit.
2. **Renforcement option 1** : `roles.json` + appli + Action de contrôle (étape 9) + historique Git.
   Règles de l'Action, par login de l'auteur du commit :
   - contributeur : `recettes/`, `index/`, et dans `referentiel/ingredients.json` uniquement des **ajouts**
     d'ingrédients au statut `a_mapper` ;
   - administrateur : tout ;
   - tout autre login : échec.
3. **Ruleset de branche** sur `main` du dépôt de données : force-push et suppression interdits.
4. Jeton recommandé : fine-grained, dépôt `appli-cuisine-donnees` seul, permissions **Contents : lecture et
   écriture** et **Metadata : lecture** ; expiration d'un an (rappel dans l'appli 15 jours avant, si
   l'expiration est connue). Stocké dans IndexedDB de l'appareil, jamais ailleurs.

## Conséquences

- Une organisation à créer à l'étape 1 et un essai réel de jeton fine-grained de membre (le seul point de cet
  ADR qui ne se vérifie pas sans compte réel).
- La compagne peut techniquement modifier un fichier admin avec son jeton (en dehors de l'appli) ; c'est
  détecté et réparable, pas empêché. Accepté pour un usage familial.
- L'option 3 reste possible plus tard sans changer le format des données, par un nouvel ADR.
