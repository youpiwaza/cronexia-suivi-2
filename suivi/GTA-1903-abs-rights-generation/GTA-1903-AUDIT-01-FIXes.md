# GTA-1903 — Ajustements DCP pour coller au droit français

Un ajustement par écart de l’audit. La campagne déjà en place reste : acquisition 1er juin → 31 mai, prise l’année suivante, bascule en-cours → acquis au 1er juin, `resetRightsOnPopulationExit: false`, décompte DCPA puis DCP N-1 puis DCP N. L’indemnité (dixième ou maintien) reste hors de ce module : la paie la calcule à partir du solde en jours.

Les étapes 1 et 2 conditionnent les suivantes. Hors périmètre : 3 (temps partiel), 9 (fractionnement), 10 (congé principal à la pose), 13 (moins de 21 ans). Le générateur concerné est [`plan-exercise-generation-steps.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/plan-exercise-generation-steps.ts) et [`20-generate-absence-rights-with-exercise.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/20-generate-absence-rights-with-exercise.ts).

```mermaid
flowchart LR
  basis[Base ouvrable ou ouvre]
  quantum[Cloture du quantum]
  presence[Presence et mois legal]
  absences[Absences et maladie 2024]
  report[Report 15 mois]
  exitPay[Paiement a la sortie]
  basis --> quantum
  basis --> presence
  presence --> absences
  absences --> report
  quantum --> exitPay
  report --> exitPay
```

## 1. Nommer la base de décompte

Ajouter sur `ArVersion` une base `ouvrables` ou `ouvres`, distincte de `managedByDaysOrHours`. Seed dev / démo : `ouvres` avec 2,0833. Démo Arte : `ouvrables` avec 2,5. La prise d’une semaine devra retirer 6 jours en ouvrables et 5 en ouvrés, et un férié dans le congé ne sera pas déduit. Sans cette base, le quantum annuel a l’air juste et le décompte d’une semaine est faux.

## 2. Clôturer le quantum sans gonfler un mois isolé

Dans `roundUpToInteger`, ne rattraper que le résidu d’une année pleine en ouvrés (12 × 2,0833 = 24,9996 → 25). Un seul mois reste 2,0833, pas 3. Plafonner le seul droit légal DCP à 30 ouvrables ou 25 ouvrés. Les jours d’ancienneté restent hors de ce plafond.

## 3. Interdire la minoration des jours pour temps partiel — hors périmètre

Hors périmètre. Un temps partiel acquiert le même nombre de jours. `counterForMinoration` ne doit pas multiplier le DCP par le taux d’activité. Non traité ici.

## 4. Créditer selon la présence, pas selon l’appartenance à la population

Ne plus poser la constante sur chaque fin de mois pour toute resource de la population. Lire `inDate` / date de sortie. Pas de crédit avant l’entrée ni après la sortie. Un mois légal = 4 semaines ou 24 jours de travail cumulés, y compris à cheval sur deux mois calendaires. Une entrée le 20 ne donne plus une tranche pleine. Une fin de fenêtre en cours de mois non plus : aujourd’hui [`period-resolution.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/period-resolution.ts) ramène la date et le montant reste la constante entière.

## 5. Distinguer les absences qui ouvrent des droits

Pas de nouvelle table de classement. Le drapeau existe déjà : `Event.isRightsCalculationAssociated` dans [`event.prisma`](../../../cronexia-gta-back/app/prisma/schema/event.prisma) (lignes 60-61), commentaire « Associé à un calcul de droits ». Il est exposé en GraphQL et recopié sur les vues de workflow. Le générateur de droits ne le lit pas : aucune occurrence sous `absence-rights`. `rightsReference` est encore le placeholder `TODO: Later (table Rights)`.

L’étape branche ce drapeau au crédit mensuel, à la place de la constante unique. Le TODO compteur dans [`00-absence-right-generate.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/00-absence-right-generate.ts) reste le point d’entrée.

Le drapeau est booléen (associé ou non). Il ne porte pas le barème maladie :

- associé, tranche normale : CP, maternité, paternité, accueil de l’enfant, accident du travail, maladie professionnelle ;
- maladie non professionnelle (loi du 22 avril 2024) : 2 ouvrables par mois, plafond 24 sur la période de référence (4 semaines) ;
- non associé : congé sans solde, congé parental, absence injustifiée, pas d’ouverture de droit.

Le barème 2 jours contre 2,5 n’est pas sur le booléen. Il reste à trancher à l’implémentation, sans nouveau référentiel d’événements.

## 6. Reporter 15 mois avant d’appliquer le plafond de 5

Garder le plafond entreprise (5 jours, puis perte à 3 mois) seulement pour les jours que le salarié a pu poser. Si la maladie, l’accident ou la maternité a empêché la prise, ne pas écrire `lossAcquisition` / `lossReport` : reporter l’intégralité, délai 15 mois à compter de l’information au retour (ou pendant l’arrêt s’il dépasse un an). Le spec actuel de [`plan-exercise-generation-steps.spec.ts`](../../../cronexia-gta-back/app/src/absence-rights/functions/generate/functions/plan-exercise-generation-steps.spec.ts) (solde 10 → report 5 + perte 5) ne reste vrai que pour le cas « a pu poser ».

## 7. À la sortie, payer le solde au lieu de le perdre

Si la resource sort pendant l’exercice ou la prise, le reliquat (en-cours, acquis, report) part en mouvement `payment`, déjà prévu sur `ArMovement`, et non en `loss`. C’est l’assiette en jours de l’indemnité compensatrice. Le calcul du dixième contre le maintien de salaire n’est pas dans ce module.

## 8. Rendre la prise dès l’embauche effective

Faire lire `takeByAnticipationPolicy` par le chemin de pose. La valeur DCP actuelle autorise les jours déjà cumulés à la date du jour : l’en-cours crédité pendant l’acquisition doit être posable avant le 1er juin, dans la limite du cumul, pas des mois futurs. Renseigner l’ouverture de prise de DCP v1. La ligne N+1 (`fromMonth` 12, `maxDays` 10) reste un plafond d’entreprise au-dessus de ce droit, elle ne le remplace pas.

## 9. Ajouter le fractionnement comme option — hors périmètre

Hors périmètre. Jours supplémentaires si une part des 24 premiers ouvrables est prise hors 1er mai – 31 octobre. Non traité ici.

## 10. Contrôler le congé principal à la pose — hors périmètre

Hors périmètre. Bloc de 12 jours, plafond de 24 jours consécutifs, prévenance. Non traité ici.

## 11. Générer l’ancienneté à part, sans doubler le légal

Donner à DCPA ses cibles de population et un montant par palier de convention (0 tant que le palier n’est pas atteint), jamais 2,0833 ou 2,5. Trancher les priorités : une ligne de population surcharge la ligne « toutes populations » pour le même événement et le même exercice relatif, elle ne la fait pas disparaître pour les autres exercices. DCPA reste décompté avant DCP.

## 12. Prévenir au retour d’arrêt

Dans le mois du retour de maladie, d’accident ou de maternité, produire l’information des droits restants et de la date de fin des 15 mois de l’étape 6. Sans cette information, le délai de report ne court pas correctement.

## 13. Ouvrir 30 jours aux moins de 21 ans — hors périmètre

Hors périmètre. 30 jours quel que soit le temps travaillé, surplus non payé à la sortie. Non traité ici.
