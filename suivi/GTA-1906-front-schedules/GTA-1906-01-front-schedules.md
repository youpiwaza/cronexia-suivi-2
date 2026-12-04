# Rendre la page des Schedules dynamique, plan général

La page est déjà intégrée dans cronexia-gta-front-v2\app\src\routes\(app)\(without-filters)\admin\schedules

Implémenter le front:

- Rendre les couleurs dynamiques, actuellement en dur dans le front
- Affichage des données
- Comportements
  - Gestion du champ de recherche
  - Gestion des filtres
    - Par type
    - Par groupe utilisateur
    - Par modalité de gestion
- Gestion des formulaires

Contraintes:

- 🧩♻️ Création ou réutilisation de composants dédiés
  - Normalisation et homogénéisation des composants créés dans l'intégration
    - En particulier s'il s'agit de code html basique
    - 🚨 Attention aux props Svelte en vue de gérer l'ensemble des possibilités

---
---
---

## Travaux préliminaires

### ✅ Terminé / ⛓️ Contraintes de tailles de champs textes dynamiques

De nouvelle contraintes de limitation du nombre de caractères de certaines chaines de caractères est à implémenter, de manière dynamique

- Code 10 chars
- Libellé court 50 chars
- Libellé long 100 chars
- 💾🔧 Entrées dans la table config
- 🌱 Repasse sur les seeds
- 🦾♻️ Création d'une fonction utilitaire réutilisable
  - back
  - front
- 👌🐛 Erreur cronexia normalisée dans le dictionnaire backend

---

### ✅ Terminé / 🎨 Couleurs dynamiques

cf. cronexia-suivi-2\suivi\GTA-1963-colors-dynamic\GTA-1963-13-OK-colors-dynamic---schedules.md

#### ✅ Terminé / A passer également pour les Events

Moez travaille dessus, ça évitera le doublon de réflexion et les éventuels conflits

Inclus les absences

#### ✅ Terminé / A passer également pour les SSD / plages horaires

Tant qu'on a les mains dedans

#### ✅ Terminé / A passer également pour les Workflows

Tant qu'on a les mains dedans

---
---
---

## Page d'accueil

### 🧩♻️ Etude sur la normalisation des composants

- Rester DRY: Analyser le code en vue de réutiliser les composants existants.
- Création des composants manquants, en un seul exemplaire
  - Attention aux props, qui doivent permettre de gérer l'ensemble des cas possibles

### Tableau d'affichage principal des horaires

Réutiliser le composant `TableAdvanced` (cronexia-gta-front-v2\app\src\routes\components\common\tables\advanced\TableAdvanced.svelte) > 8 colonnes:

- Code
- Libellé court
- Libellé long
- Type
- Groupe
- Pointages théoriques
- Durée
- Modalité de gestion

### Affichage détail d'un horaire

- Graphique
- Pointages théoriques
- Champs calculés

---
---
---

## Page des détails

Fiche `/admin/schedules/{code}` et création `/admin/schedules/new` : [06](./GTA-1906-06-front-schedules-page-fiche.md). Le panneau sous le tableau de l'accueil n'a pas de route : [05](./GTA-1906-05-front-schedules-page-accueil.md).

---
---
---

## Formulaires

Les plafonds de longueur sont gérés côté backend. Voir [les contraintes de longueur](./GTA-1906-02-front-schedules-text-length-constraints.md).

Un brief par onglet :

- Général et pointages : [07](./GTA-1906-07-front-schedules-formulaire-general-pointages.md)
- Plages et événements : [08](./GTA-1906-08-front-schedules-formulaire-plages.md)
- Paramètres à historique : [09](./GTA-1906-09-front-schedules-formulaire-parametres.md)

---
---
---

## Fonctions avancée de convénience

TODO, ~ dupliquer. Pas de brief tant que le comportement n'est pas décrit.

---
---
---

## Découpage

| Brief | Sujet |
| --- | --- |
| [02](./GTA-1906-02-front-schedules-text-length-constraints.md) | Plafonds de longueur. Terminé |
| [03](./GTA-1906-03-front-schedules-composants-reutilisables.md) | Composants réutilisables |
| [04](./GTA-1906-04-front-schedules-donnees.md) | Données, mapper, routes catalogue |
| [05](./GTA-1906-05-front-schedules-page-accueil.md) | Page d'accueil `/admin/schedules` |
| [06](./GTA-1906-06-front-schedules-page-fiche.md) | Coquille de la fiche |
| [07](./GTA-1906-07-front-schedules-formulaire-general-pointages.md) | Formulaire Général et pointages |
| [08](./GTA-1906-08-front-schedules-formulaire-plages.md) | Formulaire Plages et événements |
| [09](./GTA-1906-09-front-schedules-formulaire-parametres.md) | Formulaire Paramètres à historique |
| [10](./GTA-1906-10-front-schedules-retrait-integration.md) | Retrait de `/_dev/integration/schedules` |

Ordre : 03 et 04 en parallèle, puis 05 et 06, puis 07, 08 et 09, puis 10.
