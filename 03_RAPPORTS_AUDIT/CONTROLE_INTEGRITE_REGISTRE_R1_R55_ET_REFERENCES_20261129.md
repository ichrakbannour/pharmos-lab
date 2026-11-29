# PHARM'OS — Contrôle d'intégrité du registre R1–R55 et de ses références

**Date :** 29/11/2026  
**Périmètre :** contrôle documentaire ciblé du registre `01_CONCEPTION/REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md`, recoupé avec la synthèse transversale EXT02–EXT06 et le rapport global v0.73.  
**Nature :** documentaire uniquement ; aucune clôture ni modification de statut.

## 1. Résultat exécutif

Le registre v1.2.13 demeure une **source historique de consultation**, datée du 11/11/2026. Son en-tête indique expressément que la matrice PO D1–D86 v1.3.5 et les clarifications PO postérieures prévalent. Il ne doit donc pas être utilisé seul comme état opérationnel courant.

Le contrôle confirme :
- R1–R55 : ouverts dans le référentiel courant de l'audit ; aucune fermeture réglementaire n'est justifiée par les éléments examinés.
- VEF-01 à VEF-13 : validations externes non obtenues selon les pièces de suivi consultées.
- ARB-01 : ouvert ; choix du moteur de base non arbitré ; PT-13 reste le prototype comparatif requis.
- ARB-02 : seul arbitrage explicitement fermé dans le décompte historique (rattaché à D3).
- PR-0 STOCK : NON VALIDÉ ; phase 2 SUSPENDUE.

## 2. Anomalies d'intégrité interne du registre

### 2.1 Références présentes dans les notes et définies hors des tableaux R1–R55

Les notes historiques citent `PT-16`, `PO-01` et `HAR-36`. Le tableau R1–R55 ne les compte pas parmi ses 90 éléments, mais le contrôle complémentaire de l'archive source complète a retrouvé leurs définitions et statuts distincts (détail au §7) :

- **PT-16** : défini au plan directeur v1.3.2 §8.4 comme complément facultatif de prototype sur la concurrence du dernier lot FEFO ; acceptation A-PRO-17 ouverte et A-TEC-16 conditionnelle.
- **PO-01** : défini dans L3/C1/C7 comme question sur la liste exacte des décisions réservées au PO ; les options de C1 ne sont pas cochées, donc aucune décision n'est acquise.
- **HAR-36** : défini dans l'enregistrement DSP-15 du 10/11 comme reliquat de conception sur l'exclusion du stock reçu non affecté du vendable sous D76 ; reste ouvert et ne demande pas d'arbitrage PO a priori.

**Conséquence :** ces références ne sont pas dépourvues de définition, mais restent distinctes des 90 éléments du registre R1–R55. Elles ne doivent ni être ajoutées artificiellement au décompte R1–R55, ni être fermées/reclassées sans les preuves prévues.

### 2.2 Comptage historique et état courant

Le total « 90 (89 ouverts, 1 fermé) » est le comptage déclaré par le registre v1.2.13. Il ne constitue pas un tableau de bord exhaustif des questions apparues ensuite : HAR, QPF et VEF sont explicitement exclus de ce total. Les clarifications postérieures et les addenda EXT02–EXT06 ont aussi modifié la portée de plusieurs sujets sans modifier le statut historique des points R/ARB/PT.

**Conséquence :** ne pas présenter « 89 ouverts » comme le nombre de tous les sujets restant à traiter dans PHARM'OS. C'est uniquement le décompte interne historique du registre.

## 3. Contrôles de cohérence effectués

| Sujet | Constat documentaire | Traitement retenu |
|---|---|---|
| R1–R22 / EXT03 | Questions réglementaires toujours ouvertes ; décisions métier D28/D29/D33/D34/D39 ne remplacent pas les validations externes | Maintien ouverts |
| R23–R33 / EXT04 | Option B : remboursement par l'assuré et conventions privées dans le périmètre de conception ; tiers payant CNAM/mutuelles exclu de V1 ; portée opérationnelle des conventions privées non présumée | Maintien ouverts |
| R34–R41 / EXT05 | Règles PO de retours, remboursements et délégations complétées ; réserves réglementaires/fiscales/contractuelles subsistent, notamment R38/R40/R41 | Maintien ouverts |
| R42–R51 / EXT06 | Décisions de conception et gouvernance documentées ; validations externes, comptables et réglementaires non acquises | Maintien ouverts |
| R52–R55 | Gouvernance des données, suppression, services et responsabilités On-Prem encore à qualifier | Maintien ouverts |
| ARB-01 / PT-13 | Moteur de base non choisi ; aucun résultat de prototype fourni dans ce contrôle | Ouvert |
| D61 / D66 | Références explicitement caduques dans EXT05 ; D74/D75 et clarifications PO ultérieures prévalent | Ne pas réactiver |
| Permissions financières / journée comptable | `finance.operations.correct` et `cash.accounting_day.close` sont des propositions documentaires, non des permissions créées | Ne pas présenter comme implémentées |

## 4. Points à ne pas confondre

1. « Traité documentairement » pour HAR ne signifie ni point réglementaire clos, ni validation externe, ni fonctionnalité testée.
2. Les scénarios de tests présents dans EXT02–EXT06 sont des spécifications tant qu'un rapport d'exécution vérifiable n'est pas produit.
3. Les références PT-16, PO-01 et HAR-36 ne sont pas suffisamment définies dans le registre pour devenir des tâches de réalisation.
4. La présence d'un flux dans EXT04 ne prouve pas qu'il est activé en V1.
5. Une permission proposée dans un document n'est pas une permission disponible dans le produit.

## 5. Actions de clôture documentaire restantes

| Action | Responsable | Critère de sortie |
|---|---|---|
| Retrouver la source primaire de PT-16, PO-01 et HAR-36, ou confirmer leur caractère obsolète | Audit documentaire | Référence, définition, statut et source vérifiables ; sinon mention explicite « non résolu / non exploitable » |
| Établir une vue courante unique des R1–R55 et des suivis HAR/QPF/VEF sans fusionner leurs identifiants | Audit documentaire | Tableau de correspondance avec date de fraîcheur et source prioritaire |
| Faire confirmer les validations externes encore nécessaires par les interlocuteurs compétents | PO / interlocuteurs externes | Réponses écrites, datées et sourcées ; aucune validation supposée |
| Garder séparés audit documentaire et validation technique | PO / équipe technique | Aucun GO ou test revendiqué sur la base de spécifications documentaires |

## 6. Limites et autorisations

- Aucun point R, ARB, PD ou PT n'est fermé par le présent contrôle.
- Aucun identifiant D87 ou suivant n'est créé.
- Aucun code, schéma, migration, test, build ou prototype n'a été créé ou exécuté.
- Aucun déploiement, service DEMO, PM2, systemd, nettoyage ou réparation EXT4 n'a été effectué.
- PR-0 STOCK reste **NON VALIDÉ** ; phase 2 reste **SUSPENDUE**.

**Conclusion :** le registre est exploitable comme historique, mais ses références secondaires et son décompte ne constituent pas un suivi courant suffisant. La prochaine accélération utile consiste à produire une table de correspondance courante, sans réécrire les décisions ni inventer de clôtures.


## 7. Complément de provenance — révision des références PT-16, PO-01 et HAR-36 (30/11/2026)

Le contrôle de l'archive source complète, dont l'empreinte SHA-256 est `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`, permet de préciser le §2.1 ci-dessus. Voir [l'addendum de réconciliation](ADDENDUM_RECONCILIATION_PT16_PO01_HAR36_20261130.md) et le [manifeste des sources complémentaires](../07_SOURCES_ORIGINALES/MANIFESTE_COMPLEMENTS_ARCHIVE_SOURCE_EXPORT_20261127.md).

- **PT-16 :** définition retrouvée dans le plan directeur v1.3.2 §8.4 et le registre d'actions v1.3.2 : complément facultatif de prototype sur la concurrence de plusieurs postes vendant le dernier lot FEFO. Acceptation A-PRO-17 ouverte ; A-TEC-16 conditionnelle ; aucun test exécuté.
- **PO-01 :** définition retrouvée dans L3, C1 et C7 v1 : liste exacte des décisions réservées au PO. C1 propose des options, mais toutes les cases restent vides ; aucune décision ou délégation n'est acquise.
- **HAR-36 :** définition retrouvée dans l'enregistrement DSP-15 du 10/11 (§2.5 et §3) : reliquat de conception relatif à l'exclusion du stock reçu non affecté du vendable sous D76. DSP-15.5 reste la règle PO ; HAR-36 est un point de conception ouvert, sans arbitrage PO requis a priori.

**Révision du constat :** ces trois références ne sont pas dépourvues de définition. Elles restent toutefois distinctes des 90 éléments historiques du registre R1–R55 et ne sont pas ajoutées à son décompte. Le §2.1 doit désormais être lu avec le présent complément : définition et provenance retrouvées, statuts ouverts/conditionnels maintenus. Aucun point R, prototype, arbitrage PO ou GO n'est fermé par cette révision.
