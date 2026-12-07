# Formulaire — Plages et événements

Brief d'exécution front. Découpage : [GTA-1906-01](./GTA-1906-01-front-schedules.md). Données : [04](./GTA-1906-04-front-schedules-donnees.md). Fiche : [06](./GTA-1906-06-front-schedules-page-fiche.md). Couleurs de type : [GTA-1963-14](../GTA-1963-colors-dynamic/GTA-1963-14-OK-colors-dynamic---plages-horaires.md).

Deuxième onglet de `ScheduleCatalogForm.svelte` : « Plages et événements ». L'écran est `ScheduleCatalogRanges.svelte`. Il modifie `draft.ranges`. L'enregistrement est celui de la fiche (brief 06), pas un second bouton.

---
---
---

## Données

Les plages viennent du mapper (brief 04) : type = code du `scheduleShiftType`, début et fin en `HH:mm`, événement si présent, événement si absent, chacun avec son drapeau d'anomalie.

Les listes déroulantes ne lisent plus `schedule-ranges-fixture.ts`.

- Types : les `shiftTypes` déjà chargés par la fiche (`code`, `label`, `color`).
- Événements : `GET /api/event/admin`, ajouté au load de `/admin/schedules/[code]` et de `/admin/schedules/new`. On ne garde que `code`, `label` et `type`. Comparer le type à la chaîne `Presence` ou `Absence`. Pas d'import de `EventTypeEnum` depuis `$typesGraphql`. Le type `Neutral` n'est proposé nulle part.

« Si le salarié est présent » ne liste que les événements `Presence`. « Si le salarié est absent » ne liste que les événements `Absence`. « Aucun événement » reste le premier choix et pose `null`.

Un code déjà enregistré qui n'est plus dans la liste reste affiché. Tant qu'on n'y touche pas, l'enregistrement le conserve.

---
---
---

## Frise

La frise 24 heures reste dans ce composant. Un clic sur un segment sélectionne la plage.

La pastille du segment est un `Badge` avec `hex`. La couleur est `resolveScheduleShiftColor(null, couleur du type)`. Pas de hex sur le détail de plage. Type inconnu ou couleur absente : pas de teinte.

Le texte de la pastille est le code du type. Pas de table de libellés courts en dur (`INTER`, `VAR`, `FIXE`, …). Le survol garde le libellé complet et les heures.

---
---
---

## Tableau et fiche de plage

`TableAdvanced`, `tableId="schedule-catalog-ranges"`. Pas de recherche, pas de filtre, pas de pagination. Colonnes inchangées : type, début, fin, événement si présent, nature, événement si absent, nature.

Le clic sélectionne la ligne. La ligne sélectionnée a la classe de ligne du tableau. Une ligne en anomalie garde sa classe d'erreur.

Liste vide : « Aucune plage définie pour cet horaire. » Plus de mention des données de démonstration.

La carte de la plage sélectionnée :

- Type : `InputEnum`, options `code · label`.
- Début et fin : `InputText`, `normalizeTimeInput` à la validation.
- Deux blocs événement, avec la case « Cet événement est une anomalie à traiter ». La case est désactivée tant qu'aucun événement n'est choisi.

Ajouter une plage n'est possible que si chaque ligne est complète (`canAddRange`). Sinon le bouton est désactivé et l'info-bulle demande de renseigner la nouvelle plage. La ligne ajoutée est vide (`emptyRange`) et sélectionnée. Une ligne vide n'est pas une anomalie (`isRangeBlank`).

Supprimer passe par la modale actuelle. La plage suivante reprend le début de la plage supprimée (`removeRange`). La suppression n'est envoyée qu'à l'enregistrement de la fiche. Le texte de la modale le dit déjà.

Changer le début aligne la fin de la plage précédente (`syncPreviousEnd`). Changer la fin aligne le début de la plage suivante (`syncNextStart`).

---
---
---

## Validité

`rangeError` et `scheduleRangesValid` ne changent pas :

- type, début et fin requis ;
- heures `HH:mm` ;
- le début précède la fin ;
- la fin d'une plage est le début de la suivante, sans trou ni chevauchement.

Le badge de la carte affiche l'erreur, ou « Valide ». Le titre du tableau compte les lignes à corriger. La fiche ne peut pas être enregistrée tant que `scheduleRangesValid` est faux (brief 06).

Le prop `readOnly` reste sur le composant. La fiche ne le pose pas : la case Actif a été retirée (brief 07).

---
---
---

## Hors de ce brief

- Créer ou modifier un type de plage, ou un événement : pages admin déjà en place.
- Onglet Général et pointages : [07](./GTA-1906-07-front-schedules-formulaire-general-pointages.md).
- Onglet Paramètres à historique : brief 09.
- Route, toolbar, modale de brouillon sale : [06](./GTA-1906-06-front-schedules-page-fiche.md).

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

`schedule-ranges-view.spec.ts` couvre déjà l'alignement, le trou, la suppression et l'ajout. Ajouter `rangeError` : ligne incomplète, heure illisible, début qui ne précède pas la fin. La spec reste à côté du fichier, dans la CI. Chaînes en dur. Pas de `$typesGraphql`, pas de `vi.mock`, pas de copie d'enum.

Une spec qui charge malgré tout un enum runtime depuis `$typesGraphql` s'ajoute en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
