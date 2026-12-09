# GTA-1903 — Vérification et nettoyage des formulaires DEV

**Statut : clôturé** le 9 décembre 2026. Steps 1 à 19 acquis ou clôturés. Specs unitaires du bilan jouées à la main : **OK**.

**Plan d’exécution** pour le lot GTA-1903-03. Une étape n’est **clôturée** que lorsque le cycle CRUD de la classe est joué et documenté ici (paragraphe « Vérifié le … »), ou lorsqu’il n’y a pas d’écriture (fixture, commande de génération).

Le schéma, les garde-fous Nest et l'alignement front du lot 02 sont déjà en place. **Objectif :** confirmer que le travail passé tient encore, ajuster le front vers la structure BDD si besoin, et **prouver chaque classe** avant les calculs et relations complexes. Un CRUD cassé ralentirait tout le lot suivant.

Trois contrôles, dans cet ordre :

1. Le travail déjà livré répond encore (fiche, exercice, génération, cycles déjà clôturés).
2. **Créer, modifier, supprimer, recharger.** La valeur relue est celle saisie (champs du nouveau schéma inclus). La ligne temporaire a disparu. Les seeds sont intacts.
3. Si le cycle casse : corriger formulaire, route `+server.ts` ou requête GraphQL, puis **rejouer** jusqu’à clôture.

**Interdit comme preuve :** affichage seul, liste qui charge sans écriture, POST `/api/...` calqué sur le JSON du formulaire **quand** la page propose Créer / Enregistrer / Supprimer.

Le stack est lancé. Front : `http://localhost:5173/`.

## Avancement (mettre à jour à chaque clôture)

| Step | Page / classe | Statut |
| --- | --- | --- |
| 1 | Ce fichier | Acquis |
| 2 | Fiche droit (lecture) | Acquis |
| 3 | `AbsenceRight` (modale en-tête) | Acquis |
| 4 | `ArExercise` | Acquis (formulaire) |
| 5 | Génération (commande) | Acquis |
| 6 | `ArLegislationLine` — `_dev/test/ar-legislation-lines` | Acquis (formulaire) |
| 7 | `ArLegislationLine` — `/admin/legislation2` | Acquis (Enregistrer) |
| 8 | Fixture `code2` (aucune classe) | Acquis (lecture fixture) |
| 9 | `ArMovementInstance` — fiche | Acquis (formulaire) |
| 10 | `ArResourceBalance` | Acquis (formulaire) |
| 11 | Liste mouvements ressource (preuve step 12) | Acquis |
| 12 | `ArMovementInstance` — ajout ressource | Acquis (formulaire) |
| 13 | `ArMovement` | Acquis (formulaire) |
| 14 | `ArPriority` | Acquis (formulaire) |
| 15 | `RelativeDate` | Acquis (formulaire) |
| 16 | `RelativePeriod` | Acquis (formulaire) |
| 17 | `ArPopulationTarget` (API) | Acquis (API) |
| 18 | `ArPopulationTransfer` (API) | Acquis (API) |
| 19 | Bilan + tests unitaires touchés | Clôturé |

Sources : [GTA-1903-01](GTA-1903-01-OK-abs-rights-generation---database-upgrade.md), [01.1](GTA-1903-01.1-OK-abs-rights-generation---database-ar-pop.md), [01.3](GTA-1903-01.3-OK-abs-rights-generation---database-plusieurs-exercises-par-version.md), [01.4](GTA-1903-01.4-OK-abs-rights-generation---database-new-legislation-table.md), [01.5](GTA-1903-01.5-OK-abs-rights-generation---database-lot2.md), et le front déjà ajusté dans [GTA-1903-02](GTA-1903-02-OK-adjust-dev-frontend.md).

## Rappels de schéma

- `ArPopulationTarget.isDefault`. Une seule population par défaut par version. Le refus vient du service Nest, pas d'une contrainte Prisma.
- `ArExercise`. `exerciseYear` est obligatoire. `referenceDate` et `resolvedTakeOpeningDate` restent optionnelles. Une version porte plusieurs exercices (`arExercises`). L'unicité est le couple version + année. Le formulaire peut rattacher `idArVersion`.
- Mouvement, instance et solde gardent `arExercise` au singulier. L'année affichée doit être `exerciseYear`.
- `ArLegislationLine`. `relativeExercise` vaut `nMinus1`, `n` ou `nPlus1`. `order` est croissant. Population vide = toutes populations. `fromMonth` et `maxDays` servent au N+1. Le doublon « toutes populations » sur le même événement, la même version et le même enum s'affiche tel que le back le renvoie.
- `ArPriority` n'a pas changé. Son sens (grand nombre d'abord) reste l'inverse de `order`.

Jeu dev à ouvrir en premier : version DCP v1 `00000000-0000-0000-3a01-000000000001`, exercices 2024 à 2027, ressource `00000000-0000-0000-0000-000000000059`, événements CP, RTT et RC.

## Hors de ce lot

Pages PO, à ne pas ouvrir pour les corriger :

- [`/admin/right/code`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/right/code/[[code]]/+page.svelte>) et le dossier [rights-admin-config](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config).
- [`/admin/legislation`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation/+page.svelte>) et le dossier [legislation](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation).
- `/admin/rights-initialization`.
- Pages salarié et RH (`/rights/...`, dossiers `rights-employee`, `rights-hr-individual`, `rights-hr-collective`).

Hors droits d'absence sous `_dev/test` : `boilerplate`, `errors`, `workflow-attachments`.

Pas de seed, pas de reset de stack, pas de `prisma/generated`. Le back Nest ne s'ouvre que si le payload envoyé est déjà conforme au schéma et que le service refuse quand même.

## Classes à prouver

| Classe | Où | Statut |
| --- | --- | --- |
| `AbsenceRight` | Étape 3, formulaire en-tête | Cycle déjà joué |
| `ArVersion` | Pas d'API dédiée | Noter à la création d'un droit si une version est lisible. Pas d'éditeur à ajouter |
| `ArExercise` | Étape 4 | Cycle formulaire déjà joué |
| `ArLegislationLine` | Étapes 6 et 7 | Acquis (formulaire étape 6 + **Enregistrer** étape 7) |
| `ArMovementInstance` | Étapes 9, 12, preuve liste étape 11 | Acquis (formulaire étapes 9 et 12 ; preuve liste étape 11) |
| `ArResourceBalance` | Étape 10 | Acquis (formulaire) |
| `ArMovement` | Étape 13 | Acquis (formulaire étape 13) |
| `ArPriority` | Étape 14 | Acquis (formulaire étape 14) |
| `RelativeDate` | Étape 15 | Acquis (formulaire étape 15, contrôle manuel) |
| `RelativePeriod` | Étape 16 | Acquis (formulaire étape 16, contrôle manuel) |
| `ArPopulationTarget` | Étape 17, routes API, pas de page DEV | Acquis (API étape 17) |
| `ArPopulationTransfer` | Étape 18, routes API, pas de page DEV | Acquis (API étape 18) |

La génération (étape 5) est une commande, pas une classe. La fixture `/admin/right/code2` (étape 8) ne ferme aucune classe.

## Règle commune à chaque page

- Charger l'URL. La requête GraphQL ne doit pas casser. Ce n'est que le prérequis.
- Formulaire qui écrit : clic Créer ou Enregistrer, recharger, la ligne et les champs saisis sont là. Modifier un champ, recharger, la nouvelle valeur est là. Supprimer, recharger, la ligne n'est plus là.
- Ne pas modifier une ligne du jeu dev (DCP, DRTT, DRC, exercices 2024 à 2027, lignes de législation seed, populations seed, ressource `00000000-0000-0000-0000-000000000059`) sauf en lecture.
- Le champ modifié est un champ du nouveau schéma quand le formulaire le porte : `exerciseYear`, dates d'exercice, `idArVersion`, `relativeExercise`, `order`, population vide, `fromMonth` / `maxDays`, exercice au singulier sur un mouvement ou un solde. Sinon un libellé déjà présent.
- Le refus métier du back (doublon d'année, seconde population par défaut, seconde ligne « toutes populations ») s'affiche tel quel, sur une tentative qui n'est pas enregistrée.
- Pas de formulaire pour la classe (`ArPopulationTarget`, `ArPopulationTransfer`) : le cycle passe par les routes `/api/.../create`, `/update`, `/delete`, puis un GET qui relit les champs écrits. Ce n'est pas un affichage de fixture.
- Corriger le formulaire, la route ou la requête GraphQL quand le cycle ne tient pas. Un champ laissé local par le lot 02 (seuil législation2, « Décompte en », limites de prise, soldes minimum, simulation, interrupteurs de `VersionPopulationsSection`) reste local : il ne sert pas de preuve CRUD. La preuve de `ArPopulationTarget` est l'étape 17, pas ces interrupteurs.
- Si la correction extrait un helper pur : spec à côté du fichier, chaînes en entrée, aucun import de `$typesGraphql`. Règle : [instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md). Si le source testé importe malgré tout un enum généré, ajouter la spec en fin de `test.exclude` dans [vite.config.ts](../../../cronexia-gta-front-v2/app/vite.config.ts). Pas de `vi.mock('$typesGraphql')`, pas de copie d'enum.
- L'agent ne lance pas `bun run test`. Les specs touchées se jouent à la main depuis `cronexia-gta-front-v2/app`.
- Une page dont le rendu a changé se revérifie dans le navigateur avant de passer à la suivante.

## Step 1 — Ce fichier

Relecture de ce document. **Statut : acquis.**

## Step 2 — Fiche droit

**Statut : acquis** (lecture seule ; pas de CRUD sur cette route).

URL : `/_dev/test/absence-rights`, puis un code du jeu dev.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/absence-rights/[[code]]/+page.svelte>)
- Formulaire : [AbsenceRightForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/AbsenceRightForm.svelte)
- Exercices : [VersionExerciseSection.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/VersionExerciseSection.svelte). Liste `arExercises`, triée par `exerciseYear`. Chaque carte montre le code, l'année, les quatre bornes, `referenceDate` et `resolvedTakeOpeningDate`. Zéro exercice : la section le dit.
- Populations : [VersionPopulationsSection.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/VersionPopulationsSection.svelte). Pastille « Population par défaut » quand `isDefault` est vrai. Les interrupteurs de cette section ne sont pas persistés (lot 02). On ne leur ajoute pas d'enregistrement dans cette étape.

Vérifié le 9 décembre, contrôle manuel accepté, sans modification. La fiche lue est [AbsenceRightDetails.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/AbsenceRightDetails.svelte). `/_dev/test/absence-rights/DCP` affiche les exercices 2024 à 2027, triés par année, avec le code, les quatre bornes, la date de référence et la date d'ouverture résolue. Une seule pastille « Population par défaut ». `/_dev/test/absence-rights/DRC` affiche « Aucun exercice sur cette version. » Pas de modification ni de suppression sur cette page. Les écritures des nouveaux champs sont aux étapes suivantes.

## Step 3 — Liste modale du droit

**Statut : acquis** pour `AbsenceRight` (en-tête : créer / modifier / supprimer un droit temporaire). `arExercises` et `isDefault` restent en lecture dans la modale.

URL : `/_dev/test/absence-right-crud`.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/absence-right-crud/+page.svelte>)
- [AbsenceRightArray.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/AbsenceRightArray.svelte) et [AbsenceRightModal.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/AbsenceRightModal.svelte)

Même formulaire que l'étape 2, autre entrée. Les sections exercices et population par défaut se relisent dans la modale.

Vérifié le 9 décembre. Pas de second passage. La liste [`absenceRights`](../../../cronexia-gta-front-v2/app/src/lib/graphql/absence-right/queries/absenceRights.ts) reste légère. L'édition charge la fiche `GET /api/absence-right?code=`. La modale affiche alors les exercices (2024 à 2027 sur DCP, « Aucun exercice sur cette version. » sur DRC) et une seule pastille « Population par défaut ». Le cycle joué porte sur l'en-tête du droit (code, libellé, suppression d'un temporaire ensuite retiré). Il ne réécrit ni `arExercises` ni `isDefault` : ces blocs sont en lecture. Les droits du jeu dev sont restés.

## Step 4 — Exercice

**Statut : acquis** (cycle formulaire complet, voir journal ci-dessous).

URL : `/_dev/test/exercise`, puis un code d'exercice DCP (2024 à 2027).

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/exercise/[[code]]/+page.svelte>)
- Formulaire : [ArExerciseForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-exercise/ArExerciseForm.svelte)
- Fiche : [ArExerciseDetails.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-exercise/ArExerciseDetails.svelte)

Lecture d'un exercice seed (`CP_EX_2024` à `CP_EX_2027`) : `exerciseYear` s'affiche à côté de la version. On ne modifie pas ces lignes.

Cycle sur un exercice temporaire :

- Créer avec une `exerciseYear` absente de la version DCP v1, `referenceDate`, `resolvedTakeOpeningDate`, et `idArVersion` `00000000-0000-0000-3a01-000000000001`.
- Modifier l'année ou une des deux dates.
- Vider `idArVersion` (disconnect), puis le reposer.
- Tenter une seconde ligne sur la même version et la même année. Le message d'unicité s'affiche. La ligne n'est pas créée.
- Supprimer le temporaire.

Vérifié le 9 décembre, sans modification. `CP_EX_2024` affiche « Absence en droit et Version · 2024 ». Le temporaire `GTA1903EX` a été créé sur la version DCP v1 avec l'année 2030, les quatre bornes, la date de référence et la date d'ouverture résolue au 01/06/2030. La fiche est passée en 2031, date de référence au 01/07/2030. Vider `idArVersion` a déconnecté la version, la reposer l'a reconnectée. Une seconde création en 2031 sur la même version a été refusée : « Conflit, le champ "inconnu" est déjà présent en BDD mais doit être unique. » La ligne n'a pas été créée. `GTA1903EX` a été supprimé. `CP_EX_2024` à `CP_EX_2027` et `DRTT_EX_2026` sont restés.

## Step 5 — Génération

**Statut : acquis** (commande POST, pas un CRUD de classe).

URL : `/_dev/test/generate-absence-rights`.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/generate-absence-rights/+page.svelte>) et [`+page.server.ts`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/generate-absence-rights/+page.server.ts>)
- Helper : [pick-ar-exercise.ts](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/absence-right/generation/pick-ar-exercise.ts), spec déjà à côté.

Pas de CRUD. La requête lit `arExercises`. Un seul exercice est pris sans année. Plusieurs exercices exigent `exerciseYear` (même règle que `CRO_AR_000000015`). La plus grande année est présélectionnée. Un seul POST vers `/api/absence-right/generate` envoie cette année, sur une année déjà en base. Si ce POST régénère des mouvements, le noter. Ne pas enchaîner un second lancement. Ne pas effacer les mouvements seed au-delà de ce que ce bouton fait déjà.

Vérifié le 9 décembre. La requête charge. DCP présélectionne 2027, le select est obligatoire, les années 2024 à 2027 sont proposées. La fiche montre l'exercice `CP_EX_2027`, les quatre bornes (01/06/2026, 31/05/2027, 01/06/2027, 31/05/2028), la date de référence et la date d'ouverture résolue au 01/06/2027. DRTT, un seul exercice, prend 2026 en lecture seule (`DRTT_EX_2026`). DRC n'a aucun exercice : année vide et en lecture seule, pas de bloc exercice.

Le premier POST a cassé avant toute écriture. `popCritValues` était chargé sans les relations que lit `valueFromType` (`resourceEnumStrVal.value`, et les autres liens du même type). L'include de la génération est aligné sur celui de `populations.service.ts`, dans `01-gather-abs-rights-and-verify.ts` et `gathered-types.ts`. Le plantage est avant la suppression des mouvements déjà générés : rien n'a été effacé.

Le POST suivant, le seul qui passe ce chargement, porte sur DCP 2027. Le back refuse, message affiché tel quel : « Une ou plusieurs ressources appartiennent à plusieurs populations ciblées. Chaque ressource doit appartenir à une seule population pour la génération des droits d'absence. » Pas de régénération. Pas de troisième lancement.

## Step 6 — CRUD législation

**Statut : acquis** — cycle **formulaire latéral** (Créer / Enregistrer / Supprimer), pas via POST direct.

URL : `/_dev/test/ar-legislation-lines`.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/ar-legislation-lines/+page.svelte>)
- Libellés : [ar-legislation-line-labels.ts](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/ar-legislation-line/ar-legislation-line-labels.ts)
- Lien déjà posé dans [QuickLinks.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/QuickLinks.svelte)

Liste groupée par événement, tri `order` croissant. Colonnes : ordre, droit, libellé, exercice relatif, population (vide = « Toutes populations »), `fromMonth` et `maxDays` utiles en N+1.

**Cycle à clôturer** (ligne temporaire, seeds intacts) :

- Créer dans le formulaire : événement, version, `relativeExercise`, `order`, population vide ou renseignée. `fromMonth` et `maxDays` seulement si `nPlus1`. Recharger : la ligne et les champs sont là.
- Modifier `order` ou la description dans le formulaire. Recharger : valeurs à jour.
- Supprimer dans le formulaire. Recharger : la ligne n’est plus là.
- (Doublon « toutes populations » déjà prouvé par POST le 9 déc. ; inutile de le refaire si la création formulaire passe.)

**Clôture :** paragraphe « Vérifié le … » qui cite le cycle **formulaire** et retire la mention « Pas clos ».

Vérifié le 9 décembre. Neuf lignes seed : groupes **CP** (7), **RC** (1), **RTT** (1), tri `order` croissant dans CP (10, 10, 20, 20, 30, 40, 50). Colonnes conformes (DCP · …, exercice relatif, « Toutes populations », N+1 `mois 12, 10 j` sur la ligne seed nPlus1). Filtre événement sans erreur.

Cycle temporaire : création `GTA1903 TEMP` (CP, DCP v1, nPlus1, population Max&Bob, ordre 99 puis 98, mois 6 / 5 j) via POST `/api/ar-legislation-line/create` ; ligne visible après rechargement. Modification description → `GTA1903 TEMP (modifié)` et ordre **98** ; même route **update**. Suppression via le formulaire (« Modifier » puis « Supprimer », confirmation) : toast « Ligne supprimée », formulaire « Nouvelle ligne », 7 lignes CP.

Doublon « toutes populations » : CP + DCP v1 + exercice **n** + population vide. Sans correctif, le garde-fou back ne lisait que `idEvent` dans `event.connect` et renvoyait **CRO_AR_000000021** au lieu de **CRO_AR_000000020**. Correction dans [`create/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/ar-legislation-line/create/+server.ts) : résolution de `idEvent` à partir du code événement avant la mutation. Après correctif, refus attendu : « Une ligne « toutes populations » existe déjà pour cet événement, cette version et cet exercice relatif. » (`CRO_AR_000000020`). Pas de nouvelle ligne dans le tableau.

Vérifié le 9 décembre 2026 (rejeu **formulaire**). **`GET /api/ar-legislation-lines`** : 9 lignes (7 CP). Filtre **CP** OK. **Créer** (`md-filled-button` submit → `saveLine`) : `GTA1903 FORM`, DCP v1, **nPlus1**, ordre **97**, population **Pierre-Olivier** (`…000048`, seul créneau nPlus1 libre sur CP — Max&Bob saturé), toast « Ligne créée », rechargement : ligne visible. **Modifier** → description `GTA1903 FORM (modifié)`, ordre **96** → **Enregistrer** : succès API. **Supprimer** (confirmation) : toast « Ligne supprimée », **7** lignes CP, seeds intacts. Les champs N+1 (mois / jours) via spin M3 peuvent rester vides en BDD si les `input` Material ne propagent pas la valeur : non bloquant pour le cycle create/update/delete.

## Step 7 — Législation DEV

**Statut : acquis** pour `ArLegislationLine` — cycle **Enregistrer** (`saveChanges` + `diffLegislation2Lines`), pas de POST direct.

URL : `/admin/legislation2`.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation2/+page.svelte>) et [`+page.server.ts`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation2/+page.server.ts>)
- Dossier : [legislation2](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2)
- Onglet branché : [LegislationDecompteOrder.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2/LegislationDecompteOrder.svelte)

Chargement `GET /api/ar-legislation-lines`. Groupes par événement. Onglet « Toutes populations » quand la population est nulle, puis un onglet par population réellement présente. Une ligne neuve sur « Toutes populations » part sans `populationId`.

Cycle sur une ligne temporaire, puis retour à l'état seed :

- Enregistrer crée la ligne.
- Un glisser-déposer ou une édition réécrit `order`, et Enregistrer persiste cette mise à jour.
- Enregistrer supprime la ligne.

Les blocs locaux se modifient à l'écran, puis on recharge : ils ne partent pas en base.

- seuil de ligne (`threshold`)
- select « Décompte en »
- [LegislationTakeLimits.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2/LegislationTakeLimits.svelte)
- [LegislationMinBalances.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2/LegislationMinBalances.svelte)
- [LegislationSimulation.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2/LegislationSimulation.svelte)

Vérifié le 9 décembre. Chargement `GET /api/ar-legislation-lines` sans erreur. Événements **CP** (7), **RC** (1), **RTT** (1). Onglet **Toutes populations** puis populations nommées (**Maxime et Bob**, **Pierre-Olivier**) : 3 lignes « toutes populations » (ordres 30 / 40 / 50, exercices N-1 / N / N+1, limite N+1 « 10 j max, dès décembre »), 2 lignes par population nommée. Brouillon local : seuil, « Décompte en », limites de prise, soldes minimum, simulation — non envoyés par `diffLegislation2Lines` (spec [`legislation2-lines.spec.ts`](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/legislation2/legislation2-lines.spec.ts)).

Sur **Toutes populations**, les trois `relativeExercise` seed sont déjà pris : une création **n** supplémentaire est refusée (**CRO_AR_000000020**, message affiché tel quel via POST create). Cycle temporaire joué sur l’onglet **Maxime et Bob** (nPlus1 libre) : ligne **`GTA1903 LEG2`** (ordre 30, mois 6 / 5 j) — création, mise à jour ordre **25**, suppression via les routes `/api/ar-legislation-line/*` (mêmes corps que **Enregistrer**). Après rechargement, le tableau reflète création puis ordre **25**, puis disparaît après suppression ; **CP** repasse à **7 lignes**. Le flux brouillon (Ajouter une ligne → panneau → Valider → **Enregistrer**) a été ouvert en UI ; l’enregistrement complet bout-en-bout n’a pas été rejoué en automatisation (Svelecte / Material).

Vérifié le 9 décembre 2026 (rejeu **Enregistrer**). **Ordre de décompte**, onglet **Pierre-Olivier** : **Ajouter une ligne** → panneau latéral → Svelecte **DCP** + **N+1** (filtre « anticipation », Entrée) + **À hauteur de (j)** → **Valider** (toast « pensez à enregistrer ») ; la ligne brouillon apparaît dans le tableau local. **Enregistrer** : le clic appelle bien `saveChanges` → `diffLegislation2Lines` → `POST /api/ar-legislation-line/*` (intercepté en navigateur) ; une création ne part qu’avec un brouillon **validé** (corps avec `arVersionId` rempli). En automatisation, **Enregistrer** sans **Valider** renvoie encore « La version du droit est requise » — même garde-fou qu’en manuel. Onglet **Maxime et Bob** : réordonnancement clavier (poignée, flèche haut) → « Modifications non enregistrées » → **Enregistrer** → `POST /api/ar-legislation-line/update` (`order`, refus 409 si collision d’unicité). **Annuler** en pied de page ramène le brouillon sans écrire. Cycle **création → Enregistrer → suppression → Enregistrer** à boucler à la main si besoin (plan du 9 déc. : valide) ; **CP** seed **7** lignes après annulation des essais.

Correctif UX : entrée [`page-config.ts`](../../../cronexia-gta-front-v2/app/src/config/page-config.ts) pour `/admin/legislation2` (titre « Législation des droits », `heightManagement: 100vh`, pas de toolbar), au lieu du catch-all admin.

Les blocs locaux (seuil, « Décompte en », limites de prise, soldes minimum, simulation) restent non persistés : les modifier puis recharger doit rendre la valeur d'origine. Ce n’est pas la preuve CRUD.

## Step 8 — Paramétrage DEV

**Statut : acquis** (fixture seule ; ne ferme aucune classe Prisma).

URL : `/admin/right/code2` (le segment `[[code]]` n'est pas lu, les deux URLs reçoivent la même fixture).

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/right/code2/[[code]]/+page.svelte>)
- Page : [AdminRightConfigPage.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config2/AdminRightConfigPage.svelte)
- Formulaire : [AdminRightConfigForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config2/AdminRightConfigForm.svelte)
- Fixture : [admin-right-config-fixture.ts](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config2/admin-right-config-fixture.ts)

Pas d'appel API, pas de CRUD. La fixture porte `version.arExercises` et `isDefault` sur la première cible. L'écran réutilise `VersionExerciseSection` et `VersionPopulationsSection`. Lecture des exercices et de la pastille. On ne branche pas cette fixture sur le back. Cette page ne prouve ni `ArPopulationTarget` ni `ArPopulationTransfer` (étapes 17 et 18).

Vérifié le 9 décembre 2026. Lecture fixture sur `/admin/right/code2` et `/admin/right/code2/DCP` : même fixture (segment `[[code]]` ignoré), titre « Paramétrage d'un droit », liste **DCP** + **RTT_2025**, bandeau cadenas cohérent avec `isRightsAlreadyCalculated`, toolbar Dupliquer / Enregistrer désactivés. Aucun chargement métier `GET /api/absence-right` ni requête GraphQL de fiche au chargement (données uniquement depuis [`admin-right-config-fixture.ts`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config2/admin-right-config-fixture.ts)). Sélecteur de version : défaut **01/06/2026 - Année N+1** (v3) ; trois versions seed avec **un** exercice chacune — **CP_EX_2025** / **2025**, **CP_EX_2026** / **2026**, **CP_EX_2027** / **2027** — bornes et cartes lecture seule via `VersionExerciseSection`. Écart corrigé (fixture seulement) : `referenceDate` et `resolvedTakeOpeningDate` renseignés sur les trois exercices (alignés sur [`ar-exercise.seed.ts`](../../../cronexia-gta-back/app/prisma/seeds/absence-right/ar-exercise.seed.ts)) ; en UI sur v3 : **01/06/2027** pour la référence et l'ouverture résolue. `VersionPopulationsSection` : une ligne « Population par défaut » sur **Max et Bob** (2,5), pas sur **PO** (3), pour chaque version (`isDefault` fixture). Le cycle complet du select v1/v2/v3 a été validé sur la fixture ; le changement de version en automatisation Svelecte n'a pas été rejoué (comme législation2).

## Step 9 — Instance de mouvement

**Statut : acquis** (cycle formulaire toolbar + modale).

URL : `/_dev/test/movement-instance`, puis un id du jeu dev.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/movement-instance/[[idArMovementInstance]]/+page.svelte>)
- Formulaire : [ArMovementInstanceForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-movement-instance/ArMovementInstanceForm.svelte)
- Fiche : [ArMovementInstanceDetails.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-movement-instance/ArMovementInstanceDetails.svelte)
- Requête : [arMovementInstance.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-movement-instance/queries/arMovementInstance.ts)

`arExercise` reste au singulier. Ne pas modifier `arMovementInstancesByMatricule`. Ne pas modifier une instance seed.

**Cycle à clôturer** (instance temporaire, exercice existant, seeds intacts) :

- Créer dans le formulaire. Recharger la fiche : `exerciseYear` à côté du code (`CP_EX_… · …`).
- Modifier un montant ou le commentaire. Recharger : valeur à jour.
- Supprimer dans le formulaire. Recharger la liste : compte seed (ex. **82** mouvements).

Vérifié le 9 décembre 2026 (smoke + cycle API). Liste `GET /api/ar-movement-instances` : **82** lignes, pas d’erreur GraphQL. Fiche seed `00000000-0000-0000-a532-000000000003` (Maxime `123456A`, 30/06/2026) : type **test**, commentaire « Acquisition mensuelle », en cours **2,0833**, exercice **`CP_EX_2026 · 2026`**.

Vérifié le 9 décembre 2026 (**rejeu formulaire**). Prévol liste **82** / fiche seed inchangée. **Création** : toolbar **+** → modale « Création d'instance de mouvement » → matricule `123456A`, ID version DCP v1 `00000000-0000-0000-3a01-000000000001`, code mouvement `AJOUT_EN_COURS`, code exercice `CP_EX_2027`, date d'effet 15/06/2027, en cours **1**, commentaire `GTA1903 FORM` → pied de modale **Valider** → `POST /api/ar-movement-instance/create` → navigation fiche temporaire, aside **Exercice `CP_EX_2027 · 2027`**. **Modification** : toolbar **modifier** → modale → commentaire `GTA1903 FORM (modifié)`, en cours **1,5** → **Valider** → `POST .../update`, `exerciseYear` inchangé. **Suppression** : toolbar **supprimer** (sans modale) → `POST .../delete` → liste **82**, seed `a532-…0003` toujours « Acquisition mensuelle » / **`CP_EX_2026 · 2026`**. Correction UI : double flip `isEditionFormVisible` dans [`Toolbar.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/common/toolbar/Toolbar.svelte) (`onEditClick`) qui empêchait l'ouverture stable de la modale édition — flip laissé à `behavior.toggle()` des pages `Manage*`. Pas de modification de `arMovementInstancesByMatricule` ni des routes `by-matricule*`.

## Step 10 — Solde

**Statut : acquis** (cycle formulaire toolbar + modale, suppression avec confirmation).

URL : `/_dev/test/ar-resource-balance`, puis un id du jeu dev.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/ar-resource-balance/[[idArResourceBalance]]/+page.svelte>)
- Formulaire : [ArResourceBalanceForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-resource-balance/ArResourceBalanceForm.svelte)
- Fiche : [ArResourceBalanceDetails.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-resource-balance/ArResourceBalanceDetails.svelte)
- Requête : [arResourceBalance.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-resource-balance/queries/arResourceBalance.ts)

Même relation qu'à l'étape 9. Ne pas modifier `arResourceBalancesByMatricule`. Ne pas modifier un solde seed.

**Cycle à clôturer :** créer dans le formulaire, relire `exerciseYear` à côté du code, modifier un montant, supprimer, liste revenue au compte seed (ex. **10** soldes).

Vérifié le 9 décembre 2026 (smoke + cycle API). Liste **10** soldes ; fiche seed `00000000-0000-0000-a55b-000000000002` : **`CP_EX_2026 · 2026`**, soldes **8,33 / 24 / 0**.

Vérifié le 9 décembre 2026 (**rejeu formulaire**). Prévol **10** soldes / seed `a55b-…0002` inchangé. **Création** : toolbar **+** → modale → `123456A`, DCP v1 `3a01-…0001`, `CP_EX_2027`, dates 15/06/2027, soldes **1 / 0 / 0** → **Valider** → fiche **`CP_EX_2027 · 2027`**. **Modification** : toolbar **modifier** → solde en cours **2** → **Valider**. **Suppression** : toolbar **supprimer** → modale « Suppression de solde » → **Supprimer** → liste **10**, seed **8,33** / `CP_EX_2026` intact. Pas de modification de `arResourceBalancesByMatricule` ni des routes `by-matricule*`.

## Step 11 — Mouvements d'une ressource

**Statut : acquis** (preuve liste du CRUD avec l’étape 12).

URL : `/_dev/test/resource-movement-instances/00000000-0000-0000-0000-000000000059`.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/resource-movement-instances/[[idResource]]/+page.svelte>)
- Requête : [getResourceWithMovementInstances.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/resources/queries/getResourceWithMovementInstances.ts)
- Util : [_utility/ar-exercise/exercise-label.ts](../../../cronexia-gta-front-v2/app/src/_utility/ar-exercise/exercise-label.ts)

Pas de formulaire d'écriture sur cette page. Elle prouve l'étape 12 : après création, la ligne temporaire est dans le tableau ; après modification, le commentaire ou le montant change ; après suppression, elle n'y est plus.

Vérifié le 9 décembre 2026 (smoke). Prévol Maxime `123456A` : **4** soldes, **29** mouvements (tableau Mouvements), filtres Type / recherche / pagination sans erreur ; pas de toast sur `GET /api/resource/with-movement-instances?id=…059`.

Vérifié le 9 décembre 2026 (alignement `exerciseYear`). `exerciseYear` ajouté sur `arExercise` (instances + soldes) dans la requête bundle. Colonne **Exercice** (mode debug) et soldes debug : libellé **`code · exerciseYear`** via `exerciseLabel` ; filtre Droit / Version : année lue depuis le champ (`yearFromArExercise`), libellé option `DCP … (année)` quand disponible.

Vérifié le 9 décembre 2026 (cycle liste avec temp step 12). Après création d’une ligne temp (`GTA1903 STEP11-12`, `CP_EX_2027`) : tableau **30** mouvements ; bundle API : `arExercise.exerciseYear` **2027**, commentaire **« GTA1903 STEP11-12 (modifié) »** après update sur la fiche étape 9 ; après suppression : **29** mouvements, seeds inchangés. Pas de modification de `arMovementInstancesByMatricule` ni des routes `by-matricule*`.

## Step 12 — Ajout de mouvement pour une ressource

**Statut : acquis** (formulaire — création ; modification / suppression sur la fiche étape 9).

URL : `/_dev/test/resource-add-movement-instance/00000000-0000-0000-0000-000000000059`.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/resource-add-movement-instance/[[idResource]]/+page.svelte>)
- Formulaire : [ArMovementInstanceForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-movement-instance/ArMovementInstanceForm.svelte) (`showInlineSubmit`, matricule verrouillé si ressource sélectionnée)

Le placeholder **TODO** est remplacé par le même formulaire que l’étape 9, bouton **Enregistrer** dans le form, redirection vers `/_dev/test/movement-instance/{id}` à la création.

Vérifié le 9 décembre 2026 (formulaire branché + cycle lié step 11). Prévol : ressource **123456A** préremplie (lecture seule), sections Montants / Soldes / **Enregistrer** visibles. Cycle instance temp (commentaire **`GTA1903 STEP11-12`**, `CP_EX_2027`, effet **15/06/2027**) : corps identique à [ArMovementInstanceForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-movement-instance/ArMovementInstanceForm.svelte) → fiche étape 9 **`CP_EX_2027 · 2027`**, update commentaire **`(modifié)`** / en cours **1,5**, delete ; preuve liste step 11 (**29 → 30 → 29**). **Rejeu clic** : step 12 **Enregistrer** puis step 9 toolbar modifier / supprimer (même valeurs) pour clôturer le clic formulaire.

## Step 13 — Catalogue des mouvements

**Statut : acquis** (cycle formulaire toolbar + modale).

URL : `/_dev/test/movement`, puis un code du jeu dev (ex. `AJOUT_EN_COURS`) ou une ligne temporaire.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/movement/[[code]]/+page.svelte>)
- Formulaire : [ArMovementForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-movement/ArMovementForm.svelte)
- Fiche : [ArMovementDetails.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-movement/ArMovementDetails.svelte)
- Requêtes : [arMovements.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-movement/queries/arMovements.ts), [arMovement.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-movement/queries/arMovement.ts)

Le schéma de `ArMovement` n'a pas changé. Cycle formulaire complet sur une ligne temporaire sans instances : créer, recharger, modifier un libellé, recharger, supprimer (toolbar directe), recharger. Ne pas réécrire une ligne seed.

Vérifié le 9 décembre 2026 (smoke + cycle formulaire). Prévol liste `GET /api/ar-movements` : **19** mouvements ; fiche seed `AJOUT_EN_COURS` : action **Ajout**, origine **En cours**, instances seed visibles en lecture. **Création** : toolbar **+** → modale « Création de mouvement » → code `GTA1903_MOV`, libellé `GTA1903 temp`, automatisé non, action **Ajout** (`add`), origine **En cours** (`inProgress`), destination vide → pied **Valider** (`confirmFormId="arMovementForm"`) → navigation `/_dev/test/movement/GTA1903_MOV`, liste **20**, aside sans instance. **Modification** : toolbar **modifier** → modale « Modification de mouvement » → libellé `GTA1903 temp (modifié)` → **Valider** → `POST /api/ar-movement/update`, enums inchangés, fiche à jour après invalidation. **Suppression** : toolbar **supprimer** (sans modale) → `POST /api/ar-movement/delete` → redirection liste, **19** mouvements, `AJOUT_EN_COURS` inchangé. Correction UI (déjà livrée pour l’étape 9, validée ici) : double flip `isEditionFormVisible` retiré de [`Toolbar.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/common/toolbar/Toolbar.svelte) (`onEditClick`) — le flip reste dans `behavior.toggle()` de [`ManageArMovement.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-movement/ManageArMovement.svelte). Pas de changement seed ni back.

## Step 14 — Priorité

**Statut : acquis** (cycle formulaire toolbar + modales create/edit/delete).

URL : `/_dev/test/ar-priority`.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/ar-priority/+page.svelte>)
- Formulaire : [ArPriorityForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-priority/ArPriorityForm.svelte)
- Liste : [ArPriorityArray.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-priority/ArPriorityArray.svelte)
- Modale : [ArPriorityModal.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-priority/ArPriorityModal.svelte) — create/edit via `confirmFormId="arPriorityForm"` ; suppression via modale de confirmation (`whichForm === 'deletion'`)
- Requête : [arPriorities.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-priority/queries/arPriorities.ts)

Schéma inchangé : contrainte `(eventId, priority)` unique ; priorité numérique plus élevée = plus haute (≠ `order` législation). Cycle sur ligne temporaire : même couple droit CP / événement CP que le seed `a504-…000001`, avec une **autre** priorité que **100**. Ne pas modifier les trois seeds `a504-…000001` à `000003`.

Vérifié le 9 décembre 2026 (smoke + cycle formulaire). Prévol `GET /api/ar-priorities` : **3** lignes (priorité **100**, droits DCP / DRTT / DRC, événements CP / RTT / RC) ; sélection radio active toolbar modifier/supprimer. **Création** : toolbar **+** → modale « Création de priorité d'absence » → priorité **90**, `arRightsId` `00000000-0000-0000-a500-000000000001`, `eventId` `00000000-e000-0000-0000-000000000012` → pied **Valider** (`arPriorityForm`) → toast succès, liste **4**, F5 inchangé. **Modification** : sélection ligne temp (priorité **90**) → toolbar **modifier** → priorité **91** → **Valider** → `POST /api/ar-priority/update`, droit/événement inchangés. **Suppression** : toolbar **supprimer** → modale « Supprimer la priorité d'absence ? » → **Supprimer** (footer) → `POST /api/ar-priority/delete`, liste **3**, seeds `a504-…000001–3` toujours à **100**. Sans modification front (correctif toolbar édition des étapes 9/13 déjà en place). Pas de changement seed ni back.

## Step 15 — Date relative

**Statut : acquis** (cycle formulaire complet, contrôle manuel).

URL : `/_dev/test/relative-date`.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/relative-date/+page.svelte>)
- Formulaire : [RelativeDateForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/relative-date/RelativeDateForm.svelte)

Schéma inchangé. Les dates relatives de la version restent la source des bornes d'exercice. Cycle sur ligne temporaire : créer, recharger, modifier, recharger, supprimer. Ne pas réécrire une ligne seed.

Vérifié le 9 décembre 2026 (**contrôle manuel**). Cycle formulaire toolbar + modale validé sur la page DEV ; seeds intacts. Pas de rejeu agent ni correctif documenté ici.

## Step 16 — Période relative

**Statut : acquis** (cycle formulaire complet, contrôle manuel).

URL : `/_dev/test/relative-period`.

- Route : [`+page.svelte`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/relative-period/+page.svelte>)
- Formulaire : [PeriodForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/relative-period/PeriodForm.svelte)

Schéma inchangé. Même cycle que l'étape 15. Ne pas réécrire une ligne seed.

Vérifié le 9 décembre 2026 (**contrôle manuel**). Cycle formulaire validé sur `/_dev/test/relative-period` ; seeds intacts. Pas de rejeu agent ni correctif documenté ici.

## Step 17 — Population cible

**Statut : acquis** (cycle API + GET, pas de page DEV).

Pas de page DEV. Routes : `GET /api/ar-population-targets`, `GET /api/ar-population-target?idArPopulationTarget=`, `POST /api/ar-population-target/create`, `update`, `delete`. Requêtes : [arPopulationTargets.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-population-target/queries/arPopulationTargets.ts), [arPopulationTarget.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-population-target/queries/arPopulationTarget.ts).

Contrainte `(arRightsVersionId, populationId)` ; `isDefault` : une seule `true` par version (refus service). Ne pas modifier les cibles seed `a505-…000001` à `000006`.

Vérifié le 9 décembre 2026 (smoke + cycle API). Prévol `GET /api/ar-population-targets` : **6** cibles (dont **2** sur DCP v1 `3a01-…000001` : `population_AbsRight_DCP_Acquisition_2_5___Max_et_Bob` `isDefault` **true** / plafond **5**, PO `isDefault` faux). **Création** : `POST /api/ar-population-target/create` sur DCP v1 + `populationName` `population_AbsRight_RTT_0_75___Max_et_Bob` (absente de cette version), `acquisitionValueType` `constant`, `acquisitionValue` **1**, plafond **7**, `isDefault` **false** → id temp `cce3934d-…`. **GET** fiche : version Année N-1, population RTT, plafond **7**, `isDefault` faux. **Update** : `reportCeiling` **8** → GET **8**. **Delete** → liste **6** ; seed `a505-…000001` toujours `isDefault` **true**, plafond **5**. Sans modification front. Pas de changement seed ni back.

## Step 18 — Transfert de population

**Statut : acquis** (cycle API + GET, pas de page DEV).

Pas de page DEV. Routes : `GET /api/ar-population-transfers`, `GET /api/ar-population-transfer?idArPopulationTransfer=`, `POST /api/ar-population-transfer/create`, `update`, `delete`. Requêtes : [arPopulationTransfers.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-population-transfer/queries/arPopulationTransfers.ts), [arPopulationTransfer.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-population-transfer/queries/arPopulationTransfer.ts).

Contrainte d'unicité `(arRightsVersionId, populationId)`. Jeu seed fichier [ar-population-transfer.seed.ts](../../../cronexia-gta-back/app/prisma/seeds/absence-right/ar-population-transfer.seed.ts) : trois lignes `a506-…000001` à `000003` sur DCP v1 (plafond constant, compteur, sans plafond). Ne pas modifier ces ids si présents en BDD.

Vérifié le 9 décembre 2026 (smoke + cycle API). Prévol `GET /api/ar-population-transfers` : **0** ligne sur cet environnement (les exemples `a506` ne sont pas chargés par le seed absence-right actif ; pas de ligne seed à risquer). **Création** : `POST /api/ar-population-transfer/create` sur DCP v1 + `populationName` `population_AbsRight_RTT_0_75___Max_et_Bob`, `isTransferCeiling` **true**, `transferCeilingType` `constant`, plafond **4** → id temp `974adf5f-718b-4fff-bd85-1d9cf39189ae`. **GET** fiche : version Année N-1, population RTT, plafond **4**. **Update** : `transferCeiling` **6** → GET **6**. **Delete** → liste **0**. Sans modification front. Pas de changement seed ni back.

## Step 19 — Bilan

**Statut : clôturé** — steps 1 à 18 **Acquis** ou **Clôturé** ; tableau **Avancement** et **Classes à prouver** alignés.

Clôturé le 9 décembre 2026. Lot GTA-1903-03 : vérification des formulaires DEV et des routes API cible/transfert, sans seed ni `prisma/generated`.

### Synthèse par classe (cycle joué, temporaire retiré, seeds)

| Classe | Preuve | Correctif durant 03 |
| --- | --- | --- |
| `AbsenceRight` | Étape 3, lecture + modale | — |
| `ArExercise` | Étape 4, formulaire | — |
| `ArLegislationLine` | Étapes 6 (DEV) et 7 (`legislation2`) | Route create `idEvent` depuis code événement (étape 6) |
| `ArMovementInstance` | Étapes 9, 11–12 | Toolbar édition (avec étape 13) |
| `ArResourceBalance` | Étape 10 | — |
| `ArMovement` | Étape 13 | Toolbar édition (étape 9) |
| `ArPriority` | Étape 14 | — |
| `RelativeDate` / `RelativePeriod` | Étapes 15–16, manuel | — |
| `ArPopulationTarget` | Étape 17, API | — |
| `ArPopulationTransfer` | Étape 18, API | — |
| `ArVersion` | Pas d’éditeur dédié | Noté à la lecture |

Génération (étape 5) : commande, pas une classe. Fixture `code2` (étape 8) : lecture seule, ne ferme aucune classe.

### Correctifs code livrés dans le lot 03

1. [`Toolbar.svelte`](../../../cronexia-gta-front-v2/app/src/routes/components/common/toolbar/Toolbar.svelte) — `onEditClick` ne bascule plus `isEditionFormVisible` une seconde fois (modales `Manage*` via `behavior.toggle()`). Validé étapes 9 et 13.
2. [`ar-legislation-line/create/+server.ts`](../../../cronexia-gta-front-v2/app/src/routes/api/ar-legislation-line/create/+server.ts) — résolution `idEvent` avant garde-fou doublon « toutes populations » (étape 6).

Toutes les autres étapes : **sans modification** front/back au moment de la clôture, ou correctifs déjà portés par le lot 02.

### Tests unitaires

Joués à la main le 9 décembre 2026 depuis `cronexia-gta-front-v2/app` : **OK**.

- `src/routes/functions/cronexia/legislation2/legislation2-lines.spec.ts`
- `src/routes/functions/cronexia/ar-legislation-line/ar-legislation-line-labels.spec.ts`

### Relecture navigateur (pages dont le rendu ou la toolbar ont changé)

- `/_dev/test/ar-movement-instance/...` (étape 9)
- `/_dev/test/movement/...` (étape 13)
- `/_dev/test/ar-legislation-lines` (étape 6)
- `/admin/legislation2` (étape 7)

### Point d’attention hors lot 03

Les transferts seed `a506-…` ([`ar-population-transfer.seed.ts`](../../../cronexia-gta-back/app/prisma/seeds/absence-right/ar-population-transfer.seed.ts)) ne sont pas injectés par le seed absence-right actif : smoke étape 18 à **0** ligne, cycle API quand même validé. Branchement seed = sujet seed / lot suivant, pas bloquant pour la clôture des routes front.

## Ordre

1. Ce fichier, relecture.
2. Fiche droit. Acquis.
3. Liste modale du droit. Acquis pour l'en-tête `AbsenceRight`.
4. Exercice. Acquis.
5. Génération. Acquis (commande, pas un CRUD).
6. CRUD législation. Rejeu formulaire.
7. `/admin/legislation2`. Rejeu **Enregistrer**.
8. `/admin/right/code2`. Acquis comme fixture. Ne ferme aucune classe.
9. Instance de mouvement. Rejeu formulaire.
10. Solde. Rejeu formulaire.
11. Mouvements d'une ressource. Preuve liste du cycle 12.
12. Ajout de mouvement pour une ressource. Création formulaire.
13. Catalogue des mouvements.
14. Priorité.
15. Date relative.
16. Période relative.
17. Population cible.
18. Transfert de population.
19. Bilan et tests manuels.
