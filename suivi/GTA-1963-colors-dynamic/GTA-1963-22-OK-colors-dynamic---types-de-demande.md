# Couleurs dynamiques — types de demande

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Seed palette : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

Lignes `ColorPalette`, `isPalette` false. Familles sans code d'event ni d'horaire : la pastille de `DemandTypeLabel`. Le sélecteur ne les montre pas.

Ce ne sont pas les lignes de type du brief [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md). `declarationDays` y est `#005585`. Ici la famille déclaration est grise. Deux lignes, deux hex. On ne réutilise pas le code d'enum.

Orange, vert vif et rouge restent les couleurs de statut. On n'en ajoute pas ici.

---
---
---

## Hex

`colors-demand-type.const.ts`. Que des tokens. Hex = le saturé déjà retenu pour ce token dans les briefs précédents.

| Code | Hex | Token | Sert pour |
| --- | --- | --- | --- |
| `demandDeclaration` | `#525B75` | `secondary` subtle | `declaration`, `declarationDays`, `declarationHours` |
| `demandClocking` | `#9A5A3A` | tertiary Material, `REF_TERTIARY_HEX` | `clocking`, `clockingOverload` |
| `demandRemoteWorkPlanning` | `#005585` | `info` subtle | `telework`, `remoteWorkByScheduleTypeOverload` |
| `demandScheduleChange` | `#1C6C09` | `success` subtle | `schedule`, `scheduleOverload` |
| `demandDefault` | `#525B75` | même gris que la déclaration | tout le reste |

`demandDeclaration` et `demandDefault` ont le même hex. Deux lignes : la lecture se fait par code.

`#9A5A3A` est aussi le compteur `PRE`. Autre ligne.

---
---
---

## Seed

Dans le seed required de `ColorPalette`. `isPalette` false. Pas une recopie dans dev, demo, demo-arte.

`labelShort` = le libellé de famille (Déclaratif, Pointage, Télétravail planning, Changement d'horaire, Défaut). `labelLong` = les alias de la table, et la note : pastille sans code, pas la couleur de statut ni celle du type de workflow.

---
---
---

## Front

FindMany du brief [11](./GTA-1963-11-colors-dynamic---palette.md), `where: { isPalette: false }`, un chargement pour ces cinq codes.

`resolveDemandTypeColorKey` renvoie le `code` de la table, plus `colorsDemandType`. Même aiguillage qu'aujourd'hui. Spec à côté du fichier, sans `$typesGraphql`, dans la CI.

`DemandTypeLabel` affiche un `Badge` avec ce hex. Le contenu est le `label`. Le voile de libellé peut rester : ce n'est pas la teinte.

`DemandTypeCell` ne change pas. Son icône suit la teinte d'un droit. Brief [24](./GTA-1963-24-colors-dynamic---droits.md).

---
---
---

## Onglet Types de demande

Panneau `types-demande` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Les cinq pastilles. `title` = `labelShort`. Sous chacune, les alias (`declarationDays`, `clockingOverload`, …). Liste vide ou erreur : le dire.

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- Statuts et pastille de type workflow : [17](./GTA-1963-17-colors-dynamic---workflow-statuts.md).
- Entrée / Sortie d'un pointage : [23](./GTA-1963-23-colors-dynamic---pointages.md). `demandClocking` est la famille de demande, pas la puce Entrée ou Sortie.
- `colors-demand-type.const.ts` reste exporté. `DemandTypeLabel` n'y lit plus.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
