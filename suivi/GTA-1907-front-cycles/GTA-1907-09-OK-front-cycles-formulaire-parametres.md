# Formulaire — Paramètres à historique

Brief d'exécution front. Découpage : [GTA-1907-01](./GTA-1907-01-front-cycles.md). Données : [04](./GTA-1907-04-front-cycles-donnees.md). Fiche : [06](./GTA-1907-06-front-cycles-page-fiche.md).

Deuxième onglet de `CycleCatalogForm.svelte` : « Paramètres à historique ». L'écran est `CycleCatalogParameters.svelte`. La modale est `ScheduleParameterHistoryModal.svelte`, déjà partagée avec les horaires. Ils modifient `draft.parameters`. L'enregistrement est celui de la fiche (brief 06).

On ne modifie pas la modale. Le commentaire qui dit qu'un paramètre quitte le tableau décrit l'horaire. Ici la ligne reste.

---
---
---

## Données

Les valeurs viennent du mapper (brief 04) : minutes en base pour un `Number`, `h:mm` dans le brouillon ; `true` / `false` en base, `Oui` / `Non` dans le brouillon. Regroupées par code de `CycleReference`.

La liste n'est plus `cycleParameterDefs` ni `cycle-parameters-fixture.ts`. Le load de `/admin/cycles/[code]` et de `/admin/cycles/new` charge `cycleReferences` : `code`, `fieldname`, `type`. Le composant les reçoit en prop.

Le libellé du tableau est `fieldname`. Le code est `code`. Les quatre codes de la fixture (`DUREE_HEBDO_REF`, `REPOS_MIN_JOURNEES`, `JOURS_CONSEC_MAX`, `JF_COMPTES`) ne sont pas recopiés. Les seeds (`PRESENCE_MAX`, `SEUIL_HS`, `REPAS_MIN`, `CREDIT_HEBDO_MAX`, `CREDIT_CUMUL_MAX`, `MAINTIEN_HNUIT`, `TEST_CYCLE_BOL_VAL`) non plus.

`type` se compare aux chaînes `Number` et `Boolean`. Pas d'import de `CycleReferenceTypeEnum`.

| Type | Saisie | Badge |
| --- | --- | --- |
| `Number` | durée, `kind` `duration` | Durée |
| `Boolean` | Oui / Non, `kind` `boolean` | Oui / Non |
| autre | ligne absente | |

Pas de `kind` `integer`. Le type `Number` du back est des minutes, pas un compteur de jours.

`cycleEnumVals` n'est pas affiché (brief 04).

---
---
---

## Tableau

Date « Valeurs en vigueur au », par défaut aujourd'hui. Elle ne s'enregistre pas. La colonne Valeur est `valueAt` à cette date. Rien en vigueur : `—`. « Depuis le » est la date d'effet de cette valeur, en `jj/mm/aaaa`.

`TableAdvanced`, `tableId="cycle-catalog-parameters"`. Pas de recherche, pas de filtre, pas de pagination. Colonnes inchangées : Code, Libellé, Type, Valeur, Depuis le, Historique.

Chaque référence `Number` ou `Boolean` est une ligne, même sans valeur. Une durée est triée en minutes (`durationMinutes`) et affichée en `h:mm` (`formatMinutes`). Un Oui / Non est affiché tel quel.

Liste de références vide : « Aucune référence de cycle. » Plus de mention des données de démonstration. Le badge de comptage compte ces lignes, pas les quatre codes de la fixture.

Le bouton Historique ouvre la modale de cette référence. `required` n'est plus passé : il reste faux. Une référence peut n'avoir aucune valeur. Vider l'historique ferme la modale et laisse la ligne, avec `—`.

Le prop `readOnly` reste. La fiche ne le pose pas (brief 07).

Le fichier fixture peut rester : `cycle-parameters-fixture.spec.ts` l'importe encore. Ce brief ne le supprime pas.

---
---
---

## Modale

Déjà en place. Titre « Historique du champ {libellé} ». Trois onglets : Affichage, Ajout, Édition. Ajout et Édition sont désactivés en lecture seule. Édition est désactivé s'il n'y a aucune valeur.

`Number` ouvre avec `kind` `duration`. `Boolean` ouvre avec `kind` `boolean`.

Affichage : la frise `historyTimeline` à la date « en vigueur au ». Plus récente en haut.

Ajout : valeur et date. Refus si la valeur est invalide pour le `kind`, si la date est vide, ou si une valeur existe déjà à cette date. On reste sur l'onglet Ajout.

Édition reprend la ligne de la fiche salarié : valeur, pastille, « Du », « au » en lecture seule, suppression. « au » est la veille de la date d'effet suivante, vide sur la ligne la plus récente. `historyError` refuse une valeur invalide, une date invalide, ou deux fois la même date. Valider remplace l'historique de ce seul paramètre et revient à l'affichage. Annuler ne modifie pas l'historique. On ne change pas cette modale : c'est déjà celle des horaires. `Number` reste en `kind` `duration`. `Boolean` reste en `kind` `boolean`.

La modale écrit dans le brouillon. Rien n'est envoyé avant l'enregistrement de la fiche. Le mapper réécrit les `h:mm` en minutes et `Oui` / `Non` en booléen (brief 04).

---
---
---

## Hors de ce brief

- Créer une `CycleReference` : pas cette fiche.
- Modifier `ScheduleParameterHistoryModal` : pas cette fiche. L'horaire continue de l'ouvrir en `duration` seul.
- Identification et aperçu : [07](./GTA-1907-07-front-cycles-formulaire-general.md).
- Composition : [08](./GTA-1907-08-front-cycles-formulaire-composition.md).
- Route, toolbar, chargement des références : [06](./GTA-1907-06-front-cycles-page-fiche.md).

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

`schedule-parameters-view.spec.ts` couvre déjà les dates, `valueAt`, la frise et `historyError`, y compris Oui / Non. Elle reste dans la CI. Le passage minutes ↔ `h:mm` et booléen ↔ `Oui` / `Non` est dans `cycle-catalog-map.spec.ts` (brief 04).

`cycle-parameters-fixture.spec.ts` reste tant que le fichier fixture reste. Elle ne couvre pas le tableau branché sur les références.

Pas de spec nouvelle. Pas de `$typesGraphql`, pas de `vi.mock`, pas de copie d'enum. Une spec qui chargerait un enum runtime depuis `$typesGraphql` s'ajoute en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
