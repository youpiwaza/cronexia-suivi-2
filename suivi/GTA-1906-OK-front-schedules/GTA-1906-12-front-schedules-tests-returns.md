# Ajustements suite aux tests de recettage

## Bloquants

1. À l'ouverture de “Cadre jour HJOUR” (seeds démo), la fiche affiche « Pointages invalides (hh:mm, dans l'ordre) », alors que le mode est « Géré par jour » et que les champs sont verrouillés. Si on change une couleur, la fiche indique bien « Modifications non enregistrées », mais aucun bouton Enregistrer n'apparaît.
2. Des pointages dans le désordre sont acceptés et faussent les calculs: saisir 08:00 / 12:00 / 11:00 / 17:00.

## Moins Critique

1. Code ou libellé court en doublon : message générique
  a. Le message est seulement « Enregistrement impossible. », sans dire quel champ pose problème.
2. le bouton Enregistrer n'apparaît qu'une fois le formulaire valide, sans indiquer ce qui manque ;
3. Paramètres à historique :le champs valeur prend n’importe quoi

---
Done

- ✅🔙 Retours PO : Virer bouton baguette magique
- //
- 🔙📌 Moez > Retours recettage dev à traiter
  - ✅ Bloquants
    - ✅🐛 À l'ouverture de “Cadre jour HJOUR” (seeds démo), la fiche affiche « Pointages invalides (hh:mm, dans l'ordre) », alors que le mode est « Géré par jour » et que les champs sont verrouillés. Si on change une couleur, la fiche indique bien « Modifications non enregistrées », mais aucun bouton Enregistrer n'apparaît.
      - 🔍 Géré en jour/dirigeants mais des  pointages théoriques quand même ?
        - Equivalent dev > pas de pointages théoriques
        - 🐛 2 x 12:00 ?
          - Checké commentaires dans les seeds, c'est pour avoir 2 périodes de 12h.
          - Pas compris
          - ✅ Je rajoute une exception pour HJOUR
          - ✅ Possibilité d'éditer si conditions OK
          - ✅ Commentaire dans le code avec investigations
    - //
    - ✅🐛 Des pointages dans le désordre sont acceptés et faussent les calculs: saisir 08:00 / 12:00 / 11:00 / 17:00.
      - En effet. à corriger
      - Mais attention de préserver l'affichage et les comportements des horaires de nuit (2 pointages)
      - Yeah non on peut aussi avoir des horaires de nuits à 4 clck
      - ⬆️📌 Rajouter plutôt un test pour 4 clockings > pas d'intervalle entre clockings 2 & 3 ?
        - ✅ 22:00, 02:00, 03:00, 06:00 // ok car 1h de pause entre 2 & 3h
        - ❌ 22:00, 03:00, 02:00, 06:00 // ko car 1h comptée dans les deux
  - //
  - Moins Critique
    - ✅🐛 Code ou libellé court en doublon : message générique
      - Le message est seulement « Enregistrement impossible. », sans dire quel champ pose problème.
      - ✅🐛 Corrigé pour schedule
      - ✅🐛 Corrigé pour cycles
    - //
    - ✅🐛 le bouton Enregistrer n'apparaît qu'une fois le formulaire valide, sans indiquer ce qui manque ;
      - Les champs requis sont indiqués mais pas remontés
      - ✅ admin/cycles > en draft, remonte les champs manquants/mal remplis > rapatrier le comportement
    - //
    - ✅🐛Paramètres à historique : le champs valeur prend n’importe quoi
      - 📌 Remplacé `InputText` par le champ `InputTime` normalisé
