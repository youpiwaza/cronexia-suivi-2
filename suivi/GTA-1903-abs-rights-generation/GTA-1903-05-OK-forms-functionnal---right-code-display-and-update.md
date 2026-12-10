# ✅ Done / GTA-1903 — Étape 0 : toolbar de la fiche droit

Plan d'implémentation de la barre d'outils sur `/admin/right/code`. Cette étape ne charge pas l'API, ne rend aucun champ éditable et n'enregistre rien.

Les étapes 1 à 7 sont plus bas.

## ✅ Done / Périmètre

La page affiche encore la fixture. Le travail est le contrat de la barre, le même que les fiches cycle et horaire, et le helper qui affichera plus tard les erreurs du dictionnaire Cronexia.

À modifier :

- [`AdminRightConfigPage.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigPage.svelte)

À créer, à côté de ce composant :

- `admin-right-config-error.ts`
- `admin-right-config-error.spec.ts`

À vérifier, sans les modifier :

- [`page-config.ts`](../../../cronexia-gta-front-v2/app/src/config/page-config.ts), entrée `/^\/admin\/right(\/|$)/` (vers la ligne 598). Elle a déjà `hasToolbar: true`, `toolbarCreateTitle: 'Ajouter un droit'` et `heightManagement: 'classic'`.
- Le chemin passé à `attachPageBehavior` reste `/admin/right`.

À ne pas modifier :

- [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/right/code/[[code]]/+page.svelte>) et la fixture
- [`AdminRightConfigForm.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigForm.svelte), [`AdminRightConfigList.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigList.svelte), [`AdminRightConfigEvents.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigEvents.svelte)
- [`Toolbar.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/common/toolbar/Toolbar.svelte). Les libellés « Enregistrer » et « Annuler » y sont fixes. `page-config` ne porte que les tooltips créer, supprimer et modifier.
- `code2`, `code-po`, `rights-admin-config2`, `rights-admin-config-po`
- le dictionnaire d'erreurs back, Prisma, les routes API
- le bouton « + Nouveau » de la liste. Il appartient au plan 05.2. `toolbarDeleteTitle` appartient au plan 05.3.

Références de comportement :

- [`cycles/(fiche)/+layout.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/cycles/(fiche)/+layout.svelte>)
- [`schedules/(fiche)/+layout.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/schedules/(fiche)/+layout.svelte>)
- [`schedule-catalog-error.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule-catalog/schedule-catalog-error.ts) et sa spec
- [`notifications.md`](../../../cronexia-gta-front-v2/_docs/toolbox/notifications.md)

## ✅ Done / Barre

Aujourd'hui `toolbarBehavior()` pose `formActions: []`, `onSave` et `onCancel` à `null`, et `onDuplicate` sur `alert('à implémenter')`. Dupliquer s'affiche dès que `onDuplicate` est posé, en dehors de `formActions`.

Comportement visé, calqué sur les cycles :

- `formActions` vaut `['save', 'cancel']`. Créer, modifier et supprimer restent absents de ce tableau : les boutons correspondants ne s'affichent pas.
- `onDuplicate` n'est plus fourni. Le bouton Dupliquer disparaît.
- `hasChanged` reste `false`. `onSave` et `onCancel` restent `null`. [`Toolbar.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/common/toolbar/Toolbar.svelte) grise Enregistrer quand `hasChanged` est faux ou quand `onSave` est nul, et grise Annuler dans le même cas hors mode création ou édition. Les deux boutons sont donc visibles et inactifs.
- Réattacher la barre quand le comportement change, comme le layout cycles : `$effect` qui appelle `resetToolbarState` puis `attachPageBehavior('/admin/right', toolbarBehavior())`, `afterNavigate` qui réattache, `onDestroy` qui remet la barre à zéro. Le `onMount` actuel ne suffira plus dès que `hasChanged` bougera.
- Poser les deux modales du layout cycles, « Annuler les modifications ? » et « Quitter sans enregistrer ? », et le `beforeNavigate` qui annule la navigation quand le brouillon est sale. Avec `hasChanged` à faux, elles ne s'ouvrent pas. Le câblage est en place pour l'étape de chargement.

`onCreate` reste `null`. Le titre « Ajouter un droit » reste dans `page-config` pour le plan 05.2.

## ✅ Done / Erreurs

Créer le helper maintenant, pour que les étapes d'écriture utilisent le même canal. Aucun POST dans cette étape, donc la page ne l'appelle pas encore.

Fichier `admin-right-config-error.ts`, même règle que `scheduleUserMessage` :

- la fonction reçoit le corps JSON (`message`, `cronexiaCode`) et une phrase de repli ;
- elle renvoie `message` quand `cronexiaCode` et `message` sont des chaînes non vides ;
- sinon elle renvoie la phrase de repli.

Constante de repli pour l'enregistrement : `L'enregistrement n'a pas abouti. Vérifiez les champs et réessayez.`

Identifiant de notification, pour les étapes suivantes : `admin-right-save`. L'appel sera `notifyError(message, { id: 'admin-right-save' })` depuis `$lib/notifications.svelte`. Un second échec met à jour le même toast. `dismissNotification` de cet id au début d'une nouvelle tentative et après un enregistrement réussi. Le `messageTech` et un message sans `cronexiaCode` ne s'affichent pas : ils tombent sur la phrase de repli.

Les routes d'écriture, plus tard, passent par [`handle-graphql-response.ts`](../../../cronexia-gta-front-v2/app/src/_utility/api/handle-graphql-response.ts), qui place déjà le `messageHuman` fr-FR dans `message` et le code dans `cronexiaCode`. Pas de nouvelle entrée de dictionnaire dans cette étape. Les codes `CRO_AR_000000017` à `CRO_AR_000000019` existent déjà pour la population par défaut.

## ✅ Done / Tests

Consignes : [`instructions-tests-unitaires.md`](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

Spec `admin-right-config-error.spec.ts`, sur le modèle de [`cycle-catalog-error.spec.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/cycle-catalog/cycle-catalog-error.spec.ts) :

- avec un `cronexiaCode` non vide et un `message` non vide, la fonction renvoie ce message ;
- avec un message sans code, un code vide, ou un corps nul, elle renvoie la phrase de repli.

Le fichier testé n'importe pas d'enum depuis `$typesGraphql`. La spec n'entre pas dans `test.exclude` de [`vite.config.ts`](../../../cronexia-gta-front-v2/app/vite.config.ts). Pas de `vi.mock('$typesGraphql')`.

L'agent ne lance pas `bun run test`. Demander à l'utilisateur de le lancer depuis `cronexia-gta-front-v2/app`.

## ✅ Done / Contrôle navigateur

Sur `http://localhost:5173/admin/right/code` :

- la barre affiche Enregistrer et Annuler, tous deux inactifs ;
- elle n'affiche ni Dupliquer, ni Supprimer, ni Créer ;
- le bouton « + Nouveau » de la liste est toujours là, et ne fait toujours rien ;
- la fixture et les champs en lecture seule sont inchangés.

# ✅ Done / GTA-1903 — Étape 1 : chargement et brouillon

La fiche lit le droit en base à la place de la fixture. Le brouillon et la baseline existent. Enregistrer et Annuler suivent le sale. Aucun champ ne devient éditable : avec le formulaire encore en lecture seule, les deux boutons restent inactifs. La preuve du sale est la spec du brouillon.

## ✅ Done / Périmètre

À créer :

- [`+page.server.ts`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/right/code/[[code]]/+page.server.ts>), à côté de la page. Modèle de chargement : [`absence-rights/[[code]]/+page.server.ts`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/absence-rights/[[code]]/+page.server.ts>) pour les URLs, et [`cycles/(fiche)/[code]/+page.server.ts`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/cycles/(fiche)/[code]/+page.server.ts>) pour l'erreur de chargement.
- `admin-right-config-draft.ts` et `admin-right-config-draft.spec.ts`, à côté de [`AdminRightConfigPage.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigPage.svelte). Modèle : [`cycle-catalog-draft.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/cycle-catalog/cycle-catalog-draft.ts).
- [`api/ar-version/update/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/ar-version/update/+server.ts)
- [`updateArVersion.ts`](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-version/mutations/updateArVersion.ts)

À modifier :

- [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/right/code/[[code]]/+page.svelte>) : elle lit `data`, elle n'importe plus la fixture.
- [`AdminRightConfigPage.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigPage.svelte) : brouillon, baseline, `hasChanged`, modales branchées sur ce brouillon.
- [`absenceRight.ts`](../../../cronexia-gta-front-v2/app/src/lib/graphql/absence-right/queries/absenceRight.ts) : ajouter les ids manquants.
- [`absenceRights.ts`](../../../cronexia-gta-front-v2/app/src/lib/graphql/absence-right/queries/absenceRights.ts) : ajouter `managedByDaysOrHours` sur `arRightsVersions`. Sans ce champ, [`adminRightListUnitLabel`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/admin-right-config-view.ts) affiche « Jour » pour chaque droit.
- `admin-right-config-error.ts` : ajouter la phrase de repli du chargement, `Le droit n'a pas pu être chargé.`

À ne pas modifier :

- les champs du formulaire, le contexte `BROWSABLE_READONLY_SELECT_CONTEXT`, le select de version, le bouton « + Nouveau »
- `code2`, `code-po`, et leurs dossiers de composants
- le dictionnaire d'erreurs, Prisma, [`api/absence-right/update/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/absence-right/update/+server.ts)
- la page n'appelle pas encore `POST /api/ar-version/update`

## ✅ Done / Chargement

`load` appelle `GET /api/absence-rights` et, quand `params.code` est présent, `GET /api/absence-right?code=`.

- Sans code, et si la liste contient au moins un droit : `redirect` vers `/admin/right/code/{code}` du premier droit, dans l'ordre déjà renvoyé par l'API (`name` croissant). Conserver `?tab=` s'il est présent.
- Liste vide : pas de fiche, boutons inactifs.
- Code inconnu : pas de brouillon. Phrase « Droit introuvable. »
- Réponse `success: false` : passer le corps à `adminRightUserMessage` avec la phrase de repli du chargement. Un message sans `cronexiaCode` ne s'affiche pas tel quel.
- La page notifie cette phrase avec `notifyError(message, { id: 'admin-right-load' })`, une fois par échec, pas à chaque invalidation identique. La zone du formulaire affiche la même phrase, comme la fiche cycle, pour qu'elle reste visible si le toast est fermé.
- Changer de droit dans la liste fait un `goto` vers `/admin/right/code/{code}`, en conservant `?tab=`. Le `beforeNavigate` de l'étape 0 s'applique.

Ids à ajouter dans la query `absenceRight`, à côté des champs déjà lus :

- `acquisitionPeriodicity.idPeriod`
- chaque date relative (`acquisitionStartDate`, `acquisitionEndDate`, `takeStartDate`, `takeEndDate`, `takeOpeningDate`) : `idRelativeDate`
- `counterForMinoration`, `counterForMajoration`, `counterForControl` : `idCounter`
- sur chaque population cible : `population.idPopulation`, `consumptionDelay.idPeriod`, `reportDelay.idPeriod`, `acquisitionCounter.idCounter`, `reportCeilingCounter.idCounter`

La version éditée plus tard est celle de [`resolveAdminRightVersionId`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/admin-right-config-view.ts) : la date d'effet la plus récente. Le select de version reste affiché comme aujourd'hui. Son changement reste local.

## ✅ Done / Brouillon

`structuredClone` du droit chargé. `baseline` est `JSON.stringify` de cette copie. `hasChanged` est vrai quand le JSON du brouillon diffère de la baseline.

Fonctions pures dans `admin-right-config-draft.ts` :

- copie indépendante de la source ;
- `canSave` : sale, code non vide, et `isRightsAlreadyCalculated` faux ;
- décision de quitter, même règle que `cycleLeaveDecision` : « enregistrer » alors que `canSave` est faux revient à rester ;
- Annuler reconstruit le brouillon depuis la baseline.

`import type` seulement dans ce module. Pas d'enum valeur depuis `$typesGraphql`, pour que la spec reste dans la suite CI.

Dans la page, quand le droit chargé change, remplacer brouillon et baseline, comme `openDraft` sur les cycles. `onSave` et `onCancel` ne sont posés que si `canSave` ou le sale l'exigent. `isRightsAlreadyCalculated` laisse `onSave` à `null`. Les modales de l'étape 0 lisent ce sale : Annuler restaure la baseline, Quitter sans enregistrer suit la navigation, Enregistrer et quitter reste sur la fiche tant que `canSave` est faux.

Aucun champ n'écrit dans le brouillon dans cette étape. Le sale ne se voit donc pas dans le navigateur.

## ✅ Done / Route version

Créer la mutation `updateArVersion` et `POST /api/ar-version/update`. La route déduit `where.idArVersion` du corps, transmet `data` à la mutation, et renvoie le résultat via [`handleGraphQLResponse`](../../../cronexia-gta-front-v2/app/src/_utility/api/handle-graphql-response.ts). Elle ne mappe pas encore les champs nested : les onglets suivants ajouteront la période, les dates relatives et les compteurs. La page ne l'appelle pas.

## ✅ Done / Tests

Consignes : [`instructions-tests-unitaires.md`](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

`admin-right-config-draft.spec.ts`, objets simples, sans enum :

- muter la copie ne change pas la source ;
- JSON identique : pas sale ; un libellé différent : sale ;
- `canSave` faux si propre, si le code est vide, ou si `isRightsAlreadyCalculated` est vrai ;
- `canSave` vrai si sale, code renseigné, droits pas encore calculés ;
- « enregistrer » alors que `canSave` est faux donne « rester ».

Pas d'ajout dans `test.exclude`. Pas de `vi.mock('$typesGraphql')`.

L'agent ne lance pas `bun run test`. Demander à l'utilisateur de le lancer depuis `cronexia-gta-front-v2/app`.

## ✅ Done / Contrôle navigateur

Sur `http://localhost:5173/admin/right/code` :

- l'adresse devient `/admin/right/code/{code}` d'un droit seed ;
- la liste affiche les droits de la base, avec l'unité Jour ou Heure ;
- le formulaire affiche les libellés du droit seed ;
- Enregistrer et Annuler restent inactifs ;
- un code inconnu affiche la notification `admin-right-load` et la phrase dans la page, sans la fixture ;
- le bouton « + Nouveau » est inchangé ;
- `/admin/right/code2` et `/admin/right/code-po` affichent toujours leur fixture.

# ✅ Done / GTA-1903 — Étape 2 : Identification

Code, libellé court et libellé long sont éditables et partent dans `POST /api/absence-right/update`. L'événement associé s'affiche depuis le droit chargé et n'est pas enregistré. Le select Version n'entre pas dans le POST. Un code déjà pris renvoie `CRO_AR_000000022`.

## ✅ Done / Périmètre

À modifier :

- [`AdminRightConfigForm.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigForm.svelte), onglet Identification seulement. Les trois `InputText` (vers les lignes 285 à 298) perdent `isReadOnly` et écrivent dans le brouillon de l'étape 1. Ils restent requis.
- [`AdminRightConfigEvents.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigEvents.svelte) : plus d'import de `adminRightConfigEvents`. Les options viennent de `absenceRight.absenceRightPriorities`. Le select passe `isReadOnly`.
- [`AdminRightConfigPage.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigPage.svelte) : Enregistrer envoie le corps d'identification, puis recharge. Un changement de code fait un `goto` vers `/admin/right/code/{nouveauCode}` en conservant `?tab=`.
- `admin-right-config-draft.ts` et sa spec : `canSave` exige aussi les deux libellés. Ajouter le corps du POST.
- [`absence-rights.service.ts`](../../../cronexia-gta-back/app/src/absence-rights/absence-rights.service.ts), méthode `update` : enrichir le `P2002` sur `code`.
- [`cronexia-error-dictionnary.ts`](../../../cronexia-gta-back/app/src/_utility/error/cronexia-error-dictionnary.ts) : ajouter `CRO_AR_000000022` juste après `CRO_AR_000000021` (vers la ligne 1546), avant le bloc `CRO_EBD_`.
- `absence-rights/functions/absence-right-unique-cronexia.ts` (+ spec) : cible Prisma `code` → `CRO_AR_000000022`.

Déjà en place, à appeler tel quel :

- [`api/absence-right/update/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/absence-right/update/+server.ts). Avec `idAbsenceRight` dans le corps, le `where` est l'id, et `code` peut changer. La route écrit `code`, `labelShort` et `labelLong` quand ils sont présents.

À ne pas modifier :

- les autres onglets, le contexte `BROWSABLE_READONLY_SELECT_CONTEXT` (les selects de cet onglet restent en lecture seule)
- le select Version : il reste affiché, son changement reste local, il n'est pas dans le POST
- `name` : pas dans le formulaire, pas dans le corps
- `effectDateEnd`, `isAllowToChangeEvents`, `isRightsAlreadyCalculated`
- `code2`, `code-po`, Prisma
- le bouton « + Nouveau »

## ✅ Done / Champs

Les trois textes sont liés au brouillon. Les autres champs du droit affiché restent en lecture seule.

Si `isRightsAlreadyCalculated` est vrai, les trois textes redeviennent en lecture seule. Le bandeau cadenas est déjà dans le formulaire. `onSave` reste `null`, comme `canSave` à l'étape 1.

`canSave` devient : sale, code non vide, libellé court non vide, libellé long non vide, droits pas encore calculés.

## ✅ Done / Enregistrement

Au début de la tentative, `dismissNotification('admin-right-save')`.

Corps, construit par une fonction pure du brouillon :

- `idAbsenceRight`
- `code` trimé
- `labelShort` trimé
- `labelLong` trimé

`POST /api/absence-right/update`.

Succès : `dismissNotification('admin-right-save')`, recharger la fiche. Si le code a changé, `goto` vers la nouvelle URL puis le chargement de l'étape 1 remplace brouillon et baseline. Sinon, la baseline reprend le droit rechargé. La liste à gauche montre le nouveau libellé.

Échec : `notifyError` avec l'id `admin-right-save` et `adminRightUserMessage`. La phrase de repli est celle de l'étape 0. Le brouillon sale reste à l'écran.

## ✅ Done / Code déjà utilisé

`AbsenceRight.code` est unique. `AbsenceRightsService.update` fait aujourd'hui un `prisma.absenceRight.update` direct. Sur un `P2002` dont la cible est `code`, poser `error['errorCronexia']` puis relancer l'erreur, comme `rethrowCycleUnique` dans [`cycles.service.ts`](../../../cronexia-gta-back/app/src/cycles/cycles.service.ts).

`CRO_AR_000000022` :

- criticité `error`
- français : `Le code doit être unique et « {value} » est déjà utilisé.`
- anglais : `The code must be unique and "{value}" is already used.`
- `messageTech` : `AbsenceRightsService > P2002 unique constraint on AbsenceRight.code`
- variable `{value}` : le code envoyé

[`handle-graphql-response.ts`](../../../cronexia-gta-front-v2/app/src/_utility/api/handle-graphql-response.ts) met déjà ce `messageHuman` dans `message` avec le `cronexiaCode`. Un autre `P2002` reste sans code Cronexia : l'écran affiche la phrase de repli.

## ✅ Done / Événement

Le select lit le premier événement de `absenceRightPriorities`, trié par `priority` croissante, comme aujourd'hui. Les options sont ces événements chargés, avec leur pastille de couleur. Pas d'écriture `ArPriority`. Le rang et l'exercice restent sur la législation.

## ✅ Done / Tests

Consignes : [`instructions-tests-unitaires.md`](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

Étendre `admin-right-config-draft.spec.ts` :

- `canSave` faux si le libellé court ou le libellé long est vide ;
- le corps du POST contient l'id, le code trimé et les deux libellés trimés, et pas `name`, `effectDateEnd`, ni l'id de version.

Pas d'enum valeur depuis `$typesGraphql`. Pas d'ajout dans `test.exclude`. Pas de `vi.mock('$typesGraphql')`.

L'agent ne lance pas `bun run test`. Demander à l'utilisateur de le lancer depuis `cronexia-gta-front-v2/app`.

## ✅ Done / Contrôle navigateur

Sur `http://localhost:5173/admin/right/code/{code}?tab=identification`, avec un droit dont les droits ne sont pas encore calculés :

- modifier le libellé court active Enregistrer et Annuler ;
- Annuler restaure le libellé et rend les deux boutons inactifs ;
- Enregistrer, recharger : le libellé tient, la liste aussi ;
- changer le code pour un code déjà pris affiche la notification `admin-right-save` avec la phrase du dictionnaire, et le brouillon reste sale ;
- changer le code pour un code libre ouvre `/admin/right/code/{nouveauCode}?tab=identification` ;
- l'événement associé ne se modifie pas ;
- un droit avec `isRightsAlreadyCalculated` garde les trois champs en lecture seule et Enregistrer inactif ;
- les autres onglets sont inchangés.

# ✅ Done / GTA-1903 — Étape 3 : Gestion et acquisition

L'unité et la périodicité s'enregistrent sur la version. La valeur, le solde minimum et le report s'enregistrent sur la population `isDefault`. Les autres onglets restent en lecture seule.

## ✅ Done / Périmètre

À modifier :

- [`AdminRightConfigForm.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigForm.svelte), onglet Gestion seulement (vers les lignes 316 à 441).
- [`api/ar-version/update/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/ar-version/update/+server.ts) : accepter `managedByDaysOrHours` et `acquisitionPeriodicity` en nested.
- [`api/ar-population-target/update/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/ar-population-target/update/+server.ts) : accepter la mise à jour du délai, sa création, et son `disconnect`. Aujourd'hui la route ne fait qu'un `connect` sur un id de période.
- [`update-ar-population-target.input.ts`](../../../cronexia-gta-back/app/src/ar-population-targets/dto/update-ar-population-target.input.ts) : `isDefault` sans `defaultValue` GraphQL à l'update (sinon CRO_AR_000000018 sur enregistrement Gestion). Nested period/counter one-to-many côté back pour create/update/disconnect du délai et des compteurs.
- `admin-right-config-draft.ts` et sa spec : population par défaut, corps version, corps population.
- [`AdminRightConfigPage.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigPage.svelte) : Enregistrer envoie aussi ces deux POST quand leur morceau est sale.

À ne pas modifier :

- [`ArAcquisitionFields.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/ArAcquisitionFields.svelte). Il reste en lecture seule : le formulaire dev et l'onglet Populations l'utilisent.
- les onglets Populations, Exercice, Compteurs, Paramètres avancés
- `code2`, `code-po`, le dictionnaire, Prisma
- le bouton « + Nouveau »

## ✅ Done / Population lue

Remplacer `targetedPopulations[0]` pour cet onglet par la ligne dont `isDefault` est vrai. La fonction vit dans le module de brouillon : elle reçoit la version et renvoie cette ligne, ou rien.

Sans ligne `isDefault`, les champs de valeur, de solde et de report restent vides et ne partent pas au POST. L'unité et la périodicité, elles, sont sur la version et s'enregistrent quand même.

## ✅ Done / Champs

Retirer `setContext(BROWSABLE_READONLY_SELECT_CONTEXT, true)`. Chaque select qui n'est pas de cet onglet garde `isReadOnly`, y compris le select Version et l'événement associé.

Deviennent éditables, sur le brouillon :

- unité (`managedByDaysOrHours`)
- périodicité : valeur et unité. S'il n'y a pas encore de période, afficher les deux champs vides, plus le texte « - »
- type d'acquisition, puis la valeur ou le compteur. Les compteurs viennent de `GET /api/counters` (`code`, `labelShort`). La valeur du select est le `code`
- solde minimum
- le switch Report écrit le brouillon. Coupé, il retire `reportDelay` et pose `isReportAutomatic` à faux, pour que le JSON du brouillon diffère de la baseline. Allumé, il montre le délai en valeur + unité à la place du texte figé, le report automatique, et le plafond (constante ou compteur)

`canSave` exige, en plus des règles de l'étape 2 : une unité, une périodicité complète, et une valeur d'acquisition. Type constante : un nombre. Type compteur : un `code` de compteur. Sans population par défaut, ces exigences de population ne s'appliquent pas.

Si `isRightsAlreadyCalculated` est vrai, tout l'onglet reste en lecture seule.

## ✅ Done / Enregistrement

Un seul Enregistrer. Chaque morceau sale part dans son POST. L'en-tête de l'étape 2 part seulement s'il est sale.

Version, `POST /api/ar-version/update`, `where.idArVersion` :

- `managedByDaysOrHours`
- `acquisitionPeriodicity` : `update` avec `where.idPeriod` si l'id est là, sinon `create` avec `value` et `unit`. Le nested est [`NestedPeriodManyToOneInput`](../../../cronexia-gta-back/app/src/periods/dto/nested/nested-many-to-one-period.input.ts). Ça passe par `ArVersionsService.update`, qui recalcule les helpers.

Population par défaut, `POST /api/ar-population-target/update`, `where.idArPopulationTarget` :

- `acquisitionValueType`, `acquisitionValue`, `minimumAllowedBalance`
- compteur d'acquisition : `connect` par `code`, ou `disconnect` quand le type redevient une constante
- `isReportAutomatic`
- délai : `update` de la période, `create` s'il n'y a pas d'id, ou `disconnect: [{ idPeriod }]` quand le switch est coupé
- plafond : type, valeur, ou compteur par `code`

Ordre : version, puis population. Si la version échoue, la population ne part pas. Si la population échoue après la version, `notifyError` avec l'id `admin-right-save`, puis recharger la fiche. Les refus `CRO_AR_000000017`, `CRO_AR_000000018` et `CRO_AR_000000019` arrivent déjà avec leur `messageHuman`. Les afficher tels quels.

Succès des morceaux envoyés : recharger, comme à l'étape 2. `dismissNotification('admin-right-save')` au début de la tentative et après le succès.

## ✅ Done / Tests

Consignes : [`instructions-tests-unitaires.md`](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

Étendre `admin-right-config-draft.spec.ts` avec des objets simples. Pas d'import d'enum valeur, pas d'ajout dans `test.exclude`.

- la population par défaut est la ligne `isDefault`, pas la première ;
- sans cette ligne, le corps population est absent ;
- le corps version porte l'unité et la périodicité en `update` ou en `create` ;
- le corps population porte la valeur, le solde, le compteur par `code` ;
- switch coupé : `disconnect` du délai et `isReportAutomatic` à faux ;
- `canSave` faux si l'unité, la périodicité ou la valeur d'acquisition manque.

L'agent ne lance pas `bun run test`. Demander à l'utilisateur de le lancer depuis `cronexia-gta-front-v2/app`.

## ✅ Done / Contrôle navigateur

Sur `http://localhost:5173/admin/right/code/{code}?tab=gestion`, droit pas encore calculé, avec une population `isDefault` :

- changer l'unité ou la valeur active Enregistrer et Annuler ;
- Annuler restaure l'onglet ;
- Enregistrer, recharger : l'unité, la périodicité, la valeur et le solde tiennent ;
- couper Report, enregistrer, recharger : le switch reste coupé ;
- un droit sans population `isDefault` laisse la valeur et le report vides, et enregistre quand même l'unité ;
- un droit déjà calculé garde l'onglet en lecture seule ;
- Populations, Exercice, Compteurs et Paramètres avancés restent en lecture seule.

# ✅ Done / GTA-1903 — Étape 4 : Populations

La seule écriture de l'onglet est `resetRightsOnPopulationExit` sur la version. Les populations chargées s'affichent. Les lignes qui ne sont pas `isDefault` ne s'éditent pas.

## ✅ Done / Périmètre

À modifier :

- [`AdminRightConfigForm.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigForm.svelte), onglet Populations (vers les lignes 443 à 469). Le switch « Remise à zéro à la sortie de population » écrit `resetRightsOnPopulationExit` sur la version du brouillon.
- [`VersionPopulationsSection.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/VersionPopulationsSection.svelte) : quand `asFields` est vrai, les interrupteurs « Gestion par exception » et Report passent `isReadOnly`. Le formulaire dev ne passe pas `asFields`, il ne change pas.
- [`api/ar-version/update/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/ar-version/update/+server.ts) : accepter le booléen en plus de l'unité et de la périodicité.
- `admin-right-config-draft.ts` et sa spec : le corps version inclut ce booléen quand il diffère de la baseline.

À ne pas modifier :

- le switch « Vérifier l'appartenance à la population cible à la date de prise ». Il reste `value={true}` et `isReadOnly`. Pas de colonne.
- la création, la suppression et l'édition des lignes `ArPopulationTarget`
- Exercice, Compteurs, Paramètres avancés
- `code2`, `code-po`, le dictionnaire, Prisma
- le bouton « + Nouveau »

## ✅ Done / Affichage

`VersionPopulationsSection` reçoit la version du brouillon, avec `tidy`, `acquisitionDefaultSwitch` et `asFields`, comme aujourd'hui. Les lignes viennent de `targetedPopulations` chargé à l'étape 1. La ligne `isDefault` affiche déjà « Population par défaut ». Les autres restent des accords fermés en lecture seule.

Les interrupteurs locaux de cette section (acquisition spécifique, report par population) ne sont pas des colonnes. En lecture seule, un clic ne change plus le brouillon.

## ✅ Done / Enregistrement

Le booléen part dans le même `POST /api/ar-version/update` que l'étape 3, `where.idArVersion`, seulement s'il est sale. Un enregistrement qui ne touche que ce switch n'envoie pas le POST population.

Succès et échec : même canal que l'étape 3, id `admin-right-save`, rechargement après succès.

Si `isRightsAlreadyCalculated` est vrai, le switch reste en lecture seule et `onSave` reste `null`.

## ✅ Done / Tests

Consignes : [`instructions-tests-unitaires.md`](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

Étendre `admin-right-config-draft.spec.ts` :

- le corps version contient `resetRightsOnPopulationExit` quand le booléen a changé ;
- inchangé, le champ est absent du corps ;
- le corps population de l'étape 3 ne part pas pour ce seul changement.

Pas d'enum valeur, pas d'ajout dans `test.exclude`.

L'agent ne lance pas `bun run test`. Demander à l'utilisateur de le lancer depuis `cronexia-gta-front-v2/app`.

## ✅ Done / Contrôle navigateur

Sur `http://localhost:5173/admin/right/code/{code}?tab=populations`, droit pas encore calculé :

- la liste montre les populations du droit seed, avec « Population par défaut » sur la ligne `isDefault` ;
- le switch d'appartenance à la date de prise reste coché et inactif ;
- « Gestion par exception » et les reports par population ne changent pas le brouillon ;
- basculer la remise à zéro active Enregistrer et Annuler ;
- Annuler restaure le switch ;
- Enregistrer, recharger : le switch tient ;
- un droit déjà calculé garde le switch en lecture seule ;
- Exercice, Compteurs et Paramètres avancés restent en lecture seule.

# ✅ Done / GTA-1903 — Étape 5 : Exercice et dates

Le switch, les dates relatives et la politique s'enregistrent sur la version. Le délai de prise après acquisition s'enregistre sur la population `isDefault`. Les bornes concrètes d'`ArExercise` ne se saisissent pas ici.

## ✅ Done / Périmètre

À modifier :

- [`AdminRightConfigForm.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigForm.svelte), onglet Exercice (vers les lignes 470 à 591).
- [`admin-right-config-view.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/admin-right-config-view.ts), `adminRightFormVisibility`, et sa spec déjà exclue de la CI.
- [`api/ar-version/update/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/ar-version/update/+server.ts) : `isManagedByExercise`, `takeByAnticipationPolicy`, et les dates relatives en nested.
- [`api/ar-population-target/update/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/ar-population-target/update/+server.ts) : `consumptionDelay` sur le même modèle que le délai de report de l'étape 3.
- `admin-right-config-draft.ts` et sa spec.

À ne pas modifier :

- les colonnes concrètes d'`ArExercise` (`acquisitionStartDate`, `takeStartDate`, `exerciseYear`, `referenceDate`, `resolvedTakeOpeningDate`)
- Compteurs et Paramètres avancés
- `code2`, `code-po`, le dictionnaire, Prisma
- le bouton « + Nouveau »

## ✅ Done / Champs

Le switch « Droit géré par un exercice » écrit `isManagedByExercise` sur la version du brouillon. Retirer `managedByExerciseOverride` : un état local à côté du brouillon ne rend pas Enregistrer actif.

Quand le switch est allumé, les quatre dates s'affichent. Une date absente n'est plus le texte « - » : c'est un `InputRelativeDate` vide, pour pouvoir la créer. Champs d'une date : `day`, `isMonthRelative`, `month`, `year`.

La politique de prise par anticipation s'affiche dès que le droit est géré par un exercice. Aujourd'hui `showAnticipation` est faux tant qu'aucune politique n'est stockée. L'étendre : vrai aussi quand `isManagedByExercise` est vrai. `showTakeOpening` reste la règle déjà écrite : exercice, et politique `allowedToTakeCurrentRightsNotYetCumulatedBeyondTheDateOfTheDay` (« droits non cumulés au-delà de ce jour »).

`showDelay` reste vrai quand le droit n'est pas géré par un exercice. Le délai lit la population `isDefault`. Sans cette ligne, le délai reste vide et ne part pas au POST.

`canSave`, quand le switch est allumé, exige une politique. Les quatre dates peuvent rester vides : une date vide sans `idRelativeDate` n'est pas créée.

Si `isRightsAlreadyCalculated` est vrai, l'onglet reste en lecture seule.

## ✅ Done / Enregistrement

Même `POST /api/ar-version/update` que les étapes 3 et 4, `where.idArVersion`, pour les champs sales :

- `isManagedByExercise`
- `takeByAnticipationPolicy`
- chaque date sale parmi `acquisitionStartDate`, `acquisitionEndDate`, `takeStartDate`, `takeEndDate`, `takeOpeningDate`

Le nested est [`NestedRelativeDateManyToOneInput`](../../../cronexia-gta-back/app/src/relative-dates/dto/nested/nested-many-to-one-relative-date.input.ts). Avec un `idRelativeDate` : `update`. Sans id, et si le jour est renseigné : `create`. Ça passe par `ArVersionsService.update`, qui recalcule les helpers.

La date d'ouverture ne part que si elle est visible. La masquer en changeant de politique ne l'efface pas.

Le délai, sur la population par défaut, part dans `POST /api/ar-population-target/update` seulement s'il est visible et sale : `update`, ou `create` s'il n'a pas d'`idPeriod`. Passer le droit en exercice ne le `disconnect` pas.

Succès et échec : id `admin-right-save`, rechargement après succès, comme à l'étape 3.

## ✅ Done / Tests

Consignes : [`instructions-tests-unitaires.md`](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

`admin-right-config-view.spec.ts` est déjà dans `test.exclude` de [`vite.config.ts`](../../../cronexia-gta-front-v2/app/vite.config.ts). Y ajouter : la politique s'affiche quand `isManagedByExercise` est vrai, même sans politique stockée. La date d'ouverture et le délai gardent leurs règles actuelles.

`admin-right-config-draft.spec.ts`, objets simples, sans enum valeur, sans nouvel exclude :

- switch allumé sans politique : `canSave` faux ;
- date avec `idRelativeDate` : corps en `update` ;
- date avec un jour et sans id : corps en `create` ;
- date vide sans id : absente du corps ;
- date d'ouverture absente du corps quand elle n'est pas visible ;
- le délai part sur la population `isDefault`, pas sur la première ligne.

L'agent ne lance pas `bun run test`. Demander à l'utilisateur de le lancer depuis `cronexia-gta-front-v2/app`. La spec de visibilité ne tourne qu'en local.

## ✅ Done / Contrôle navigateur

Sur `http://localhost:5173/admin/right/code/{code}?tab=exercice`, droit pas encore calculé :

- allumer le switch affiche les quatre dates et la politique, et active Enregistrer dès qu'une politique est choisie ;
- une date vide se remplit, Enregistrer, recharger : la date et son helper tiennent ;
- la date d'ouverture n'apparaît que pour « droits non cumulés au-delà de ce jour » ;
- couper le switch masque les dates et affiche le délai de prise sur la population par défaut ;
- enregistrer ce délai, recharger : il tient ;
- les dates d'un exercice déjà créé (`ArExercise`) ne sont pas dans cet onglet ;
- un droit déjà calculé garde l'onglet en lecture seule ;
- Compteurs et Paramètres avancés restent en lecture seule.

# ✅ Done / GTA-1903 — Étape 6 : Compteurs et ajustements

Les trois compteurs de la version deviennent des listes branchées sur le catalogue. Les vider retire la relation. Les trois cases « Ajustements manuels » restent inactives.

## ✅ Done / Périmètre

À modifier :

- [`AdminRightConfigForm.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigForm.svelte), onglet Compteurs (vers les lignes 592 à 642). Les trois `InputText` deviennent des `InputSvelecte` effaçables.
- [`api/ar-version/update/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/ar-version/update/+server.ts) : `counterForMinoration`, `counterForMajoration`, `counterForControl`.
- `admin-right-config-draft.ts` et sa spec.
- Le chargement du catalogue, s'il n'est pas déjà fait pour l'étape 3 : `GET /api/counters`, query [`ctCounters`](../../../cronexia-gta-front-v2/app/src/lib/graphql/counter/queries/ctCounters.ts) (`code`, `labelShort`). Une seule liste pour Gestion et pour cet onglet.

À ne pas modifier :

- le groupe « Ajustements manuels » : badge Phase 2, trois cases `isReadOnly`, sans valeur. Pas de colonne sur `AbsenceRight`.
- Paramètres avancés
- `code2`, `code-po`, le dictionnaire, Prisma
- le bouton « + Nouveau »
- pas de `create` de compteur. Le nested [`NestedCtCounterManyToOneInput`](../../../cronexia-gta-back/app/src/ct-counters/dto/nested/nested-many-to-one-ct-counter.input.ts) sert à `connect` et `disconnect` par `code`.

## ✅ Done / Champs

Les trois selects écrivent le brouillon :

- `counterForMinoration`, libellé « Compteur de minoration / prorata »
- `counterForMajoration`
- `counterForControl`, libellé « Compteur de contrôle personnalisé des prises »

La valeur est le `code`. Le libellé d'option est `labelShort`, sinon le code. L'infobulle reste le libellé court du compteur choisi. Les trois notes sous les champs restent.

Vider un select retire le compteur du brouillon. Aucun des trois n'est requis : `canSave` ne change pas pour eux.

Si `isRightsAlreadyCalculated` est vrai, les trois selects restent en lecture seule. Les cases phase 2 le restent dans tous les cas.

## ✅ Done / Enregistrement

Même `POST /api/ar-version/update`, `where.idArVersion`. Pour chaque compteur sale :

- un code : `connect: [{ code }]`
- plus de code, alors que la baseline en avait un : `disconnect: [{ code }]` avec le code de la baseline
- inchangé : champ absent du corps

Succès et échec : id `admin-right-save`, rechargement après succès.

## ✅ Done / Tests

Consignes : [`instructions-tests-unitaires.md`](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

Étendre `admin-right-config-draft.spec.ts`, objets simples, sans enum valeur, sans nouvel exclude :

- un code posé donne `connect: [{ code }]` ;
- un code retiré donne `disconnect` avec le code précédent ;
- un compteur inchangé est absent du corps ;
- les trois cases d'ajustement n'apparaissent dans aucun corps.

L'agent ne lance pas `bun run test`. Demander à l'utilisateur de le lancer depuis `cronexia-gta-front-v2/app`.

## ✅ Done / Contrôle navigateur

Sur `http://localhost:5173/admin/right/code/{code}?tab=compteurs`, droit pas encore calculé :

- les trois listes proposent les compteurs du catalogue ;
- choisir un compteur, Enregistrer, recharger : le code et l'infobulle tiennent ;
- vider un compteur, Enregistrer, recharger : le champ est vide ;
- les cases « Droits en cours », « Droits acquis » et « Report » restent inactives, avec le badge Phase 2 ;
- un droit déjà calculé garde les trois listes en lecture seule ;
- Paramètres avancés reste en lecture seule.

# ✅ Done / GTA-1903 — Étape 7 : Paramètres avancés

La date de fin d'effet s'enregistre sur le droit, dans le même `POST /api/absence-right/update` que le code et les libellés. La génération s'en sert pour tronquer la fin d'acquisition. Elle n'est pas sur la version.

## ✅ Done / Périmètre

À modifier :

- [`AdminRightConfigForm.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigForm.svelte), onglet Paramètres avancés (vers les lignes 649 à 670). L'`InputDate` « Date de fin d'effet » écrit `effectDateEnd` sur le brouillon, au format `YYYY-MM-DD` déjà produit par `toDateInputValue`.
- [`api/absence-right/update/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/absence-right/update/+server.ts) : une chaîne vide ou `null` devient `null` en base. Aujourd'hui une chaîne vide répond 400, « La date de fin d'effet n'est pas valide ». Une date renseignée reste formatée `YYYY-MM-DD`, comme la route le fait déjà.
- `admin-right-config-draft.ts` et sa spec : le corps d'en-tête de l'étape 2 inclut cette date quand elle est sale.

À ne pas modifier :

- `isAllowToChangeEvents`, `isRightsAlreadyCalculated`
- le dictionnaire, Prisma, `code2`, `code-po`
- le bouton « + Nouveau »

## ✅ Done / Champ

La date est optionnelle. La vider est un changement sale. `canSave` ne l'exige pas. Une saisie qui n'est pas un jour `YYYY-MM-DD` bloque `canSave`.

Si `isRightsAlreadyCalculated` est vrai, le champ reste en lecture seule.

## ✅ Done / Enregistrement

Même POST que l'étape 2, `where` par `idAbsenceRight`. Le corps ajoute `effectDateEnd` :

- un jour : la chaîne `YYYY-MM-DD`
- champ vidé : `null`
- inchangée : absente du corps

Le code et les libellés ne repartent que s'ils sont sales, dans ce même POST. Succès et échec : id `admin-right-save`, rechargement après succès.

## ✅ Done / Tests

Consignes : [`instructions-tests-unitaires.md`](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

Étendre `admin-right-config-draft.spec.ts`, sans enum valeur, sans nouvel exclude :

- une date changée part en `YYYY-MM-DD` ;
- une date vidée part en `null` ;
- une date inchangée est absente du corps ;
- `canSave` reste vrai avec la date vide, et faux si la chaîne n'est pas un jour.

L'agent ne lance pas `bun run test`. Demander à l'utilisateur de le lancer depuis `cronexia-gta-front-v2/app`.

## ✅ Done / Contrôle navigateur

Sur `http://localhost:5173/admin/right/code/{code}?tab=avances`, droit pas encore calculé :

- changer la date active Enregistrer et Annuler ;
- Annuler restaure le jour ;
- Enregistrer, recharger : le jour tient ;
- vider la date, Enregistrer, recharger : le champ reste vide ;
- un droit déjà calculé garde le champ en lecture seule.
