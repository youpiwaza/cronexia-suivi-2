# GTA-1903 — Parcours complet en vue de tester les droits

Depuis un jeu de seeds reset

## Création d'un event

Log in en administrateur `alphonse.eldrich`

Aller sur `/admin/events`

Toolbar > créer :

- Code, labels: CP_TEST
- Type: Absence
- Onglet saisie et valorisation
  - Journée : oui
  - Demi-journées : oui
  - Laisser le reste par défaut
    - Jours ouvrés

⬆️ Nouvel onglet : Mêmes droits que CP, en particulier Collab:

- Collab
  - Visible pour soi oui
  - Visible pour les autres oui
  - Saisie via uhne demande oui
- Gestionnaire RH, admin, super.admin
  - Voir tous oui
  - Saisie directe oui

Toolbar > Sauvegarder

## Création d'un droit

Aller sur `/admin/right/code/`

Toolbar > créer :

- Onglet Identification
  - Code, labels: DCP_TEST
  - Evénement associé : CP_TEST
- Onglet Gestion & acquisition
  - Mode de gestion, unité : Jours
  - Périodicité d'acquisition: 1 mois
  - Valeur d'acquisition: Constant, 2,0833
  - Solde minimum: 0
  - Report: Oui
    - 3 mois
    - Plafind : Constante, 5
    - Report automatique: oui
- Onglet populations
  - Par défaut : tout le monde
- Onglet Exercice et dates
  - Géré par un exercice : Oui
    - Date début d'acquisition
      - Mois relatif
      - 1 juin N - 1
    - Date fin d'acquisition
      - Mois relatif
      - 31 mai N
    - Date début de prise
      - Mois relatif
      - 1 juin N
    - Date fin de prise
      - Mois relatif
      - 31 mai N + 1
  - Politique de prise par anticipation
    - Droits cumulés à ce jour
- Onglet Compteurs & ajustements manuels
  - Laisser par défaut
- Onglet paramètres avancés
  - Laisser par défaut

Toolbar > Sauvegarder

## Priorisation des droits / Législation des droits

Aller sur `/admin/legislation`

Aucune manipulation à effectuer

Il devrait y avoir 2 priorités :

- DCP_TEST sur Exercice N - 1
- DCP_TEST sur Exercice N

## Création d'un exercice

Aller sur `/admin/exercise-numbers/right/DCP_TEST`

Toolbar > créer :

- Nouvel exercice
  - 2025
  - Laisser par défaut (statut a venir)
- Nouvel exercice
  - 2026
  - Laisser par défaut (statut a venir)
- Nouvel exercice
  - 2027
  - Laisser par défaut (statut a venir)

## Ouverture/Génération des droits

Rester sur `/admin/exercise-numbers/right/DCP_TEST`

Tableau > ligne 2025 > Ouvrir les droits > par défaut
Tableau > ligne 2026 > Ouvrir les droits > par défaut
Tableau > ligne 2027 > Ouvrir les droits > par défaut

Bouton Valider

(Si ok ~ 550 créés)

## Création d'un Workflow avec l'Event

Aller sur `/admin/workflow/manage`

Toolbar > créer :

- Onglet général
  - Identification
    - Type de workflow : événement en jours
    - Code, labels: WORKFLOW_EVENT_CP_TEST
    - Actif : Oui
  - Demande
    - Evénement demandé :  CP_TEST
  - Pièces jointes : aucune
- Onglet Niveaux de validation (garder par défaut)
  - 1 niveau > Manager, reste en attente
- Onglet population
  - Tout le monde

Toolbar > Sauvegarder

## WF affecté dans organize

Aller sur `/admin/workflow/organize`

Glisser WORKFLOW_EVENT_CP_TEST dans onglet "Absences"

Toolbar > Sauvegarder

## maxime.chevasson prend un CP_TEST > décompté ?

Log in en collbarateur `maxime.chevasson`

✅🐛Bug: La novuelle demande n'apparait pas dans les listes

- Collab > demande > absence
- Widget home

- ✅ Il manque des droits au profil collaborateur afin de le voir -_-
  - ✅ /admin/events > nouvel onglet rajouté
- ✅ Gaffe au [ticket de ferhat](https://cronexia.atlassian.net/jira/browse/GTA-1953) également "🤵‍♂️ Administration > Choix des types de demandes affichées par page"
              - ✅ Good si ajouté dans onglet "Absences"

BREF

`maxime.chevasson` > Semaine prochaine > Nouvelle demande 5 jours de CP_TEST

Pas d'affichage dans la popup de demande, les cartes doivent être en dur pour les CP/RTT/TT...

## Manager > validation

Log in en collbarateur `murielle.colbert`

Page de [validation des demandes](http://localhost:5174/request-management/)

Valider la demande de Maxime

✅🐛Bug: "Erreur lors de la validation"

- ✅ Pas de création auto de la consomation des droits pour l'année N - 1 lors de la création du droit > C'est corrigé
- ✅ Erreur rendue plus compréhensible

## Vérifications de visu

Log in en administrateur `super.admin`

Attention a bien passer le filtre de période en `01/12/2024 au 31/12/2029`

- [Collab > mes droits & soldes](http://localhost:5173/rights)
  - 📌❌ Les droits sont fixés en dur
- //
- RH > [droits indidviduels > max](http://localhost:5173/rights/individual/population/All_Resources/resource/123456A/dateStart/2024-12-01/dateEnd/2029-12-31)
- RH > [droits collectifs](http://localhost:5173/rights/collective/population/All_Resources/resource/all/dateStart/2024-12-01/dateEnd/2029-12-31)
  - 📌❌ aucun droit reconnu dans la liste
- //
- admin
  - [Gestion des exercices](http://localhost:5173/admin/exercise-numbers/right/DCP_TEST)
    - ✅📌 Max > les droits ont été correctement décomptés sur 2026
  - [Instances de mouvements par resources](http://localhost:5173/_dev/test/resource-movement-instances/population/All_Resources/resource/123456A/dateStart/2024-12-01/dateEnd/2029-12-31)
  - ✅📌 Max > les droits ont été correctement décomptés sur 2026
