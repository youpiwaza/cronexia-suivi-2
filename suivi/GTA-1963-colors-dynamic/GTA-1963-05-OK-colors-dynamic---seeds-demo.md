# Couleurs dynamiques — seeds demo

Brief d'exécution des couleurs propres au jeu demo. Règles de repli : [GTA-1963-03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Schéma : [GTA-1963-02](./GTA-1963-02-colors-dynamic---database-adjusts.md).

Périmètre : `cronexia-gta-back/app/prisma/seeds-new/25-demo/`. Pas de Nest, pas de GraphQL, pas de front. Pas de migration, pas de génération du client Prisma, pas de lancement des seeds : le reset complet de la stack se fait à la main. Le jeu `26-demo-arte` n'est pas édité ici, même quand les fichiers se ressemblent : [06](./GTA-1963-06-colors-dynamic---seeds-demo-arte.md).

On ne recopie pas les seeds partagés. Couleur propre, sinon catégorie, sinon `default`. Hex saturé du bloc `light`. Si le repli n'est qu'un token de thème, le brief du contexte fournit le hex.

---
---
---

## Horaires

Fichier : `25-demo/schedule/schedules.demo.seed.ts`. Source : `colors-schedules.const.ts`.

Couleur propre (`custom`) :

- `HVAR8HP` — `REFERENCE_SCHEDULE.violet`
- `HVAR7HP` — `REFERENCE_SCHEDULE.violetSoft`
- `HVAR8HT` — `REFERENCE_SCHEDULE.blue`
- `HVAR7HT` — `REFERENCE_SCHEDULE.blueSoft`

La couleur propre prime sur le `type`. Ces quatre lignes sont `type` `work` dans le seed. On ne les repeint pas en vert de la catégorie `work`.

Sans entrée `custom`, catégorie selon `type` :

- `REPOS` — `rest` (hex dans `REFERENCE_SCHEDULE.rest`)
- `HJOUR`, `HFIX7HT` — `work` (hex dans `REFERENCE_SCHEDULE.green`)

`HFIX7HT` reste en catégorie `work`. Le suffixe `HT` ne change pas le `type` seedé.

---
---
---

## Plages

Fichier : `25-demo/schedule/schedule-shift-detail.demo.seed.ts`.

`ScheduleShiftDetail.color` reste null. L'affichage prend la couleur du `ScheduleShiftType`, posée dans les seeds partagés après le brief [plages](./GTA-1963-14-colors-dynamic---plages-horaires.md).

---
---
---

## Cycles

Fichier : `25-demo/cycle/cycles.demo.seed.ts`. Codes : `CFIX35H`, `CVAR39HP`, `CVAR40HP`, `CVAR39HT`, `CVAR40HT`, `CJOUR`.

Pas de palette cycle dans le front. Le brief [cycles](./GTA-1963-12-colors-dynamic---cycles.md) fixe le défaut. Ce seed l'écrit sur les six lignes. `cycle-on-schedule.demo.seed.ts` ne porte pas de couleur.

---
---
---

## Event RET

Fichier : `25-demo/event/events.demo.seed.ts`. Un seul event propre à la démo : `RET`, type `Absence`.

Pas d'entrée dans `colors-events.const.ts` `custom`. Catégorie `absence`, sinon `default` de cette palette. Les deux sont aujourd'hui `colors.primary.subtle`. Le hex vient du brief [events](./GTA-1963-15-colors-dynamic---events.md).

---
---
---

## Hors de ce brief

- Pastilles, configs, catalogue d'events recommended, types de plages, workflows, droits : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md).
- Jeu dev : [04](./GTA-1963-04-colors-dynamic---seeds-dev.md).
- Rôles : [18](./GTA-1963-18-colors-dynamic---roles.md).
- Resources, instances de workflow, valeurs d'horaires (`schedule-values.demo.seed.ts`) : pas de colonne `color`.
