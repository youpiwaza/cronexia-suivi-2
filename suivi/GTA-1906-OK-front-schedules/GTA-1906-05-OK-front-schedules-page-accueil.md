# Page d'accueil — catalogue des horaires

Brief d'exécution front. Découpage : [GTA-1906-01](./GTA-1906-01-front-schedules.md). Composants : [03](./GTA-1906-03-front-schedules-composants-reutilisables.md). Données : [04](./GTA-1906-04-front-schedules-donnees.md).

Route : `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/schedules/`.

La page liste les horaires du back. Un clic met à jour le panneau du dessous, sans autre route et sans rechargement. La fiche est le brief 06.

---
---
---

## Implémenté

`/admin/schedules` appelle `GET /api/schedules/catalog`. Chaque ligne de `data.schedules` passe par `toCatalogSchedule`. Échec : liste vide, `message` (ou le message de l'exception) au-dessus du tableau, barre de filtres conservée, pas de panneau, pas de fixture.

`ScheduleCatalogPage` n'a plus de fiche. Filtres, tableau, panneau. La première ligne affichée (code croissant, le même tri que le tableau) est sélectionnée une fois. Un clic change la sélection. Un filtre qui l'exclut ferme le panneau sans en choisir une autre.

Cookie `ADMIN_SCHEDULES__FILTERS` (`cx_admin_schedules_filters`). Lecture au load. Écriture par `persistScopedValue` seulement sur l'accueil (`rememberFilters`). `scheduleCatalogFiltersFromCookie` est couvert dans `schedule-catalog-view.spec.ts`. Les tests n'ont pas été lancés.

Toolbar `['create', 'edit']`. Créer va vers `/admin/schedules/new`. Modifier, le double-clic et « Ouvrir la fiche » vont vers `/admin/schedules/{code}`. Modifier reste affiché et grisé sans ligne visible. Ces deux routes sont le brief 06.

La maquette garde `scheduleCatalogFixture`. Elle ne passe plus la palette, les types de plage, ni `JOUR_7H30`, et n'écrit pas le cookie. Son `+page.server.ts` est retiré. La route part avec le brief 10.

---
---
---

## Chargement

`+page.server.ts` appelle `GET /api/schedules/catalog`. Réponse `{ success, data, message }`. La liste est `data.schedules`. Chaque ligne passe par `toCatalogSchedule` (`schedule-catalog-map.ts`, brief 04). La fixture `scheduleCatalogFixture` sort de `+page.svelte`. Le code en dur `JOUR_7H30` aussi.

Échec (`success` faux, ou appel sans JSON) : liste vide. Pas de repli sur la fixture. Une ligne au-dessus du tableau affiche `message`, ou le message de l'exception s'il n'y a pas de JSON. La barre de filtres reste. Pas de panneau. Un filtre qui ne garde aucune ligne n'est pas un échec : pas de cette ligne, tableau vide, pas de panneau.

La palette et les types de plage ne servent plus ici. Ils partent avec la fiche (brief 06). `ScheduleCatalogPage` ne les reçoit plus.

---
---
---

## Liste

`ScheduleCatalogPage` ne bascule plus en vue formulaire. Recherche, filtres, tableau, panneau.

Le tableau reste `ScheduleCatalogTable` / `TableAdvanced`, huit colonnes : Code, Libellé court, Libellé long, Type, Groupe, Pointages théoriques, Durée, Modalités de gestion. Tri par défaut : code croissant. La recherche du tableau intégré reste coupée (`isSearch={false}`) : le champ est celui de `ScheduleCatalogFilterBar`.

Filtres déjà en place : texte (code ou libellé, sans accent), type, groupe utilisateur, modalité. `filterScheduleCatalog` ne change pas. Un horaire de groupe `Tous` reste visible pour chaque groupe. Un horaire en modalité `Toutes` reste visible pour chaque modalité.

À l'arrivée, la première ligne affichée est sélectionnée : la liste filtrée, triée par code croissant, le même ordre que le `defaultSort` du tableau. La query n'a pas d'`orderBy`. Le premier élément renvoyé par l'API n'est pas cette ligne. Un clic change la sélection. Si un filtre ultérieur exclut l'horaire choisi, le panneau disparaît et aucune autre ligne ne prend sa place. L'adresse reste `/admin/schedules`.

Panneau : `ScheduleCatalogDetail`. Le bouton « Ouvrir la fiche » va vers `/admin/schedules/{code}`. Le double-clic sur une ligne aussi. Pas de fiche dans la page.

Liste filtrée vide : tableau vide, pas de panneau.

---
---
---

## Cookies

Une clé dans `cronexia-gta-front-v2/app/src/config/cookies-config.ts` :

`ADMIN_SCHEDULES__FILTERS` → `cx_admin_schedules_filters`

Suffixe `_{sub}_{role}`, comme les autres clés admin. Lecture au load avec `getScopedServerCookie`, pour que le premier rendu ait déjà les filtres. Écriture dans le navigateur avec `persistScopedValue` : on n'écrit qu'une fois le suffixe connu, et on ne relit pas le cookie côté client.

Valeur JSON : `{ search, kind, group, management }`.

Fonction pure, dans `schedule-catalog-view.ts` : `scheduleCatalogFiltersFromCookie`. Cookie absent, JSON invalide, ou champ illisible : `defaultScheduleCatalogFilters()` pour ce champ. `kind` ou `management` hors des options connues et hors `ANY` : `ANY`. `group` qui n'est ni `ANY` ni un groupe des horaires chargés : `ANY`. Liste vide après un échec : un `group` stocké retombe sur `ANY`. `search` est gardé tel quel.

---
---
---

## Barre d'outils

`page-config.ts` cible déjà `/admin/schedules` (titre « Catalogue des horaires », bouton « Ajouter un horaire »). `TOOLBAR_PATH` passe de `/_dev/integration/schedules` à `/admin/schedules`. L'argument de `attachPageBehavior` n'est pas lu : le comportement suit le composant monté. La chaîne change quand même.

`formActions` : `['create', 'edit']`. Un bouton hors de cette liste n'est pas rendu, et son handler est `null`. Dupliquer n'est pas une `formAction` : il est rendu dès que `onDuplicate` est posé. On ne retire pas Modifier en passant son handler à `null` : la barre bougerait.

| Action | Page d'accueil |
| --- | --- |
| Créer | Affiché. `/admin/schedules/new` |
| Modifier | Affiché. Activé seulement si la ligne choisie est encore dans la liste filtrée (`whichForm === 'edition'`). Rien de sélectionné, ou sélection exclue par le filtre : grisé. Clic : `/admin/schedules/{code}` |
| Enregistrer, Annuler | Hors de `formActions`. Pas de brouillon sur cette page |
| Supprimer | Hors de `formActions` |
| Dupliquer | Toujours affiché. Grisé sans ligne visible (`duplicateDisabled`). Clic : `/admin/schedules/new?duplicate={code}` (`catalogDuplicateUrl`). La liste n'a pas les plages ni les paramètres : `/new` recharge la fiche (brief 06) |

`/admin/schedules/new` et `/admin/schedules/[code]` n'existent pas encore. Les boutons pointent déjà vers elles. Les pages sont le brief 06.

Plus d'`alert('à implémenter')`.

`ScheduleCatalogPage` est partagé avec la maquette `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/integration/schedules/`. Retirer la vue formulaire retire la fiche de la maquette en même temps. Elle garde `scheduleCatalogFixture`. Elle ne passe plus la palette, les types de plage, ni `JOUR_7H30`. Le brief 10 la supprime. On ne remet pas la fixture sur `/admin/schedules`.

---
---
---

## Hors de ce brief

- Tuiles : déjà extraites ([03](./GTA-1906-03-front-schedules-composants-reutilisables.md)). Le panneau les utilise. Ce brief n'y touche pas.
- Query, `toCatalogSchedule`, `GET /api/schedules/catalog` : déjà en place ([04](./GTA-1906-04-front-schedules-donnees.md)). Ce brief les appelle.
- Pages `/admin/schedules/[code]` et `/admin/schedules/new`, onglets, sélecteur, toolbar d'enregistrement : brief 06. Les liens partent ici.
- Formulaires : briefs 07, 08, 09.
- Suppression de `_dev/integration/schedules` : brief 10.

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

`scheduleCatalogFiltersFromCookie` est couvert dans `schedule-catalog-view.spec.ts`, à côté de `filterScheduleCatalog` : cookie vide, JSON invalide, type inconnu, groupe inconnu une fois la liste passée, recherche conservée. Chaînes en dur. Pas d'import de `$typesGraphql`, pas de `vi.mock`.

La spec reste dans la CI. Si une spec charge un enum runtime depuis `$typesGraphql`, l'ajouter en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
