# Prérequis déjà livrés — catalogue des cycles

Découpage : [GTA-1907-01](./GTA-1907-01-front-cycles.md).

Rien à coder dans ce brief. Les deux chantiers ci-dessous couvrent déjà le cycle. Les briefs suivants les citent, ils ne les refont pas.

---
---
---

## Longueurs de texte

Brief horaires, qui inclut Cycle : [GTA-1906-02](../GTA-1906-front-schedules/GTA-1906-02-OK-front-schedules-text-length-constraints.md).

| Champ | Config | Défaut |
| --- | --- | --- |
| Code | `STRING___CODE___MAX_LENGTH` | 10 |
| Libellé court | `STRING___LABEL_SHORT___MAX_LENGTH` | 50 |
| Libellé long | `STRING___LABEL_LONG___MAX_LENGTH` | 100 |

Le contrôle est `assert-string-max-lengths.ts`, appelé sur `create`, `createMany` et `update` de `cycles.service.ts`. Au-delà du plafond, l'API renvoie `CRO_STR_000000001`.

Les codes dev raccourcis (`CJOUR`, `CJOURTT`, `CREPOS`, `CFIX7H1`, `CFIX7H2`) sont ceux du seed. `CYCLE_2X8` est inchangé. La fixture d'intégration garde d'anciens codes (`CYCLE_JOURNEE`, …). Ce n'est pas la liste API.

Le `maxlength` des trois `InputText` du formulaire cycle n'est pas posé ici. C'est le brief 04, avec le helper déjà en place `string-max-lengths.ts`. Pas de second helper.

---
---
---

## Couleurs

[GTA-1963-12](../GTA-1963-colors-dynamic/GTA-1963-12-OK-colors-dynamic---cycles.md).

`Cycle.color` seulement. Pas de couleur sur `CycleOnSchedule` ni `CycleOnResource`. Hex de repli `#24591C` quand `color` est vide. Le calendrier et l'aperçu peignent chaque horaire avec sa propre couleur.

---
---
---

## Hors de ce brief

- Tuiles et composants : [03](./GTA-1907-03-front-cycles-composants-reutilisables.md).
- Brancher le catalogue, le mapper, les routes : brief 04.
- Pages, formulaires, retrait de la maquette : briefs 05 à 10.
