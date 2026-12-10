# Rendre la page des Cycles dynamique, plan général

La page est déjà intégrée dans cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\admin\cycles\+page.svelte

Implémenter le front :

- Affichage des données
- Comportements
  - Gestion du champ de recherche
  - Gestion des filtres
    - Par groupe utilisateur
    - Par modalité de gestion
- Gestion des formulaires

Pas de filtre par type. `Cycle.type` existe en base (`Daily schedules` par défaut). Le formulaire ne le montre pas. On n'ajoute pas ce contrôle.

Contraintes :

- 🧩♻️ Création ou réutilisation de composants dédiés
  - Normalisation et homogénéisation des composants créés dans l'intégration
  - En particulier s'il s'agit de code html basique
  - 🚨 Attention aux props Svelte en vue de gérer l'ensemble des possibilités

---
---
---

## Travaux préliminaires

### ✅ Terminé / ⛓️ Contraintes de tailles de champs textes

Déjà livré pour Cycle et Schedule. Voir [02](./GTA-1907-02-front-cycles-prerequis.md) et [GTA-1906-02](../GTA-1906-OK-front-schedules/GTA-1906-02-OK-front-schedules-text-length-constraints.md).

- Code, libellé court, libellé long
- Le contrôle back est la référence
- Le `maxlength` du formulaire cycle est le brief 04, pas un nouveau plafond

### ✅ Terminé / 🎨 Couleurs dynamiques

cf. cronexia-suivi-2\suivi\GTA-1963-colors-dynamic\GTA-1963-12-OK-colors-dynamic---cycles.md

`Cycle.color` seulement. Le calendrier du cycle peint les horaires, pas le cycle.

---
---
---

## Page d'accueil

### 🧩♻️ Etude sur la normalisation des composants

Brief [03](./GTA-1907-03-front-cycles-composants-reutilisables.md).

- Rester DRY : réutiliser les composants existants.
- Un seul exemplaire des pièces manquantes.
- Les props couvrent les cas déjà présents dans la maquette.

### Tableau d'affichage principal des cycles

`CycleCatalogTable` s'appuie déjà sur `TableAdvanced`. Sept colonnes :

- Code
- Libellé court
- Libellé long
- Groupe
- Enchaînement des horaires
- Jours
- Modalités de gestion

### Affichage détail d'un cycle

Panneau sous le tableau, sans route dédiée : [05](./GTA-1907-05-front-cycles-page-accueil.md).

- Calendrier (semaines, totaux)
- Tuiles : total du cycle, groupe, modalités déduites

Les modalités ne sont pas un champ du cycle. Elles sont déduites des horaires de la composition (`deduceCycleManagements`).

Supprimer est dans la barre du catalogue. Grisé sans ligne choisie, ou si le cycle est affecté : le survol est la phrase de l'API.

---
---
---

## Page des détails

Fiche `/admin/cycles/{code}` et création `/admin/cycles/new` : [06](./GTA-1907-06-front-cycles-page-fiche.md).

Supprimer est aussi sur la fiche existante, grisé de la même façon. `/new` ne l'a pas.

---
---
---

## Formulaires

Les plafonds de longueur sont gérés côté backend. Voir [02](./GTA-1907-02-front-cycles-prerequis.md).

L'écran a deux onglets. La composition est un brief à part, dans le premier onglet.

- Identification, indicateurs, aperçu : [07](./GTA-1907-07-front-cycles-formulaire-general.md)
- Composition et horaires disponibles : [08](./GTA-1907-08-front-cycles-formulaire-composition.md)
- Paramètres à historique : [09](./GTA-1907-09-front-cycles-formulaire-parametres.md)

---
---
---

## Dupliquer

Déjà décrit dans la maquette : copier le cycle choisi dans un nouveau brouillon. Pas de mutation dédiée. Le comportement reste dans le brief [06](./GTA-1907-06-front-cycles-page-fiche.md).

---
---
---

## Découpage

| Brief | Sujet |
| --- | --- |
| [02](./GTA-1907-02-front-cycles-prerequis.md) | Plafonds de longueur et couleurs. Déjà livrés |
| [03](./GTA-1907-03-front-cycles-composants-reutilisables.md) | Composants réutilisables |
| [04](./GTA-1907-04-front-cycles-donnees.md) | Données, mapper, routes catalogue |
| [05](./GTA-1907-05-front-cycles-page-accueil.md) | Page d'accueil `/admin/cycles` |
| [06](./GTA-1907-06-front-cycles-page-fiche.md) | Coquille de la fiche |
| [07](./GTA-1907-07-front-cycles-formulaire-general.md) | Identification, indicateurs, aperçu |
| [08](./GTA-1907-08-front-cycles-formulaire-composition.md) | Composition et horaires disponibles |
| [09](./GTA-1907-09-front-cycles-formulaire-parametres.md) | Paramètres à historique |
| [10](./GTA-1907-10-front-cycles-retrait-integration.md) | Retrait de `/_dev/integration/cycles` |

Ordre : 03 et 04 en parallèle, puis 05 et 06, puis 07, 08 et 09, puis 10.
