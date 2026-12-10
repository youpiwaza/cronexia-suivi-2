# GTA-1903 — Affichage de l'onglet Initialisation

Écran : [`/admin/rights-initialization`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/rights-initialization/+page.svelte>), onglet « Initialisation » seulement. Affichage des données. Pas de brouillon, pas d'enregistrement, pas de simulation branchée.

Hors de ce passage : blocs 3 (actions) et 4 (aperçu), encart et historique, pied de page (`Réinitialiser`, `Enregistrer ce modèle`, `Simuler`, `Lancer l'initialisation`), onglets Phase 2, [`rights-initialization-po`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/rights-initialization-po/+page.svelte>) et son composant, Prisma, Nest, seeds.

```mermaid
flowchart LR
  pageServer[page.server]
  popApi["GET /api/population"]
  rightsApi["GET /api/absence-rights"]
  resources[loadResources]
  section1[Bloc 1 Population et matricules]
  section2[Bloc 2 Codes source et cible]
  pageServer --> popApi --> section1
  section1 --> resources
  pageServer --> rightsApi --> section2
```

## Bloc 1 — déjà alimenté

[`+page.server.ts`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/rights-initialization/+page.server.ts>) charge `GET /api/population`. [`RightsInitialization.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-initialization/RightsInitialization.svelte) en fait les options `name · label`. Les matricules viennent de `loadResources` pour la population choisie, à la date cible. La première population est sélectionnée. Aucun matricule n'est coché.

Ce bloc ne change pas. Les dates d'exercice restent des `InputDate` locales, défaut `2026-06-01`. Ce sont les dates de référence saisies plus tard. `ArExercise.referenceDate` n'est pas lu ici : l'initialisation doit le remplir, et cette écriture est hors sujet.

## Bloc 2 — catalogue des droits

Les deux listes « Code du droit source » et « Code du droit cible » lisent aujourd'hui `INITIALIZATION_RIGHTS` (DCP, DCPA, DRTT) dans [`rights-initialization-mock.ts`](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/rights-initialization/rights-initialization-mock.ts). La constante reste : la page PO l'importe encore.

Le `load` ajoute `GET /api/absence-rights`, même forme que [`legislation/+page.server.ts`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation/+page.server.ts>) : le corps JSON entier, sous `absenceRightsResponse`. Pas de `fetchApiData` pour cet appel : le tableau est dans `data.absenceRights`, pas à la racine. La query [`absenceRights.ts`](../../../cronexia-gta-front-v2/app/src/lib/graphql/absence-right/queries/absenceRights.ts) a déjà `code`, `labelShort`, `labelLong`, tri `name` croissant. On ne l'étend pas.

Helper nouveau à côté du mock, `initialization-rights.ts` :

- lire `data.absenceRights` ; sinon une liste vide
- une option par droit qui a un `code` ; un droit sans version reste dans la liste
- libellé `code · labelShort`, sinon `labelLong`, sinon le code
- ordre inchangé (celui de l'API)
- message de chargement : si `success` est faux, `message` quand `cronexiaCode` et `message` sont des chaînes non vides, sinon `Les droits n'ont pas pu être chargés.`

La page passe la réponse au composant. Les deux `InputSvelecte` prennent ces options. `DCP` reste la valeur des deux champs s'il est dans la liste ; sinon le premier code. Un échec notifie une fois (`notifyError`), les listes sont vides, le reste de l'écran ne bouge pas.

Les valeurs choisies restent dans le `form` local déjà en place. Rien n'est envoyé.

## Tests

Consignes : [`instructions-tests-unitaires.md`](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

Spec du helper, objets simples :

- un droit avec `labelShort` donne `DCP · Droits CP`
- sans libellé court, le libellé long ; sans les deux, le code seul
- un droit sans `code` est écarté
- un corps sans tableau donne une liste vide
- échec avec `cronexiaCode` et `message` : ce message ; message sans code, ou corps nul : la phrase de repli

Pas d'import d'enum depuis `$typesGraphql`, donc pas d'entrée dans `test.exclude` de [`vite.config.ts`](../../../cronexia-gta-front-v2/app/vite.config.ts), et pas de `vi.mock('$typesGraphql')`. L'agent ne lance pas `bun run test`. Le lancer depuis `cronexia-gta-front-v2/app`.

## Contrôle navigateur

Sur `http://localhost:5173/admin/rights-initialization`, seed dev :

- Population : options réelles `name · label` ; matricules de cette population à la date cible, aucun coché au départ
- Source et cible : DCP, DCPA, DRTT et DRC, libellés courts de la base (`DCP · Droits CP`, pas le texte de la fixture) ; DCP sélectionné des deux côtés
- les deux dates restent au 01/06/2026
- blocs 3 et 4, historique et les quatre boutons du pied inchangés, dont « Enregistrer ce modèle » qui informe encore que les modèles arrivent
- `http://localhost:5173/admin/rights-initialization-po` affiche encore DCP, DCPA et DRTT en dur, sans DRC
