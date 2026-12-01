# Couleurs dynamiques — audit des composants

Brief d'exécution. Pas de nouveau composant, pas de déplacement d'appel. Le livrable est la liste ci-dessous. Le [brief 10](./GTA-1963-10-colors-dynamic---composants-normalises.md) crée ce qui manque. Les wrappers métier sont repris dans le brief de leur contexte.

À l'exécution : vérifier qu'aucune autre pastille, hors de cette liste, ne porte ses propres couleurs en dur. Si on en trouve une, l'ajouter au tableau. Ne pas la réécrire ici.

---
---
---

## Décision

Une pastille. Un sélecteur. Un affichage de catalogue. Le reste devient un wrapper fin, plus tard.

| Pièce | Fichier | Sort |
| --- | --- | --- |
| Pastille | `routes/components/common/badge/Badge.svelte` | On la garde. Déjà `colorOverride` (`ColorConfig`), formes `pill`, `square`, `round`, fond et contour. Le brief 10 ajoute un hex optionnel, passé à `colorConfigFromHex` ([07](./GTA-1963-07-colors-dynamic---utilitaire-couleurs-derivees.md)). `title` = `labelShort` quand on affiche une ligne de palette |
| Sélecteur | `routes/components/common/form/color/InputColorPalette.svelte` | On le garde. Grille, saisie `#RRGGBB`, bouton vide. Branché dans `EventForm.svelte`. Ce n'est pas le catalogue. Le brief 11 remplace `colorPalette()` par les lignes `isPalette` true. Pas de fusion avec `Badge` |
| Catalogue | à créer au brief 10 | Liste de pastilles (hex, `labelShort` en title, `labelLong` en note). Distinct du sélecteur. Montré dans l'onglet `composants` de la [page démo](./GTA-1963-08-colors-dynamic---page-demo-couleurs.md), sur des hex de fixture |
| `Pill.svelte` | `routes/components/common/badge/Pill.svelte` | Doublon de `Badge` limité aux teintes du thème (`GenericColorKey`). Pas une troisième pastille. Les nouveaux usages passent par `Badge`. Le déplacement des appelants n'est pas dans ce ticket |
| Wrappers métier | voir plus bas | Ils restent. Leur brief de contexte les fait appeler `Badge` avec un hex. On ne les réécrit pas au brief 10 |
| `StatusIconPill.svelte` | `routes/components/common/status/StatusIconPill.svelte` | Icônes ok / anomalie / ko, pas une couleur d'entité. On n'y touche pas |
| `ThemeColorPicker.svelte` | `routes/components/common/ThemeColorPicker.svelte` | Thème générique, hors ticket |
| `DemandTypeLabel.svelte` | `routes/components/cronexia/workflow/DemandTypeLabel.svelte` | Pastille type de demande, `colorsDemandType`, même forme qu'`EventCodeLabel`. Wrapper. Le [brief 22](./GTA-1963-22-colors-dynamic---types-de-demande.md) la branche sur `Badge`. On ne la réécrit pas au brief 10 |
| `ScheduleCatalogChip.svelte` | `routes/components/cronexia/schedule-catalog/ScheduleCatalogChip.svelte` | Enveloppe `Schedule` et pose `background`, `border` et `text` depuis `item.color`. Le [brief 13](./GTA-1963-13-colors-dynamic---schedules.md) la branche sur `Badge`. On ne la réécrit pas au brief 10 |
| `ScheduleCodeCell.svelte` | `routes/components/cronexia/schedule/ScheduleCodeCell.svelte` | Déprécié, doublon de `Schedule` (`resolveScheduleColorConfig`). Pas une troisième pastille. On ne le réécrit pas |
| `AttachmentStatusChip.svelte` | `routes/components/cronexia/workflow/AttachmentStatusChip.svelte` | Puce pièces jointes. Variante chip : `getWorkflowStateColor` puis `getColorText`. Variante table : replis CSS `--cronexia-success-text-emphasis` / `--cronexia-danger`. Même famille que `ClockingDemandStatusChip`. Le [brief 17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) la branche sur `Badge`. On ne la réécrit pas au brief 10 |
| `WorkflowEtatIcon.svelte` | `routes/components/cronexia/workflow/WorkflowEtatIcon.svelte` | Anneau d'état. `getWorkflowStateColor` pour pending / validated, `colors.primary` / `colors.danger` pour brouillon / refusé. À côté de `WorkflowStatusIcon`. Le [brief 17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) le branche sur `Badge`. On ne le réécrit pas au brief 10 |
| `PlanningWorkflowValidatorBadge.svelte` | `routes/components/cronexia/workflow/PlanningWorkflowValidatorBadge.svelte` | Cue planning, `--cronexia-warning` et tokens de surface. Pas une couleur d'entité. On n'y touche pas au brief 10, comme `StatusIconPill` |
| `CounterHomeTile.svelte` | `routes/components/cronexia/counters/CounterHomeTile.svelte` | Le code est coloré par `getCounterColorAttrs`, en plus de `CounterBadge`. Le [brief 19](./GTA-1963-19-colors-dynamic---compteurs.md) le branche sur `Badge`. On ne le réécrit pas au brief 10 |
| `CounterWidgetCard.svelte` | `routes/components/cronexia/counters/CounterWidgetCard.svelte` | La carte entière prend `getCounterColorAttrs`. Le [brief 19](./GTA-1963-19-colors-dynamic---compteurs.md) la branche sur `Badge`. On ne la réécrit pas au brief 10 |

---
---
---

## Wrappers à ne pas fusionner maintenant

Ils portent autre chose qu'une couleur : icône, drag, alerte, libellé métier.

- `BadgeWorkflowState.svelte` — état, icône, alerte déclaration. Importe `$typesGraphql`.
- `BadgeWorkflowType.svelte` — type de demande.
- `WorkflowStatusIcon.svelte`, `ClockingDemandStatusChip.svelte` — statut en icône ou puce.
- `PlanningPalettePill.svelte` — drag vers la grille. La couleur vient de l'event.
- `Event.svelte`, `EventCodeLabel.svelte`, `Schedule.svelte` — pastilles métier.
- `FieldTypeBadge.svelte`, `CounterBadge.svelte`.
- `HrRightsUnitBadge.svelte` — heures ou jours, teintes de thème.
- `BadgeDeclarationAlert.svelte` — alerte déclaratif. Déjà `BadgeWorkflowState`, teintes `danger` / `success`. Pas une ligne Décision.
- `FollowUpStateBadge.svelte` — état de suivi. Déjà `BadgeWorkflowState` (états workflow, ou `info` / `secondary` hors workflow). Importe `$typesGraphql`. Pas une ligne Décision.

Le brief du contexte correspondant les branche sur `Badge`. Il ne copie pas le CSS.

---
---
---

## Props de la pastille après le brief 10

Celles de `Badge` aujourd'hui, plus :

- `hex` optionnel. S'il est posé, il prime sur `color` / `variant` via `colorConfigFromHex` (`cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`) uniquement, puis `getColorInlineStyle` (`cronexia-gta-front-v2/app/src/_utility/color/function/get-color-inline-style.ts`).
- `title` optionnel. Pour une ligne `ColorPalette`, c'est `labelShort`.

`color` et `variant` restent pour les teintes de thème (`primary`, `subtle`). `colorOverride` reste pour un `ColorConfig` déjà calculé.

Hex vide ou invalide : pas de style dérivé. L'appelant applique le défaut de son contexte. L'utilitaire renvoie `null`, il n'invente pas de teinte.

`swatchColorFromHex`, dans `cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`, relit le trio clair (`background`, `border`, `text`) de `colorConfigFromHex`. Les appelants déjà en place s'en servent. `Badge` ne prend pas cette vue : un hex passe par `colorConfigFromHex`. Ce n'est pas une seconde recette.

---
---
---

## Hors de ce brief

- Créer le catalogue et le prop `hex` : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).
- Spec de `Badge` : le composant importe `color-config`, qui importe des enums `$typesGraphql`. Une spec qui charge `Badge` ne passe pas en CI. La spec de dérivation est déjà dans le [brief 07](./GTA-1963-07-colors-dynamic---utilitaire-couleurs-derivees.md).

---
---
---

## Audit

### Trois appels `getColorPresentation`

Une pièce entre dans le tableau Décision si le composant dessine une pastille et calcule sa couleur. Un bandeau, ou une teinte de thème sans couleur d'entité, n'est pas une nouvelle pastille. Un `span` coloré dans un écran est un rendu local : le brief de contexte le reprend.

| Fichier | Ce qui est coloré | Classement |
| --- | --- | --- |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/declaration/DeclarationPeriodBar.svelte` | Le bandeau `__status` prend `getColorPresentation(resolveWorkflowStateBadgeColor(...))`. La pastille à l'intérieur est déjà `BadgeWorkflowState`. | Écarté. Bandeau, pas une pastille. Pas de ligne Décision. Le [brief 17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) aligne le fond s'il doit suivre le hex. |
| `cronexia-gta-front-v2/app/src/routes/components/common/menu/notification/MenuNotificationPanel.svelte` | L'étiquette `__tag` est une pilule. Un événement du catalogue passe par `resolveEventColorConfig`, puis `getColorPresentation`. Hors catalogue : fond neutre, token de thème. | Rendu local. Pas une pièce. [Brief 15](./GTA-1963-15-colors-dynamic---events.md). |
| `cronexia-gta-front-v2/app/src/routes/components/common/date/DateAndDayType.svelte` | `__error-pill` (« Mauvaise date ») utilise `colors.danger.subtle`. Le chemin date valide n'a plus de pastille (`DayType`). | Écarté. Teinte de thème, pas une couleur d'entité. Pas de ligne Décision. |

Pas de spec dans ce lot. Aucun de ces fichiers n'est chargé par une spec nouvelle. `Badge` n'est pas testé ici : il importe `color-config`, donc un enum `$typesGraphql`, et une spec qui le charge ne passe pas en CI ([instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md)).

### Emplacements

Pièces déjà citées dans la décision et les wrappers. Toutes présentes. Le tableau Décision n'est pas modifié ici.

| Pièce | Fichier | Constat |
| --- | --- | --- |
| Pastille | `cronexia-gta-front-v2/app/src/routes/components/common/badge/Badge.svelte` | Présent. `color`, `variant`, `colorOverride`. Pas de `hex`. |
| Sélecteur | `cronexia-gta-front-v2/app/src/routes/components/common/form/color/InputColorPalette.svelte` | Présent. Appelle encore `colorPalette()`. |
| Doublon thème | `cronexia-gta-front-v2/app/src/routes/components/common/badge/Pill.svelte` | Présent. `GenericColorKey` seulement. |
| Hors ticket | `cronexia-gta-front-v2/app/src/routes/components/common/status/StatusIconPill.svelte` | Présent. |
| Hors ticket | `cronexia-gta-front-v2/app/src/routes/components/common/ThemeColorPicker.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/common/badge/BadgeWorkflowState.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/common/badge/BadgeWorkflowType.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/WorkflowStatusIcon.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/ClockingDemandStatusChip.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/cronexia/collective-schedule/palette/PlanningPalettePill.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/cronexia/event/Event.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/cronexia/event/EventCodeLabel.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule/Schedule.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/cronexia/resource-field/FieldTypeBadge.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/cronexia/counters/CounterBadge.svelte` | Présent. |
| Wrapper | `cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-hr-individual/HrRightsUnitBadge.svelte` | Présent. |

Pas de spec dans ce lot. Vérification de chemins seulement. `Badge` n'est pas chargé par une spec nouvelle.

### Horaires et type de demande

Trois pastilles hors liste. Lignes ajoutées au tableau Décision. Aucune n'est réécrite ici.

| Fichier | Couleur portée | Sort | Brief |
| --- | --- | --- | --- |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/DemandTypeLabel.svelte` | `colorsDemandType`, via `getColorPresentation`. Même forme qu'`EventCodeLabel`. | Wrapper. Le brief de contexte la branche sur `Badge`. | [22](./GTA-1963-22-colors-dynamic---types-de-demande.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule-catalog/ScheduleCatalogChip.svelte` | Style inline `background`, `border`, `text` depuis `item.color`, par-dessus `Schedule`. | Wrapper. Le brief de contexte la branche sur `Badge`. | [13](./GTA-1963-13-colors-dynamic---schedules.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule/ScheduleCodeCell.svelte` | `resolveScheduleColorConfig`, puis `getColorText`. Fichier marqué déprécié. | Doublon de `Schedule`. Pas une troisième pastille. | [13](./GTA-1963-13-colors-dynamic---schedules.md) |

Pas de spec dans ce lot. `DemandTypeLabel` et `ScheduleCatalogChip` passent par `color-config` ou `Schedule`, qui chargent un enum `$typesGraphql`. Une spec qui les charge ne passe pas en CI ([instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md)). Pas de `vi.mock`, pas d'entrée dans `test.exclude`.

### Statuts

Trois pastilles hors liste. Lignes ajoutées au tableau Décision. Aucune n'est réécrite ici.

| Fichier | Couleur portée | Sort | Brief |
| --- | --- | --- | --- |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/AttachmentStatusChip.svelte` | Chip : `getWorkflowStateColor` (`Validated` / `Pending`), puis `getColorText`. Table : `--cronexia-success-text-emphasis` (repli `#1c6c09`) et `--cronexia-danger` (repli `#8b1538`). | Même famille que `ClockingDemandStatusChip`. Le brief de contexte la branche sur `Badge`. | [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/WorkflowEtatIcon.svelte` | Anneau : `getColorBorder(getWorkflowStateColor(...))` pour pending / validated. Brouillon : `colors.primary`. Refusé : `colors.danger`. | À côté de `WorkflowStatusIcon`. Le brief de contexte le branche sur `Badge`. | [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/PlanningWorkflowValidatorBadge.svelte` | `--cronexia-warning` pour « À valider ». « Attente » : tokens de surface. Repli texte `#fff`. | Pas une couleur d'entité. On n'y touche pas au brief 10, comme `StatusIconPill`. | Hors brief 10 |

Pas de spec dans ce lot. `AttachmentStatusChip` et `WorkflowEtatIcon` importent `WorkflowStateEnum` depuis `$typesGraphql`. Une spec qui les charge ne passe pas en CI ([instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md)). Pas de `vi.mock`, pas d'entrée dans `test.exclude`. `PlanningWorkflowValidatorBadge` n'importe pas cet enum ; on n'ajoute pas de spec pour autant, ce lot ne réécrit rien.

### Compteurs et wrappers déjà branchés

Deux tuiles recalculent la couleur du compteur. Lignes ajoutées au tableau Décision. Les deux autres passent déjà par `BadgeWorkflowState` : puces dans « Wrappers », pas de ligne Décision. Aucun n'est réécrit ici.

| Fichier | Couleur portée | Sort | Brief |
| --- | --- | --- | --- |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/counters/CounterHomeTile.svelte` | `getCounterColorAttrs` sur le code, en plus de `CounterBadge`. | Le brief de contexte le branche sur `Badge`. | [19](./GTA-1963-19-colors-dynamic---compteurs.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/counters/CounterWidgetCard.svelte` | `getCounterColorAttrs` sur toute la carte. | Le brief de contexte la branche sur `Badge`. | [19](./GTA-1963-19-colors-dynamic---compteurs.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/declaration/BadgeDeclarationAlert.svelte` | `colors.danger.subtle` ou `colors.success.subtle`, passés en `colorOverride` à `BadgeWorkflowState`. | Déjà sur `BadgeWorkflowState`. Pas une nouvelle primitive. | Déclaratif, [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) pour la teinte d'état |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/declaration-follow-up/FollowUpStateBadge.svelte` | États workflow : `BadgeWorkflowState`. Hors workflow : `colors.info.subtle` (verrouillé) et `colors.secondary.subtle` (non soumis). | Déjà sur `BadgeWorkflowState`. Pas une nouvelle primitive. | [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) |

Pas de spec dans ce lot. `getCounterColorAttrs` vient de `color-config`, et `FollowUpStateBadge` importe `WorkflowStateEnum` depuis `$typesGraphql`. Une spec qui charge ces fichiers ne passe pas en CI ([instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md)). Pas de `vi.mock`, pas d'entrée dans `test.exclude`.

### Rendus locaux

`span` ou case colorés dans un écran. Pas une pièce, pas de ligne dans le tableau Décision. Le brief de contexte les reprend. L'étiquette `__tag` de `MenuNotificationPanel` est déjà classée plus haut. Pas de composant pastille Cycle.

| Fichier | Couleur portée | Brief |
| --- | --- | --- |
| `cronexia-gta-front-v2/app/src/routes/components/common/ai/discussion/paths/event/AiPathEventList.svelte` | Chip `event-code-chip`, `getEventColorAttrs`. | [15](./GTA-1963-15-colors-dynamic---events.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/declaration-presence/day-cell/DeclarationDayCell.svelte` | `getScheduleColorAttrs` sur la cellule de jour. | [13](./GTA-1963-13-colors-dynamic---schedules.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/declaration-hours/day-cell/MonthDayCompactCell.svelte` | `getScheduleColorAttrs` sur la cellule compacte. | [13](./GTA-1963-13-colors-dynamic---schedules.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/ScheduleChangeRequestModal.svelte` | `getScheduleColorAttrs` dans le sélecteur d'horaire. | [13](./GTA-1963-13-colors-dynamic---schedules.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/collective-schedule/CollectiveScheduleGrid.svelte` | `ev-pill` : `pillColorStyle` pose `--pill-bg`, `--pill-text`, `--pill-border`. Les icônes de statut restent `WorkflowStatusIcon` et `PlanningWorkflowValidatorBadge`. | [15](./GTA-1963-15-colors-dynamic---events.md) |
| `cronexia-gta-front-v2/app/src/routes/components/common/widgets/WidgetValidationDemandes.svelte` | La classe `demand-code-pill` habille `Event`, `EventCodeLabel`, `Schedule` ou `DemandTypeLabel`. Le widget ne recalcule pas la couleur. | [16](./GTA-1963-16-colors-dynamic---workflows.md) pour l'écran. La couleur est déjà sur ces pièces ([15](./GTA-1963-15-colors-dynamic---events.md), [13](./GTA-1963-13-colors-dynamic---schedules.md), [22](./GTA-1963-22-colors-dynamic---types-de-demande.md)) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/cycle-catalog/CycleCatalogDetail.svelte` | Case de jour : `schedule.color.background`, `border`, `text`. | [12](./GTA-1963-12-colors-dynamic---cycles.md). La valeur est celle de l'horaire, [13](./GTA-1963-13-colors-dynamic---schedules.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/cycle-catalog/CycleCatalogPreview.svelte` | Même aplat sur le jour d'aperçu. | [12](./GTA-1963-12-colors-dynamic---cycles.md), valeur [13](./GTA-1963-13-colors-dynamic---schedules.md) |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/cycle-catalog/CycleCatalogTable.svelte` | Carré de séquence : `color.background` et `color.border` de l'horaire. | [12](./GTA-1963-12-colors-dynamic---cycles.md), valeur [13](./GTA-1963-13-colors-dynamic---schedules.md) |

Pas de spec dans ce lot. Plusieurs de ces fichiers importent `color-config` ou un enum `$typesGraphql` (`ScheduleTypeEnum`, `EventTypeEnum`). Une spec qui les charge ne passe pas en CI ([instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md)). Pas de `vi.mock`, pas d'entrée dans `test.exclude`.

### Écartés

Pas une pastille de couleur d'entité. Pas de ligne dans le tableau Décision. `DeclarationPeriodBar` et la pastille d'erreur de `DateAndDayType` sont déjà écartés plus haut.

| Fichier | Raison |
| --- | --- |
| `cronexia-gta-front-v2/app/src/routes/components/common/badge/BadgeCount.svelte` | Déjà `Badge`, teinte de thème (`GenericColorKey`). |
| `cronexia-gta-front-v2/app/src/routes/components/common/chatbot/ChatbotAiBadge.svelte` | Déjà `Badge`, `color="primary"`. |
| `cronexia-gta-front-v2/app/src/routes/components/common/widgets/WidgetDateBadge.svelte` | Déjà `Badge`, `color="primary"`. |
| `cronexia-gta-front-v2/app/src/routes/components/common/date/DayType.svelte` | Plus de pastille (fond, bordure, texte). L'icône reste dans `DayTypeIcon.svelte`, qui peint le créneau via `resolveDayTypeColorConfig`. [Brief 21](./GTA-1963-21-colors-dynamic---types-de-journee.md). |
| `cronexia-gta-front-v2/app/src/routes/components/common/filters/FilterPills.svelte` et les `Chip*` du même dossier (`ChipChoice`, `ChipGroupSelect`, `ChipReorderSelect`, `ChipOrderedList`, `ChipMultiSelect`, `CodesChipSelect`) | Chrome de filtre, tokens de thème. |
| `cronexia-gta-front-v2/app/src/routes/components/common/form/badge/InputBadge.svelte`, `InputBadgeNumber.svelte` | Numéro de badgeuse. Pas une couleur. |
| `cronexia-gta-front-v2/app/src/routes/components/cronexia/event-admin/EventForm.svelte` | L'aperçu du chip passe déjà par `colorConfigFromHex`. [Brief 07](./GTA-1963-07-colors-dynamic---utilitaire-couleurs-derivees.md). |

### Tests

Aucune spec dans cet audit. `Badge` importe `color-config`, qui charge un enum `$typesGraphql` : une spec qui le charge ne passe pas en CI ([instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md)). Pas de `vi.mock`, pas de copie d'enum, pas d'entrée dans `test.exclude`. La dérivation reste `cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.spec.ts`, déjà hors exclusion. L'agent ne lance pas `bun run test`.

