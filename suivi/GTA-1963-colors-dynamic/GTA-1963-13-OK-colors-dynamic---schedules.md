# Couleurs dynamiques — horaires

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonne : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Seeds : [04](./GTA-1963-04-colors-dynamic---seeds-dev.md), [05](./GTA-1963-05-colors-dynamic---seeds-demo.md), [06](./GTA-1963-06-colors-dynamic---seeds-demo-arte.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

`Schedule.color` seulement. Pas de ligne `ColorPalette`. Pas de couleur sur `ScheduleOverLoadForResource`. Les détails de plage restent null : brief [14](./GTA-1963-14-colors-dynamic---plages-horaires.md).

---
---
---

## Hex

Un hex par ligne. Texte, fond, contour et thème sombre viennent de `colorConfigFromHex` (`cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`). On ne stocke pas le fond pastel.

Catégorie, selon `type`. Le `default` est `work`.

| Catégorie | Hex | Source |
| --- | --- | --- |
| `work` et défaut | `#24591C` | `REFERENCE_SCHEDULE.green.textCss` |
| `rest` | `#3A4556` | `REFERENCE_SCHEDULE.rest.textCss` |
| `remote` | `#005585` | `--cronexia-info-text-emphasis` en thème clair (`theme.css`). `colors.info.subtle` n'est qu'un token |

Couleur propre, jeu demo seulement. Le texte de `violet` et `violetSoft` est le même (`#2B368F`), celui de `blue` et `blueSoft` aussi (`#1F4E96`). On stocke le contour, sinon les deux paires se confondent.

| Code | Hex | Source |
| --- | --- | --- |
| `HVAR8HP` | `#5A6BD8` | `REFERENCE_SCHEDULE.violet.borderCss` |
| `HVAR7HP` | `#9AA6E6` | `REFERENCE_SCHEDULE.violetSoft.borderCss` |
| `HVAR8HT` | `#3C7BD0` | `REFERENCE_SCHEDULE.blue.borderCss` |
| `HVAR7HT` | `#93B9E8` | `REFERENCE_SCHEDULE.blueSoft.borderCss` |

Le `type` de ces quatre lignes reste `work`. On ne les repeint pas en `#24591C`.

---
---
---

## Seeds

| Jeu | Fichier | Écriture |
| --- | --- | --- |
| dev | `50-dev/schedule/schedules.dev.seed.ts` | `work` → `#24591C` (`FIX_PM_8H`, `FIX_NU_8H`, `FIX_AM_8H`, `VAR_7H`, `FIX7H_1`, `FIX7H_2`). `REPOS` → `#3A4556`. `HVAR7HR` → `#005585`. Aucun custom |
| demo | `25-demo/schedule/schedules.demo.seed.ts` | les quatre custom ci-dessus. `REPOS` → `#3A4556`. `HJOUR`, `HFIX7HT` → `#24591C`. Le suffixe `HT` ne change pas le type |
| demo-arte | `26-demo-arte/schedule/schedules.demo.seed.ts` | pas de custom. `REPOS` → `#3A4556`. `HVAR8H`, `HVAR7H`, `HJOUR`, `HFIX7HT` → `#24591C`. Ne pas copier les violets et bleus demo sur `HVAR8H` / `HVAR7H` |

`schedule-shift-detail.*.seed.ts` : `color` reste null.

---
---
---

## Back

Module déjà en place : `app/src/schedules/`. Ajouter le scalaire après `userGroup`.

- `models/schedule.model.ts`
- `entities/schedule.entity.ts`
- `dto/create-schedule.input.ts` et `create-many-schedules.input.ts` — optionnel, `@Matches` `#` + 6 hex s'il est envoyé
- `where-schedule.input.ts` et `order-by-schedule.input.ts`

`UpdateScheduleInput` hérite du create. Pas de relation nouvelle.

---
---
---

## Front

Ajouter `color` à `lib/graphql/schedules/queries/schedules.ts` et `schedule.ts`. À l'exécution, l'ajouter aux sélections qui nourrissent un horaire affiché (planning, déclarations, calendrier annuel). Une sélection qui ne fait que calculer des heures n'en a pas besoin.

Résolution, sans importer `$typesGraphql` :

1. `color` valide
2. sinon la catégorie du `type` (`work`, `remote`, `rest`)
3. sinon `#24591C`

Spec à côté du fichier, dans la CI, pas dans `test.exclude`.

`Schedule.svelte` affiche un `Badge` : contenu `code` ou `labelShort`, `title` = `labelLong`, `hex` = hex résolu. Le grab et la casse restent autour du badge. Pas une copie du CSS de couleur.

Même hex pour les appelants vivants qui passent aujourd'hui par `resolveScheduleColorConfig` ou `getScheduleColorAttrs` :

- `CollectiveScheduleGrid.svelte`
- `PlanningScheduleModal.svelte`
- `planning/collective/_functions/utility.ts`
- `calendrier-annuel/planning-data-to-events.ts`
- `CalendarDayScheduleCard.svelte`
- `DeclarationDayCell.svelte`
- `MonthDayCompactCell.svelte`
- `ScheduleChangeRequestModal.svelte`

`ScheduleCodeCell.svelte` est marqué deprecated. On n'y touche pas.

`ScheduleCatalogChip.svelte` enveloppe `Schedule`. Elle passe le hex résolu à `Badge`. La maquette `schedule-catalog/` reste en fixture : on ne charge pas les horaires depuis le back. Le sélecteur de pastilles reste le brief [11](./GTA-1963-11-colors-dynamic---palette.md).

Les cases du catalogue de cycles peignent la couleur de l'horaire. Même hex, toujours en fixture :

- `CycleCatalogDetail.svelte`
- `CycleCatalogPreview.svelte`
- `CycleCatalogTable.svelte`

---
---
---

## Onglet Horaires

Panneau `horaires` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

`GET /api/schedules`. Une pastille par horaire : `code`, `title` = `labelShort`, `hex` résolu. Montrer le `type` à côté, pour distinguer un `work` vert d'un custom. Liste vide ou erreur : le dire, pas la maquette à la place.

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- `colors-schedules.const.ts` et l'ancienne page `demo/(page)/color/` restent. Les pages vivantes n'y lisent plus la couleur.
- Maquette `admin/schedules/` et `schedule-catalog/` : horaires fixture. Le sélecteur de pastilles est déjà branché par le brief [11](./GTA-1963-11-colors-dynamic---palette.md). On ne charge pas les horaires depuis le back.
- Surcharge d'horaire sur une ressource : pas de colonne. L'affichage reprend `Schedule.color`.
- Plages : brief [14](./GTA-1963-14-colors-dynamic---plages-horaires.md).
- L'agent ne lance pas `bun run test`.

---
---
---

## Plan

Déjà en place. On n'y retouche pas.

- Colonne Prisma `color String? @db.VarChar(7)` dans `cronexia-gta-back/app/prisma/schema/schedule.prisma`. Pas de migration.
- Les hex du brief sont déjà sur chaque `create` de `cronexia-gta-back/app/prisma/seeds-new/50-dev/schedule/schedules.dev.seed.ts`, `cronexia-gta-back/app/prisma/seeds-new/25-demo/schedule/schedules.demo.seed.ts` et `cronexia-gta-back/app/prisma/seeds-new/26-demo-arte/schedule/schedules.demo.seed.ts`. Les quatre custom demo restent `work`. Les seeds `schedule-shift-detail` ne posent pas `color`.
- L'onglet `horaires` existe déjà dans `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/demo/(page)/color-dynamic/color-dynamic-tabs.ts`.

`ScheduleInstanceModel` (`cronexia-gta-back/app/src/resources/models/schedule-instance.model.ts`) étend `PartialType(ScheduleModel)`. Le scalaire sur le modèle suffit pour les instances. Le constructeur étale l'horaire Prisma, donc seuls les champs présents dans le `select` arrivent au front.

Restent en place : `colors-schedules.const.ts`, l'ancienne page `demo/(page)/color/`, `ScheduleCodeCell.svelte` (deprecated), `ScheduleDistinctEnum`, le `graphql.ts` généré, les colonnes de surcharge, les couleurs de plage (brief 14). `resolveScheduleColorConfig` reste pour la cellule deprecated et l'ancienne page. Les appelants vivants passent par `resolveScheduleColor`.

```mermaid
flowchart LR
  prisma["Schedule.color nullable"] --> model["ScheduleModel"]
  prisma --> entity["ScheduleEntity"]
  model --> list["GET /api/schedules"]
  model --> instance["Instance horaire"]
  list --> resolve["resolveScheduleColor"]
  instance --> resolve
  resolve --> badge["Badge Schedule.svelte"]
  resolve --> screens["Planning, declarations, calendrier"]
  resolve --> tab["Onglet Horaires"]
```

### 1. Back — scalaire optionnel

Module `cronexia-gta-back/app/src/schedules/`. Le service renvoie déjà les lignes Prisma. Pas de changement de service. Pas de relation nouvelle. `dto/update-schedule.input.ts` étend déjà `PartialType(CreateScheduleInput)`. On ne l'édite pas.

Même validators que `cronexia-gta-back/app/src/cycles/dto/create-cycle.input.ts` : regex locale `/^#[0-9A-Fa-f]{6}$/`, juste après `userGroup`.

#### 1a. Modèle et entité

- `models/schedule.model.ts` — `color` nullable, juste après `userGroup`.
- `entities/schedule.entity.ts` — même place.

#### 1b. Inputs

- `dto/create-schedule.input.ts` et `dto/create-many-schedules.input.ts` — optionnel, après `userGroup`. S'il est envoyé : `@IsOptional()`, `@IsString()`, `@Matches(/^#[0-9A-Fa-f]{6}$/)`.
- `dto/where-schedule.input.ts` — chaîne optionnelle, sans `@Matches`.
- `dto/order-by-schedule.input.ts` — `OrderByEnum` optionnel.

On ne touche pas à `ScheduleDistinctEnum`, aux DTO nested, ni au resolver.

### 2. Selects Prisma qui construisent un horaire affiché

Sans `color: true`, le champ GraphQL reste null sur le planning et le calendrier.

- `cronexia-gta-back/app/src/resources/functions/cycles/resources-cycle-on-resource-by-period-query.ts` — `schedule.select`, à côté de `type`.
- `cronexia-gta-back/app/src/resources/functions/service/get-overloaded-schedules-for-resources-and-period.ts` — `select` de l'horaire de remplacement. La surcharge n'a pas de couleur propre : l'affichage reprend `color` de cet horaire.

Les `select` imbriqués `scheduleShiftDetails.schedule` restent sans `color` : calcul d'heures, pas une pastille.

### 3. Front — une fonction pure, dans la CI

À côté du helper cycle :

- `cronexia-gta-front-v2/app/src/_utility/color/function/resolve-schedule-color.ts`
- `cronexia-gta-front-v2/app/src/_utility/color/function/resolve-schedule-color.spec.ts`

Les trois constantes n'existent que là. Pas d'import de `REFERENCE_SCHEDULE`. Réutiliser `isHexColor` et `normalizeHexColor` de `color-from-hex.ts`.

- `work` et défaut : `#24591C`
- `rest` : `#3A4556`
- `remote` : `#005585`

`type` est une chaîne, comparée à `work`, `remote` et `rest` sans tenir compte de la casse. Hex valide après normalisation : on le renvoie, y compris un `work` dont le hex stocké est un contour custom. `null`, `undefined`, chaîne vide, hex invalide : la catégorie du `type`, sinon `#24591C`.

La spec couvre ces cas. Sans `$typesGraphql`, sans `vi.mock`, sans copie d'enum. On ne l'ajoute pas à `test.exclude` de `cronexia-gta-front-v2/app/vite.config.ts`. L'agent ne lance pas `bun run test` : demander un passage local de cette spec.

### 4. Sélections GraphQL qui peignent un horaire

`color` après `userGroup` quand le bloc liste déjà les scalaires, à côté de `type` sur les blocs courts. On n'édite pas le `graphql.ts` généré. Les sélections qui ne font qu'identifier un horaire ou calculer des heures restent telles quelles : `schedule { code }` des mutations ressource, les requêtes de surcharge de pointage théorique, l'horaire imbriqué des plages.

#### 4a. Requêtes catalogue

`cronexia-gta-front-v2/app/src/lib/graphql/schedules/queries/schedules.ts` et `schedule.ts`. `cronexia-gta-front-v2/app/src/routes/api/schedules/+server.ts` sert déjà `schedulesQuery`.

#### 4b. Instances et déclarations

- `cronexia-gta-front-v2/app/src/lib/graphql/schedules/queries/resourcesSchedulesInstancesByPeriod.ts` — planning et calendrier annuel.
- Les payloads jour omettent aussi `type` aujourd'hui. Ajouter `color` et `type` sur le bloc `schedule` de `cronexia-gta-front-v2/app/src/lib/graphql/resources/queries/resourcesDeclarationDailyGroupedByResourceByDate.ts` et `resourcesDeclarationHourlyGroupedByResourceByDate.ts`.

### 5. `Schedule.svelte` affiche un Badge

`cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule/Schedule.svelte`. Le tooltip, le wrapper `span` ou `button`, le curseur grab sur `button` et la casse restent autour du badge : majuscules pour `code`, casse d'origine pour `label`. Le wrapper ne recopie pas le CSS de couleur.

Dedans, `Badge` : contenu `code` ou `labelShort`, `title` = `labelLong`, `hex` = `resolveScheduleColor(schedule.color, schedule.type)`.

`cronexia-gta-front-v2/app/src/routes/functions/cronexia/schedule/to-schedule-display-model.ts` recopie un `color` optionnel sur une intersection locale (`ScheduleModel & { color?: string | null }`), pour compiler avant le prochain codegen. Pas de spec de composant Svelte.

### 6. Appelants vivants — le même hex

Chacun quitte `resolveScheduleColorConfig` et `getScheduleColorAttrs`. Le rendu reste `colorConfigFromHex`, puis `getColorBg`, `getColorText`, `getColorBorder` ou `getColorPresentation`. On passe le `color` stocké et le `type`. Si le `type` manque, le repli actuel reste : `isReposDay` ou le code `REPOS` donne `rest`, pour qu'un jour de repos ne passe pas au vert avant l'arrivée du `type`.

#### 6a. Planning collectif

- `cronexia-gta-front-v2/app/src/routes/functions/cronexia/planning/collective/collective-schedule.data.ts` — `color` optionnel sur le `ColorSource` horaire. Les fixtures qui l'omettent restent valides.
- `planning-data.mapper.ts` et `CollectiveScheduleGrid.svelte` (`pillColors`).
- `planning/collective/_functions/utility.ts`.

#### 6b. Calendrier annuel

- `cronexia-gta-front-v2/app/src/routes/functions/cronexia/calendrier-annuel/planning-data-to-events.ts`.
- `calendar-day-schedule.ts` transporte `color`. Mettre à jour le `toEqual` de `calendar-day-schedule.test.ts`. Ce fichier n'importe pas `$typesGraphql`, il reste dans la CI.
- `CalendarDayScheduleCard.svelte` utilise le hex résolu. Un `remote` n'est plus forcé en `work`.

#### 6c. Déclarations

- `DeclarationDayCell.svelte`
- `MonthDayCompactCell.svelte`

#### 6d. Modales

- `PlanningScheduleModal.svelte` — `color` et `type` de la ligne sélectionnée.
- `ScheduleChangeRequestModal.svelte` — le même payload `GET /api/schedules` qui fournit déjà les types. Ajouter une map code → couleur à côté de `parseScheduleTypesByCodeFromApiResponse` dans `cronexia-gta-front-v2/app/src/routes/functions/cronexia/workflow/workflow-schedule-overload-create.helpers.ts`. Pas de spec nouvelle dans ce fichier : il importe `$typesGraphql`.

### 7. Maquettes, même hex, pas d'API

Les lignes fixture ne sont pas réécrites et ne viennent pas du back. Un hex fixture valide gagne sur la catégorie : les pastels actuels restent sur la maquette. Les écrans vivants utilisent le hex du seed. Le hex stocké est `item.color.background`, celui qu'écrit le sélecteur du brief 11. Le kind se mappe vers `work`, `remote`, `rest` (`WORK`, `REMOTE_WORK`, `REST`). Horaire inconnu : pas de teinte en ligne. Puce sans horaire : `rest`, le neutre actuel.

Un helper dans `cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule-catalog/schedule-catalog-view.ts`. Ce fichier n'importe pas `$typesGraphql`. La puce et les cases de cycle partagent ce hex.

En tête du `<script lang="ts">` des deux pages d'intégration, ajouter exactement :

```ts
// TODO: When frontend is done, update the demo page related tab
```

#### 7a. Puce horaire

- `ScheduleCatalogChip.svelte` cesse de peindre son trio. Elle enveloppe toujours `Schedule` et passe le hex résolu au `Badge`.
- Le helper ci-dessus.
- `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/integration/schedules/+page.svelte` — le commentaire TODO. La page reste en fixture.

#### 7b. Cases du catalogue de cycles

Les cases gardent `colorConfigFromHex` puis `getColorInlineStyle`. Le hex vient du helper, plus de `color.background` brut.

- `CycleCatalogDetail.svelte`
- `CycleCatalogPreview.svelte`
- `CycleCatalogTable.svelte`
- `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/integration/cycles/+page.svelte` — le même commentaire TODO. La page reste en fixture.

### 8. Onglet Horaires

Même forme que le panneau cycles.

`cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/demo/(page)/color-dynamic/+page.server.ts` : garder le chargement palette et cycles, et appeler aussi `GET /api/schedules`. Chaque ligne devient `{ code, labelShort, type, hex: resolveScheduleColor(color, type) }`. Échec ou liste vide : le dire, pas de fixture.

`+page.svelte` : le panneau `horaires` seulement. Une `Badge` par horaire, contenu `code`, `title` = `labelShort`, `hex` = couleur résolue, avec le `type` à côté pour distinguer un `work` vert d'un custom. Les autres panneaux restent « à venir ». Pas de formulaire d'édition.

Après coup, ouvrir `/demo/color-dynamic?tab=horaires` : les pastilles montrent les codes, le type est à côté, l'échec d'API montre le texte de liste vide ou d'erreur, les autres onglets sont inchangés. Demander un passage local de `resolve-schedule-color.spec.ts` et de l'attente calendrier mise à jour. L'agent ne lance pas `bun run test`.
