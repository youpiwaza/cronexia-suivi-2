# Page d'accueil — catalogue des cycles

Brief d'exécution front. Découpage : [GTA-1907-01](./GTA-1907-01-front-cycles.md). Composants : [03](./GTA-1907-03-front-cycles-composants-reutilisables.md). Données : [04](./GTA-1907-04-front-cycles-donnees.md).

Route : `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/admin/cycles/`.

La page liste les cycles du back. Un clic met à jour le panneau du dessous, sans autre route et sans rechargement. La fiche est le brief 06.

---
---
---

## Chargement

`+page.server.ts` appelle `GET /api/cycles/catalog` et `GET /api/schedules/catalog`. Réponse `{ success, data, message }`.

Les cycles sont `data.cycles`. Chacun passe par `toCatalogCycle` (`cycle-catalog-map.ts`, brief 04), avec les horaires déjà passés dans `toCatalogSchedule`. Le tableau et le calendrier en ont besoin (couleurs, durées, modalités déduites). La fixture `cycleCatalogFixture` sort de `+page.svelte`. `scheduleCatalogFixture` aussi. Le code en dur `CYCLE_2X8` aussi.

`frozenMessage` de chaque cycle (brief 04) alimente `frozenByCode`, code vers phrase. Absente ou vide : pas d'entrée. Le mapper ne la porte pas.

Échec des cycles (`success` faux, ou appel sans JSON) : liste vide. Pas de repli sur la fixture. Une ligne au-dessus du tableau affiche `message`, ou le message de l'exception s'il n'y a pas de JSON. La barre de filtres reste. Pas de panneau. Un filtre qui ne garde aucune ligne n'est pas un échec : pas de cette ligne, tableau vide, pas de panneau.

Échec des horaires seuls : les cycles restent. La même ligne affiche le message des horaires. Le mapper reçoit une liste d'horaires vide. Pas de repli sur `scheduleCatalogFixture`.

La palette ne sert plus ici. Elle part avec la fiche (brief 06). `CycleCatalogPage` ne la reçoit plus sur l'accueil.

---
---
---

## Liste

`CycleCatalogPage` ne bascule plus en vue formulaire. Recherche, filtres, tableau, panneau.

Le tableau reste `CycleCatalogTable` / `TableAdvanced`, sept colonnes : Code, Libellé court, Libellé long, Groupe, Enchaînement des horaires, Jours, Modalités de gestion. Tri par défaut : code croissant. La recherche du tableau intégré reste coupée (`isSearch={false}`) : le champ est celui de `CycleCatalogFilterBar`.

Filtres déjà en place : texte (code ou libellé court, sans accent), groupe utilisateur, modalité. Pas de filtre par type. `filterCycleCatalog` ne change pas. Un cycle de groupe `Tous` reste visible pour chaque groupe. Un cycle en modalité `Toutes` reste visible pour chaque modalité.

À l'arrivée, la première ligne affichée est sélectionnée : la liste filtrée, triée par code croissant, le même ordre que le `defaultSort` du tableau. La query n'a pas d'`orderBy`. Le premier élément renvoyé par l'API n'est pas cette ligne. Un clic change la sélection. Si un filtre ultérieur exclut le cycle choisi, le panneau disparaît et aucune autre ligne ne prend sa place. L'adresse reste `/admin/cycles`.

Panneau : `CycleCatalogDetail`. Le bouton « Ouvrir la fiche » va vers `/admin/cycles/{code}`. Le double-clic sur une ligne aussi. Pas de fiche dans la page.

Liste filtrée vide : tableau vide, pas de panneau.

---
---
---

## Cookies

Une clé dans `cronexia-gta-front-v2/app/src/config/cookies-config.ts` :

`ADMIN_CYCLES__FILTERS` → `cx_admin_cycles_filters`

Suffixe `_{sub}_{role}`, comme les autres clés admin. Lecture au load avec `getScopedServerCookie`, pour que le premier rendu ait déjà les filtres. Écriture dans le navigateur avec `persistScopedValue` : on n'écrit qu'une fois le suffixe connu, et on ne relit pas le cookie côté client. Seulement sur l'accueil (`rememberFilters`).

Valeur JSON : `{ search, group, management }`. Pas de `kind`.

Fonction pure, dans `cycle-catalog-view.ts` : `cycleCatalogFiltersFromCookie`. Cookie absent, JSON invalide, ou champ illisible : `defaultCycleCatalogFilters()` pour ce champ. `management` hors des options connues et hors `ANY` : `ANY`. `group` qui n'est ni `ANY` ni un groupe des cycles chargés : `ANY`. Liste vide après un échec : un `group` stocké retombe sur `ANY`. `search` est gardé tel quel.

---
---
---

## Barre d'outils

`page-config.ts` cible déjà `/admin/cycles` (titre « Catalogue des cycles », bouton « Ajouter un cycle »). `TOOLBAR_PATH` passe de `/_dev/integration/cycles` à `/admin/cycles`. L'argument de `attachPageBehavior` n'est pas lu : le comportement suit le composant monté. La chaîne change quand même.

`formActions` : `['create', 'edit', 'delete']`. Un bouton hors de cette liste n'est pas rendu, et son handler est `null`. Dupliquer n'est pas une `formAction` : il est rendu dès que `onDuplicate` est posé. On ne retire pas Modifier en passant son handler à `null` : la barre bougerait.

| Action | Page d'accueil |
| --- | --- |
| Créer | Affiché. `/admin/cycles/new` |
| Modifier | Affiché. Activé seulement si la ligne choisie est encore dans la liste filtrée (`whichForm === 'edition'`). Rien de sélectionné, ou sélection exclue par le filtre : grisé. Clic : `/admin/cycles/{code}` |
| Enregistrer, Annuler | Hors de `formActions`. Pas de brouillon sur cette page |
| Supprimer | Affiché. Sans ligne choisie (le filtre a exclu le cycle, ou la liste est vide) : grisé, pas de survol. Ligne choisie et `frozenMessage` renseigné : grisé, le survol est cette phrase (`deleteDisabledReason`). La première ligne affichée est déjà sélectionnée, le bouton suit cette ligne. Sinon : modale « Supprimer ce cycle ? », puis `POST /api/cycles/catalog/delete`. Échec : le message reste, la ligne aussi. Succès : on reste sur `/admin/cycles`, la ligne part |
| Dupliquer | Toujours affiché. Grisé sans ligne visible (`duplicateDisabled`). Clic : `/admin/cycles/new?duplicate={code}` (`catalogDuplicateUrl`). La liste n'a pas l'historique des paramètres : `/new` recharge la fiche (brief 06) |

La décision est `cycle-delete-offer.ts`, à côté de `cycle-catalog-view.ts`. Deux fonctions, les mêmes cas que `schedule-delete-offer.ts` : une pour la liste, une pour la fiche (brief 06). La maquette ne montre pas Supprimer et n'appelle pas la route.

`/admin/cycles/new` et `/admin/cycles/[code]` n'existent pas encore. Les boutons pointent déjà vers elles. Les pages sont le brief 06.

Plus d'`alert('à implémenter')`.

`CycleCatalogPage` est partagé avec la maquette `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/integration/cycles/`. Retirer la vue formulaire retire la fiche de la maquette en même temps. Elle garde `cycleCatalogFixture` et `scheduleCatalogFixture`. Elle ne passe plus la palette, ni `CYCLE_2X8`, et n'écrit pas le cookie. Son `+page.server.ts` est retiré : il ne chargeait que la palette. Le brief 10 supprime la route. On ne remet pas la fixture sur `/admin/cycles`.

---
---
---

## Hors de ce brief

- Tuiles : déjà extraites ([03](./GTA-1907-03-front-cycles-composants-reutilisables.md)). Le panneau les utilise. Ce brief n'y touche pas.
- Query, `toCatalogCycle`, `GET /api/cycles/catalog` : déjà en place ([04](./GTA-1907-04-front-cycles-donnees.md)). Ce brief les appelle.
- Pages `/admin/cycles/[code]` et `/admin/cycles/new`, onglets, sélecteur, toolbar d'enregistrement : brief 06. Les liens partent ici.
- Formulaires : briefs 07, 08, 09.
- Suppression de `_dev/integration/cycles` : brief 10.

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

`cycleCatalogFiltersFromCookie` est couvert dans `cycle-catalog-view.spec.ts`, à côté de `filterCycleCatalog` : cookie vide, JSON invalide, modalité inconnue, groupe inconnu une fois la liste passée, recherche conservée. Chaînes en dur. Pas d'import de `$typesGraphql`, pas de `vi.mock`.

`cycle-delete-offer.spec.ts` couvre les deux fonctions, mêmes cas que `schedule-delete-offer.spec.ts` : création ou écran d'erreur sans bouton, fiche affectée grisée avec la phrase, fiche libre supprimable, liste sans sélection grisée sans phrase, liste affectée grisée avec la phrase, liste libre supprimable, phrase vide traitée comme absente. Chaînes en dur. Pas d'import de `$typesGraphql`, pas de `vi.mock`.

Ces specs restent dans la CI. Si une spec charge un enum runtime depuis `$typesGraphql`, l'ajouter en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
