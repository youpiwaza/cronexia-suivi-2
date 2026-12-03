# Couleurs dynamiques — compteurs

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonne : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Seeds : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md), [04](./GTA-1963-04-colors-dynamic---seeds-dev.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

`CtCounter.color` seulement. Pas de ligne `ColorPalette`. Pas de catégorie : un code a une couleur propre, sinon le défaut. Pas de couleur sur un résultat de compteur ni sur une surcharge.

---
---
---

## Hex

Défaut, pour tout code absent de la table : `#D19E12`. C'est `REF_SECONDARY_HEX` de `theme-more-vibrant.ts`, le doré Material de la référence marque (`#0070C0`). `colorsCounters.default` n'est qu'un token (`--md-sys-color-secondary`). On ne prend pas le texte brun `#3D2A00` : ce n'est pas la teinte.

| Codes | Hex | Source |
| --- | --- | --- |
| `CPDR`, `CPPD`, `CPPA`, `CPSD`, `CPSP` | `#164E8A` | `textCss` light de la famille CP |
| `RTTDR`, `RTTPD`, `RTTPA`, `RTTSD`, `RTTSP` | `#4A1D96` | `counterPalettes.violet` |
| `TTDR`, `TTPD`, `TTPA`, `TTSD`, `TTSP`, `NBTT` | `#0B4F4A` | `counterPalettes.teal` |
| `AST` | `#8A2346` | `counterPalettes.rose` |
| `PTO` | `#0F2D5C` | fond et contour light. Le texte est blanc, on ne le stocke pas |
| `PVA` | `#2F9D2F` | fond et contour light. Le texte est blanc |
| `PTOJ`, `PTOJC` | `#073A61` | `--cronexia-primary-text-emphasis` |
| `PVAJ`, `PVAJC` | `#1C6C09` | `--cronexia-success-text-emphasis` |
| `PRE` | `#9A5A3A` | `REF_TERTIARY_HEX`. `custom.PRE` est le token tertiary |

`PRE` n'est pas dans les jeux demo ni demo-arte.

`color` null au rendu : `#D19E12`. On ne relit pas `colorsCounters.custom`.

---
---
---

## Seeds

Chaque `create` de `CtCounter` sous `seeds-new/02-recommended/counter/`, orchestrés par `_recommended-counters.orchestrator.ts`. Hex de la table, sinon `#D19E12`. Y compris `DEP*`, `RC*` et les compteurs de contraintes. Les `CPT*` de test aussi, s'ils sont créés : défaut, pas une couleur propre.

`counter-PRE.seed.ts` : `#9A5A3A`. Appelé seulement par `prisma/seed-dev.ts`.

---
---
---

## Back

Module déjà en place : `app/src/ct-counters/`. `color` nullable après `labelShort` / `labelLong`.

Modèle, entité, create, createMany, where, orderBy. Les modèles de résultats qui recopient déjà `labelShort` (`counter-results`, compteur groupé par ressource) reçoivent `color` aussi, pour que la pastille n'ait pas à rejoindre le compteur. Optionnel. `@Matches` `#` + 6 hex s'il est envoyé. L'update hérite du create.

---
---
---

## Front

Ajouter `color` à `lib/graphql/counter/queries/ctCounters.ts` (les deux sélections). À l'exécution, aux sélections qui nourrissent une pastille (résultats groupés, admin).

Résolution, sans `$typesGraphql` : hex valide, sinon `#D19E12`. Spec dans la CI.

`CounterBadge.svelte` reste le wrapper (troncature, infobulle). La couleur passe par `Badge` et le hex reçu. Plus de lecture de `getCounterColorAttrs(code)`.

Les appelants qui n'ont que le code doivent recevoir le `color` déjà chargé :

- `CountersTable.svelte`, `CountersPivotTable.svelte`, `CountersByResourceTable.svelte`
- `CounterHomeTile.svelte`
- `CounterWidgetCard.svelte` — la carte entière prend le hex résolu
- `CollectiveScheduleGrid.svelte`
- `AdminEventConstraints.svelte`
- `CodesChipSelect.svelte`

---
---
---

## Onglet Compteurs

Panneau `compteurs` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

`GET /api/counters`. Une pastille par compteur : contenu `code`, `title` = `labelShort`, `hex` résolu. Liste vide ou erreur : le dire. `PRE` n'apparaît qu'avec le seed dev.

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- `colors-counters.const.ts` reste exporté. Les pastilles vivantes n'y lisent plus.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
