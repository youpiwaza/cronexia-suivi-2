# Couleurs dynamiques — workflows

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonne : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Seed : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

`Workflow.color` est la couleur de la définition. Tous les workflows d'un même type ont le même hex. Ce n'est pas la couleur de l'event visé, ni celle du statut.

Pas de colonne sur `WorkflowResource`, `WorkflowLevel`, `WorkflowResourceLevelState`. Les statuts et les lignes `ColorPalette` des types sont le brief [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md). Il reprend les hex ci-dessous pour les types. Il ne les change pas.

---
---
---

## Hex

`colorsWorkflow.type` dans `color-config.ts`. Variante `subtle`. Hex = `text-emphasis` clair du thème.

| Type | Hex |
| --- | --- |
| `eventRangeOnResource`, `eventByDay`, `remoteWorkByScheduleTypeOverload`, `declarationDays`, `declarationHours` | `#005585` (`info`) |
| `scheduleOverload`, `clockingOverload` | `#BC3803` (`warning`) |

Pas de couleur par code. Un `CP` en workflow reste `#005585`, pas le bleu de l'event `CP`.

`color` null au rendu : le hex du `type`. Type inconnu : pas de teinte.

---
---
---

## Seeds

Fichier : `seeds-new/02-recommended/workflow/workflow.seed.ts`, appelé depuis `100-post-comon/post-common.orchestrator.ts`. Commun aux trois jeux. On ne le recopie pas dans dev, demo, demo-arte.

| Code | Type | Hex |
| --- | --- | --- |
| `seed_workflow_remote_work_by_event` | `eventRangeOnResource` | `#005585` |
| `seed_workflow_remote_work_by_event_without_validators` | `eventRangeOnResource` | `#005585` |
| `seed_workflow_event_cp` | `eventRangeOnResource` | `#005585` |
| `seed_workflow_event_rtt` | `eventRangeOnResource` | `#005585` |
| `MARIAGE_PJ_REQUIS_IMMEDIATEMENT` | `eventRangeOnResource` | `#005585` |
| `ENFANT_MALADE_PJ_REQUIS_EN_DIFFERE` | `eventRangeOnResource` | `#005585` |
| `seed_workflow_remote_work_sto` | `remoteWorkByScheduleTypeOverload` | `#005585` |
| `seed_workflow_declaration_hours` | `declarationHours` | `#005585` |
| `seed_workflow_declaration_days` | `declarationDays` | `#005585` |
| `seed_workflow_event_dep` | `eventByDay` | `#005585` |
| `seed_workflow_event_rc` | `eventByDay` | `#005585` |
| `seed_workflow_schedule_overload` | `scheduleOverload` | `#BC3803` |
| `seed_workflow_clocking_overload` | `clockingOverload` | `#BC3803` |

---
---
---

## Back

Module déjà en place : `app/src/workflows/`. `color` nullable après `isActive`, avant les relations.

Modèle, entité, create, createMany, where, orderBy. Optionnel. `@Matches` `#` + 6 hex s'il est envoyé. L'update hérite du create.

---
---
---

## Front

Ajouter `color` à :

- `lib/graphql/workflow/queries/Workflows.ts`
- `lib/graphql/workflow/queries/Workflow.ts`
- les mutations `createWorkflows`, `updateWorkflows`, `deleteWorkflows` qui renvoient déjà `isActive`

Résolution, sans `$typesGraphql`. Le `type` est la chaîne de l'enum.

1. `color` valide
2. sinon le hex du type, table ci-dessus
3. sinon rien

Spec à côté du fichier, dans la CI.

Les pastilles de demande affichent le statut, pas la définition. On ne les rebranche pas ici. `BadgeWorkflowType.svelte` non plus : c'est la pastille du type, brief 17.

---
---
---

## Onglet Workflows

Panneau `workflows` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

`GET /api/workflows`. Une pastille `Badge` par définition : contenu `code`, `title` = `labelShort`, `hex` résolu. Le `type` à côté, pour voir que le `CP` n'a pas la couleur de l'event. Liste vide ou erreur : le dire.

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- Statuts, états debug, pastille de type : [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md).
- `WidgetValidationDemandes.svelte` ne calcule pas la couleur. Les pastilles sont `Event`, `Schedule` ou `DemandTypeLabel` ([15](./GTA-1963-15-colors-dynamic---events.md), [13](./GTA-1963-13-colors-dynamic---schedules.md), [22](./GTA-1963-22-colors-dynamic---types-de-demande.md)). Le statut reste le brief 17. `Workflow.color` ne repeint pas ces pastilles.
- `colorsWorkflow`, `colorsWorkflowStatus`, `colorsWorkflowPlanningStatus` restent pour ces statuts. La définition n'y lit plus sa couleur.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
