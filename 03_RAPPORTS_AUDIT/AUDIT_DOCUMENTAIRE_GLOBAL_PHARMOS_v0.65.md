# Audit documentaire global PHARM'OS — v0.65

**Date :** 29/11/2026  
**Périmètre :** EXT04 publiée, matrice PO D1–D86 v1.3.5, arbitrage INC-06 / option B du 27/11/2026 et audit global v0.61.  
**Nature :** réconciliation documentaire ; aucune modification de code, schéma, test, build, migration, DEMO ou service.

## 1. Références contrôlées

- EXT04 publiée : `02_EXTENSIONS/EXT04_CNAM_CONVENTIONS_ASSURANCES.md`, blob Git `07fa87bd0a35d53411b4aff3300740bbe7fc8a53`, 80 855 caractères, version affichée 1.0.
- Matrice PO D1–D86 v1.3.5 : `04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md`.
- Arbitrage INC-06 / option B : section 8 quaterdecies de la matrice v1.3.5.
- Audit antérieur : `03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.61.md`.

La copie EXT04 confirme en introduction et au §10/D44 que la V1 est limitée au remboursement par l'assuré et aux conventions privées ; aucune convention n'est active par défaut ; le tiers payant CNAM/mutuelles est exclu de la V1. L'activation CNAM future requiert les vérifications officielles et une validation PO distincte.

## 2. Écart documentaire confirmé

La règle est correctement exprimée dans l'introduction et dans D44, mais le reste du document conserve des éléments détaillés de la cible complète :
- écrans et panneau de caisse montrant des parts organismes et une cascade ;
- workflows de tiers payant et sélection de couvertures ;
- tables de créances, bordereaux, décomptes, règlements et lettrage ;
- calcul des parts organismes et cycle de créance ;
- permissions spécialisées ;
- scénarios de tests tiers payant ;
- lot 7b présenté comme lot de développement.

Ces éléments peuvent être conservés comme modèle conceptuel de compatibilité future. Toutefois, sans signalétique explicite à proximité, leur niveau de détail peut être lu à tort comme une fonctionnalité V1 disponible ou autorisée. C'est l'écart de cohérence documentaire à corriger ; il ne signifie pas que l'arbitrage D44 est absent.

## 3. Statuts à préserver

| Élément | Statut |
|---|---|
| D6, D37, D44 | Arbitrées dans la matrice v1.3.5 ; D44 fixe l'option B |
| Remboursement par l'assuré | Périmètre métier V1 de conception ; justificatifs et exigences restent soumis aux sources applicables |
| Conventions privées | Dans le périmètre métier retenu, aucune active par défaut ; activation conditionnée à une source/validation applicable |
| Tiers payant CNAM et mutuelles | Hors V1, désactivé |
| Activation CNAM ultérieure | Conditionnée aux documents officiels applicables et à une validation PO distincte |
| D45–D58 | Proposées / non arbitrées |
| R23–R33 | À instruire ; aucune validation réglementaire externe acquise |
| TP-01 à TP-42 | Spécifications ; aucun PASS déduit |
| Lot 7b | Cible future, non autorisée et non activable par l'arbitrage D44 |

Le test TP-22 porte directement sur le remboursement par l'assuré. Les tests de créances, bordereaux, calculs de tiers payant et règlements restent des spécifications de compatibilité future ; ils ne prouvent pas une activation en V1.

## 4. Correction documentaire livrée

Un addendum dédié a été publié :
[`EXT04_ADDENDUM_RECONCILIATION_OPTION_B_MATRICE_PO_V1_3_5_20261129.md`](../02_EXTENSIONS/EXT04_ADDENDUM_RECONCILIATION_OPTION_B_MATRICE_PO_V1_3_5_20261129.md).

Il donne une lecture explicite pour chacun des blocs §1 à §11, en distinguant :
- V1 : remboursement par l'assuré et support des conventions privées, sans convention active par défaut ;
- hors V1 : tiers payant CNAM/mutuelles et opérations de créances qui en dépendent ;
- futur conditionnel : toute activation CNAM après vérifications officielles et décision PO distincte ;
- non arbitré : D45–D58 et R23–R33.

L'addendum n'écrase pas EXT04, ne crée aucune décision D, ne valide aucune exigence réglementaire et ne donne aucun GO technique. Le README des extensions a été mis à jour.

## 5. Provenance — limite explicite

La source EXT04 d'archive n'est pas présente dans le dossier des sources originales actuellement accessible dans le dépôt. La comparaison octet par octet entre archive et copie publiée ne peut donc pas être faite ni revendiquée. L'analyse de cette tranche porte sur la copie GitHub publiée et les décisions PO accessibles. Toute conclusion sur les différences avec une source d'archive non accessible serait spéculative.

## 6. Conclusion

L'introduction et D44 d'EXT04 sont alignées sur l'option B. Le risque résiduel était une ambiguïté de lecture dans les sections détaillées et le lot 7b. L'addendum v1.3.5 ferme cette ambiguïté au niveau documentaire, sans réécriture rétroactive et sans changement de statut PO.

Aucune action technique n'a été exécutée ou autorisée par cette réconciliation. PR-0 STOCK reste **NON VALIDÉ** ; la phase 2 demeure suspendue ; la migration 0022 n'est pas créée ; aucune intervention DEMO, service, PM2 ou système n'a été faite.

---
**Fin de l'audit v0.65.**
