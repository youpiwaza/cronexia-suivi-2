# Couleurs dynamiques — types de journée

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Seed palette : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

Lignes `ColorPalette`, `isPalette` false. Trois codes : `AM`, `Day`, `PM` (`EventTypeDayEnum`). Pas le modèle `CalendarDayType`. Pas une colonne sur l'absence.

Le sélecteur ne les montre pas.

`DayType.svelte` ne redevient pas une pastille. Le texte du créneau reste gris. Seule l'icône porte la couleur.

---
---
---

## Hex

`colors-day-type.const.ts`. Le `textCss` light est le trait du SVG (`svg/day-type/day-type-*.svg`). On stocke ce trait, pas le fond pâle.

| Code | Hex | Libellé |
| --- | --- | --- |
| `AM` | `#4285F4` | Matin |
| `Day` | `#E67E22` | Journée |
| `PM` | `#F1C40F` | Après-midi |

Clé inconnue au rendu : `#B81800`, le `text-emphasis` de `colors.danger.subtle` (`default` de cette palette).

---
---
---

## Seed

Dans le seed required de `ColorPalette`. `isPalette` false. Pas une recopie dans dev, demo, demo-arte.

`labelShort` = le libellé. `labelLong` = note dev : créneau d'absence, pas un type de jour calendaire.

---
---
---

## Front

FindMany du brief [11](./GTA-1963-11-colors-dynamic---palette.md), `where: { isPalette: false }`, un chargement pour ces trois codes.

`DayTypeIcon` : le trait vient du hex stocké. Fond et contour dérivés par `colorConfigFromHex` (`cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`). Plus de lecture de `colorsDayType`.

`DatePeriodCalendar` : le bandeau utilise le même hex.

`DayType.svelte` : texte gris inchangé. `textColor` posé par l'appelant reste prioritaire.

Résolution, sans `$typesGraphql` : hex de la ligne, sinon `#B81800`. Spec dans la CI.

---
---
---

## Onglet Types de journée

Panneau `types-journee` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Trois `DayType`, icône colorée et libellé gris. Pas une pastille `Badge`. Liste vide ou erreur : le dire.

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- Jours fériés, vacances scolaires, `CalendarDayType` : [26](./GTA-1963-26-colors-dynamic---vacances-scolaires.md).
- `colors-day-type.const.ts` reste exporté. L'icône n'y lit plus.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
