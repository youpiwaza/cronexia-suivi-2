# GTA-2004 — Harmoniser et automatiser l'affichage des exercices

## Pages concernées

- Rôle collbaorateur
  - cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\rights
- Rôles Manager/RH
  - cronexia-gta-front-v2\app\src\routes\(app)\(with-filters)\rights\individual
  - cronexia-gta-front-v2\app\src\routes\(app)\(with-filters)\rights\collective
  - cronexia-gta-front-v2\app\src\routes\(app)\(with-filters)\rights\team
- Admins
  - cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\admin\exercise-numbers
  - cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\admin\right
  - cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\admin\legislation
  - cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\admin\rights-initialization
  - (maybe) : cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\admin\events
- Dev
  - (huge folder, numerous pages) : cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\_dev\test

## Règles à appliquer (générées par IA par le PO)

Le plus fiable est de ne jamais laisser l'écran afficher seulement un nom ou une année : chaque exercice est toujours présenté avec ses deux périodes en dates réelles, et son nom est généré par le système.

1. Une seule règle de nommage, calculée et non saisie
Numéro : l'année de fin d'acquisition (N). Pour l'exercice 2026, la fin d'acquisition est le 31/05/2026.
Libellé automatique : Exercice 2026 · Acquisition 06/2025 → 05/2026 · Prise 06/2026 → 05/2027.
Le libellé est déduit des dates de l'exercice. Il n'est pas saisi à la main. L'incohérence « 2026-2027 » pour une acquisition 2025-2026 devient alors impossible.
Dans les listes, le format court est 2026 (acq. 25-26). Le format long avec les deux périodes figure dans les en-têtes, les infobulles et les exports.
2. Toujours les mêmes mots, partout
Fixer deux termes et s'y tenir : acquisition et prise. Ne pas les remplacer par « exercice N-1 / N », « période de référence » ou « année » selon les écrans.
Éviter dans les libellés « N », « N-1 », « N+1 ». Ce sont des formules de paramétrage, pas de l'affichage. À l'écran, on affiche des années ou des dates.
Dans le formulaire, remplacer la formule relative par une phrase calculée sous les champs. Exemple : « Pour l'exercice 2026 : acquisition du 01/06/2025 au 31/05/2026, prise du 01/06/2026 au 31/05/2027 ».
3. Un aperçu daté dès la saisie
Dans le paramétrage du droit, afficher l'exemple de l'exercice en cours sous la frise (la frise existe déjà), avec des dates réelles à la place de « N ».
Ce même aperçu sert de point de vérification pour le « Mois relatif », qui reste incompréhensible aujourd'hui. Le libellé de l'interrupteur doit dire ce qu'il fait, par exemple « Dates qui se décalent chaque année ».
4. Un sélecteur d'exercice lisible
Le menu déroulant d'exercice (« 2027 - 2026-2027 ») ne doit contenir qu'une seule information de nom. Format proposé : 2026 · acquisition 2025-2026 · prise 2026-2027.
Un badge de statut (Ouvert, À venir, Clos) accompagne le sélecteur.
Cohérence avec la page « Mes droits & soldes » : y afficher la période d'acquisition et la période de prise, et pas seulement la période de référence.
5. Document de référence et test
Écrire une page de glossaire de quelques lignes (acquisition, prise, report, perte, numéro d'exercice) et la lier depuis l'aide de l'écran.
Ajouter un test automatique qui vérifie la cohérence : pour tout exercice, le numéro égale l'année de fin d'acquisition, et le libellé affiché correspond aux dates. Ainsi l'ambiguïté ne revient pas sans que quelqu'un le voie.
Ordre de mise en œuvre conseillé
Libellé généré par le système : le plus petit changement, qui supprime la source principale des incohérences.
Aperçu daté dans le paramétrage du droit : il évite l'erreur à la saisie.
Glossaire et test de cohérence : ils évitent la dérive dans le temps.

## Ajustements à appliquer recommandés par moi, le développeur

### Composant de selecteur d'exercice InputExercice normalisé

Le Libellé automatique suggéré "Exercice 2026 · Acquisition 06/2025 → 05/2026 · Prise 06/2026 → 05/2027" est extrêmement long.
Privilégier le format court "2026 (acq. 25-26)".

Les notes du PO étant ambigües (à mon sens) sur quel format adopter dans le sélecteur, voici la marche à suivre :

1. S'il n'existe pas déjà, créer un composant normalisé `InputExercice` dans cronexia-gta-front-v2\app\src\routes\components\common\form
  - Une propriété labelSize, enum 'short'|'long', default 'long'
  - Pour les labels courts, conserver le format long au survol (des options).
2. Appliquer le sélecteur dans l'ensemble des pages concernées

#### Implémentation

Tranche limitée au sélecteur `InputExercice`. `DisplayExercice`, le badge de statut, le glossaire et les autres écrans listés plus haut restent hors de cette passe.

##### Choix

- Numéro d'exercice = année de fin d'acquisition. Repli : `exerciseYear` si la date de fin manque.
- Libellés calculés à partir des dates, pas lus dans `labelShort` / `labelLong`.
- Court : `2026 (acq. 25-26)`. Long : `Exercice 2026 · Acquisition 06/2025 → 05/2026 · Prise 06/2026 → 05/2027`.
- Dates lues en `YYYY-MM-DD` ou `Date` UTC, pour éviter le décalage de fuseau.
- Les trois sélecteurs branchés utilisent `labelSize="short"`. Le format long reste au survol de l'option.
- `exerciseLabel()` (`code · année`) reste inchangé sur les écrans debug / détails.

##### Helpers et specs

Dossier : `cronexia-gta-front-v2\app\src\_utility\ar-exercise\`

| Fichier | Rôle |
| --- | --- |
| `exercise-display-number.ts` | Année affichée, lecture des dates |
| `exercise-short-label.ts` | Libellé court |
| `exercise-long-label.ts` | Libellé long |
| `exercise-display-number.spec.ts` | Exemple PO 2026, repli, dates absentes |
| `exercise-short-label.spec.ts` | `2026 (acq. 25-26)`, dates absentes |
| `exercise-long-label.spec.ts` | Chaîne PO, dates absentes |

Pas de spec de composant Svelte pour `InputExercice`. Les specs restent sans import runtime `$typesGraphql`.

##### Composant

`cronexia-gta-front-v2\app\src\routes\components\common\form\exercise\InputExercice.svelte`

Enveloppe `InputSvelecte`, comme `InputRight`.

- `items` : id, dates, `exerciseYear` / `status` optionnels
- `value` bindable
- `valueField` : `id` (repli `idArExercise`) ou `exerciseYear`
- `labelSize` : `'short' \| 'long'`, défaut `'long'`
- `label`, `isClearable`, `isReadOnly`, `onChange`, `size`, `class`
- En `short`, `truncatedTooltip` avec `always: true` pour le libellé long

##### Écrans branchés

Tous en `labelSize="short"`.

| Écran | Fichier | Liaison |
| --- | --- | --- |
| Admin numéros d'exercice, modal « Générer les droits » | `cronexia-gta-front-v2\app\src\routes\components\cronexia\exercise-numbers\ExerciseNumbersGenerateModal.svelte` | `valueField="id"`. `ExerciseDisplayRow` (`start` / `end` / `takeStart` / `takeEnd`) est mappé vers les dates d'acquisition et de prise |
| Dev génération des droits | `cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\_dev\test\generate-absence-rights\+page.svelte` | `valueField="exerciseYear"`. La query serveur charge déjà les quatre dates |
| Collaborateur Mes droits, « Période affichée » | `cronexia-gta-front-v2\app\src\routes\components\cronexia\rights-employee\EmployeeRightsPage.svelte` | `valueField="id"`. Liste = exercices DCP distincts du journal |

Mes droits, fichiers associés :

- `cronexia-gta-front-v2\app\src\lib\graphql\ar-movement-instance\queries\arMovementInstancesByMatricule.ts` : `exerciseYear` et `status` sur `arExercise` (les dates étaient déjà chargées)
- `cronexia-gta-front-v2\app\src\routes\components\cronexia\rights-employee\employee-rights-dcp-movements.ts` : type du mouvement, `employeeRightsCurrentExerciseYear` lit l'année de fin d'acquisition
- `cronexia-gta-front-v2\app\src\routes\components\cronexia\rights-employee\employee-rights-page.ts` : liste des exercices DCP, id courant, mapping de l'id choisi vers `previous` / `current` / `next`
- Specs : `employee-rights-dcp-movements.spec.ts`, `employee-rights-page.spec.ts`

Le correctif mouvements reste sur `previous` / `current` / `next`. L'id choisi n'est retraduit que vers le voisin immédiat. Un id plus loin retombe sur `current`.

##### Seeds

Choix :

- Conserver les ids, les dates civiles et les journaux de mouvements (démo figée au 12/10/2027).
- Aligner `exerciseYear`, `code` et `name` sur l'année PO (fin d'acquisition). Les anciens codes partaient de l'année de début d'acquisition.
- Renommer les constantes d'année en rôles de la timeline démo (`CLOSED` / `OPEN` / `UPCOMING`), pas `CP_CURRENT_YEAR` : le catalogue a quatre années.
- Recalculer `labelShort` / `labelLong` à l'upsert.
- Upsert du catalogue en années décroissantes, pour éviter les collisions d'unicité pendant le +1.
- Showcase : la prise reste 01/06/2026 → 31/05/2027, donc l'année ouverte y est 2026, pas 2027.

Catalogue CP au 12/10/2027 :

| Rôle | Id | Année PO | Code | Nom |
| --- | --- | --- | --- | --- |
| Clos plus ancien | `…a50e-000000000001` | 2025 | `CP_EX_2025` | `cpExercise2025` |
| Clos | `…a50e-000000000002` | 2026 | `CP_EX_2026` | `cpExercise2026` |
| Ouvert | `…a50e-000000000003` | 2027 | `CP_EX_2027` | `cpExercise2027` |
| À venir | `…a50e-000000000004` | 2028 | `CP_EX_2028` | `cpExercise2028` |

Même décalage pour `DCPA_*` et `DRTT_*`.

Fichiers seeds :

- `cronexia-gta-back\app\prisma\seeds\absence-right\ar-exercise.seed.ts` : catalogue, constantes `CP_EXERCISE_CLOSED_OLDER_ID`, `CP_EXERCISE_CLOSED_ID`, `CP_EXERCISE_OPEN_ID`, `CP_EXERCISE_UPCOMING_ID`, `CP_OPEN_EXERCISE_YEAR = 2027`. `seedArExerciseForVersion` prend l'année UTC de fin d'acquisition.
- `cronexia-gta-back\app\prisma\schema\ar-exercise.prisma` : commentaire, année = fin d'acquisition.
- `cronexia-gta-back\app\prisma\seeds\absence-right\_absence-right-new-seeds-10-2026.md` : tableau 2025–2028, clos 2026, ouvert 2027.
- `cronexia-gta-back\app\prisma\seeds\absence-right\ar-movement-instance-maxime-drtt.seed.ts`, `ar-movement-instance-bob.seed.ts`, `ar-movement-instance-po.seed.ts` : `DRTT_OPEN_EXERCISE_YEAR = 2027`.
- `cronexia-gta-back\app\prisma\seeds\absence-right\absence-right.ts`, `cronexia-gta-back\app\prisma\seed-demo.ts`, `cronexia-gta-back\app\prisma\seed-demo-arte.ts` : ids clos / ouvert inchangés (`…0002` / `…0003`), constantes renommées.
- Commentaires DCP clos 2026 / ouvert 2027 : `ar-movement-instance-maxime-dcp-open.seed.ts`, `ar-resource-balance-maxime-dcp-closed.seed.ts`, seeds Bob / PO.
- `cronexia-gta-back\app\prisma\seeds-new\125-post-demo\showcase\demo-showcase-balances.seed.ts` : `SHOWCASE_DCP_OPEN_EXERCISE_YEAR` / `SHOWCASE_DRTT_OPEN_EXERCISE_YEAR` = 2026.
- Maps de noms CSV (fichiers CSV non lus) : `cpExercise2025` / `2026` / `2027` dans les six seeds d'exemple `ar-*-0{1,2,3}-example-1-annee-*.seed.ts`. Les maps de codes étaient déjà sur l'année PO.

`absence-right-OLD-BACKUP` et `utilities/plan.md` n'ont pas été modifiés.

##### Contrôle

Reset / seed (dev, et démo si showcase). Puis, depuis `cronexia-gta-front-v2\app` :

```bash
bun run test -- src/_utility/ar-exercise/exercise-display-number.spec.ts src/_utility/ar-exercise/exercise-short-label.spec.ts src/_utility/ar-exercise/exercise-long-label.spec.ts src/routes/components/cronexia/rights-employee/employee-rights-dcp-movements.spec.ts src/routes/components/cronexia/rights-employee/employee-rights-page.spec.ts
```

Navigateur : modal de génération, `/_dev/test/generate-absence-rights`, `/rights`. Libellé court visible, libellé long au survol de l'option.

#### Implémentation — libellé recommandé et pill de statut

Tranche : format recommandé par défaut sur `InputExercice` et `DisplayExercice`, pill de statut, recherche Svelecte sur le statut français.

##### Choix

- `labelSize` : `'short' | 'long' | 'recommanded'`. Défaut `'recommanded'`. L'orthographe `recommanded` est conservée.
- Format recommandé : `2026 · acquisition 2025-2026 · prise 2026-2027`. Calculé à partir des dates, comme les autres libellés.
- Court et long restent disponibles. En `short`, le survol affiche toujours le libellé long PO.
- Pill après le libellé : Clos (secondary), Ouvert (success), À venir (info). Statut inconnu ou vide : pas de pill.
- `isStatusDisplayed` : défaut `true` sur `InputExercice` et `DisplayExercice`. Les écrans ne passent pas cette prop, sauf le tableau des numéros d'exercice.
- Recherche Svelecte : le `labelField` contient le libellé visible et le statut français. Taper `Clos` filtre les exercices clos. Le statut reste dans la recherche même si la pill est masquée.
- Les trois sélecteurs branchés n'imposent plus `labelSize="short"`.
- `DisplayExercice` : plus de `labelSize="short"` sur le tableau admin et la synthèse RH individuelle.
- Tableau `/admin/exercise-numbers` : `isStatusDisplayed={false}` dans la colonne Libellé. Le statut reste dans la colonne Statut. Colonne Libellé à `25rem` pour le format recommandé.

##### Helpers et specs

Dossier : `cronexia-gta-front-v2\app\src\_utility\ar-exercise\`

| Fichier | Rôle |
| --- | --- |
| `exercise-recommended-label.ts` | `2026 · acquisition 2025-2026 · prise 2026-2027` |
| `exercise-recommended-label.spec.ts` | Exemple PO, repli numéro seul, dates absentes |
| `exercise-status-label.ts` | `closed` → Clos, `open` → Ouvert, `upcoming` → À venir |
| `exercise-status-label.spec.ts` | Trois statuts, trim, inconnu, vide |
| `exercise-display-number.ts` | `status` optionnel sur `ExerciseDisplayInput` |

Pas de spec de composant pour `InputExercice`, `DisplayExercice` ou `ExerciseStatusPill`. Specs sans import runtime `$typesGraphql`.

##### Composants

- `cronexia-gta-front-v2\app\src\routes\components\common\rights\ExerciseStatusPill.svelte` : enveloppe `Pill`, taille S, variante subtle.
- `cronexia-gta-front-v2\app\src\routes\components\common\form\exercise\InputExercice.svelte` : défaut `recommanded`, pill dans l'option et la valeur choisie, recherche avec statut.
- `cronexia-gta-front-v2\app\src\routes\components\common\rights\DisplayExercice.svelte` : mêmes défauts `labelSize` et `isStatusDisplayed`.

##### Données

`status` chargé puis recopié jusqu'à `DisplayExercice` :

- `cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\_dev\test\generate-absence-rights\+page.server.ts`
- `cronexia-gta-front-v2\app\src\lib\graphql\ar-resource-balance\queries\arResourceBalancesByMatricule.ts`
- `cronexia-gta-front-v2\app\src\lib\graphql\ar-resource-balance\queries\arResourceBalancesByMatricules.ts`
- `cronexia-gta-front-v2\app\src\lib\graphql\ar-movement-instance\queries\arMovementInstancesByMatricule.ts` (`exerciseYear` et `status`)
- `cronexia-gta-front-v2\app\src\lib\graphql\ar-movement-instance\queries\arMovementInstancesByMatricules.ts` (`exerciseYear` et `status`)
- Mappers : `employee-rights-balances.ts`, `employee-rights-dcp-movements.ts`, `employee-rights-page.ts`, `hr-individual-rights-kpis.ts`, `hr-individual-rights-exercises.ts`, `balance-rows-from-movements.ts`
- Specs d'égalité : `employee-rights-balances.spec.ts`, `employee-rights-dcp-movements.spec.ts`, `hr-individual-rights-kpis.spec.ts`, `hr-individual-rights-exercises.spec.ts`, `balance-rows-from-movements.spec.ts`

##### Écrans

| Écran | Fichier | Affichage |
| --- | --- | --- |
| Modal Générer les droits | `ExerciseNumbersGenerateModal.svelte` | `InputExercice` défaut recommandé + pill |
| Dev génération des droits | `generate-absence-rights/+page.svelte` | idem |
| Mes droits, Période affichée | `EmployeeRightsPage.svelte` | idem. Filtre période `28rem` |
| Mes droits, carte CP | `EmployeeRightsBalanceSummary.svelte` | `DisplayExercice` recommandé + pill. CSS : la pill reste sur la même ligne |
| Tableau numéros d'exercice | `ExerciseNumbersArrayTr.svelte`, `ExerciseNumbersArray.svelte` | Libellé recommandé, sans pill. Colonne `25rem` |
| Synthèse RH individuelle | `HrIndividualRightsSynthesisRow.svelte` | recommandé + pill |
| Journal RH individuel | `HrIndividualRightsMovements.svelte` | recommandé + pill |
| Droits équipe, en-tête de colonne | `TeamRightsPage.svelte` | recommandé + pill quand toute l'équipe visible partage le même exercice |

##### Contrôle

Depuis `cronexia-gta-front-v2\app` :

```bash
bun run test -- src/_utility/ar-exercise/exercise-recommended-label.spec.ts src/_utility/ar-exercise/exercise-status-label.spec.ts src/routes/components/cronexia/rights-employee/employee-rights-balances.spec.ts src/routes/components/cronexia/rights-employee/employee-rights-dcp-movements.spec.ts src/routes/components/cronexia/rights-hr-individual/hr-individual-rights-kpis.spec.ts src/routes/components/cronexia/rights-hr-individual/hr-individual-rights-exercises.spec.ts src/routes/components/cronexia/rights-hr-individual/balance-rows-from-movements.spec.ts
```

Navigateur : modal de génération, `/_dev/test/generate-absence-rights`, `/rights`. Libellé recommandé, pill sur l'option et la valeur choisie, taper `Clos` filtre les exercices clos. Carte Mes droits, synthèse et journal RH individuel : recommandé + pill. Tableau des numéros d'exercice : libellé recommandé, statut seulement dans la colonne Statut.

### Composant d'affichage d'exercice DisplayExercice normalisé

Pour les mêmes raisons

1. S'il n'existe pas déjà, créer un composant normalisé `DisplayExercice` dans cronexia-gta-front-v2\app\src\routes\components\common\rights
  - Une propriété labelSize, enum 'short'|'long', default 'long'
  - Pour les labels courts, conserver le format long au survol.
2. Appliquer le sélecteur dans l'ensemble des pages concernées

