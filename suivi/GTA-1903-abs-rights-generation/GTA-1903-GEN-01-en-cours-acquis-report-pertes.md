# GTA-1903 — Génération en cours, acquis, report, pertes

Passe DCP uniquement, seeds dev : congés payés à 2,0833 jour par mois (25 jours après arrondi), pas le barème Arté 2,5 / 30. La page de travail est [`/_dev/test/generate-absence-rights`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/generate-absence-rights/+page.svelte>), lancée par le bouton calcul de la toolbar.

L’ancien générateur n’écrivait que des « en cours », et décalait les fins de mois (juin manquant, mai doublé). Il écrit maintenant toute la chaîne, pour l’exercice choisi.

## Chaîne — exercice 2026

Acquisition du 01/06/2026 au 31/05/2027, prise du 01/06/2027 au 31/05/2028. Les deux populations DCP ont le report automatique, un plafond constant de 5 et un délai de 3 mois. Les dates sont en UTC (minuit, comme `effectDate`).

1. **En cours, chaque fin de mois.** Douze crédits de 2,0833 : 30/06/2026, 31/07, 31/08, 30/09, 31/10, 30/11, 31/12, 31/01/2027, 28/02, 31/03, 30/04, 31/05. Pas d’arrondi ici.
2. **Acquis, le 01/06/2027** (début de la prise, lendemain de la clôture). Un seul transfert de tout l’en cours encore là. Le débit solde le cumul réel (12 × 2,0833 = 24,9996). Le crédit est ce solde arrondi à l’entier supérieur : **25**. Un solde déjà entier ne change pas. Une prise d’en cours avant cette date est retirée d’abord, puis le reste est arrondi.
3. **Report, le 01/06/2028** (lendemain de la fin de prise). Seul ce qui reste en acquis après les prises est concerné. Le plafond de 5 part en report (débit acquis, crédit report). L’excédent est une perte d’acquis le même jour.
4. **Perte de report, le 01/09/2028** (3 mois après). Ce qui reste en report après les prises de report.

La bascule en cours → acquis a toujours lieu. Report automatique + délai : chaîne 3–4 ci-dessus. Report manuel (délai, automatique off) : le reliquat reste en acquis. Sans délai : `lossAcquisition` le lendemain de la fin de prise. Le modèle `lossInProgress` existe au catalog (`PERTE_EN_COURS`) ; le planner ne l’émet pas pour ces trois cas. GTA-2004 : [`../GTA-2004-abs-rights-adjustments/01-fix-lossInProgress.md`](../GTA-2004-abs-rights-adjustments/01-fix-lossInProgress.md).

## Ce que le calcul compte

- Les deux jambes d’un transfert : la source baisse, la destination augmente. Pour l’arrondi, les deux montants peuvent différer (débit 24,9996, crédit 25).
- Les prises, quel que soit le type de ligne (`generated`, `test`, `manual`), dès que leur `effectDate` est antérieure ou égale à l’étape. Les montants de prise sont déjà négatifs.
- Les fixtures test ou manuelles qui ne sont pas des prises (ajouts mensuels, transferts de démo) sont ignorées. Elles ne doublonnent pas les crédits générés.

Les trois resources des seeds, après arrondi à 25 et avec leurs prises déjà en base :

| Resource | Prises qui comptent | Report le 01/06/2028 | Perte d’acquis | Perte de report le 01/09/2028 |
| --- | --- | --- | --- | --- |
| 777777C Bob | −9 acquis, −5 report | 5 | 11 | aucune, le report est déjà pris |
| 123456A Maxime | −1 acquis, −3 report | 5 | 19 | 2 |
| 987654B Pierre-Olivier | −12 et −13 acquis | aucun | aucune | aucune |

Les prises d’en cours de Pierre-Olivier sont après le 01/06/2027 : elles ne réduisent pas le transfert. Ses 25 acquis sont entièrement pris avant le report, il ne reste rien à reporter ni à perdre.

## Population et nouvelle exécution

Le formulaire a une liste Population. Défaut : toutes les populations ciblées de la version. Un choix envoie `populationId` (`Population.idPopulation`) jusqu’à la mutation. Un id qui n’est pas une cible de la version lève `CRO_AR_000000024`.

Une nouvelle exécution ne supprime que les lignes `generated` de l’exercice choisi. Avec une population, seulement les resources de cette population. Les lignes test et manuelles, dont les prises, restent. Le chemin hors exercice ne supprime plus rien avant de renvoyer son résultat encore à faire.

Contrôle sur l’exercice 2026 : Chevasson seul a écrit 31 mouvements et n’a rien supprimé. Les deux populations ensuite ont supprimé ces 31 lignes et en ont écrit 44. Après l’arrondi, une relance a remplacé 44 lignes par 44.

## Tableau

Sur la page, la colonne **Droits perdus** est affichée entre Droits Reports et Commentaire. Une perte y met son montant (11 pour Bob au 01/06/2028). Les autres lignes montrent « - ». Le débit d’un transfert (l’en cours qui part) reste dans les colonnes de debug « Pris sur … », pas dans Droits En cours.

## Hors de ce passage

Prises créées par le générateur, paiements, recalcul de `ArResourceBalance`, filtre `dateIn` / `dateOut`, prorata d’entrée ou de sortie, acquisition par compteur, plafond de report par compteur, barème Arté, droits hors exercice, et le libellé de quantité de la page droits individuels (il additionne toutes les colonnes, donc un transfert à deux jambes y vaut 0). Le délai de report DCP reste à 3 mois.

## Fichiers

Back, planification et écriture :

- [`period-resolution.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/period-resolution.ts) — fins de mois UTC
- [`bucket-remaining.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/bucket-remaining.ts) — solde d’un seau à une date
- [`plan-exercise-generation-steps.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/plan-exercise-generation-steps.ts) — dates, arrondi, plafond, pertes
- [`generated-movement-delete-where.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/generated-movement-delete-where.ts)
- [`select-targeted-populations.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/select-targeted-populations.ts)
- [`20-generate-absence-rights-with-exercise.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/20-generate-absence-rights-with-exercise.ts) — crédits puis étapes, prises chargées pour l’exercice
- [`00-absence-right-generate.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/00-absence-right-generate.ts) — filtre population, suppression limitée à l’exercice
- Mutation : argument optionnel `populationId`. Erreurs `CRO_AR_000000023` (modèle manquant) et `CRO_AR_000000024` (population hors cibles).

Front :

- [`generate-periodic-dates.ts`](../../../cronexia-gta-front-v2/app/src/_utility/date/generate-periodic-dates.ts) — même calendrier de fins de mois
- [`generation-population-options.ts`](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/absence-right/generation/generation-population-options.ts)
- [`absenceRightGenerate.ts`](../../../cronexia-gta-front-v2/app/src/lib/graphql/absence-right/mutations/absenceRightGenerate.ts) et [`generate/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/absence-right/generate/+server.ts)
- La page : sélecteur de population, confirmation qui nomme la population, colonne Droits perdus

## Tests

Specs à lancer depuis `cronexia-gta-back/app` :

```bash
bun run test src/absence-rights/functions/generate/functions/period-resolution.spec.ts src/absence-rights/functions/generate/functions/bucket-remaining.spec.ts src/absence-rights/functions/generate/functions/plan-exercise-generation-steps.spec.ts src/absence-rights/functions/generate/functions/generated-movement-delete-where.spec.ts src/absence-rights/functions/generate/functions/select-targeted-populations.spec.ts
```

Depuis `cronexia-gta-front-v2/app` :

```bash
bun run test src/_utility/date/generate-periodic-dates.spec.ts src/routes/functions/cronexia/absence-right/generation/generation-population-options.spec.ts
```

Les specs front n’importent pas de valeur d’enum depuis `$typesGraphql`. Elles ne sont pas dans `test.exclude`. Ces commandes n’ont pas été lancées depuis l’agent.

## Contrôle navigateur

`http://localhost:5173/_dev/test/generate-absence-rights`, DCP, version Année N-1, exercice 2026.

Le tableau montre les douze mensualités, le transfert du 01/06/2027 avec **25** en acquis, le report de **5** le 01/06/2028, et les pertes dans Droits perdus. Pour Bob, la perte d’acquis affiche **11**.
