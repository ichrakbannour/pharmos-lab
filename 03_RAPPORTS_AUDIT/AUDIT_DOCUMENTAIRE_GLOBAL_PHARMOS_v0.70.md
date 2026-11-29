# PHARM'OS — Audit documentaire global v0.70

**Date :** 29/11/2026  
**Périmètre :** contrôle détaillé de la source EXT04 v1.0 au regard de l'arbitrage INC-06 / option B, après intégration sélective des compléments EXT06.  
**Nature :** audit documentaire uniquement.

## 1. Résultat EXT04

La source EXT04 v1.0 archivée a été contrôlée sur ses écrans T1–T14, workflows W1–W11, modèles de données, règles métier, permissions, dépendances, impacts comptables/stock, exigences réglementaires et scénarios TP-01 à TP-42.

Le constat central est que la source décrit le modèle complet historique du tiers payant. L'arbitrage PO INC-06 / option B prévaut : remboursement par l'assuré et conventions privées dans le périmètre à préparer ; aucune convention active par défaut ; tiers payant CNAM/mutuelles exclu de la V1. La présence de parcours génériques dans la source ne les rend pas actifs.

## 2. Contrôle des parcours

- **T1–T4 / W1 :** organismes, conventions, règles et listes restent un modèle de paramétrage ; toute convention privée exige une source contractuelle applicable et les validations prévues.
- **T5 / W2 :** les couvertures nominatives et niveaux de vérification ne sont pas activés par simple présence d'un dossier patient ; R24/R25/R30 restent ouverts.
- **T6 / W3 :** le partage de paiement et le calcul des parts décrivent le tiers payant générique. Le tiers payant CNAM/mutuelles est exclu de la V1. Le périmètre opérationnel exact du tiers payant privé ne doit pas être déduit de la seule expression « conventions privées ».
- **T14 / W4 :** parcours cohérent avec le remboursement par l'assuré : paiement intégral, justificatifs tracés, aucune créance organisme.
- **T7–T13 / W5–W11 :** créances, bordereaux, décomptes, rejets, règlements, retenues, litiges, suspensions et retours sont des workflows du modèle complet ; ils ne prouvent pas l'activation d'un tiers payant en V1.
- **§3–4 :** tables, calculs et cycles de créances sont des propositions conceptuelles ; aucun schéma n'est validé ou créé par l'audit.
- **§5 :** permissions et matrice par rôle restent proposées pour les droits non arbitrés ; D57 (rôle tiers payant dédié) reste PROPOSÉE.
- **TP-01 à TP-42 :** spécifications uniquement, aucun test exécuté. TP-22 concerne le remboursement par l'assuré ; TP-42 refuse le tiers payant hors ligne.

## 3. Clarification publiée

L'[addendum EXT04 option B](../02_EXTENSIONS/EXT04_ADDENDUM_RECONCILIATION_OPTION_B_MATRICE_PO_V1_3_5_20261129.md) a été complété par deux sections :

- §6 : contrôle détaillé des écrans, workflows, modèles, permissions et tests de la source ;
- §7 : limite explicite sur les conventions privées, afin de ne pas inventer une interdiction générale ni approuver implicitement des fonctionnalités de tiers payant non arbitrées.

Cette clarification ne modifie aucun statut PO : D44 reste arbitrée option B ; D45–D58 restent proposées ; R23–R33 restent à instruire. Aucune convention n'est active par défaut et aucun tiers payant CNAM/mutuelle n'est activable en V1.

## 4. Cohérence avec EXT06 v0.69

L'intégration EXT06 §11.1.2 publiée dans l'audit v0.69 est maintenue : W4-D, W13–W15, CP1–CP13, EX1–EX11, MT1–MT11, G25 et MO1–MO10 sont des spécifications documentaires. ARB-01 reste ouvert ; aucun choix SQLite n'est approuvé ; les suites de tests sont non exécutées.

## 5. État de la mission

| Domaine | État |
|---|---|
| EXT02 | Sources comparées ; addenda QPF et comparatif publiés ; intégration dans le corps principal à poursuivre |
| EXT03 | Comparaison source v1.1 / copie et corrections documentaires publiées |
| EXT04 | Comparaison détaillée de la source v1.0 complétée par l'addendum §6–7 ; arbitrages D45–D58 et R23–R33 préservés |
| EXT05 | Sources comparées ; D74/D75 et décision PO du 20/11 préservées |
| EXT06 | Compléments de la source v1.1.6 intégrés sélectivement en §11.1.2 |
| R1–R55 | Registre historique retrouvé ; copie de consultation normalisée publiée ; 55 points historiques ouverts |
| VEF-01 à VEF-13 | NON OBTENUES selon le registre historique |

## 6. État technique et autorisations

- Aucun code, schéma, migration, test, build ou prototype créé ou exécuté.
- Aucun déploiement, service DEMO, PM2, systemd ou intervention EXT4.
- PR-0 STOCK : **NON VALIDÉ** ; phase 2 : **SUSPENDUE** ; migration 0022 absente.
- Aucun D87 créé ; aucun statut de la matrice PO modifié.
- Aucun GO technique, réglementaire ou contractuel ne découle de cet audit.

---
**Fin de l'audit documentaire global v0.70.**
