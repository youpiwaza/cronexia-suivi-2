# Couleurs dynamiques, plan général

Les couleurs sont en dur dans le front :

- cronexia-gta-front-v2\app\src\config\color-config.ts
- cronexia-gta-front-v2\app\src\config\color\

Ce ticket reprend la section couleurs de [GTA-1906](../GTA-1906-front-schedules/GTA-1906-01-front-schedules.md). GTA-1906 ne fait plus ce travail.

Ce fichier est l'index. Chaque fichier lié est un brief séparé, exécuté plus tard, un par un. Pas d'inventaire exhaustif des pages ici : il se fait dans le brief du contexte.

---
---
---

## Règles communes

Les autres fichiers renvoient ici. Ils ne recopient pas ces règles.

### 💾 Stockage

Deux stockages. Aucune relation Prisma entre une couleur et son usage.

- Ligne métier : colonne `color String? @db.VarChar(7)`, nullable, sans valeur par défaut Prisma, sans clé étrangère. Le hex (`#` + 6 caractères) est la couleur de référence. Texte, fond, contour et thème sombre sont calculés au rendu. L'entité garde son hex, libre, sans lien vers une ligne de palette.
- Clé sans table : une ligne `ColorPalette` avec un `code` stable et `isPalette` à false. Le front retrouve la couleur par ce code. Pas de colonne `color` sur `WorkflowResource`, `MenuLink`, `MenuNode`, `CalendarDay`, `CalendarDayType`, ni sur les instances (un pointage, une déclaration, un champ ressource).

Colonnes prévues (détail dans [la base](./GTA-1963-02-colors-dynamic---database-adjusts.md)) : `Cycle`, `Schedule`, `ScheduleShiftType`, `ScheduleShiftDetail`, `Event` (les absences sont `Event.type`), `Workflow` (la définition), `UserProfile`, `CtCounter`, `AbsenceRight`, `ArMovement`.

### 🎨 Table ColorPalette

Fichier vide à remplir : cronexia-gta-back\app\prisma\schema\color-palette.prisma

Même champs techniques que `Config` (cronexia-gta-back\app\prisma\schema\config.prisma) :

- `idColorPalette`, `createdAt`, `updatedAt`, `createdBy`, `updatedBy`
- `name` unique
- `code` unique
- `labelShort` — title / hover du composant
- `labelLong` — note dev, où la couleur sert
- `color` obligatoire, `VarChar(7)`
- `isPalette Boolean`, sans valeur par défaut

`isPalette` sépare les deux usages de la même table. Pas de préfixe de code pour filtrer.

- `true` — pastilles du sélecteur. Aujourd'hui elles sont générées par `colorPalette()` dans cronexia-gta-front-v2\app\src\_utility\color\function\color-from-hex.ts, affichées par `InputColorPalette` dans cronexia-gta-front-v2\app\src\routes\components\common\form\color\InputColorPalette.svelte, branché dans le formulaire événement (`EventForm.svelte`) depuis cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\admin\events\+page.svelte. Le composant ne charge que ces lignes.
- `false` — couleurs de config globale. Statuts de workflow, type de journée, menu, vacances scolaires, jours de calendrier, et les autres configs sans table (types de champs, types de demande, pointages Entrée / Sortie). Le sélecteur ne les montre pas.

Le `code` reste la clé de lecture d'une config. Aucune relation. Le choix dans le sélecteur écrit un hex sur l'entité.

Le format `#` + 6 hex est validé dans le DTO Nest quand la valeur est envoyée, pas dans le schéma Prisma.

### 🌱 Seeds

Le hex stocké est un littéral déjà présent dans cronexia-gta-front-v2\app\src\config\color, ou une pastille aujourd'hui produite par `colorPalette()`. Sans couleur propre, on reprend le défaut du contexte : sa catégorie quand il en a une, sinon le `default` de sa palette. On n'invente pas de teinte. Si ce défaut n'est qu'un token CSS, le brief du contexte fixe le hex.

Chaque seed `ColorPalette` pose `isPalette`. `true` pour les pastilles du sélecteur, `false` pour les configs. Le code identifie la ligne. Il ne sert pas de filtre.

Les seeds partagés (`01-required`, `02-recommended`) vivent dans [le brief partagé](./GTA-1963-03-colors-dynamic---seeds-partages.md). Les jeux dev, demo et demo-arte ne les recopient pas. Les couleurs de rôles sont dans le [brief rôles](./GTA-1963-18-colors-dynamic---roles.md), pas dans les seeds partagés.

### ⬆️ Back et front

À l'exécution de chaque contexte :

- [NestJS et GraphQL](../back---implement-crud-in-nestjs-and-graphql.md)
- [Queries et API front](../front---create-queries-and-api.md)

Le guide front cite encore `cronexia-gta-front`. Le code vivant est `cronexia-gta-front-v2`.

Pour un module déjà en place, ajouter le champ `color`. Module neuf uniquement pour `ColorPalette`.

### 🧩 Composants

Les contextes réutilisent les composants du [brief 10](./GTA-1963-10-colors-dynamic---composants-normalises.md). Ils ne créent pas une pastille locale.

Un hex se rend avec `colorConfigFromHex` dans cronexia-gta-front-v2\app\src\_utility\color\function\color-from-hex.ts, puis `getColorInlineStyle` dans cronexia-gta-front-v2\app\src\_utility\color\function\get-color-inline-style.ts. `swatchColorFromHex`, dans le même fichier que `colorConfigFromHex`, relit seulement le trio clair.

L'audit qui précède est le [brief 09](./GTA-1963-09-colors-dynamic---audit-composants.md).

### 🧪 Tests

[instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

L'utilitaire de dérivation est pur (pas d'import `$typesGraphql`) et reste dans la CI : cronexia-gta-front-v2\app\src\_utility\color\function\color-from-hex.spec.ts. Toute spec qui charge un enum GraphQL s'ajoute à `test.exclude` de `app/vite.config.ts`. Les briefs ne demandent pas de lancer les tests depuis l'agent.

### 🎨 Référence visuelle actuelle

Legacy. On ne l'édite pas.

- cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\demo\(page)\color\+page.svelte
- Tableaux dans cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\demo\components\color\ (events, schedules, compteurs, types de champs)

Aucun brief n'écrit dans `demo/(page)/color/` ni dans `demo/components/color/`. La nouvelle page est une route sœur, banc de test rempli au fil des briefs. Voir [la page démo](./GTA-1963-08-colors-dynamic---page-demo-couleurs.md).

### Hors de ce ticket

Le thème générique cronexia-gta-front-v2\app\src\config\color\const\generic-colors-from-theme.const.ts (tokens CSS) reste la source des teintes génériques.

---
---
---

## Ordre d'exécution

1. [Base](./GTA-1963-02-colors-dynamic---database-adjusts.md)
2. Seeds — [partagés](./GTA-1963-03-colors-dynamic---seeds-partages.md), [dev](./GTA-1963-04-colors-dynamic---seeds-dev.md), [demo](./GTA-1963-05-colors-dynamic---seeds-demo.md), [demo-arte](./GTA-1963-06-colors-dynamic---seeds-demo-arte.md)
3. [Utilitaire de couleurs dérivées](./GTA-1963-07-colors-dynamic---utilitaire-couleurs-derivees.md)
4. [Page démo, coque vide](./GTA-1963-08-colors-dynamic---page-demo-couleurs.md)
5. [Audit des composants](./GTA-1963-09-colors-dynamic---audit-composants.md)
6. [Composants normalisés](./GTA-1963-10-colors-dynamic---composants-normalises.md) — onglet « Composants »
7. [Palette, données](./GTA-1963-11-colors-dynamic---palette.md) — onglet Palette
8. Contextes, un par un. Chacun consomme la pastille et le catalogue déjà créés, et remplit son onglet. Les consts en dur du contexte sont retirées dans ce brief, une fois le champ branché.

---
---
---

## Travaux préliminaires

- [02 — Base](./GTA-1963-02-colors-dynamic---database-adjusts.md) — `ColorPalette` (`isPalette` compris) + colonne `color` sur les tables métier, une migration
- [03 — Seeds partagés](./GTA-1963-03-colors-dynamic---seeds-partages.md) — `01-required` et `02-recommended`
- [04 — Seeds dev](./GTA-1963-04-colors-dynamic---seeds-dev.md) — `seeds-new/50-dev`
- [05 — Seeds demo](./GTA-1963-05-colors-dynamic---seeds-demo.md) — `seeds-new/25-demo`
- [06 — Seeds demo-arte](./GTA-1963-06-colors-dynamic---seeds-demo-arte.md) — `seeds-new/26-demo-arte`
- [07 — Utilitaire](./GTA-1963-07-colors-dynamic---utilitaire-couleurs-derivees.md) — un hex vers texte, fond, contour, thème sombre

---
---
---

## Page démo et composants

Avant les contextes, pour rester DRY.

- [08 — Page démo](./GTA-1963-08-colors-dynamic---page-demo-couleurs.md) — route sœur `demo/(page)/color-dynamic/`, un onglet par contexte + onglet « Composants », mode un onglet ou tout afficher
- [09 — Audit](./GTA-1963-09-colors-dynamic---audit-composants.md) — recenser `Badge`, `Pill`, pastilles métier, sélecteur hex ; décider ce qui reste
- [10 — Composants normalisés](./GTA-1963-10-colors-dynamic---composants-normalises.md) — catalogue `ColorPalette` et pastille unique, montrés dans l'onglet « Composants »

---
---
---

## Contextes

Même squelette dans chaque brief : stockage, seeds (renvoi), champ Nest / GraphQL, queries front-v2, rendu via le brief 10, onglet démo, tests. L'inventaire des pages métier se fait à l'exécution du brief.

- [11 — Palette, données](./GTA-1963-11-colors-dynamic---palette.md) — CRUD, `findMany` filtré `isPalette: true`, alimentation de `InputColorPalette`
- [12 — Cycles](./GTA-1963-12-colors-dynamic---cycles.md)
- [13 — Horaires](./GTA-1963-13-colors-dynamic---schedules.md)
- [14 — Plages horaires](./GTA-1963-14-colors-dynamic---plages-horaires.md) — type, surcharge optionnelle sur le détail
- [15 — Events](./GTA-1963-15-colors-dynamic---events.md) — absences comprises
- [16 — Workflows](./GTA-1963-16-colors-dynamic---workflows.md) — couleur de la définition
- [17 — Statuts et types de workflow](./GTA-1963-17-colors-dynamic---workflow-statuts.md) — lignes `ColorPalette`, `isPalette` false
- [18 — Rôles](./GTA-1963-18-colors-dynamic---roles.md) — `UserProfile.color`
- [19 — Compteurs](./GTA-1963-19-colors-dynamic---compteurs.md)
- [20 — Types de champs](./GTA-1963-20-colors-dynamic---types-de-champs.md) — lignes `ColorPalette`, `isPalette` false, pas une colonne sur `ResourceField`
- [21 — Types de journée](./GTA-1963-21-colors-dynamic---types-de-journee.md) — AM / Day / PM, `isPalette` false
- [22 — Types de demande](./GTA-1963-22-colors-dynamic---types-de-demande.md) — `isPalette` false
- [23 — Pointages](./GTA-1963-23-colors-dynamic---pointages.md) — Entrée / Sortie, `isPalette` false, pas chaque ligne `Clocking`
- [24 — Droits](./GTA-1963-24-colors-dynamic---droits.md)
- [25 — Menus](./GTA-1963-25-colors-dynamic---menus.md) — `isPalette` false, pas une colonne sur `MenuLink`
- [26 — Vacances et jours de calendrier](./GTA-1963-26-colors-dynamic---vacances-scolaires.md) — zones A / B / C et types de jours, `isPalette` false
