# Composants réutilisables — catalogue des horaires

Brief d'exécution front. Découpage : [GTA-1906-01](./GTA-1906-01-front-schedules.md). Plafonds de texte : [02](./GTA-1906-02-front-schedules-text-length-constraints.md). Couleurs : [GTA-1963-13](../GTA-1963-colors-dynamic/GTA-1963-13-OK-colors-dynamic---schedules.md).

Un seul exemplaire de chaque pièce d'affichage. Les props couvrent les cas déjà présents dans la maquette : lecture seule, vide, inactif, horaire inconnu. Pas de second composant « presque pareil ».

Pas de GraphQL, pas de route, pas de cookie. La fixture reste la source des données. Le branchement est le brief 04. L'accueil est le brief 05. La fiche est le brief 06.

---
---
---

## Déjà en place — ne pas recopier

Dossier : `cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule-catalog/`.

| Pièce | Fichier | À garder |
| --- | --- | --- |
| Pastille | `ScheduleCatalogChip.svelte` | Enveloppe `Schedule.svelte`. Le hex passe par `scheduleCatalogHex`, sinon la catégorie (`rest` si l'horaire est absent). Pas de CSS de couleur ici |
| Frise | `ScheduleCatalogTimeline.svelte` | Déjà appelée par le panneau et par le formulaire. Calcul dans `scheduleTimeline` (`schedule-catalog-view.ts`) |
| Tableau | `ScheduleCatalogTable.svelte` | `TableAdvanced`. Huit colonnes : Code, Libellé court, Libellé long, Type, Groupe, Pointages théoriques, Durée, Modalités de gestion |
| Filtres | `ScheduleCatalogFilterBar.svelte` | `TableSearch` et `MdOutlinedSelect`. Pas un nouveau champ de recherche |
| Sélecteur | `ScheduleCatalogPicker.svelte` | `MdOutlinedSvelecte`. Pas un second sélecteur |

`Badge`, `DetailField`, `InputText`, `InputCheckbox`, `InputEnum`, `InputColorPalette`, `AppModal`, `MdTabs`, `MdElevatedCard` restent les briques communes. Un bloc qui refait leur rendu en `div` / `span` est à remplacer par la brique, ou à extraire une fois si aucune brique ne couvre le cas.

---
---
---

## Tuiles de valeurs

Le panneau et le formulaire répètent le même gabarit. Le formulaire le dit : « Mêmes tuiles que le détail du catalogue. »

- `ScheduleCatalogDetail.svelte` : `.schedule-catalog-tiles` / `.schedule-catalog-tile`
- `ScheduleCatalogForm.svelte` : `.schedule-form-tiles` / `.schedule-form-tile`

Nouveau composant, dans le dossier du catalogue :

`cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule-catalog/ScheduleCatalogTiles.svelte`

Props :

- `tiles` : `{ label: string; text: string; wide?: boolean }[]`. Chaque entrée est un `DetailField` (`label`, `value` = `text`).
- `extra` optionnel : `{ label: string; wide?: boolean }` et un snippet pour la valeur. Une seule tuile. Le snippet est le contenu du `DetailField`, pas la tuile entière. Seul appelant : le panneau, « Modalités de gestion », `wide`, badges. La classe `.schedule-catalog-managements` reste dans le panneau.

`wide` reprend le `flex-basis: 12.5rem` du panneau (la tuile reste `flex: 1 1 7.5rem`). Le formulaire n'a aucune tuile `wide`. Le CSS des deux grilles, identique, ne vit plus que dans ce fichier. Les deux appelants retirent leur copie.

Le contenu affiché ne change pas, tirets compris.

- Panneau : Total journée, Pause, Pointages, Groupe, puis `extra`. Durée ou pause non calculable : le cadratin `—` déjà écrit par l'appelant.
- Formulaire, bloc « Valeurs calculées » : les cinq entrées de `computedValues`, aucune `wide` — Nombre de pointages, Durée matin, Durée après-midi, Durée de la journée, Pause. Non calculable : la chaîne `'-'` (`NOT_COMPUTED`), pas une tuile masquée. `DetailField` ne substitue `—` que si `value` est vide ; `'-'` reste affiché tel quel.

Cycles : on n'y touche pas.

- `.cycle-catalog-tiles` : autre gabarit (`flex-basis: 13.75rem`, padding et rayon plus grands).
- `.cycle-form-tiles` (`CycleCatalogForm.svelte`) : même chrome, mais le `wide` est `flex: 2 1 15rem`. Hors de ce brief.

---
---
---

## Props à tenir

Pas de nouvelle variante visuelle. Ces cas sont déjà acceptés : pas de prop nouvelle sur la pastille, la frise ou le formulaire.

| Cas | Où | Comportement actuel à conserver |
| --- | --- | --- |
| Horaire inconnu | `ScheduleCatalogChip` | `item` absent : pastille `rest` |
| Journée sans pointage | `ScheduleCatalogTimeline` | `emptyMessage` dans la frise. Le panneau, lui, affiche la phrase à côté (« Cet horaire n'a pas de pointage théorique. ») et ne pose pas la frise |
| Lecture seule | formulaire | `readOnly` désactive les champs. La pastille et la frise restent affichées |
| Inactif | formulaire | Badge « Inactif · lecture seule ». La pastille ne porte pas cet état |

La rangée de pastilles entrée / sortie du panneau (`.schedule-catalog-clocking`) ne sert qu'à l'affichage. Le formulaire saisit les mêmes heures avec `InputText`. On ne fusionne pas les deux.

Les cartes « choix » du formulaire (type, modalités, mode de définition) restent dans le brief 07. Ce brief ne les extrait pas : leurs disables dépendent du brouillon.

---
---
---

## Hors de ce brief

- Remplacer `scheduleCatalogFixture` par les horaires du back : brief 04.
- Recherche, filtres, cookies, clic qui met à jour le panneau : brief 05. Fichiers de route : `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/schedules/`.
- Route `/admin/schedules/[code]`, onglets, toolbar : brief 06.
- Enregistrement, `maxlength`, disables conditionnels : briefs 07, 08, 09.
- Suppression de `_dev/integration/schedules` : brief 10.
- `Schedule.svelte` et `Badge` : le hex est déjà posé par la pastille. Pas de copie du CSS de couleur.

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

La frise, les durées et le hex sont déjà couverts par `schedule-catalog-view.spec.ts`, à côté de `schedule-catalog-view.ts`. Cette spec n'importe pas d'enum depuis `$typesGraphql`. Elle reste dans la CI. On n'y ajoute pas de mock.

`ScheduleCatalogTiles` n'a pas de logique à part le rendu. Pas de spec de composant. `vite.config.ts` ne change pas.

`ScheduleCatalogChip` charge `Schedule.svelte` (`import type` depuis `$typesGraphql` seulement). Pas de spec nouvelle ici. Pas de `vi.mock('$typesGraphql')`, pas de copie d'enum, pas de chaîne en dur pour contourner un import.

Si une spec ajoutée charge malgré tout un enum runtime depuis `$typesGraphql`, l'ajouter en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
