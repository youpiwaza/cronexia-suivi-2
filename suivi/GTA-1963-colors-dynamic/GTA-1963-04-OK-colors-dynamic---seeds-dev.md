# Couleurs dynamiques — seeds dev

Brief d'exécution des couleurs propres au jeu dev. Règles de repli : [GTA-1963-03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Schéma : [GTA-1963-02](./GTA-1963-02-colors-dynamic---database-adjusts.md).

Périmètre : `cronexia-gta-back/app/prisma/seeds-new/50-dev/`, plus le compteur `PRE` appelé seulement par `prisma/seed-dev.ts`. Pas de Nest, pas de GraphQL, pas de front. Pas de migration, pas de génération du client Prisma, pas de lancement des seeds : le reset complet de la stack se fait à la main.

On ne recopie pas les seeds partagés (pastilles, configs, events du catalogue recommended, types de plages, workflows, droits).

Couleur propre, sinon catégorie, sinon `default` de la palette du contexte. Hex saturé du bloc `light` quand la const en a un. Si le repli n'est qu'un token de thème, le brief du contexte fournit le hex. Ce seed l'écrit.

---
---
---

## Events extra

Fichier : `50-dev/event/events-extra.dev.seed.ts`.

- `ABSCREDH`, `ABSCREDJ` — hex propre dans `colors-events.const.ts` `custom` (commentaire « dev »).
- `PAN_JOU` — pas d'entrée `custom`. Type `Neutral` : couleur de la catégorie `neutral`, sinon `default` de `colors-events.const.ts`.

---
---
---

## Horaires

Fichier : `50-dev/schedule/schedules.dev.seed.ts`.

Aucun de ces codes n'est dans `colors-schedules.const.ts` `custom` (les `HVAR*` custom sont dans le jeu demo). Couleur de catégorie selon `type` :

- `work` — `FIX_PM_8H`, `FIX_NU_8H`, `FIX_AM_8H`, `VAR_7H`, `FIX7H_1`, `FIX7H_2`. Catégorie `work` (vert, hex dans `REFERENCE_SCHEDULE.green`).
- `rest` — `REPOS`. Catégorie `rest` (hex dans `REFERENCE_SCHEDULE.rest`).
- `remote` — `HVAR7HR`. Catégorie `remote` (`colors.info.subtle`, token). Le hex vient du brief [horaires](./GTA-1963-13-colors-dynamic---schedules.md).

---
---
---

## Plages

Fichier : `50-dev/schedule/schedule-shift-detail.dev.seed.ts`.

`ScheduleShiftDetail.color` reste null. C'est la surcharge optionnelle : l'affichage prend la couleur du `ScheduleShiftType`, posée dans les seeds partagés une fois le brief [plages](./GTA-1963-14-colors-dynamic---plages-horaires.md) fixé. On ne recopie pas cette couleur sur chaque détail.

---
---
---

## Cycles

Fichier : `50-dev/cycle/cycles.dev.seed.ts`. Codes : `CYCLE_2X8`, `CJOUR`, `CJOURTT`, `CREPOS`, `CFIX7H1`, `CFIX7H2`.

Pas de palette cycle dans le front. Le brief [cycles](./GTA-1963-12-colors-dynamic---cycles.md) fixe le défaut. Ce seed l'écrit sur les six lignes. `cycle-on-schedule.dev.seed.ts` ne porte pas de couleur.

---
---
---

## Compteur PRE

Fichier : `seeds-new/02-recommended/counter/counter-PRE.seed.ts`, appelé depuis `prisma/seed-dev.ts` seulement. Pas dans l'orchestrateur recommended, donc pas dans le brief partagé.

`colors-counters.const.ts` `custom.PRE` est un token de thème (`mdTertiaryContainer`), pas un hex. Repli : `default` de cette palette, lui aussi un token. Le hex vient du brief [compteurs](./GTA-1963-19-colors-dynamic---compteurs.md).

Les compteurs de test (`150-post-dev`, `prisma/seeds/counter/CPT*`) ne sont pas dans ce brief.

---
---
---

## Hors de ce brief

- Pastilles, configs, catalogue d'events recommended, types de plages, workflows, droits : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md).
- Horaires et cycles demo / demo-arte, dont les codes `HVAR*` à couleur propre : [05](./GTA-1963-05-colors-dynamic---seeds-demo.md) et [06](./GTA-1963-06-colors-dynamic---seeds-demo-arte.md).
- Rôles : [18](./GTA-1963-18-colors-dynamic---roles.md).
- Instances (`WorkflowResource`, events posés sur une resource, surcharges d'horaire) : pas de colonne `color`.
