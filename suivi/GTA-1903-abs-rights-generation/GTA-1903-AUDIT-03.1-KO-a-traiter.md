# GTA-1903 — KO remontés lors des tests, à traiter

Séance du 16/12/2026. Référence **R** (carte CP de Maxime, avant toute demande) : solde **24,96**, acquis **25,0**, pris **0,0**, en cours **−0,04**. **S.pris** (snapshot de la génération, tables RH) : **0,00**.

Les étapes 1, 3, 5 et 11 n'ont pas de KO. L'étape 5 a validé le 10/12 et le 21/12, refusé le 11/12, et laissé le 04/01 à valider. L'étape 11 a refusé un repos compensateur d'une heure (solde RC à 0) avec le toast `CRO_AR_000000026` : 60 min demandées, 60 min non couvertes.

Le déroulé chiffré de chaque lecture reste dans [GTA-1903-AUDIT-03-plan-de-test.md](GTA-1903-AUDIT-03-plan-de-test.md).

## Synthèse

Cinq écarts restent ouverts. Le détail par étape suit. Les notes `👨‍💻 Note max` disent ce qui est laissé de côté.

1. **Carte et colonne Pris des tables RH.** Une prise validée ou directe après le jour du test entre dans Pris. Dernier état (étape 12) : carte solde **21,96**, pris **3,0** (attendu **22,96** / **2,0**). Individuel et collectif : Pris **3,00** au lieu de **S.pris 0,00**. Vu aux étapes 6, 8, 9 et 12. À l'étape 9, allonger puis supprimer le jour futur fait bouger la carte dans les deux sens.
2. **Graphique équipe.** L'axe est l'année civile 2026 (janvier → décembre). L'exercice de prise va de juin à mai, donc le 04/01/2027 sort du prévisionnel. Dernier état : déjà pris **2,0**, prévisionnel **1,0** (attendu **2**). La liste des demandes à valider est correcte. À l'étape 4, tant que tout était à valider, le 10/12 et le 11/12 étaient en plus comptés dans Déjà pris.
3. **Historique des prises (Mes droits).** Les demandes **À valider** n'y figurent pas. Dernier état : 09/12, 10/12 et 21/12 seulement. Le refus du 11/12 reste hors de l'historique, conformément au contrat.
4. **Planning collectif.** Le 11/12 refusé et le 04/01 à valider sont dessinés comme des pastilles CP (étape 7). Le clic ouvre la demande (Refusée ou À valider).
5. **Dépassement de solde (étape 10).** La saisie du 01/03/2027 au 30/04/2027 ouvre un avertissement contournable (« il reste 24 j… », bouton **Confirmer quand même**) au lieu du toast bloquant `CRO_AR_000000025`. **Annuler** a été cliqué : rien n'a été créé.

Laissé de côté, d'après les notes aux étapes 2 et 4 : le widget d'accueil collaborateur, et le prévisionnel collectif (Pris prév. collectif resté à **0,00** pendant que l'individuel comptait les demandes à valider).

## Étape 2 — référence, avant les demandes

### Widget d'accueil, ligne CP

- **Qui / page :** `maxime.chevasson`, profil Collaborateur. Accueil, widget **Mes droits**.
- **Attendu :** les mêmes chiffres que la carte, donc R.
- **Vu :** solde **25,0**, acquis **25,0**, pris **0,0**. Pas de ligne **En cours**.
- **Écart :** le widget ignore l'en cours **−0,04** et affiche un solde de **25,0**. La page **Mes droits** est correcte (24,96 / 25,0 / 0,0 / −0,04).

👨‍💻 Note max : ~✅ OK *pour le moment*, Maxime n'ayant pas encore d'instances de mouvements, les compteurs sont affichés.

## Étape 4 — quatre demandes encore à valider

Demandes : 10/12, 11/12, 21/12 (2026) et 04/01/2027, toutes **À valider**.

### Widget d'accueil, ligne CP

- **Qui / page :** `maxime.chevasson`, profil Collaborateur. Accueil, widget **Mes droits**, au 16/12/2026.
- **Attendu :** la carte est encore R. Une demande à valider ne change pas Pris.
- **Vu :** solde **23,0**, acquis **25,0**, pris **2,0**, en cours **1,0**.
- **Écart :** les deux jours passés encore à valider (10/12 et 11/12) sont comptés dans Pris. Solde 23,0 = 25 − 2. En cours passe à 1,0.

👨‍💻 Note max : ~✅ OK *pour le moment*, De mémoire il y a des spécifités dans le front pour les collabs, les libellés ne correspondent pas forcément aux contenus (eg. les collabs voient les anticipations de prises, etc.) ; L'affichage des demandes en cours est différent de l'affichages de droits véritablement posés ; en tout cas oour les collabs.

👨‍💻 Note max : Vu qu'une demande en attente de validation ne décompte pas un droit (au cas ou elle serait annulée/refusée)...

### Historique des prises, Mes droits

- **Qui / page :** `maxime.chevasson`. **Mes droits & soldes**, puce CP.
- **Attendu :** l'historique montre les quatre demandes en attente, chacune une fois.
- **Vu :** carte et graphique corrects (déjà pris **0,0**, prévisionnel **4,0**, décembre **3,0**, janvier **1,0**). Historique : « Aucun résultat trouvé ».
- **Écart :** aucune des quatre demandes n'apparaît dans l'historique.

### Graphique équipe

- **Qui / page :** `murielle.colbert`, profil Manager. **Droits et soldes de l'équipe**, population Region_Bretagne, période d'en-tête 01/06/2026 – 31/05/2027, tuile CP de Maxime (123456A).
- **Attendu :** le même graphique que Mes droits. Déjà pris **0**. Prévisionnel décembre **3**, janvier **1**. Les quatre jours sont dans **Demandes à valider**.
- **Vu :** la liste est bonne, quatre lignes **À valider**. Graphique : déjà pris **2,0**, prévisionnel **1,0**, barre **3,0** en décembre. Axe janvier → décembre 2026. Tuile **23,0 j**. Libellé de période de la tuile : 01/01/2026 – 31/12/2026. Droit acquis : prises **2,0**.
- **Écart :** le 10/12 et le 11/12, encore à valider, sont dans Déjà pris. Seul le 21/12 est en prévisionnel. Le 04/01/2027 sort de l'axe, qui est l'année civile et non l'exercice juin → mai. La tuile reprend le widget (23,0), pas la carte R (24,96).

### Collectif, pris prévisionnel

- **Qui / page :** `pierre-olivier.courtois`, profil Gestionnaire RH. **Suivi des droits → Collectif**, population Region_Bretagne_IDF, Maxime, DCP, exercice 01/06/2026 – 31/05/2027.
- **Attendu :** le même **Pris prév.** que l'individuel, soit **4,00**, et un solde prév. de **20,96**.
- **Vu :** le sélecteur propose bien DCP / Droits CP. Ligne : Pris **0,00**, Pris prév. **0,00**, Solde prév. **24,96**. L'individuel, lui, est correct : Pris prév. **4,00**, solde prév. **20,96**, aucun mouvement de prise.
- **Écart :** les quatre jours à valider ne sont pas déduits du prévisionnel collectif.

👨‍💻 Note max : Je ne sais pas ce que c'est que le "prévisionnel collectif", pour le moment je ne touche pas.

## Étape 6 — après validation, refus, et une demande laissée en attente

État : 10/12 validé, 21/12 validé, 11/12 refusé, 04/01 toujours à valider. Le graphique de Mes droits est correct (déjà pris **1,0**, prévisionnel **2,0** : décembre 1 + 1, janvier 1). Le journal a les deux lignes **👋 manuel** attendues (10/12 et 21/12). La liste équipe ne contient plus que le 04/01.

### Carte CP, Mes droits

- **Qui / page :** `maxime.chevasson`, profil Collaborateur. **Mes droits & soldes**, puce CP.
- **Attendu :** Pris = R.pris + 1 = **1,0** (seul le 10/12 est déjà échu). Solde = R.solde − 1 = **23,96**. Acquis **25,0** et en cours **−0,04** inchangés. Le 21/12 validé reste dans le prévisionnel.
- **Vu :** solde **22,96**, acquis **25,0**, pris **2,0**, en cours **−0,04**. La synthèse « Droit acquis » affiche prises **2,0**.
- **Écart :** le 21/12, validé mais postérieur au 16/12, est compté dans Pris.

### Widget d'accueil, ligne CP

- **Qui / page :** même compte, accueil.
- **Attendu :** la carte. À défaut, au moins Pris **1,0** et solde **23,96**.
- **Vu :** solde **24,0**, acquis **25,0**, pris **1,0**, en cours **1,0**.
- **Écart :** le widget ne reprend pas la carte (22,96 / 2,0 / −0,04). Le pris 1,0 colle à l'attendu, le solde 24,0 et l'en cours 1,0 non.

### Historique des prises

- **Qui / page :** même page Mes droits, puce CP.
- **Vu :** 10/12 et 21/12, « Prise d'acquis », 1,0 jour, **Validée**, chacun une fois. Pas le 11/12. Pas le 04/01.
- **Écart :** la demande du 04/01, encore à valider, n'est toujours pas dans l'historique. Le refus du 11/12 en est absent, ce qui est correct.

### Graphique équipe

- **Qui / page :** `murielle.colbert`, profil Manager. Même page équipe, tuile CP de Maxime.
- **Attendu :** le même partage que Mes droits. Déjà pris décembre **1**, prévisionnel décembre **1**, prévisionnel janvier **1**.
- **Vu :** déjà pris **1,0**, prévisionnel **1,0**, barre **2,0** en décembre. Axe janvier → décembre. Tuile **24,0 j**. La liste **Demandes à valider** ne contient que le 04/01, ce qui est correct.
- **Écart :** le prévisionnel de janvier (04/01) n'est pas sur le graphique. L'axe reste l'année civile 2026. La tuile 24,0 ne reprend ni la carte (22,96) ni le solde attendu (23,96).

### Tables RH, colonne Pris

- **Qui / page :** `pierre-olivier.courtois`, profil Gestionnaire RH. Individuel et collectif, Maxime, DCP, exercice 01/06/2026 – 31/05/2027.
- **Attendu :** Pris reste **S.pris 0,00**. Pris prév. = **1,00** (le 04/01). Solde prév. = **23,96**. Mouvements de prise au 10/12 et au 21/12 seulement. Le collectif affiche le même Pris prév.
- **Vu individuel :** Pris **2,00**, Pris prév. **1,00**, solde à date **22,96**, solde prév. **21,96**. Mouvements corrects : 10/12 et 21/12, « Prise d'acquis », **−1,00**. Rien au 11/12 ni au 04/01.
- **Vu collectif :** Pris **2,00**, Pris prév. **0,00**, solde prév. **22,96**.
- **Écart :** Pris a quitté le snapshot de génération (0,00 → 2,00), y compris pour le 21/12 futur. Le solde prév. individuel tombe à 21,96 au lieu de 23,96. Le collectif ne reprend pas le Pris prév. de 1,00.

## Étape 7 — CP directs posés par Pierre-Olivier

Les deux créations sont OK : CP journée le 09/12/2026 et le 23/12/2026, toast « Événement créé ». Les demandes validées du 10/12 et du 21/12 sont bien sur le planning.

### Demande refusée encore affichée

- **Qui / page :** `pierre-olivier.courtois`, profil Gestionnaire RH. Planning collectif, ressource 123456A, semaine du 07/12 au 13/12/2026.
- **Attendu :** le 11/12 refusé n'est pas sur le planning.
- **Vu :** pastille **CP** sur le 11/12. Le clic ouvre « Demande de Congés payés », statut **Refusée**, période 11/12/2026 journée, motif « Refus de test ».
- **Écart :** le refus reste dessiné comme un CP.

### Demande à valider affichée comme une prise

- **Qui / page :** même planning, semaine du 04/01 au 10/01/2027.
- **Attendu :** le 04/01, encore à valider, n'est pas une prise.
- **Vu :** pastille **CP** sur le 04/01/2027. Le clic ouvre « Demande de Congés payés », statut **À valider**, journée.
- **Écart :** la demande en attente est dessinée comme un CP.

## Étape 8 — lecture après les deux CP directs

Le graphique de Mes droits est correct : déjà pris **2,0** (09/12, 10/12), prévisionnel **3,0** (21/12, 23/12, 04/01). Le journal a les quatre lignes **👋 manuel** attendues. La liste équipe ne contient que le 04/01. Les mouvements individuels sont les quatre bonnes dates.

### Carte CP

- **Qui / page :** `maxime.chevasson`, profil Collaborateur. **Mes droits & soldes**, puce CP.
- **Attendu :** Pris **2,0** (09/12 et 10/12, déjà échus). Solde **22,96**. Acquis **25,0** et en cours **−0,04** inchangés. Le 21/12 et le 23/12 restent dans le prévisionnel.
- **Vu :** solde **20,96**, acquis **25,0**, pris **4,0**, en cours **−0,04**. Synthèse « Droit acquis » : prises **4,0**.
- **Écart :** les deux jours futurs (21/12 validé et 23/12 posé en direct) sont comptés dans Pris.

### Widget d'accueil

- **Qui / page :** même compte, accueil, ligne CP.
- **Attendu :** la carte. À défaut, Pris **2,0** et solde **22,96**.
- **Vu :** solde **23,0**, acquis **25,0**, pris **2,0**, en cours **2,0**.
- **Écart :** le widget ne reprend pas la carte (20,96 / 4,0 / −0,04). Le pris 2,0 colle à l'attendu, le solde 23,0 et l'en cours 2,0 non.

### Historique

- **Qui / page :** même page Mes droits.
- **Vu :** 09/12, 10/12, 21/12 et 23/12, « Prise d'acquis », **Validée**, chacun une fois. Pas le 11/12. Pas le 04/01.
- **Écart :** le 04/01, encore à valider, n'est toujours pas dans l'historique.

### Graphique équipe

- **Qui / page :** `murielle.colbert`, profil Manager. Tuile CP de Maxime, période d'en-tête 01/06/2026 – 31/05/2027.
- **Attendu :** déjà pris **2**, prévisionnel **3** dont janvier **1**.
- **Vu :** tuile **23,0 j**, axe janvier → décembre 2026. Déjà pris **2,0**, prévisionnel **2,0**, barre **4,0** en décembre. La liste à valider ne contient que le 04/01, ce qui est correct.
- **Écart :** le prévisionnel de janvier manque. La tuile 23,0 ne reprend ni la carte (20,96) ni le solde attendu (22,96).

### Tables RH

- **Qui / page :** `pierre-olivier.courtois`, profil Gestionnaire RH. Individuel et collectif, Maxime, DCP.
- **Attendu :** Pris = **S.pris 0,00**. Pris prév. = **1,00**. Le collectif affiche le même Pris prév.
- **Vu individuel :** Pris **4,00**, Pris prév. **1,00**, solde **20,96**, solde prév. **19,96**. Mouvements corrects : 09/12, 10/12, 21/12, 23/12, **−1,00**.
- **Vu collectif :** Pris **4,00**, Pris prév. **0,00**, solde prév. **20,96**.
- **Écart :** Pris est passé à 4,00, y compris les jours futurs. Le collectif ne reprend pas le Pris prév. de 1,00.

## Étape 9 — allonger puis supprimer le CP du 23/12

Le 24/12 est ouvré. L'allongement et la suppression fonctionnent : toast « Événement modifié », puis « Événement supprimé ». Le graphique suit (prévisionnel 3 → 4 → 2). Le journal aussi (la ligne du 23/12 devient 23/12 + 24/12, puis les deux disparaissent ; restent 09/12, 10/12, 21/12).

### Carte, le jour futur entre dans Pris

- **Qui / page :** `maxime.chevasson`, profil Collaborateur. **Mes droits & soldes**, puce CP, après l'extension au 24/12.
- **Attendu :** Pris reste **2,0** et le solde **22,96**. Le 23/12 et le 24/12 sont après le 16/12, ils restent dans le prévisionnel.
- **Vu :** solde **19,96**, pris **5,0**, en cours **−0,04**. L'individuel suit : Pris **5,00**, solde **19,96**.
- **Écart :** le 24/12 ajouté, encore futur, est compté dans Pris. La carte était déjà à 4,0 à l'étape 8 ; elle passe à 5,0.

### Carte, supprimer le jour futur la fait bouger

- **Qui / page :** même carte, après suppression de l'événement 23/12–24/12.
- **Attendu :** la carte revient à l'étape 8 : solde **20,96**, pris **4,0**.
- **Vu :** solde **21,96**, pris **3,0**, en cours **−0,04**. L'individuel suit : Pris **3,00**, solde **21,96**. Mouvements restants : 09/12, 10/12, 21/12.
- **Écart :** le jour futur supprimé sort de Pris. La carte ne reste pas celle de l'étape 8.

## Étape 10 — dépassement de solde, avertissement au lieu du refus

La saisie CP du 01/03/2027 au 30/04/2027 n'a pas été enregistrée : **Annuler** a été cliqué sur l'avertissement. La cellule est restée vide. Carte, graphique et journal sont ceux de la fin de l'étape 9.

### Refus contournable

- **Qui / page :** `pierre-olivier.courtois`, profil Gestionnaire RH. Planning collectif, ressource 123456A, semaine du 01/03/2027. Congés payés, journée, du 01/03/2027 au 30/04/2027.
- **Attendu :** toast bloquant `Solde de droit insuffisant : … j demandés, … j non couverts.` (code `CRO_AR_000000025`). Pas de création.
- **Vu :** fenêtre **Avertissement**, sans code : « Solde de congés payés insuffisant : il reste 24 j, la demande le porterait à -21 j. » Bouton **Confirmer quand même**.
- **Écart :** le dépassement n'est pas refusé. Il est signalé par la contrainte de saisie, et la confirmation reste proposée. Le reliquat affiché est **24 j**, pas le solde carte **21,96**.

## Étape 12 — chiffres de clôture

Mêmes écarts qu'aux étapes 6 à 10, après suppression du 23/12–24/12 et refus du repos compensateur. Le graphique collaborateur (déjà pris **2,0**, prévisionnel **2,0**) et le journal (trois lignes **👋 manuel** : 09/12, 10/12, 21/12) suivent le contrat.

- Carte **21,96 / 3,0** (attendu **22,96 / 2,0**).
- Widget **23,0 / 2,0 / en cours 1,0**.
- Équipe : prévisionnel **1,0**, tuile **23,0 j**, une demande à valider (4 janv. 2027).
- Individuel : Pris **3,00**, Pris prév. **1,00**, solde prév. **20,96**.
- Collectif : Pris **3,00**, Pris prév. **0,00**, solde prév. **21,96**.
