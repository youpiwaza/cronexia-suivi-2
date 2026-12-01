# Listes des RF dans les filtres du planning collectif

## Besoin Métier

Actuellement lorsqu’on créé un filtre dans le planning collectif il est possible de sélectionner un ou plusieurs regroupements de ressources basé sur un RF. Le besoin est de filtrer la liste des RF qui peuvent être sélectionner plutôt que de tous les afficher (certains n’ont aucun sens dans un favoris comme par exemple le numéro de rue).

Il faut donc ajouter une propriété aux RF isPlanningFavorite qui sera égale à false par défaut:

Si isPlanningFavorite est faux, le RF correspondant n’apparaitra pas dans la liste des RF des favoris “regroupement de ressources” du planning collectif

Si isPlanningFavorite est vrai, le RF correspondant apparaitra pas dans la liste des RF des favoris “regroupement de ressources” du planning collectif

Après implémentation, passer dans les seeds des resources fields isPlanningFavorite à true pour les champs suivants:

- category
- City
- Contrat / contract
- Country
- cycle
- employmentRatePercent
- hrManager
- job
- Manager
- resourceTimeManagementMethod
- weeklyContractWorkDurationinMinutes

---

## Dev

File locations:

- database for
  - planning faovrite: cronexia-gta-back\app\prisma\schema\planning-favorite.prisma
  - resources fields: cronexia-gta-back\app\prisma\schema\resource-field.prisma
- Backend massive query to get planning datas: cronexia-gta-back\app\src\resources\resources.resolver.ts, line 2825
- Frontend utilisations in plannings and such
  - collective schedule: cronexia-gta-front-v2\app\src\routes\(app)\(with-filters)\collective-schedule
  - individual schedule: cronexia-gta-front-v2\app\src\routes\(app)\(with-filters)\individual-schedule
  - team schedule: cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\team-schedule

- Seeds to update:
  - dev set: cronexia-gta-back\app\prisma\seeds-new\50-dev\resource-fields\resource-fields.dev.seed.ts
  - demo set: cronexia-gta-back\app\prisma\seeds-new\25-demo\resource-fields\resource-fields.demo.seed.ts
  - demo arte set: cronexia-gta-back\app\prisma\seeds-new\26-demo-arte\resource-fields\resource-fields.demo.seed.ts

---

## Plan IA

Ajouter `isPlanningFavorite` (défaut `false`) sur les resource fields, et ne proposer dans la liste « Regroupements » d’un favori de planning collectif que les RF dont le flag est vrai. Un favori déjà enregistré continue de charger les RF auxquels il est relié.

La phrase du besoin « si vrai, le RF n’apparaîtra pas » est un lapsus. Implémentation : `false` masque le champ dans le sélecteur, `true` l’affiche.

La liste sélectionnable n’est pas la requête de données du planning. Elle est construite dans `favorite-form.ts` (`fieldOptions`) à partir de `planningFavoriteDynamicStructure`, qui renvoie aujourd’hui tous les resource fields (`get-planning-favorite-dynamic-structure.ts`, lignes 126–131).

```mermaid
flowchart LR
  schema["ResourceField.isPlanningFavorite"]
  structure["planningFavoriteDynamicStructure"]
  picker["fieldOptions du formulaire favori"]
  datas["resourcesPlanningDatas"]
  schema --> structure
  structure --> picker
  savedFavorite["Favori.resourceFields connect"] --> datas
```

### Noms de seeds (spec vs base)

Passer `isPlanningFavorite: true` sur ces `name`. Le reste reste à `false`.

- `country`, `city`, `manager`, `hrManager`, `contract`, `employmentRatePercent`, `job`, `weeklyContractWorkDurationInMinutes` (la spec écrit `weeklyContractWorkDurationinMinutes`), `resourceTimeManagementMethod`, `cycle`
- `category` n’existe que dans demo et demo-arte. Absent de `resource-fields.dev.seed.ts` : ne pas l’inventer en dev.

Les seeds utilisent `createManyAndReturn` : ils ne mettent pas à jour une base déjà peuplée. Après l’ajout de la colonne, une base locale reste entièrement à `false` tant qu’on ne reseed pas, et le sélecteur est vide. Le signaler à la fin de l’étape seeds. Pas de migration commitée (`app/prisma/schema/migrations` est gitignoré).

### Étape 0 — Autres usages et non-régression

Avant le changement de schéma. Chercher côté front et back chaque consommateur de la liste de RF utilisée comme regroupement, et chaque chemin `resourceField.findMany` / `planningFavorite.resourceFields`. Pour chaque hit : le laisser (non-régression) ou l’ajuster dans une étape suivante. Ne pas commencer l’étape 1 tant que cette liste n’est pas écrite.

Sélecteur de RF de regroupement — le flag s’applique :

- `FavoriteForm.svelte` via `buildFavoriteOptions` (le ticket).
- `report-group-by.ts`, qui réutilise ce builder volontairement (« mêmes regroupements que le planning collectif »). Filtrer `fieldOptions` filtre le group-by des rapports de la même façon. `pruneGroupBy` écarte un critère de rapport enregistré dont le RF n’est pas flaggé.
- `report-group-by.test.ts`. La fixture a `contract` et `manager` sans flag. Après le filtre, ces options disparaissent et les assertions actuelles échouent. Ajustement à l’étape 4 : `isPlanningFavorite: true` sur ces deux champs de fixture. Ne pas changer ce que le test affirme.

Chargement ou persistance d’une sélection déjà enregistrée — ne pas filtrer par le flag :

- `get-resources-planning-datas.ts` et `resourcesPlanningDatas` (`resources.resolver.ts`, ~ligne 2825). Un favori enregistré charge toujours les RF auxquels il est relié, y compris ceux qui ne sont plus proposés dans le sélecteur. Le défaut sans favori (ids contract + department) ne change pas.
- Relation GraphQL `resourceFields` du favori (connect / disconnect à la création et à la mise à jour). Les regroupements déjà enregistrés restent connectés. Pas de rejet serveur d’un nom non flaggé : la mise à jour d’un ancien favori ne le retire pas.
- `groupBy=resourceField:<name>` côté rapports (`report-options.constant.ts`). N’importe quel nom de RF reste valide. Les rapports enregistrés et les appels API directs continuent de fonctionner ; seule la liste proposée à l’écran rétrécit.
- Dossier resource, API client, import CSV, swagger, synchro des droits, assainissement des dates historisées. Ils lisent les définitions de champs, pas le sélecteur de favori.
- Niveaux d’organisation. `organizationLevelGroups` reste non filtré. Un `OrganizationPicker` avec le flag à `false` expose toujours ses niveaux. Le planning individuel masque le bloc regroupement ; le planning d’équipe ne fait que consommer les regroupements enregistrés.
- Formulaire d’admin des resource fields et `FieldsArray`. Hors périmètre.
- Client GraphQL généré. La requête front est une chaîne brute ; `StructureResourceField` est écrit à la main.

Si la recherche trouve un autre sélecteur de la même liste de RF, appliquer la même règle (filtrer les options, garder les noms déjà sélectionnés, ne pas filtrer les données enregistrées) et l’ajouter à l’étape 3. Si elle trouve un chargeur qui casserait quand la colonne vaut `false` par défaut, le laisser tel quel.

### Étape 1 — Colonne et surface GraphQL

Dans `resource-field.prisma`, ajouter `isPlanningFavorite Boolean @default(false)` à côté de `excludeSelf`.

Reproduire `excludeSelf` pour que create / update / where / order continuent de fonctionner :

- `resource-field.entity.ts`
- `resource-field.model.ts`
- `create-resource-field.input.ts` et `create-many-resource-fields.input.ts` (`UpdateResourceFieldInput` est un `PartialType` du create)
- `where-resource-field.input.ts`, `order-by-resource-field.input.ts`
- `resource-field-distinct.enum.ts` et les deux branches `distinct === 'all'` / par champ dans `resource-fields.resolver.ts`
- Requêtes d’exemple sous `resource-fields/docs/` qui listent déjà `excludeSelf`

Ne pas traiter le flag à part dans `ResourceFieldsService` (contrairement à `isReadOnly`). Optionnel à la création, défaut `false`.

Migration appliquée en local (`bun prisma migrate dev`). Ne pas générer ni committer la migration depuis le shell de la session, sauf demande explicite.

### Étape 2 — Seeds

Sur chaque objet `create` concerné, `isPlanningFavorite: true` dans :

- `cronexia-gta-back/app/prisma/seeds-new/50-dev/resource-fields/resource-fields.dev.seed.ts` (pas de `category`)
- `cronexia-gta-back/app/prisma/seeds-new/25-demo/resource-fields/resource-fields.demo.seed.ts`
- `cronexia-gta-back/app/prisma/seeds-new/26-demo-arte/resource-fields/resource-fields.demo.seed.ts`

### Étape 3 — Filtre du sélecteur

- Demander `isPlanningFavorite` sur `resourceFields` dans `planningFavoriteDynamicStructure.ts`.
- L’ajouter sur `StructureResourceField`.
- Dans `fieldOptions`, garder un champ si `name` est renseigné, `type !== 'OrganizationPicker'`, et (`isPlanningFavorite === true` ou le nom est dans l’ensemble « déjà sélectionné »).
- `buildFavoriteOptions(structure, selectedResourceFieldNames?)` transmet cet ensemble. `report-group-by.ts` continue de l’appeler sans noms supplémentaires.
- `FavoriteForm.svelte` : passer `form.resourceFields` à `buildFavoriteOptions`. `organizationLevelGroups(structure)` reste non filtré.

### Étape 4 — Test unitaire front

Nouvelle spec à côté de l’existante, par exemple `favorite-form-resource-fields.spec.ts`. Elle n’importe que `buildFavoriteOptions` et `organizationLevelGroups` depuis `favorite-form`, déjà chargé par `favorite-form-counters-panel.spec.ts`, qui n’est pas dans `test.exclude`. Ne pas ajouter cette spec à `test.exclude` de `vite.config.ts`. Ne pas mocker `$typesGraphql`.

Cas :

- un champ string `isPlanningFavorite: false` est absent des options `resourceFields`
- un champ `isPlanningFavorite: true` est présent (`country`)
- un `OrganizationPicker` reste hors des options `resourceFields` même si le flag est vrai
- `organizationLevelGroups` renvoie toujours les niveaux d’un `OrganizationPicker` dont le flag est faux
- un champ faux dont le nom est passé comme déjà sélectionné reste dans les options

Ajustement de l’étape 0 : dans `report-group-by.test.ts`, `isPlanningFavorite: true` sur `contract` et `manager`. Laisser les assertions telles quelles.

Ne pas lancer les specs ici. Les faire tourner depuis `cronexia-gta-front-v2/app` (la nouvelle spec et `report-group-by.test.ts`) et coller les résultats.
