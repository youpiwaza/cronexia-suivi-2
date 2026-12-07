# Formulaire — Identification, indicateurs, aperçu

Brief d'exécution front. Découpage : [GTA-1907-01](./GTA-1907-01-front-cycles.md). Données : [04](./GTA-1907-04-front-cycles-donnees.md). Composants : [03](./GTA-1907-03-front-cycles-composants-reutilisables.md). Fiche : [06](./GTA-1907-06-front-cycles-page-fiche.md).

Premier onglet de `CycleCatalogForm.svelte` : « Général et composition ». Ce brief couvre l'identification, les indicateurs et l'aperçu. La composition et la liste d'horaires sont le brief 08. L'autre onglet est le brief 09. La coquille est le brief 06.

Le brouillon affiché est déjà le vrai (`bind:draft`). Les fonctions de `cycle-catalog-view.ts` font déjà le comportement de la maquette. On ne les réécrit pas.

Un retrait : la case Actif.

Fichier : `cronexia-gta-front-v2/app/src/routes/components/cronexia/cycle-catalog/CycleCatalogForm.svelte`. Pas de fichier nouveau. Pas de query. Pas de mapper.

---
---
---

## 1 · Identification

Champs déjà branchés.

| Champ | Composant | Note |
| --- | --- | --- |
| Code, Libellé court, Libellé long | `InputText` | `maxlength` posé par le brief 04. L'unicité est refusée par l'API, le message remonte par le brief 06 |
| Couleur | `InputColorPalette` | le hex retenu met à jour `draft.color`. Aperçu : `Badge` et `resolveCycleColor` |
| Groupe | `InputEnum` | `Tous` en tête, puis les groupes chargés |

Pas de contrôle de type. `Cycle.type` n'est pas envoyé (brief 04).

Retirer la case Actif. C'est le seul endroit qui écrit `draft.active`. Le mapper pose toujours `active: true` (brief 04). Le badge « Inactif · lecture seule » du titre dépend de `readOnly`, lui-même `!draft.active`. Le retirer avec la case. `readOnly` reste faux. `CycleCatalogComposition`, `CycleCatalogScheduleList` et `CycleCatalogParameters` le reçoivent toujours, à faux. Le brief 08 s'appuie là-dessus.

Champ couleur vidé : `draft.color` redevient `resolveCycleColor(undefined)`, donc `#24591C`. On n'enregistre pas une chaîne vide. L'API n'accepte qu'un hex `#` et six caractères.

---
---
---

## Indicateurs

Bloc « Indicateurs du cycle ». Les cinq tuiles viennent de `cycleStats` et de `formatCycleMinutes`, déjà :

- Longueur du cycle
- Jours travaillés
- Jours de repos
- Heures sur le cycle
- Moyenne par semaine

Un jour de repos est un horaire de type `REST`. Le reste est travaillé. La grille est `CycleCatalogTiles`, `variant="form"` (brief 03). Aucune de ces cinq tuiles n'est `wide`.

La tuile `extra`, `wide`, est « Modalités de gestion (déduites) ». `deduceCycleManagements`. Ce ne sont pas des cases. La classe `.cycle-form-managements` reste dans le formulaire. Liste vide : « Aucune modalité commune ».

Le contenu affiché ne change pas, y compris le cadrage `40:00` de `formatCycleMinutes`.

---
---
---

## Aperçu

`CycleCatalogPreview`, alimenté par `cyclePreview`. Départ : le lundi de la semaine courante (`mondayOf`). Le premier jour du cycle y est le rang 1. La phrase sous le tableau reste : « Aperçu pour un cycle démarrant au rang 1 un lundi. Survoler un code pour voir le libellé et les pointages de l'horaire. »

Horaire inconnu : la cellule sans teinte, comme le panneau. On ne crée pas une seconde frise.

---
---
---

## Hors de ce brief

- Composition, glisser-déposer, horaires disponibles : [08](./GTA-1907-08-front-cycles-formulaire-composition.md).
- Paramètres à historique : [09](./GTA-1907-09-front-cycles-formulaire-parametres.md).
- Tuiles : [03](./GTA-1907-03-front-cycles-composants-reutilisables.md). Ce brief les appelle.
- Enregistrement, toolbar, modale de brouillon sale : [06](./GTA-1907-06-front-cycles-page-fiche.md).
- `maxlength` et mapper : [04](./GTA-1907-04-front-cycles-donnees.md).

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

`cycleStats`, `formatCycleMinutes`, `deduceCycleManagements` et `cyclePreview` sont déjà dans `cycle-catalog-view.spec.ts`. Elle reste dans la CI. On n'y ajoute pas de mock.

Pas de spec nouvelle. Pas de `$typesGraphql`, pas de `vi.mock`, pas de copie d'enum. Une spec qui chargerait un enum runtime depuis `$typesGraphql` s'ajoute en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
