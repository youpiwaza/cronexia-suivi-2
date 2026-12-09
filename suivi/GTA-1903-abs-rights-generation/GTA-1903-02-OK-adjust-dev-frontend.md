# GTA-1903 — Ajustement des pages DEV (front)

Plan à relire avant tout code. Le schéma, le module `ArLegislationLine`, les requêtes GraphQL et les routes API sont déjà en place. Ce lot ne les recrée pas. Il met à jour les pages DEV qui lisent encore l'ancienne forme, puis ajoute l'écran DEV manquant.

Source : [GTA-1903-01](GTA-1903-01-OK-abs-rights-generation---database-upgrade.md).

## Deux pages législation

- [`/admin/legislation`](../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation/+page.svelte) est le visuel PO. Fixture, « toutes populations » seulement. On ne la modifie pas.
- [`/admin/legislation2`](../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/legislation2/+page.svelte) est la page DEV. Même famille de composants, dossier [legislation2](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2). Elle ajoute l'axe population, un seuil, des limites de prise, des soldes minimum et une simulation. Le chargement et « Enregistrer » sont encore un brouillon local (`legislation-mock.ts`). Le modèle back existe : cet onglet de décompte se branche dans une étape dédiée.

Le CRUD sous `_dev/test` reste un écran séparé, plus proche du tableau PO (ordre, droit, exercice consommé, limite N+1, population). Il ne remplace pas `legislation2`.

## Déjà aligné, à ne pas réécrire

- CRUD exercice [`/_dev/test/exercise`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/exercise/[[code]]/+page.svelte>) : `exerciseYear`, `referenceDate`, `resolvedTakeOpeningDate` sont déjà dans [ArExerciseForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-exercise/ArExerciseForm.svelte) et [ArExerciseDetails.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-exercise/ArExerciseDetails.svelte).
- Requête fiche droit [absenceRight.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/absence-right/queries/absenceRight.ts) : `arExercises`, `exerciseYear`, `isDefault`.
- Routes API législation sous `routes/api/ar-legislation-line` et `routes/api/ar-legislation-lines`.
- `ArPriority` n'a pas changé. [`/_dev/test/ar-priority`](../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/ar-priority/+page.svelte) reste tel quel.
- Mouvement, instance et solde gardent une relation `arExercise` au singulier : une ligne pointe vers un exercice. Les requêtes `*ByMatricule` lues par les écrans RH ne sont pas touchées.

## Hors de ce lot

- [`/admin/right/code`](<../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/right/code/[[code]]/+page.svelte>) et tout le dossier [rights-admin-config](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config). Sa fixture écrit encore `version.arExercise`. Ce champ n'existe plus sur `ArVersionModel` : le typecheck de ce dossier reste en erreur. On ne le corrige pas ici.
- `/admin/legislation` et le dossier [legislation](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation). Le mock partagé [legislation-mock.ts](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/legislation/legislation-mock.ts) et [legislation-lines.ts](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/legislation/legislation-lines.ts) restent la source du PO. On n'y change pas la forme `LegislationLine`.
- Écrans RH, salarié, collectif.
- Re-génération en cascade, initialisation qui remplit `referenceDate` et `resolvedTakeOpeningDate`, seeds, reset de stack.
- Glisser-déposer sur le nouveau CRUD `_dev/test` : l'ordre s'y saisit. `legislation2` a déjà le glisser-déposer ; l'enregistrement persiste `order`.
- Onglets `legislation2` absents du schéma : « Limites de prise », « Soldes minimum », simulation, seuil de ligne, unité « Décompte en ». Ils restent en brouillon local.

```mermaid
flowchart LR
  subgraph inScope [Pages touchees]
    Fiche["absence-rights"]
    Gen["generate-absence-rights"]
    Exo["exercise"]
    Leg["ar-legislation-lines nouveau"]
    Leg2["admin/legislation2"]
    Code2["admin/right/code2"]
  end
  subgraph untouched [Non modifies]
    Code["admin/right/code"]
    LegPo["admin/legislation"]
  end
  Fiche --> VersionSection
  Code2 --> VersionSection
  Code --> PopulationsShared
  Fiche --> PopulationsShared
  Code2 --> PopulationsShared
```

`VersionPopulationsSection` est partagé avec `/admin/right/code`. La pastille « Population par défaut » ne s'affiche que si `isDefault` est vrai. La fixture de `code` ne pose pas ce booléen : son rendu ne change pas. On ne modifie pas son formulaire.

## Step 1 — Ce fichier

Relecture de ce document. Le code commence à l'étape 2, une fois le texte accepté.

## Step 2 — Exercices d'une version

[VersionExerciseSection.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/VersionExerciseSection.svelte) lit `arVersion.arExercise`, qui n'existe plus. Consommateurs, tous dans le périmètre : [AbsenceRightDetails.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/AbsenceRightDetails.svelte) et [AdminRightConfigForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config2/AdminRightConfigForm.svelte) de code2.

- Lire `arVersion.arExercises`, tri croissant sur `exerciseYear`.
- Une carte par exercice : code, libellé, année, quatre bornes, `referenceDate`, `resolvedTakeOpeningDate`.
- Aucun exercice : la section le dit, elle ne disparaît pas en silence.

Fixture code2, [admin-right-config-fixture.ts](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-admin-config2/admin-right-config-fixture.ts) :

- `version.arExercises = [exercice]` à la place de `version.arExercise`.
- Chaque exercice reçoit `exerciseYear` (2025, 2026, 2027 selon les seeds déjà dans la fixture).
- `buildAdminRightConfigSummary` lit l'exercice de cette liste (le plus grand `exerciseYear`), à la place de `version.arExercise`.
- Les trois versions du select restent. On ne les fusionne pas.

## Step 3 — Population par défaut

Dans [VersionPopulationsSection.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/VersionPopulationsSection.svelte), afficher « Population par défaut » quand `target.isDefault === true`. Lecture seule : les interrupteurs de cette section ne sont pas persistés.

Fixture code2 : `isDefault: true` sur la première cible de chaque version, `false` sur la seconde. La requête fiche droit envoie déjà le champ.

## Step 4 — Génération par année

[`generate-absence-rights/+page.server.ts`](../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/generate-absence-rights/+page.server.ts) interroge encore `arExercise` sur la version. La requête GraphQL casse.

- Remplacer par `arExercises` (id, code, name, libellés, quatre bornes, `exerciseYear`, `referenceDate`, `resolvedTakeOpeningDate`).
- [`+page.svelte`](../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/generate-absence-rights/+page.svelte) : select d'année. Une seule ligne : elle est prise. Plusieurs : `exerciseYear` est requis (même règle que `CRO_AR_000000015`). Préselectionner la plus grande année.
- Le POST vers `/api/absence-right/generate` envoie `exerciseYear`. Le endpoint le transmet déjà.
- [resolve-exercise-boundary-dates.ts](../../../cronexia-gta-front-v2/app/src/routes/functions/cronexia/absence-right/generation/resolve-exercise-boundary-dates.ts) prend l'exercice choisi, à la place de `arVersion.arExercise`.

Helper pur, sans import de `$typesGraphql` : `pickArExercise(exercises, exerciseYear)` à côté de ce fichier. Zéro exercice : null. Un seul sans année : celui-là. Plusieurs sans année : null. Année demandée absente : null.

## Step 5 — Rattacher un exercice à une version

Le formulaire exercice n'envoie pas `arVersion`. Le schéma autorise `arVersionId` null, et `@@unique([arVersionId, exerciseYear])` ne distingue pas deux null.

- [ArExerciseForm.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-exercise/ArExerciseForm.svelte) : champ optionnel `idArVersion` (texte, déjà connu de la fiche droit).
- [create/+server.ts](../../../cronexia-gta-front-v2/app/src/routes/api/ar-exercise/create/+server.ts) et [update/+server.ts](../../../cronexia-gta-front-v2/app/src/routes/api/ar-exercise/update/+server.ts) : `connect` / `disconnect` sur `arVersion` quand l'id est fourni ou vidé.
- La fiche affiche déjà la version. Ajouter `exerciseYear` dans le lien affiché s'il manque.

## Step 6 — Année sur les fiches DEV mouvement et solde

Relation inchangée. Ajouter `exerciseYear` à la sélection `arExercise` de :

- [arMovementInstance.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-movement-instance/queries/arMovementInstance.ts)
- [arResourceBalance.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-resource-balance/queries/arResourceBalance.ts)

Et l'afficher à côté du code dans [ArMovementInstanceDetails.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-movement-instance/ArMovementInstanceDetails.svelte) et [ArResourceBalanceDetails.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/ar-resource-balance/ArResourceBalanceDetails.svelte). Ces fiches ne sont montées que par les pages `_dev/test`. Ne pas modifier `arMovementInstancesByMatricule` ni `arResourceBalancesByMatricule`.

## Step 7 — CRUD DEV législation

Nouvelle route [`/_dev/test/ar-legislation-lines`](../../../cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/test/ar-legislation-lines/+page.svelte). Le catch-all `/_dev` est déjà `SUPER_ADMIN` dans [page-rights-config.ts](../../../cronexia-gta-front-v2/app/src/routes/functions/common/auth/page-rights-config.ts).

- Load : `GET /api/ar-legislation-lines`.
- Compléter [arLegislationLines.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-legislation-line/queries/arLegislationLines.ts) et [arLegislationLine.ts](../../../cronexia-gta-front-v2/app/src/lib/graphql/ar-legislation-line/queries/arLegislationLine.ts) avec `arVersion { arRights { code labelShort } }`, pour afficher le droit comme le PO. Ces requêtes ne sont lues par aucun écran PO.
- Liste groupée par événement, tri `order` croissant. Colonnes : ordre, droit, libellé de ligne, exercice relatif (`nMinus1`, `n`, `nPlus1`), population (`null` = « Toutes populations »), `fromMonth` et `maxDays` seulement utiles en N+1.
- Formulaire latéral : description, `relativeExercise`, `order`, événement (code), version (`idArVersion`), population optionnelle (vide = toutes), `fromMonth`, `maxDays`.
- Create / update / delete via les routes API déjà écrites. Le message du back (doublon « toutes populations » sur le même événement, la même version et le même enum) s'affiche tel quel.
- Lien dans [QuickLinks.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/absence-right/QuickLinks.svelte).

Pas de seuil, pas de simulation, pas de soldes minimum : absents du schéma. Ces blocs vivent sur `legislation2` et y restent locaux (étape suivante).

## Step 8 — Brancher `/admin/legislation2`

Page DEV. Fichiers du dossier [legislation2](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2) seulement, plus un mapper neuf à côté. [LegislationDecompteOrder.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2/LegislationDecompteOrder.svelte) charge `LEGISLATION_EVENTS` et `saveChanges` ne fait qu'un `notifyInfo` (« back à brancher »).

Onglet « Ordre de décompte » :

- Au chargement, `GET /api/ar-legislation-lines`. La requête enrichie à l'étape 7 (`arRights`) sert ici aussi.
- Grouper par `event.code`. Onglets population : « Toutes populations » quand `population` est null, puis un onglet par population réellement présente sur l'événement. Le couple en dur `LEGISLATION_POPULATIONS` ne fixe plus la liste.
- Mapper vers le brouillon déjà affiché : `relativeExercise` `nMinus1` / `n` / `nPlus1` vers les libellés N-1 / N / N+1 ; `fromMonth` et `maxDays` vers l'anticipation N+1 ; `order` ; droit = `arVersion.arRights.code` ; `description` si le tableau a une colonne libellé.
- « Enregistrer » envoie les créations, mises à jour et suppressions via `/api/ar-legislation-line/create`, `update` et `delete`. Un glisser-déposer déjà présent réécrit `order` (pas de 10) dans ces updates.
- Une ligne nouvelle sur l'onglet « Toutes populations » part sans `populationId`. Une ligne sur un onglet nommé envoie l'id de cette population.
- Le seuil (`threshold`) n'a pas de colonne. Il reste dans le brouillon de l'écran et n'est pas envoyé.
- « Ajouter une population » reste désactivé : pas de catalogue population sur cet écran dans ce lot. Les populations déjà en base apparaissent comme onglets.

Hors de cette étape, inchangés dans `legislation2` :

- [LegislationTakeLimits.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2/LegislationTakeLimits.svelte)
- [LegislationMinBalances.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2/LegislationMinBalances.svelte)
- [LegislationSimulation.svelte](../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/legislation2/LegislationSimulation.svelte)
- le select « Décompte en »

Mapper dans un fichier propre à `legislation2` (chaînes en entrée et en sortie). Ne pas élargir `LegislationLine` du mock partagé : `/admin/legislation` l'utilise encore.

## Step 9 — Tests

Règle : [instructions-tests-unitaires.md](../../../cronexia-gta-front-v2/instructions-tests-unitaires.md).

- Spec de `pickArExercise` à côté du helper. Aucun import de `$typesGraphql`, ni dans le helper ni dans la spec. Elle reste dans la CI.
- Libellés législation (population nulle, exercice relatif) dans un fichier `.ts` qui prend des chaînes, pas l'enum généré. Spec au même endroit, hors `test.exclude`.
- Mapper `legislation2` (ligne API vers brouillon, brouillon vers corps create/update) : même règle, spec à côté du fichier, sans `$typesGraphql`.
- Si une spec charge malgré tout un source qui importe un enum depuis `$typesGraphql`, l'ajouter en fin de `test.exclude` dans [vite.config.ts](../../../cronexia-gta-front-v2/app/vite.config.ts). Pas de `vi.mock('$typesGraphql')`, pas de copie d'enum.
- L'agent ne lance pas les tests. À jouer depuis `cronexia-gta-front-v2/app` : `bun run test` sur les nouvelles specs.

## Ordre

1. Ce fichier, relecture.
2. Section exercices + fixture code2.
3. Pastille `isDefault`.
4. Page de génération + helper.
5. Rattachement version sur le CRUD exercice.
6. `exerciseYear` sur les fiches DEV mouvement et solde.
7. CRUD législation sous `_dev/test`.
8. Onglet décompte de `/admin/legislation2` branché sur l'API.
9. Specs, puis passage manuel des tests.
