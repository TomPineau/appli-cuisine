# Projet : application de recettes « qu'est-ce que je cuisine avec ce que j'ai ? »

Tu vas m'accompagner dans le développement d'un projet personnel, de zéro. Je suis data engineer. Je veux comprendre et valider les choix structurants avant que tu codes. Réponds-moi en français.

**Ne code rien tout de suite.** Ta première mission est de produire le cadrage écrit (voir « Première mission » en fin de document) et de me poser tes questions.

---

## 1. Objectif

Une application qui propose une sélection de recettes à partir de ce que j'ai sous la main, choisi en quelques taps par **étapes de filtres** : viandes, poissons, accompagnements, légumes, fruits. Les recettes viennent d'une **base qui nous appartient**, alimentée à la main, avec un **calcul nutritionnel automatique** (calories, protéines, glucides, lipides…) à partir de la table Ciqual de l'ANSES.

Critère de réussite : choisir une recette doit prendre **moins de 30 secondes** sur téléphone. Sinon, l'appli ne sera pas utilisée.

## 2. Contraintes non négociables

- **Aucun serveur, aucun hébergement à gérer, rien de payant.**
- **Aucune dépendance à un service tiers pour le contenu** : pas d'API de recettes, pas de LLM en ligne. Plus tard, peut-être un LLM **local** pour l'import en masse, mais pas en V1. L'architecture doit simplement le permettre.
- **Plateformes** : téléphone (iOS, Android, GrapheneOS sans services Google) et PC. Le PC sert surtout à saisir, corriger, faire le mapping et, plus tard, l'import en masse.
- Code et documentation en français (noms de domaine métier en français, ex. `recette`, `ingredient`).

## 3. Choix d'architecture déjà arrêtés

- **PWA** (appli web installable), un seul code pour tous les appareils, publiée sur **GitHub Pages**.
- **GitHub sert de « cloud » pour les données** : des fichiers JSON dans un dépôt **public**. Rien n'est confidentiel.
  - **Lecture** : téléchargement simple des fichiers, sans compte. Copie locale (IndexedDB + service worker) pour l'**usage hors ligne** sur téléphone.
  - **Écriture** : commits via l'API REST de GitHub (en fixant l'en-tête de version d'API), avec un jeton personnel *fine-grained* saisi une fois dans l'appli et stocké localement.
  - Détection des modifications concurrentes : un commit sur une base qui n'est plus à jour doit être refusé proprement. On recharge, puis on propose de réappliquer.
- **Couche d'accès aux données abstraite** (pattern repository) : l'appli ne doit pas savoir que le stockage est GitHub, pour qu'on puisse en changer un jour.
- **L'import de Ciqual n'est pas fait dans l'appli** : un **script Python local**, lancé par l'administrateur sur PC, lit le fichier Ciqual téléchargé, ne garde que les colonnes utiles et produit un JSON réduit, versionné dans le dépôt de données.

## 4. Rôles

| Rôle | Qui | Droits |
|---|---|---|
| Lecteur | ma famille, plus tard | filtrer, consulter, ajuster le nombre de personnes ; aucun compte nécessaire |
| Contributeur | ma copine | + créer et modifier des recettes ; créer un ingrédient manquant (qui part dans la file « à mapper ») |
| Administrateur | moi | + gérer les ingrédients canoniques, catégories, mapping Ciqual, unités, liste des utilisateurs et rôles |

Comment c'est appliqué :
- **lecture / écriture** : par GitHub (dépôt public, collaborateurs avec droit d'écriture) ;
- **contributeur / administrateur** : GitHub ne distingue pas ces deux niveaux pour les collaborateurs d'un dépôt personnel. La distinction se fait dans l'appli (fichier `roles.json` qui associe un login GitHub à un rôle), avec l'historique git comme filet de sécurité. **Étudie si les rulesets de GitHub (protection de fichiers, CODEOWNERS) peuvent renforcer ça gratuitement**, et propose-moi la solution dans un ADR.

## 5. Modèle de données (point de départ, à affiner)

- **aliment_ciqual** : extrait réduit de Ciqual, valeurs **pour 100 g** : code, nom, groupe, énergie (kcal), protéines, glucides, dont sucres, lipides, dont acides gras saturés, fibres, sel.
- **ingredient** (référentiel canonique, géré par l'admin) : id, nom, synonymes, catégorie (viande, poisson, accompagnement/féculent, légume, fruit, produit laitier, épicerie, condiment…), code Ciqual (nullable tant que non mappé), `poids_unite_g` (ex. 1 oignon ≈ 100 g), `densite_g_ml` (liquides), statut (`a_mapper` / `mappe`).
- **recette** : id, titre, nombre de parts, temps de préparation, de cuisson et de repos, difficulté, matériel, étapes ordonnées, auteur, dates de création et de modification.
- **recette_ingredient** : ingrédient, quantité, unité, **facultatif** (booléen), remarque libre (« finement émincé »).
- **unités** : g, kg, ml, cl, l, pièce, c. à soupe, c. à café, pincée, avec leurs règles de conversion en grammes.

Règles :
- **Les quantités sont toujours saisies crues.** Le calcul nutritionnel utilise les entrées Ciqual crues.
- Valeurs nutritionnelles **totales et par part**, recalculées quand on change le nombre de personnes.
- Si une conversion est impossible (ingrédient non mappé, unité sans poids connu), le calcul est **marqué incomplet** avec la liste des ingrédients en cause. **Jamais de chiffre faux affiché comme juste.**

Organisation des fichiers : je pense à **un fichier JSON par recette** (moins de conflits entre contributeurs) plus un index. L'index peut être mis à jour par l'appli dans le même commit (commit multi-fichiers via l'API Git Data) ou généré par une GitHub Action gratuite. **Propose et argumente** dans un ADR. Tranche aussi : **un dépôt** (code + données) ou **deux dépôts** (`app` publié sur Pages, `data` séparé pour ne pas redéployer l'appli à chaque recette), en tenant compte du cache et du CORS pour lire les fichiers depuis la PWA.

Il faut que je puisse définir une recette en partant d'une ou de plusieurs recettes. Par exemple, pour faire une pizza regina, cette recette contient : la recette de la pâte à pizza et la recette de la sauce tomate. Il faudra définir une sorte de hiérarchie/hérédité entre les recettes.

## 6. Fonctionnalités de la V1

1. **Recherche par étapes de filtres** : viandes → poissons → accompagnements → légumes → fruits.
   - Chaque étape est **facultative** (« peu importe »), avec les ingrédients les plus utilisés en tête de liste.
   - **Placard permanent** par appareil (pâtes, riz, oignon, ail, œufs, crème, épices…) : réglé une fois, toujours considéré comme disponible.
   - **Tolérance** : résultats classés en « réalisable avec ce que tu as », puis « il te manque 1 ingrédient », « il en manque 2 ». Les ingrédients facultatifs ne comptent pas comme manquants.
   - Filtres de contexte : temps total maximum, difficulté, matériel.
2. **Fiche recette** : ingrédients avec quantités recalculées selon le nombre de personnes, étapes, temps, valeurs nutritionnelles par part.
3. **Saisie et modification manuelles d'une recette** (contributeur et plus) : auto-complétion sur le référentiel d'ingrédients et ses synonymes, unité proposée selon l'ingrédient, création à la volée d'un ingrédient manquant (statut `a_mapper`, la recette est quand même enregistrée).
4. **Écran de mapping Ciqual** (admin) : file des ingrédients `a_mapper`, avec les meilleures correspondances Ciqual proposées par une recherche approximative côté navigateur (sans accents, sans casse, par mots ou trigrammes ; environ 3 000 lignes, c'est faisable sans serveur). Validation en un clic ou recherche manuelle, et saisie du poids d'une unité et de la densité.
5. **Gestion du référentiel** (admin) : ingrédients, synonymes, catégories, rôles.
6. **Hors ligne** : consultation et filtres complets sans réseau sur téléphone ; écriture seulement en ligne (pas de file d'attente de modifications en V1, sauf si tu trouves ça simple et sûr).

**Hors V1** (à garder en tête pour ne pas bloquer l'architecture) : import en masse de recettes via un LLM local avec écran de validation, planning de la semaine, liste de courses, suivi des dates de péremption et anti-gaspillage, historique et notes des plats.

## 7. Qualité et méthode de travail

- TypeScript strict, outillage moderne (Vite, pnpm), tests unitaires (Vitest) et quelques tests de bout en bout (Playwright) sur les parcours clés : filtrer → ouvrir une recette ; saisir une recette ; mapper un ingrédient.
- Le **calcul nutritionnel et les conversions d'unités** sont du code pur, isolé et très bien testé (c'est le cœur de la fiabilité).
- Le stockage GitHub est simulé dans les tests (pas d'appel réseau réel).
- Interface pensée **mobile d'abord** pour la recherche et la consultation, **PC d'abord** pour la saisie et le mapping.
- Décisions structurantes consignées en **ADR** (`docs/adr/`), que je valide avant le code.
- Travail **par étapes** : pour chaque étape, tu présentes la solution, tu codes, tu testes, tu mets à jour la doc, puis tu me donnes les essais à faire et un message de commit.

## 8. Première mission

1. Relis ce cadrage et liste tes **questions** et les **points flous ou risqués**.
2. Propose la **stack frontend** précise (framework, gestion d'état, stockage local, service worker) avec une justification courte.
3. Rédige les **ADR** pour : un ou deux dépôts ; organisation des fichiers JSON et index ; renforcement des rôles via GitHub ; stratégie de cache et de synchronisation hors ligne ; gestion des conflits d'écriture.
4. Rédige le `README.md`, un `docs/ARCHITECTURE.md` et un `docs/PLAN.md` découpé en étapes livrables. Je suggère de commencer par le référentiel : script Ciqual → ingrédients et mapping → calcul nutritionnel → recettes → filtres → rôles et écriture GitHub → hors ligne.
5. Attends ma validation avant d'écrire le moindre code applicatif.
