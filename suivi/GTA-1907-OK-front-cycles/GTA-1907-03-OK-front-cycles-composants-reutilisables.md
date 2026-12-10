# Composants réutilisables — catalogue des cycles

Brief d'exécution front. Découpage : [GTA-1907-01](./GTA-1907-01-front-cycles.md). Prérequis : [02](./GTA-1907-02-front-cycles-prerequis.md). Couleurs : [GTA-1963-12](../GTA-1963-colors-dynamic/GTA-1963-12-OK-colors-dynamic---cycles.md).

Un seul exemplaire de chaque pièce d'affichage. Les props couvrent les cas déjà présents dans la maquette. Pas de second composant « presque pareil ».

Pas de GraphQL, pas de route, pas de cookie. La fixture reste la source des données. Le branchement est le brief 04. L'accueil est le brief 05. La fiche est le brief 06.

On ne retouche pas le dossier `schedule-catalog`. `ScheduleCatalogTiles` ne convient pas ici : son `wide` est `flex-basis: 12.5rem`. La tuile large du formulaire cycle est `flex: 2 1 15rem`. Le panneau cycle a un autre gabarit (`flex-basis: 13.75rem`, padding et rayon plus grands). Le brief horaires 03 avait laissé ces deux grilles de côté pour cette raison.

---
---
---

## Déjà en place — ne pas recopier

Dossier : `cronexia-gta-front-v2/app/src/routes/components/cronexia/cycle-catalog/`.

| Pièce | Fichier | À garder |
| --- | --- | --- |
| Tableau | `CycleCatalogTable.svelte` | `TableAdvanced`. Sept colonnes : Code, Libellé court, Libellé long, Groupe, Enchaînement des horaires, Jours, Modalités de gestion |
| Filtres | `CycleCatalogFilterBar.svelte` | `TableSearch` et `MdOutlinedSelect`. Pas un nouveau champ de recherche. Pas de filtre par type |
| Composition | `CycleCatalogComposition.svelte` | Glisser-déposer déjà dans ce fichier. Le brief 08 le branche sur les données, il ne le réécrit pas |
| Horaires disponibles | `CycleCatalogScheduleList.svelte` | Liste à ajouter. Pas une seconde liste |
| Aperçu | `CycleCatalogPreview.svelte` | Quatre semaines. Le calcul reste `cyclePreview` |
| Paramètres | `CycleCatalogParameters.svelte` | La modale est `ScheduleParameterHistoryModal`. Pas une seconde modale |
| Sélecteur de fiche | `ScheduleCatalogPicker.svelte` | Déjà monté par le formulaire cycle. Pas un second sélecteur |

`Badge`, `DetailField`, `InputText`, `InputCheckbox`, `InputEnum`, `InputColorPalette`, `AppModal`, `MdTabs`, `MdElevatedCard` restent les briques communes. Un bloc qui refait leur rendu en `div` / `span` est à remplacer par la brique, ou à extraire une fois si aucune brique ne couvre le cas.

La pastille du cycle est un `Badge` avec `hex` (`resolveCycleColor`). On n'ajoute pas une pastille cycle à côté de `ScheduleCatalogChip`. Les jours du calendrier gardent la couleur de l'horaire (`scheduleCatalogHex`).

---
---
---

## Tuiles de valeurs

Le panneau et le formulaire répètent la même structure : une grille de `DetailField`, plus une tuile dont la valeur est des badges. Le chrome n'est pas le même. Un composant, deux variantes. Pas deux fichiers.

Nouveau composant, dans le dossier du catalogue :

`cronexia-gta-front-v2/app/src/routes/components/cronexia/cycle-catalog/CycleCatalogTiles.svelte`

Props :

- `variant` : `'detail'` ou `'form'`. Défaut `'form'`.
- `tiles` : `{ label: string; text: string; wide?: boolean }[]`. Chaque entrée est un `DetailField` (`label`, `value` = `text`).
- `extra` optionnel : `{ label: string; wide?: boolean }` et un snippet pour la valeur. Une seule tuile. Le snippet est le contenu du `DetailField`, pas la tuile entière.

`variant="detail"` reprend le CSS de `.cycle-catalog-tiles` / `.cycle-catalog-tile` : `flex: 1 1 13.75rem`, `gap` de la grille `sm`, padding `sm` / `md`, rayon `0.75rem`. Aucune tuile `wide` aujourd'hui. La prop `wide` ne change rien dans cette variante.

`variant="form"` reprend `.cycle-form-tiles` / `.cycle-form-tile` : `flex: 1 1 7.5rem`, `gap` de la grille `xs`, padding `xs` / `sm`, rayon `0.625rem`. `wide` pose `flex: 2 1 15rem`.

Les deux appelants retirent leur copie du CSS de grille. Le titre « Indicateurs du cycle » et la section `.cycle-form-values` restent dans le formulaire.

Le contenu affiché ne change pas.

- Panneau, `detail` : Total cycle (`formatCycleMinutes`), Groupe, puis `extra` « Modalités de gestion ». La classe `.cycle-catalog-managements` reste dans le panneau.
- Formulaire, `form` : les cinq entrées de `indicators`, aucune `wide` — Longueur du cycle, Jours travaillés, Jours de repos, Heures sur le cycle, Moyenne par semaine. Puis `extra` « Modalités de gestion (déduites) », `wide`. Liste vide : le texte « Aucune modalité commune » reste dans le snippet du formulaire. La classe `.cycle-form-managements` reste dans le formulaire.

Le commentaire du formulaire (« Mêmes tuiles que les valeurs calculées d'un horaire ») ne justifie pas de passer par `ScheduleCatalogTiles`. On ne rapproche pas les deux gabarits cycle l'un de l'autre non plus.

---
---
---

## Props à tenir

Pas de nouvelle variante visuelle. Ces cas sont déjà acceptés. Ce brief n'ajoute pas de prop sur la composition, l'aperçu ou le formulaire.

| Cas | Où | Comportement actuel à conserver |
| --- | --- | --- |
| Horaire inconnu | composition | Libellé « Horaire inconnu » |
| Horaire inconnu | calendrier du panneau | Cellule sans infobulle. Pas de teinte si le hex est vide |
| Lecture seule | formulaire | `readOnly` désactive les champs. L'aperçu et les tuiles restent affichés |
| Inactif | formulaire | Badge « Inactif · lecture seule ». Le retrait de la case Actif est le brief 07 |

La case Actif, l'identification, la composition et les paramètres restent dans les briefs 07, 08 et 09. Ce brief ne les extrait pas.

---
---
---

## Hors de ce brief

- Remplacer `cycleCatalogFixture` et `scheduleCatalogFixture` par le back : brief 04.
- Recherche, filtres, cookies, clic qui met à jour le panneau : brief 05. Fichiers de route : `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/cycles/`.
- Route `/admin/cycles/[code]`, onglets, toolbar : brief 06.
- Identification, composition, paramètres à l'écran : briefs 07, 08, 09.
- Suppression de `_dev/integration/cycles` : brief 10.
- Dossier `schedule-catalog`, y compris `ScheduleCatalogTiles` : inchangé.

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

Les durées, les semaines, les modalités déduites et les filtres sont déjà couverts par `cycle-catalog-view.spec.ts`, à côté de `cycle-catalog-view.ts`. Cette spec n'importe pas d'enum depuis `$typesGraphql`. Elle reste dans la CI. On n'y ajoute pas de mock.

`CycleCatalogTiles` n'a pas de logique à part le rendu. Pas de spec de composant. `vite.config.ts` ne change pas.

Pas de `vi.mock('$typesGraphql')`, pas de copie d'enum, pas de chaîne en dur pour contourner un import.

Si une spec ajoutée charge malgré tout un enum runtime depuis `$typesGraphql`, l'ajouter en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
