# GTA-1903 — Prises : instances de mouvements

Audit de la prise. Il décrit comment une absence posée doit écrire des `ArMovementInstance` de type `take`, et où ce lien manque. Aucune migration, aucun resolver et aucun écran ne sont modifiés par ce document.

La génération des en cours, acquis, reports et pertes reste celle de [GTA-1903-GEN-01](GTA-1903-GEN-01-en-cours-acquis-report-pertes.md). Cet audit ne la reprend pas. Il couvre les deux façons dont un congé entre dans le produit : la saisie directe sur le planning, et la validation d'une demande.

## Ce qui est en place

Une prise est un `ArMovement` dont `actionType` vaut `take`, avec un montant négatif sur un seul seau : `inProgress`, `acquisition` ou `report`. Les modèles sont [`ar-movement.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-movement.prisma) et [`ar-movement-instance.prisma`](../../../cronexia-gta-back/app/prisma/schema/ar-movement-instance.prisma).

Aucun service applicatif n'écrit ces lignes quand un congé est enregistré ou quand une demande est validée. Les écritures actuelles sont les seeds et la mutation GraphQL `createArMovementInstance`. La génération ne fait que les lire (`loadTakesByResource` dans [`20-generate-absence-rights-with-exercise.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/20-generate-absence-rights-with-exercise.ts)). Une relance ne supprime que les lignes `generated` : une prise `manual` ou `test` reste et continue de réduire les seaux.

[`resolve-take-priorities.ts`](../../../cronexia-gta-back/app/src/ar-priorities/functions/resolve-take-priorities.ts) trie déjà les `ArPriority` par `priority` croissante, et une ligne de population remplace la ligne « toutes populations » pour le même événement, le même droit et le même `relativeExercise`. La génération ne s'en sert que pour lire le plafond N+1 (`fromMonth`, `maxDays`) dans [`take-allowance.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/take-allowance.ts). Aucun chemin ne répartit une quantité posée sur ces lignes.

Les pages droits du collaborateur comptent les prises à partir des événements, y compris les demandes `pending`. Elles lisent aussi le journal des mouvements. Les deux chiffres n'ont pas la même source. Voir [`employee-rights-takes.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-takes.ts) : une prise affichée est un événement sans workflow, un workflow `validated`, ou un workflow `pending`.

Le garde-fou « droits » des demandes est un prévisionnel de compteur. [`guard-workflow-resource-event-rights-balance.ts`](../../../cronexia-gta-back/app/src/workflow-resources/functions/guard-workflow-resource-event-rights-balance.ts) lève `CRO_WR_000000024` (jours) ou `CRO_WR_000000046` (minutes) à la création de la demande. Il ne lit pas `ArMovementInstance`.

```mermaid
flowchart LR
  planning[Saisie directe planning]
  demand[createWorkflowResource]
  validate[Cascade validée]
  counters[Recalcul compteurs]
  movements[ArMovementInstance take]
  gen[Génération lit les prises]
  planning --> counters
  demand --> counters
  validate --> counters
  movements --> gen
```

## Deux parcours

### Saisie directe, sans WorkflowResource

Un gestionnaire RH, ou un profil qui a `canInputDirect`, pose le congé sur le planning collectif. Le front écrit tout de suite un `EventRangeOnResource` (absence en jours) ou un `EventByDay` (absence en heures), `eventOrigin: Input`, via `/api/event-range-on-resource/*` et `/api/event-by-day/*`.

Points d'entrée : [`PlanningEventModal.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/collective-schedule/modals/PlanningEventModal.svelte), [`CollectiveSchedulePage.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/collective-schedule/CollectiveSchedulePage.svelte), mutations `createEventRangeOnResource` et `createEventByDay`. Après l'enregistrement, le back recalcule les compteurs et applique les contraintes d'événement. [`PlanningRightsControlModal.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/collective-schedule/modals/PlanningRightsControlModal.svelte) reste un mock.

Règle : une ligne directe (`workflowResourceId` null) écrit la prise à la création, la réécrit à la mise à jour, et la retire à la suppression. Le planning d'équipe n'est pas ce parcours : il ne crée que des demandes.

### Demande avec workflow

L'événement est créé avec la demande, pendant qu'elle est encore `pending`. [`AbsencesWorkflowModal.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/AbsencesWorkflowModal.svelte) appelle `createWorkflowResource` avec un `eventRangeOnResource` imbriqué. Les valideurs sur [`request-management`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(with-filters)/request-management>) et les collaborateurs sur [`demands`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/demands>) ne créent pas un second événement.

La validation passe par `userProfileInstanceUpdateWrlsStatusWithCascade`. Quand `state` devient `validated`, le back recalcule les compteurs et empile la génération d'événements calendaires ([`user-profile-instance-update-wrls-status-with-cascade.ts`](../../../cronexia-gta-back/app/src/user-profile-instances/functions/workflow-resource/user-profile-instance-update-wrls-status-with-cascade.ts), même suite dans la cascade automatique). Un niveau intermédiaire laisse la demande `pending` : rien n'est empilé. Aucune de ces suites n'écrit de prise.

Règle : la prise s'écrit quand la demande devient `validated`, pas quand l'événement `pending` est inséré. Un refus, une annulation ou une suppression n'écrit pas de prise. Si une prise avait déjà été écrite, le même geste la retire. L'affichage collaborateur qui compte déjà `pending` comme prise prévisionnelle reste une règle d'écran. Ce n'est pas un mouvement. Les deux restent séparés tant qu'un ticket ultérieur ne les aligne pas.

## Règle de décompte

L'ordre vient d'[`ArPriority`](../../../cronexia-gta-back/app/prisma/schema/ar-priority.prisma), édité sur [`/admin/legislation`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation/+page.svelte>). [`LegislationLinesTable.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation/LegislationLinesTable.svelte) énonce déjà la règle produit : l'absence est décomptée sur la première ligne qui a encore du solde, puis le reste déborde sur la suivante. Le plus petit `priority` passe en premier. Une ligne de population remplace la ligne toutes populations pour cet événement, ce droit et cet exercice relatif (`resolveTakePriorities`). Les autres exercices de la même population restent.

Pour une quantité posée, sur les lignes de l'événement, dans cet ordre :

- On résout les populations de la resource, puis les lignes ordonnées.
- Chaque ligne nomme un `AbsenceRight` et un `relativeExercise` (`nMinus1`, `n`, `nPlus1`).
- `nMinus1` puise dans le report encore là de l'exercice précédent, et dans l'acquis de cet exercice tant qu'il est ouvert.
- `n` puise dans l'acquis pendant la fenêtre de prise. Avant `takeStart`, l'en cours n'est posable que dans les limites déjà codées par [`take-allowance.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/take-allowance.ts) : `takeByAnticipationPolicy`, jours déjà cumulés à la date, puis le plafond N+1 (`fromMonth`, `maxDays`) en plus du cumul, pas à sa place.
- `nPlus1` est ce plafond d'anticipation. Ce n'est pas un second solde entier.
- Une absence peut produire plusieurs instances de prise, une par seau réellement débité. Les montants restent négatifs. Le `type` reste `manual` : une génération ultérieure ne supprime que les lignes `generated` (GEN-01).
- Si les lignes ne couvrent pas la quantité, le refus sera un garde-fou à venir. Cet audit ne crée pas de code d'erreur. `CRO_WR_000000024` et `CRO_WR_000000046` restent les erreurs de compteur à la création de demande. Ils ne servent pas de refus de solde de droit.

La quantité d'une journée est celle déjà calculée sur l'événement (jour, demi-journée, ou durée). La base ouvrables / ouvrés de [GTA-1903-AUDIT-01-FIXes](GTA-1903-AUDIT-01-FIXes.md), étape 1, n'est pas encore sur `ArVersion`. La prise reprend la quantité stockée. Elle ne redéfinit pas cette base.

## Lien avec l'absence posée

`ArMovementInstance` n'a aujourd'hui aucun lien vers l'absence. Le CSV des seeds nomme une « Reference instance event » : `EventByDay` pour les heures, `EventRangeByDay` pour les jours (`Absences avec droits V2 - infos à gérer.csv`, ligne 58). Pour les jours, cette référence ne tient pas telle quelle.

L'absence en jours se saisit, se modifie et se supprime sur [`EventRangeOnResource`](../../../cronexia-gta-back/app/prisma/schema/event-range-on-resource.prisma) : événement, resource, `dateStart` / `dateEnd`, `typeDayStart` / `typeDayEnd`, et au plus une `WorkflowResource`. Le service engendre ensuite les [`EventRangeByDay`](../../../cronexia-gta-back/app/prisma/schema/event-range-by-day.prisma), un par jour de la plage, via [`generateEventRangeByDays`](../../../cronexia-gta-back/app/src/event-range-on-resources/functions/service/generate-event-range-by-days.ts). Chaque tranche porte la date, le `typeDay`, la `quantity` et la `duration`. La quantité dépend du `evaluationType` de l'événement (calendaires, ouvrés, ouvrables, compteur) et des demi-journées de début et de fin.

À la mise à jour du range, [`event-range-on-resources.service.ts`](../../../cronexia-gta-back/app/src/event-range-on-resources/event-range-on-resources.service.ts) supprime toutes les tranches (`deleteMany`) puis les recrée. La revalorisation (GTA-1848) refait la même chose sans changer les bornes. À la suppression du range, `onDelete: Cascade` emporte les tranches. Les identifiants `EventRangeByDay` ne survivent donc ni à une modification ni à une suppression.

Conséquence pour la prise :

- L'identité stable d'une prise en jours est l'`EventRangeOnResource`. C'est par lui qu'une mise à jour, une suppression ou un refus retrouve les mouvements à remplacer.
- La date d'effet et la quantité se lisent sur les `EventRangeByDay` fraîchement générés. Une plage de plusieurs jours peut traverser deux exercices et plusieurs lignes de priorité : une instance de mouvement par tranche (et une tranche peut encore se scinder sur plusieurs seaux).
- Après une mise à jour ou une revalorisation, les prises se réécrivent à partir du range et des nouvelles tranches. Les retrouver par l'ancien `idEventRangeByDay` est faux : ces lignes n'existent plus.
- L'absence en heures reste sur [`EventByDay`](../../../cronexia-gta-back/app/prisma/schema/event-by-day.prisma), qui est la ligne saisie, pas une tranche dérivée. Le schéma dit explicitement que le rattachement `EventByDay` / `EventRangeByDay` n'est pas tranché (note PO : stockage par compteur). La prise horaire se rattache à l'`EventByDay`.

Le lien à ajouter plus tard, et pas dans cet audit : `eventRangeOnResourceId` optionnel sur `ArMovementInstance` pour les jours, `eventByDayId` optionnel pour les heures. Les deux sont null sur les mouvements générés (en cours, acquis, report, perte). Sans le lien vers le range, une prise en jours ne peut pas être réécrite quand les tranches sont régénérées.

## Hors de cet audit

- Réécriture des en cours, acquis, reports et pertes (GEN-01).
- Écarts au droit français déjà listés dans [GTA-1903-AUDIT-01](GTA-1903-AUDIT-01-current-implementation-vs-french-law.md) : présence, maladie 2024, report de 15 mois, paiement à la sortie, fractionnement.
- Onglets « Limites de prise » et « Soldes minimum » de la législation, et la simulation en dur de [`LegislationSimulation.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation/LegislationSimulation.svelte).
- L'implémentation de l'écrivain de prises, du modal de contrôle des droits sur le planning, et d'un blocage de solde sur le modal de demande.
