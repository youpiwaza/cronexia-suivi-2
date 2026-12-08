# Contrainte : Impossible d'affecter à une resource un cycle d'horaires non compatibles avec les modalités de gestion du cycle

Brief de clôture. La fiche collaborateur applique déjà la règle. Ce brief ferme les mutations GraphQL directes qui allongent une fenêtre sans la recontrôler.

---
---
---

## Règle

Une ressource porte `resourceTimeManagementMethod`. Champ enum historisé, présent dans les seeds dev, démo et démo-arte. Valeurs : En jours, En heures avec pointages réels, En heures avec pointages théoriques, Dirigeants.

Un cycle n'a pas de modalité propre. Elle est l'intersection des modalités de ses horaires (`Schedule.scheduleOnTimeManagementMethods`). Une liste vide sur un horaire vaut toutes les modalités. Le front l'affiche déjà : « Modalités de gestion (déduites) » dans `CycleCatalogForm.svelte`, via `deduceCycleManagements`.

Affecter le cycle est refusé dès qu'une modalité en vigueur sur la fenêtre `[date d'effet, affectation de cycle suivante[` n'est acceptée par aucun horaire du cycle. Message `CRO_SCH_MOD_000000005`. Une ressource sans modalité historisée n'est pas filtrée.

---
---
---

## Déjà couvert (fiche collaborateur)

Page `employee-file/.../resource/.../dateStart/.../dateEnd/...`. Rien à y changer.

- Page principale : `InputCycle` masque les cycles incompatibles avec la modalité affichée (`filterCyclesAllowedForMethod`). Le cycle courant incompatible reste visible, en erreur, le temps d'en choisir un autre.
- Historique du cycle : la liste reste complète. Le formulaire d'ajout n'a pas le champ modalité. L'enregistrement passe par `resource.update`, qui rappelle `assertResourceAssignmentsAllowed`. Le back refuse.
- Historique de la modalité : `HistoCycleCompanion` exige un nouveau cycle quand celui en vigueur ne couvre plus la modalité choisie.
- Création, ajout, modification de date et suppression passent par le même recontrôle. `resourceWriteAssignmentCheckStart` reprend tout l'historique dès qu'une suppression n'a pas de date.
- Planning : la modale historique du cycle réutilise les actions de la fiche.

`create` et `createMany` d'une affectation, ainsi que l'écriture d'une modalité, refusent déjà un cycle incompatible.

---
---
---

## Trou restant

Les mutations dédiées ne revoyaient pas la fenêtre du cycle précédent, contrairement à `resource.update`.

- `CycleOnResourcesService.remove` (`deleteCycleOnResource`) : aucune revérification. Le cycle précédent court jusqu'à l'affectation suivante.
- `CycleOnResourcesService.update` (`updateCycleOnResource`) : `assertCycleAllowedForResource` ne voyait que la ligne modifiée. Reculer la date était contrôlé. Avancer la date laissait l'ancien cycle couvrir la période libérée.
- `ResourceEnumValsService.remove` (`deleteResourceEnumVal`) : pas de rappel de `assertResourceAssignmentsAllowedAfterEnumValWrite`, alors que create et update l'ont. La suppression reste interdite si la ressource est active à cette date. Le trou est la date inactive dont la modalité précédente s'applique plus tard.

---
---
---

## Correctif

Appel direct seulement. Quand l'appelant passe déjà la transaction de `ResourcesService.update`, `remove` n'assert pas : un delete puis un create dans la même écriture serait refusé sur l'état intermédiaire. Même découpage que `create`.

- Suppression d'affectation : après l'écriture, `assertResourceAssignmentsAllowed` depuis la date supprimée.
- Mise à jour d'affectation : depuis la plus ancienne des deux dates d'effet (ancienne et nouvelle). Si la ligne change de ressource, l'ancienne ressource est recontrôlée depuis son ancienne date.
- Suppression de valeur d'enum : `assertResourceAssignmentsAllowedAfterEnumValWrite` sur la ligne supprimée. Un autre champ que `resourceTimeManagementMethod` ne déclenche pas le contrôle.

Fichiers : `cronexia-gta-back/app/src/cycle-on-resources/cycle-on-resources.service.ts`, `cronexia-gta-back/app/src/resource-enum-vals/resource-enum-vals.service.ts`.

---
---
---

## Hors de ce brief

- Pas de filtre en plus dans la popup d'historique du cycle.
- Pas de nouveau garde sur la composition admin. `compatibleSchedules` (brief 08) suffit. Un cycle sans modalité commune est refusé à l'affectation.
- Seeds inchangées. Démo et démo-arte restent identiques.
- Pas de nouvelle spec front. `cronexia-gta-front-v2/instructions-tests-unitaires.md` ne s'applique pas.

---
---
---

## Tests

Specs : `cycle-on-resources.service.spec.ts`, `resource-enum-vals.service.spec.ts`.

Cas : suppression d'affectation qui allonge un cycle incompatible ; date d'effet avancée ; suppression de modalité. L'agent ne les lance pas. Depuis `cronexia-gta-back/app/` :

```bash
bun run test --testPathPattern=cycle-on-resources.service.spec
bun run test --testPathPattern=resource-enum-vals.service.spec
```
