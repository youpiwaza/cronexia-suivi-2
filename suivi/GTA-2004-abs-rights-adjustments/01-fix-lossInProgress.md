# GTA-2004 — Génération : report manuel / absent, catalog `lossInProgress`

Recette PO : génération impossible sur un droit à **report manuel** (ex. DTCP, délai 3 mois, plafond 5, « Report automatique » décoché). Message : « Le modèle de mouvement « lossInProgress » est introuvable » (`CRO_AR_000000023`).

Cause d’origine : `planExerciseGenerationSteps` traitait `!hasAutomaticReport` (flag **ou** délai manquant) comme « perdre l’en cours restant le jour de l’acquis ». Le writer levait l’erreur. Les seeds DCP ont tous le report automatique, ce chemin n’avait jamais été exercé. La frise (« Report 3 mois », « Report manuel de 5 jours ») était déjà juste ; c’est la génération qui ignorait le report.

Contournement recette (obsolète) : cocher « Report automatique ». Ne plus bloquer le formulaire.

## Règle (trois cas)

La bascule **en cours → acquis** a toujours lieu à la date d’acquis. Le report ne concerne que l’après-prise.

| Config | Après le transfert |
| --- | --- |
| Report automatique + délai > 0 | Chaîne actuelle : report, `lossAcquisition` au-dessus du plafond, `lossReport` en fin de délai |
| Report manuel : délai > 0, automatique off | Reliquat **reste en acquis**. Pas de report auto, pas de perte à la fin de prise. Le report manuel (feature à part) consommera ce stock |
| Report off : pas de délai positif | `lossAcquisition` du reliquat d’acquis le lendemain de la fin de prise |
| Sortie campagne | Inchangé : paiement des seaux restants |

On ne perd plus l’en cours à la place d’acquérir. On ne refuse pas la combo report + automatique décoché.

## Catalog

`ArMovement` seed `lossInProgress` (`PERTE_EN_COURS`, `loss` + `inProgress`). Upsert par id. Le générateur charge et peut écrire ce modèle. Le planner ne l’émet pas pour les trois cas ci-dessus ; il sert une vraie perte d’en cours plus tard.

## Solde

`ArResourceBalance.cumulativeInProgressLostOnExercise` : une ligne `loss` avec `amountInProgress` négatif. GraphQL + écrans RH / détails / debug.

## Contrôle

- Générer DTCP report 3 mois / plafond 5 / automatique **off** : crédits mensuels + transfert vers acquis, pas de report ni de perte auto.
- Générer un DCP seed (automatique on) : même chaîne qu’avant (plafond 5, pertes).

Specs planner / balance : `cronexia-gta-back/app`  
`plan-exercise-generation-steps.spec.ts`, `exercise-resource-balance.spec.ts`

Specs front : `cronexia-gta-front-v2/app`  
KPI, journal, calc, collective — sans import `$typesGraphql`.
