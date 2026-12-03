# Couleurs dynamiques — droits

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonnes : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Seed : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

`AbsenceRight.color` pour la tuile de solde. `ArMovement.color` pour le mouvement, le même hex pour toutes les lignes d'une même action. Pas de couleur sur `ArMovementInstance`.

Le télétravail a une tuile, pas de droit en base. Une ligne `ColorPalette`, `isPalette` false. Le sélecteur ne la montre pas.

Les bandes du tableau d'exercices restent dans `colorsRight.exercise`. Un hex ne porte pas à la fois le groupe, l'en-tête et la cellule. On ne les déplace pas.

---
---
---

## Tuiles

`colorsRight.balance`. Hex = `textCss` light, le saturé. Pas le fond pastel.

| Cible | Hex |
| --- | --- |
| `AbsenceRight` `DCP` | `#2453B8` |
| `AbsenceRight` `DRTT` | `#7A3EA8` |
| `AbsenceRight` `DRC` | `#2E7D46` |
| `ColorPalette` `rightBalanceTt` | `#23819A` |

`labelShort` de la ligne TT : Télétravail. `labelLong` : tuile de solde, pas un `AbsenceRight`.

`color` null sur un droit connu : le hex de la table. Code inconnu : rien.

---
---
---

## Mouvements

`colorsRight.movement`. Le seul littéral est le fond `rest`. On le stocke. Le survol n'est pas une seconde couleur : l'écran l'assombrit.

La clé `manual` du front est l'enum `manualAdjustement`.

| `actionType` | Hex |
| --- | --- |
| `transfert` | `#E7F3FC` |
| `add` | `#E7F6EC` |
| `loss` | `#FDECEA` |
| `take` | `#F3EAFC` |
| `swap` | `#FFF4E0` |
| `payment` | `#E6F6F4` |
| `manualAdjustement` | `#F1F1F4` |

Même hex pour chaque ligne qui partage l'action. `color` null : le hex de l'action. Action inconnue : rien.

---
---
---

## Seeds

Ils restent dans `cronexia-gta-back/app/prisma/seeds/absence-right/`. On ne les déplace pas.

- `absence-right.seed.ts` — `DCP`, `DRTT`, `DRC`
- `ar-movement.seed.ts` — le hex de l'action sur chaque `create`

`rightBalanceTt` va dans le seed required de `ColorPalette`, `isPalette` false. Pas dans ce dossier legacy.

---
---
---

## Back

Modules déjà en place. `color` nullable.

- `absence-rights` — après `labelShort` / `labelLong`
- `ar-movements` — après `labelShort`

Modèle, entité, create, createMany, where, orderBy. Optionnel. `@Matches` `#` + 6 hex s'il est envoyé. L'update hérite du create.

---
---
---

## Front

Ajouter `color` aux queries qui nourrissent une tuile ou une ligne de mouvement.

`employeeRightsToneStyle` : `cp` / `rtt` / `rc` lisent le `color` du droit (`DCP`, `DRTT`, `DRC`). `tt` lit `rightBalanceTt`. Plus de lecture de `colorsRight.balance`.

Même chemin pour :

- `EmployeeRightsPage.svelte`, `EmployeeRightsBalanceSummary.svelte`, `EmployeeRightsSoldeBanner.svelte`
- `DemandTypeCell.svelte`, `WorkflowDemandCondensedInfo.svelte`, `EbdWorkflowSoldePanel.svelte`

`HrIndividualRightsMovements.svelte` lit `ArMovement.color`. Le repos est ce fond. Le survol est dérivé, pas `movement.*.hover`.

`colorsRight.exercise` continue d'alimenter les bandes et `ChartBarsPeriod.svelte`.

Résolution tuile et résolution mouvement, sans `$typesGraphql`. Specs dans la CI.

---
---
---

## Graphiques de soldes

Ces écrans ne sont pas des pastilles d'événement. Ils lisent encore `colorsEvents.custom` pour `CP`, `RTT` et `TT` : `couleur` = `borderCss` du bloc `light`, `couleurLight` = `bgCss`. Le brief [15](./GTA-1963-15-colors-dynamic---events.md) ne les édite pas. Ici, on arrête cette lecture.

Le hex stocké du droit est la référence. Bordure et fond viennent de `colorConfigFromHex` (`cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`). Pas un second catalogue `Event` `CP` / `RTT` / `TT`. `DRC` n'est pas dans ce trio.

| Code event | Droit | Bordure actuelle | Fond actuel |
| --- | --- | --- | --- |
| `CP` | `DCP` | `#1A56E8` | `#8FB8FF` |
| `RTT` | `DRTT` | `#A62FD4` | `#E3B8F5` |
| `TT` | `rightBalanceTt` | `#2FB8D4` | `#A8E6F0` |

- `cronexia-gta-front-v2/app/src/routes/functions/cronexia/workflow/soldes-conges-chart.helpers.ts` — définit `SOLDE_CONGE_COLORS`
- `cronexia-gta-front-v2/app/src/routes/functions/cronexia/soldes-conges/build-soldes-conges-from-quantity-sums.ts`
- `cronexia-gta-front-v2/app/src/routes/functions/cronexia/soldes-conges/build-soldes-conges-from-quantity-sums.spec.ts` — les assertions suivent les nouvelles couleurs. La spec reste dans la CI si elle n'importe pas `$typesGraphql`
- `cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-hr-individual/HrIndividualRightsKpiDaysCard.svelte`
- `cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-hr-individual/HrIndividualRightsKpiHoursCard.svelte`
- `cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/EmployeeRightsDonut.svelte`
- `cronexia-gta-front-v2/app/src/routes/components/cronexia/vacation-rights/build-vacation-solde-cards.ts`

---
---
---

## Onglet Droits

Panneau `droits` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Pastilles `Badge` : les trois droits, la tuile TT, les sept actions. `title` = le libellé. Liste vide ou erreur : le dire. Pas les bandes d'exercice.

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- Bandes Droits / Traitements / Soldes, ligne clôturée, ligne sélectionnée, texte prévisionnel : elles restent dans `color-right.const.ts`.
- `HrRightsUnitBadge.svelte` est déjà un `Badge` thème (`primary` ou `secondary`, heures ou jours). Pas de hex stocké.
- `colorsRight.balance` et `colorsRight.movement` restent exportés. Les tuiles et les lignes de mouvement n'y lisent plus.
- Les graphiques de soldes arrêtent de lire `colors-events.const.ts`. Ce fichier n'est pas édité ici non plus.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
