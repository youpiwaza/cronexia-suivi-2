# GTA-1903 — Audit des écarts droits d'absence (dev / PO)

Audit de confirmation. Il compare le modèle dev (Prisma, génération) aux écrans PO, et décrit le delta de schéma minimal pour suivre le visuel PO.

Aucune migration, aucun service et aucun écran ne sont modifiés par ce document. Les blocs « commentaire prévu » sont à reporter plus tard dans Prisma ou Nest, pas à coder à partir de cette note.

## Sources

Les deux formulaires d'administration sont des fixtures. Le formulaire branché à l'API reste [`/_dev/test/absence-rights`](../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/absence-rights/[[code]]/+page.svelte).

| Rôle | Route | Code |
| --- | --- | --- |
| Visuel PO, paramétrage | `/admin/right/code` | [`rights-admin-config`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config) |
| Miroir dev du même formulaire | `/admin/right/code2` | [`rights-admin-config2`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config2) |
| Visuel PO, législation | `/admin/legislation` | [`legislation`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation) |
| Page DEV, populations et simulation en plus | [`/admin/legislation2`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation2/+page.svelte>) | [`legislation2`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2) |
| Visuel PO, initialisation | `/admin/rights-initialization` | [`rights-initialization`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-initialization) |
| POC génération « en cours » | `/_dev/test/generate-absence-rights` | [`absenceRightGenerate`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/00-absence-right-generate.ts) |

La référence législation est `/admin/legislation`. `legislation2` ne décrit pas un second modèle.

Schéma actuel :

- [`absence-right.prisma`](../../../cronexia-gta-back/app/prisma/schema/absence-right.prisma)
- [`ar-version.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-version.prisma)
- [`ar-exercise.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-exercise.prisma)
- [`ar-population-target.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-population-target.prisma)
- [`ar-priority.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-priority.prisma)

## Deux parcours

```mermaid
flowchart LR
  subgraph devFlow [Dev]
    ConfigDev[Version plus populations]
    Exercise[ArExercise concret deja lie]
    Generate[Generation en cours]
    ConfigDev --> Exercise --> Generate
  end
  subgraph poFlow [PO]
    ConfigPo[Parametrage droit]
    Legis[Legislation event]
    Init[Initialisation exercice]
    ConfigPo --> Legis --> Init
  end
```

Le parcours dev enchaîne un paramétrage versionné, un exercice concret déjà lié, puis une génération des mouvements « en cours ».

Le parcours PO enchaîne le paramétrage du droit, la législation de l'événement, puis l'initialisation d'un exercice. La génération périodique n'est pas sur ces écrans. Elle reste une opération à part, voir plus bas.

## Corrections du suivi du 9 décembre

Le relevé manuel (suivi du 9 décembre, lignes 96 à 227) est juste sur le déplacement des blocs visuels. Les points suivants le précisent.

### Date d'ouverture du droit

Elle est toujours dans l'onglet Exercice et dates du PO, dans [`AdminRightConfigForm.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config/AdminRightConfigForm.svelte) vers la ligne 560. Elle s'affiche quand la politique de prise est « droits non cumulés au-delà de ce jour ». Elle n'a pas été déplacée vers l'initialisation.

### Initialisation et dates d'exercice

La fixture affiche une date fixe (`2026-06-01`) et un libellé d'exercice en dur (`2026-2027`). Ce n'est pas une saisie des quatre bornes acquisition / prise.

La date choisie par le PO est l'année, ou la date de référence, voulue. Les quatre bornes se calculent à partir de cette date et des `RelativeDate` de la version (début et fin d'acquisition, début et fin de prise). La date PO est l'entrée du calcul. Elle ne remplace pas les dates relatives.

### Appartenance à la population cible à la date de prise

Les deux formulaires passent `value={true}` en dur au switch « Vérifier l'appartenance à la population cible à la date de prise ». Aucune colonne Prisma ne porte cette information. Déplacer le widget de « Prise et contrôles » vers « Populations » ne déplace pas une donnée.

### Gestion et acquisition

Le PO affiche le type, la valeur, le report, le plafond et le solde minimum comme des réglages du droit. La fixture lit `targetedPopulations[0]`.

En base, ces champs sont sur [`ArPopulationTarget`](../../../cronexia-gta-back/app/prisma/schema/ar-population-target.prisma). La périodicité, l'unité (`managedByDaysOrHours`) et la remise à zéro en sortie de population sont sur [`ArVersion`](../../../cronexia-gta-back/app/prisma/schema/ar-version.prisma).

### Gestion par exception

Le switch est un état local du composant. Ce n'est pas un flag. Les autres populations existent déjà comme lignes `ArPopulationTarget` (acquisition, report, plafond, solde, délai de prise).

### Event, plusieurs droits, rang numérique

Un événement est consommé sur plusieurs droits. L'ordre d'association ne suffit pas : il faut un rang numérique.

Le mock PO l'a déjà. `LegislationLine.order` dans [`legislation-mock.ts`](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/legislation/legislation-mock.ts) est un entier, pas de 10 (`LEGISLATION_ORDER_STEP`), trié croissant : 10 est décompté avant 20. Le glisser-déposer renumérote 10, 20, 30.

[`ArPriority.priority`](../../../cronexia-gta-back/app/prisma/schema/ar-priority.prisma) est l'autre convention : un nombre plus grand est consommé en premier (100 avant 50). La contrainte est `@@unique([eventId, priority])`. La ligne ne porte pas d'exercice. Le même droit répété en N-1, N et N+1, avec `fromMonth` et `maxDays` sur N+1, ne s'y range pas.

Le select « Evénement associé » du paramétrage est l'inverse de la législation : un droit, un événement. Il ne porte ni le rang ni l'exercice consommé.

L'UI `/admin/legislation` n'affiche que « Toutes populations ». Le mock contient aussi des lignes par population, non exposées sur cet écran.

### Version

Le select « Version » est encore dans le markup de l'onglet Identification. Le CSS le surligne en rouge (`.admin-right-config-version-select`). On compte l'écran PO comme sans version : l'utilisateur final ne la choisit pas.

Côté dev, `ArVersion` reste. Elle devient transparente : une seule version par droit, créée par le service, jamais présentée. L'historique des mouvements et les soldes restent sur `ArMovementInstance` et `ArResourceBalance`, et sur les pages `_dev/test`.

### Date de fin d'effet

`AbsenceRight.effectDateEnd` existe déjà. Le PO la place dans Paramètres avancés. La génération s'en sert pour tronquer la fin d'acquisition.

## Génération et initialisation restent deux opérations

Décision actée : les deux restent séparées.

La génération actuelle est un POC non validé. Elle ne fabrique que les mouvements « en cours » d'une année. La suite envisagée (acquis, puis prises par des mouvements dédiés) n'a pas été validée et ne fait pas partie de cet audit. La version finale a une initialisation (démarrage ou bascule d'exercice) et une génération (moteur périodique).

[`absenceRightGenerate`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/00-absence-right-generate.ts) aujourd'hui :

- ne crée pas `ArExercise` ; il l'exige déjà lié un pour un à la version ;
- ignore les dates relatives de la version ; il parcourt les dates concrètes d'acquisition de l'exercice et `acquisitionPeriodicity` ;
- n'écrit que des instances `generated` de type `addInProgress`, avec `amountInProgress`, et seulement pour une acquisition constante ;
- le chemin compteur, le chemin hors exercice, la bascule vers l'acquis, les prises et les reports ne sont pas faits (`transferInProgressToAcquisition` est chargé puis inutilisé) ;
- efface toutes les instances `generated` de la version ([`deletePreviouslyGeneratedArMovementInstances`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/10-delete-previously-generatd-ar-movement-instances.ts) filtre `arVersionId` et `type: generated`, sans `arExerciseId`), puis pose `isRightsAlreadyCalculated` et interdit le changement d'événements.

L'initialisation crée la ligne `ArExercise`. Le batch PO est encore mocké : seules la population et les matricules viennent de l'API. Le geste prévu : acquis et pris, valeur saisie ou copie du droit source, pour une année dont les bornes se calculent (date de référence + dates relatives), puis s'enregistrent sur l'exercice. Le mouvement affiché dans l'aperçu est un ajustement manuel. La case « remise à zéro du droit source » n'est pas appliquée. L'écriture en base est absente du back.

### Re-génération d'une année

`isRightsAlreadyCalculated` sur `AbsenceRight` verrouille le droit entier après une génération. Ce booléen reste masqué pour l'utilisateur final. `isAllowToChangeEvents` est posé en même temps.

En cas d'erreur humaine, regénérer l'année Y regénère aussi toutes les années suivantes. Les années antérieures restent. Le delete actuel, qui efface chaque mouvement `generated` de la version, devra se limiter à l'exercice demandé et aux exercices suivants.

La configuration partagée (`ArVersion`, `ArPopulationTarget`) n'est pas stockée par exercice. Si elle change, tous les exercices de la version sont concernés, années passées comprises, et ils sont regénérés.

### Pris, soldes, mouvements

« Pris » est l'action [`ArMovementActionTypeEnum.take`](../../../cronexia-gta-back/app/prisma/schema/ar-movement.prisma). Ce n'est pas une colonne de solde.

Les soldes à une date se calculent à partir des mouvements :

- ceux générés par les droits d'absence ;
- ceux créés quand l'utilisateur pose des congés.

Cette seconde source passe aujourd'hui par les workflows et les événements. Elle n'est pas reliée aux mouvements de droits. Hors de cet audit.

Les seaux restent `balanceInProgress`, `balanceAcquisition` et `balanceReport`, recalculés à date. Un membre supplémentaire de `ArMovementSubjectTypeEnum` pourra marquer une action utilisateur. Les valeurs actuelles sont `inProgress`, `acquisition` et `report`. Le nom du membre n'est pas choisi.

## Delta de schéma

À traiter plus tard. Rien de cette section n'est implémenté.

### Population par défaut

Ajouter `isDefault` sur `ArPopulationTarget`. L'onglet Gestion lit et écrit cette ligne. Les autres lignes restent les surcharges. On ne remonte pas les colonnes d'acquisition, de report ou de solde sur `ArVersion` : la génération lit déjà `acquisitionValue` par population, sans héritage.

Pas de contrainte Prisma. Un booléen ne peut pas exprimer « exactement un true ».

Commentaire prévu, côté service Nest de création et de mise à jour :

```text
// * Une et une seule population par défaut par version.
// * Prisma ne peut pas imposer « exactement un true ».
// * Le service Nest DOIT le garantir à la création et à la mise à jour.
```

### Version transparente

On conserve `ArVersion`. `versionNumber`, `versionLabel` et `effectDate` restent en base pour le dev.

L'ancien plan PO (une nouvelle version, donc un nouvel exercice, chaque année) est abandonné au profit de plusieurs exercices sur la même version.

Commentaire prévu :

```text
// * Une et une seule ArVersion par AbsenceRight côté produit.
// * Invisible pour l'utilisateur : le select PO ne fait pas partie du parcours.
// * Le service Nest crée cette version et n'expose pas le choix.
```

Même limite que `isDefault` : le schéma ne peut pas, à lui seul, interdire une seconde version. C'est le service qui le garantit.

### Plusieurs exercices par version

`ArExercise.arVersionId` est aujourd'hui `@unique`. Il faut relâcher cette unicité pour qu'une version porte plusieurs exercices (N-1, N, N+1 en même temps, et les années suivantes).

Les montants par exercice restent stockables. `ArMovementInstance` et `ArResourceBalance` ont déjà `arVersionId` et `arExerciseId`.

Ce qui est partagé par tous les exercices de la version, parce que c'est porté par `ArVersion` et `ArPopulationTarget` :

- unité, périodicité, dates relatives, politique d'anticipation, compteurs ;
- populations, valeur d'acquisition, report, plafond, solde minimum, remise à zéro.

C'est compatible avec les écrans PO. Il y a un seul paramétrage. Les exercices sont des années de la même règle. Les bornes d'une année se calculent à partir de la date de référence et des dates relatives.

Ce que ça ferme par rapport à l'ancien plan « une version par année » : une année dont les règles diffèrent des autres. Un changement de paramétrage vaut pour le droit entier, et la re-génération suit la règle décrite plus haut (année demandée et années suivantes, ou toutes les années de la version si la configuration partagée a changé).

`ArResourceBalance` n'a aujourd'hui que des index sur `resourceId` et `arVersionId`. Il n'y a pas d'unicité `(resource, version, exercice)`. À prévoir quand les exercices multiples seront codés, pas dans ce passage.

### Unicité des exercices et dates calculées

Un exercice par couple `(version, année)`. L'année vient de la date de référence, pas d'une saisie libre des bornes.

L'initialisation calcule, puis stocke les deux niveaux :

- les quatre bornes déjà présentes sur `ArExercise` : `acquisitionStartDate`, `acquisitionEndDate`, `takeStartDate`, `takeEndDate` ;
- trois colonnes à ajouter sur `ArExercise` : `exerciseYear`, la date de référence qui a servi d'entrée au calcul, et la date d'ouverture résolue. Aujourd'hui `takeOpeningDate` n'existe qu'en `RelativeDate` sur la version.

`exerciseYear` permet `@@unique([arVersionId, exerciseYear])`, contrairement au booléen `isDefault`. Le service Nest vérifie la même règle.

### Table de législation

Nouvelle table de lignes de décompte. Ce n'est pas un second stockage d'exercice.

Champs :

- `description` (string) ;
- enum `n-1 | n | n+1` ;
- `order` (entier) ;
- événement ;
- droit ou version ;
- `populationId`, optionnel ;
- `fromMonth` et `maxDays`, optionnels, pour `n+1`.

`populationId` null signifie « toutes populations », ce que l'écran `/admin/legislation` affiche aujourd'hui. Renseigné, il porte la variante par population déjà présente dans le mock (`linesByPopulation`). Le PO a retiré cet axe de l'écran. On le garde dans la table maintenant : le dev le fait déjà sur `ArPopulationTarget`, et le remettre plus tard coûterait un retour en arrière. L'écran peut l'ignorer tant qu'il n'affiche que « Toutes populations ».

`order` est le rang de décompte entre les droits d'un événement. Ce n'est pas un effet de bord de l'insertion. Pas de 10, comme le mock. La consommation est croissante : le plus petit nombre passe en premier. Unicité `(eventId, order)` pour interdire deux lignes au même rang sur un même événement.

C'est l'équivalent numérique de `ArPriority.priority`, avec le sens inverse (petit nombre d'abord) et l'exercice en plus. On ne réutilise pas `ArPriority` tel quel.

L'enum désigne l'exercice relatif consommé par la ligne (reliquat, exercice courant, anticipation). Chaque année, il est résolu vers l'`ArExercise` de cette année. On ne le fige pas sur `ArExercise` : l'étiquette N devient fausse l'année suivante, et une unicité `(version, enum)` plafonnerait l'historique à trois exercices.

Unicité de ligne visée : `(event, droit ou version, enum, populationId)`. Avec `populationId` optionnel, PostgreSQL considère chaque NULL comme distinct : plusieurs lignes « toutes populations » pour le même événement, le même droit et le même enum peuvent passer la contrainte. Le service Nest couvre ce cas. La contrainte reste utile dès que la population est renseignée. L'unicité annuelle des exercices reste sur `ArExercise`.

### Deux ordres de consommation

Le premier est le rang numérique de la ligne. Un événement est associé à plusieurs droits, et `order` indique dans quel ordre ces droits sont consommés.

Le second n'est pas une table. C'est une règle fixe : le solde acquis est toujours consommé avant l'« en cours ». La politique de prise par anticipation est ce qui autorise à puiser dans l'« en cours ». Le PO rend la même règle explicite en dédiant des droits à chaque exercice (N-1, N, N+1). Le report reste le dispositif de report déjà porté par `ArPopulationTarget`, pas un troisième ordre stocké.

### Appartenance à la date de prise

Pas de colonne tant que le switch reste toujours vrai. S'il doit pouvoir être coupé, booléen sur `ArVersion`.

### À ne pas ajouter maintenant

- soldes minimum par profil (collaborateur, manager, gestionnaire RH) sur la législation ;
- `LegislationLine.threshold`, seuil par ligne du mock, toujours à 0 et non édité sur `/admin/legislation` ;
- limites de prise de l'événement (volume par période, jours consécutifs) ;
- populations de transfert et plafonds (`ArPopulationTransfer` existe déjà, hors écran PO).

`counterForControl` existe déjà sur la version. Le select « compteur de contrôle » de la législation ne doit pas créer un second compteur sans décision.

## Ce qui quitte les écrans PO et reste en base

- Le select de version. Une seule version technique, invisible.
- La chaîne de priorités éditée sur le droit. Le rang numérique et le décalage d'exercice passent sur la ligne de législation. `ArPriority.priority` ne porte pas l'exercice, et son sens (grand nombre d'abord) est l'inverse du `order` PO. Un droit relié à plusieurs événements n'est plus visible dans Identification.
- L'édition de toutes les populations comme formulaire principal. La démo édite la population par défaut. La gestion par exception est hors parcours pour l'instant. Les lignes existent déjà.
- Les populations autorisées pour transfert, et leurs plafonds.
- L'étape « Report et perte » dédiée du formulaire dev. Les champs restent, affichés dans Gestion.
- Les interrupteurs `isAllowToChangeEvents` et le forçage de `isRightsAlreadyCalculated`. La génération continue de les écrire. Le PO montre un bandeau cadenas quand les droits sont déjà calculés.
- L'éditeur d'exercice concret, l'historique des mouvements et les soldes. Ils restent sous `_dev/test`.
- Le lancement de la génération périodique depuis l'admin.

## Écarts d'écran déjà en place

- **Remise à zéro à la sortie de population.** Le widget est dans Gestion sur le formulaire dev, et dans Populations sur le formulaire PO. La colonne reste `ArVersion.resetRightsOnPopulationExit`.
- **Carte « 5 · Report et perte ».** Sur le formulaire dev c'est un placeholder vide. Les champs de report (délai, automatique, plafond constante ou compteur) sont déjà sur `ArPopulationTarget`, et le PO les affiche dans Gestion.
- **Onglet Compteurs.** Identique des deux côtés : minoration, majoration, compteur de contrôle, et cases d'ajustement manuel marquées phase 2, non branchées.
- **Onglets inertes de l'initialisation.** Ajustement manuel, report manuel et transfert de solde sont sur `/admin/rights-initialization`, pas dans le paramétrage du droit.
- **Chevauchement de populations.** La génération refuse une ressource présente dans deux populations cibles (`verifyResourcesNoOverlap`). Une population par défaut plus des exceptions conserve cette règle.
- **Délai de prise après acquisition.** `consumptionDelay` est sur `ArPopulationTarget`. Il ne s'applique que lorsque le droit n'est pas géré par un exercice.

## Hors de cet audit

Les pages collaborateur `/rights/...` (consultation des droits et des soldes). Elles ne font pas partie du paramétrage, de la législation ni de l'initialisation.
