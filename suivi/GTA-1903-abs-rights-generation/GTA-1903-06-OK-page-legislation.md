# GTA-1903 — Législation sur ArPriority

`ArLegislationLine` est le même lien événement / droit que [`ArPriority`](../../../cronexia-gta-back/app/prisma/schema/ar-priority.prisma), avec des colonnes en plus. On les reporte sur `ArPriority`, on supprime l'autre table, et l'onglet « Ordre de décompte » de [`/admin/legislation`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation/+page.svelte>) lit et écrit `ArPriority`.

Aucun code dans ce fichier. L'implémentation commence après relecture.

Hors de ce passage : onglets Limites de prise et Soldes minimum (affichés, brouillon local, non envoyés), génération, clients générés (`prisma/generated`, `graphql.ts`), reset du stack, et les notes de suivi déjà archivées (GTA-1903-01.4 et suivantes).

La relation vers le droit reste celle de `ArPriority` : `arRights` / `arRightsId` vers `AbsenceRight`. Les colonnes `arVersion` / `arVersionId` de `ArLegislationLine` ne sont pas reprises. Le droit affiché et enregistré est l'absence right. Sa version technique sert seulement à lire `managedByDaysOrHours` pour le libellé « Décompte en ».

Le rang reste le champ `priority`. On ne crée pas un second entier `order`. Le sens devient celui du PO : le plus petit nombre est décompté en premier. Les commentaires, descriptions GraphQL et le tooltip du formulaire dev (« Plus le nombre est élevé… ») suivent ce sens.

L'exercice relatif n'est pas une clé vers `ArExercise`. `ArExercise` est une année concrète. La ligne porte l'enum `nMinus1 | n | nPlus1`, résolu plus tard vers l'exercice de l'année.

```mermaid
flowchart LR
  pageServer[legislation page.server]
  listApi["GET /api/ar-priorities"]
  rightsApi["GET /api/absence-rights"]
  draft[Brouillon toutes populations]
  writes["POST /api/ar-priority"]
  pageServer --> listApi
  pageServer --> rightsApi
  listApi --> draft
  rightsApi --> draft
  draft --> writes
```

## ✅ Done / Step 1 — Schéma ArPriority

Dans [`ar-priority.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-priority.prisma), garder la relation existante et ajouter les autres champs de [`ar-legislation-line.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-legislation-line.prisma). L'enum `ArRelativeExerciseEnum` est déplacé dans ce fichier.

Relation conservée, inchangée :

- `arRights` / `arRightsId` vers `AbsenceRight`

Champs ajoutés :

- `description` String
- `relativeExercise` `ArRelativeExerciseEnum` (`nMinus1`, `n`, `nPlus1`)
- `fromMonth` Int? et `maxDays` Int?, renseignés pour `nPlus1`
- `population` optionnelle (`populationId` null = toutes populations)

`arVersion` et `arVersionId` n'apparaissent pas sur `ArPriority`. Aucune relation inverse `arPriorities` n'est ajoutée sur `ArVersion`.

Remplacer `@@unique([eventId, priority])` par :

- `@@unique([eventId, populationId, priority])` — deux populations peuvent partager le rang 10
- `@@unique([eventId, arRightsId, relativeExercise, populationId])` — un droit, un exercice relatif, une population

PostgreSQL traite chaque NULL comme distinct. Le garde-fou « une seule ligne toutes populations » pour le même événement, le même droit et le même exercice relatif reste dans le service (step 2).

Relation inverse `arPriorities` déjà présente sur `Event` et `AbsenceRight`. Ajouter `arPriorities ArPriority[]` sur [`population.prisma`](../../../cronexia-gta-back/app/prisma/schema/population.prisma). Retirer `arLegislationLines` de [`event.prisma`](../../../cronexia-gta-back/app/prisma/schema/event.prisma), [`ar-version.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-version.prisma) et [`population.prisma`](../../../cronexia-gta-back/app/prisma/schema/population.prisma). Supprimer le fichier `ar-legislation-line.prisma`.

Le commentaire de `priority` dit qu'un plus petit nombre passe avant (10 avant 20).

## ✅ Done / Step 2 — Service, puis suppression du module

Déplacer le garde-fou de [`ar-legislation-lines.service.ts`](../../../cronexia-gta-back/app/src/ar-legislation-lines/ar-legislation-lines.service.ts) vers [`ar-priorities`](../../../cronexia-gta-back/app/src/ar-priorities) : create, createMany, update. La clé est événement + droit + `relativeExercise`, plus l'id courant en update. Renommer les fonctions sans le mot legislation.

Dans [`cronexia-error-dictionnary.ts`](../../../cronexia-gta-back/app/src/_utility/error/cronexia-error-dictionnary.ts), garder `CRO_AR_000000020` et `CRO_AR_000000021`. Les phrases parlent du droit, plus de la version ni de `ArLegislationLinesService`.

Étendre le CRUD `ArPriority` déjà en place (entity, model, create, update, where, orderBy, distinct, docs, resolver) avec `description`, `relativeExercise`, `fromMonth`, `maxDays`, `population`. L'enum GraphQL est [`ar-relative-exercise.enum.ts`](../../../cronexia-gta-back/app/src/ar-legislation-lines/enums/ar-relative-exercise.enum.ts), déplacé sous `ar-priorities/enums` et enregistré une seule fois. `ArPriorityDistinctEnum` gagne ces scalaires.

Supprimer le dossier [`ar-legislation-lines`](../../../cronexia-gta-back/app/src/ar-legislation-lines), son import dans [`app.module.ts`](../../../cronexia-gta-back/app/src/app.module.ts), et tout le câblage `arLegislationLines` dans events, ar-versions et populations (resolver, module, model, entity, create, create-many, docs, [`transform-ar-legislation-lines-nested.ts`](../../../cronexia-gta-back/app/src/ar-versions/functions/transform-ar-legislation-lines-nested.ts)). Aucun commentaire restant ne cite `ArLegislationLine`.

## ✅ Done / Step 3 — Seeds

Remplacer les trois lignes `priority: 100` de [`ar-priority.seed.ts`](../../../cronexia-gta-back/app/prisma/seeds/absence-right/ar-priority.seed.ts) par les neuf lignes de [`ar-legislation-line.seed.ts`](../../../cronexia-gta-back/app/prisma/seeds/absence-right/ar-legislation-line.seed.ts). Les ids `a508` sont repris. Chaque ligne relie `arRightsId` du droit (DCP, DRTT, DRC), jamais `arVersionId`. `priority` reçoit l'ancien `order` (CP toutes populations 30, 40, 50 ; RTT et RC à 10 ; variantes Maxime et Bob / Pierre-Olivier à 10 et 20). `description`, `relativeExercise`, `fromMonth`, `maxDays` et `populationId` suivent.

Même appel, jeu dev seulement, dans [`absence-right.ts`](../../../cronexia-gta-back/app/prisma/seeds/absence-right/absence-right.ts). Supprimer `seedArLegislationLineExamples` et le fichier de seed. La branche démo ne crée pas ces lignes.

Après ce schéma, un reset ou une migration est nécessaire. L'agent ne reset pas le stack.

## ✅ Done / Step 4 — Retirer le front ArLegislationLine

Supprimer, sans laisser de route morte :

- [`lib/graphql/ar-legislation-line`](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-legislation-line)
- `routes/api/ar-legislation-line` et `routes/api/ar-legislation-lines`
- [`_dev/test/ar-legislation-lines`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/ar-legislation-lines>)
- [`functions/cronexia/ar-legislation-line`](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/ar-legislation-line)
- la route, les composants et les fonctions [`legislation2`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation2>) (cet écran ne servait que cette table)
- les entrées `legislation2` et `ar-legislation-lines` de [`page-config.ts`](../../../cronexia-gta-front-v2/app/src/config/page-config.ts)
- le lien dans [`QuickLinks.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/QuickLinks.svelte)

Le dossier `legislation-po` reste : c'est la copie visuelle figée, sans API.

Étendre [`arPriorities.ts`](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-priority/queries/arPriorities.ts), [`arPriority.ts`](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-priority/queries/arPriority.ts) et les routes create / update avec `description`, `relativeExercise`, `fromMonth`, `maxDays`, `population`, et `arRights.arRightsVersions.managedByDaysOrHours`. Le dev [`ArPriorityForm.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-priority/ArPriorityForm.svelte) et [`ArPriorityArray.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-priority/ArPriorityArray.svelte) affichent le nouveau sens du rang et l'exercice relatif. [`VersionEventsPrioritiesSection.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/VersionEventsPrioritiesSection.svelte) ajoute l'exercice relatif, pour que les trois lignes CP de DCP ne se lisent pas comme des doublons.

## ✅ Done / Step 5 — Onglet Ordre de décompte

[`+page.server.ts`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation/+page.server.ts>) charge `GET /api/ar-priorities` et `GET /api/absence-rights`. La page remonte [`LegislationDecompteOrder.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation/LegislationDecompteOrder.svelte) quand les réponses changent. La mise en page PO reste : barre d'événements, pas d'onglets de population, pas de simulation.

Helper nouveau à côté de [`legislation-lines.ts`](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/legislation/legislation-lines.ts), chaînes seulement :

- garder `populationId` null ; ne pas charger les lignes Maxime et Bob / Pierre-Olivier, et ne pas les supprimer à l'enregistrement
- grouper par événement ; la barre ne liste que ces événements
- catalogue Droit depuis les absence rights (`code`, `labelShort`, première version pour « Décompte en »)
- « Décompte en » en lecture seule : « Heures » si `managedByDaysOrHours` vaut `hours`, sinon « Jours »
- tri et glisser-déposer inchangés (`sortLegislationLines`, pas de 10) ; le nombre affiché est `priority`
- Limites de prise et soldes minimum ne rendent pas la page sale

Enregistrer passe par les routes `ar-priority` create, update, delete. Corps : `priority`, `relativeExercise`, `description` (libellé du droit à la création), `arRightsId`, `event` par code. `fromMonth` et `maxDays` seulement pour N+1. Pas de `populationId`. Pas de `arVersionId` : changer de droit met à jour `arRightsId`. Suppressions, puis mises à jour, puis créations. Le doublon « toutes populations » affiche le message de `CRO_AR_000000020`. Succès : « Législation enregistrée », puis `invalidateAll`.

## ✅ Done / Step 6 — Tests

Consignes : [instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

Spec du helper : une ligne avec population est écartée ; une ligne sans population est gardée, triée par `priority` croissant ; le catalogue ignore un droit sans version ; `hours` donne « Heures », `days` et vide donnent « Jours » ; le diff ne contient pas les lignes de population absentes du brouillon.

Pas d'import d'enum depuis `$typesGraphql`, donc pas d'entrée dans `test.exclude` de [`vite.config.ts`](../../../cronexia-gta-front-v2/app/vite.config.ts), et pas de `vi.mock('$typesGraphql')`. L'agent ne lance pas `bun run test`. Le lancer depuis `cronexia-gta-front-v2/app`, après reset et regénération des types.

## Contrôle navigateur

Sur `http://localhost:5173/admin/legislation`, seed dev rejoué :

- CP, RTT et RC dans la barre ; pas d'onglet de population ; `/admin/legislation2` et `/_dev/test/ar-legislation-lines` n'existent plus
- CP : trois lignes DCP, rangs 30, 40, 50, exercices N-1, N, N+1, la dernière avec « 10 j max, dès décembre »
- « Décompte en » : Jours pour CP et RTT, Heures pour RC
- glisser-déposer, changement de droit ou d'exercice, ajout, suppression, puis Enregistrer et rechargement : le rang relu est celui affiché
- une seconde ligne sur le même droit et le même exercice est refusée avec le message du droit, pas celui de la version
- Limites de prise et Soldes minimum ne activent pas Enregistrer
- `/_dev/test/absence-rights` sur DCP liste plusieurs lignes CP, distinguées par l'exercice relatif, avec un rang petit en premier
