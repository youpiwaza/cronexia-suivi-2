# Couleurs dynamiques — seeds partagés

Brief d'exécution des couleurs communes à dev, demo et demo-arte. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Schéma : [GTA-1963-02](./GTA-1963-02-colors-dynamic---database-adjusts.md).

Pas de Nest, pas de GraphQL, pas de front. Pas de migration, pas de génération du client Prisma, pas de lancement des seeds : le reset complet de la stack se fait à la main. Les jeux `50-dev`, `25-demo` et `26-demo-arte` ne sont pas ici : [04](./GTA-1963-04-colors-dynamic---seeds-dev.md), [05](./GTA-1963-05-colors-dynamic---seeds-demo.md), [06](./GTA-1963-06-colors-dynamic---seeds-demo-arte.md).

Un hex propre est un littéral déjà présent dans le front, ou le `background` d'une pastille de `colorPalette()`.

Sans couleur propre, la ligne reprend le défaut de son contexte : la catégorie quand la palette en a une, sinon la clé `default` de cette palette. On ne laisse pas `color` null pour dire « plus tard ».

Si ce défaut n'est qu'un token de thème (`var(--…)`, `colors.*.subtle`), le brief du contexte fixe le hex qui le représente. Ce seed l'écrit. Il n'invente pas la teinte.

Quand une const porte texte, fond et contour, le hex retenu est le plus saturé du bloc `light` (souvent `textCss` ou `borderCss`), pas le fond pastel.

---
---
---

## ColorPalette — pastilles du sélecteur

Nouveau seed dans `cronexia-gta-back/app/prisma/seeds-new/01-required/`, appelé depuis `01-required/_required.orchestrator.ts`.

Source : `colorPalette()` dans cronexia-gta-front-v2\app\src\_utility\color\function\color-from-hex.ts. 13 teintes × 3 rangs, plus 3 gris, soit 42 lignes.

- `isPalette` true
- `color` = `background`, le hex que le clic écrit aujourd'hui (`InputColorPalette` fait `pick(color.background)`)
- `name` et `code` uniques et stables
- `labelShort` : le hex, affiché en title
- `labelLong` : rang et teinte, note dev

Le `code` se trie en ordre croissant et reconstruit la grille actuelle de `colorPalette()` : 3 rangs, 13 teintes puis le gris du rang. Format `palette-{rang}-{colonne}`, rang `0` à `2`, colonne `00` à `13` (`palette-0-00` … `palette-2-13`). L'ordre des teintes est celui de `PALETTE_HUES`, le gris est la dernière colonne de chaque rang. Le [brief 11](./GTA-1963-11-colors-dynamic---palette.md) affiche les lignes dans cet ordre.

Ces lignes ne sont pas recopiées dans dev, demo ou demo-arte.

---
---
---

## ColorPalette — configs

Même seed required, `isPalette` false. Le `code` est la clé de lecture (valeur d'enum ou clé de const). S'il entrait en collision avec une autre famille, un code lisible unique suffit, documenté dans `labelLong`. Pas de filtre par préfixe.

Chaque clé a une ligne. Couleur propre si la const en a une, sinon le `default` de cette palette.

| Famille | Source front | Brief |
| --- | --- | --- |
| Statuts `WorkflowStateEnum` | `colors-workflow-status.const.ts`, bloc `state` | [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) |
| Debug encore affichés : `notApplicable`, `pendingLowerLevel`, `cancellationRequested` | même const, `stateDebugAdditional` | [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) |
| Types `WorkflowTypeEnum` | `colorsWorkflow.type` dans `color-config.ts` | [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md). Chaque type a déjà sa couleur (`info` ou `warning`). Le brief 17 donne le hex du token |
| Journée `AM`, `Day`, `PM` | `colors-day-type.const.ts`. Hors de ces trois clés : `default` | [21](./GTA-1963-21-colors-dynamic---types-de-journee.md) |
| Types de champs | `colors-field-type.const.ts`, une ligne par valeur d'enum. Hors `custom` : `default` | [20](./GTA-1963-20-colors-dynamic---types-de-champs.md) |
| Types de demande | `colors-demand-type.const.ts`, une clé par famille, repli `default` | [22](./GTA-1963-22-colors-dynamic---types-de-demande.md). Tokens de thème : le brief 22 donne le hex |
| Pointages Entrée / Sortie | `colors-clocking.const.ts`, hex `avatarBg` | [23](./GTA-1963-23-colors-dynamic---pointages.md) |
| Vacances scolaires A / B / C / all | `colorsCalendarSchoolHolidayZones` dans `color-config.ts` | [26](./GTA-1963-26-colors-dynamic---vacances-scolaires.md). `rgba` / `color-mix` : le brief 26 donne le hex, ce seed required reçoit les lignes |
| Jours de calendrier | pas de palette `default` dédiée | [26](./GTA-1963-26-colors-dynamic---vacances-scolaires.md) |
| Menus | `colors-menus.const.ts` | [25](./GTA-1963-25-colors-dynamic---menus.md). Pas de `default` au sens des autres palettes : le brief 25 tranche |

---
---
---

## 02-recommended et post-common

Ajouter `color` sur les `create` existants. Couleur propre, sinon catégorie, sinon `default` de la palette du contexte.

- Events — `seeds-new/02-recommended/event/events-seed-catalog-rows.ts` et `events.seed.ts`. `colors-events.const.ts` : `custom` si le code y est, sinon la catégorie (`absence`, `neutral`, `presence`, `remoteWork`, `onCallDuty`, `travelling`), sinon `default`. `ABSCREDH` et `ABSCREDJ` ne sont pas dans ce catalogue : ils sont dans le seed dev, même règle.
- Types de plages — `seeds-new/02-recommended/schedule/schedule-shift-types.seed.ts` (`PRES_INTER`, `PLAGE_VAR`, `PLAGE_FIXE`, `PLAGE_DEJ`, `ARR_AVA`, `DEP_RET`, `HOR_LIBRE`). Pas de palette de contexte aujourd'hui. Les hex sont décidés dans [les plages](./GTA-1963-14-colors-dynamic---plages-horaires.md), puis posés ici.
- Compteurs — `seeds-new/02-recommended/counter/`. `colors-counters.const.ts` : `custom` si le code y est, sinon `default`. `PRE` est un compteur dev : même règle, dans le brief dev.
- Workflows — définitions créées par `seeds-new/02-recommended/workflow/workflow.seed.ts`, appelées depuis `seeds-new/100-post-comon/post-common.orchestrator.ts` (commun aux trois jeux). Pas de couleur par code de workflow : `Workflow.color` reprend la couleur de son type (`colorsWorkflow.type`). Ce n'est pas la couleur de statut. Le hex du token est fixé dans le brief [workflows](./GTA-1963-16-colors-dynamic---workflows.md). Le brief [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) reprend les mêmes hex pour les lignes de type.

---
---
---

## Droits

Les droits et les mouvements ne sont pas dans `seeds-new`. Ils restent dans `cronexia-gta-back/app/prisma/seeds/absence-right/`, appelés par les points d'entrée dev, demo et demo-arte.

- `AbsenceRight` — `absence-right.seed.ts`, codes `DCP`, `DRTT`, `DRC`. Hex depuis `color-right.const.ts`, tuiles `balance` (`cp`, `rtt`, `rc`), le texte saturé.
- `ArMovement` — `ar-movement.seed.ts`. La const groupe par type d'action (`transfert`, `add`, `loss`, `take`, `swap`, `payment`, `manual`), pas par code de mouvement. Même hex pour les lignes qui partagent l'action. Le seul littéral est le fond de `movement.*.rest`.

Pas de couleur sur les instances de mouvement.

---
---
---

## Hors de ce brief

- Cycles, horaires, détails de plages, events extra dev : briefs 04, 05, 06. Même règle de repli : couleur propre, sinon catégorie, sinon `default`.
- Rôles : [18](./GTA-1963-18-colors-dynamic---roles.md). Pas de `color` sur `UserProfile` dans ce passage.
- Brancher le sélecteur sur ces lignes : [11](./GTA-1963-11-colors-dynamic---palette.md).
