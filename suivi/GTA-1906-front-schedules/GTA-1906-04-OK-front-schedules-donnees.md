# Données — catalogue des horaires

Brief d'exécution. Découpage : [GTA-1906-01](./GTA-1906-01-front-schedules.md). Composants : [03](./GTA-1906-03-front-schedules-composants-reutilisables.md). Plafonds : [02](./GTA-1906-02-front-schedules-text-length-constraints.md).

Remplacer la fixture par le modèle `Schedule` du back, derrière un mapper. Les pages restent sur la fixture : l'accueil est le brief 05, la fiche le brief 06. Ce brief livre les queries, les routes, les mutations et le mapper.

---
---
---

## Ne pas élargir la liste partagée

`GET /api/schedules` sert le planning, les workflows, les anomalies et la démo couleurs. La query est `schedulesQuery` dans `cronexia-gta-front-v2/app/src/lib/graphql/schedules/queries/schedules.ts`. On n'y ajoute pas les plages ni les paramètres.

`/api/schedule`, `/api/schedule/create`, `/api/schedule/update-many` et `/api/schedule/delete` affectent un horaire déjà existant à une ressource. Ils ne créent pas l'horaire. On n'y touche pas.

---
---
---

## Sélections catalogue

Nouvelles fonctions, à côté des queries actuelles. Pas d'enum importé depuis `$typesGraphql` : les champs sont des chaînes dans la query.

Liste, pour le tableau et le panneau (brief 05) :

- scalaires déjà lus par `schedulesQuery` : `idSchedule`, `code`, `labelShort`, `labelLong`, `type`, `isManagedByDay`, pointages `theoreticalClocking1` à `theoreticalClocking4`, `userGroup`, `color`, `calc_theoricalClockingsNumber`, `calc_hoursForAM`, `calc_hoursForPM`, `calc_hoursForDay`
- `timeManagementMethods { idResourceEnumStrVal value }`

Le champ résolu `timeManagementMethods` est déjà sur le back (`schedules.resolver.ts`). Tableau vide : toutes les modalités.

Fiche, `schedule(code: …)` dans `queries/schedule.ts`, plus :

- `scheduleShiftDetails` : `idScheduleShiftDetail`, `timeStart`, `timeEnd`, `eventIfPresenceIsAnomaly`, `eventIfAbsenceIsAnomaly`, `scheduleShiftType { code label }`, `eventIfPresence { code }`, `eventIfAbsence { code }`
- `scheduleNbrVals` : `idScheduleNbrVal`, `value`, `effectDate`, `scheduleReference { code }`

Référentiel des modalités, une fois : `resourceEnum` de nom `resourceTimeManagementMethod`, valeurs `idResourceEnumStrVal` et `value`. Le formulaire en a besoin pour envoyer des ids, pas des libellés.

---
---
---

## Routes

Sous `cronexia-gta-front-v2/app/src/routes/api/schedules/catalog/`, même gabarit que `api/schedules/+server.ts` (`handleGraphQLResponse`, `handleApiError`).

| Route | Rôle |
| --- | --- |
| `GET /api/schedules/catalog` | Liste catalogue |
| `GET /api/schedules/catalog?code=` | Une fiche. Un seul critère, comme `api/schedule` |
| `POST /api/schedules/catalog` | `createSchedule` |
| `POST /api/schedules/catalog/update` | `updateSchedule` |
| `POST /api/schedules/catalog/delete` | `deleteSchedule` |

Les mutations n'existent pas encore dans `lib/graphql/schedules/mutations/`. Les écrire au même format que les queries (chaîne GraphQL). `createSchedule`, `updateSchedule` et `deleteSchedule` sont déjà dans `cronexia-gta-back/app/src/schedules/schedules.resolver.ts`.

`create` et `update` acceptent `timeManagementMethodIds`. Tableau vide : toutes les modalités. À l'update, la liste entière est remplacée. Les plages et les `scheduleNbrVals` passent par les champs imbriqués déjà prévus sur l'input, ou par les mutations dédiées. Côté front, `schedule-shift-detail` a déjà create / update / delete. `schedule-nbr-val` n'a pas de dossier graphql : ajouter create, update et delete, le back les expose (`schedule-nbr-vals.resolver.ts`).

Une erreur GraphQL remonte telle quelle. `CRO_STR_000000001` (`{field} ne doit pas dépasser {maxChars} caractères.`) n'est pas réécrite.

---
---
---

## Mapper

Fichier : `cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule-catalog/schedule-catalog-map.ts`.

Il produit le type déjà consommé par les vues (`ScheduleCatalogItem`), plus `idSchedule`. Il n'importe pas `to-schedule-display-model.ts` : ce fichier importe `ScheduleTypeEnum` en valeur depuis `$typesGraphql`.

Lecture :

| Back | Vue |
| --- | --- |
| `type` `work` / `remote` / `rest` | `kind` `WORK` / `REMOTE_WORK` / `REST`. Autre valeur : `WORK` |
| `userGroup` vide | `Tous` (`SCHEDULE_GROUP_ALL`) |
| `color` hex | `scheduleColorFromHex`. Absent ou invalide : la catégorie via `resolveScheduleColor`, puis le même swatch |
| `theoreticalClocking1`…`4` | `clockings` en `HH:mm`. Une heure `HH:mm:ss` est coupée aux minutes. Zéro, deux ou quatre heures |
| Deux heures | index 1 et 4 (arrivée et départ). Les champs 2 et 3 sont vides |
| `isManagedByDay` vrai | `clockings` vide, même si des heures sont encore en base. Le mode « géré par jour » vient de cette liste vide |
| `timeManagementMethods` vide | `managements: ['ALL']` |
| valeur `En heures avec pointages théoriques` | `THEORETICAL_HOURS` |
| valeur `En heures avec pointages réels` | `CLOCKINGS` |
| valeur `En jours` | `DAYS` |
| valeur `Dirigeants` | `EXECUTIVES` |
| valeur inconnue | ignorée. S'il n'en reste aucune : `['ALL']` |
| plage | `ScheduleRange`. Heures en `HH:mm`. `type` = code du `scheduleShiftType`. Événement absent : `null` |
| `scheduleNbrVals.value` | minutes entières vers `h:mm`, regroupées par code de `scheduleReference` (`PRESENCE_MIN`, `PRESENCE_MAX`, `REPAS_MIN`, `REPAS_MAX`, `TT_THEORIQUE`, `ABS_AM`, `ABS_PM`, `ABS_JOUR`). Un autre code est ignoré |

Pas de colonne « actif ». Le mapper pose `active: true`. La case de la maquette n'est pas envoyée.

Écriture, l'inverse. `ALL` ou liste vide : `timeManagementMethodIds: []`. Sinon les ids du référentiel. Mode deux pointages : heures 1 et 4, 2 et 3 à null. Quatre pointages : les quatre. Géré par jour ou repos : `isManagedByDay` vrai seulement pour « géré par jour », les quatre heures à null. `color` : le hex stocké (celui que `scheduleCatalogHex` relit), pas le pastel dérivé.

`calc_*` sont lus pour être disponibles. L'écran continue de calculer la durée depuis `clockings` tant que le brief 07 ne dit pas le contraire.

---
---
---

## Plafonds

Helper : `cronexia-gta-front-v2/app/src/_utility/strings/string-max-lengths.ts`.

Il lit `cronexiaConfig` (déjà chargé dans le layout, `250-load-cronexia-config.ts`).

| Config | Défaut |
| --- | --- |
| `STRING___CODE___MAX_LENGTH` | 10 |
| `STRING___LABEL_SHORT___MAX_LENGTH` | 50 |
| `STRING___LABEL_LONG___MAX_LENGTH` | 100 |

Ligne absente, ou `valueNbr` absent ou invalide : le défaut. Le contrôle back reste la référence.

Seul touché dans le formulaire : les trois `InputText` Code, Libellé court et Libellé long de `ScheduleCatalogForm.svelte`, attribut `maxlength`. Le reste du formulaire est le brief 07.

---
---
---

## Hors de ce brief

- `ScheduleCatalogTiles` et l'audit des composants : [03](./GTA-1906-03-front-schedules-composants-reutilisables.md).
- Brancher `/admin/schedules` et retirer la fixture de la page : brief 05. Route : `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/schedules/`.
- Route `[code]`, onglets, toolbar : brief 06.
- Disables, plages, paramètres à l'écran : briefs 07, 08, 09. Ils appellent les fonctions de ce brief.
- Seeds, schéma Prisma, message `CRO_STR_000000001` : déjà en place ([02](./GTA-1906-02-front-schedules-text-length-constraints.md)).

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

Specs à côté du fichier, dans la CI :

- `schedule-catalog-map.spec.ts` : type, groupe vide, hex, deux et quatre pointages, `isManagedByDay`, modalités vides et les quatre libellés, plage, minutes vers `h:mm`, et l'écriture inverse. Chaînes en dur dans la spec. Pas d'import de `$typesGraphql`, pas de `vi.mock`, pas de copie d'enum généré.
- `string-max-lengths.spec.ts` : les trois défauts, une valeur lue, une valeur absente ou invalide.

`schedule-catalog-view.spec.ts` reste dans la CI.

Si une spec charge un enum runtime depuis `$typesGraphql`, l'ajouter en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
