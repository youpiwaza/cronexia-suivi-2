# Couleurs dynamiques — seeds demo-arte

Brief d'exécution des couleurs propres au jeu demo-arte. Règles de repli : [GTA-1963-03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Schéma : [GTA-1963-02](./GTA-1963-02-colors-dynamic---database-adjusts.md).

Périmètre : `cronexia-gta-back/app/prisma/seeds-new/26-demo-arte/`. Pas de Nest, pas de GraphQL, pas de front. Pas de migration, pas de génération du client Prisma, pas de lancement des seeds : le reset complet de la stack se fait à la main.

On ne recopie pas les seeds partagés, ni les couleurs du jeu demo. Les codes ne sont pas les mêmes. Couleur propre, sinon catégorie, sinon `default`. Hex saturé du bloc `light`. Si le repli n'est qu'un token de thème, le brief du contexte fournit le hex.

---
---
---

## Horaires

Fichier : `26-demo-arte/schedule/schedules.demo.seed.ts`. Source : `colors-schedules.const.ts`.

Aucun de ces codes n'est dans `custom`. Les entrées `HVAR8HP`, `HVAR7HP`, `HVAR8HT` et `HVAR7HT` appartiennent au jeu demo. On ne les reporte pas sur `HVAR8H` ni `HVAR7H`.

Catégorie selon `type` :

- `rest` — `REPOS` (hex dans `REFERENCE_SCHEDULE.rest`)
- `work` — `HVAR8H`, `HVAR7H`, `HJOUR`, `HFIX7HT` (hex dans `REFERENCE_SCHEDULE.green`)

`HFIX7HT` reste en catégorie `work`. Le suffixe `HT` ne change pas le `type` seedé.

---
---
---

## Plages

Fichier : `26-demo-arte/schedule/schedule-shift-detail.demo.seed.ts`.

`ScheduleShiftDetail.color` reste null. L'affichage prend la couleur du `ScheduleShiftType`, posée dans les seeds partagés après le brief [plages](./GTA-1963-14-colors-dynamic---plages-horaires.md).

---
---
---

## Cycles

Fichier : `26-demo-arte/cycle/cycles.demo.seed.ts`. Codes : `CFIX35H`, `CVAR39H`, `CVAR40H`, `CJOUR`.

Pas de palette cycle dans le front. Le brief [cycles](./GTA-1963-12-colors-dynamic---cycles.md) fixe le défaut. Ce seed l'écrit sur les quatre lignes. `cycle-on-schedule.demo.seed.ts` ne porte pas de couleur.

---
---
---

## Hors de ce brief

- Pas d'event propre à demo-arte. `events-aggregation.demo.seed.ts` n'a pas de colonne `color`. Le catalogue recommended est dans [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). L'event `RET` est dans le jeu demo : [05](./GTA-1963-05-colors-dynamic---seeds-demo.md).
- Rôles : [18](./GTA-1963-18-colors-dynamic---roles.md).
- Resources, instances de workflow, valeurs d'horaires (`schedule-values.demo.seed.ts`) : pas de colonne `color`.
