# Couleurs dynamiques — rôles

Brief d'exécution. Règles : [GTA-1963-01](./GTA-1963-01-colors-dynamic.md). Colonne : [02](./GTA-1963-02-colors-dynamic---database-adjusts.md). Pastille : [10](./GTA-1963-10-colors-dynamic---composants-normalises.md).

`UserProfile.color` seulement. Pas de ligne `ColorPalette`. Pas de colonne sur `UserProfileInstance` : l'instance affiche la couleur de son profil.

Rien ne peint un rôle aujourd'hui. Le choix de profil a une icône. Le `roleTone` de la frise de demande est un statut (succès, attente, refus), pas le rôle. On n'y touche pas.

Pas de teinte nouvelle. Chaque hex est un `text-emphasis` clair déjà dans `theme.css`.

---
---
---

## Hex

| Code | Hex | Source |
| --- | --- | --- |
| `SUPER_ADMIN` | `#073A61` | `--cronexia-primary-text-emphasis` |
| `ADMIN` | `#005585` | `--cronexia-info-text-emphasis` |
| `HR_MANAGER` | `#BC3803` | `--cronexia-warning-text-emphasis` |
| `MANAGER` | `#1C6C09` | `--cronexia-success-text-emphasis` |
| `EMPLOYEE` | `#525B75` | `--cronexia-secondary-text-emphasis` |

`N_PLUS_2` est commenté dans le seed. Pas de couleur.

`color` null au rendu : `#525B75`, le même que `EMPLOYEE`. Pas de catégorie.

---
---
---

## Seed

`seeds-new/01-required/user-profile/user-profile.seed.ts`. Les cinq `create` ci-dessus. Commun aux trois jeux, parce que les profils sont required. Pas une recopie dans dev, demo ou demo-arte, et pas dans le seed `ColorPalette`.

---
---
---

## Back

Module déjà en place : `app/src/user-profiles/`. `color` nullable après `rank`, avant `conflictMode`.

Modèle, entité, create, createMany, where, orderBy. Optionnel. `@Matches` `#` + 6 hex s'il est envoyé. L'update hérite du create.

---
---
---

## Front

Ajouter `color` à `lib/graphql/user-profile/queries/userProfiles.ts` (`userProfileModelSelection`) et à `userProfilesCodes.ts`. Les queries qui ne font qu'un `connect` par code n'en ont pas besoin.

Résolution, sans `$typesGraphql` : hex valide, sinon `#525B75`. Spec dans la CI.

Pastille `Badge` à côté du libellé, l'icône reste :

- `ProfileChoiceStep.svelte`
- `ProfilChange.svelte`

`title` = `label`. On ne recolore pas `WorkflowDemandTimelinePerson`.

---
---
---

## Onglet Rôles

Panneau `roles` de `demo/(page)/color-dynamic/+page.svelte`. Les autres panneaux restent « à venir ».

`GET /api/user-profiles`. Une pastille par profil : contenu `code`, `title` = `label`, `hex` résolu. Le `rank` à côté. Liste vide ou erreur : le dire.

Pas de formulaire d'édition.

---
---
---

## Hors de ce brief

- Menus, même s'ils filtrent par rôle : [25](./GTA-1963-25-colors-dynamic---menus.md). Pas de couleur sur `MenuLink`.
- `demo/(page)/color/` et `demo/components/color/` restent legacy. On ne les édite pas.
- L'agent ne lance pas `bun run test`.
