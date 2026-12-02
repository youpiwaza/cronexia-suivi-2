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

- Brun `#66514A` du type de champ `CyclePicker` : brief [20](./GTA-1963-20-colors-dynamic---types-de-champs.md). Ce n'est pas la couleur d'un cycle.
- Consts horaires : brief [13](./GTA-1963-13-colors-dynamic---schedules.md). On ne retire pas `REFERENCE_SCHEDULE.green` ici, le seed ne fait que reprendre son hex.
- L'agent ne lance pas `bun run test`.

## Fait — maquette catalogue

Intégration seulement. Les cycles restent en fixture. Pas d'appel `GET /api/cycles`. `CyclePicker`, `colors-schedules.const.ts` et `REFERENCE_SCHEDULE` ne sont pas touchés. Le hex de cycle vient de `CYCLE_DEFAULT_COLOR` dans `resolve-cycle-color.ts` (`#C7EBFF`), pas de `#24591C`.

- `CycleCatalogItem.color` : un hex. Les six lignes de `cycle-catalog-fixture.ts` et un cycle vierge reçoivent `CYCLE_DEFAULT_COLOR`. Une copie garde le hex de la source.
- `/admin/cycles` et `/_dev/integration/cycles` chargent la palette (`loadSelectorPalette`) et la passent à `CycleCatalogForm` seulement.
- Fiche : `InputColorPalette`, libellé « Couleur du cycle ». Vide autorisé (« Couleur par défaut »). La valeur stockée reste un hex. Le code est un `Badge` (`resolveCycleColor`) dans l'en-tête et à côté du sélecteur.
- Le même `Badge` est sur l'en-tête du détail et dans la colonne Code du tableau. Les pastilles de statut et de modalités restent sur les couleurs du thème.
- Jours du détail, aperçu sur 4 semaines et carrés d'enchaînement : `colorConfigFromHex` puis `getColorInlineStyle` sur `schedule.color.background`, thème compris. Horaire inconnu : pas de teinte en ligne. `CycleCatalogComposition` et `CycleCatalogScheduleList` utilisaient déjà `ScheduleCatalogChip`.

Pas de spec nouvelle. `bun run test` n'a pas été lancé.

---
---
---

## Plan

Déjà en place. On n'y retouche pas.

- Colonne Prisma `color String? @db.VarChar(7)` dans `cronexia-gta-back/app/prisma/schema/cycle.prisma`. Pas de migration.
- `#24591C` sur chaque `create` de `cronexia-gta-back/app/prisma/seeds-new/50-dev/cycle/cycles.dev.seed.ts`, `cronexia-gta-back/app/prisma/seeds-new/25-demo/cycle/cycles.demo.seed.ts` et `cronexia-gta-back/app/prisma/seeds-new/26-demo-arte/cycle/cycles.demo.seed.ts`. Rien sur les liens cycle–horaire.
- L'onglet `cycles` existe déjà dans `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/demo/(page)/color-dynamic/color-dynamic-tabs.ts`.

`cycleOnSchedules.cycle` est un `CycleEntity` (`cronexia-gta-back/app/src/cycle-on-schedules/models/cycle-on-schedule.model.ts`). La liste `cycles` et `cycleOnResources.cycle` sont un `CycleModel`. Le scalaire va sur les deux types, sinon la sélection imbriquée est refusée.

```mermaid
flowchart LR
  prisma["Cycle.color nullable"] --> model["CycleModel"]
  prisma --> entity["CycleEntity"]
  model --> list["GET /api/cycles"]
  entity --> nested["cycleOnSchedules.cycle"]
  list --> resolve["resolveCycleColor"]
  nested --> resolve
  resolve --> dot["Point InputCycle"]
  resolve --> tab["Onglet Cycles"]
```

### 1. Back — scalaire optionnel

Module `cronexia-gta-back/app/src/cycles/`. Le service renvoie déjà les lignes Prisma. Pas de changement de service.

- `models/cycle.model.ts` et `entities/cycle.entity.ts` — `color` nullable, juste après `userGroup`.
- `dto/create-cycle.input.ts` et `dto/create-many-cycles.input.ts` — optionnel, après `userGroup`. S'il est envoyé : `@IsOptional()`, `@IsString()`, `@Matches(/^#[0-9A-Fa-f]{6}$/)`. Même regex locale que `cronexia-gta-back/app/src/color-palette/dto/create-color-palette.input.ts`.
- `dto/update-cycle.input.ts` étend déjà `PartialType(CreateCycleInput)`. On ne l'édite pas.
- `dto/where-cycle.input.ts` — chaîne optionnelle, sans `@Matches`.
- `dto/order-by-cycle.input.ts` — `OrderByEnum` optionnel.

On ne touche pas à `CycleDistinctEnum`, aux DTO nested, ni à `_tests_all_queries`.

### 2. Front — une constante, une fonction pure

À côté des helpers couleur, même forme que `group-palette-swatches.spec.ts` :

- `cronexia-gta-front-v2/app/src/_utility/color/function/resolve-cycle-color.ts`
- `cronexia-gta-front-v2/app/src/_utility/color/function/resolve-cycle-color.spec.ts`

`CYCLE_DEFAULT_COLOR = '#24591C'` n'existe que là. Pas d'import de `REFERENCE_SCHEDULE`. Réutiliser `isHexColor` et `normalizeHexColor` de `color-from-hex.ts`. Hex valide après normalisation : on le renvoie. `null`, `undefined`, chaîne vide, hex invalide : la constante.

La spec couvre ces cas. Sans `$typesGraphql`, sans `vi.mock`, sans copie d'enum. On ne l'ajoute pas à `test.exclude` de `cronexia-gta-front-v2/app/vite.config.ts`. L'agent ne lance pas `bun run test` : demander un passage local de cette spec.

### 3. Sélections GraphQL qui affichent un libellé

`cronexia-gta-front-v2/app/src/lib/graphql/cycles/queries/cycles.ts`, servie par `cronexia-gta-front-v2/app/src/routes/api/cycles/+server.ts` : ajouter `color` sur le cycle et sur `cycleOnSchedules.cycle`. Cette liste alimente `InputCycle` (dossier salarié et historique planning).

Ajouter aussi `color` dans les blocs `cycle { code labelLong }` qui affichent le cycle affecté :

- `cronexia-gta-front-v2/app/src/lib/graphql/resources/queries/getResourceByMatricule.ts`
- `cronexia-gta-front-v2/app/src/lib/graphql/resources/queries/getResourcesByResourceInput.ts`

`resourcesCycleOnResourceByPeriod.ts` reste tel quel : aucun écran ne le lit, c'est la requête d'affectation sur une période. On n'édite pas le `graphql.ts` généré. On ne fait pas passer `color` par `transform-cycles` ni par le catalogue de cycles.

### 4. Point dans `InputCycle`

`cronexia-gta-front-v2/app/src/routes/components/common/form/cycle/InputCycle.svelte`. `CycleItem` porte `color?: string | null`. `cycleRenderer` reste une chaîne HTML. Le libellé reste `labelLong`. Devant, un `span` (pas un `Badge`) dont le style inline est `getColorInlineStyle(colorConfigFromHex(resolveCycleColor(color)))`, le même couple que `Badge.svelte`. Le champ fermé et les lignes du dropdown ont le point. Les appelants typés `{ code, labelLong }` restent valides : l'objet renvoyé par l'API porte `color` à l'exécution.

Pas de spec de composant Svelte.

### 5. Onglet Cycles

`cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/demo/(page)/color-dynamic/+page.server.ts` : garder le chargement palette, et appeler aussi `GET /api/cycles`. Chaque ligne devient `{ code, labelShort, hex: resolveCycleColor(color) }`. Échec ou liste vide : le dire, pas de fixture.

`+page.svelte` : le panneau `cycles` seulement. Une `Badge` par cycle, contenu `code`, `title` = `labelShort`, `hex` = couleur résolue. Les autres panneaux restent « à venir ».

Après coup, ouvrir `/demo/color-dynamic?tab=cycles` : les pastilles montrent les codes, le texte d'erreur ou de liste vide si l'API échoue, les autres onglets inchangés. Le point du dropdown est sur le champ cycle du dossier salarié, à confirmer si la page est accessible.
