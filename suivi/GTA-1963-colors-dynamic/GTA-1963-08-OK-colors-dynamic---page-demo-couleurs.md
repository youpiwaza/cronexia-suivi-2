# Couleurs dynamiques — page démo

Brief d'exécution de la coque. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Utilitaire déjà décrit : [07](./GTA-1963-07-colors-dynamic---utilitaire-couleurs-derivees.md).

Page vide, un onglet par contexte. Pas de données back, pas de seed, pas de remplacement des consts. Chaque brief de contexte remplira son panneau plus tard. L'onglet « Composants » est rempli par le [brief 10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

---
---
---

## Route

Nouvelle page, à côté de l'ancienne. L'ancienne reste en place :

- cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\demo\(page)\color\+page.svelte
- entrée `demo-nav.ts`, href `/demo/color`

Nouvelle route : `demo/(page)/color-dynamic/+page.svelte`, href `/demo/color-dynamic`.

Ajouter une entrée dans `demo-nav.ts`, juste après « Couleurs Cronexia ». Ne pas modifier `CronexiaColorScheme.svelte` ni les tableaux de `demo/components/color/`.

---
---
---

## Onglets

Même geste que le dossier salarié, pas la même page.

Référence : `employee-file/.../+page.svelte`. À reprendre :

- `viewMode` `'tabs' | 'all'`, défaut `'tabs'`
- interrupteur « Onglets » / « Tout afficher »
- une barre d'onglets, un seul actif en mode onglets
- en mode « Tout afficher », tous les panneaux sont visibles

À laisser de côté : formulaire, édition, confirmation de sortie, pastilles « champs requis », cookie, crayon de la toolbar.

Liste fixe, dans cet ordre. Le premier code est l'onglet affiché par défaut. Un paramètre `?tab=` ouvre directement un code. Code stable, pour que les briefs suivants ciblent un panneau sans réécrire la barre.

| Code | Libellé | Rempli par |
| --- | --- | --- |
| `composants` | Composants | [10](./GTA-1963-10-colors-dynamic---composants-normalises.md) |
| `palette` | Palette | [11](./GTA-1963-11-colors-dynamic---palette.md) |
| `cycles` | Cycles | [12](./GTA-1963-12-colors-dynamic---cycles.md) |
| `horaires` | Horaires | [13](./GTA-1963-13-colors-dynamic---schedules.md) |
| `plages` | Plages | [14](./GTA-1963-14-colors-dynamic---plages-horaires.md) |
| `events` | Events | [15](./GTA-1963-15-colors-dynamic---events.md) |
| `workflows` | Workflows | [16](./GTA-1963-16-colors-dynamic---workflows.md) |
| `statuts` | Statuts | [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md) |
| `roles` | Rôles | [18](./GTA-1963-18-colors-dynamic---roles.md) |
| `compteurs` | Compteurs | [19](./GTA-1963-19-colors-dynamic---compteurs.md) |
| `types-champs` | Types de champs | [20](./GTA-1963-20-colors-dynamic---types-de-champs.md) |
| `types-journee` | Types de journée | [21](./GTA-1963-21-colors-dynamic---types-de-journee.md) |
| `types-demande` | Types de demande | [22](./GTA-1963-22-colors-dynamic---types-de-demande.md) |
| `pointages` | Pointages | [23](./GTA-1963-23-colors-dynamic---pointages.md) |
| `droits` | Droits | [24](./GTA-1963-24-colors-dynamic---droits.md) |
| `menus` | Menus | [25](./GTA-1963-25-colors-dynamic---menus.md) |
| `vacances` | Vacances | [26](./GTA-1963-26-colors-dynamic---vacances-scolaires.md) |

Chaque panneau, pour l'instant : le libellé et la mention « à venir ». Pas d'appel GraphQL. Aucun panneau ne calcule une teinte : un brief ultérieur passe le hex à `colorConfigFromHex` dans `cronexia-gta-front-v2/app/src/_utility/color/function/color-from-hex.ts` ([07](./GTA-1963-07-colors-dynamic---utilitaire-couleurs-derivees.md)).

---
---
---

## Hors de ce brief

- Audit et composants normalisés : [09](./GTA-1963-09-colors-dynamic---audit-composants.md), [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).
- Spec : la coque n'en a pas besoin. Une fonction extraite qui ne fait que la liste des onglets peut en avoir une, sans `$typesGraphql`.
