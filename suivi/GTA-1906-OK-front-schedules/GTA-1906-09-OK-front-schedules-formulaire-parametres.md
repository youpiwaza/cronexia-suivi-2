# Formulaire — Paramètres à historique

Brief d'exécution front. Découpage : [GTA-1906-01](./GTA-1906-01-front-schedules.md). Données : [04](./GTA-1906-04-OK-front-schedules-donnees.md). Fiche : [06](./GTA-1906-06-OK-front-schedules-page-fiche.md). Décompte des absences : [07](./GTA-1906-07-OK-front-schedules-formulaire-general-pointages.md).

Troisième onglet de `ScheduleCatalogForm.svelte` : « Paramètres à historique ». L'écran est `ScheduleCatalogParameters.svelte`, la modale est `ScheduleParameterHistoryModal.svelte`. Ils modifient `draft.parameters`. L'enregistrement est celui de la fiche (brief 06).

Le brief 07 lit `ABS_AM`, `ABS_PM` et `ABS_JOUR` dans ce même brouillon. Une valeur ajoutée ici est celle que le décompte affiche.

---
---
---

## Données

Les valeurs viennent du mapper : minutes en base, `h:mm` dans le brouillon, regroupées par code de `ScheduleReference`. Chaque ligne du brouillon porte l'`id` GraphQL quand elle vient de `ScheduleNbrVal`. Une ligne ajoutée ici n'en a pas.

Le mapper ne filtre plus les huit codes du seed. Tout code non vide de `scheduleNbrVals` est conservé, avec son `id` s'il est présent. Une valeur sans minutes, ou sans code, est ignorée. Cela remplace la ligne du brief 04 qui écartait un code hors de ces huit (`AUTRE`). `DUR_PANIER` et `TEST_HISTO` (seed dev, type `Number`) font le même chemin que `ABS_AM`. `PRIME_SAL` (seed dev) est `Boolean` : ses valeurs sont des `ScheduleBolVal`, cette fiche ne les charge pas.

La liste des paramètres n'est plus `scheduleParameterDefs` ni `schedule-parameters-fixture.ts`. Le layout de la fiche (`/admin/schedules/[code]` et `/admin/schedules/new`, `+layout.server.ts`) charge `GET /api/schedule-references` : `code`, `fieldname`, `type`. On garde les lignes dont `type` est la chaîne `Number`. Pas d'import de `ScheduleReferenceTypeEnum`. Échec du chargement : liste vide, la fiche s'ouvre. Les valeurs déjà dans le brouillon restent. Le tableau affiche alors son message vide.

Un code du brouillon absent de cette liste (référence qui n'est pas `Number`, ou liste vide) reste dans `draft.parameters`. Le tableau ne le montre pas. `scheduleNbrValChanges` le compare quand même.

Pour un horaire, une référence `Number` est une durée. Le libellé du tableau est `fieldname`. Le code est `code`. Les huit codes du seed ne sont pas recopiés dans le composant.

`Boolean` et `EnumString` ne sont pas proposés sur cette fiche. La modale sait déjà afficher un entier ou un Oui / Non pour les cycles : on n'y touche pas. L'horaire ouvre la modale avec `kind` `duration`.

`ScheduleNbrValModel` expose `id`. La propriété de classe est `idScheduleNbrVal`, celle que Prisma renvoie. Pas de migration. La fiche (`schedule-catalog.ts`) et `createScheduleNbrVal` sélectionnent `id`. Le fichier généré `graphql.ts` n'est pas édité. `fieldnameHelper` est facultatif : `toScheduleNbrValInput` ne l'envoie pas.

---
---
---

## Tableau

Date « Valeurs en vigueur au », par défaut aujourd'hui. Elle ne s'enregistre pas. La colonne Valeur est `valueAt` à cette date. Rien en vigueur : `—`. « Depuis le » est la date d'effet de cette valeur, en `jj/mm/aaaa`.

`TableAdvanced`, `tableId="schedule-catalog-parameters"`. Pas de recherche, pas de filtre, pas de pagination. Colonnes inchangées : Code, Libellé, Type, Valeur, Depuis le, Historique.

Le badge Type affiche « Durée ». La valeur est triée en minutes (`durationMinutes`) et affichée en `h:mm` (`formatMinutes`).

Seules les références qui ont au moins une valeur sont dans le tableau. Liste vide : « Aucune valeur pour cet horaire. Ajoutez une ligne pour renseigner un paramètre. » Plus de mention des données de démonstration.

Le bouton Historique ouvre la modale de cette référence.

Ajouter une ligne est possible tant qu'il reste une référence sans valeur, et tant que la ligne en cours n'est pas incomplète. Sinon le bouton est désactivé. L'info-bulle dit de renseigner la ligne, ou que tous les paramètres ont déjà une valeur.

La carte d'ajout : code (`code · fieldname`), valeur `hh:mm` (`normalizeDurationInput`), date d'effet. Ajouter n'est actif que si le code est choisi, la durée est valide (`isDuration`) et la date est une date ISO (`isIsoDate`). Annuler ferme la carte sans écrire.

Le prop `readOnly` reste. `ScheduleCatalogForm.svelte` le laisse à `false` (brief 07).

---
---
---

## Modale

Titre « Historique du champ {libellé} ». Trois onglets : Affichage, Ajout, Édition. Ajout et Édition sont désactivés en lecture seule. Édition est désactivé s'il n'y a aucune valeur.

Affichage : la frise `historyTimeline` à la date « en vigueur au ». Plus récente en haut. Futur, en vigueur, passé. Le composant `Line` déjà utilisé reste.

Ajout : valeur et date. Refus si la durée est invalide, si la date est vide, ou si une valeur existe déjà à cette date. Ce refus de date est celui de l'écran. `ScheduleNbrVal` n'a pas d'unicité sur l'horaire, la référence et `effectDate`. Pas de migration. La nouvelle ligne rejoint l'historique, triée, et le formulaire d'ajout se vide. On reste sur l'onglet Ajout.

Édition : toutes les lignes, valeur et date. `historyError` refuse une valeur invalide, une date invalide, ou deux fois la même date. Enregistrer remplace l'historique de ce seul paramètre. Une ligne qui avait un `id` le garde. Vider toutes les lignes retire le paramètre du tableau et ferme la modale. `required` reste faux : un horaire peut n'avoir aucune valeur pour une référence.

La modale écrit dans le brouillon. Rien n'est envoyé avant l'enregistrement de la fiche. L'onglet Ajout crée une ligne sans `id`.

---
---
---

## Enregistrement

C'est celui de la fiche, pas un second bouton. L'en-tête part d'abord (`createSchedule` ou `updateSchedule`). S'il échoue, aucune valeur n'est envoyée.

Sinon `scheduleNbrValChanges` compare le dernier brouillon enregistré au brouillon courant. Ordre : suppressions, mises à jour, créations.

- Un `id` présent avant et absent du brouillon : `POST /api/schedule-nbr-val/delete`, corps `{ id }`.
- Le même `id`, durée ou date différente : `POST /api/schedule-nbr-val/update`, corps `{ id, value, effectDate }`. `value` est en minutes (`timeToMinutes`).
- Une ligne sans `id` : `POST /api/schedule-nbr-val/create`, corps de `toScheduleNbrValInput` (minutes, date, `schedule.connect.code`, `scheduleReference.connect.code`).
- Un `id` seulement sur le brouillon (création déjà renvoyée) repart en mise à jour, pour ne pas recréer la ligne.

Chaque `id` créé est écrit sur la ligne du brouillon tout de suite. Si un appel suivant échoue, le message de l'API reste affiché. La base de comparaison des paramètres ne bouge pas. Les ids déjà reçus restent en mémoire, un nouvel enregistrement ne les recrée pas. Si l'en-tête venait d'être créé, son `idSchedule` est retenu : l'enregistrement suivant est une mise à jour, pas une seconde création. Succès : `mergeSavedSchedule` garde `draft.parameters`, ids compris.

---
---
---

## Fichiers

Déjà en place, sous `cronexia-gta-front-v2/app/src/`. Ce brief en fixe le comportement.

Dossier `routes/components/cronexia/schedule-catalog/` :

- `ScheduleCatalogForm.svelte` — onglet.
- `ScheduleCatalogParameters.svelte` — tableau et carte d'ajout.
- `ScheduleParameterHistoryModal.svelte` — modale, `kind` `duration`.
- `schedule-parameters-view.ts` — `valueAt`, `historyTimeline`, `historyError`, `isDuration`, `isIsoDate`.
- `schedule-catalog-map.ts` — `parametersFromRaw`, `toScheduleNbrValInput`, `scheduleNbrValChanges`.
- `schedule-catalog-draft.ts` — `mergeSavedSchedule`.

Fiche `routes/(app)/(without-filters)/admin/schedules/(fiche)/` :

- `+layout.server.ts` — références `Number`.
- `[code]/+page.server.ts` — fiche, `scheduleNbrVals`.
- `+layout.svelte` — en-tête, puis les trois POST (`persist`, `applyParameterChanges`).

Routes et mutations :

- `lib/graphql/schedules/queries/schedule-catalog.ts` — sélection `id`.
- `lib/graphql/schedule-references/queries/scheduleReferences.ts`.
- `lib/graphql/schedule-nbr-val/mutations/` — create, update, delete.
- `routes/api/schedule-references/+server.ts`.
- `routes/api/schedule-nbr-val/create/`, `update/`, `delete/`.

Back : `cronexia-gta-back/app/src/schedule-nbr-vals/models/schedule-nbr-val.model.ts`, champ GraphQL `id`.

---
---
---

## Hors de ce brief

- Créer une `ScheduleReference` : pas cette fiche.
- `schedule-parameters-fixture.ts` et `scheduleParameterDefs` restent pour les cycles et la maquette. Le retrait de la maquette est le [10](./GTA-1906-10-front-schedules-retrait-integration.md). Le tableau ne s'en sert plus comme liste.
- Cycles qui réutilisent la modale (entier, Oui / Non) : inchangés.
- Onglet Général et pointages : [07](./GTA-1906-07-OK-front-schedules-formulaire-general-pointages.md).
- Onglet Plages et événements : [08](./GTA-1906-08-OK-front-schedules-formulaire-plages.md).
- Route, toolbar, modale de brouillon sale : [06](./GTA-1906-06-OK-front-schedules-page-fiche.md).

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

`schedule-parameters-view.spec.ts` couvre déjà les dates, `valueAt`, la frise et `historyError`. Elle reste à côté du fichier, dans la CI.

`schedule-catalog-map.spec.ts` couvre les minutes ↔ `h:mm`, la conservation de chaque code et de son `id` (`AUTRE` inclus), et l'ordre suppression / mise à jour / création, y compris un `id` présent seulement sur le brouillon (`DUR_PANIER`). Pas de spec nouvelle. Les deux specs ne sont pas dans `test.exclude`. Chaînes en dur. Pas de `$typesGraphql`, pas de `vi.mock`, pas de copie d'enum. Une spec qui chargerait un enum runtime depuis `$typesGraphql` s'ajoute en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
