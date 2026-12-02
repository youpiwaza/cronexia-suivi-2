# Couleurs dynamiques — events

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonne : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Seeds : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md), [04](./GTA-1963-04-colors-dynamic---seeds-dev.md), [05](./GTA-1963-05-colors-dynamic---seeds-demo.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md). Sélecteur : [11](./GTA-1963-11-colors-dynamic---palette.md).

`Event.color` seulement. Les absences sont `Event.type`, pas une autre table. Pas de colonne sur `EventByDay` ni `EventRangeOnResource`. Pas de ligne `ColorPalette`.

Le formulaire a déjà le sélecteur. Vide signifie « couleur du type et des flags ». Le seed, lui, écrit le hex d'aujourd'hui, pour que l'écran ne dépende plus de la const.

---
---
---

## Hex

Priorité à l'écriture du seed : couleur propre, sinon catégorie, sinon défaut. Texte saturé du bloc `light`, pas le fond pastel. Les textes propres sont tous distincts.

Catégorie. Le dernier flag qui s'applique gagne, comme `resolveEventColorCategory` : type, puis télétravail, puis astreinte, puis déplacement.

| Catégorie | Hex | Source |
| --- | --- | --- |
| `absence`, et le défaut | `#073A61` | `--cronexia-primary-text-emphasis` |
| `neutral`, `remoteWork` | `#005585` | `--cronexia-info-text-emphasis` |
| `presence` | `#1C6C09` | `--cronexia-success-text-emphasis` |
| `onCallDuty` | `#B81800` | `--cronexia-danger-text-emphasis` |
| `travelling` | `#BC3803` | `--cronexia-warning-text-emphasis` |

Couleur propre, `textCss` du bloc `light` :

| Code | Hex | Code | Hex |
| --- | --- | --- | --- |
| `CP` | `#052E8A` | `MAL` | `#125445` |
| `RTT` | `#5A0F7A` | `MAT` | `#145250` |
| `JF` | `#8A6D00` | `DEJ` | `#433623` |
| `TT` | `#0A4A5C` | `RC` | `#525412` |
| `AAP` | `#44570F` | `MTH` | `#194D22` |
| `AN` | `#2D3339` | `AJT` | `#165214` |
| `ATT` | `#245412` | `CDEM` | `#570F31` |
| `CMAR` | `#570F44` | `CNAI` | `#521452` |
| `CPA` | `#570F20` | `CSB` | `#161254` |
| `CSS` | `#271452` | `DEL` | `#335412` |
| `ENFM` | `#145237` | `GREVE` | `#462D20` |
| `ABSCREDH` | `#21452D` | `ABSCREDJ` | `#342145` |

Ces entrées `custom` ne sont qu'un token. On écrit le hex du token, pas la catégorie.

| Code | Hex | Token |
| --- | --- | --- |
| `AINJ`, `PNA`, `ADEC` | `#B81800` | `danger` |
| `VMED` | `#BC3803` | `warning` |
| `HS`, `PDEC` | `#1C6C09` | `success` |

Sans entrée propre, la catégorie. Trois cas où le flag change le type :

- `AST` — `Neutral` et astreinte → `#B81800`
- `DEP` — `Absence` et déplacement → `#BC3803`
- `PN` — `Presence` → `#1C6C09`
- `PAN_JOU` — `Neutral` → `#005585`
- `RET` — `Absence`, pas de custom → `#073A61`

---
---
---

## Seeds

`02-recommended/event/events.seed.ts` : le hex sur chaque `create`. `events-seed-catalog-rows.ts` ne porte pas les champs métier. `ABSCREDH` et `ABSCREDJ` n'y sont pas.

`50-dev/event/events-extra.dev.seed.ts` : `ABSCREDH` `#21452D`, `ABSCREDJ` `#342145`, `PAN_JOU` `#005585`.

`25-demo/event/events.demo.seed.ts` : `RET` `#073A61`. Pas d'event en plus dans demo-arte.

`events-aggregation` : pas de colonne.

---
---
---

## Back

Module déjà en place : `app/src/events/`. `color` nullable après `rightsReference`, avant les relations.

Modèle, entité, create, createMany, where, orderBy. Optionnel. `@Matches` `#` + 6 hex s'il est envoyé. L'update hérite du create.

---
---
---

## Front

`color` dans `lib/graphql/events/queries/eventsAdmin.ts`, et dans create / update (`api/event/create`, `api/event/update`). Le formulaire enregistre le hex du sélecteur. Champ vide → `null`.

Même champ sur les sélections qui affichent une pastille d'event (absences, planning, déclarations, calendrier). L'instance n'a pas de couleur : c'est celle de l'`Event`.

Résolution, sans `$typesGraphql`. Chaînes `Absence`, `Neutral`, `Presence`.

1. `color` valide
2. sinon la catégorie, dernier flag gagnant
3. sinon `#073A61`

Spec à côté du fichier, dans la CI.

`Event.svelte` et `EventCodeLabel.svelte` affichent un `Badge` avec ce hex. L'icône de statut workflow reste à côté. Elle n'est pas la couleur de l'event. Brief [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md).

Même hex à la place de `resolveEventColorConfig` / `getEventColorAttrs` / `colorsEvents` :

- `PlanningPalettePill.svelte`
- `CollectiveScheduleGrid.svelte`
- `planning/collective/_functions/utility.ts`
- `calendrier-annuel/index-calendar-events-by-date.ts`
- `calendrier-annuel/render-hour-absences.ts`
- `CalendarDayCell.svelte` — la bande d'astreinte sans event utilise `#B81800`
- `DeclarationDayCell.svelte`
- `DayCellAbsenceContent.svelte`
- `anomaly/transform-events.ts`
- `mini-calendar-day-absences.helpers.ts`
- `AiPathEventList.svelte`
- `MenuNotificationPanel.svelte` — événement du catalogue : hex résolu. Hors catalogue : fond neutre de thème, inchangé.

Un appelant qui n'a que le code doit recevoir l'event déjà chargé, avec `color`. Il ne relit pas `colorsEvents.custom`.

L'aperçu du formulaire, sélecteur vide, passe par cette résolution.

---
---
---

## Onglet Events

Panneau `events` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

`GET /api/event/admin`. Une pastille par event : `code`, `title` = `labelShort`, `hex` résolu. Le `type` à côté. Liste vide ou erreur : le dire.

Pas de formulaire d'édition. L'édition reste `admin/events`.

---
---
---

## Hors de ce brief

- `colors-events.const.ts` et l'ancienne page `demo/(page)/color/` restent. Les pages vivantes n'y lisent plus la couleur.
- Statuts de workflow : brief [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md).
- L'agent ne lance pas `bun run test`.

---
---
---

## Implémenté

Un seul `Event.color` en base (`String?`, `#` + 6 hex). Pas de paire clair/sombre, pas de ligne `ColorPalette`. `colorConfigFromHex` prend ce hex pour le fond clair et en dérive liseré, texte et le trio sombre.

Résolution : hex valide, sinon type puis télétravail puis astreinte puis déplacement, sinon `#073A61`. Les pages vivantes (admin, planning, calendrier, déclarations, anomalies, mini-calendrier, notifications, widget planning) peignent avec l'event chargé. `colors-events.const.ts` n'est plus la source.

Les tableaux ci-dessus sont le premier jet (texte saturé). Le seed écrit maintenant l'ancien fond pastel, sinon le fond subtle du thème clair : `CP` `#8FB8FF`, `JF` `#FFE066`, danger `#FFE0DB`, succès `#D9FBD0`, warning `#FFEFCA`. `ABSCREDH` `#C1E1CC`, `ABSCREDJ` `#D2C1E1`, `PAN_JOU` `#C7EBFF`, `RET` `#E1EFF9`. Calendrier : `JFC` et `RENTREE` `#E1EFF9`, `JFNC` `#C7EBFF`.

`createMany` ne met pas à jour les lignes déjà seedées. Une base existante garde l'ancien hex tant qu'on ne réapplique pas cette carte.
