# Couleurs dynamiques — types de champs

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Seed palette : [03](./GTA-1963-03-colors-dynamic---seeds-partages.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

Lignes `ColorPalette`, `isPalette` false. Une ligne par valeur de `resourceFieldTypeEnum`. Pas une colonne sur `ResourceField` : deux champs `String` ne doivent pas pouvoir diverger.

Le sélecteur (`isPalette` true) ne les montre pas. Le `code` est la valeur d'enum.

L'icône reste ce qui distingue le type. La couleur ne fait que suggérer la famille. Le tableau d'admin qui passe `withColor={false}` reste neutre : treize teintes empilées y faisaient une guirlande.

---
---
---

## Hex

`colors-field-type.const.ts`. Hex = `textCss` du bloc `light`.

| Code | Hex | Famille |
| --- | --- | --- |
| `String` | `#3F5974` | texte, bleu |
| `Number` | `#405F46` | nombre décimal, vert |
| `Integer` | `#316158` | nombre entier, teal |
| `EnumString` | `#5B5071` | référentiel texte, violet |
| `EnumNumber` | `#4D5476` | référentiel nombre, indigo |
| `Datetime` | `#6C5035` | date, orange |
| `HoursMinutes` | `#635532` | heures, ambre |
| `Boolean` | `#6E4A5B` | vrai/faux, rose |
| `ResourcePicker` | `#2E5F68` | sélecteur de ressources, cyan |
| `BadgePicker` | `#505C3A` | sélecteur de badges, olive |
| `CyclePicker` | `#66514A` | sélecteur de cycles, brun |
| `UserProfileInstance` | `#644D6A` | valideurs et délégués, mauve |
| `OrganizationPicker` | `#724B47` | sélecteur d'organisation, rouge |
| `TodoOther` | `#54575A` | pas d'entrée `custom`, gris `default` |

`CyclePicker` n'est pas la couleur d'un cycle. Brief [12](./GTA-1963-12-colors-dynamic---cycles.md).

Type absent de la table au rendu : `#54575A`.

---
---
---

## Seed

Dans le seed required de `ColorPalette`. `isPalette` false. Pas une recopie dans dev, demo, demo-arte.

`labelShort` = la famille de la table (le libellé déjà affiché sur la pastille). `labelLong` = note dev : type de champ, pas une couleur de fiche. Pour `CyclePicker`, préciser que ce n'est pas `Cycle.color`.

---
---
---

## Front

Les lignes passent par le findMany du brief [11](./GTA-1963-11-colors-dynamic---palette.md), `where: { isPalette: false }`. Un seul chargement pour ces codes, pas un appel par pastille.

`FieldTypeBadge` garde l'icône, `withIcon`, `uniformWidth`, `withColor`. `withColor` false : pas de hex, rendu neutre actuel (`FieldsArray.svelte`). `withColor` true : `Badge` avec le hex de la ligne.

Résolution, sans `$typesGraphql` : hex de la ligne, sinon `#54575A`. Spec dans la CI.

`demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas. La page passe par `FieldTypeBadge`, donc elle suivra ce chargement.

---
---
---

## Onglet Types de champs

Panneau `types-champs` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

Les quatorze pastilles, icône comprise. `title` = `labelShort`. Une ligne en plus, la même pastille avec `withColor` false, pour montrer le neutre du tableau d'admin. Liste vide ou erreur : le dire.

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- Couleur d'une fiche ressource : il n'y en a pas.
- `colors-field-type.const.ts` reste exporté. `FieldTypeBadge` n'y lit plus.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
