# Ajustements finaux — horaires

Récap de la passe après les briefs [01](./GTA-1906-01-front-schedules.md) à [10](./GTA-1906-10-front-schedules-retrait-integration.md). Accueil et fiche restent sur `/admin/schedules`.

---

## Horaires de nuit

Un horaire dont le début est après la fin (seed `FIX_NU_8H`, 22:00 → 06:00) est accepté à l'enregistrement, en création et en édition. Un seul passage de minuit est valide. Deux heures égales restent refusées. La durée stockée ajoute 24 h quand la fin est avant le début.

Les frises (détail du catalogue, pointages théoriques, plages) gardent un axe 00 h–24 h et coupent la nuit en deux barres. Un horaire de jour garde la fenêtre 6 h–20 h.

Le seed `FIX_NU_8H` a deux plages : fixe 22:00–06:00, présence interdite 06:00–22:00. Les pointages théoriques du seed étaient déjà 22:00 et 06:00.

---

## Saisie jusqu'à 24:00

Les heures de l'onglet Général (pointages théoriques) et les bornes d'une plage passent par `InputTime`. La saisie va jusqu'à `24:00`. L'API reçoit `23:59:59Z`, qui se réaffiche `24:00`. Un `23:59` saisi reste `23:59`.

Une plage `24:00` → `00:00` est refusée : c'est le même instant. Changer de plage ou d'horaire ne recopie plus l'heure sur les voisines.

---

## Historique des paramètres

L'onglet Édition de la popup reprend la ligne de la fiche salarié : valeur, pastille, « Du », « au » en lecture seule, suppression. « au » est la veille de la date d'effet suivante, vide sur la ligne la plus récente. Valider revient à l'affichage. Annuler ne modifie pas l'historique. L'enregistrement reste celui de la fiche. La même popup sert aux cycles.

---

## Enregistrer et quitter

Le troisième bouton de « Quitter sans enregistrer ? » enregistrait puis restait sur la fiche. `remember` clonait le brouillon avec `structuredClone`, qui plante sur les proxies `$state` des plages et des paramètres (`DataCloneError`). Le `goto` n'était jamais lancé. La copie passe par `$state.snapshot`. Catalogue, sélecteur et flèches partent après l'enregistrement.

---

## Pré-remplissage des plages

Le bouton n'est proposé que pour 2 ou 4 pointages théoriques valides. Il pose les plages entre `00:00`, les pointages et `24:00`.

Présence interdite : présence `PNA` (anomalie), absence `AN`. Plage fixe : présence `PN`, absence `AINJ` (anomalie). Pause déjeuner (4 pointages) : absence `DEJ`.

Deux pointages de nuit (début après la fin) : une plage fixe du début à la fin, puis une présence interdite de la fin au début. Liste vide : remplissage immédiat. Liste déjà remplie : confirmation, Annuler conserve les plages. Le changement n'est écrit qu'avec la fiche.

---

## Reset des plages

Sur l'onglet Général, un changement de modalité de gestion ou de mode de définition qui réécrit les pointages, et seulement s'il y a déjà des plages, demande confirmation. Confirmer vide les plages. Annuler remet la modalité, le mode et les pointages. Sans plage, ou si les pointages ne bougent pas (heures théoriques alors que les pointages restent), pas de dialogue. Enregistré avec la fiche.

---

## Supprimer un horaire

Le bouton est dans la barre, sur la fiche et sur le catalogue. Sans ligne choisie, il est grisé. Une ligne ou une fiche affectée le reste : le survol reprend la phrase déjà renvoyée à l'enregistrement (`CRO_SCH_MOD_000000002`), cycle affecté à des ressources et surcharges. La première ligne du catalogue est déjà sélectionnée, le bouton suit cette ligne.

Confirmation, puis suppression. Le serveur refuse encore un horaire affecté. Plages, paramètres, valeurs d'enum et jours de cycle partent avec l'horaire. Surcharges et favoris de planning ne sont pas effacés : un favori qui pointe l'horaire (seed `FIX_AM_8H`, `FIX_PM_8H`, `FIX_NU_8H`) fait échouer la suppression. `/new` n'a pas le bouton.
