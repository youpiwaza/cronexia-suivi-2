# Couleurs dynamiques — plages horaires

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonnes : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Seed des types : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Détails laissés vides : [04](./GTA-1963-04-colors-dynamic---seeds-dev.md), [05](./GTA-1963-05-colors-dynamic---seeds-demo.md), [06](./GTA-1963-06-colors-dynamic---seeds-demo-arte.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

Deux colonnes. `ScheduleShiftType.color` est la couleur du type. `ScheduleShiftDetail.color` est une surcharge optionnelle. L'affichage prend le détail s'il a un hex valide, sinon le type. On ne copie pas la couleur du type sur chaque détail.

Pas de ligne `ColorPalette`.

---
---
---

## Hex des types

La frise de `ScheduleCatalogRanges.svelte` peint déjà chaque code avec une teinte de thème, variante `subtle`. Le hex stocké est le `text-emphasis` clair de cette teinte (`theme.css`), pas le fond pastel.

| Code | Teinte actuelle | Hex |
| --- | --- | --- |
| `PRES_INTER` | `danger` | `#b81800` |
| `PLAGE_VAR` | `success` | `#1c6c09` |
| `PLAGE_FIXE` | `primary` | `#073a61` |
| `PLAGE_DEJ` | `secondary` | `#525b75` |
| `ARR_AVA` | `warning` | `#bc3803` |
| `DEP_RET` | `warning` | `#bc3803` |
| `HOR_LIBRE` | `info` | `#005585` |

`ARR_AVA` et `DEP_RET` partagent déjà `warning`. Le même hex est voulu. `#005585` est aussi le télétravail des horaires : autre colonne, même littéral.

Pas de couleur par défaut inventée. Un type sans hex valide ne reçoit pas une teinte de repli.

---
---
---

## Seeds

`seeds-new/02-recommended/schedule/schedule-shift-types.seed.ts` : écrire le hex de la table sur les sept `create`. Commun aux trois jeux. On ne le recopie pas dans dev, demo, demo-arte.

Détails : `color` reste null.

- `50-dev/schedule/schedule-shift-detail.dev.seed.ts`
- `25-demo/schedule/schedule-shift-detail.demo.seed.ts`
- `26-demo-arte/schedule/schedule-shift-detail.demo.seed.ts`

---
---
---

## Back

Modules déjà en place. Ajouter le scalaire, pas un module neuf.

`app/src/schedule-shift-types/` — `color` après `label`, sur le modèle, l'entité, create, createMany, where, orderBy. Optionnel. `@Matches` `#` + 6 hex s'il est envoyé. L'update hérite du create.

`app/src/schedule-shift-details/` — même champ après `timeEnd`. Ce modèle n'a pas les champs d'audit. On n'ajoute que `color`.

Pas de relation nouvelle.

---
---
---

## Front

Pas de dossier GraphQL aujourd'hui. Le créer selon [queries et API](../front---create-queries-and-api.md), code vivant `cronexia-gta-front-v2`.

- `lib/graphql/schedule-shift-type/` et `routes/api/schedule-shift-type/` plus `schedule-shift-types/`
- `lib/graphql/schedule-shift-detail/` et `routes/api/schedule-shift-detail/` plus `schedule-shift-details/`

Les deux findMany renvoient `color`. Le findMany des types renvoie aussi `code` et `label`.

Résolution, sans `$typesGraphql` :

1. hex valide sur le détail
2. sinon hex valide sur le type
3. sinon rien

Spec à côté du fichier, dans la CI, pas dans `test.exclude`.

`ScheduleCatalogRanges.svelte` est la frise vivante, dans la maquette `admin/schedules`. La page charge `GET /api/schedule-shift-types` (les horaires fixture restent locaux, comme la palette au brief [11](./GTA-1963-11-colors-dynamic---palette.md)). La frise et la cellule type passent par `Badge` avec le hex résolu. On retire `TYPE_COLOR`. Le fixture de plages n'a pas de `color` : chaque segment prend la couleur de son type. Liste de types vide : pas de repli sur `danger` / `success` / les autres clés de thème.

---
---
---

## Onglet Plages

Panneau `plages` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Deux blocs :

- les sept types chargés, une pastille `Badge` par code, `title` = `label`, `hex` = `color`
- un exemple local, pas une ligne de base : un détail sans hex reprend le type, un détail `#24591C` garde ce hex même si le type est autre. Les seeds ne créent pas cette surcharge

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- Couleur de l'horaire : [13](./GTA-1963-13-colors-dynamic---schedules.md). Une plage ne reprend pas `Schedule.color`.
- Ancienne page `demo/(page)/color/` : inchangée.
- L'agent ne lance pas `bun run test`.

## Fait — étapes 1 à 6

Étapes 0 à 6 en place. Le seed partagé `cronexia-gta-back/app/prisma/seeds-new/02-recommended/schedule/schedule-shift-types.seed.ts` porte les pastels : `PRES_INTER` `#F3CECE`, `PLAGE_VAR` `#94E694`, `PLAGE_FIXE` `#94C4E6`, `PLAGE_DEJ` / `ARR_AVA` / `DEP_RET` `#CEF3CE`, `HOR_LIBRE` `#CEF0F3`. La base déjà ensemencée garde les anciens hex tant qu'elle n'est pas réensemencée. L'exemple local de l'onglet calcule déjà `#94C4E6` et `#24591C`.

Les détails restent sans `color`. Pas de `graphql.ts`, pas de resolver, pas de service, pas de DTO nested. Aucun écran n'appelle les mutations. `bun run test` n'a pas été lancé. La frise et `/demo/color-dynamic?tab=plages` n'ont pas été ouverts.

### Back

- Type, `cronexia-gta-back/app/src/schedule-shift-types/` : `color` nullable après `label` sur le modèle, l'entité, create, createMany, where, orderBy. `@Matches` `/^#[0-9A-Fa-f]{6}$/` sur create et createMany. Le where est une chaîne optionnelle. `dto/update-schedule-shift-type.input.ts` inchangé, il étend `PartialType`.
- Détail, `cronexia-gta-back/app/src/schedule-shift-details/` : même champ après `timeEnd`. Les champs d'audit déjà sur l'entité et le where restent. L'update hérite du create.

### Résolution

`cronexia-gta-front-v2/app/src/_utility/color/function/resolve-schedule-shift-color.ts` : hex valide sur le détail, sinon hex valide sur le type, sinon `null`. La spec est à côté, sans `$typesGraphql`, absente de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

### GraphQL et API

- Types : `lib/graphql/schedule-shift-type/` et `routes/api/schedule-shift-type/` plus `schedule-shift-types/`. FindMany : `code`, `label`, `color`. FindUnique : un seul de `id` ou `code`. Delete étale `id` et `code`, pas d'argument `where`.
- Create type : `code` et `label` requis, erreurs jointes par `\n`. `color` seulement si la chaîne n'est pas vide.
- Update type : le libellé, plus exactement un identifiant (`id` ou `code`). Identifier par `id` n'écrit pas le code dans `data` : cette route ne renomme pas.
- Détails : `lib/graphql/schedule-shift-detail/` et `routes/api/schedule-shift-detail/` plus `schedule-shift-details/`. FindMany : `timeStart`, `timeEnd`, `eventIfPresenceIsAnomaly`, `eventIfAbsenceIsAnomaly`, `color`. FindUnique et delete : `id` seul.
- Create et update détail : `timeStart` et `timeEnd` requis. `color` optionnel. Les connect `schedule`, `scheduleShiftType`, `eventIfPresence`, `eventIfAbsence` passent tels quels. Les deux booléens d'anomalie sont transmis s'ils sont envoyés. Le create Nest les exige encore (`@IsDefined`) : un create qui les omet est refusé par le back.

### Frise

`ScheduleCatalogRanges.svelte` n'a plus `TYPE_COLOR` ni `getGenericColorAttrs`. Prop `shiftTypes` (`code`, `label`, `color`), défaut `[]`. Chaque segment et la cellule type passent par `resolveScheduleShiftColor(null, type.color)`, avec `hex={null}` quand il n'y a pas de hex. Ligne vierge : rien. Pastilles de comptage et d'anomalie sur le thème. `schedule-ranges-fixture.ts` sans `color`.

`GET /api/schedule-shift-types` dans `admin/schedules` et `_dev/integration/schedules`. Échec : tableau vide. La prop traverse `ScheduleCatalogPage.svelte` puis `ScheduleCatalogForm.svelte`. Les horaires restent en fixture.

### Onglet Plages

`color-dynamic/+page.server.ts` garde palette, cycles et horaires, et ajoute les types : `{ code, label, hex: resolveScheduleShiftColor(null, color) }`. Liste vide ou erreur : « Liste vide ou erreur. », pas de fixture.

`+page.svelte`, panneau `plages` seulement. Une `Badge` par type, `title` = `label`. Exemple local : « sans hex » reprend `#94C4E6`, `#24591C` reste devant `PRES_INTER` `#F3CECE`. Pas de formulaire. Les autres panneaux restent « à venir ».

---
---
---

## Plan

Déjà en place. On n'y retouche pas.

- Colonnes Prisma `color String? @db.VarChar(7)` dans `cronexia-gta-back/app/prisma/schema/schedule-shift-type.prisma` et `cronexia-gta-back/app/prisma/schema/schedule-shift-detail.prisma`. Pas de migration.
- Les trois seeds de détails n'écrivent pas `color` : `cronexia-gta-back/app/prisma/seeds-new/50-dev/schedule/schedule-shift-detail.dev.seed.ts`, `cronexia-gta-back/app/prisma/seeds-new/25-demo/schedule/schedule-shift-detail.demo.seed.ts`, `cronexia-gta-back/app/prisma/seeds-new/26-demo-arte/schedule/schedule-shift-detail.demo.seed.ts`. Ils restent null.
- L'onglet `plages` existe déjà dans `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/demo/(page)/color-dynamic/color-dynamic-tabs.ts`.

Pas de ligne `ColorPalette`. Le code palette n'est qu'un commentaire. Pas de relation nouvelle. Une plage ne reprend pas `Schedule.color`. L'ancienne page `demo/(page)/color/` reste. On n'édite pas le `graphql.ts` généré, les resolvers, les services, les enums `distinct`, ni les DTO nested.

Le hex stocké est le fond clair (`colorConfigFromHex`). La table « Hex des types » ci-dessus (text-emphasis) est remplacée par ces pastels. `PLAGE_DEJ`, `ARR_AVA` et `DEP_RET` partagent `#CEF3CE`.

| Code | Palette | Hex |
| --- | --- | --- |
| `PRES_INTER` | palette-0-00 | `#F3CECE` |
| `PLAGE_VAR` | palette-1-05 | `#94E694` |
| `PLAGE_FIXE` | palette-1-08 | `#94C4E6` |
| `PLAGE_DEJ` | palette-0-05 | `#CEF3CE` |
| `HOR_LIBRE` | palette-0-07 | `#CEF0F3` |
| `ARR_AVA` | palette-0-05 | `#CEF3CE` |
| `DEP_RET` | palette-0-05 | `#CEF3CE` |

Résolution, un seul endroit : hex valide sur le détail, sinon hex valide sur le type, sinon rien. Pas de teinte de thème en repli.

```mermaid
flowchart LR
  prismaType["ScheduleShiftType.color"] --> modelType["ScheduleShiftTypeModel"]
  prismaDetail["ScheduleShiftDetail.color"] --> modelDetail["ScheduleShiftDetailModel"]
  modelType --> list["GET /api/schedule-shift-types"]
  list --> resolve["resolveScheduleShiftColor"]
  modelDetail --> resolve
  resolve --> frieze["Frise et cellule type"]
  resolve --> tab["Onglet Plages"]
```

### 0. Seed partagé des types

`cronexia-gta-back/app/prisma/seeds-new/02-recommended/schedule/schedule-shift-types.seed.ts` : remplacer le hex et le commentaire des sept `create`. Les text-emphasis déjà écrits (`#B81800`, `#1C6C09`, …) partent. Forme déjà utilisée ailleurs : `color: '#F3CECE', // palette-0-00`. Commun aux trois jeux. On ne le recopie pas dans dev, demo, demo-arte. Les détails restent sans `color`.

### 1. Back — scalaire type

Module `cronexia-gta-back/app/src/schedule-shift-types/`. Le service renvoie déjà les lignes Prisma. Pas de changement de service. Même validators que `cronexia-gta-back/app/src/cycles/dto/create-cycle.input.ts` : regex locale `/^#[0-9A-Fa-f]{6}$/`. `dto/update-schedule-shift-type.input.ts` étend déjà `PartialType(CreateScheduleShiftTypeInput)`. On ne l'édite pas.

- `models/schedule-shift-type.model.ts` et `entities/schedule-shift-type.entity.ts` — `color` nullable, juste après `label`.
- `dto/create-schedule-shift-type.input.ts` et `dto/create-many-schedule-shift-types.input.ts` — optionnel, après `label`. S'il est envoyé : `@IsOptional()`, `@IsString()`, `@Matches(/^#[0-9A-Fa-f]{6}$/)`.
- `dto/where-schedule-shift-type.input.ts` — chaîne optionnelle, sans `@Matches`.
- `dto/order-by-schedule-shift-type.input.ts` — `OrderByEnum` optionnel.

### 2. Back — scalaire détail

Module `cronexia-gta-back/app/src/schedule-shift-details/`. Ce modèle Prisma n'a pas de champs d'audit. On n'ajoute que `color`, juste après `timeEnd`. Les champs d'audit déjà présents sur l'entité et le where restent. `dto/update-schedule-shift-detail.input.ts` hérite du create. On ne l'édite pas.

- `models/schedule-shift-detail.model.ts` et `entities/schedule-shift-detail.entity.ts`.
- `dto/create-schedule-shift-detail.input.ts` et `dto/create-many-schedule-shift-details.input.ts` — même `@Matches` local.
- `dto/where-schedule-shift-detail.input.ts` — chaîne optionnelle, sans `@Matches`.
- `dto/order-by-schedule-shift-detail.input.ts` — `OrderByEnum` optionnel.

### 3. Front — une fonction pure, dans la CI

À côté des helpers cycle et horaire :

- `cronexia-gta-front-v2/app/src/_utility/color/function/resolve-schedule-shift-color.ts`
- `cronexia-gta-front-v2/app/src/_utility/color/function/resolve-schedule-shift-color.spec.ts`

Réutiliser `isHexColor` et `normalizeHexColor` de `color-from-hex.ts`. Pas de constante de repli. Pas d'import de `$typesGraphql`.

`resolveScheduleShiftColor(detailColor, typeColor)` renvoie une chaîne ou `null`.

- hex valide sur le détail, y compris `#24591C` alors que le type est autre : on le renvoie, normalisé
- détail `null`, `undefined`, vide ou invalide, type valide : le type
- les deux absents ou invalides : `null`

La spec couvre ces cas. Sans `vi.mock`, sans copie d'enum. On ne l'ajoute pas à `test.exclude` de `cronexia-gta-front-v2/app/vite.config.ts`. L'agent ne lance pas `bun run test` : demander un passage local de cette spec.

### 4. Front — dossiers GraphQL et API

Il n'existe aucun dossier aujourd'hui. Les créer dans `cronexia-gta-front-v2`, sur le modèle vivant `app/src/lib/graphql/absence-right` et `app/src/routes/api/absence-right` plus `app/src/routes/api/absence-rights`. Pas de dossier `docs` back. Scalaires du modèle seulement : pas de champs d'audit, pas de relations imbriquées, pas d'`id` ajouté au modèle. Aucun écran n'appelle les mutations.

#### 4a. GraphQL types

Opérations `scheduleShiftTypes`, `scheduleShiftType`, `createScheduleShiftType`, `updateScheduleShiftType`, `deleteScheduleShiftType`.

- `cronexia-gta-front-v2/app/src/lib/graphql/schedule-shift-type/queries/scheduleShiftTypes.ts` et `scheduleShiftType.ts`
- `cronexia-gta-front-v2/app/src/lib/graphql/schedule-shift-type/mutations/createScheduleShiftType.ts`, `updateScheduleShiftType.ts`, `deleteScheduleShiftType.ts`

Le findMany sélectionne `code`, `label`, `color`. findUnique : un seul argument, `id` ou `code`.

#### 4b. API types

- `cronexia-gta-front-v2/app/src/routes/api/schedule-shift-types/+server.ts` (findMany)
- `cronexia-gta-front-v2/app/src/routes/api/schedule-shift-type/+server.ts`, `create/+server.ts`, `update/+server.ts`, `delete/+server.ts`

Create et update : scalaires requis (`code`, `label`) dans un tableau d'erreurs joint, puis le corps en variables GraphQL. `color` reste optionnel.

#### 4c. GraphQL détails

Opérations `scheduleShiftDetails`, `scheduleShiftDetail`, `createScheduleShiftDetail`, `updateScheduleShiftDetail`, `deleteScheduleShiftDetail`.

- `cronexia-gta-front-v2/app/src/lib/graphql/schedule-shift-detail/queries/scheduleShiftDetails.ts` et `scheduleShiftDetail.ts`
- `cronexia-gta-front-v2/app/src/lib/graphql/schedule-shift-detail/mutations/createScheduleShiftDetail.ts`, `updateScheduleShiftDetail.ts`, `deleteScheduleShiftDetail.ts`

Le findMany sélectionne `timeStart`, `timeEnd`, `eventIfPresenceIsAnomaly`, `eventIfAbsenceIsAnomaly`, `color`. findUnique : `id` seul.

#### 4d. API détails

- `cronexia-gta-front-v2/app/src/routes/api/schedule-shift-details/+server.ts` (findMany)
- `cronexia-gta-front-v2/app/src/routes/api/schedule-shift-detail/+server.ts`, `create/+server.ts`, `update/+server.ts`, `delete/+server.ts`

Create et update : scalaires requis (`timeStart`, `timeEnd`) dans un tableau d'erreurs joint, puis le corps en variables GraphQL. `color` reste optionnel. Les `connect` éventuels sont transmis tels quels.

### 5. Frise de la maquette

`cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule-catalog/ScheduleCatalogRanges.svelte` retire `TYPE_COLOR` et `getGenericColorAttrs`. Le fixture `schedule-ranges-fixture.ts` ne gagne pas de `color` : chaque segment prend la couleur de son type via `resolveScheduleShiftColor(null, type.color)`.

Prop optionnelle `shiftTypes`, défaut `[]`. Chaque entrée porte `code`, `label` et `color`. Liste vide ou code inconnu : `null`, pas de `danger` / `success` / autre clé de thème.

- Cellule type : `Badge` `size="S"`, contenu = code, `hex` = hex résolu ou `null` (passé explicitement, pour ne pas retomber sur `primary`). Libellé fixture à côté. Ligne vierge : rien, comme aujourd'hui.
- Segment : le bouton reste la cible de clic et le contour de sélection. Le remplissage et le libellé court passent sur un `Badge` qui occupe le créneau, même `hex`. Les pastilles de comptage et d'anomalie restent sur les couleurs du thème.

Chargement `GET /api/schedule-shift-types` dans les deux pages qui montent la maquette. Les horaires restent en fixture.

- `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/schedules/+page.server.ts` et `+page.svelte`
- `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/integration/schedules/+page.server.ts` et `+page.svelte`

La prop traverse `ScheduleCatalogPage.svelte` puis `ScheduleCatalogForm.svelte`. Échec d'API : tableau vide, la frise reste sans teinte.

### 6. Onglet Plages

`cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/demo/(page)/color-dynamic/+page.server.ts` garde palette, cycles et horaires, et appelle aussi `GET /api/schedule-shift-types`. Chaque ligne devient `{ code, label, hex: resolveScheduleShiftColor(null, color) }`. Échec ou liste vide : le dire, pas de fixture.

`+page.svelte` : le panneau `plages` seulement. Les autres panneaux restent « à venir ». Pas de formulaire.

- Sept types : une `Badge` par code, `title` = `label`, `hex` = couleur résolue.
- Exemple local, pas une ligne de base. Deux pastilles calculées dans la page : un détail sans hex reprend `PLAGE_FIXE` (`#94C4E6`), un détail `#24591C` garde ce hex devant `PRES_INTER` (`#F3CECE`). Les seeds ne créent pas cette surcharge.

Après coup, ouvrir `/demo/color-dynamic?tab=plages` et la frise d'un horaire dans `/admin/schedules` : pastilles des codes, exemple de surcharge, segments sans repli de thème si l'API est vide, autres onglets inchangés. Demander un passage local de `resolve-schedule-shift-color.spec.ts`. L'agent ne lance pas `bun run test`.

---
---
---

## Résumé

Étapes 0 à 6 faites. Le hex stocké est le fond clair (`colorConfigFromHex`). Un hex sombre donne un libellé blanc : c'était le cas des anciens text-emphasis, pas un oubli de `Badge`. Les pastels donnent un libellé foncé, comme les cycles et les horaires.

- Seed partagé `schedule-shift-types.seed.ts` : `PRES_INTER` `#F3CECE`, `PLAGE_VAR` `#94E694`, `PLAGE_FIXE` `#94C4E6`, `PLAGE_DEJ` / `ARR_AVA` / `DEP_RET` `#CEF3CE`, `HOR_LIBRE` `#CEF0F3`. Détails sans `color`. Réensemencer pour remplacer les hex déjà en base.
- Back : `color` optionnel après `label` (type) et après `timeEnd` (détail). `@Matches` sur create et createMany. Updates hérités, non édités.
- `resolveScheduleShiftColor` : détail valide, sinon type valide, sinon `null`. Spec hors `test.exclude`, pas lancée.
- GraphQL et API pour les types et les détails. Aucun écran n'appelle les mutations.
- Frise `/admin/schedules` et `/_dev/integration/schedules` : `Badge` avec le hex du type. Pas de repli de thème.
- Onglet `/demo/color-dynamic?tab=plages` : une `Badge` par type, plus l'exemple local (`#94C4E6` repris, `#24591C` gardé).
