# ADR 0001 : stack frontend

- Statut : proposé
- Date : 2026-12-14

## Contexte

PWA unique pour téléphone (iOS, Android, GrapheneOS sans services Google) et PC, publiée sur GitHub Pages,
sans serveur. Contraintes : TypeScript strict, Vite, pnpm, Vitest, Playwright (CADRAGE § 7). Critère : choisir
une recette en moins de 30 s sur téléphone, donc un premier affichage rapide sur un téléphone moyen et un
bundle léger. Volume de données faible (quelques centaines de recettes, ~3 000 aliments Ciqual) : tout tient
en mémoire côté navigateur. Le développeur principal (Tom) est data engineer : le code doit rester lisible
sans expertise front poussée.

## Options

### Framework

| Option | Poids runtime (gzip, ordre de grandeur) | Pour | Contre |
|---|---|---|---|
| **Svelte 5 (runes) + Vite** | ~3 à 10 Ko selon l'usage (compilé) | Très léger ; syntaxe proche du HTML, lisible ; réactivité intégrée (`$state`, `$derived`) sans bibliothèque d'état ; outillage Vite officiel | Écosystème plus petit que React ; runes récentes |
| Preact + signals | ~5 Ko | Léger, modèle React connu | JSX et hooks plus verbeux ; deux bibliothèques à assembler |
| React 19 | ~45 Ko | Écosystème énorme | Lourd pour l'usage ; état et routeur à choisir en plus |
| Vue 3 | ~35 Ko | Lisible, complet | Plus lourd que Svelte pour un gain nul ici |
| Sans framework (TS + Web Components) | 0 | Aucune dépendance | Beaucoup de code de rendu à la main pour les formulaires de saisie |

### Routage

GitHub Pages ne fait pas de repli vers `index.html` pour une URL inconnue (une URL profonde rechargée donnerait
une 404). Options : routage par **hash** (`#/recette/pizza-regina`), ou astuce `404.html` qui redirige.
Le hash est simple, fiable hors ligne et ne demande aucune astuce.

### Stockage local

| Option | Pour | Contre |
|---|---|---|
| **IndexedDB via `idb`** (~1,2 Ko gzip) | Fine couche à promesses sur l'API native ; volume illimité en pratique | Une dépendance (minuscule) |
| IndexedDB brut | Zéro dépendance | API à événements verbeuse |
| Dexie (~25 Ko) | Requêtes riches | Inutile : on filtre en mémoire |
| `localStorage` | Simple | 5 Mo max, synchrone : réservé aux petits réglages |

### Service worker

| Option | Pour | Contre |
|---|---|---|
| **`vite-plugin-pwa` (Workbox, mode `generateSW`)** | Précache de l'application générée au build, manifeste, invite de mise à jour ; standard de fait | Dépendance de build (pas de runtime notable) |
| Service worker écrit à la main | Contrôle total | Gestion des versions et du précache à réécrire |

Les **données** ne passent pas par le cache du service worker mais par IndexedDB (ADR 0005).

## Décision (proposée)

- **Svelte 5 + Vite + TypeScript strict**, sans SvelteKit (inutile sans serveur), routage par hash écrit en
  quelques dizaines de lignes (pas de dépendance).
- **État** : modules `.svelte.ts` avec les runes de Svelte ; pas de bibliothèque d'état.
- **Stockage local** : IndexedDB via `idb` ; `localStorage` seulement pour de petits réglages (thème).
- **Service worker** : `vite-plugin-pwa` (`generateSW`, mise à jour sur invitation).
- **Recherche approximative** (mapping Ciqual, auto-complétion) : code maison (normalisation sans accents ni
  casse, trigrammes), pas de dépendance : ~3 000 lignes suffisent.
- **Outillage** : pnpm, Vitest (+ `fake-indexeddb` pour les tests de stockage), Playwright (Chromium, WebKit
  si disponible), ESLint + Prettier + `svelte-check`.
- **Tests du stockage GitHub** : le client HTTP est injecté ; les tests passent un faux `fetch` (pas de MSW,
  pas d'appel réseau réel).
- Budget : JS initial ≤ 60 Ko gzip, vérifié par `pnpm check`.

## Conséquences

- Bundle très léger, bon démarrage sur téléphone d'entrée de gamme.
- Aucune dépendance à Google : tout est servi par GitHub Pages et le dépôt de données.
- Les composants restent simples à lire ; la logique métier (calcul, conversions, filtres) est en TypeScript
  pur, hors des composants, donc indépendante du framework.
- Changer de framework plus tard ne toucherait que la couche interface.
