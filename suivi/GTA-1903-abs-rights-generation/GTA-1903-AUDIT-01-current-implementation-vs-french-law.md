# GTA-1903 — Audit DCP vs droit français des congés payés

La forme de la campagne est la campagne française classique. Le générateur n’applique pas les règles du Code du travail qui décident combien de jours une personne acquiert vraiment, conserve, ou se voit payer.

La page de test ne fait que lancer un calcul et afficher les seaux. `AbsenceRight` est un en-tête générique (code, libellés, versions, priorités). Les règles de congés payés sont dans le seed DCP et dans `planExerciseGenerationSteps` / `generateAbsenceRightsWithExercise`.

Périmètre : congés payés (DCP, et DCPA dans la mesure où l’événement CP le décompte avant DCP). Pas les RTT ni le repos compensateur.

## Ce qui colle au statut

| Règle | Droit | Ce qui est stocké |
| --- | --- | --- |
| Période de référence | Défaut sans accord : 1er juin → 31 mai | Acquisition de l’exercice 01/06 → 31/05 |
| Période de prise | Doit inclure le 1er mai → 31 octobre ; durée usuelle 12 mois | La prise ouvre le 1er juin suivant et ferme le 31 mai d’après. Le mois de mai de l’année Y est la fin de l’exercice précédent, juin–octobre le début du nouveau |
| Quantum | 2,5 ouvrables / mois, plafond 30 (5 semaines). Le décompte en ouvrés (25 jours) est licite si une semaine posée retire 5 jours, pas 6 | Dev / démo : 2,0833 / mois, puis arrondi à 25. Démo Arte : 2,5 / mois = 30 |
| Rythme | Une tranche par mois de travail effectif accompli | Un crédit chaque fin de mois |
| Acquisition | Les droits sont acquis à la clôture de la période de référence | L’en-cours bascule en acquis à `takeStartDate` (1er juin) |
| Prise des jours déjà gagnés | Le congé peut être pris dès l’embauche, dans la limite des jours déjà acquis | Politique de version `allowedToTakeCurrentRightsCumulatedAtTheDateOfTheDay` |
| Mouvement interne | Le congé payé est attaché au contrat, pas à une population | `resetRightsOnPopulationExit: false` |
| Unité | Le compteur légal est en jours | `managedByDaysOrHours: days` |
| Ordre de décompte | Consommer le seau le plus ancien d’abord | Priorités : DCPA, puis DCP N-1, puis DCP N |

Pour un salarié présent toute l’année, sans absence, le jeu dev tombe sur 25 jours et Arte sur 30. Cette partie est juste.

## Là où ça s’écarte

### 1. Chaque resource reçoit un mois plein, sans travail effectif

`generateAbsenceRightsWithExercise` pose `acquisitionValue` à chaque date périodique, pour chaque resource actuellement dans la population. Date d’entrée, date de sortie et absences ne sont pas lues. `counterForMinoration` et le compteur d’acquisition sont chargés, puis ignorés (TODO explicite dans `absenceRightGenerate`).

Le statut compte un mois de **travail effectif**. Certaines absences comptent comme du temps de travail (congés payés eux-mêmes, maternité, paternité, accueil de l’enfant, accident du travail, maladie professionnelle). Depuis la loi du 22 avril 2024, la maladie non professionnelle ouvre aussi des congés, à **2 jours ouvrables par mois, plafonnés à 24 par période de référence** (4 semaines). L’accident du travail et la maladie professionnelle restent à **2,5 par mois**, jusqu’à 30. Le congé sans solde, le congé parental et la plupart des absences injustifiées n’ouvrent rien.

Un mois partiel n’est pas « présent le 30 ⇒ tranche pleine ». La partie réglementaire assimile à un mois **4 semaines ou 24 jours de travail**, et ces jours se cumulent d’un mois calendaire à l’autre. Une entrée le 20 reçoit ici quand même 2,0833 ou 2,5. Un dernier mois partiel aussi : la date est ramenée à la fin de fenêtre, le montant reste la constante entière.

### 2. L’arrondi de clôture répare 12 × 2,0833 et casse les périodes courtes

`roundUpToInteger` transforme 24,9996 en 25, ce qu’on veut pour une année ouvrés complète. La même règle transforme un seul mois de 2,0833 en **3**. Il n’y a pas non plus de plafond à 25 ouvrés ou 30 ouvrables. La tranche légale reste fractionnaire (2,5 ou 2,08) ; le plafond vise le seul congé légal. Les jours d’ancienneté et de fractionnement viennent en plus.

### 3. « Jours » ne dit pas ouvrable ou ouvré

Les deux décomptes ne restent équivalents que si la prise utilise la même base : une semaine, c’est **6 ouvrables** (lundi–samedi) ou **5 ouvrés**. Un jour férié pendant le congé n’est pas déduit. Le seed utilise 2,0833 dans un jeu et 2,5 dans l’autre, sans base sur la version. Si l’événement CP déduit des jours calendaires, ou 5 jours sur un solde de 30 ouvrables, le solde est faux même quand le total annuel a l’air juste.

### 4. Les jours non pris sont perdus. Le droit les reporte souvent, ou les paie

Avec la cible DCP (plafond 5, report automatique, délai 3 mois), le lendemain de `takeEnd` le générateur garde 5 jours et écrit `lossAcquisition` pour le reste. Trois mois plus tard il écrit `lossReport` pour le report encore là. Le spec fige ça : un solde de 10 devient report 5, perte 5, puis perte du report.

Ce plafond est une règle d’entreprise. Il n’est licite que pour les jours que le salarié a réellement pu poser. Il est en dessous du statut quand :

- la maladie, l’accident ou la maternité ont empêché la prise : la loi de 2024 donne un report de **15 mois**, à compter de l’information donnée au salarié au retour (ou pendant l’arrêt s’il dure plus d’un an), pour l’intégralité du droit, pas 5 jours ;
- l’employeur n’a pas mis le salarié en mesure de prendre ses congés : le droit n’est pas perdu.

`payment` existe sur `ArMovement`, et le commentaire de la cible de population dit que le reliquat est « perdu/payé ». La génération n’écrit que des `loss`. À la rupture du contrat, le solde est une **indemnité compensatrice de congés payés**, pas une perte.

### 5. Fractionnement et contraintes du congé principal absents

Hors 1er mai – 31 octobre, les 24 premiers ouvrables (la 5e semaine ne compte pas) donnent **+1 jour** si 3 à 5 d’entre eux sont pris hors de cette fenêtre, **+2 jours** si 6 ou plus. Un accord peut y déroger ; le produit n’a pas d’interrupteur pour ça. Également non appliqués : un bloc continu d’au moins 12 ouvrables dans cette fenêtre d’été, un congé principal qui ne dépasse pas 24 ouvrables consécutifs sauf accord du salarié, et l’obligation pour l’employeur de fixer les dates (ordre des départs, prévenance d’environ un mois). `counterForControl` n’est pas utilisé.

### 6. « Prendre ce qui est déjà acquis » est un drapeau stocké, pas un comportement

Rien dans la génération, et aucun chemin de prise, ne lit `takeByAnticipationPolicy`. La fenêtre de prise de l’exercice ouvre le 1er juin, après la clôture de l’acquisition. DCP v1 ne renseigne pas `takeOpeningDate`. La priorité N+1 (`fromMonth: 12`, `maxDays: 10`) est stockée sur `ArPriority` et n’est jamais appliquée. Si la pose est limitée à `takeStartDate`–`takeEndDate`, une embauche en juin ne peut pas poser de congés payés avant le juin suivant. Ça contredit le droit de prendre des congés dès l’embauche, dans la limite des jours déjà acquis.

### 7. Les congés d’ancienneté (DCPA) ne peuvent pas être générés

L’ancienneté n’est pas un minimum du Code du travail ; elle vient de la convention collective, et elle est bien modélisée comme un droit séparé, consommé avant DCP. Le commentaire de version dit encore que les cibles sont à régler plus tard : DCPA a des exercices et une priorité CP, et aucune cible de population. La génération n’a donc ni montant ni population. Lui donner les mêmes 2,08 par mois que DCP doublerait le droit légal. Chevasson et Courtois ont en plus leurs propres lignes de priorité (DCP N-1 et N seulement). Que ces lignes remplacent ou s’ajoutent aux lignes « toutes populations » (DCPA et N+1) n’est pas tranché : aucun moteur de prise ne les consomme.

### 8. Le temps partiel ne doit pas réduire le nombre de jours

Un salarié à temps partiel acquiert les mêmes 25 ou 30 jours. Seule l’indemnité est proratisée. Brancher `counterForMinoration` sur le taux d’activité sous-évaluerait le droit.

L’indemnité elle-même (10 % de la rémunération de la période de référence, ou maintien de salaire, le plus favorable) est hors de ce module. Le solde en jours doit quand même être juste, parce que l’indemnité de sortie se calcule à partir de lui. Il n’y a pas non plus de trace du devoir d’information de l’employeur (droits restants et fenêtre de 15 mois, dans le mois du retour de maladie). Les moins de 21 ans, qui ont droit à 30 jours quel que soit le temps travaillé (les jours au-delà non payés), ne sont pas modélisés.

## Page de test

`+page.svelte` et `+page.server.ts` ne calculent pas le congé. Ils chargent versions et exercices, puis envoient `code`, `idArVersion`, `exerciseYear`, et une population facultative. Un défaut d’affichage : un montant négatif dont l’action n’est ni `take` ni `loss` est montré comme « pris ». Le transfert de bascule (en-cours négatif au 1er juin) tombe dans cette branche, donc en debug il ressemble à un jour pris.
