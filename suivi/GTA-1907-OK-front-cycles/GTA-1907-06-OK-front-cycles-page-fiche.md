# Page fiche — catalogue des cycles

Brief d'exécution front. Découpage : [GTA-1907-01](./GTA-1907-01-front-cycles.md). Données : [04](./GTA-1907-04-front-cycles-donnees.md). Accueil : [05](./GTA-1907-05-front-cycles-page-accueil.md).

Coquille de la fiche. Les champs des deux onglets restent les briefs 07, 08 et 09. Le panneau sous le tableau de l'accueil ne gagne pas de route.

---
---
---

## Routes

Sous `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/cycles/`.

| URL | Dossier |
| --- | --- |
| `/admin/cycles/{code}` | `(fiche)/[code]/` |
| `/admin/cycles/new` | `(fiche)/new/` |

`new` est un dossier à part. Un cycle dont le code serait `new` ne passe pas par cette page. Le code dans l'adresse est encodé comme sur l'accueil (`encodeURIComponent`).

`(fiche)` est un groupe : les URL ne changent pas. Son layout enveloppe `new/` et `[code]/`, pas `cycles/+page.svelte`. Le formulaire y reste monté. Passer de `/new` à `/{code}` ne remonte pas la page, et l'onglet actif ne revient pas à zéro.

Pas de `cycles/+layout.server.ts`. Ce layout envelopperait aussi l'accueil, qui ne recharge pas la palette (brief 05).

`page-config.ts` couvre déjà `/admin/cycles` et ce qui suit (titre « Catalogue des cycles », bouton « Ajouter un cycle »). On n'y ajoute pas de motif.

---
---
---

## Chargement

Le load partagé (liste des cycles, horaires catalogue, palette, références) est celui du groupe `(fiche)`. `[code]/+page.server.ts` ajoute la fiche. `new/` sans query n'appelle pas par code. `new/?duplicate={code}` appelle `GET /api/cycles/catalog?code=` comme la fiche : la liste n'a pas l'historique des paramètres. Code inconnu : « Cycle introuvable. »

Fiche. `GET /api/cycles/catalog?code=`. Le corps utile est `data.cycle`, puis `toCatalogCycle`, avec les horaires de `GET /api/schedules/catalog`. `frozenMessage` est gardé à côté du brouillon. Il ne passe pas par `toCatalogCycle`. Absent ou vide : null. Un code inconnu lève Prisma `P2025` sans erreur Cronexia : `handleGraphQLResponse` répond `{ success: true, data: [] }`, sans `message`. `data.cycle` absent (ce tableau vide compris) est l'écran d'erreur, même phrase locale : « Cycle introuvable. » `success` faux, ou appel sans JSON : `message`, ou le message de l'exception. Dans les deux cas, un retour vers `/admin/cycles`. Pas de formulaire, pas de brouillon vide. `/new` n'a pas de `frozenMessage`.

Création. Brouillon posé tel quel, pas via `toCatalogCycle` : cette fonction attend la forme API. Pas non plus `cycleParametersFixture`.

| Champ | Départ |
| --- | --- |
| `code`, `labelShort`, `labelLong` | vides |
| `group` | `Tous` |
| `color` | `resolveCycleColor(undefined)`, donc `#24591C` |
| `scheduleCodes` | `[]` |
| `managements` | `['ALL']`. Rien ne contraint une composition vide. Ces modalités ne sont pas envoyées (brief 04) |
| `parameters` | `{}` |
| `active` | `true` (pas de colonne en base, brief 04) |

Les deux pages chargent aussi :

- la liste, `data.cycles`, pour le sélecteur (code, libellé court). Tri : code croissant, le même que le tableau. Pas l'ordre de l'API. Échec de la liste : sélecteur vide, la fiche reste si `data.cycle` est là ;
- les horaires, `data.schedules` de `GET /api/schedules/catalog`, chacun par `toCatalogSchedule`. Composition, couleurs, durées, modalités déduites. Échec : liste vide, la fiche s'ouvre ;
- la palette, `loadSelectorPalette`. L'accueil ne la charge plus. Échec : rangs vides, la fiche s'ouvre ;
- les références, `GET /api/cycle-references` (`code`, `fieldname`, `type`). Échec : tableau vide, la fiche s'ouvre. L'onglet paramètres est le brief 09 ;
- les plafonds de longueur, déjà `stringMaxLengths(page.data.cronexiaConfig)` dans le layout. Pas d'appel en plus. Le `maxlength` est posé par le brief 04.

---
---
---

## Navigation

Le formulaire actuel (`CycleCatalogForm.svelte`) reste l'écran. On ne crée pas un second sélecteur.

- Retour « Catalogue des cycles » : `/admin/cycles`.
- `ScheduleCatalogPicker` (`MdOutlinedSvelecte` déjà en place). Pas un svelecte neuf.
- Précédent et suivant suivent la liste triée par code. Le compteur `n / total` reste.
- Création : pas de sélecteur, pas de précédent / suivant (`position` null), titre « Nouveau cycle ».

Changer de cycle, revenir au catalogue, ouvrir « Ajouter », dupliquer, ou quitter la page par le menu alors que le brouillon est sale : la modale déjà dans `CycleCatalogPage` (« Quitter sans enregistrer ? »). Trois issues : rester, quitter sans enregistrer, enregistrer et quitter. Une fiche qui ne peut pas être enregistrée ne part pas : on reste dessus.

Enregistrer et quitter n'enchaîne le catalogue, le sélecteur ou les flèches qu'après un enregistrement réussi. Un échec laisse la fiche ouverte. La navigation en attente reste.

`beforeNavigate` annule la navigation le temps de cette modale, comme `AdminUserRights`. Le bandeau d'outils et le sélecteur passent par la même fonction.

Après une création réussie, l'adresse devient `/admin/cycles/{code}` du code enregistré. Un code modifié sur une fiche existante met l'adresse à jour au même moment. Ce changement n'enchaîne pas un load qui remplacerait le brouillon. La ligne enregistrée est insérée ou remplacée dans la liste en mémoire, puis la liste est retriée, pour que précédent, suivant et le compteur la comptent. Cette copie est `$state.snapshot` du brouillon enregistré. Pas `structuredClone` : les paramètres et `scheduleCodes` sont du `$state`, et `structuredClone` plante (`DataCloneError`). Le `goto` ne part alors jamais. L'update cible `where: { id: idCycle }` (`id` est le champ GraphQL), pas le code affiché dans l'URL.

Dupliquer depuis la fiche copie le cycle ouvert dans un brouillon de création, sans mutation. Sale : la copie part de la dernière version enregistrée. Code `${code}_2`, libellés suffixés ` (copie)`, composition et paramètres repris. Le brouillon est déjà sale. L'adresse devient `/admin/cycles/new`, sans query. L'enregistrement est le create du brief 04. Un code trop long pour le plafond est refusé par l'API. Ce brief ne le tronque pas.

Dupliquer depuis le tableau (brief 05) ouvre `/admin/cycles/new?duplicate={code}`. Le layout pose la même copie, déjà sale. Le goto `/new` sans query ne vide pas une copie déjà en mémoire.

---
---
---

## Barre d'outils

Le comportement est accroché par la fiche (`attachPageBehavior`), et retiré dans `onDestroy`. L'accueil garde le sien.

`formActions` : `create`, `save` seulement quand Enregistrer est présent, `cancel` sur une fiche sale ou une création, `delete` sur une fiche existante qui n'est pas l'écran d'erreur. Pas `edit` : un handler `null` laisserait le bouton, grisé. `onDuplicate` est posé hors `/new` : Dupliquer n'est pas une `formAction`. Sur `/new`, Créer et Dupliquer sont masqués. `formState.isCreateMode` est vrai sur `/new`, pour que Annuler reste actif sur une création jamais modifiée. `/new` et « Cycle introuvable. » n'ont pas Supprimer.

| Action | Fiche |
| --- | --- |
| Créer | `/admin/cycles/new`, avec la garde du brouillon sale. Masqué sur `/new` |
| Modifier | absente. La fiche est déjà en édition |
| Enregistrer | présent seulement si le brouillon est sale, le code est renseigné, le code n'est pas celui d'un autre cycle de la liste, et la composition a au moins un horaire |
| Annuler | si le brouillon est sale : modale « Annuler les modifications ? », puis retour à la dernière version enregistrée. Création jamais modifiée : retour au catalogue |
| Supprimer | fiche existante seulement. Pas sur `/new`, pas sur « Cycle introuvable. ». `frozenMessage` renseigné : le bouton reste, grisé, le survol est cette phrase (`deleteDisabledReason`). Pas de modale. Sinon : modale « Supprimer ce cycle ? ». Confirmer : `POST /api/cycles/catalog/delete`, puis `/admin/cycles`. Le serveur refuse encore un cycle affecté. La composition et les valeurs d'historique partent avec le cycle (brief 04). Les affectations aux ressources ne partent pas. Échec : le message reste, on ne quitte pas |
| Dupliquer | la copie décrite plus haut. Masqué sur `/new` |
| Exporter | absent |

Enregistrer appelle create ou update du brief 04. Create : `POST /api/cycles/catalog`, corps `{ params }`. Update : `POST /api/cycles/catalog/update`, corps `{ where, data }`. Succès : `data.createCycle` ou `data.updateCycle`. On en reprend `idCycle` et les scalaires d'en-tête. `scheduleCodes` et `parameters` du brouillon restent : la réponse de `updateCycle` ne contient pas les rangs ni les valeurs recréés ensuite. Ce brouillon fusionné est la base de comparaison. Le témoin « Enregistré » s'affiche. Échec : le message de l'API reste affiché, le brouillon n'est pas écrasé. `CRO_STR_000000001` n'est pas réécrit.

Les deux onglets sont déjà dans le formulaire : « Général et composition », « Paramètres à historique ». Ce brief ne décrit pas leurs champs. L'onglet actif reste celui en cours quand on enregistre.

---
---
---

## Hors de ce brief

- Tuiles : [03](./GTA-1907-03-front-cycles-composants-reutilisables.md).
- Queries, mapper, routes catalogue : [04](./GTA-1907-04-front-cycles-donnees.md).
- Liste, filtres, cookies, panneau sans route : [05](./GTA-1907-05-front-cycles-page-accueil.md).
- Identification, indicateurs, aperçu, `maxlength` déjà posé par le brief 04 : brief 07.
- Composition à l'écran : brief 08. Paramètres à historique : brief 09.
- Suppression de `_dev/integration/cycles` : brief 10.

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

Pas de spec de page. Si une fonction pure est extraite (brouillon vide, décision de quitter, fusion de la réponse, copie), sa spec est à côté du fichier, dans la CI, sans `$typesGraphql`, sans `vi.mock`, sans copie d'enum. La décision Supprimer est la fonction fiche de `cycle-delete-offer.ts`. Sa spec est le brief 05. On n'en ajoute pas une seconde.

Le brouillon vide a `scheduleCodes: []`, `parameters: {}` et `managements: ['ALL']`. La fusion garde `scheduleCodes` et `parameters` du brouillon. La copie pose le suffixe `_2` et ` (copie)`, et reste un brouillon de création. `catalogDuplicateUrl` et `catalogDuplicateKey` sont couverts dans `catalog-fiche-url.spec.ts`.

Une spec qui charge malgré tout un enum runtime depuis `$typesGraphql` s'ajoute en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
