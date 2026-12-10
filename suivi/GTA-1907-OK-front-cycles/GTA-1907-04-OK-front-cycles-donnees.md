# Données — catalogue des cycles

Brief d'exécution. Découpage : [GTA-1907-01](./GTA-1907-01-front-cycles.md). Composants : [03](./GTA-1907-03-front-cycles-composants-reutilisables.md). Prérequis : [02](./GTA-1907-02-front-cycles-prerequis.md).

Remplacer la fixture par le modèle `Cycle` du back, derrière un mapper. Les pages restent sur la fixture : l'accueil est le brief 05, la fiche le brief 06. Ce brief livre les queries, les routes, les mutations et le mapper.

---
---
---

## Ne pas élargir la liste partagée

`GET /api/cycles` sert le dossier ressource, la démo couleurs et le filtre `allowedForResource`. La query est `cyclesQuery` dans `cronexia-gta-front-v2/app/src/lib/graphql/cycles/queries/cycles.ts`. On n'y ajoute pas les rangs, les valeurs ni les références.

`GET /api/cycles/by-resource-by-period` affecte des cycles à une ressource. Il ne catalogue pas le cycle. On n'y touche pas.

`GET /api/cycle-references` existe déjà (`code`, `fieldname`, `type`). Pas une seconde route.

Les horaires du cycle viennent de `GET /api/schedules/catalog` (brief horaires 04), passés au mapper déjà mappés (`toCatalogSchedule`). On ne reniche pas les modalités dans `cycleOnSchedules.schedule`.

---
---
---

## Sélections catalogue

Nouvelles fonctions, à côté de `cycles.ts`. Pas d'enum importé depuis `$typesGraphql` : les champs sont des chaînes dans la query. `CycleReference.type` se compare aux chaînes `Boolean` et `Number`.

Liste, pour le tableau et le panneau (brief 05) :

- `idCycle`, `code`, `labelShort`, `labelLong`, `userGroup`, `color`, `frozenMessage`
- `cycleOnSchedules { idCycleOnSchedule rank schedule { code } }`

`type` n'est pas sélectionné. Le formulaire ne l'édite pas. Create ne l'envoie pas : le défaut Prisma `Daily schedules` s'applique. Update ne l'envoie pas : la valeur en base reste.

Pas de `cycleBolVals`, `cycleNbrVals`, `cycleEnumVals` ni `cycleOnResources` sur la liste.

Le champ lu est `cycleOnSchedules` (modèle GraphQL). Le champ écrit, plus bas, est `cycleOnSchedule` (input). On ne renomme pas le schéma Prisma.

Fiche, `cycle(code: …)`, les mêmes scalaires (y compris `frozenMessage`), les mêmes rangs, plus :

- `cycleNbrVals { idCycleNbrVal value effectDate cycleReference { code type } }`
- `cycleBolVals { idCycleBolVal value effectDate cycleReference { code type } }`

`cycleEnumVals` n'est pas lu. `CycleReference` n'a pas de type enum.

`frozenMessage` n'existe pas encore sur `Cycle`. Même forme que sur `Schedule` : champ résolu, chaîne nullable. La phrase humaine de `CRO_SCH_MOD_000000003` quand le cycle est affecté à au moins une ressource, sinon null. C'est la phrase déjà lancée par `assertCycleNotAssigned`. Le champ ne lance pas l'erreur : il renvoie la phrase, ou null. Le client ne la reconstruit pas. Ce n'est pas un champ de `CycleCatalogItem`. L'accueil en fait `frozenByCode` (code → phrase). La fiche garde la phrase du cycle ouvert. Absente ou vide : null.

---
---
---

## Routes

Sous `cronexia-gta-front-v2/app/src/routes/api/cycles/catalog/`, même gabarit que `api/schedules/catalog/+server.ts` (`handleGraphQLResponse`, `handleApiError`).

| Route | Rôle |
| --- | --- |
| `GET /api/cycles/catalog` | Liste catalogue |
| `GET /api/cycles/catalog?code=` | Une fiche. Un seul critère, comme `api/schedules/catalog` |
| `POST /api/cycles/catalog` | `createCycle` |
| `POST /api/cycles/catalog/update` | `updateCycle`, puis le remplacement des rangs et des valeurs |
| `POST /api/cycles/catalog/delete` | `deleteCycle` |

`createCycle`, `updateCycle` et `deleteCycle` sont déjà dans `cronexia-gta-back/app/src/cycles/cycles.resolver.ts`. Les écrire dans `lib/graphql/cycles/mutations/` au même format que les queries (chaîne GraphQL).

L'input imbriqué `cycleOnSchedule` a `create`, `connect` et `disconnect`. Il n'a pas de `delete`. `disconnect` ne retire pas la ligne de jointure. Au create, les rangs et les valeurs partent en imbriqué. À l'update, les scalaires partent dans `updateCycle` (`where: { id }` = `idCycle`). Les rangs et les valeurs sont remplacés par les mutations dédiées, déjà sur le back :

- `createCycleOnSchedule`, `deleteCycleOnSchedule` (`cycle-on-schedules.resolver.ts`)
- `createCycleNbrVal`, `deleteCycleNbrVal`
- `createCycleBolVal`, `deleteCycleBolVal`

Pas de dossier graphql pour ces six-là : les ajouter. L'update catalogue supprime les liens et les valeurs booléennes et numériques du cycle, puis les recrée depuis le brouillon. `cycleEnumVals` n'est ni lu ni supprimé à l'update.

`CyclesService.remove` refuse encore un cycle affecté (`assertCycleNotAssigned`). Ensuite, dans une transaction : `cycleOnSchedule`, `cycleBolVal`, `cycleNbrVal`, `cycleEnumVal`, puis le cycle. Les affectations aux ressources ne sont pas effacées. Les `cycleEnumVals` partent ici, même si le formulaire ne les lit pas. `CycleOnSchedule.cycleId` est obligatoire : sans ce delete, Prisma Restrict refuse le cycle dès qu'il a un jour. Les valeurs bol, nbr et enum ont un `cycleId` optionnel : sans ce delete, elles resteraient, avec un cycle nul.

`schedule.connect` et `cycleReference.connect` utilisent le `code`. Le rang envoyé est l'index du brouillon plus un, comme les seeds (`rank: i + 1`).

Une erreur GraphQL remonte telle quelle. `CRO_STR_000000001` (`{field} ne doit pas dépasser {maxChars} caractères.`) n'est pas réécrite.

---
---
---

## Mapper

Fichier : `cronexia-gta-front-v2/app/src/routes/components/cronexia/cycle-catalog/cycle-catalog-map.ts`.

Il produit le type déjà consommé par les vues (`CycleCatalogItem`), plus `idCycle`. Il reçoit les horaires catalogue (`ScheduleCatalogItem[]`) pour déduire les modalités. Il n'appelle pas l'API.

`CycleParameterHistory` s'élargit à `Record<string, ScheduleParameterValue[]>`. Les quatre codes de la fixture restent des clés valides. Ce ne sont pas une liste blanche. `cycleParameterDefs` n'est pas le référentiel. Chaque valeur gagne un `id` optionnel (`idCycleNbrVal` ou `idCycleBolVal`). Le formulaire continue de lire la fixture jusqu'au brief 09.

Lecture :

| Back | Vue |
| --- | --- |
| `userGroup` vide | `Tous` (`CYCLE_GROUP_ALL`) |
| `color` hex | tel quel. Absent ou invalide : `resolveCycleColor`, donc `#24591C` |
| `cycleOnSchedules` | `scheduleCodes`, tri `rank` croissant. Égalité : `idCycleOnSchedule`. Le même code peut revenir |
| `schedule` absent | la ligne est ignorée |
| horaires passés au mapper | `managements` = `deduceCycleManagements`. Liste d'horaires vide : le comportement déjà écrit de cette fonction (`['ALL']` s'il n'y a pas d'horaire contraignant) |
| `cycleNbrVals`, type `Number` | minutes entières vers `h:mm` (`formatMinutes`). Regroupées par `cycleReference.code` |
| `cycleBolVals`, type `Boolean` | `true` → `Oui`, `false` → `Non` |
| autre type | ignoré |
| `effectDate` | `yyyy-mm-dd` |

Pas de colonne « actif ». Le mapper pose `active: true`. La case de la maquette n'est pas envoyée.

Les modalités ne sont pas un champ du cycle. L'écriture ne les envoie pas.

Écriture, l'inverse. `color` : le hex stocké, pas un pastel dérivé. `userGroup` `Tous` : champ vide. `Number` : `h:mm` vers des minutes entières. `Boolean` : `Oui` / `Non` vers `true` / `false`. Une durée illisible n'est pas envoyée. `type`, `active` et `managements` ne partent pas.

---
---
---

## Plafonds

Helper déjà en place : `cronexia-gta-front-v2/app/src/_utility/strings/string-max-lengths.ts`.

Il lit `cronexiaConfig` (déjà chargé dans le layout, `250-load-cronexia-config.ts`).

| Config | Défaut |
| --- | --- |
| `STRING___CODE___MAX_LENGTH` | 10 |
| `STRING___LABEL_SHORT___MAX_LENGTH` | 50 |
| `STRING___LABEL_LONG___MAX_LENGTH` | 100 |

Ligne absente, ou `valueNbr` absent ou invalide : le défaut. Le contrôle back reste la référence.

Seul touché dans le formulaire : les trois `InputText` Code, Libellé court et Libellé long de `CycleCatalogForm.svelte`, attribut `maxlength`. Le reste du formulaire est le brief 07.

---
---
---

## Hors de ce brief

- `CycleCatalogTiles` et l'audit des composants : [03](./GTA-1907-03-front-cycles-composants-reutilisables.md).
- Brancher `/admin/cycles` et retirer la fixture de la page : brief 05. Route : `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/cycles/`.
- Route `[code]`, onglets, toolbar de la fiche : brief 06. C'est lui qui appelle `GET /api/cycle-references` et `GET /api/schedules/catalog`. Le bouton Supprimer du catalogue est le brief 05, celui de la fiche le brief 06. Ils lisent `frozenMessage`. Ce brief ne dessine pas le bouton.
- Identification, composition, paramètres à l'écran : briefs 07, 08, 09. Ils appellent les fonctions de ce brief.
- Seeds, schéma Prisma, message `CRO_STR_000000001`, couleurs : déjà en place ([02](./GTA-1907-02-front-cycles-prerequis.md)).

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

`cycle-catalog-map.spec.ts`, à côté du mapper, dans la CI :

- groupe vide, hex absent, rangs dans le désordre, code répété, horaire absent sur un rang
- modalités déduites quand les horaires sont passés
- minutes vers `h:mm`, booléen vers `Oui` / `Non`, type de référence autre ignoré
- l'écriture inverse : rang à partir de 1, `Tous` vers vide, `Oui` vers `true`, `1:30` vers `90`, et l'absence de `type`, `active`, `managements`

Chaînes en dur dans la spec. Pas d'import de `$typesGraphql`, pas de `vi.mock`, pas de copie d'enum généré.

`string-max-lengths.spec.ts` couvre déjà les trois défauts. On ne la réécrit pas.

`cycle-catalog-view.spec.ts` reste dans la CI.

Si une spec charge un enum runtime depuis `$typesGraphql`, l'ajouter en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
