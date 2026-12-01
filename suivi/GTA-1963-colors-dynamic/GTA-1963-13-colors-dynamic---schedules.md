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
