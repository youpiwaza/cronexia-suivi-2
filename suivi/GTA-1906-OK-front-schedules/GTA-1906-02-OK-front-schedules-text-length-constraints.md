# ✅ Terminé / Contraintes de longueur des champs texte

Les plafonds de `code`, libellé court et libellé long sont lus dans la table `Config`. Ils ne sont pas figés dans le schéma Prisma ni dans GraphQL.

| Champ | Config | Défaut |
| --- | --- | --- |
| Code | `STRING___CODE___MAX_LENGTH` | 10 |
| Libellé court | `STRING___LABEL_SHORT___MAX_LENGTH` | 50 |
| Libellé long | `STRING___LABEL_LONG___MAX_LENGTH` | 100 |

Si une ligne est absente ou invalide, le contrôle retombe sur ces défauts.

## Backend

Le contrôle est dans `cronexia-gta-back/app/src/_utility/strings/assert-string-max-lengths.ts`. Il est appelé sur `create`, `createMany` et `update` :

- Cycle et Schedule : `code`, `labelShort`, `labelLong`
- ScheduleShiftType : `code` (plafond code), `label` (plafond du libellé court)

ScheduleShiftDetail n'a pas ces champs. Un champ non envoyé n'est pas recontrôlé. Au-delà du plafond, l'API renvoie `CRO_STR_000000001` : `{field} ne doit pas dépasser {maxChars} caractères.`

Fichiers :

- Config : `cronexia-gta-back/app/prisma/seeds-new/01-required/config/config.seed.ts`
- Erreur : `cronexia-gta-back/app/src/_utility/error/cronexia-error-dictionnary.ts`
- Services : `cycles.service.ts`, `schedules.service.ts`, `schedule-shift-types.service.ts`

## Seeds

Les libellés et les codes démo / démo-arte étaient déjà dans les limites. Seuls des codes dev ont été raccourcis. L'ordre des lignes, et donc les UUID, est inchangé. `CYCLE_2X8` reste tel quel.

| Avant | Après |
| --- | --- |
| `CYCLE_JOURNEE` | `CJOUR` |
| `CYCLE_JOURNEE_REMOTE` | `CJOURTT` |
| `CYCLE_REPOS` | `CREPOS` |
| `CYCLE_FIX7H_1` | `CFIX7H1` |
| `CYCLE_FIX7H_2` | `CFIX7H2` |
| `VAR_REMOTE_7H` | `HVAR7HR` |

Fichiers : `prisma/seeds-new/50-dev/cycle/cycles.dev.seed.ts`, `prisma/seeds-new/50-dev/schedule/schedules.dev.seed.ts`. La clé de modalité `HVAR7HR` est dans `prisma/seeds-new/_shared/schedule-time-management-methods.seed.ts`.

La clé du générateur de ressources reste `CYCLE_JOURNEE` (les JSON s'en servent). Le code enregistré est `CJOUR`.

Ces codes s'appliquent au prochain seed dev.

## Front

Pas de helper front, pas de `maxlength` sur les formulaires : les pages admin cycle, horaire et détail de plage ne sont pas branchées.

Les requêtes et routes existantes n'ont pas été modifiées. Elles lisent ou transmettent `code`, `labelShort` et `labelLong`, sans code de seed en dur.

- `cronexia-gta-front-v2/app/src/lib/graphql/cycles`
- `cronexia-gta-front-v2/app/src/lib/graphql/schedules`
- `cronexia-gta-front-v2/app/src/routes/api/cycles`
- `cronexia-gta-front-v2/app/src/routes/api/schedule`

Les routes `api/schedule` (`create`, `update-many`, `delete`) affectent un horaire déjà existant à une ressource. Elles ne créent pas l'horaire.
