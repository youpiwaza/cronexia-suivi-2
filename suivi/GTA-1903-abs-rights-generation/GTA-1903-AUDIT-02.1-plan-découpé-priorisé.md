# GTA-1903 — Prises : plan maître

Ce document découpe [GTA-1903-AUDIT-02](GTA-1903-AUDIT-02-implement-movement-instances-takes.md) en cinq lots. Chaque lot est un sous-plan ultérieur. Il ne modifie ni le schéma, ni les services, ni les pages.

Choix retenus :

- Quantité non couverte par les seaux : la saisie directe est refusée, et la validation d’une demande est refusée. Rollback. Nouveaux codes d’erreur, distincts de `CRO_WR_000000024` et `CRO_WR_000000046` (ceux-là restent le prévisionnel de compteur à la création de demande).
- Affichage : une prise réelle est un `ArMovementInstance` `take` de type `manual`. Une demande `pending` reste un prévisionnel d’écran, pas un mouvement. Une absence validée ne doit pas compter dans les deux.
- Ordre des seaux : N est l’exercice dont l’acquisition contient la date. Une ligne `nMinus1` puise d’abord les reports dont la prise est finie et le solde encore positif, exercice le plus ancien d’abord, puis l’acquis de l’exercice dont la fenêtre de prise contient la date. Une ligne `n` puise l’en-cours de l’exercice en acquisition (cumulé à la date, puis le plafond N+1 en plus), et l’acquis de cet exercice pendant sa fenêtre de prise. `nPlus1` reste ce plafond, pas un solde. Le report de 15 mois reste hors lots : un report déjà présent dans le snapshot part avec les autres, le plus ancien d’abord.

Hors de tous les lots : réécriture GEN-01 des en cours, acquis, reports et pertes ; écarts AUDIT-01 (présence, maladie 2024, report 15 mois, paiement de sortie, fractionnement) ; onglets limites de prise, soldes minimum et [LegislationSimulation.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation/LegislationSimulation.svelte) ; base ouvrés / ouvrables sur `ArVersion` (la prise reprend la quantité déjà stockée sur l’événement) ; modal mock [PlanningRightsControlModal.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/collective-schedule/modals/PlanningRightsControlModal.svelte) (le refus passe par l’erreur GraphQL des mutations existantes).

```mermaid
flowchart TD
  lot1[Lot1_schema_et_API]
  lot2[Lot2_decompte_pur]
  lot3[Lot3_saisie_directe_et_ecrivain]
  lot4[Lot4_workflow]
  lot5[Lot5_affichages]
  lot1 --> lot2
  lot2 --> lot3
  lot3 --> lot4
  lot4 --> lot5
```

Le lot 3 introduit l’écrivain. Le lot 4 l’appelle. Le lot 2 ne persiste rien : il reste testable sans base.

## ✅ DONE / Lot 1 — Lien vers l’absence

But : `ArMovementInstance` pointe vers l’identité stable de l’absence. Jours : `eventRangeOnResourceId`. Heures : `eventByDayId`. Les deux restent null sur les lignes générées (en cours, acquis, report, perte). Pas de lien vers `EventRangeByDay` : [event-range-on-resources.service.ts](../../../cronexia-gta-back/app/src/event-range-on-resources/event-range-on-resources.service.ts) supprime et recrée ces tranches à chaque mise à jour et à la revalorisation.

Fichiers :

- [ar-movement-instance.prisma](../../../cronexia-gta-back/app/prisma/schema/ar-movement-instance.prisma) : deux FK optionnelles, index pour le `deleteMany` de réécriture, `onDelete: Cascade` (supprimer l’absence emporte ses prises).
- Relations inverses sur [event-range-on-resource.prisma](../../../cronexia-gta-back/app/prisma/schema/event-range-on-resource.prisma) et [event-by-day.prisma](../../../cronexia-gta-back/app/prisma/schema/event-by-day.prisma).
- Migration Prisma.
- Nest, même forme que les relations déjà exposées dans [ar-movement-instance.model.ts](../../../cronexia-gta-back/app/src/ar-movement-instances/models/ar-movement-instance.model.ts) : model, entity, create / update / where, et les champs inverses des models `EventRangeOnResource` et `EventByDay` s’ils listent déjà leurs relations.
- Front : regénérer les types (`codegen---generate-graphql-types-from-back` dans [package.json](../../../cronexia-gta-front-v2/app/package.json)). Aucune requête de page dans ce lot. Les queries de [fetch-employee-rights-take-movements.ts](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/fetch-employee-rights-take-movements.ts) bougent au lot 5.

Invariant applicatif : au plus une des deux FK est renseignée. Un check SQL peut le verrouiller dans la migration ; Prisma ne l’exprime pas seul.

Terminé quand : une instance `manual` peut être créée et lue avec l’un ou l’autre lien, une instance `generated` avec les deux à null, et le client GraphQL connaît les champs.

Fait (seed dev, 15/12/2026) : FK, index btree, `onDelete: Cascade` et inverses en place. Le CHECK `ArMovementInstance_at_most_one_absence` n’est pas dans la migration (le reset la régénère) : installeur idempotent dans les seeds required. Garde Nest sur create / createMany / update. ResolveField via Prisma, sans import de module croisé. Front : queries et mutations `ar-movement-instance` déjà là, plus le helper de connect. Vérifié en transaction annulée : aucune FK, jours seuls ou heures seules passent ; les deux FK sont refusées ; supprimer l’absence emporte la prise. Le schéma GraphQL sert les champs. Les seeds d’instances restent commentés : la table est vide après seed-dev.

## ✅ DONE / Lot 2 — Règle de décompte

But : fonction pure. Entrée : quantité déjà calculée sur l’événement (jour, demi-journée ou durée), date d’effet, populations de la resource, lignes `ArPriority`, soldes des seaux à cette date. Sortie : soit la liste complète des instances à écrire (montants négatifs, un seul seau par ligne, `type: manual`), soit un échec si un reste n’est pas couvert.

Réutiliser, sans les recopier :

- [resolve-take-priorities.ts](../../../cronexia-gta-back/app/src/ar-priorities/functions/resolve-take-priorities.ts) : plus petit `priority` d’abord ; une ligne de population remplace la ligne toutes populations pour le même événement, le même droit et le même `relativeExercise`.
- [take-allowance.ts](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/take-allowance.ts) : avant `takeStart`, l’en cours posable est le cumulé à la date, puis le plafond N+1 (`fromMonth`, `maxDays`) en plus du cumul. `nPlus1` reste ce plafond. N est l’exercice dont l’acquisition contient la date. Une ligne `nMinus1` puise d’abord les reports dont la prise est finie (`date` après `takeEnd`, solde encore positif), le plus ancien exercice d’abord, puis l’acquis de l’exercice dont la fenêtre de prise contient la date. Une ligne `n` puise cet en-cours, et l’acquis de N pendant sa fenêtre de prise. CP, 29 août 2026 : N est 2026. `nMinus1` prend le report 2024 (prise finie le 31 mai 2026, délai pas échu : N-2), puis l’acquis 2025. L’en-cours 2026 ne sert que pour le reste.

Les contraintes d’événement déjà appliquées par [event-constraints.service.ts](../../../cronexia-gta-back/app/src/event-constraints/event-constraints.service.ts) restent à leur place. Ce lot n’ajoute que le refus de solde de droit.

Codes neufs dans [cronexia-error-dictionnary.ts](../../../cronexia-gta-back/app/src/_utility/error/cronexia-error-dictionnary.ts) : un pour les jours, un pour les minutes. Le lot 2 les déclare. Les lots 3 et 4 les lèvent. Pas de branchement service dans ce lot.

Emplacement proposé : `cronexia-gta-back/app/src/absence-rights/functions/takes/`, avec un spec à côté. Les tests se lancent à la main.

Une plage multi-jours se découpe après génération des `EventRangeByDay` : une instance par tranche réellement débitée, et une tranche peut encore se scinder sur plusieurs seaux. Le rattachement de chaque instance reste l’`EventRangeOnResource` parent. La date d’effet et la quantité viennent de la tranche fraîche.

Terminé quand : le spec couvre l’ordre de priorité, le remplacement population, le plafond N+1, le partage sur plusieurs seaux, une plage à cheval sur deux exercices, le refus du reste non couvert, et, pour une ligne `nMinus1`, le report d’un exercice dont la prise est finie (N-2 le 29 août 2026) avant l’acquis de la fenêtre de prise ouverte.

Fait (15/12/2026) : `allocateTakes` dans `absence-rights/functions/takes/`, sans persistance ni service. `CRO_AR_000000025` (jours) et `CRO_AR_000000026` (minutes) sont déclarés, pas levés. `splitInProgressTake` est exporté depuis `take-allowance.ts`. CP au 29 août 2026 : `nMinus1` prend le report 2024 puis l’acquis 2025 ; l’en-cours 2026 ne sert que pour le reste, plafond N+1 en plus du cumul. Specs à lancer à la main.

## ✅ DONE / Lot 3 — Saisie directe et écrivain

But : premier appelant de la règle. L’écrivain remplace les prises d’un parent stable : `deleteMany` par `eventRangeOnResourceId` ou `eventByDayId`, puis création des nouvelles lignes. Il ne cherche jamais un ancien `idEventRangeByDay`.

Condition d’écriture, à poser dès ce lot pour ne pas prendre une demande encore `pending` :

- `eventOrigin` `Input` ;
- pas de `WorkflowResource`, ou demande déjà `validated` ;
- jamais un événement généré (calendrier, `Generated`).

Points d’entrée jours, [event-range-on-resources.service.ts](../../../cronexia-gta-back/app/src/event-range-on-resources/event-range-on-resources.service.ts) : `create`, `createMany`, `update`, `remove`, et `revalue` (vers la ligne 534, GTA-1848, bornes inchangées, tranches régénérées). Heures, [event-by-days.service.ts](../../../cronexia-gta-back/app/src/event-by-days/event-by-days.service.ts) : `create`, `createMany`, `update`, `remove`, `deleteMany`.

Create et update : allocation dans la même transaction que l’événement et ses tranches. Échec de couverture : rollback, aucun événement orphelin, aucune prise partielle. Update et revalue : réécriture complète à partir du parent et des tranches nouvelles. Delete : les prises partent avec le parent (`onDelete: Cascade`) ; si le service efface les prises avant le parent, le faire dans la même transaction.

Revalue : même refus. Si la nouvelle quantité n’est pas couverte, les anciennes tranches et les anciennes prises restent. La revalue est parfois lancée en arrière-plan : le sous-plan doit dire comment l’échec remonte, sans laisser un range à moitié recalculé.

Le front planning ([PlanningEventModal.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/collective-schedule/modals/PlanningEventModal.svelte), [CollectiveSchedulePage.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/collective-schedule/CollectiveSchedulePage.svelte)) n’est pas modifié : il appelle déjà `createEventRangeOnResource` et `createEventByDay`. Le planning d’équipe ne fait pas partie de ce parcours (il ne crée que des demandes).

Terminé quand : une absence directe en jours et une en heures écrivent, réécrivent et retirent leurs prises ; une demande `pending` qui passe par les mêmes services n’écrit rien ; un dépassement de seau annule la saisie.

Fait (15/12/2026) : `syncManualTakes` dans `absence-rights/functions/takes/`. Porte : `Input`, hors calendrier, sans demande ou déjà `validated`. Jours : `create`, `createMany`, `update`, revalue et replace (troncature et nouveau segment), même transaction. Heures : `create`, `update`, et `createMany` ligne à ligne qui renvoie encore `{ count }`. `remove` / `deleteMany` restent le cascade. Refus `CRO_AR_000000025` (jours) ou `CRO_AR_000000026` (minutes, y compris un RC direct sans seau) : rollback, rien d’orphelin. Une revalue refusée incrémente `failed`, garde l’ancien range, journalise le code et le message français, ne relance pas les compteurs. Specs à lancer à la main. Reste au lot 4 : la demande est commitée avant l’absence, un refus de seau la laisse en place.

## ✅ DONE / Lot 4 — Saisie via workflow

But : la prise s’écrit quand la demande devient `validated`. Un refus ou une suppression retire les prises déjà écrites. Un niveau intermédiaire qui laisse `pending` n’écrit rien. L’édition d’une demande déjà validée réécrit via le hook du lot 3 (la condition « workflow validated » est déjà là).

Même écrivain, mêmes codes d’erreur. Le contrôle est dans la même transaction que le passage d’état : un refus de solde ne doit pas laisser la demande `validated` sans prises, ni des prises sur une demande restée `pending`. Aujourd’hui le recalcul des compteurs est une file non bloquante ([recalculateCountersAfterWrStateChange](../../../cronexia-gta-back/app/src/user-profile-instances/functions/workflow-resource/functions/recalculate-counters-after-wr-state-change.ts)). Les prises ne passent pas par cette file.

Deux cascades, le même geste dans les deux :

- [user-profile-instance-update-wrls-status-with-cascade.ts](../../../cronexia-gta-back/app/src/user-profile-instances/functions/workflow-resource/user-profile-instance-update-wrls-status-with-cascade.ts)
- [apply-automatic-wrls-decision-with-cascade.ts](../../../cronexia-gta-back/app/src/user-profile-instances/functions/workflow-resource/apply-automatic-wrls-decision-with-cascade.ts)

`validated` : écrire après que l’état de la demande est bien `validated` (un niveau intermédiaire ne suffit pas). `refused` : retirer. La mutation validateur rejette déjà `cancelled` avec `CRO_WR_000000035`. Le sous-plan cherche le vrai chemin d’annulation ou de suppression ([workflow-resources.service.ts](../../../cronexia-gta-back/app/src/workflow-resources/workflow-resources.service.ts) `remove`, et la suppression de l’événement) au lieu d’accrocher ce `throw`.

Création : [AbsencesWorkflowModal.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/AbsencesWorkflowModal.svelte) appelle `createWorkflowResource` avec l’événement imbriqué. [guard-workflow-resource-event-rights-balance.ts](../../../cronexia-gta-back/app/src/workflow-resources/functions/guard-workflow-resource-event-rights-balance.ts) reste le garde-fou compteur. Il n’est pas réécrit. Le refus de seau de droit attend la validation, pas l’insertion `pending`.

Écrans [request-management](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(with-filters)/request-management>) et [demands](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/demands>) : pas de second événement, pas de changement d’écran dans ce lot. Heures : un `WorkflowResource` peut porter plusieurs `EventByDay` ; la réécriture et la suppression visent chaque ligne, pas un unique range.

Terminé quand : pending n’a pas de prise ; validated en a ; refused et suppression n’en ont plus ; une édition de demande validée remplace les lignes ; un solde insuffisant annule la validation sur les deux cascades.

Fait (15/12/2026) : `syncManualTakesForWorkflowResource` charge la demande dans la transaction et appelle le même écrivain. Jours : un parent `EventRangeOnResource`, une tranche par `EventRangeByDay`. Heures : une ligne `EventByDay` après l’autre. Déclaration, pointage, horaire : aucun appel. `syncTakesAfterWrStateChange` est partagé par les deux cascades, après l’apply et le recompute, avant les notifications : `validated` écrit, `refused` retire, `pending` n’est pas appelé. Annulation entièrement validée : les prises de la demande parente partent, les événements restent. Suppression d’absence ou de demande : le cascade `onDelete` suffit, `CRO_WR_000000035` n’est pas accroché. Soumission sans valideur (GTA-1529) : même appel dans la transaction de submit, seulement si l’état passe `validated`. Refus de seau : rollback de la validation et de cette soumission. Le garde-fou `CRO_WR_000000024` / `046` et l’édition d’une demande déjà validée (lot 3) sont inchangés. Compteurs toujours après le commit. Specs : 5 suites, 63 tests, passés.

## ✅ DONE / Lot 5 — Affichages des pages droits

But : vérifier, puis ajuster seulement là où une absence validée est comptée deux fois, ou là où le journal ignore les nouvelles prises `manual`. Le pending reste compté depuis les événements.

Routes minces, la logique est dans les composants :

- Collaborateur : [(without-filters)/rights](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/rights/[right]/dateStart/[[dateStart]]/+page.svelte>) rend [EmployeeRightsPage.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/EmployeeRightsPage.svelte). Prises événements : [employee-rights-takes.ts](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-takes.ts) et [fetch-employee-rights-take-ranges.ts](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/fetch-employee-rights-take-ranges.ts). Journal : [fetch-employee-rights-take-movements.ts](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/fetch-employee-rights-take-movements.ts).
- Équipe : [(with-filters)/rights/team](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(with-filters)/rights/team/population/[population]/resource/[resource]/dateStart/[dateStart]/dateEnd/[dateEnd]/+page.svelte>) rend [TeamRightsPage.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-team/TeamRightsPage.svelte). [team-rights.ts](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-team/team-rights.ts) réutilise le type et la lecture d’état de `employee-rights-takes.ts`.
- Individuel RH : [HrIndividualRightsPage.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-hr-individual/HrIndividualRightsPage.svelte), page [(with-filters)/rights/individual](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(with-filters)/rights/individual/population/[population]/resource/[resource]/dateStart/[dateStart]/dateEnd/[dateEnd]/+page.svelte>). Soldes et mouvements (`rightsBalanceRows`, `rightsMovementRows`).
- Collectif RH : [HrCollectiveRightsPage.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-hr-collective/HrCollectiveRightsPage.svelte), page [(with-filters)/rights/collective](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(with-filters)/rights/collective/population/[population]/resource/[resource]/dateStart/[dateStart]/dateEnd/[dateEnd]/+page.svelte>).

Le graphique collaborateur sépare déjà pris et prévisionnel (`countsInTakes` inclut `pending`). Le sous-plan garde cette coupure : le passé et le validé s’alignent sur les mouvements `take`, le futur `pending` reste sur les événements. Les pages RH qui lisent le journal doivent afficher les nouvelles lignes `manual` sans les additionner une seconde fois aux quantités d’événements validés.

Specs déjà là : [employee-rights-takes.spec.ts](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-takes.spec.ts), [team-rights.spec.ts](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-team/team-rights.spec.ts). À lancer à la main.

Terminé quand : sur les quatre pages, une absence directe ou validée apparaît une fois comme prise réelle, une demande pending seulement comme prévisionnel, un refus n’apparaît ni dans l’un ni dans l’autre.

Fait (15/12/2026) : carte avec exercice = mouvements `take` (passé en pris, futur en prévisionnel) plus le pending des événements, toujours en prévisionnel. Sans exercice, le graphique reste sur les événements. Journal RH : les prises après la date de calcul restent affichées, le pris reste le snapshot. Prévisionnel RH (individuel et collectif) = solde moins le pending de la fenêtre de prise ; exercice clos à 0. Refusé, validé et saisie directe ne sont pas ajoutés. Specs écrites, pas encore lancées. Écarts : le chargement suit la période de l’URL, donc un pending hors période manque ; le DRC sans fenêtre de prise reste à 0 côté RH ; si l’identité individuelle échoue, le pending tombe à 0.

## Remarques pour les sous-plans

- Ne pas découper l’algorithme en deux implémentations. Le lot 2 calcule, le lot 3 écrit, le lot 4 branche les changements d’état.
- Jours et heures avancent dans les mêmes lots. Le parent stable n’est pas le même ; la règle de quantité l’est.
- `type: manual` est obligatoire. [10-delete-previously-generatd-ar-movement-instances.ts](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/10-delete-previously-generatd-ar-movement-instances.ts) ne supprime que `generated`. Une relance de génération ne doit pas effacer les prises.
- Le lot 1 peut être mergé seul. Les lots 3 et 4 ne se mergent pas avant le lot 2, sinon les hooks n’ont rien à appeler. Le lot 5 attend des prises réelles en base, donc après 3 et 4.
- Point à trancher dans le sous-plan 4, pas avant : la création de demande (`CRO_WR_000000024` / `046`) peut encore aboutir alors que la validation échouera sur les seaux. C’est le comportement retenu. Si le produit veut bloquer dès `createWorkflowResource`, ce sera un ajout explicite à ce sous-plan, pas un changement des lots 1 à 3.
