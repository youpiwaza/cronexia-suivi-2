# DCP collaborateur — afficher l'exercice en prise

Périmètre : le droit seedé **DCP** seulement. `DCP_TEST` (droit créé à la main dans l'audit dynamique) est hors sujet. Le filtre reste `arRights.code === 'DCP'`. Aucune page, query ou spec n'ajoute un second code.

Les lignes d'exercices admin et le graphique des mouvements ressource collent déjà aux instances générées. Ils ne bougent pas. RTT, TT et RC restent sur les compteurs d'événements.

Date de recette : 17/12/2026, collaborateur Maxime Chevasson (`123456A`).

## Ce qui clochait

Deux exercices DCP se chevauchent à cette date :

- **2025**, prise `01/06/2026–31/05/2027` : environ 25 acquis, 19 pris. C'est le solde encore posable.
- **2026**, acquisition `01/06/2026–31/05/2027`, prise `01/06/2027–31/05/2028` : environ 12,5 en cours, 0 pris.

Mes droits somait déjà les `ArMovementInstance`, mais `pickExercise` gardait d'abord la fenêtre d'**acquisition**. La carte montrait donc l'exercice 2026 : période `01/06/2027–31/05/2028`, solde 12,5, pris 0. Les 19 prises étaient sur « Exercice précédent ».

L'accueil, le détail d'une demande et le calendrier ne passaient pas par cette somme. Ils lisent `EmployeeRightsBalanceSource`, qui prend `ArResourceBalance` et, pour le DCP, l'exercice ouvert dont la fin de prise est la plus tardive. C'est l'exercice 2027, encore à 0 : la génération écrit le solde à la date de calcul, une prise CP ultérieure ne le met pas à jour. Le RTT à 19 venait des compteurs, faute de ligne DRTT.

```mermaid
flowchart LR
  instances[ArMovementInstance DCP]
  stored[ArResourceBalance]
  page[Mes droits]
  source[EmployeeRightsBalanceSource]
  widgets[Accueil demande calendrier]
  instances -->|"avant: fenêtre d'acquisition"| page
  stored -->|"avant: prise ouverte la plus tardive"| source
  source --> widgets
```

## 1. L'exercice par défaut est celui en prise

Fichier : [`employee-rights-dcp-movements.ts`](../../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-dcp-movements.ts).

Ordre de `pickExercise` :

1. Fenêtre de prise qui contient la date de référence. Plusieurs : le `takeStart` le plus tardif.
2. Sinon la fenêtre d'acquisition qui contient la date. Même départage qu'avant.
3. Sinon la fin de prise la plus tardive.

Une fixture qui n'a que l'exercice 2026 reste sur cet exercice au 14/12/2026, parce que sa prise commence le 01/06/2027. Le cas à deux exercices (prise 2025 et acquisition 2026 contiennent toutes les deux la date) retombe sur **2025**.

`employeeRightsCurrentExerciseYear` lit toujours l'année d'acquisition de l'exercice retenu. Le sélecteur devient « Exercice en cours 2025 », « Exercice suivant 2026 » (les 12,5). L'exercice 2027 ne tient plus dans les trois créneaux. Précédent et suivant restent les voisins par date de début d'acquisition.

Spec [`employee-rights-dcp-movements.spec.ts`](../../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/employee-rights-dcp-movements.spec.ts), seulement là où l'exercice choisi change :

- les deux exercices présents : année `2025`, pas `2026` ;
- « deux exercices » : la prise gagne (`ex-2025`, période `01/06/2026–31/05/2027`) ;
- deux prises qui contiennent la date : le début le plus tardif ;
- l'exercice 2025 est maintenant l'exercice en cours. Les 25 et la prise future s'affirment sur la période par défaut ; la prise future compte seulement avec `includeFutureTakes` ;
- « exercice précédent » repart d'un exercice plus ancien, et compte encore les lignes après la date de référence.

Les cas à un seul exercice 2026 (mensualités, transfert, prise future sur ce même exercice) ne changent pas.

## 2. Un seul total DCP pour les écrans collaborateur

[`EmployeeRightsBalanceSource.svelte`](../../../../cronexia-gta-front-v2/app/src/routes/components/cronexia/rights-employee/EmployeeRightsBalanceSource.svelte) charge aussi le journal (`fetchEmployeeRightsDcpMovements`) pour le même matricule, puis `applyEmployeeRightsDcpMovements` à aujourd'hui (`employeeRightsReferenceDate(null)`) avec `{ period: 'current', includeFutureTakes: true }`.

`includeFutureTakes: true` aligne les widgets sur Mes droits quand « Afficher à la date du jour » est coupé : un CP déjà posé après aujourd'hui (21–23/12) reste dans les 19. Journal vide ou requête en échec : la carte reste sur `ArResourceBalance` ou les compteurs. RTT, TT et RC ne sont pas remplacés.

Les deux requêtes partent ensemble. L'affichage attend les deux. Une réponse arrivée après un changement de matricule est ignorée, pour ne pas flasher 0 puis le vrai solde.

Pas de modification de `WidgetMesDroits`, des panneaux de demande ni de `CalendarSidebar` : ils rendent déjà cette source. La colonne CP de l'équipe s'en sert aussi, donc elle affiche le même chiffre DCP. Mes droits appliquait déjà le correctif ; l'étape 1 change sa carte par défaut.

## Contrôle

Les specs n'importent pas d'enum `$typesGraphql`. Ne pas les ajouter à `test.exclude` de `vite.config.ts`.

Depuis `cronexia-gta-front-v2/app` :

```bash
bun run test src/routes/components/cronexia/rights-employee/employee-rights-dcp-movements.spec.ts
```

Puis, en collaborateur Maxime, les quatre écrans montrent la même carte DCP : période `01/06/2026 – 31/05/2027`, acquis environ 25, pris 19, solde environ 6. « Exercice suivant » sur Mes droits garde les 12,5 en cours. Le RTT reste à 19. L'exercice admin 2025 et le graphique des mouvements restent inchangés.

## Résumé du correctif

Le collaborateur voyait soit l'exercice encore en acquisition (12,5 en cours, 0 pris), soit un solde stocké plus tardif figé à 0. Le DCP par défaut est maintenant l'exercice dont la prise contient la date : au 17/12/2026, l'exercice 2025, période `01/06/2026–31/05/2027`. Mes droits, l'accueil, le détail de demande, le calendrier et la colonne d'équipe lisent ce même total de mouvements, prises à venir comprises. L'exercice 2026 (12,5 en cours) est l'exercice suivant. RTT, TT, RC, l'admin et `DCP_TEST` ne changent pas.
