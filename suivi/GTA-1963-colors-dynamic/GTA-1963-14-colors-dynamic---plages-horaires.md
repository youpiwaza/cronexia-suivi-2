# Couleurs dynamiques — plages horaires

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonnes : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Seed des types : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Détails laissés vides : [04](./GTA-1963-04-colors-dynamic---seeds-dev.md), [05](./GTA-1963-05-colors-dynamic---seeds-demo.md), [06](./GTA-1963-06-colors-dynamic---seeds-demo-arte.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

Deux colonnes. `ScheduleShiftType.color` est la couleur du type. `ScheduleShiftDetail.color` est une surcharge optionnelle. L'affichage prend le détail s'il a un hex valide, sinon le type. On ne copie pas la couleur du type sur chaque détail.

Pas de ligne `ColorPalette`.

---
---
---

## Hex des types

La frise de `ScheduleCatalogRanges.svelte` peint déjà chaque code avec une teinte de thème, variante `subtle`. Le hex stocké est le `text-emphasis` clair de cette teinte (`theme.css`), pas le fond pastel.

| Code | Teinte actuelle | Hex |
| --- | --- | --- |
| `PRES_INTER` | `danger` | `#b81800` |
| `PLAGE_VAR` | `success` | `#1c6c09` |
| `PLAGE_FIXE` | `primary` | `#073a61` |
| `PLAGE_DEJ` | `secondary` | `#525b75` |
| `ARR_AVA` | `warning` | `#bc3803` |
| `DEP_RET` | `warning` | `#bc3803` |
| `HOR_LIBRE` | `info` | `#005585` |

`ARR_AVA` et `DEP_RET` partagent déjà `warning`. Le même hex est voulu. `#005585` est aussi le télétravail des horaires : autre colonne, même littéral.

Pas de couleur par défaut inventée. Un type sans hex valide ne reçoit pas une teinte de repli.

---
---
---

## Seeds

`seeds-new/02-recommended/schedule/schedule-shift-types.seed.ts` : écrire le hex de la table sur les sept `create`. Commun aux trois jeux. On ne le recopie pas dans dev, demo, demo-arte.

Détails : `color` reste null.

- `50-dev/schedule/schedule-shift-detail.dev.seed.ts`
- `25-demo/schedule/schedule-shift-detail.demo.seed.ts`
- `26-demo-arte/schedule/schedule-shift-detail.demo.seed.ts`

---
---
---

## Back

Modules déjà en place. Ajouter le scalaire, pas un module neuf.

`app/src/schedule-shift-types/` — `color` après `label`, sur le modèle, l'entité, create, createMany, where, orderBy. Optionnel. `@Matches` `#` + 6 hex s'il est envoyé. L'update hérite du create.

`app/src/schedule-shift-details/` — même champ après `timeEnd`. Ce modèle n'a pas les champs d'audit. On n'ajoute que `color`.

Pas de relation nouvelle.

---
---
---

## Front

Pas de dossier GraphQL aujourd'hui. Le créer selon [queries et API](../front---create-queries-and-api.md), code vivant `cronexia-gta-front-v2`.

- `lib/graphql/schedule-shift-type/` et `routes/api/schedule-shift-type/` plus `schedule-shift-types/`
- `lib/graphql/schedule-shift-detail/` et `routes/api/schedule-shift-detail/` plus `schedule-shift-details/`

Les deux findMany renvoient `color`. Le findMany des types renvoie aussi `code` et `label`.

Résolution, sans `$typesGraphql` :

1. hex valide sur le détail
2. sinon hex valide sur le type
3. sinon rien

Spec à côté du fichier, dans la CI, pas dans `test.exclude`.

`ScheduleCatalogRanges.svelte` est la frise vivante, dans la maquette `admin/schedules`. La page charge `GET /api/schedule-shift-types` (les horaires fixture restent locaux, comme la palette au brief [11](./GTA-1963-11-colors-dynamic---palette.md)). La frise et la cellule type passent par `Badge` avec le hex résolu. On retire `TYPE_COLOR`. Le fixture de plages n'a pas de `color` : chaque segment prend la couleur de son type. Liste de types vide : pas de repli sur `danger` / `success` / les autres clés de thème.

---
---
---

## Onglet Plages

Panneau `plages` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Deux blocs :

- les sept types chargés, une pastille `Badge` par code, `title` = `label`, `hex` = `color`
- un exemple local, pas une ligne de base : un détail sans hex reprend le type, un détail `#24591C` garde ce hex même si le type est autre. Les seeds ne créent pas cette surcharge

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- Couleur de l'horaire : [13](./GTA-1963-13-colors-dynamic---schedules.md). Une plage ne reprend pas `Schedule.color`.
- Ancienne page `demo/(page)/color/` : inchangée.
- L'agent ne lance pas `bun run test`.
