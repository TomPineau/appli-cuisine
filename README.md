# Appli cuisine

« Qu'est-ce que je cuisine avec ce que j'ai ? » : une PWA qui propose des recettes à partir des ingrédients
disponibles, choisis en quelques taps, avec un calcul nutritionnel automatique fondé sur la table Ciqual de
l'ANSES. Objectif : choisir une recette en moins de 30 secondes sur téléphone.

- Sans serveur et gratuit : appli sur GitHub Pages, données en JSON dans un dépôt GitHub public.
- Téléphone (iOS, Android, GrapheneOS sans services Google) et PC ; consultation hors ligne.
- Base de recettes alimentée à la main, par la famille.

## État

**Phase de cadrage** (2026-12-14). Proposés et en attente de validation par Tom : ADR 0001 à 0006,
`docs/ARCHITECTURE.md`, `docs/PLAN.md`. Aucun code applicatif.

Prochaine étape après validation : **étape 1, socle** (voir `docs/PLAN.md`).

## Documentation

| Document | Contenu |
|---|---|
| [docs/CADRAGE.md](docs/CADRAGE.md) | Besoin initial, contraintes, rôles, périmètre V1 |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Couches, modèle de données, calcul, synchronisation, écriture |
| [docs/PLAN.md](docs/PLAN.md) | Étapes livrables et critères de fin |
| [docs/adr/](docs/adr/README.md) | Décisions d'architecture |
| `docs/essais/` | Essais à faire sur téléphone à chaque étape |

## Développement

À venir à l'étape 1 (`pnpm install`, `pnpm dev`, `pnpm check`, `pnpm test:e2e`).
