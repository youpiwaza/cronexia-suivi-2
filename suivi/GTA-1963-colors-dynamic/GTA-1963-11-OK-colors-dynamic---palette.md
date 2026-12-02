# Couleurs dynamiques — palette, données

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Schéma et seeds : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md), [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Pastille et catalogue : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

Module neuf `ColorPalette`. Le sélecteur ne charge que les lignes `isPalette` true. Le clic écrit le hex stocké. Pas de colonne `color` sur une autre table dans ce brief.

---
---
---

## Back

Suivre [NestJS et GraphQL](../back---implement-crud-in-nestjs-and-graphql.md). Référence de forme : `app/src/configs` (champs d'audit, `code` unique). Cette table n'a aucune relation : pas de DTO nested, pas de `forwardRef`.

Module `app/src/color-palette/`, chargé dans `app.module.ts`.

Champs exposés : `idColorPalette`, `name`, `code`, `labelShort`, `labelLong`, `color`, `isPalette`. Pas les champs d'audit dans le modèle GraphQL.

`color` : `@Matches` `#` + 6 hex, à la création et à la mise à jour. `isPalette` : booléen obligatoire, sans valeur par défaut.

`findMany` accepte `where.isPalette`. Le filtre n'est pas codé en dur dans le resolver : les briefs de config feront `isPalette: false` plus tard. Pas de filtre par préfixe de `code`.

Docs dans `docs/`, args de liste dans `functions/`, exemples de requêtes dans les descriptions. Requête de contrôle dans `_tests_all_queries` : un `findMany` avec `isPalette: true`.

---
---
---

## Front

Suivre [queries et API](../front---create-queries-and-api.md). Le guide cite `cronexia-gta-front`. Le code vivant est `cronexia-gta-front-v2`.

- `app/src/lib/graphql/color-palette/` — `colorPalette.ts`, `colorPalettes.ts`, create, update, delete
- `app/src/routes/api/color-palette/` — findUnique, create, update, delete
- `app/src/routes/api/color-palettes/+server.ts` — findMany

Le findMany du sélecteur envoie `where: { isPalette: true }` et `orderBy: { code: asc }`. Champs lus : `code`, `name`, `labelShort`, `labelLong`, `color`.

Les codes du seed required se trient dans l'ordre de la grille : `palette-0-00` … `palette-2-13` ([brief 03](./GTA-1963-03-colors-dynamic---seeds-partages.md)). 3 rangs, 14 colonnes. La colonne `13` est le gris du rang.

Une fonction pure regroupe ces codes en `SwatchColor[][]`. Fond = `color` stocké. Contour et texte = champs `light` de `colorConfigFromHex` (`cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`, `borderCss`, `textCss`). Code hors format : ignoré, pas de teinte inventée. Pas de passage HSL local. Spec à côté de cette fonction de regroupement, sans `$typesGraphql`, pas dans `test.exclude`.

---
---
---

## Sélecteur

`InputColorPalette.svelte` n'appelle plus `colorPalette()`. Il reçoit les rangs déjà groupés.

Le clic fait toujours `pick` du hex stocké (`color`), pas du contour dérivé. `title` du bouton = `labelShort`.

Chargement dans `admin/events/+page.server.ts`, à côté des events, via `/api/color-palettes`. `EventForm` passe les rangs au sélecteur. Liste vide ou erreur : grille vide, pas de repli sur `colorPalette()`.

`admin/schedules/+page.svelte` est une maquette (horaires en fixture, pas d'appel back). Sa grille recopie le sélecteur (`ScheduleCatalogForm`, `scheduleColorPalette()`). Elle reçoit les mêmes rangs, un seul fetch palette. Les horaires fixture ne viennent pas du back. Au clic, le fixture garde `{ background, border, text }` : les remplir avec la vue claire de `colorConfigFromHex` du hex choisi. Un rendu qui suit le thème (`ScheduleCatalogChip`, l'aperçu dans `cronexia-gta-front-v2/app/src/routes/components/cronexia/event-admin/EventForm.svelte`) appelle `colorConfigFromHex` puis `getColorInlineStyle` (`cronexia-gta-front-v2/app/src/_utility/color/function/get-color-inline-style.ts`), pas ce trio figé. Remplacer la grille locale par `InputColorPalette`, l'aperçu `ScheduleCatalogChip` reste à côté.

Ensuite supprimer `colorPalette()` et `scheduleColorPalette()`. Plus aucun appelant.

---
---
---

## Onglet Palette

Panneau `palette` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Même findMany. Deux blocs :

- `ColorPaletteCatalog` : `name`, `hex` = `color`, `title` = `labelShort`, note = `labelLong`
- `InputColorPalette` sur un hex local, pour vérifier que le clic écrit le fond stocké

Pas de formulaire d'édition des lignes. Les mutations existent pour plus tard. Pas d'écran d'admin dédié.

---
---
---

## Hors de ce brief

- Lignes `isPalette` false : elles sont en base (brief 03) mais aucun écran ne les lit ici. Chaque contexte les chargera par `code`.
- `Schedule.color`, `Event.color` et le remplacement des consts : briefs 13 et 15. Ici le clic écrit seulement la valeur du champ déjà branché (event) ou le fixture (horaire).
- Spec Svelte de `InputColorPalette` : le composant peut tirer `color-config` / `$typesGraphql`. Pas de spec de composant. L'agent ne lance pas `bun run test`.
