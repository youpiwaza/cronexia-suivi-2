# Couleurs dynamiques — ajustements base

Brief d'exécution du schéma. Règles communes : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md).

Un seul passage Prisma, une migration. Pas de seed, pas de Nest, pas de GraphQL, pas de front.

Les migrations sous `cronexia-gta-back/app/prisma/schema/migrations/` ne sont pas versionnées. Le livrable est le schéma. La génération du client et la migration locale suivent le flux habituel du back, au moment de l'exécution.

---
---
---

## ColorPalette

Fichier aujourd'hui vide : `cronexia-gta-back/app/prisma/schema/color-palette.prisma`.

Champs techniques calqués sur `Config` (`cronexia-gta-back/app/prisma/schema/config.prisma`).

```prisma
model ColorPalette {
  idColorPalette String    @id @default(uuid()) @db.Uuid
  createdAt      DateTime  @default(now())
  updatedAt      DateTime? @updatedAt
  createdBy      String    @default("admin")
  updatedBy      String?

  name       String  @unique
  code       String  @unique
  labelShort String?
  labelLong  String?

  color     String  @db.VarChar(7)
  isPalette Boolean
}
```

- `labelShort` : title / hover quand la ligne est une pastille du sélecteur.
- `labelLong` : note dev, où la couleur sert.
- `color` obligatoire : la ligne existe pour porter un hex.
- `isPalette` obligatoire, sans `@default`. `true` pour les pastilles du sélecteur (`InputColorPalette`, formulaire événement). `false` pour les configs : statuts de workflow, type de journée, menu, vacances scolaires, jours de calendrier, et les autres couleurs sans table.
- Le `code` identifie une config. Il ne sert pas de filtre à la place de `isPalette`.
- Aucune relation, aucun index.

Le format `#` + 6 hex se valide dans le DTO Nest (briefs suivants), pas dans le schéma.

---
---
---

## Colonne `color` sur les lignes métier

Même déclaration partout :

```prisma
color String? @db.VarChar(7)
```

Nullable, sans `@default`, sans clé étrangère, sans index. Les lignes déjà en base passent sans backfill. Le remplissage est dans les briefs seeds.

Placer le champ après les libellés / identifiants métier, avant le bloc `// 🔗 * Relations`.

| Modèle | Fichier | Emplacement |
| --- | --- | --- |
| `Cycle` | `cycle.prisma` | après `userGroup` |
| `Schedule` | `schedule.prisma` | après `userGroup` |
| `ScheduleShiftType` | `schedule-shift-type.prisma` | après `label` |
| `ScheduleShiftDetail` | `schedule-shift-detail.prisma` | après `timeEnd`. Ce modèle n'a pas les champs d'audit : on n'ajoute que `color` |
| `Event` | `event.prisma` | après les flags métier, avant les relations. Les absences sont `Event.type`, pas une autre table |
| `Workflow` | `workflow.prisma` | après `isActive`. Couleur de la définition, pas de l'instance |
| `UserProfile` | `user-profile.prisma` | après `label` / `rank` |
| `CtCounter` | `ct-counter.prisma` | après `labelShort` / `labelLong` |
| `AbsenceRight` | `absence-right.prisma` | après `labelShort` / `labelLong`. Teinte de la tuile de solde |
| `ArMovement` | `ar-movement.prisma` | après `labelShort`. Teinte du mouvement, une par ligne |

`ScheduleShiftDetail.color` est une surcharge optionnelle. La lecture (détail renseigné, sinon le type) est décidée dans [les plages](./GTA-1963-14-colors-dynamic---plages-horaires.md). Ici les deux colonnes existent, toutes les deux nullables.

---
---
---

## Pas de colonne

Ces couleurs sont des lignes `ColorPalette` (`isPalette` false, lues par `code`), ou du chrome de thème. Le schéma de ce brief n'ajoute pas de colonne `color` sur ces modèles. Le brief cité pose les lignes.

- Statuts, états debug et types de workflow — [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md). Pas de `color` sur `WorkflowResource`, `WorkflowLevel`, `WorkflowResourceLevelState`.
- Instances d'events — la couleur est sur `Event`. Pas de colonne sur `EventByDay` ni `EventRangeOnResource`. [15](./GTA-1963-15-colors-dynamic---events.md).
- Rôles — la couleur est sur `UserProfile`. Pas de colonne sur `UserProfileInstance`. [18](./GTA-1963-18-colors-dynamic---roles.md).
- Types de champs — enum, pas une colonne sur `ResourceField`. [20](./GTA-1963-20-colors-dynamic---types-de-champs.md).
- Types de journée AM / Day / PM — pas le modèle `CalendarDayType`. [21](./GTA-1963-21-colors-dynamic---types-de-journee.md).
- Types de demande — pas une colonne sur `Declaration`. [22](./GTA-1963-22-colors-dynamic---types-de-demande.md).
- Pointages Entrée / Sortie — pas une colonne sur `Clocking`. [23](./GTA-1963-23-colors-dynamic---pointages.md).
- Bandes du tableau de droits (droits / traitements / soldes, ligne clôturée, ligne sélectionnée) — chrome, tranché dans [24](./GTA-1963-24-colors-dynamic---droits.md).
- Menus — pas une colonne sur `MenuLink` ni `MenuNode`. [25](./GTA-1963-25-colors-dynamic---menus.md).
- Vacances scolaires (zones A / B / C) et jours de calendrier — pas une colonne sur `CalendarDay` ni `CalendarDayType`. [26](./GTA-1963-26-colors-dynamic---vacances-scolaires.md).
- Surcharges d'horaire (`ScheduleOverLoadForResource`) — la couleur reste celle du `Schedule`.

---
---
---

## Hors de ce brief

- Seeds : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md) et suivants.
- Nest, GraphQL, queries, pages, composants.
- Contrainte SQL `CHECK` sur le format hex.
