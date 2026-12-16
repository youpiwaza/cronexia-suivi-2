# GTA-1903 — Plan de test manuel (prises)

Séance jouée le **mercredi 16/12/2026** sur une base **dev resseedée**. Personne n'avait encore généré ni posé de droit. Enchaînement : génération, demandes, décisions, saisie directe, puis modification, dépassement et repos compensateur.

Les lectures sont remplies. Les écarts à traiter sont dans [GTA-1903-AUDIT-03.1-KO-a-traiter.md](GTA-1903-AUDIT-03.1-KO-a-traiter.md). Le 15/12 avait montré des écarts (solde 24,96, puce RC vide, individuel à zéro, collectif sans droit) : ils ont été revérifiés aux étapes qui les concernent. Le solde 24,96 est la référence **R**.

Le contrat ci-dessous est celui qui a servi à juger chaque lecture.

## Comptes

Mot de passe de tous les comptes : `P!zz@&T@c0$#FTW`. Les comptes ont été enchaînés dans le même navigateur, avec une déconnexion entre chaque personne.

| Login | Qui | Ce qu'il fait dans cette séance |
| --- | --- | --- |
| `super.admin` | Accès large | Lance la première génération. À chaque lecture des CP de Maxime, ouvre le journal des mouvements. |
| `maxime.chevasson` | Collaborateur, matricule **123456A** | Dépose les demandes. Lit l'accueil et **Mes droits & soldes**. |
| `murielle.colbert` | Manager de Maxime | Valide ou refuse les CP. Lit **Droits et soldes de l'équipe**. Ne crée pas de CP. |
| `pierre-olivier.courtois` | Gestionnaire RH | Crée les CP directs sur le planning. Lit **Droits individuels** et **Droits collectifs**. |

Les demandes partent de **Mes demandes**. Le planning d'équipe ne sert pas : le CP y est anonyme.

## Comment lire un écran

Période à coller dans l'en-tête des pages équipe, individuelles et collectives :

`01/06/2026` au `31/05/2027`

Date de calcul = le jour du test. Puce **CP**.

Graphique (page de Maxime, et le même graphique dans la ligne d'équipe dépliée) :

- Un CP direct ou validé, aujourd'hui ou avant, compte une fois dans **Déjà pris**.
- Un CP direct ou validé après aujourd'hui compte une fois dans **Prévisionnel**.
- Une demande **À valider** compte seulement dans **Prévisionnel**, même si sa date est déjà passée.
- **Refusé** ne compte dans aucune des deux barres.
- Un jour posé = un jour dans la barre.

Carte (Solde disponible, Acquis, Pris, En cours), sur la page et sur le widget d'accueil **Mes droits** :

- **Pris** ne compte que les prises dont la date est aujourd'hui ou avant.
- Une prise future reste dans le prévisionnel du graphique.
- Une demande encore **À valider** ne change pas la carte : elle n'est pas encore une prise.

Tableaux RH :

- **Pris** reste le chiffre écrit par la génération. Une nouvelle absence ne le déplace pas.
- Une prise directe ou validée apparaît dans les **Mouvements** dépliés de l'exercice DCP ouvert (montant négatif), y compris si sa date est après aujourd'hui.
- **Pris prév.** est seulement ce qui est encore **À valider**. **Solde prév.** baisse d'autant. Une absence validée, refusée ou directe ne reste pas dans ces deux colonnes.

À chaque lecture des CP de Maxime, `super.admin` confirme sur le journal. Page, ressource **123456A** déjà dans l'adresse :

http://localhost:5173/_dev/test/resource-movement-instances/population/All_Resources/resource/123456A/dateStart/2024-12-01/dateEnd/2029-12-31

Dans le tableau des mouvements :

- Une prise est une ligne **👋 manuel**, à la date de l'absence, avec une quantité dans **Pris sur en cours** ou **Pris sur Acquis**.
- Une ligne **🤖 généré** vient de la génération (en cours, acquis, report, perte). Ce n'est pas une prise.
- Une demande **À valider** ou **Refusée** n'ajoute pas de ligne manuelle.

## Les quatre demandes, puis les deux saisies directes

Une journée chacune, événement **Congés payés**.

| Repère | Date | Posé par | Décision | Où il doit finir |
| --- | --- | --- | --- | --- |
| D1 | jeudi 10/12/2026 | Maxime, demande | Murielle valide | Déjà pris + mouvement |
| D2 | vendredi 11/12/2026 | Maxime, demande | Murielle refuse | Nulle part |
| D3 | lundi 21/12/2026 | Maxime, demande | Murielle valide | Prévisionnel + mouvement |
| D4 | lundi 04/01/2027 | Maxime, demande | Laissée **À valider** | Prévisionnel + Pris prév. |
| P1 | mercredi 09/12/2026 | Pierre-Olivier, direct | — | Déjà pris + mouvement |
| P2 | mercredi 23/12/2026 | Pierre-Olivier, direct | — | Prévisionnel + mouvement |

Les dates passées ont été acceptées (étape 3). Le CP direct du 23/12 (P2) a été allongé au 24/12 puis supprimé à l'étape 9. En fin de séance : 09/12, 10/12 et 21/12 en place, 04/01 toujours à valider, 11/12 refusé, 23/12 et 24/12 absents.

## 1. ✅ Première génération — `super.admin`

Base vierge. Première connexion de la séance.

1. ✅ Se connecter avec `super.admin`. Session déjà ouverte en `super.admin` sur http://localhost:5173.
2. ✅ Menu **Gestionnaire RH → Absences et droits → Génération des droits**.
   Page déjà ouverte : http://localhost:5173/_dev/test/generate-absence-rights (lien rapide **Génération des droits**).
3. ✅ **Droit d'absence** : DCP - Droits CP, déjà sélectionné.
4. ✅ **Version** : **01/06/2025 - Version 1**, déjà proposée.
5. ✅ **Année d'exercice** : **2025 - 2025-2026**. La liste s'ouvrait sur **2027 - 2027-2028**.
6. ✅ Dates en lecture seule : début d'acquisition **01/06/2025**, fin d'acquisition **31/05/2026**, début de prise **01/06/2026**, fin de prise **31/05/2027**. Fin d'effet du droit : **31/12/2030**.
7. ✅ **Population** : `population_AbsRight_DCP___Chevasson` (la liste affiche ce code, pas le libellé « Absences en droits > Maxime et Bob Chevasson, congés payés »). Bob est dans la même population.
8. ✅ Barre d'outils : **Calculer les compteurs**. Boîte confirmée : droit DCP, version Version 1, exercice 2025, population `population_AbsRight_DCP___Chevasson`. Le commutateur **Droits déjà calculés** était déjà actif, et la boîte prévenait que les mouvements générés seraient remplacés.
9. ✅ Page : « Génération terminée avec succès ! ». Le toast « Génération réussie » n'était plus à l'écran au moment de la lecture.

- [x] Génération faite
- **Vu :** mouvements précédemment générés supprimés **0** ; mouvements générés **32** ; population `population_AbsRight_DCP___Chevasson` ; ressources affectées **2** (Maxime et Bob).
- **Résultat :** OK. Première génération réelle de cet exercice pour cette population (rien à remplacer). L'année proposée par défaut était 2027, pas 2025.

## 2. ✅ Référence — `maxime.chevasson`

Les quatre chiffres notés ici sont la référence **R**. Tout le reste s'exprime par rapport à eux.

1. ✅ Se connecter avec `maxime.chevasson`. L'écran propose deux profils : **Manager** (Principal) et **Collaborateur**. Session ouverte en **Collaborateur** (Maxime Chevasson, maxime.chevasson@cronexia.com).
2. ✅ Menu **Mes demandes et soldes → Mes droits & soldes**.
   Page : http://localhost:5173/rights/DCP/dateStart
3. ✅ Puce **CP** dépliée. Carte : Solde disponible **24,96**, Acquis **25,0**, Pris **0,0**, En cours **−0,04**. Période de référence **01/06/2026 – 31/05/2027**.
4. ✅ Graphique **Prises de la période** : **Déjà pris 0,0** et **Prévisionnel 0,0**. L'axe va de juin à mai, avec décembre et janvier, et le repère Aujourd'hui en décembre. Historique : « Aucun résultat trouvé ».
5. ✅ Accueil, widget **Mes droits** (3 droits, au 16/12/2026). Ligne CP : Solde disponible **25,0**, Acquis **25,0**, Pris **0,0**. Pas de ligne **En cours**. Ce n'est pas la carte de la page.
6. ✅ Puce **RC** absente, sur la page et sur le widget. Droits affichés : CP, RTT (solde 19,0), Télétravail (solde 90,0). Même constat que le 15/12.

- [x] R notée
- **R.solde :** 24,96
- **R.acquis :** 25,0
- **R.pris :** 0,0
- **R.en cours :** −0,04
- **RC :** aucune puce
- **Résultat :** OK pour la page (carte, graphique à 0, historique vide). ❌❌❌ KO pour le widget d'accueil : le solde CP y est 25,0, sans l'en cours −0,04.

## 3. ✅ Quatre demandes — `maxime.chevasson`

Toujours `maxime.chevasson`.

1. ✅ Menu **Mes demandes et soldes → Demandes**, onglet **Absences**.
   Page : http://localhost:5173/demands/absences/showAllDates/true
2. ✅ **Nouvelle demande**. Type **Congés payés**, plage **Journée**, début = fin. **Soumettre**. Toast : « Demande d'absence envoyée pour validation ».
3. ✅ Répété pour **10/12/2026**, **11/12/2026**, **21/12/2026**, **04/01/2027**. Les dates passées sont acceptées.
4. ✅ Les quatre lignes sont **À valider**, une journée chacune. Compteurs : Toutes **4**, À valider **4**.

Pour voir les quatre ensemble, élargir la période de l'en-tête à **01/12/2026 au 31/01/2027**. Sur la période de décembre seule, le 04/01 n'apparaît pas, même avec « Inclure les demandes en attente hors période ».

- [x] D1 10/12 À valider — jeu. 10 déc. 2026
- [x] D2 11/12 À valider — ven. 11 déc. 2026
- [x] D3 21/12 À valider — lun. 21 déc. 2026
- [x] D4 04/01 À valider — lun. 4 janv. 2027
- **Vu :** aucun refus de date passée.
- **Résultat :** OK. Les quatre demandes sont à valider.

## 4. ✅ Lecture — quatre demandes en attente

Période d'en-tête, partout où il y en a une : `01/06/2026` au `31/05/2027`. Date de calcul = aujourd'hui (16/12/2026).

Attendu commun : la carte CP est encore **R**. Le graphique porte 4 jours en **Prévisionnel** et 0 en **Déjà pris** (décembre : 10, 11 et 21 ; janvier : le 04/01). **Pris** de la carte n'a pas bougé.

### ✅ Maxime — accueil

Connecté : `maxime.chevasson`, profil **Collaborateur**. Page : Accueil, widget **Mes droits**, au 16/12/2026, ligne CP.

- **Attendu :** mêmes chiffres que R.
- **Vu :** Solde disponible **23,0**, Acquis **25,0**, Pris **2,0**, En cours **1,0**. Le planning montre « CP · Journée » le lun. 21 déc., et un sablier les 10, 11 et 21.
- **Résultat :** ❌❌❌ KO. Le widget compte les deux jours passés encore à valider dans Pris (2,0) et pose En cours à 1,0. Solde 23,0 = 25 − 2. Ce n'est pas R (24,96 / 25,0 / 0,0 / −0,04).

### ✅ Maxime — Mes droits

Connecté : `maxime.chevasson`. Page : **Mes droits & soldes** (`/rights/DCP/dateStart`), puce CP dépliée.

- **Attendu :** carte = R. Prévisionnel décembre = 3, prévisionnel janvier = 1, Déjà pris = 0. L'historique montre les quatre demandes en attente, chacune une seule fois.
- **Vu :** Carte = R : Solde **24,96**, Acquis **25,0**, Pris **0,0**, En cours **−0,04**. Période **01/06/2026 – 31/05/2027**. Graphique : **Déjà pris 0,0**, **Prévisionnel 4,0**, barres **3,0** (décembre) et **1,0** (janvier), axe juin → mai, repère Aujourd'hui en décembre. Synthèse : droit en cours 25,0 / prises 0,0 ; droit acquis 25,0 / 0 ; ancienneté 2,0 / 0 ; fractionnement 1,0 / 0. Historique : « Aucun résultat trouvé ».
- **Résultat :** OK pour la carte et le graphique. ❌❌❌ KO pour l'historique : les quatre demandes à valider n'y figurent pas.

### ✅ Murielle — équipe

Connecté : `murielle.colbert`, profil **Manager**. Page : **Droits et soldes de l'équipe**, population **Region_Bretagne** (défaut), période d'en-tête **01/06/2026 au 31/05/2027**. Ligne 123456A Chevasson Maxime, tuile CP dépliée.

- **Attendu :** le même graphique. **Demandes à valider** liste les quatre jours, badge **À valider**. Déjà pris ne les contient pas.
- **Vu :** Tuile CP **23,0 j** (les autres ressources sont à 25,0). Le libellé de la tuile dit période **01/01/2026 – 31/12/2026**, et l'axe du graphique va de janvier à décembre. **Déjà pris 2,0**, **Prévisionnel 1,0**, une barre **3,0** en décembre. Droit en cours : droits **0,0** / prises **0,0**. Droit acquis : **25,0** / prises **2,0**. Ancienneté 2,0 / 0, fractionnement 1,0 / 0, reliquats reportés 3,0 / 3,0. **Demandes à valider (4)** : jeu. 10 déc., ven. 11 déc., lun. 21 déc. 2026 et lun. 4 janv. 2027, toutes **À valider**.
- **Résultat :** OK pour la liste des quatre demandes. ❌❌❌ KO pour le graphique : les 10/12 et 11/12 (encore à valider) sont dans Déjà pris, le 21/12 seul est en prévisionnel, et le 04/01/2027 sort de l'axe calendaire 2026. La tuile 23,0 reprend le widget, pas la carte R.

### ✅ Pierre-Olivier — individuel

Connecté : `pierre-olivier.courtois`, profil **Gestionnaire RH**. Page : **Suivi des droits → Individuel**, population **Region_Bretagne_IDF**, ressource **123456A**, période **01/06/2026 – 31/05/2027**. Exercice DCP déplié, mouvements ouverts.

- **Attendu :** **Pris** = le snapshot de la génération (le noter, **S.pris**). **Pris prév.** = 4 jours. **Solde prév.** = solde moins 4. Aucune prise au 10/12, 11/12, 21/12 ou 04/01 dans les mouvements. Le 15/12 cette page était à zéro pour Maxime : écrire ce qui s'affiche.
- **S.pris :** 0,00
- **Vu :** Exercice **01/06/2026 – 31/05/2027**. Solde au 16/12/2026 **24,96** jours. Solde prévisionnel **20,96**. Ligne DCP : En cours **24,96**, Acquis **25,00**, Report **0,00**, Pris **0,00**, Pris prév. **4,00**, Solde à date **24,96**, Solde prév. **20,96**. Mouvements : douze « Ajout d'en cours » (+2,08, du 30/06/2025 au 31/05/2026) et un « Transfert en cours vers acquis » le 01/06/2026. Aucune ligne aux 10/12, 11/12, 21/12 ou 04/01.
- **Résultat :** OK. La page n'est plus à zéro. Pris prév. 4 et solde prév. 20,96 (= 24,96 − 4). Les demandes en attente ne créent pas de mouvement.

### ✅ Pierre-Olivier — collectif

Même compte, profil **Gestionnaire RH**. Page : **Suivi des droits → Collectif**, même population et même période. Groupe Maxime Chevasson ouvert, ligne DCP.

- **Attendu :** le sélecteur de droit propose CP. Même **Pris prév.** sur l'exercice ouvert de Maxime. Le 15/12 le sélecteur ne reconnaissait aucun droit.
- **Vu :** Le filtre de droit affiche **DCP**, et la ligne est **DCP · Droits CP**, exercice **01/06/2026 – 31/05/2027**. Droits **49,96**, Pris **0,00**, Perdu / payé —, **Pris prév. 0,00**, **Solde prév. 24,96**. Soldes prévisionnels négatifs : 0.
- **Résultat :** OK pour le sélecteur : DCP / Droits CP est proposé (le vide du 15/12 n'est plus là). ❌❌❌ KO pour Pris prév. : **0,00** ici, **4,00** sur l'individuel. Le solde prév. reste 24,96, les quatre jours en attente ne sont pas déduits.

### ✅ super.admin — journal des mouvements

Connecté : `super.admin` (pas d'écran de choix de profil). Page : http://localhost:5173/_dev/test/resource-movement-instances/population/All_Resources/resource/123456A/dateStart/2024-12-01/dateEnd/2029-12-31

- **Attendu :** aucune ligne **👋 manuel** aux 10/12, 11/12, 21/12 et 04/01. Seulement les lignes **🤖 généré** de l'étape 1.
- **Vu :** 16 lignes, toutes **🤖 généré**. Aucune **👋 manuel**. Aucune date d'effet au 10/12/2026, 11/12/2026, 21/12/2026 ou 04/01/2027. Colonnes Pris sur en cours / Acquis / Report vides, sauf le transfert du 01/06/2026 (Pris sur en cours 24,9996, qui est le transfert génération, pas une prise). Le bloc Soldes au-dessus dit « Aucun solde trouvé pour cette ressource. »
- **Résultat :** OK pour le journal des quatre demandes.

## 5. ✅ Valider, refuser, laisser en attente — `murielle.colbert`

Connecté : `murielle.colbert`, profil **Manager**.

1. ✅ Menu **Valider et suivre → Traiter les demandes**, onglet **Absences**.
   Page : http://localhost:5173/request-management/absences/population/Region_Bretagne/resource/all/dateStart/2026-12-01/dateEnd/2027-01-31/showAllDates/true
   Période élargie au **31/01/2027** pour voir le 04/01. Les quatre lignes de Maxime (123456A) sont là, **À valider**.
2. ✅ Demande du **10/12/2026**. **Valider**, sans commentaire (la fenêtre n'en demande pas). La ligne passe à **Validée**.
3. ✅ Demande du **21/12/2026**. **Valider**, sans commentaire. La ligne passe à **Validée**. Toast vu sur le dialogue suivant : « Demande validée ».
4. ✅ Demande du **11/12/2026**. **Refuser**. Le commentaire est obligatoire. Motif saisi : « Refus de test ». Toast : « Demande refusée ». La ligne passe à **Refusée**.
5. ✅ Le **04/01/2027** n'a pas été ouvert. Il reste **À valider**.

- [x] 10/12 validée — jeu. 10 déc. 2026, **Validée**
- [x] 21/12 validée — lun. 21 déc. 2026, **Validée**
- [x] 11/12 refusée — ven. 11 déc. 2026, **Refusée**
- [x] 04/01 toujours à valider — lun. 4 janv. 2027, **À valider**
- **Vu :** les quatre statuts ci-dessus, sur la même liste, après les trois décisions.

## 6. ✅ Lecture — après les décisions

Date de calcul : 16/12/2026. R = 24,96 / 25,0 / 0,0 / −0,04. S.pris = 0,00.

### ✅ Maxime — accueil et Mes droits

Connecté : `maxime.chevasson`, profil **Collaborateur**. Widget **Mes droits**, puis **Mes droits & soldes** (`/rights/DCP/dateStart`), puce CP.

- **Attendu carte :** Pris = R.pris + 1. Solde disponible = R.solde − 1. Acquis et En cours inchangés.
- **Attendu graphique :** Déjà pris décembre = 1 (le 10/12). Prévisionnel décembre = 1 (le 21/12). Prévisionnel janvier = 1 (le 04/01). Le 11/12 est absent. Chaque jour n'apparaît qu'une fois.
- **Vu :** Widget CP : Solde **24,0**, Acquis **25,0**, Pris **1,0**, En cours **1,0**. Le calendrier marque un coche le 10, une croix le 11, un coche le 21. Carte : Solde **22,96**, Acquis **25,0**, Pris **2,0**, En cours **−0,04**. Graphique : **Déjà pris 1,0**, **Prévisionnel 2,0**. Barre décembre **2,0** (1 déjà pris + 1 prévisionnel), barre janvier **1,0** (prévisionnel seul), axe juin → mai. Historique : 10/12 et 21/12, « Prise d'acquis », 1,0 jour, **Validée**, chacun une fois. Pas le 11/12. Pas le 04/01.
- **Résultat :** OK pour le graphique (1 déjà pris en décembre, 1 prévisionnel en décembre, 1 prévisionnel en janvier, le 11/12 absent). ❌❌❌ KO pour la carte : Pris **2,0** et solde **22,96**, le 21/12 validé mais futur est compté dans Pris. Attendu : Pris **1,0**, solde **23,96**. ❌❌❌ KO pour le widget : Pris 1,0 colle à l'attendu, le solde 24,0 et l'en cours 1,0 non, et il ne reprend pas la carte. L'historique liste les deux jours validés, pas la demande du 04/01 encore à valider.

### ✅ Murielle — équipe

Connecté : `murielle.colbert`, profil **Manager**. Page équipe, population **Region_Bretagne**, période **01/06/2026 – 31/05/2027**, tuile CP de Chevasson dépliée.

- **Attendu :** le même partage déjà pris / prévisionnel. **Demandes à valider** ne liste plus que le 04/01.
- **Vu :** Tuile CP **24,0 j**, libellé de période **01/01/2026 – 31/12/2026**. **Déjà pris 1,0**, **Prévisionnel 1,0**, barre **2,0** en décembre, axe janvier → décembre. Droit acquis : prises **1,0**. **Demandes à valider (1)** : lun. 4 janv. 2027, **À valider**.
- **Résultat :** OK pour la liste : seul le 04/01 reste à valider. ❌❌❌ KO pour le graphique : le prévisionnel de janvier n'y est pas, l'axe est l'année civile 2026. La tuile 24,0 ne reprend ni la carte (22,96) ni le solde attendu (23,96).

### ✅ Pierre-Olivier — individuel et collectif

Connecté : `pierre-olivier.courtois`, profil **Gestionnaire RH**. Population **Region_Bretagne_IDF**, ressource **123456A**, période **01/06/2026 – 31/05/2027**, droit DCP.

- **Attendu :** **Pris** toujours égal à **S.pris**. **Pris prév.** = 1 jour (le 04/01). **Solde prév.** remonté d'autant. Mouvements : une prise au 10/12 et une au 21/12. Pas de prise au 11/12 ni au 04/01. Le collectif montre le même **Pris prév.**
- **Vu :** Individuel, ligne DCP : Pris **2,00**, Pris prév. **1,00**, Solde à date **22,96**, Solde prév. **21,96**. Mouvements : **10/12/2026** et **21/12/2026**, « Prise d'acquis », **−1,00**. Aucune ligne au 11/12 ni au 04/01. Collectif, même exercice : Droits **49,96**, Pris **2,00**, Pris prév. **0,00**, Solde prév. **22,96**.
- **Résultat :** OK pour les deux mouvements (10/12 et 21/12) et pour l'absence du 11/12 et du 04/01. OK pour le Pris prév. individuel à 1. ❌❌❌ KO pour Pris : **2,00** au lieu de **S.pris 0,00**, le solde prév. tombe à **21,96** au lieu de remonter vers **23,96**. ❌❌❌ KO pour le collectif : Pris prév. reste **0,00**, pas le 1,00 de l'individuel.

### ✅ super.admin — journal des mouvements

Connecté : `super.admin`. Même page de journal.

- **Attendu :** une ligne **👋 manuel** au 10/12 et une au 21/12. Aucune au 11/12 ni au 04/01.
- **Vu :** 18 lignes : 16 **🤖 généré** et 2 **👋 manuel**. **10/12/2026** et **21/12/2026**, Pris sur Acquis **1**. Aucune ligne au 11/12/2026 ni au 04/01/2027.
- **Résultat :** OK.

## 7. ✅ Deux CP directs — `pierre-olivier.courtois`

Toujours `pierre-olivier.courtois`, profil **Gestionnaire RH**. Murielle ne fait pas cette étape.

1. ✅ Menu **Plannings → Planning collectif**.
   Page : http://localhost:5173/collective-schedule/population/Region_Bretagne_IDF/resource/123456A/dateStart/2026-12-07/dateEnd/2026-12-13
2. ✅ En-tête : population **Region_Bretagne_IDF**, ressource **123456A** Chevasson Maxime. Semaine du **07/12 au 13/12/2026**.
3. ✅ Clic sur la cellule du **09/12**. **Créer un événement**. Événement **CP · Congés payés**, plage **Journée**, du **09/12/2026** au **09/12/2026**. Toast : « Événement créé ».
4. ✅ Semaine du **21/12 au 27/12/2026**. Même geste sur le **23/12**, journée, du 23 au 23. Toast : « Événement créé ».
5. ✅ Le planning affiche les deux CP directs (09/12 et 23/12), journée entière. Les demandes validées y sont aussi : **10/12** et **21/12**.

- [x] P1 09/12 créé — CP journée, pastille éditable
- [x] P2 23/12 créé — CP journée, pastille éditable
- **Vu :** le **11/12** refusé est encore une pastille **CP**. Le clic ouvre « Demande de Congés payés », statut **Refusée**, motif « Refus de test ». Le **04/01/2027** est aussi une pastille **CP**. Le clic ouvre la demande, statut **À valider**. Le 24/12 est un jour ouvré (horaire VAR_7H), pas un jour chômé.
- **Résultat :** OK pour les deux créations et pour les deux demandes validées. ❌❌❌ KO pour le refus et pour la demande en attente : les deux sont dessinés comme un CP.

## 8. ✅ Lecture finale du parcours

Cinq surfaces. Date de calcul : 16/12/2026. Attendu :

- Carte : Pris = R.pris + 2 (le 09/12 et le 10/12) = **2,0**. Solde = R.solde − 2 = **22,96**. Acquis et En cours inchangés.
- Graphique : **Déjà pris** = 2 (09/12, 10/12). **Prévisionnel** = 3 (21/12, 23/12, 04/01). Le 11/12 est absent.
- Équipe : le même graphique. **Demandes à valider** = seulement le 04/01.
- RH : **Pris** = **S.pris** (0,00). **Pris prév.** = 1. Mouvements = 09/12, 10/12, 21/12, 23/12. Pas le 11/12, pas le 04/01.
- Widget d'accueil : la ligne CP reprend la carte.

### ✅ Maxime — accueil

Connecté : `maxime.chevasson`, profil **Collaborateur**. Widget **Mes droits**, ligne CP.

- **Vu :** Solde **23,0**, Acquis **25,0**, Pris **2,0**, En cours **2,0**.
- **Résultat :** ❌❌❌ KO. Le pris 2,0 colle à l'attendu. Le solde 23,0 et l'en cours 2,0 ne reprennent ni la carte (20,96 / 4,0 / −0,04) ni l'attendu (22,96 / 2,0 / −0,04).

### ✅ Maxime — Mes droits

Même compte. **Mes droits & soldes** (`/rights/DCP/dateStart`), puce CP.

- **Vu :** Carte : Solde **20,96**, Acquis **25,0**, Pris **4,0**, En cours **−0,04**. Graphique : **Déjà pris 2,0**, **Prévisionnel 3,0**. Barre décembre **4,0** (2 déjà pris + 2 prévisionnel), barre janvier **1,0**, axe juin → mai. Historique : 09/12, 10/12, 21/12 et 23/12, « Prise d'acquis », 1,0 jour, **Validée**, chacun une fois. Pas le 11/12. Pas le 04/01.
- **Résultat :** OK pour le graphique. ❌❌❌ KO pour la carte : Pris **4,0** et solde **20,96**. Le 21/12 et le 23/12, postérieurs au 16/12, sont comptés dans Pris. Attendu : Pris **2,0**, solde **22,96**. L'historique ne liste toujours pas le 04/01 à valider.

### ✅ Murielle — équipe

Connecté : `murielle.colbert`, profil **Manager**. Page équipe, population **Region_Bretagne**, période **01/06/2026 – 31/05/2027**, tuile CP de Chevasson.

- **Vu :** Tuile **23,0 j**, libellé **01/01/2026 – 31/12/2026**. **Déjà pris 2,0**, **Prévisionnel 2,0**, barre **4,0** en décembre, axe janvier → décembre. Droit acquis : prises **2,0**. **Demandes à valider (1)** : lun. 4 janv. 2027, **À valider**.
- **Résultat :** OK pour la liste, seul le 04/01 reste à valider. ❌❌❌ KO pour le graphique : le prévisionnel de janvier n'y est pas (2 au lieu de 3). La tuile 23,0 ne reprend ni la carte ni le solde attendu.

### ✅ Pierre-Olivier — individuel

Connecté : `pierre-olivier.courtois`, profil **Gestionnaire RH**. Individuel, population **Region_Bretagne_IDF**, ressource **123456A**, exercice DCP 01/06/2026 – 31/05/2027.

- **Vu :** Pris **4,00**, Pris prév. **1,00**, solde au 16/12 **20,96**, solde prév. **19,96**. Mouvements : **09/12**, **10/12**, **21/12** et **23/12**, « Prise d'acquis », **−1,00**. Rien au 11/12 ni au 04/01.
- **Résultat :** OK pour les quatre mouvements et pour le Pris prév. à 1. ❌❌❌ KO pour Pris : **4,00** au lieu de **S.pris 0,00**. Le solde prév. tombe à 19,96.

### ✅ Pierre-Olivier — collectif

Même compte, même population et même période. Ligne DCP de Maxime.

- **Vu :** Droits **49,96**, Pris **4,00**, Pris prév. **0,00**, Solde prév. **20,96**.
- **Résultat :** ❌❌❌ KO. Le Pris prév. reste **0,00**, pas le **1,00** de l'individuel. Pris **4,00** a aussi quitté le snapshot.

### ✅ super.admin — journal des mouvements

Connecté : `super.admin`. Même page de journal.

- **Attendu :** une ligne **👋 manuel** au 09/12, au 10/12, au 21/12 et au 23/12. Aucune au 11/12 ni au 04/01.
- **Vu :** 20 lignes : 16 **🤖 généré** et 4 **👋 manuel**. **09/12**, **10/12**, **21/12** et **23/12/2026**, Pris sur Acquis **1**. Aucune ligne au 11/12 ni au 04/01.
- **Résultat :** OK.

## 9. ✅ Modifier, puis supprimer — `pierre-olivier.courtois`

On touche seulement le CP direct du **23/12**. Les autres restent. Le 24/12 est un jour ouvré (horaire VAR_7H), pas un jour chômé.

1. ✅ Planning collectif, semaine du **21/12 au 27/12/2026**, ressource **123456A**. Clic sur la pastille CP du **23/12**. **Modifier l'événement**. Fin portée au **24/12/2026**, plage **Journée** aux deux bouts. Toast : « Événement modifié ». La pastille couvre le 23 et le 24 (quatre demi-journées). Le CP du 21/12 est inchangé.
2. ✅ Lecture rapide.
   - **Attendu :** Prévisionnel + 1 pour ce second jour. Déjà pris toujours 2. Carte Pris toujours R.pris + 2 (les deux jours sont après aujourd'hui). Journal individuel : la ligne du 23/12 est remplacée par les deux jours. L'ancienne quantité a disparu.
   - **Vu :** Carte CP de Maxime : solde **19,96**, acquis **25,0**, pris **5,0**, en cours **−0,04**. Graphique : **Déjà pris 2,0**, **Prévisionnel 4,0**. Barre décembre **5,0**, barre janvier **1,0**. Historique : 09/12, 10/12, 21/12, 23/12 et 24/12, chacun **Validée**, 1,0 jour. Individuel : Pris **5,00**, solde **19,96**, solde prév. **18,96**, Pris prév. **1,00**. Mouvements **−1,00** aux 09/12, 10/12, 21/12, 23/12 et 24/12. Plus de ligne unique au 23/12.
   - **Résultat :** OK pour le graphique (prévisionnel passé de 3 à 4, déjà pris reste 2) et pour le remplacement de la ligne par deux jours. KO pour la carte : Pris passe de 4,0 à **5,0** et le solde de 20,96 à **19,96**. Le 24/12, futur, est compté dans Pris. Attendu : Pris reste **2,0**, solde **22,96**.
   - **Journal `super.admin` :** les lignes **👋 manuel** du 23/12 sont devenues deux jours (23/12 et 24/12). Les lignes du 09/12, du 10/12 et du 21/12 sont inchangées.
   - **Vu :** 21 lignes : 16 **🤖 généré** et 5 **👋 manuel**. **24/12**, **23/12**, **21/12**, **10/12** et **09/12**, Pris sur Acquis **1** chacune.
   - **Résultat :** OK.
3. ✅ **Supprimer** dans la fenêtre de modification. Toast : « Événement supprimé ».
4. ✅ Relecture.
   - **Attendu :** le 23/12 et le jour ajouté ont disparu du planning, du prévisionnel et des mouvements. Déjà pris toujours 2 (09/12 et 10/12). Prévisionnel = 21/12 + 04/01. Carte inchangée par rapport à l'étape 8. Le 04/01 est toujours la seule demande à valider.
   - **Vu :** Planning : plus de pastille CP le 23 ni le 24. Reste le CP du 21/12. Carte : solde **21,96**, acquis **25,0**, pris **3,0**, en cours **−0,04**. Graphique : **Déjà pris 2,0**, **Prévisionnel 2,0**. Barre décembre **3,0**, barre janvier **1,0**. Historique : 09/12, 10/12 et 21/12 seulement. Individuel : Pris **3,00**, solde **21,96**, solde prév. **20,96**, Pris prév. **1,00**. Mouvements **−1,00** aux 09/12, 10/12 et 21/12. Rien au 23/12 ni au 24/12.
   - **Résultat :** OK pour le planning, le graphique (déjà pris 2, prévisionnel 2, janvier encore 1) et les mouvements. KO pour la carte : elle ne revient pas à l'étape 8 (solde **20,96**, pris **4,0**). Pris tombe à **3,0** et le solde monte à **21,96**, le jour futur supprimé sort de Pris.
   - **Journal `super.admin` :** plus de ligne **👋 manuel** au 23/12 ni au jour ajouté. Restent le 09/12, le 10/12 et le 21/12.
   - **Vu :** 19 lignes : 16 **🤖 généré** et 3 **👋 manuel**. **21/12**, **10/12** et **09/12**, Pris sur Acquis **1**. Rien au 23/12 ni au 24/12.
   - **Résultat :** OK.

## 10. ✅ Dépassement de solde — `pierre-olivier.courtois`

Relire le solde CP de Maxime (carte, après l'étape 9).

1. ✅ Carte CP de Maxime, avant la saisie : solde **21,96**, acquis **25,0**, pris **3,0**, en cours **−0,04**. Identique à la fin de l'étape 9.
2. ✅ Planning collectif, `pierre-olivier.courtois`, profil **Gestionnaire RH**, semaine du **01/03/2027 au 07/03/2027**, ressource **123456A**. Création **Congés payés**, début **01/03/2027**, fin **30/04/2027**, plage **Journée** aux deux bouts. La semaine n'avait aucune pastille CP.
3. ✅ **Attendu :** toast `Solde de droit insuffisant : … j demandés, … j non couverts.` (code `CRO_AR_000000025`). La cellule reste vide. Carte, graphique et journal identiques à la fin de l'étape 9.
   - **Vu :** pas de toast, pas de code. Fenêtre **Avertissement** : « Solde de congés payés insuffisant : il reste 24 j, la demande le porterait à -21 j. » Boutons **Annuler** et **Confirmer quand même**. **Annuler** cliqué : la fenêtre de création se ferme, aucune pastille CP sur la semaine du 01/03. Carte ensuite : solde **21,96**, acquis **25,0**, pris **3,0**, en cours **−0,04**. Graphique : **Déjà pris 2,0**, **Prévisionnel 2,0**. Barres **3,0** et **1,0**.
   - **Résultat :** KO sur le refus. L'appli propose de confirmer quand même, au lieu du toast bloquant `CRO_AR_000000025`. Le texte cite **24 j** restants, pas le solde carte **21,96**. OK pour la cellule vide, la carte et le graphique, parce que l'avertissement a été annulé.
4. ✅ **Journal `super.admin` :** les mêmes trois lignes **👋 manuel** qu'à la fin de l'étape 9 (09/12, 10/12, 21/12). Aucune ligne nouvelle en mars ou avril 2027.
   - **Vu :** 19 lignes : 16 **🤖 généré** et 3 **👋 manuel**. **21/12**, **10/12** et **09/12**, Pris sur Acquis **1**. Aucune prise en mars ou avril 2027.
   - **Résultat :** OK.

## 11. ✅ Repos compensateur — `pierre-olivier.courtois`, puis Maxime et Murielle

Piste à part. Les chiffres CP de l'étape 9 ne doivent pas changer.

1. ✅ Pierre-Olivier, profil **Gestionnaire RH**, planning collectif, semaine du **07/12 au 13/12/2026**, ressource **123456A**. Événement **Repos compensateur** (saisie **Heures**), le mardi **08/12/2026**, **09:00–10:00**.
2. ✅ Le solde RC noté à l'étape 2 est 0 (aucune puce). Branche refus.
   - **Attendu :** toast `Solde de droit insuffisant : … min demandées, … min non couvertes.` (`CRO_AR_000000026`). Rien sur la grille. La puce RC de Maxime reste comme à l'étape 2. S'arrêter là.
   - **Vu :** toast « Solde de droit insuffisant : 60 min demandées, 60 min non couvertes. » Pas de fenêtre **Confirmer quand même**. Le mardi 08 reste vide (horaire VAR_7H seulement). Les pastilles CP du 09, du 10 et du 11 sont inchangées. Chez Maxime, accueil : **3 droits** (CP, RTT, Télétravail). **Mes droits** : toujours CP, RTT et Télétravail, pas de puce RC. Carte CP inchangée : solde **21,96**, acquis **25,0**, pris **3,0**, en cours **−0,04**.
   - **Résultat :** OK. Arrêt ici, la suite (création, demande, validation) ne s'applique pas.
3. Non joué : le solde RC est 0, la branche création / demande / validation ne s'applique pas.

- **Solde RC de départ :** aucune puce (étape 2)
- **Résultat :** OK. Refus 60 min / 60 min, grille vide, puce RC toujours absente, carte CP inchangée.

## 12. ✅ Dernier coup d'œil

CP encore en place après les étapes 9 et 10 : directs et validés du 09/12 et du 10/12, validé du 21/12, demande du 04/01, refus du 11/12 absent.

- [x] Maxime, accueil et Mes droits : Déjà pris = 2, Prévisionnel = 2 (21/12 et 04/01), carte Pris = R.pris + 2.
  - **Vu :** Mes droits, carte solde **21,96**, acquis **25,0**, pris **3,0**, en cours **−0,04**. Graphique **Déjà pris 2,0**, **Prévisionnel 2,0**, barre décembre **3,0**, barre janvier **1,0**. Historique : 21/12, 10/12 et 09/12, Validée, 1,0 jour. Pas le 04/01. Accueil, widget CP : solde **23,0**, acquis **25,0**, pris **2,0**, en cours **1,0**. Trois droits, pas de RC.
  - **Résultat :** OK pour le graphique (2 et 2, janvier encore 1). KO pour la carte : Pris **3,0** au lieu de **R.pris + 2 = 2,0**, solde **21,96** au lieu de **22,96**. KO pour le widget : ce n'est pas la carte, et il n'affiche pas Déjà pris / Prévisionnel.
- [x] Murielle, équipe : le même partage. Une seule demande à valider, le 04/01.
  - **Vu :** `murielle.colbert`, profil Manager, Region_Bretagne, exercice 01/06/2026 – 31/05/2027. Tuile Maxime **23,0 j**, période affichée **01/01/2026 – 31/12/2026**. Déjà pris **2,0**, prévisionnel **1,0**, barre **3,0** en décembre, axe janvier–décembre. Demandes à valider **(1)** : lun. 4 janv. 2027.
  - **Résultat :** OK pour la liste (seulement le 04/01) et pour Déjà pris à 2. KO pour le prévisionnel : **1,0** au lieu de **2**. Le 04/01/2027 sort de l'axe calendaire 2026. La tuile reste à **23,0**, pas la carte.
- [x] Pierre-Olivier, individuel et collectif : mouvements 09/12, 10/12 et 21/12. Pris prév. = 1. Pris = S.pris.
  - **Vu individuel :** Pris **3,00**, Pris prév. **1,00**, solde **21,96**, solde prév. **20,96**. Mouvements **−1,00** aux 09/12, 10/12 et 21/12. Rien au 11/12, au 04/01, au 23/12, ni au 08/12. DRC **00:00**.
  - **Vu collectif :** 1 ressource. Droits **49,96**, Pris **3,00**, Pris prév. **0,00**, Solde prév. **21,96**.
  - **Résultat :** OK pour les trois mouvements et pour le Pris prév. individuel à 1. KO pour Pris : **3,00** au lieu de **S.pris 0,00**, des deux côtés. KO pour le collectif : Pris prév. **0,00**, pas le **1,00** de l'individuel.
- [x] `super.admin`, journal : lignes **👋 manuel** au 09/12, au 10/12 et au 21/12. Aucune au 11/12, au 04/01, au 23/12, ni sur le repos compensateur s'il a été refusé.
  - **Vu :** 19 lignes : 16 **🤖 généré** et 3 **👋 manuel**. **21/12**, **10/12** et **09/12**, Pris sur Acquis **1**. Rien au 11/12, au 04/01, au 23/12, au 24/12, ni au 08/12.
  - **Résultat :** OK.
- [x] Les chiffres CP n'ont pas bougé pendant le repos compensateur.
  - **Vu :** carte toujours **21,96 / 25,0 / 3,0 / −0,04**, journal toujours les trois lignes manuelles. Identique à la fin des étapes 9 et 10.
  - **Résultat :** OK. Le refus RC n'a rien déplacé. Les écarts de carte et de Pris RH sont ceux d'avant l'étape 11.

## Hors séance

À ne pas traiter comme un échec de ce passage :

- **Télécharger le récapitulatif**, les exports RH, la case **Détail des prises**, la modale de contrôle des droits du planning.
- **Voir toutes mes prises**, côté collaborateur, reste désactivé.
- Le prévisionnel RH ne compte que les jours **À valider** inclus dans la période d'en-tête. Élargir la période avant de traiter un pending manquant comme un bug.
- Un exercice clos affiche **Solde prév.** à 0.
