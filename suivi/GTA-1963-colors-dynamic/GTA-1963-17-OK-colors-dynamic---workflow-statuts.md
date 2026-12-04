# Couleurs dynamiques — statuts et types de workflow

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Seed palette : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Définition : [16](./GTA-1963-16-colors-dynamic---workflows.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

Lignes `ColorPalette`, `isPalette` false. Pas de colonne sur `Workflow`, `WorkflowResource`, `WorkflowLevel`, `WorkflowResourceLevelState`. Le sélecteur (`isPalette` true) ne les montre pas.

Le `code` est la valeur d'enum, sauf `validatedPending`, qui n'est pas une valeur d'enum.

---
---
---

## États

`colors-workflow-status.const.ts`, bloc `state`. Hex = `textCss` du bloc `light`. C'est déjà la teinte saturée. Pas le fond pastel. `pending` et `awaitingAttachements` font exception : leur hex stocké est le fond pastel.

| Code | Hex |
| --- | --- |
| `draft` | `#0097EB` |
| `pending` | `#FFEACB` |
| `awaitingAttachements` | `#FFEACB` |
| `validated` | `#25B003` |
| `refused` | `#FA3B1D` |
| `cancelled` | `#525B75` |

`pending` et `awaitingAttachements` stockent le fond pastel `#FFEACB`. Dérivation : texte `#7A4900`, liseré `#FFBD5B`.

`validatedPending` — `#A68400`, `textCss` de `validatedPendingColor`. Affiché « Validée - En attente » quand le premier niveau a validé et qu'un suivant n'a pas statué (`partiallyValidatedWorkflowColor`). `labelLong` le dit : ce n'est pas un `WorkflowStateEnum`.

---
---
---

## Debug affichés

Seuls les trois de `stateDebugAdditional`. Les autres valeurs de `WorkflowDebugStateEnum` n'ont pas de ligne : l'écran garde la couleur de l'état canonique déjà passé au badge (`draft`, `pending`, `validated`, `refused`, `cancelled`, `awaitingAttachements`).

Hex du token `subtle`, `text-emphasis` clair.

| Code | Hex | Token |
| --- | --- | --- |
| `notApplicable` | `#525B75` | `secondary` |
| `pendingLowerLevel` | `#BC3803` | `warning` |
| `cancellationRequested` | `#E6B294` | `palette-1-01` (rang 1, teinte 22°) |

`notApplicable` a le même hex que `cancelled`. `pendingLowerLevel` garde le sien. `cancellationRequested` est le fond pastel de `palette-1-01`. Deux lignes quand même : la lecture se fait par `code`.

---
---
---

## Types

Mêmes hex que le brief [16](./GTA-1963-16-colors-dynamic---workflows.md). On ne les redéfinit pas.

| Code | Hex |
| --- | --- |
| `eventRangeOnResource`, `eventByDay`, `remoteWorkByScheduleTypeOverload`, `declarationDays`, `declarationHours` | `#005585` |
| `scheduleOverload`, `clockingOverload` | `#BC3803` |

`Workflow.color` reste la copie sur la définition. Ces lignes servent à la pastille de type, qui n'a pas de fiche workflow sous la main.

---
---
---

## Seed

Dans le seed required de `ColorPalette` (brief 03). `isPalette` false. Pas une recopie dans dev, demo, demo-arte.

- `name` et `code` uniques. `code` = la colonne code ci-dessus
- `labelShort` = le libellé déjà affiché (`getWorkflowStateLabel`, `getWorkflowTypeLabel`). Pour `validatedPending` : `Validée - En attente`
- `labelLong` = note dev. Pour les trois debug : statut affiché, pas une nuance technique. Pour les types : pastille de type, pas la couleur de statut

---
---
---

## Front

Les lignes passent par le findMany du brief [11](./GTA-1963-11-colors-dynamic---palette.md), `where: { isPalette: false }`. Le front ne garde que les codes de ce brief.

`BadgeWorkflowState` reste le wrapper : icône, alerte déclaration, compact. La couleur vient du hex de la ligne, passé à `Badge`. Code lu :

1. `validatedPending` si le libellé partiel s'applique (les appelants qui posent aujourd'hui `colorOverride`)
2. sinon `stateDebug` s'il est l'un des trois debug
3. sinon `state`

Ligne absente : pas de teinte de repli.

`BadgeWorkflowType` : `Badge` avec le hex du code de type. Il ne lit plus `colorsWorkflow.type`.

Même hex à la place de `getWorkflowStateColor`, `resolveWorkflowStateBadgeColor`, `colorsWorkflowStatus`, `validatedPendingColor`, `colorsWorkflowPlanningStatus` :

- `ValidatorDemandsTabShell.svelte`, `WorkflowDemandConsultModal.svelte`, `WorkflowDemandDetailsCard.svelte`
- `WidgetGererMesDemandes.svelte`, `WidgetValidationDemandes.svelte`
- `AdminEventConstraints.svelte`
- `workflow-demand-consult.helpers.ts`
- planning et déclarations qui appellent `getWorkflowPlanningStatusVisualConfig` — l'icône reste, la couleur devient celle de la ligne du statut

`AttachmentStatusChip.svelte`. Variante chip : hex de la ligne d'état (`Validated`, `Pending`). Variante table : les replis CSS succès et danger déjà en place (`--cronexia-success-text-emphasis`, `--cronexia-danger`). Ces replis ne prennent pas les hex `validated` et `refused`.

`WorkflowEtatIcon.svelte`. L'anneau prend le hex de la ligne d'état : brouillon, attente, validé, refusé. Il ne lit plus `colors.primary` ni `colors.danger`.

`ClockingDemandStatusChip.svelte` et `WorkflowStatusIcon.svelte`. Même hex d'état. L'icône reste.

`DeclarationPeriodBar.svelte` est un bandeau. Le fond `__status` suit le même hex que la pastille intérieure `BadgeWorkflowState`.

`BadgeDeclarationAlert.svelte` passe déjà par `BadgeWorkflowState`. Le `colorOverride` danger ou succès reste. Pas de ligne `ColorPalette` pour cette alerte.

`FollowUpStateBadge.svelte` passe par `BadgeWorkflowState` pour les états workflow. Verrouillé reste la teinte `info`. Non soumis reste la teinte `secondary`. Pas de ligne palette pour ces deux cas.

`BadgeWorkflowState` importe encore `$typesGraphql`. Pas de spec de composant. Une fonction qui choisit le `code` à partir de chaînes, sans cet import, a une spec dans la CI.

---
---
---

## Onglet Statuts

Panneau `statuts` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Trois groupes, pastilles `Badge` : états (dont `validatedPending`), les trois debug, les sept types. `title` = `labelShort`. Liste vide ou erreur : le dire. Pas les autres lignes `isPalette` false.

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- `Workflow.color` : déjà écrit au brief [16](./GTA-1963-16-colors-dynamic---workflows.md).
- `PlanningWorkflowValidatorBadge.svelte` reste `--cronexia-warning` et les tokens de surface. Ce n'est pas une couleur de statut.
- Les consts restent exportées. Les pastilles vivantes n'y lisent plus.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
