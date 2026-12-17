# DCP validateur — afficher l'exercice en prise

Périmètre : le droit seedé **DCP** seulement. `DCP_TEST` est hors sujet. Le filtre reste `arRights.code === 'DCP'`. RTT, TT et RC restent sur les snapshots ou les compteurs. Les lignes d'exercices admin et le graphique des mouvements ressource ne bougent pas.

Date de recette : 17/12/2026, collaborateur Maxime Chevasson (`123456A`). Même carte que le [correctif collaborateur](debug-collab.md) : période `01/06/2026 – 31/05/2027`, acquis environ 25, pris 19, solde environ 6. L'exercice 2026 (12,5 en cours, prise `01/06/2027–31/05/2028`) reste une ligne à part.

## Ce qui clochait

Deux exercices DCP se chevauchent à cette date. Le collaborateur retombe déjà sur l'exercice **en prise** (2025). Les pages RH non.

- `pickOpenExercise` gardait l'exercice ouvert dont la **fin de prise est la plus tardive**. La carte KPI DCP montrait donc l'exercice dont la prise finit le plus tard, pas celui dont la prise contient le 17/12/2026.
- `withBalanceRowsFromMovements` ne somait le journal que s'il n'y avait **pas** de `ArResourceBalance` pour cet exercice. Le snapshot gagnait. Il est figé à la date de génération : une prise CP ultérieure n'y est pas.
- `pickCurrent`, utilisé seulement pour ce repli sans snapshot, préférait encore la fenêtre d'**acquisition**.
- La date de calcul des deux pages partait de `firstHrIndividualComputationDate` (date du premier snapshot), pas du jour.

```mermaid
flowchart LR
  instances[ArMovementInstance DCP]
  stored[ArResourceBalance]
  kpi[KPI et lignes RH]
  source[EmployeeRightsBalanceSource]
  demands[Valider une demande]
  instances -->|"avant: ignoré si snapshot"| kpi
  stored -->|"avant: fin de prise la plus tardive"| kpi
  instances --> source
  source --> demands
```

## 1. Le journal DCP remplace le snapshot

Fichier : [`balance-rows-from-movements.ts`](../../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-hr-individual/balance-rows-from-movements.ts).

Pour **DCP** seulement, un exercice qui a des lignes de journal est recalculé même si un snapshot existe. DRTT et DRC gardent le snapshot. Journal DCP vide : le snapshot reste.

Montants repris du journal, mêmes centièmes qu'avant : positif = acquis, prise négative = pris, signé = solde. Le snapshot garde son id, son libellé, ses populations cibles et ses colonnes « perdu » (le journal ne remplit pas `cumulative*Lost*`). Les dates d'acquisition sont recopiées sur la ligne.

`pickCurrent` suit `pickExercise`, sans importer le module collaborateur (`employee-rights-balances` importe déjà les KPI RH) :

1. Fenêtre de prise qui contient la date de calcul. Plusieurs : le `takeStart` le plus tardif.
2. Sinon la fenêtre d'acquisition qui contient la date.
3. Sinon la fin de prise la plus tardive.

L'exercice retenu compte les lignes jusqu'à la date, plus les prises ultérieures. Les autres exercices DCP comptent toutes les lignes datées (le 12,5 en cours de 2026).

Le tableau liste toujours tous les exercices, triés par début de prise. Seuls les chiffres DCP changent.

## 2. La carte KPI DCP est l'exercice en prise

[`buildHrIndividualRightsKpiCards`](../../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-hr-individual/hr-individual-rights-kpis.ts) choisit le DCP avec le même ordre, via `pickDcpExerciseInTake`. `pickOpenExercise` et `hrIndividualRightsKpiRow` ne changent pas : le repli collaborateur sans journal, et la carte DRTT, gardent la fin de prise la plus tardive.

La popup Règles du DCP lit `hrIndividualRightsDcpKpiRow`, la même ligne que la carte. RTT et repos compensateur passent toujours par `hrIndividualRightsKpiRow`.

## 3. La date de calcul part d'aujourd'hui

[`HrIndividualRightsPage.svelte`](../../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-hr-individual/HrIndividualRightsPage.svelte) et [`HrCollectiveRightsPage.svelte`](../../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-hr-collective/HrCollectiveRightsPage.svelte) initialisent la date avec `getTodayDate()`. Le champ « Date de calcul » continue de la déplacer. Pas d'URL.

Le collectif passe déjà par `buildHrCollectiveRightsDisplay` → `withBalanceRowsFromMovements`, donc ses lignes DCP suivent. Les queries de soldes et de journal portent le matricule et les dates d'exercice : le snapshot et le journal se rejoignent sur le même exercice.

## 4. Demandes à valider et widgets : pas de code

[`ValidatorDemandsTabShell`](../../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/ValidatorDemandsTabShell.svelte) ouvre le même [`WorkflowDemandDetailsCard`](../../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/workflow/demand-details/WorkflowDemandDetailsCard.svelte) que `/requests`. La colonne Situation et le condensé passent par [`EmployeeRightsBalanceSource`](../../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/EmployeeRightsBalanceSource.svelte), déjà corrigé (journal, exercice en prise, prises à venir).

Les accueils manager et RH n'ont pas de carte DCP : [`WidgetValidationDemandes`](../../../../cronexia-gta-front-v2/app/src/routes/components/common/widgets/WidgetValidationDemandes.svelte) liste la file. « Mes droits » n'est que sur l'accueil collaborateur. La colonne d'équipe passe déjà par la même source.

Le sélecteur de droits signalé HS dans le suivi n'est pas dans ce correctif.

## Contrôle

Les specs n'importent pas d'enum `$typesGraphql`. Ne pas les ajouter à `test.exclude` de `vite.config.ts`.

Depuis `cronexia-gta-front-v2/app` :

```bash
bun run test src/routes/components/cronexia/rights-hr-individual/balance-rows-from-movements.spec.ts src/routes/components/cronexia/rights-hr-individual/hr-individual-rights-kpis.spec.ts src/routes/components/cronexia/rights-hr-collective/hr-collective-rights-fixture.spec.ts
```

Specs ajustées là où le DCP change :

- snapshot DCP du même exercice : les montants viennent du journal, le libellé et le perdu restent ;
- journal DCP vide : le snapshot reste ;
- snapshot DRTT inchangé, même avec des lignes de journal ;
- deux exercices au 17/12/2026 : la prise qui contient la date est en cours (perte future écartée, prise future comptée) ; l'autre exercice compte aussi sa ligne datée après la date ;
- carte KPI : deux DCP ouverts, la période affichée est `01/06/2026 – 31/05/2027` ;
- un seul exercice 2026 dont la prise commence le 01/06/2027 : la carte reste sur cet exercice ;
- carte DRTT : toujours la fin de prise la plus tardive.

Puis, en RH, sur Maxime : individuel et collectif montrent la ligne DCP 2025 à environ 25 / 19 / 6, et la ligne 2026 à 12,5 en cours. « Date de calcul » s'ouvre sur le jour. Ouvrir une demande CP dans Valider les demandes montre la même carte, sans changement de code. Le RTT reste à 19.

## Résumé du correctif

Le validateur voyait le snapshot DCP, figé à la génération, et la carte prenait l'exercice dont la prise finit le plus tard. Le DCP des pages individuel et collectif est maintenant la somme du journal. L'exercice en cours est celui dont la prise contient la date de calcul, qui part d'aujourd'hui : au 17/12/2026, l'exercice 2025, période `01/06/2026–31/05/2027`, acquis environ 25, pris 19, solde environ 6. L'exercice 2026 (12,5 en cours) reste affiché à côté. Valider une demande lit déjà la même carte via `EmployeeRightsBalanceSource`. RTT, TT, RC, l'admin et `DCP_TEST` ne changent pas.
