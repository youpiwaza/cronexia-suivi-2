# Formulaire — Général et pointages

Brief d'exécution front. Découpage : [GTA-1906-01](./GTA-1906-01-front-schedules.md). Données : [04](./GTA-1906-04-OK-front-schedules-donnees.md). Composants : [03](./GTA-1906-03-OK-front-schedules-composants-reutilisables.md). Fiche : [06](./GTA-1906-06-OK-front-schedules-page-fiche.md).

Premier onglet de `ScheduleCatalogForm.svelte` : « Général et pointages ». Seul appelant : le layout `(fiche)`. Les deux autres onglets sont les briefs 08 et 09. La coquille est le brief 06.

Le brouillon affiché est déjà le vrai (`bind:draft`). Les fonctions de `schedule-catalog-view.ts` font déjà le comportement de la maquette. On ne les réécrit pas.

Deux retraits : la case Actif, et les trois durées d'absence en dur.

Fichier : `cronexia-gta-front-v2/app/src/routes/components/cronexia/schedule-catalog/ScheduleCatalogForm.svelte`. Spec : `schedule-catalog-view.spec.ts`, à côté de `schedule-catalog-view.ts`. Pas de fichier nouveau. Pas de query. Pas de mapper.

---
---
---

## 1 · Identification

Champs déjà branchés. On n'y touche pas.

| Champ | Composant | Note |
| --- | --- | --- |
| Code, Libellé court, Libellé long | `InputText` | `maxlength` posé par le brief 04. L'unicité est refusée par l'API, le message remonte par le brief 06 |
| Type | trois radios : Travail, Télétravail, Repos | aide sous chaque libellé, inchangée |
| Couleur | `InputColorPalette` | le hex retenu met à jour `draft.color` via `scheduleColorFromHex`. Aperçu : `ScheduleCatalogChip` |
| Groupe | `InputEnum` | `Tous` en tête, puis les groupes chargés (`scheduleGroupOptions` sur la liste de la fiche) |

Retirer la case Actif. C'est le seul endroit qui écrit `draft.active`. Le mapper pose toujours `active: true` (brief 04). Le badge « Inactif · lecture seule » du titre dépend de `readOnly`, lui-même `!draft.active`. Le retirer avec la case. `readOnly` reste faux. `ScheduleCatalogRanges` et `ScheduleCatalogParameters` le reçoivent toujours, à faux. Le brief 08 s'appuie là-dessus.

`pickKind` reste. Choisir Repos pose les modalités à `ALL`. Choisir Travail ou Télétravail alors que les modalités sont `ALL` les ramène à Heures théoriques et Pointages. Le radio Repos est désactivé quand le mode courant est « Géré par jour ».

---
---
---

## 2 · Modalités de gestion

Déjà en place : quatre cases, dans cet ordre, via `scheduleManagementChoices`. Cocher les quatre enregistre `ALL` et le badge affiche « Toutes (par défaut) ». Décocher depuis « Toutes » retire une seule modalité. `toggleManagement` fait déjà ça.

Libellés à l'écran : `scheduleManagementLabels` — Heures théoriques, Pointages, En jours, Dirigeants. Les libellés longs envoyés au back restent dans `LABEL_FROM_MANAGEMENT` du mapper (`En heures avec pointages théoriques`, `En heures avec pointages réels`, `En jours`, `Dirigeants`). Ce formulaire ne manipule que les codes de vue.

Verrou, `lockedManagements`, déjà en place :

- Heures théoriques ou Pointages, sans modalité jour : En jours et Dirigeants sont grisés.
- En jours ou Dirigeants, sans modalité horaire : Heures théoriques et Pointages sont grisés.
- `ALL`, ou un mélange des deux familles : rien n'est grisé.
- Repos : pas de verrou. Le repos peut cumuler toutes les modalités.

On conserve le cas déjà dans la maquette. Modalités jour seules, et liste de pointages vide : le mode reste « Géré par jour ». Les radios de mode et le radio Repos restent désactivés. Les modalités horaires restent grisées. On n'ajoute pas de sortie.

---
---
---

## 3 · Mode de définition

Déjà en place. Trois radios : 2 pointages, 4 pointages, Géré par jour. Le repos n'est pas un radio : il vient du type, et `scheduleDefinitionMode` renvoie `REST`.

Les radios sont désactivés quand les pointages ne sont pas saisissables. Saisissable : pas repos, et au moins une modalité horaire (`ALL`, Heures théoriques ou Pointages). `hasHourlyManagement`.

Une création part de `managements: []` et `clockings: []` (brief 06). `hasHourlyManagement` est faux : les radios restent désactivés tant qu'aucune modalité horaire n'est cochée. Le mode affiché est « Géré par jour », parce que la liste de pointages est vide.

Changer de mode appelle `clockingsForMode`, déjà :

- 2 pointages : la première et la dernière heure déjà saisies, sinon `08:00` et `17:00`.
- 4 pointages : les quatre heures si elles y sont, sinon la première, `12:00`, `13:00`, et la dernière. Liste vide : `08:00`, `12:00`, `13:00`, `17:00`.
- Géré par jour : liste vide. À l'enregistrement, `isManagedByDay` est vrai et les quatre heures sont nulles (`clockingWrites`, brief 04). Repos : `isManagedByDay` faux, les quatre heures nulles, même si le brouillon garde encore des heures.

---
---
---

## 4 · Pointages théoriques

Déjà en place. Quatre `InputText`, libellés inchangés : `Pointage 1 · Arrivée`, `Pointage 2 · Pause`, `Pointage 3 · Reprise`, `Pointage 4 · Départ`. En mode 2 pointages, Pause et Reprise sont en lecture seule (créneaux 2 et 3 vides). La saisie validée passe par `normalizeTimeInput`, au `onchange`.

Badge : « Valide », ou « Pointages invalides (hh:mm, dans l'ordre) ». La règle reste `scheduleClockingsValid` : zéro, deux ou quatre heures `HH:mm`, strictement croissantes.

Si les pointages ne sont pas saisissables, la phrase actuelle reste : ils se saisissent pour les horaires gérés en heures théoriques ou par pointages. `readOnly` est faux après le retrait de la case Actif.

Frise : `ScheduleCatalogTimeline`, pas une copie. Sans pointage, le message vide est « Aucun pointage défini » en création, « Jour de repos, sans heures » pour un repos, « Journée comptée entière, sans heures » sinon.

---
---
---

## Valeurs calculées

Tuiles du brief 03 (`ScheduleCatalogTiles`). Le calcul suit le brouillon, et seulement des pointages valides (`effectiveClockings`). On n'affiche pas `calc_*` : ils décrivent le dernier enregistrement, pas la saisie en cours.

Ordre déjà dans `computedValues`. On ne le change pas.

| Tuile | Texte |
| --- | --- |
| Nombre de pointages | le nombre, ou `-` s'il n'y en a pas |
| Durée matin | en `h:mm` pour quatre pointages, sinon `-` |
| Durée après-midi | en `h:mm` pour quatre pointages, sinon `-` |
| Durée de la journée | en `h:mm`, ou `-` si elle n'est pas calculable |
| Pause | en `h:mm` pour quatre pointages, sinon `-` |

La phrase sous les tuiles reste telle quelle : « Utilisées pour les absences d'une demi-journée ou d'une journée : le matin et l'après-midi sont décomptés séparément. »

---
---
---

## 5 · Décompte des absences

Déjà visible seulement en mode « Géré par jour », et pas sur un nouvel horaire (`mode === 'BY_DAY' && !isNew`).

Remplacer la constante `ABSENCES`. Elle pose `3:45`, `7:30`, et « h:mm · à compter du 01/01/2025 ».

Libellés des trois `DetailField`, inchangés : « Absence le matin (ABS_AM) », « Absence l'après-midi (ABS_PM) », « Absence à la journée (ABS_JOUR) ».

La valeur est celle en vigueur aujourd'hui dans `draft.parameters`, via `valueAt(history, todayIso())`. Les deux fonctions sont dans `schedule-parameters-view.ts`. Le texte affiché est `value`, déjà en `h:mm` par `parametersFromRaw`. Rien en vigueur : `-`.

La mention sous le champ est `formatFrDate(effectDate)`, et rien d'autre. `effectDate` est un ISO `yyyy-mm-dd`. Pas de date : pas de mention.

La query fiche charge déjà `scheduleNbrVals` (`value`, `effectDate`, `scheduleReference.code`). La création part de `parameters: {}`. Pas d'appel en plus.

On ne modifie pas l'historique ici. C'est le brief 09.

---
---
---

## Hors de ce brief

- Routes, toolbar, modales, sélecteur : [06](./GTA-1906-06-OK-front-schedules-page-fiche.md).
- `maxlength`, mapper, `LABEL_FROM_MANAGEMENT`, `clockingWrites` : [04](./GTA-1906-04-OK-front-schedules-donnees.md).
- Frise et tuiles : [03](./GTA-1906-03-OK-front-schedules-composants-reutilisables.md).
- Onglet Plages et événements : brief 08. Le prop `readOnly` y reste, reçu à faux.
- Onglet Paramètres à historique : brief 09.
- Pas de nouveau composant, pas de query, pas de mapper.

---
---
---

## Tests

Règles : `cronexia-gta-front-v2/instructions-tests-unitaires.md`.

Les six fonctions sont déjà exportées par `schedule-catalog-view.ts`. Ce module n'importe pas `$typesGraphql`. `schedule-catalog-view.spec.ts` est déjà dans la CI. On y ajoute les cas, sans entrée dans `test.exclude`.

`normalizeTimeInput` est déjà couvert. On n'y revient pas.

- `lockedManagements` : horaire seul, jour seul, `ALL`, mélange.
- `toggleManagement` : quatre cases cochées deviennent `ALL`. Décocher depuis `ALL` retire cette seule modalité.
- `hasHourlyManagement` : `ALL`, heures, jours seuls, liste vide.
- `scheduleDefinitionMode` : repos, quatre heures, deux heures, liste vide.
- `clockingsForMode` : deux heures, quatre heures, géré par jour.
- `scheduleClockingsValid` : vide, deux heures, quatre heures, ordre décroissant, texte invalide.

`valueAt` est déjà couvert par `schedule-parameters-view.spec.ts`. Pas de spec de composant. Pas de `$typesGraphql`, pas de `vi.mock`, pas de copie d'enum.

Une spec qui charge malgré tout un enum runtime depuis `$typesGraphql` s'ajoute en fin de `test.exclude` dans `cronexia-gta-front-v2/app/vite.config.ts`.

L'exécutant ne lance pas les tests depuis l'agent. Depuis `cronexia-gta-front-v2/app/` :

```bash
bun run test
```
