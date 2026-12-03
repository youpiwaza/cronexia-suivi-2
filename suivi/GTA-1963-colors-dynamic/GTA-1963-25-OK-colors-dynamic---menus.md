# Couleurs dynamiques — menus

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonnes : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Seed : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md).

Aucune ligne `ColorPalette`. Aucune colonne `color` sur `MenuLink`, `MenuNode`, ni `MenuLinkOnUserProfile`.

`colors-menus.const.ts` reste la source. Chaque valeur est un token de thème, ou un renvoi vers `primary` / `secondary` / `danger`. Le sombre du chrome est un `color-mix` avec `primary`, pas un sombre dérivé d'un hex clair. Un hex stocké figerait une marque et changerait le sombre.

Le brief [03](./GTA-1963-03-colors-dynamic---seeds-partages.md) laissait ce choix ici. Il est tranché : pas de seed menu.

---
---
---

## Ce qui reste dans la const

`cronexia-gta-front-v2/app/src/config/color/const/colors-menus.const.ts`.

| Clé | Rôle | Valeur |
| --- | --- | --- |
| `chrome` | Fond toolbar et filtres repliés | `surface`, `on-surface`, `outline-variant`. Sombre : `color-mix` de `primary` |
| `separator` | Filet vertical | `outline-variant`. Sombre : `color-mix` de `primary` |
| `filter.icon` | Icônes population / personne / calendrier | `primary` |
| `filter.chip` | Texte des chips | `on-surface` |
| `toolbar.*` | Rôle du bouton, pas une teinte propre | `primary`, `secondary` ou `danger`, plus `background` |

Rôles toolbar, inchangés :

| Bouton | Clé thème | Fond |
| --- | --- | --- |
| `add`, `duplicate`, `cancel`, `export` | `secondary` | non |
| `edit`, `save`, `delete` | `primary`, `primary`, `danger` | oui |
| `calculate`, `refresh`, `favorite`, `reset` | `primary` | non |

Les liens de menu n'ont pas de couleur. Le rôle filtre l'affichage (`MenuLinkOnUserProfile`). La couleur du rôle est le brief [18](./GTA-1963-18-colors-dynamic---roles.md).

---
---
---

## Écrans

Ils continuent de lire `colorsMenus`.

- `routes/components/common/toolbar/Toolbar.svelte` — chrome, séparateur, rôles des boutons
- `routes/components/common/menu/main/NavbarFilterDropdown.svelte` — chrome, séparateur, icône, chip

`NavbarFilterDropdown.flyout-archive.svelte` est inutilisé. On n'y touche pas.

Pas de module Nest. Pas de query. Pas de spec.

---
---
---

## Onglet Menus

Panneau `menus` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Pas d'appel API. Le panneau dit qu'aucune couleur de menu n'est stockée.

Montrer les quatre pièces lues dans `colorsMenus` (`chrome`, `separator`, `filter.icon`, `filter.chip`) avec `getColorInlineStyle` (`cronexia-gta-front-v2/app/src/_utility/color/function/get-color-inline-style.ts`), le même chemin que la toolbar. Lister les rôles de boutons avec leur clé de thème. Pas de pastille à hex inventé.

Pas de formulaire.

---
---
---

## Hors de ce brief

- Pas de ligne dans le seed required de `ColorPalette`.
- `colorsMenus` reste exporté. La toolbar et le filtre continuent de le lire.
- Les tokens génériques (`generic-colors-from-theme.const.ts`) restent hors sujet.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
