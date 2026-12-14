# Appli cuisine : « qu'est-ce que je cuisine avec ce que j'ai ? »

PWA de recettes filtrées par ingrédients disponibles, avec un calcul nutritionnel (Ciqual ANSES).
Projet personnel de Tom (data engineer). Réponds en français, de façon concise et tutoie-le. Distingue **vérifié** et **supposé**.

## Documents qui font foi (à lire avant d'agir, ne pas recopier ici)
| Document | Pour |
|---|---|
| docs/CADRAGE.md | Besoin initial, contraintes, rôles, V1 et hors V1 |
| README.md (section État) | Étape en cours, statut |
| docs/PLAN.md | Étapes livrables et « Terminée quand… » |
| docs/ARCHITECTURE.md | Couches, modèle de données, hors ligne, écriture GitHub |
| docs/adr/ | Décisions prises : ne pas les rediscuter ni les contredire |

## Contraintes non négociables
- Pas de serveur, pas d'hébergement à gérer, rien de payant. Pas d'API de recettes ni de LLM en ligne.
- PWA sur GitHub Pages. Les données sont des JSON dans un dépôt GitHub public. Écriture par l'API REST
  (en-tête de version fixé, jeton fine-grained stocké localement).
- Cibles : iOS, Android, **GrapheneOS sans services Google**, PC. Mobile d'abord pour chercher et consulter,
  PC d'abord pour la saisie et le mapping.
- Critère de réussite : choisir une recette en **moins de 30 s** sur téléphone.

## Règles métier (cœur de la fiabilité)
- Quantités toujours saisies **crues**, calculées avec les entrées Ciqual crues, pour 100 g.
- Conversion impossible : calcul **marqué incomplet**, avec la liste des ingrédients en cause.
  **Jamais un chiffre faux affiché comme juste.**
- Recettes composées (ex. pizza = pâte + sauce) : aucun cycle, quantités mises à l'échelle récursivement.
- Les ingrédients facultatifs ne comptent jamais comme manquants.

## Règles de code
- TypeScript strict, Vite, pnpm, Vitest, Playwright. Noms métier en français (`recette`, `ingredient`).
- Pattern repository : rien en dehors de la couche de stockage ne sait que c'est GitHub.
- Calcul nutritionnel et conversions d'unités : fonctions pures, isolées, testées à fond.
- Tests sans aucun appel réseau réel (GitHub simulé).
- Script Ciqual : Python local, hors de l'appli. Il produit un JSON réduit et versionné.
- L'architecture garde la porte ouverte à un LLM local pour l'import en masse (hors V1).

## Méthode
- **Aucune décision structurante sans l'accord de Tom** (dépendance, schéma de données, écart avec un ADR,
  découpage des étapes) : options et recommandation d'abord, puis un ADR `docs/adr/NNNN-titre.md`.
  Un ADR accepté ne se modifie pas : un nouvel ADR le remplace.
- Travail par étapes, chacune sur une branche `etape-NN` : présenter, coder, tester, documenter, commiter,
  pousser, puis livrer avec le fichier d'essais `docs/essais/etape-NN.md`. Fusion sur `main` seulement
  quand Tom valide l'étape.
- Claude commite et pousse lui-même, en annonçant le **volume du push** (prévenir au-delà de 1 Mo).
  Messages de commit : pas de ligne `Co-Authored-By`.
- Skills (`.claude/skills/`) : cuisine-piloter (où en est-on), cuisine-etape (développer),
  cuisine-verifier (contrôler).

## Poste de développement

PC Windows d'un client, sans droits admin. Ce qui tourne ici (constaté le 2026-12-14, détail dans
cuisine-verifier) : Node, `pnpm.cmd`, Vitest, build, Chromium de Playwright, Python 3.13 (sans pytest),
`gh`. Ce qui ne tourne pas ici : vrai téléphone, iOS, GrapheneOS, installation de la PWA ; ces essais
passent par le fichier d'essais de l'étape, que Tom joue sur son poste personnel avec `pnpm dev --host`
(téléphone sur le même Wi-Fi). En HTTP sur le réseau local, ni service worker ni installation : ces
essais-là se font en HTTPS (GitHub Pages).

Outils de Claude : PowerShell et les outils intégrés (Read, Grep, Glob, Edit, Write) uniquement, pas de
Bash. **Une commande par appel**, sans `|`, `;`, `foreach` ni redirection : un enchaînement déclenche une
demande d'autorisation sans option « toujours autoriser ». Les commandes courantes sont pré-autorisées
dans `.claude/settings.json`.