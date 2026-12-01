# Couleurs dynamiques — utilitaire de couleurs dérivées

Brief d'exécution front. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md).

Un hex stocké devient texte, fond, contour, en thème clair et en thème sombre. Pas de seed, pas de Nest, pas de remplacement des consts `colors-*.const.ts`. Seul l'aperçu du sélecteur événement est branché. Les autres pages attendent leur brief.

---
---
---

## Fichiers

- Recette : `cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`
  - `colorConfigFromHex` — seul calcul. `ColorConfig` : `light` et `dark`, champs `textCss`, `bgCss`, `borderCss`. Clair : le hex stocké est le fond. Sombre : même teinte, fond foncé, texte clair.
  - `swatchColorFromHex` — même fichier. Relit le trio clair (`background`, `border`, `text`). Pas une seconde recette.
  - `normalizeHexColor` et `isHexColor` — `#` + 6 hex. Vide ou invalide : `null`. Pas de teinte de repli. Le bouton « couleur par défaut » reste à la charge de l'appelant.
- Thème : `cronexia-gta-front-v2/app/src/_utility/color/function/get-color-inline-style.ts` (`getColorInlineStyle`, selon `isDarkTheme()`). `getColorPresentation` consomme le même `ColorConfig`.
- Aperçu branché : `cronexia-gta-front-v2/app/src/routes/components/cronexia/event-admin/EventForm.svelte`. Le chip suit le thème. La grille du sélecteur et l'enregistrement du hex ne sont pas ici.
- Spec : `cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.spec.ts`

Pas de nouvelle palette OKLCH. `colorPalette()` reste dans `color-from-hex.ts` jusqu'au brief [11](./GTA-1963-11-colors-dynamic---palette.md).

---
---
---

## Tests

Spec : `cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.spec.ts`.

Aucun import de `$typesGraphql`, direct ou indirect. La spec reste dans la CI. Elle ne s'ajoute pas à `test.exclude` de `app/vite.config.ts`. Référence : [instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

Cas à couvrir :

- hex valide, majuscules ou minuscules, avec ou sans `#`
- clair : `bgCss` égal au hex stocké, `textCss` et `borderCss` présents et différents du fond
- sombre : `bgCss` plus sombre que le fond clair, `textCss` clair
- vide, `null`, chaîne invalide → `null`
- un gris (`#8A94A3`) et un pastel (`#EAF6EA`) restent lisibles (texte ≠ fond)

L'agent ne lance pas `bun run test`. La commande est à passer depuis `cronexia-gta-front-v2/app/`.

---
---
---

## Hors de ce brief

- Brancher events, horaires, pastilles : briefs de contexte, après les [composants normalisés](./GTA-1963-10-colors-dynamic---composants-normalises.md).
- Supprimer `colorPalette()` : le sélecteur lira les lignes `isPalette` true. Brief [11](./GTA-1963-11-colors-dynamic---palette.md).
- Consts en dur : retirées dans le brief de chaque contexte, une fois le champ branché.
