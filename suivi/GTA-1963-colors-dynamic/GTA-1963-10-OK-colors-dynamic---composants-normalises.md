# Couleurs dynamiques — composants normalisés

Brief d'exécution front. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Décision : [09](./GTA-1963-09-colors-dynamic---audit-composants.md). Dérivation : [07](./GTA-1963-07-colors-dynamic---utilitaire-couleurs-derivees.md).

Une pastille qui accepte un hex, et un catalogue qui l'affiche. Hex de fixture, pas de GraphQL, pas de seed. Les wrappers métier ne sont pas réécrits ici.

---
---
---

## Pastille

Fichier existant : `cronexia-gta-front-v2/app/src/routes/components/common/badge/Badge.svelte`.

Ajouter `hex` optionnel. Résolution, dans cet ordre :

1. `hex` posé et valide → `colorConfigFromHex` (`cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`). Ce `ColorConfig` passe dans `getColorInlineStyle` (`cronexia-gta-front-v2/app/src/_utility/color/function/get-color-inline-style.ts`). Le thème sombre est la branche `dark`.
2. `hex` absent → `colorOverride`, sinon `color` / `variant` (comportement actuel).
3. `hex` posé mais vide ou invalide → pas de style dérivé. Pas de repli sur `primary`. L'appelant affiche le défaut de son contexte.

`color`, `variant`, `colorOverride`, `shape` (`pill`, `square`, `round`), fond et contour restent. Les trois formes partagent ce `ColorConfig`. Le catalogue et le bloc hex de la démo ne posent pas le fond, le contour ou le texte à partir du hex brut : seul `Badge` reçoit `hex`.

`title` est déjà transmis par `{...rest}`. Pour une ligne de palette, l'appelant pose `title` = `labelShort`. Pas de prop dédiée.

Commentaire ajouté : une ligne `//`, pas un bloc JSDoc. Le JSDoc déjà présent sur `colorOverride` n'est pas converti.

---
---
---

## Catalogue

Nouveau composant, à côté des pastilles, pas dans le formulaire :

`cronexia-gta-front-v2/app/src/routes/components/common/badge/ColorPaletteCatalog.svelte`

Ce n'est pas `InputColorPalette` (sélecteur : grille, saisie, bouton vide). On n'y touche pas. Le brief 11 l'alimentera avec les lignes `isPalette` true.

Props : une liste d'entrées `{ hex, labelShort, labelLong, name }`. Chaque entrée est un `Badge` :

- contenu visible : `name`
- `title` : `labelShort`
- note à côté : `labelLong`
- `hex` passé tel quel à `Badge` (`colorConfigFromHex`, puis `getColorInlineStyle`)

Pas d'appel réseau. Pas de `colorPalette()`. Pas de style inline calculé dans le catalogue.

---
---
---

## Onglet Composants

Page : `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/demo/(page)/color-dynamic/+page.svelte`.

Remplacer « à venir » du seul panneau `composants`. Les autres panneaux restent « à venir ».

Trois blocs, hex en dur :

| Bloc | Contenu |
| --- | --- |
| Thème | Un `Badge` sans `hex`, `color="primary"`, `variant="subtle"`. Le chemin actuel doit rester identique |
| Hex | Même teinte en `pill`, `square` et `round`, le même hex sur `Badge`. Puis un pastel `#EAF6EA`, un gris `#8A94A3`, un hex vide. Le vide n'a pas de fond dérivé |
| Catalogue | Trois entrées de fixture. `labelShort` au survol, `labelLong` en note. Ex. bleu `#2563EB`, le pastel, le gris |

Pas de modification de `demo/(page)/color/`, ni de `CronexiaColorScheme.svelte`, ni des tableaux `demo/components/color/`.

---
---
---

## Hors de ce brief

- Brancher `InputColorPalette` sur `findMany` `isPalette: true` : [11](./GTA-1963-11-colors-dynamic---palette.md).
- Wrappers (`BadgeWorkflowState`, `Event`, `Schedule`, `PlanningPalettePill`, `FieldTypeBadge`, `CounterBadge`, etc.) : brief de leur contexte. Ils appelleront `Badge` avec un hex. Ils ne copient pas le CSS.
- `Pill.svelte` : les nouveaux usages passent par `Badge`. On ne déplace pas les appelants.
- `StatusIconPill`, `ThemeColorPicker` : inchangés.
- Consts `colors-*.const.ts` : retirées dans le brief du contexte, une fois le champ branché.
- Spec de `Badge` : le composant importe `color-config`, qui charge `$typesGraphql`. Pas de spec ici. La dérivation est déjà couverte par `cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.spec.ts`.
