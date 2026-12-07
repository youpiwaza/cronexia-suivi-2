# Retrait de la maquette cycles

Brief d'exécution front. Découpage : [GTA-1907-01](./GTA-1907-01-front-cycles.md). À faire après les briefs [05](./GTA-1907-05-front-cycles-page-accueil.md) à [09](./GTA-1907-09-front-cycles-formulaire-parametres.md). L'accueil et la fiche sont sur `/admin/cycles`.

---
---
---

## Supprimer

Le dossier `cronexia-gta-front-v2/app/src/routes/(app)/(without-filters)/_dev/integration/cycles/` :

- `+page.svelte`
- `+page.server.ts`, s'il est encore là. Le brief 05 le retire déjà : il ne chargeait que la palette

Ces fichiers affichent `CycleCatalogPage` avec `cycleCatalogFixture` et `scheduleCatalogFixture`. Plus rien ne doit les importer.

---
---
---

## Références

`cronexia-gta-front-v2/app/src/config/page-config.ts`. Le motif des cycles couvre aujourd'hui la maquette et l'admin :

`/^(\/_dev\/integration|\/admin)\/cycles/`

Il ne garde que `/admin/cycles` (la liste, `/admin/cycles/{code}` et `/admin/cycles/new`). Le commentaire au-dessus ne cite plus la maquette. Le titre, l'icône et le bouton « Ajouter un cycle » restent.

Le motif des horaires, juste au-dessus, ne change pas. `_dev/integration/schedules` reste. Son retrait est [GTA-1906-10](../GTA-1906-OK-front-schedules/GTA-1906-10-front-schedules-retrait-integration.md).

`TOOLBAR_PATH` dans `CycleCatalogPage.svelte` vaut encore `/_dev/integration/cycles`. Le brief 05 le passe à `/admin/cycles`. Ici, on vérifie qu'il ne reste aucune chaîne `_dev/integration/cycles`.

`/admin/cycles/+page.svelte` n'importe plus `cycleCatalogFixture` ni `scheduleCatalogFixture`. C'est le brief 05. On le revérifie.

---
---
---

## À ne pas supprimer

`cycle-catalog-fixture.ts` reste. `CycleCatalogItem` et `CYCLE_GROUP_ALL` y vivent. `cycle-catalog-view.spec.ts` importe encore `cycleCatalogFixture`.

`cycle-parameters-fixture.ts` reste. `cycle-parameters-fixture.spec.ts` l'importe, et la fixture des cycles s'en sert pour construire `cycleCatalogFixture`. Le composant paramètres ne s'en sert plus (brief 09).

`schedule-catalog-fixture.ts` reste. `cycle-catalog-view.spec.ts` et la spec des horaires l'importent. Les types `ScheduleCatalogItem` vivent dans ce fichier. La maquette `/_dev/integration/schedules` aussi, tant que le brief horaires 10 n'est pas passé.

---
---
---

## Hors de ce brief

- Rendre l'accueil et la fiche dynamiques : briefs 05 à 09.
- Retirer la maquette des horaires.
- Déplacer `CycleCatalogItem` hors du fichier fixture.

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

Pas de spec nouvelle. Aucune spec ne charge cette route. Pas d'entrée dans `test.exclude`.

`cycle-catalog-view.spec.ts` et `cycle-parameters-fixture.spec.ts` restent dans la CI. Elles n'importent pas la route.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
