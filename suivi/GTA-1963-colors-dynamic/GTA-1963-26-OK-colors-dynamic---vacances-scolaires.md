# Couleurs dynamiques — vacances et jours de calendrier

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonnes : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Seed : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md). Event : [15](./GTA-1963-15-colors-dynamic---events.md).

Quatre lignes `ColorPalette`, `isPalette` false, pour les zones de vacances scolaires. Pas une colonne sur `CalendarDay` ni `CalendarDayType`. Le sélecteur ne les montre pas.

Un type de jour n'a pas de ligne. Sa couleur est celle de l'événement qu'il porte. Sans événement, la rotation de tokens de thème reste en place.

`AM` / `Day` / `PM` restent le brief [21](./GTA-1963-21-colors-dynamic---types-de-journee.md).

---
---
---

## Zones

`colorsCalendarSchoolHolidayZones` dans `color-config.ts`. Le clair est un `rgba`, le sombre un `color-mix` vers un token. `VarChar(7)` ne porte pas l'alpha. On stocke le RGB plein du clair.

| Code | Hex | Libellé |
| --- | --- | --- |
| `holidayZoneA` | `#3B82F6` | Zone A |
| `holidayZoneB` | `#10B981` | Zone B |
| `holidayZoneC` | `#F59E0B` | Zone C |
| `holidayZoneAll` | `#9CA3AF` | Toutes zones |

`labelLong` : vacances scolaires. Le fond est ce hex à 15 %, la bordure à 50 %. Pas un `CalendarDayType`. Pas le filtre `all` de l'API vacances.

Zone inconnue : `holidayZoneAll`. Cette ligne absente aussi : pas de teinte inventée.

Le sombre ne reprend plus `--cronexia-info`, `--cronexia-success`, `--cronexia-warning` ni `--cronexia-secondary-color`. Les deux thèmes peignent le même hex, aux mêmes opacités. La zone garde sa teinte.

---
---
---

## Types de jour

`buildCalendarDayTypeColors` dans `routes/functions/cronexia/calendar/calendar-day-type-colors.ts`.

L'événement a un hex : celui résolu par le brief 15 (`color` valide, sinon la catégorie). `main`, fond et texte viennent de `colorConfigFromHex` (`cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`). Plus d'appel à `resolveEventColorConfig`.

Pas d'événement : la rotation actuelle, inchangée. Index = rang dans la liste triée par `name`, événements compris. Tokens, dans l'ordre :

1. `--cronexia-danger`
2. `--cronexia-warning`
3. `--cronexia-success`
4. `--md-sys-color-primary`
5. `--md-sys-color-tertiary`
6. `--md-sys-color-secondary`

Fond = `color-mix` 16 % du token, comme aujourd'hui. Ces tokens suivent la marque et le thème sombre. On ne les fige pas en hex.

---
---
---

## Seed

Les quatre zones vont dans le seed required de `ColorPalette`. `isPalette` false. Pas une recopie dans dev, demo, demo-arte.

Les types de jour restent le seed calendrier existant. On n'y ajoute pas de couleur. `cronexia-gta-back/app/prisma/seeds/calendars/calendar.seed.ts`.

---
---
---

## Front

Un `findMany` `isPalette` false, les quatre codes. Pas un appel par case.

`getSchoolHolidayZoneBackground` et `getSchoolHolidayZoneBorderColor` lisent ces hex. Fond `rgba` à 0,15. Bordure `rgba` à 0,5. `getZoneColor`, `getZoneBorderColor` et `applySchoolHolidayStyling` (`calendrier-annuel/calendar-day-utils.ts`) passent par là. Le calendrier annuel n'appelle pas encore ce style : le chemin est quand même branché.

Fonction pure hex + opacité → `rgba`, et zone → hex avec repli `holidayZoneAll`. Spec à côté, sans `$typesGraphql`, dans la CI.

Query `lib/graphql/calendar-day-type/queries/calendarDayTypes.ts` : ajouter `color` et `isTravelling` sur l'événement. La résolution du brief 15 s'en sert quand `color` est null. `buildCalendarDayTypeColors` reçoit le hex déjà résolu, ou rien. Il n'importe plus `$typesGraphql`. Spec de la branche hex dans la CI. La rotation de tokens n'a pas de spec.

`CalendarDetail.svelte` est l'écran qui peint les types.

---
---
---

## Onglet Vacances

Panneau `vacances` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Deux groupes.

Zones : pastille `Badge` du hex stocké, `title` = `labelShort`, et à côté le voile tel que le calendrier le peint (fond 15 %, bordure 50 %). Liste vide ou erreur : le dire.

Types : `GET /api/calendar-day-types`. Une pastille par type, hex de l'événement, libellé du type, `title` = code de l'événement. Un type sans événement montre le token de son rang, pas un hex inventé.

Pas de formulaire.

---
---
---

## Hors de ce brief

- Pas de colonne `color` sur `CalendarDay` ni `CalendarDayType`.
- `colorsCalendarSchoolHolidayZones` reste exporté. Les helpers de zone n'y lisent plus.
- La rotation de tokens d'un type sans événement reste dans `calendar-day-type-colors.ts`.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
