# GTA-1903 — Plan de maj de la structure de BDD

Plan d'implémentation du schéma, à partir de l'[audit](GTA-1903-00-abs-rights-generation---audit.md). Ce document ne modifie pas Prisma, Nest, ni les seeds.

Le stack backend et frontend est réinitialisé à la main. La base repart vide. Pas de script de backfill, pas de `migrate reset`, pas de redémarrage, pas d'édition sous `prisma/generated`.

`ArPriority` n'est pas recopié. Il n'a pas d'exercice, et son sens de priorité (grand nombre d'abord) est l'inverse du rang de législation.

## Lot 1 — Schéma

Quatre changements, dans cet ordre. Les trois premiers laissent un exercice par version.

### 1. Population par défaut

Fichier : [`ar-population-target.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-population-target.prisma).

- Ajouter `isDefault Boolean @default(false)`.
- Pas de contrainte Prisma « exactement un true ». Un booléen ne peut pas l'exprimer.
- Aucune ligne existante à marquer.

Le garde-fou (une et une seule valeur `true` par version) est au lot 2.

### 2. Colonnes d'exercice, relation inchangée

Fichier : [`ar-exercise.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-exercise.prisma).

Ajouter :

- `exerciseYear Int`, obligatoire dès la création ;
- `referenceDate DateTime? @db.Date` ;
- `resolvedTakeOpeningDate DateTime? @db.Date`.

Les quatre bornes restent : `acquisitionStartDate`, `acquisitionEndDate`, `takeStartDate`, `takeEndDate`.

`arVersionId` garde `@unique`. `referenceDate` et `resolvedTakeOpeningDate` restent optionnelles. L'initialisation les remplira plus tard.

### 3. Plusieurs exercices par version

Fichiers : [`ar-exercise.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-exercise.prisma) et [`ar-version.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-version.prisma).

- Retirer `@unique` sur `ArExercise.arVersionId`.
- `ArVersion.arExercise` devient `arExercises ArExercise[]`.
- Ajouter `@@unique([arVersionId, exerciseYear])`.

### 4. Table de législation, vide

Nouveau fichier : `cronexia-gta-back/app/prisma/schema/ar-legislation-line.prisma`.

`ArLegislationLine`, avec les champs d'audit Cronexia (`id`, `createdAt`, `updatedAt`, `createdBy`, `updatedBy`) :

- `description String` ;
- `relativeExercise ArRelativeExerciseEnum` ;
- `order Int` ;
- `eventId` vers `Event` ;
- `arVersionId` vers `ArVersion` (le droit s'en déduit : une version par droit) ;
- `populationId` optionnel vers `Population` (null = toutes populations) ;
- `fromMonth Int?` et `maxDays Int?`, pour `nPlus1`.

Enum, valeurs en camelCase comme les autres enums du schéma :

```prisma
enum ArRelativeExerciseEnum {
  nMinus1
  n
  nPlus1
}
```

### 5. Relations inverses

Relations inverses sur `Event`, `ArVersion` et `Population`.

Index :

- `@@unique([eventId, populationId, order])` ;
- `@@unique([eventId, arVersionId, relativeExercise, populationId])`.

Pas d'unicité `(eventId, order)` seule : deux populations doivent pouvoir partager le rang 10.

PostgreSQL traite chaque `NULL` comme distinct. Plusieurs lignes « toutes populations » (`populationId` null) pour le même événement, la même version et le même enum peuvent passer la contrainte. Le service du lot 2 couvre ce cas. La contrainte reste utile dès que `populationId` est renseigné.

## Lot 2 — Sources écrites à la main

Le client généré est recréé au reset du stack. Ce lot ne le modifie pas et ne lance pas Prisma.

Le passage à plusieurs exercices casse le un-pour-un dans les sources écrites à la main :

- [`ar-versions.resolver.ts`](../../../cronexia-gta-back/app/src/ar-versions/ar-versions.resolver.ts), `ResolveField('arExercise')` ;
- les DTO de création de version (`create-ar-version`) ;
- [`20-generate-absence-rights-with-exercise.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/20-generate-absence-rights-with-exercise.ts), qui lit `gatheredArVersion.arExercise`.

Règle de compilation, sans nouveau comportement : la génération continue de traiter un seul exercice. S'il n'y en a qu'un, elle le prend. S'il y en a plusieurs, elle prend celui de l'`exerciseYear` demandé. Pas de cascade de re-génération ici.

Garde-fous dans les services touchés :

- une et une seule `isDefault` par version, dans [`ar-population-targets.service.ts`](../../../cronexia-gta-back/app/src/ar-population-targets/ar-population-targets.service.ts) ;

```text
// * Une et une seule population par défaut par version.
// * Prisma ne peut pas imposer « exactement un true ».
// * Le service Nest DOIT le garantir à la création et à la mise à jour.
```

- au plus une ligne « toutes populations » (`populationId` null) par `(event, version, enum)`.

Plusieurs `ArVersion` par droit restent possibles. Ce n'est pas un garde-fou Nest, ni à la création ni à la mise à jour. Pour la première implémentation de l'initialisation et de la génération, une seule version par droit suffit, par simplicité : le parcours ne propose pas le choix.

```text
// * Première implémentation : une ArVersion par AbsenceRight, par commodité.
// * Pas de contrainte Nest. Plusieurs versions pourront coexister plus tard.
// * Le select PO ne fait pas partie du parcours pour l'instant.
```

Pas de module GraphQL pour `ArLegislationLine` dans ce lot. La table existe. L'API viendra avec l'écran.

## Lot 3 — Hors de cette maj

- Re-génération de l'année demandée et des années suivantes, et de toutes les années si la configuration partagée change. Le delete actuel efface toute la version : [`10-delete-previously-generatd-ar-movement-instances.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/10-delete-previously-generatd-ar-movement-instances.ts).
- Initialisation qui crée l'exercice et remplit `referenceDate` et `resolvedTakeOpeningDate`.
- Unicité `(resource, version, exercice)` sur `ArResourceBalance`.
- Soldes minimum par profil, `threshold` de ligne, limites de prise, membre d'enum pour une action utilisateur sur `ArMovementSubjectTypeEnum`.
- Écrans PO.
- Seeds, dont l'upsert de [`ar-exercise.seed.ts`](../../../cronexia-gta-back/app/prisma/seeds/absence-right/ar-exercise.seed.ts).
- Reset du stack backend et frontend, régénération du client Prisma, tout fichier sous `prisma/generated`.
