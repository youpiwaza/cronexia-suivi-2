# Couleurs dynamiques — pointages

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Seed palette : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

Deux lignes `ColorPalette`, `isPalette` false. Entrée et Sortie. Pas une colonne sur `Clocking`. Le sélecteur ne les montre pas.

Ce n'est pas `demandClocking` du brief [22](./GTA-1963-22-colors-dynamic---types-de-demande.md). Là, c'est la famille de demande. Ici, c'est le cercle du widget du jour.

---
---
---

## Hex

`colors-clocking.const.ts`. On stocke `avatarBg`, le cercle plein, identique en clair et en sombre. Pas le texte de la carte : il est volontairement plus sombre, et il se dérive.

| Code | Hex | Libellé |
| --- | --- | --- |
| `clockingEntree` | `#16A34A` | Entrée |
| `clockingSortie` | `#6B7280` | Sortie |

Ligne absente : pas de teinte de repli. Il n'y a pas de `default` dans cette palette.

La carte (`card`) n'a pas de second hex. Fond, texte et contour viennent de `colorConfigFromHex` (`cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts`) sur le cercle. Le vert sur vert d'un premier essai n'est pas rejoué à la main.

---
---
---

## Seed

Dans le seed required de `ColorPalette`. `isPalette` false. Pas une recopie dans dev, demo, demo-arte.

`labelShort` = Entrée ou Sortie. `labelLong` = cercle du widget « Mes pointages du jour », pas la demande de pointage, pas chaque ligne `Clocking`.

---
---
---

## Front

FindMany du brief [11](./GTA-1963-11-colors-dynamic---palette.md), `where: { isPalette: false }`, un chargement pour ces deux codes.

`WidgetPointagesDuJour.svelte` est le seul écran. Le cercle garde le hex stocké. La carte prend le `ColorConfig` dérivé. Plus de lecture de `colorsClocking`.

Résolution, sans `$typesGraphql` : hex de la ligne, sinon rien. Spec dans la CI, y compris les deux codes et l'absence de repli.

---
---
---

## Onglet Pointages

Panneau `pointages` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Deux pastilles `Badge`, Entrée et Sortie, `title` = `labelShort`. Le hex affiché est celui du cercle. Liste vide ou erreur : le dire.

Pas de formulaire d'édition. Pas une liste de pointages.

---
---
---

## Hors de ce brief

- Demande de surcharge de pointage : [22](./GTA-1963-22-colors-dynamic---types-de-demande.md), code `demandClocking`.
- `colors-clocking.const.ts` reste exporté. Le widget n'y lit plus.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
