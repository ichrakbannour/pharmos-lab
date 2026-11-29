# PHARM'OS — Audit documentaire global v0.67

**Date :** 29/11/2026  
**Périmètre :** provenance complète des extensions EXT02/EXT04/EXT05/EXT06 ; registre historique R1–R55 v1.2.13 ; correction des constats v0.65/v0.66 ; couverture documentaire EXT06 v1.1.6.  
**Référence PO courante :** matrice D1–D86 v1.3.5.  
**Nature :** audit documentaire et de provenance uniquement.

## 1. Conclusion exécutive

Une vérification complémentaire de l'archive complète `PHARMOS_SOURCE_EXPORT_20261127(1).zip`, retrouvée dans la bibliothèque de fichiers, corrige une limite importante des audits précédents : les sources originales EXT02, EXT04, EXT05, EXT06 et le registre R1–R55 sont bien présents dans cette archive de 1 917 entrées, même s'ils ne figurent pas dans le miroir GitHub de 42 fichiers.

**Intégrité de l'archive confirmée :** 47 582 269 octets ; SHA-256 `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`, identique au manifeste de récupération. Les sources originales ont été extraites et leurs SHA-256 recalculés.

Le constat le plus sensible concerne EXT06 : la copie GitHub actuelle est bien celle qui porte les arbitrages PO de fin novembre, mais elle est sensiblement plus courte que la source historique v1.1.6. Plusieurs blocs de conception et de tests de cette source ne figurent pas comme sections distinctes dans la copie actuelle. Il faut les réconcilier sélectivement, sans remplacer la copie actuelle par une source antérieure aux décisions PO.

Le registre R1–R55 v1.2.13 a également été retrouvé et une copie de consultation normalisée a été publiée dans `01_CONCEPTION/REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md` (479 lignes de contenu source, 481 lignes au total avec l'en-tête de provenance). Cette copie n'est pas garantie octet pour octet identique à la source archivée (480 lignes ; SHA-256 `5bd149551ce4d4ba7cfa1bb485d74f0cf8e0257b414b81025d557b29d7e65313`) ; l'archive complète reste la preuve d'intégrité. Le registre confirme 55 points réglementaires **OUVERTS** et 13 validations externes de travail VEF-01 à VEF-13 **NON OBTENUES**. Les décisions PO postérieures précisent le périmètre métier mais ne ferment aucun de ces points réglementaires.

## 2. Correction des audits précédents

- **v0.65 — EXT04 :** l'affirmation « source d'archive non retrouvée » est corrigée. La source EXT04 v1.0 était présente dans l'archive complète, mais pas dans le miroir de 42 fichiers. L'addendum option B reste valide pour la lecture métier V1 ; seule la conclusion de provenance est rectifiée.
- **v0.66 — EXT02/EXT04/EXT05/EXT06 :** les sources correspondantes sont toutes retrouvées dans l'archive complète. La distinction entre archive complète de 1 917 entrées et miroir GitHub de 42 fichiers doit être conservée.
- **v0.58 — EXT06 :** l'historique Git établit toujours que le fichier `(1)` est la copie courante réconciliée avec la matrice PO v1.3.5. Le contrôle complémentaire de la source v1.1.6 révèle toutefois que cette copie n'en reprend pas l'intégralité du contenu. « Copie canonique pour les arbitrages PO courants » ne signifie donc pas « reproduction complète de la source v1.1.6 ».

## 3. Provenance : résultats vérifiés

| Extension | Source archivée | SHA-256 source | Copie courante GitHub | Conclusion |
|---|---|---|---|---|
| EXT02 | v1.0.6 — 94 301 o / 947 lignes | `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` | 66 199 o / 805 lignes ; Git blob `36eedb67d41bbd1b69d014e5de8cfb929b2d4afb` | Copie modifiée et plus courte ; QPF rétabli par addendum, réconciliation intégrale non démontrée |
| EXT04 | v1.0 — 78 637 o / 847 lignes | `eb1993be0b5ccc1c7dd21bdf8ac11f83cdbde2b62972e0484ca7f067451846fe` | 84 294 o / 855 lignes ; Git blob `07fa87bd0a35d53411b4aff3300740bbe7fc8a53` | Copie enrichie après arbitrage option B ; pas une copie octet pour octet |
| EXT05 | v1.0.7 — 94 849 o / 917 lignes | `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96` | 75 008 o / 826 lignes ; Git blob `dab4bb2287da635739fbf8693945727a996bf8cc` | Copie modifiée et plus courte ; réconciliations ciblées faites, exhaustivité non démontrée |
| EXT06 | v1.1.6 — 215 399 o / 1 711 lignes | `7322bae07aafacd006980d35ae1370f9c71e8659061330aeea36dcaf0be34b88` | 128 378 o / 1 109 lignes ; Git blob `af5b07bd6e3888e7f43e7badbf57e05e4d455491` | Copie courante alignée PO fin novembre, mais couverture documentaire abrégée par rapport à v1.1.6 |

Aucune copie courante ne possède le même Git blob que la source archivée correspondante. Les différences sont attendues pour les versions enrichies par les décisions PO ; elles imposent néanmoins une réconciliation de contenu, pas une affirmation de copie intégrale.

## 4. EXT06 : écart de couverture documentaire à traiter

La source v1.1.6 comporte 1 711 lignes contre 1 109 dans la copie actuelle. La comparaison des plans révèle notamment des blocs de source sans section distincte équivalente identifiée dans la copie actuelle :

- compatibilité multi-officines (§1.4 et §5.11) ;
- workflow W4-D détaillé (le résumé W4/D73 est présent dans la copie) ;
- W14 traitement d'une exception comptable et W15 cycle de vie d'un brouillon ; W16 n'est pas repris comme workflow autonome, mais ses conditions D75 essentielles figurent déjà au §5.2 ;
- modèle détaillé M20 et cycle de vie des écritures ;
- couche métriques et définitions financières détaillées ;
- analyse de rentabilité commerciale ;
- immutabilité, idempotence et atomicité des écritures ;
- gestion des exceptions comptables ;
- groupes de tests S-ACC, S-EXC, S-MET, S-MOF et S-RNT.

**Portée du constat :** absence de sections distinctes dans le document courant ; cela ne prouve pas l'absence de fonctionnalité dans le logiciel. L'équivalence éventuelle dans d'autres passages ou documents reste à contrôler.

La source v1.1.6 contient déjà le cadre D72–D86, mais avec les statuts et formulations de son époque. Elle est antérieure à la matrice PO courante v1.3.5, à la clarification TVA du 27/11 et à INC-06 option B. La copie actuelle ne doit donc pas être remplacée par v1.1.6 : il faut reprendre sélectivement les exigences techniques encore pertinentes et préserver les statuts/clarifications PO courants. La réconciliation détaillée D72–D86, W4-D, M20, métriques, multi-officines et séries de tests est consignée dans l'[addendum EXT06 v1.1.6](../02_EXTENSIONS/EXT06_ADDENDUM_RECONCILIATION_SOURCE_V1_1_6_MATRICE_PO_V1_3_5_20261129.md).

## 5. Registre réglementaire R1–R55 retrouvé

Source : `docs/REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md`, 72 086 octets, 480 lignes, SHA-256 `5bd149551ce4d4ba7cfa1bb485d74f0cf8e0257b414b81025d557b29d7e65313`.

La version v1.2.13 du 11/11 annonce un correctif terminologique uniquement. Elle contient :
- R1–R55 : **55 OUVERTS** ;
- PD-01 à PD-08 : 8 points ;
- ARB-01 à ARB-14 : 14 points, dont ARB-02 seul fermé à cette date ;
- PT-01 à PT-13 : 13 prototypes ;
- total historique : 90 points, 89 ouverts, 1 fermé.

La matrice PO D1–D86 v1.3.5 et les décisions du 27–29/11 prévalent sur les éléments historiques du registre :
- ARB-03/INC-06, indiqué OUVERT dans v1.2.13, est supersédé par l'arbitrage D6/D37/D44 option B du 27/11 ;
- R23–R33 restent ouverts malgré l'exclusion du tiers payant CNAM/mutuelles en V1 ;
- R44 reste ouvert malgré la clarification PO du champ TVA et du préremplissage opérationnel à 7 % ;
- R52–R55 restent ouverts malgré les clarifications métier D72 et D78 ;
- R37/R48 restent ouverts malgré les clarifications de gouvernance et de délégation ;
- R49 reste ouvert malgré D75 et les règles de journée comptable ;
- R5/R25/R41 et les autres durées de conservation restent à confirmer.

Le registre historique indique également VEF-01 à VEF-13 **NON OBTENUES**. Aucune source officielle ni validation externe n'a été produite par ce contrôle de provenance. Aucun R n'est fermé.

## 6. Actions documentaires consolidées

| ID | Action | Statut |
|---|---|---|
| SRC-01 | Conserver l'identité et l'intégrité de l'archive complète, distincte du miroir 42 fichiers | **Vérifié** |
| SRC-02 | Compléter la réconciliation exhaustive EXT02 v1.0.6 / copie actuelle | À faire ; QPF-19 ouvert |
| SRC-03 | Décrire précisément les changements EXT04 v1.0 → copie option B | Source retrouvée ; analyse de différences détaillée à compléter |
| SRC-04 | Comparer intégralement EXT05 v1.0.7 / copie actuelle | À faire au-delà des points déjà réconciliés |
| SRC-05 | Réconcilier sélectivement les blocs EXT06 v1.1.6 non représentés dans la copie courante | Addendum détaillé publié ; reprise contrôlée dans la copie courante encore à effectuer ; préserver D72–D86 et INC-06 |
| SRC-06 | Publier ou référencer clairement le registre historique R1–R55 v1.2.13 et établir son successeur courant | À faire ; v1.2.13 ne doit pas être présenté comme courant |
| SRC-07 | Consolider R1–R55 / VEF-01–13 avec sources officielles, dates, responsables et critères de clôture | À faire ; aucune clôture sans preuve |

## 7. État technique et autorisations

Aucune action technique n'a été exécutée.

- Compteurs PO inchangés : 20 arbitrées, 61 proposées, 3 à réexaminer, 2 caduques ; aucun D87 créé.
- PR-0 STOCK : **NON VALIDÉ**.
- Phase 2 : **SUSPENDUE**.
- Migration 0022 : non créée.
- Aucun test applicatif, build, déploiement, changement DEMO/service/PM2/systemd ou réparation EXT4 effectué ou autorisé.

---
**Fin de l'audit documentaire global v0.67.**
