# Formulaire — Composition

Brief d'exécution front. Découpage : [GTA-1907-01](./GTA-1907-01-front-cycles.md). Données : [04](./GTA-1907-04-front-cycles-donnees.md). Fiche : [06](./GTA-1907-06-front-cycles-page-fiche.md). Identification : [07](./GTA-1907-07-front-cycles-formulaire-general.md).

Deuxième bloc du premier onglet de `CycleCatalogForm.svelte` : « Composition du cycle » et « Horaires disponibles ». L'écran est `CycleCatalogComposition.svelte` et `CycleCatalogScheduleList.svelte`. Ils modifient `draft.scheduleCodes`. L'enregistrement est celui de la fiche (brief 06), pas un second bouton.

Le rang envoyé est l'index plus un (brief 04). Le brouillon ne stocke que les codes, dans l'ordre.

`readOnly` est faux. La case Actif est retirée par le brief 07.

---
---
---

## Composition

Une ligne par jour. Le même code peut revenir. L'ordre à l'écran est l'ordre enregistré.

Déjà en place, on ne le réécrit pas :

- poignée, puis glisser une ligne (`moveCode`, type `CYCLE_DRAG_ROW`)
- déposer un horaire de la liste (`insertCode`, type `CYCLE_DRAG_SCHEDULE`)
- retirer une ligne (`removeCode`)
- rang affiché : index plus un
- horaire inconnu : libellé « Horaire inconnu », durée `0:00` (`formatMinutes`)
- liste vide : « Aucun jour dans ce cycle : glisser un horaire ici, ou l'ajouter depuis la liste. »

La pastille est `ScheduleCatalogChip`. Pas une seconde pastille.

Enregistrer reste désactivé tant que `scheduleCodes` est vide (brief 06). Ce brief ne change pas cette garde.

---
---
---

## Horaires disponibles

La liste est `compatibleSchedules(schedules, draft.scheduleCodes)`. Les horaires viennent de `GET /api/schedules/catalog`, déjà chargés par la fiche. Plus de `scheduleCatalogFixture`.

Un horaire inactif (`active` faux) n'est pas proposé. Un horaire « Toutes » modalités est proposé. Un horaire n'est proposé que s'il accepte au moins une modalité déduite du cycle. Composition vide : tout horaire actif est proposé (`deduceCycleManagements` renvoie `['ALL']`).

La recherche est celle de la liste (`searchSchedules`, code ou libellé, sans accent). Elle n'écrit pas le cookie de l'accueil. Le compteur « n sur m horaires » reste.

Glisser copie le code (`effectAllowed` `copy`). Le bouton ajouter l'ajoute en fin de composition (`insertCode` à `scheduleCodes.length`). On ne retire pas l'horaire de la liste : il peut servir un autre jour.

Liste filtrée vide : « Aucun horaire ne correspond. »

---
---
---

## Hors de ce brief

- Identification, indicateurs, aperçu : [07](./GTA-1907-07-front-cycles-formulaire-general.md).
- Paramètres à historique : [09](./GTA-1907-09-front-cycles-formulaire-parametres.md).
- Remplacement des liens `CycleOnSchedule` à l'enregistrement : [04](./GTA-1907-04-front-cycles-donnees.md).
- Route, toolbar : [06](./GTA-1907-06-front-cycles-page-fiche.md).

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

`moveCode`, `insertCode`, `removeCode`, `compatibleSchedules` et `searchSchedules` sont déjà dans `cycle-catalog-view.spec.ts`. Elle reste dans la CI. On n'y ajoute pas de mock.

Pas de spec nouvelle. Pas de `$typesGraphql`, pas de `vi.mock`, pas de copie d'enum. Une spec qui chargerait un enum runtime depuis `$typesGraphql` s'ajoute en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
