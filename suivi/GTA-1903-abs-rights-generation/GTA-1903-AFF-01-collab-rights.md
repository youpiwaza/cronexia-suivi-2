# GTA-1903 — Mes droits, mouvements DCP

Écran : [`/rights/DCP/dateStart`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/rights/[right]/dateStart/[[dateStart]]/+page.svelte>). La page ne fait qu'afficher [`EmployeeRightsPage.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/EmployeeRightsPage.svelte).

Périmètre : **Congés payés (DCP)** seulement. RTT, TT et RC ne bougent pas.

Aujourd'hui les chiffres DCP viennent de `ArResourceBalance`, ou, sans solde, des sommes d'événements (plafonds fixes, les compteurs de démonstration). L'historique des prises DCP est encore la fixture de [`employee-rights-history.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-history.ts). La génération écrit des `ArMovementInstance` et ne recalcule pas ces soldes.

Le journal existe déjà : [`arMovementInstancesByMatricule`](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-movement-instance/queries/arMovementInstancesByMatricule.ts), via `GET /api/ar-movement-instance/by-matricule/[matricule]`. Il n'est pas filtré par droit, et il ne renvoie pas encore le code du droit ni les dates d'exercice.

Hors de ce passage : le sélecteur « Période affichée », la bascule « Afficher à la date du jour », les barres ancienneté et fractionnement (la fixture les garde : les mouvements ne les portent pas), Prisma, Nest, seeds.

Chaque étape s'arrête quand son contrôle est vrai. On n'enchaîne pas l'étape suivante dans le même passage.

## Règle

Date de référence : le `dateStart` de l'URL quand il est `YYYY-MM-DD`, sinon aujourd'hui.

Parmi les instances DCP (`arVersion.arRights.code === 'DCP'`) :

- garder l'exercice dont la fenêtre d'acquisition contient la date de référence ; sinon celui dont la fenêtre de prise la contient ; sinon celui dont `takeEndDate` est la plus tardive
- ne compter que les lignes de cet exercice dont `effectDate` est antérieure ou égale à la date de référence

Aucune ligne DCP, ou aucune avec un `arExercise.idArExercise` : la carte construite aujourd'hui reste (solde, sinon compteurs). Une ligne sans id d'exercice est ignorée. Des lignes existent sur l'exercice retenu mais toutes après la date : ça compte comme « il y en a », la carte bascule, les chiffres peuvent être à zéro.

Les quatre libellés gardent le sens de [`buildEmployeeRightsKpi`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-kpi.ts), en centièmes :

- **En cours** = somme signée de `amountInProgress` (reste)
- **Acquis** = somme des `amountAcquisition` positifs plus somme des `amountReport` positifs (octroyé, pas le reste). Un crédit de report est donc compté deux fois : une fois à l'acquisition, une fois au report. C'est la même somme que le KPI actuel. On ne la « corrige » pas dans ce passage.
- **Pris** = valeur absolue des montants négatifs dont `actionType` est `take`. Une perte ou le débit d'un transfert n'est pas une prise.
- **Solde disponible** = somme signée des trois colonnes. Un transfert à deux jambes ne change le solde que de l'écart d'arrondi (débit 24,9996, crédit 25).

Le libellé de période reste la fenêtre de prise (`takeStartDate` – `takeEndDate`), comme une carte de solde. La source de la carte devient `balance`, avec l'id de version et l'id d'exercice : le graphique des prises de [`employee-rights-takes.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-takes.ts) dessine alors ces prises. Il se recharge à l'ouverture. Les quatre chiffres ne l'attendent pas : ils sont sur la carte fermée.

Historique, seulement quand la carte DCP a été remplacée : une ligne par `take`, `effectDate` la plus récente en premier. Début et fin sont cette seule date (une instance n'est pas une plage). Le type est `arMovement.labelShort`. La durée est le montant absolu, en jours, format français (`5,0 jours`). Le statut reste `Validée`. Aucune prise encore : tableau vide, pas la fixture. Les autres droits gardent [`employeeRightsHistoryAbsences`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-history.ts).

Au 14 décembre 2026, on voit les mensualités déjà échues (environ 12,5 jours en cours après une génération complète). Le transfert du 1er juin 2027, les prises suivantes, le report et les pertes restent hors carte jusqu'à leur date d'effet.

## Contrôles sur le code actuel

- Ajouter des champs à la query ne change pas [`fetchEmployeeRightsTakeMovements`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/fetch-employee-rights-take-movements.ts) : il ne recopie que les champs qu'il nomme déjà. Pas de filtre DCP dans cette query partagée. DRTT et les autres s'en servent pour leur graphique.
- [`loadResources`](../../../cronexia-gta-front-v2/app/src/_utility/navigation/400-params/450-load-resources.ts) préfixe toujours `{ value: 'all', label: 'Toutes les ressources' }`. Le sélecteur écarte cette option. Les dates de `/api/resource/from-population/[name]` sont facultatives ; on passe quand même la date de référence des deux côtés.
- [`initialEmployeeRightsReviewMatricule`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-page.ts) n'accepte que les trois matricules en dur, et [`employee-rights-page.spec.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-page.spec.ts) affirme cette liste. L'étape 5 change la fonction et la spec ensemble.

## Étapes

### 1. Champs de la query

Fichier : [`arMovementInstancesByMatricule.ts`](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-movement-instance/queries/arMovementInstancesByMatricule.ts).

Ajouter `labelShort` sur `arMovement` (garder `actionType`), `arRights { code }` sur `arVersion`, et sur `arExercise` : `acquisitionStartDate`, `acquisitionEndDate`, `takeStartDate`, `takeEndDate`. Pas de `where` DCP. Pas de changement de page.

Contrôle : le graphique des prises lit encore les champs qu'il lisait déjà.

### 2. Helper pur et spec

Nouveaux fichiers à côté des autres modules droits collaborateur : [`employee-rights-dcp-movements.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-dcp-movements.ts) et `employee-rights-dcp-movements.spec.ts`.

Entrée : les lignes de mouvements et une date de référence. Sortie : `null`, ou le correctif DCP (chiffres, période de prise, ids de version et d'exercice, partage via `buildEmployeeRightsShare` avec `source: 'balance'`, lignes d'historique). `actionType` est comparé à la chaîne `take`. Pas d'import de valeur d'enum depuis `$typesGraphql`, donc pas de ligne nouvelle dans `test.exclude` de [`vite.config.ts`](../../../cronexia-gta-front-v2/app/vite.config.ts).

Cas de la spec, objets simples :

- aucun code DCP : `null`
- une ligne sans id d'exercice est ignorée
- un crédit après la date de référence est ignoré
- des crédits jusqu'à la date remplissent en cours et solde
- une prise remplit pris et une ligne d'historique (même date de début et de fin, la plus récente en premier)
- une perte baisse le solde, absente de pris et de l'historique
- un débit de transfert plus un crédit fait passer l'en cours en acquis, et ne change le solde que de l'écart d'arrondi
- deux exercices : on garde celui dont la fenêtre d'acquisition contient la date

Contrôle, depuis `cronexia-gta-front-v2/app`. L'agent ne lance pas la commande.

```bash
bun run test src/routes/components/cronexia/rights-employee/employee-rights-dcp-movements.spec.ts
```

### 3. Utilisateur connecté

[`+page.server.ts`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/rights/[right]/dateStart/[[dateStart]]/+page.server.ts>) charge le même matricule que les soldes, par un petit fetch qui garde les nouveaux champs. Échec ou matricule vide : liste vide, comme les soldes. Transmettre le `dateStart` de la route quand il est `YYYY-MM-DD`.

[`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/rights/[right]/dateStart/[[dateStart]]/+page.svelte>) transmet les lignes et la date de référence. Dans `EmployeeRightsPage`, après `buildEmployeeRightsBalanceCards`, appliquer le correctif pour qui n'est pas `super.admin`. Remplacer la carte DCP, ou l'insérer si les compteurs n'en ont pas produit. Passer l'historique à [`EmployeeRightsBalanceDetail.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/EmployeeRightsBalanceDetail.svelte) : un tableau, y compris vide, remplace la fixture ; `undefined` garde `employeeRightsHistoryAbsences`.

Les modifications Svelte passent par le vérificateur Svelte jusqu'à ce qu'il ne remonte plus rien.

Contrôle : une ressource connectée qui a des mouvements DCP affiche les chiffres et l'historique corrigés ; une ressource qui n'en a pas garde la carte compteurs ou solde. RTT, TT et RC inchangés. Le sélecteur de recettage est encore les trois noms.

### 4. Rechargement du recettage

Dans l'effet déjà en place de `EmployeeRightsPage.svelte`, à côté de `loadReviewBalances`, charger les mouvements de `selectedResource`. Tant que le sélecteur est visible, ignorer les lignes du serveur et utiliser ce rechargement. Les trois noms seedés restent pour cette étape.

Contrôle : `super.admin` qui passe de Maxime à Bob puis à Pierre-Olivier change la carte DCP avec la même règle que l'étape 3.

### 5. Liste complète et largeur

Dans [`employee-rights-page.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-page.ts) : `initialEmployeeRightsReviewMatricule(connected, options)` renvoie le matricule connecté quand cette valeur est dans `options`, sinon `options[0]`. Les trois noms ne servent plus que de liste affichée pendant le chargement de `loadResources`, ou quand il échoue.

Charger avec `loadResources` sur `All_Resources` (seed « Tout le monde »), date de référence des deux côtés. Si ce nom est absent de `page.data.auth.populations`, prendre `populationMother.name`, puis la première population. Écarter `value: 'all'`. Les libellés restent `Nom Prénom Matricule`. Recherche activée. Dans le style de la page, retirer `max-width: 24rem` sur `.employee-rights-review`, étirer la colonne, et laisser le svelecte prendre toute la largeur.

Mettre à jour `employee-rights-page.spec.ts` pour les nouveaux arguments du matricule initial. Toujours pas d'import d'enum GraphQL.

Contrôle : la spec de page, lancée par vous, puis en `super.admin` le champ liste cette population sur toute la largeur et la recherche trouve un nom qui n'est pas l'un des trois seeds.

```bash
bun run test src/routes/components/cronexia/rights-employee/employee-rights-page.spec.ts
```

### 6. Suffixe de source

Helper pur, couvert par la spec de page : à partir du libellé de base et de la source DCP résolue, ajouter un seul suffixe, sur l'option sélectionnée.

- `· mouvements` quand le correctif des mouvements est appliqué
- `· compteurs` quand la source de la carte DCP est les sommes d'événements
- `· maquette` quand la carte DCP vient de `ArResourceBalance`, ou quand il n'y a pas de carte DCP

Construire les options affichées à partir de la liste chargée. Ne pas réécrire le suffixe dans cette liste. Les autres options restent sans suffixe. L'indication sous le champ reste. Suffixer chaque ressource demanderait une query de mouvements par matricule.

Contrôle : la ligne sélectionnée affiche le suffixe qui correspond à la carte DCP à l'écran, et changer de ressource le met à jour.

## Contrôle navigateur

`http://localhost:5173/rights/DCP/dateStart`.

- ressource connectée avec des mouvements DCP : chiffres et historique suivent les lignes ; sans mouvement : compteurs ou solde, comme avant
- `super.admin` : liste `All_Resources`, champ sur toute la largeur, ligne sélectionnée terminée par `· mouvements`, `· compteurs` ou `· maquette`
- ouvrir la carte DCP et comparer l'historique aux prises
- RTT, TT et RC inchangés
