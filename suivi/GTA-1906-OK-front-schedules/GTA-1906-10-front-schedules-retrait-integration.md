# Retrait de la maquette horaires

Brief d'exécution front. Découpage : [GTA-1906-01](./GTA-1906-01-front-schedules.md). À faire après les briefs [05](./GTA-1906-05-front-schedules-page-accueil.md) à [09](./GTA-1906-09-front-schedules-formulaire-parametres.md). L'accueil et la fiche sont sur `/admin/schedules`.

---
---
---

## Supprimer

Le dossier `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/integration/schedules/` :

- `+page.svelte`
- `+page.server.ts`

Ces deux fichiers affichent `ScheduleCatalogPage` avec `scheduleCatalogFixture`. Plus rien ne doit les importer.

---
---
---

## Références

`cronexia-gta-front-v2/app/src/config/page-config.ts`. Le motif des horaires couvre aujourd'hui la maquette et l'admin :

`/^(\/_dev\/integration|\/admin)\/schedules/`

Il ne garde que `/admin/schedules` (la liste, `/admin/schedules/{code}` et `/admin/schedules/new`). Le commentaire au-dessus ne cite plus la maquette. Le titre, l'icône et le bouton « Ajouter un horaire » restent.

Le motif des cycles, juste en dessous, ne change pas. `_dev/integration/cycles` reste.

`TOOLBAR_PATH` dans `ScheduleCatalogPage.svelte` vaut encore `/_dev/integration/schedules`. Le brief 05 le passe à `/admin/schedules`. Ici, on vérifie qu'il ne reste aucune chaîne `_dev/integration/schedules`.

---
---
---

## À ne pas supprimer

`schedule-catalog-fixture.ts`, `schedule-ranges-fixture.ts` et `schedule-parameters-fixture.ts` restent. Les pages cycles (`/admin/cycles` et `_dev/integration/cycles`) et `cycle-catalog-view.spec.ts` importent encore la fixture des horaires. Les types du catalogue (`ScheduleCatalogItem`, et les autres) vivent dans le même fichier.

---
---
---

## Hors de ce brief

- Rendre l'accueil et la fiche dynamiques : briefs 05 à 09.
- Retirer la maquette des cycles.
- Dupliquer un horaire : le brief 01 le laisse en `TODO`. Pas de ticket.

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

Pas de spec nouvelle. Aucune spec ne charge cette route. Pas d'entrée dans `test.exclude`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
