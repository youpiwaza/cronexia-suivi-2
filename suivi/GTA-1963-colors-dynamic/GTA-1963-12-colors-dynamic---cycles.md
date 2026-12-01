# Couleurs dynamiques — cycles

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonne : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Seeds qui attendent ce hex : [04](./GTA-1963-04-colors-dynamic---seeds-dev.md), [05](./GTA-1963-05-colors-dynamic---seeds-demo.md), [06](./GTA-1963-06-colors-dynamic---seeds-demo-arte.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

`Cycle.color` seulement. Pas de ligne `ColorPalette`. Pas de couleur sur `CycleOnSchedule` ni `CycleOnResource`.

---
---
---

## Défaut

Aucune palette cycle dans le front. Le catalogue peint les horaires du cycle, pas le cycle.

Un seul hex pour toutes les lignes, pas de couleur par code. Y compris `CREPOS` : le repos reste la couleur des horaires du cycle, brief [13](./GTA-1963-13-colors-dynamic---schedules.md).

Hex : `#24591C`. C'est `textCss` de `REFERENCE_SCHEDULE.green` dans `colors-schedules.const.ts`, le saturé clair de la catégorie `work` (défaut horaire). On ne crée pas de teinte.

`color` null au rendu : le même hex. Le sélecteur peut laisser le champ vide, l'affichage ne reste pas incolore.

---
---
---

## Seeds

Écrire `#24591C` sur chaque `create` de cycle. Rien sur les liens cycle–horaire.

| Jeu | Fichier | Codes |
| --- | --- | --- |
| dev | `seeds-new/50-dev/cycle/cycles.dev.seed.ts` | `CYCLE_2X8`, `CJOUR`, `CJOURTT`, `CREPOS`, `CFIX7H1`, `CFIX7H2` |
| demo | `seeds-new/25-demo/cycle/cycles.demo.seed.ts` | `CFIX35H`, `CVAR39HP`, `CVAR40HP`, `CVAR39HT`, `CVAR40HT`, `CJOUR` |
| demo-arte | `seeds-new/26-demo-arte/cycle/cycles.demo.seed.ts` | `CFIX35H`, `CVAR39H`, `CVAR40H`, `CJOUR` |

Pas de recopie d'un jeu dans l'autre. `CJOUR` est dans les trois, avec le même hex.

---
---
---

## Back

Module déjà en place : `app/src/cycles/`. Ajouter le scalaire, pas un module neuf.

- `models/cycle.model.ts` — `color` nullable, après `userGroup`
- `dto/create-cycle.input.ts` et `create-many-cycles.input.ts` — optionnel. S'il est envoyé, `@Matches` `#` + 6 hex. `UpdateCycleInput` hérite du create
- `where-cycle.input.ts` et `order-by-cycle.input.ts` — même place que les autres scalaires

Pas de relation nouvelle. Pas de nested DTO.

---
---
---

## Front

Query déjà utilisée par le dossier salarié : `app/src/lib/graphql/cycles/queries/cycles.ts`, servie par `routes/api/cycles/+server.ts`. Ajouter `color` sur le cycle, et sur le cycle imbriqué dans `cycleOnSchedules`.

À l'exécution, l'ajouter aux autres sélections qui affichent un libellé de cycle. Une sélection qui ne fait que générer des jours n'en a pas besoin.

Constante du défaut, un seul endroit : `#24591C`. Résolution : `color` valide, sinon cette constante. Hex invalide : comme vide. Spec de cette fonction, sans `$typesGraphql`, pas dans `test.exclude`.

`InputCycle.svelte` — le dropdown est une chaîne HTML, pas un composant. Le libellé reste `labelLong`. Devant, un point dont le style vient de `getColorInlineStyle(colorConfigFromHex(...))` (`cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`, `cronexia-gta-front-v2/app/src/_utility/color/function/get-color-inline-style.ts`), le même calcul que `Badge`. Pas une seconde pastille. `CycleItem` porte `color?: string | null`.

---
---
---

## Onglet Cycles

Panneau `cycles` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

`GET /api/cycles`. Une pastille `Badge` par cycle : contenu `code`, `title` = `labelShort`, `hex` = couleur résolue. Liste vide ou erreur : le dire, pas de fixture à la place.

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- Maquette `admin/cycles/+page.svelte` et `cycle-catalog/` : données fixes, pas de `color` sur `CycleCatalogItem`. `CycleCatalogDetail.svelte`, `CycleCatalogPreview.svelte` et `CycleCatalogTable.svelte` peignent l'horaire. Le basculement vers le hex est le brief [13](./GTA-1963-13-colors-dynamic---schedules.md).
- Brun `#66514A` du type de champ `CyclePicker` : brief [20](./GTA-1963-20-colors-dynamic---types-de-champs.md). Ce n'est pas la couleur d'un cycle.
- Consts horaires : brief [13](./GTA-1963-13-colors-dynamic---schedules.md). On ne retire pas `REFERENCE_SCHEDULE.green` ici, le seed ne fait que reprendre son hex.
- L'agent ne lance pas `bun run test`.
