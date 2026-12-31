# Page fiche — catalogue des horaires

Brief d'exécution front. Découpage : [GTA-1906-01](./GTA-1906-01-front-schedules.md). Données : [04](./GTA-1906-04-front-schedules-donnees.md). Accueil : [05](./GTA-1906-05-front-schedules-page-accueil.md).

Coquille de la fiche. Les champs des trois onglets restent les briefs 07, 08 et 09. Le panneau sous le tableau de l'accueil ne gagne pas de route.

---
---
---

## Routes

Sous `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/schedules/`.

| URL | Dossier |
| --- | --- |
| `/admin/schedules/{code}` | `(fiche)/[code]/` |
| `/admin/schedules/new` | `(fiche)/new/` |

`new` est un dossier à part. Un horaire dont le code serait `new` ne passe pas par cette page. Le code dans l'adresse est encodé comme sur l'accueil (`encodeURIComponent`).

`(fiche)` est un groupe : les URL ne changent pas. Son layout enveloppe `new/` et `[code]/`, pas `schedules/+page.svelte`. Le formulaire y reste monté. Passer de `/new` à `/{code}` ne remonte pas la page, et l'onglet actif ne revient pas à zéro.

Pas de `schedules/+layout.server.ts`. Ce layout envelopperait aussi l'accueil, qui ne recharge pas la palette ni les types de plage (brief 05).

`page-config.ts` couvre déjà `/admin/schedules` et ce qui suit (titre « Catalogue des horaires », bouton « Ajouter un horaire »). On n'y ajoute pas de motif.

---
---
---

## Chargement

Le load partagé (liste, palette, types de plage, ids de modalités) est celui du groupe `(fiche)`. `[code]/+page.server.ts` ajoute la fiche. `new/` sans query n'appelle pas par code. `new/?duplicate={code}` appelle `GET /api/schedules/catalog?code=` comme la fiche : la liste n'a pas les enfants. Code inconnu : « Horaire introuvable. »

Fiche. `GET /api/schedules/catalog?code=`. Le corps utile est `data.schedule`, puis `toCatalogSchedule`. Un code inconnu lève Prisma `P2025` sans erreur Cronexia : `handleGraphQLResponse` répond `{ success: true, data: [] }`, sans `message`. `data.schedule` absent (ce tableau vide compris) est l'écran d'erreur, même phrase locale : « Horaire introuvable. » `success` faux, ou appel sans JSON : `message`, ou le message de l'exception. Dans les deux cas, un retour vers `/admin/schedules`. Pas de formulaire, pas de brouillon vide.

Création. Brouillon posé tel quel, pas via `toCatalogSchedule` : `managementsFromRaw` transformerait une liste vide en `['ALL']`, et toutes les modalités seraient cochées.

| Champ | Départ |
| --- | --- |
| `code`, `labelShort`, `labelLong` | vides |
| `kind` | `WORK` |
| `group` | `Tous` |
| `clockings` | `[]` |
| `managements` | `[]` |
| `color` | `resolveScheduleColor(undefined, 'work')`, puis le même swatch que le mapper |
| `ranges` | `[]` |
| `parameters` | `{}` |
| `active` | `true` (pas de colonne en base, brief 04) |

Des pointages vides s'affichent « Géré par jour » (`scheduleDefinitionMode`). Ce brief n'y touche pas.

Les deux pages chargent aussi :

- la liste, `data.schedules`, pour le sélecteur (code, libellé court, type, couleur). Tri : `sortRows`, colonne `code`, croissant, le même que le tableau. Pas l'ordre de l'API. Échec de la liste : sélecteur vide, la fiche reste si `data.schedule` est là ;
- la palette, `loadSelectorPalette`, comme la page cycles. L'accueil ne la charge plus. Échec : rangs vides, la fiche s'ouvre ;
- les types de plage, `GET /api/schedule-shift-types`, comme la démo couleurs. Échec : tableau vide, la fiche s'ouvre ;
- les plafonds de longueur, déjà `stringMaxLengths(page.data.cronexiaConfig)` dans le layout. Pas d'appel en plus ;
- les ids des modalités, `data.resourceEnum.resourceEnumStrVals` (`idResourceEnumStrVal`, `value`) sur la requête de liste. L'accueil ignore ce champ.

---
---
---

## Navigation

Le formulaire actuel (`ScheduleCatalogForm.svelte`) reste l'écran. On ne crée pas un second sélecteur.

- Retour « Catalogue des horaires » : `/admin/schedules`.
- `ScheduleCatalogPicker` (`MdOutlinedSvelecte` déjà en place). Pas un svelecte neuf.
- Précédent et suivant suivent la liste triée par code. Le compteur `n / total` reste.
- Création : pas de sélecteur, pas de précédent / suivant (`position` null), titre « Nouvel horaire ».

Changer d'horaire, revenir au catalogue, ouvrir « Ajouter », dupliquer, ou quitter la page par le menu alors que le brouillon est sale : la modale de `CycleCatalogPage` (« Quitter sans enregistrer ? »). Elle n'est pas sur le formulaire horaire. Trois issues : rester, quitter sans enregistrer, enregistrer et quitter. Une fiche qui ne peut pas être enregistrée ne part pas : on reste dessus.

`beforeNavigate` annule la navigation le temps de cette modale, comme `AdminUserRights`. Le bandeau d'outils et le sélecteur passent par la même fonction.

Après une création réussie, l'adresse devient `/admin/schedules/{code}` du code enregistré. Un code modifié sur une fiche existante met l'adresse à jour au même moment. Ce changement n'enchaîne pas un load qui remplacerait le brouillon. La ligne enregistrée est insérée ou remplacée dans la liste en mémoire, puis la liste est retriée, pour que précédent, suivant et le compteur la comptent. L'update cible `where: { id: idSchedule }` (`id` est le champ GraphQL), pas le code affiché dans l'URL.

Dupliquer depuis la fiche copie l'horaire ouvert dans un brouillon de création, sans mutation. Sale : la copie part de la dernière version enregistrée. Code `${code}_2`, libellés suffixés ` (copie)`, plages et paramètres repris, ids d'enfants retirés (l'enregistrement d'un update les comparerait à la source). Le brouillon est déjà sale. L'adresse devient `/admin/schedules/new`, sans query. L'enregistrement est le create du brief 04. Un code trop long pour le plafond est refusé par l'API. Ce brief ne le tronque pas.

Dupliquer depuis le tableau (brief 05) ouvre `/admin/schedules/new?duplicate={code}`. Le layout pose la même copie, déjà sale. Le goto `/new` sans query ne vide pas une copie déjà en mémoire.

---
---
---

## Barre d'outils

Le comportement est accroché par la fiche (`attachPageBehavior`), et retiré dans `onDestroy`. L'accueil garde le sien.

`formActions` : `create`, `save` seulement quand Enregistrer est présent, `cancel` sur une fiche sale ou une création. Pas `edit`, pas `delete` : un handler `null` laisserait le bouton, grisé. `onDuplicate` est posé hors `/new` : Dupliquer n'est pas une `formAction`. Sur `/new`, Créer et Dupliquer sont masqués. `formState.isCreateMode` est vrai sur `/new`, pour que Annuler reste actif sur une création jamais modifiée.

| Action | Fiche |
| --- | --- |
| Créer | `/admin/schedules/new`, avec la garde du brouillon sale. Masqué sur `/new` |
| Modifier | absente. La fiche est déjà en édition |
| Enregistrer | présent seulement si le brouillon est sale, le code est renseigné, les pointages sont valides (`scheduleClockingsValid`) et les plages aussi (`scheduleRangesValid`) |
| Annuler | si le brouillon est sale : modale « Annuler les modifications ? », puis retour à la dernière version enregistrée. Création jamais modifiée : retour au catalogue |
| Dupliquer | la copie décrite plus haut. Masqué sur `/new` |
| Supprimer, Exporter | absents |

Enregistrer appelle create ou update du brief 04. Create : `POST /api/schedules/catalog`, corps `{ params }`. Update : `POST /api/schedules/catalog/update`, corps `{ where, data }`. Succès : `data.createSchedule` ou `data.updateSchedule`. On en reprend l'id et les champs d'en-tête (ceux que `toScheduleInput` envoie, plus les `calc_*` renvoyés). `ranges` et `parameters` du brouillon restent : la sélection de la mutation s'arrête à `timeManagementMethods`, et passer la réponse dans `toCatalogSchedule` viderait les deux onglets. Les plages et les paramètres s'enregistrent aux briefs 08 et 09. Ce brouillon fusionné est la base de comparaison. Le témoin « Enregistré » s'affiche. Échec : le message de l'API reste affiché, le brouillon n'est pas écrasé. `CRO_STR_000000001` n'est pas réécrit.

Les trois onglets sont déjà dans le formulaire : « Général et pointages », « Plages et événements », « Paramètres à historique ». Ce brief ne décrit pas leurs champs. L'onglet actif reste celui en cours quand on enregistre.

---
---
---

## Hors de ce brief

- Tuiles, pastille, frise : [03](./GTA-1906-03-front-schedules-composants-reutilisables.md).
- Queries, mapper, routes catalogue : [04](./GTA-1906-04-front-schedules-donnees.md).
- Liste, filtres, cookies, panneau sans route : [05](./GTA-1906-05-front-schedules-page-accueil.md).
- Champs, disables, `maxlength` déjà posé par le brief 04 : brief 07.
- Plages à l'écran, et leur enregistrement : brief 08. Paramètres à historique, et leur enregistrement : brief 09.
- Suppression de `_dev/integration/schedules` : brief 10.

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

La garde d'enregistrement réutilise `scheduleClockingsValid` et `scheduleRangesValid`, déjà couverts. Pas de spec de page.

Si une fonction pure est extraite (brouillon vide, décision de quitter, fusion de la réponse, copie), sa spec est à côté du fichier, dans la CI, sans `$typesGraphql`, sans `vi.mock`, sans copie d'enum. Le brouillon vide verrouille `managements: []`, pas `['ALL']`. La fusion garde `ranges` et `parameters` du brouillon. La copie pose le suffixe `_2` et ` (copie)`, retire les ids d'enfants, et reste un brouillon de création. `catalogDuplicateUrl` et `catalogDuplicateKey` sont couverts dans `catalog-fiche-url.spec.ts`. Une spec qui charge malgré tout un enum runtime depuis `$typesGraphql` s'ajoute en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
