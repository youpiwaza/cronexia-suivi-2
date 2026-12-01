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

### ⛓️ Contraintes de tailles de champs textes dynamiques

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

### 🎨 Couleurs dynamiques

Actuellement les couleurs sont gérées en dur dans le front. Il faut les rendre dynamique.

- 💾 Nouvelle table rapide pour stockage des couleurs par défaut
- 💾 Stockage d'un code hexadécimal dédié dans la table concernée ~ `schedule.prisma`
  - optionnel avec valeur par défaut
  - Chaine de caractères > 7 caractères maximum
- Mise à jour de l'ensemble du flux de données
  - Backend
    - NestJs
    - GraphQL
  - Frontend
    - query graphql
    - api (si besoin)
    - hors scope: mise à jour de chacune des pages
- 🎨🦾🧰 Front > fonction utilitaire réutilisable de génération de l'ensemble des couleurs dérivées (texte, contour, fond, & même chose pour les couleurs du thème "sombre")
- ⬆️🎨 Remplacer dans l'ensemble des pages front concernées
  - 🧮 Inventorier
- ⚰️ Supprimer les valeurs en dur deprecated

#### A passer également pour les Events

Moez travaille dessus, ça évitera le doublon de réflexion et les éventuels conflits

Inclus les absences

#### A passer également pour les SSD / plages horaires

Tant qu'on a les mains dedans

#### A passer également pour les Workflows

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

TODO

---
---
---

## Formulaires

Les plafonds de longueur sont gérés côté backend. Voir [les contraintes de longueur](./GTA-1906-02-front-schedules-text-length-constraints.md).

---
---
---

## Fonctions avancée de convénience

TODO, ~ dupliquer
