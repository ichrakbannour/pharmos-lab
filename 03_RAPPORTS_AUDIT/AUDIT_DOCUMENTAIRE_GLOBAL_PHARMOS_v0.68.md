# PHARM'OS — Audit documentaire global v0.68

**Date :** 29/11/2026  
**Périmètre :** comparaison détaillée des sources archivées EXT02 v1.0.6 et EXT05 v1.0.7 avec les copies publiées ; réconciliation documentaire des annotations PO omises.  
**Référence PO :** matrice D1–D86 v1.3.5 et clarifications PO datées ultérieures.  
**Nature :** audit documentaire uniquement.

## 1. Conclusion

La comparaison a confirmé que les copies EXT02 et EXT05 publiées dans GitHub sont des versions condensées, et non des reproductions intégrales de leurs sources archivées :

- EXT02 v1.0.6 : 947 lignes source contre 805 lignes dans la copie publiée.
- EXT05 v1.0.7 : 917 lignes source contre 826 lignes dans la copie publiée.

Pour EXT02, l'écart le plus significatif concerne les annotations PO QPF du 10/11 intégrées à la source v1.0.6, mais non reprises dans la copie courante : journée comptable distincte des sessions, conditions de blocage de clôture, traitement de `A_REGULARISER`, traçabilité des régularisations, ainsi que décisions E/F/I sur les alertes PHARM'OS CONTROL & AUDIT. Un nouvel addendum détaille ces règles et les réserves restantes.

Pour EXT05, la source v1.0.7 conserve des workflows, permissions, validations et tests de conception détaillés. Ils ne doivent pas être réactivés en bloc : D61/D66 sont caduques, D74/D75 prévalent, et la décision PO du 20/11 gouverne l'exécution immédiate après permission explicite, sans approbation systématique de chaque transaction. Les noms et portées de permissions encore non arbitrés restent ouverts.

## 2. Comparaison EXT02

Source : `docs/EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md`, SHA-256 `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0`.  
Copie actuelle : `02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md`, Git blob `36eedb67d41bbd1b69d014e5de8cfb929b2d4afb`.

Les points suivants sont explicitement rétablis dans l'addendum de comparaison :

1. Journée comptable et sessions : objets distincts ; plusieurs sessions par journée ; clôture d'une session distincte de celle de la journée ; opérations hors session rattachées explicitement.
2. Clôture définitive : blocage si session ouverte, suspendue, en comptage, `A_VALIDER`, `CONTESTEE`, ou `ecart_statut=A_REGULARISER`. La session, le collaborateur et le motif bloquant doivent être identifiés.
3. `A_REGULARISER` : demeure un état de `ecart_statut`, ne devient jamais un statut de session ; la régularisation et son auteur doivent être tracés.
4. Gouvernance de la régularisation : l'ADMIN conserve le droit et peut déléguer à un collaborateur nommément désigné, dans un périmètre contrôlable et révocable. Le nom de permission, les types d'écarts et le schéma de traçabilité restent à préciser ; aucun n'est inventé.
5. Alertes RH : niveaux, cycle de vie, preuves, réouverture et accès selon périmètres, selon décisions PO E/F/I du 10/11. Les questions expressément non tranchées restent ouvertes.

Le complément ne clôt pas QPF-19, ne crée aucune permission/table/colonne et ne transforme pas les propositions D17–D26 en arbitrages. Il complète l'addendum QPF déjà publié ; les deux addenda ont des périmètres distincts.

## 3. Comparaison EXT05

Source : `docs/EXT05_ANNULATIONS_RETOURS_DELEGATIONS_v1.0.7.md`, SHA-256 `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96`.  
Copie actuelle : `02_EXTENSIONS/EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md`, Git blob `dab4bb2287da635739fbf8693945727a996bf8cc`.

La source conserve les sections détaillées de workflows A–F, règles transactionnelles, idempotence, contrôle de réintégration, délégation, exigences réglementaires, matrices de tests et traçabilité. Leur présence dans la source signifie spécification documentaire, pas implémentation ni test exécuté.

Règles de priorité :

- D61 (fenêtre de 15/30 minutes) et D66 sont caduques.
- D74 : pas d'attribution par défaut de `stock.return.decide`, octroi individuel explicite requis.
- D75 : règle du jour calendaire.
- Décision PO du 20/11 : l'ADMIN titulaire corrige/annule ses propres opérations ; le collaborateur agit sur ses propres opérations uniquement si la permission correspondante lui a été préattribuée explicitement ; une opération autorisée est exécutée immédiatement, sans approbation transactionnelle systématique ; aucun pouvoir ADMIN implicite pour le remplaçant.
- Noms, découpages, portée, durée et plafonds des permissions encore non arbitrés restent ouverts.
- Les scénarios de tests et le séquencement 5d/7b/10/11/13 ne sont pas des résultats de test ni un GO de développement.
- Le tiers payant CNAM/mutuelles reste exclu de la V1 par INC-06 option B.

## 4. Livrable de réconciliation

[Addendum de comparaison détaillée EXT02/EXT05](../02_EXTENSIONS/ADDENDUM_COMPARAISON_DETAILLEE_EXT02_EXT05_SOURCES_V1_0_6_V1_0_7_20261129.md).

Il complète :
- l'[addendum QPF EXT02](../02_EXTENSIONS/EXT02_ADDENDUM_RECONCILIATION_QPF_JOURNEE_COMPTABLE_V1_0_6_20261129.md) ;
- l'[addendum de provenance EXT02–EXT06 et R1–R55](../02_EXTENSIONS/ADDENDUM_PROVENANCE_RECONCILIATION_SOURCES_EXT02_EXT04_EXT05_EXT06_20261129.md) ;
- l'[addendum EXT06 v1.1.6](../02_EXTENSIONS/EXT06_ADDENDUM_RECONCILIATION_SOURCE_V1_1_6_MATRICE_PO_V1_3_5_20261129.md).

## 5. Actions documentaires restantes

| ID | Action | État |
|---|---|---|
| SRC-02 | Finaliser la réconciliation EXT02, notamment les renvois vers les décisions et clarifications QPF/CONTROL & AUDIT | Addenda publiés ; intégration dans la copie principale à arbitrer séparément |
| SRC-03 | Comparaison détaillée EXT04 source v1.0 / copie option B | À poursuivre ; périmètre V1 option B déjà documenté |
| SRC-04 | Compléter les écarts EXT05 non couverts par les addenda existants | Comparaison structurée publiée ; vérifier les éventuels détails métier résiduels |
| SRC-05 | Reprise sélective des blocs EXT06 non représentés dans la copie actuelle | Addendum détaillé publié ; reprise contrôlée à poursuivre |
| SRC-07 | Consolider R1–R55 et les validations externes VEF-01 à VEF-13 sur sources officielles | Ouvert ; aucune validation externe obtenue |

## 6. État technique et gouvernance

- Aucun code, test, build, migration, déploiement ou service touché.
- Aucun changement DEMO, PM2, systemd ou réparation EXT4.
- PR-0 STOCK : **NON VALIDÉ** ; phase 2 : **SUSPENDUE** ; migration 0022 : non créée.
- QPF-19 et les points réglementaires demeurent ouverts.
- Aucun D87 créé ; compteurs PO inchangés.

---
**Fin de l'audit documentaire global v0.68.**
