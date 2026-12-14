# Liste de contrôle avant livraison

À parcourir à l'arrêt n° 2. Une case non cochée se corrige ou se signale à Tom, jamais en silence.

## Code

- [ ] Calculs (nutrition, unités, parts, sous-recettes, classement) en fonctions pures, sans réseau ni DOM.
- [ ] Aucun composant ne touche au réseau ; tout passe par un repository. Rien hors du stockage ne connaît GitHub.
- [ ] Aucun chiffre faux affiché comme juste : calcul incomplet signalé avec les ingrédients en cause.
- [ ] Aucun `any`, aucune assertion non nulle, noms métier en français.
- [ ] Aucun service tiers pour le contenu, aucun jeton dans le code ni dans le dépôt.
- [ ] Schéma JSON changé → version incrémentée, fichiers existants migrés ou toujours lisibles, tests.
- [ ] Dépendance ajoutée → validée par Tom, `pnpm-lock.yaml` à jour, poids annoncé.

## Tests et vérification

- [ ] Chaque règle nouvelle a ses tests, avec des valeurs vérifiables à la main.
- [ ] GitHub simulé : aucun appel réseau réel dans les tests.
- [ ] **cuisine-verifier** passé en entier ; nombre de tests noté.
- [ ] Interface vérifiée dans le navigateur intégré, en format téléphone et PC, si l'étape en a une.
- [ ] Liste de ce qui n'a pas pu être vérifié sur ce poste.

## Documentation

- [ ] `README.md` (section État) et `docs/PLAN.md` : étape livrée, à valider ; reliquats pour la suivante.
- [ ] `docs/ARCHITECTURE.md` à jour si l'architecture ou le modèle de données change.
- [ ] ADR validé passé à « accepté » avec la date ; ligne dans `docs/adr/README.md`.
- [ ] `docs/essais/etape-NN.md` écrit s'il y a quelque chose à essayer ; une commande par bloc.

## Commit, push et réponse à Tom

- [ ] Travail sur `etape-NN` (ou `correctif-<sujet>`), pas sur `main`.
- [ ] Message « Étape N : … » avec une liste à puces, **sans** ligne `Co-Authored-By`.
- [ ] Volume du push calculé et annoncé ; prévenir avant de pousser au-delà de 1 Mo.
- [ ] Résumé de ce qui est livré et de ce qui ne l'est pas ; essais à faire.
- [ ] Pas de fusion sur `main` avant la validation de Tom.
